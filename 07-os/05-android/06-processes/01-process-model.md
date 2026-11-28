# Android Process Model

The Android Process Model describes how Android creates, manages, prioritizes, and terminates application processes.

Unlike traditional desktop operating systems, Android manages application processes according to system resource availability, application component state, and user experience requirements.

Android applications typically run in separate Linux processes. Each process has its own memory space, execution threads, and Linux identity.

The Android operating system manages these processes through the Linux kernel, Activity Manager, process lifecycle policies, and system services.

# 🗁 Understanding Android Processes

A process is an executing instance of a program.

When Android launches an application, the system normally creates a process for that application if a suitable process does not already exist.

The process provides an execution environment for application components such as:

* Activities.
* Services.
* Broadcast Receivers.
* Content Providers.
* Application objects.
* Background threads.

### 🖆 Android process architecture

```mermaid
flowchart TD
    A[Android Application] --> B[Application Process]
    B --> C[Main Thread]
    B --> D[Worker Threads]
    B --> E[Application Components]
    E --> F[Activities]
    E --> G[Services]
    E --> H[Broadcast Receivers]
    E --> I[Content Providers]
    B --> J[Android Framework APIs]
    J --> K[System Services]
    B --> L[Linux Kernel]
```

### 🖆 Process characteristics

* A process has a unique Process ID (PID).
* Applications normally receive separate Linux UIDs.
* Each process has an independent virtual address space.
* Processes contain one or more threads.
* Processes communicate through IPC mechanisms.
* Android can terminate processes when resources are required.

# 🗁 Android Application Process Creation

Android applications do not normally create their main application process directly.

The Android system coordinates application startup through system services and the process creation infrastructure.

When an application needs to run, the system checks whether an appropriate process already exists.

If the process does not exist, Android starts a new application process.

### 🖆 Application process creation flow

```mermaid
flowchart TD
    A[User Launches Application] --> B[Launcher]
    B --> C[Activity Manager]
    C --> D{Application Process Exists?}
    D -->|Yes| E[Reuse Existing Process]
    D -->|No| F[Request Process Creation]
    F --> G[Zygote]
    G --> H[Fork Application Process]
    H --> I[Initialize Android Runtime]
    I --> J[Create Application Object]
    J --> K[Launch Requested Component]
    E --> K
```

### 🖆 Process startup responsibilities

| Component | Responsibility |
|---|---|
| Launcher | Initiates application launch |
| Activity Manager | Coordinates application lifecycle and process management |
| Zygote | Provides the process creation mechanism |
| Android Runtime | Provides application execution environment |
| Application | Initializes application-level state |
| Linux Kernel | Creates and schedules processes and threads |

# 🗁 Zygote Process

Zygote is a core Android system process responsible for creating application processes.

It starts during Android boot and initializes much of the runtime environment required by applications.

When Android needs a new application process, the system communicates with Zygote and requests process creation.

Zygote creates the application process using the Linux `fork()` mechanism.

### 🖆 Zygote responsibilities

* Initialize the Android Runtime environment.
* Load commonly used framework classes.
* Initialize shared runtime resources.
* Create application processes.
* Reduce process startup overhead.
* Support application process specialization.

### 🖆 Zygote process creation flow

```mermaid
flowchart TD
    A[Android Boot] --> B[Start Zygote]
    B --> C[Initialize Runtime]
    C --> D[Load Common Framework Resources]
    D --> E[Wait for Process Requests]
    E --> F[Receive Application Process Request]
    F --> G[Fork Child Process]
    G --> H[Specialize Child Process]
    H --> I[Start Application Runtime]
```

### 🖆 Why Android uses Zygote

Creating a complete runtime environment independently for every application would introduce additional startup overhead.

Zygote provides a preinitialized process environment that can be reused through process creation.

This improves application startup efficiency.

### 🖆 Inspecting Zygote

Using ADB:

```bash
adb shell ps -A | grep zygote
```

Depending on the Android architecture, output may include processes such as:

```text
root       1234     1  zygote
root       1235     1  zygote64
```

The exact process names and configuration vary across Android versions and device architectures.

# 🗁 Android Runtime and Application Processes

Android applications primarily execute managed code through the Android Runtime (ART).

ART provides the environment required to execute application bytecode and interact with Android framework APIs.

### 🖆 ART responsibilities

* Execute application bytecode.
* Manage memory allocation.
* Perform garbage collection.
* Support runtime compilation.
* Provide core Java and Kotlin runtime functionality.
* Support debugging and profiling.

### 🖆 Application execution architecture

```mermaid
flowchart TD
    A[Kotlin or Java Source] --> B[Compiler]
    B --> C[DEX Bytecode]
    C --> D[Android Runtime]
    D --> E[Application Process]
    E --> F[CPU Execution]
    E --> G[Memory Management]
    E --> H[Garbage Collection]
```

### 🖆 ART execution modes

ART uses a combination of execution and compilation techniques.

| Mechanism | Description |
|---|---|
| Interpretation | Executes bytecode through the runtime interpreter |
| JIT compilation | Compiles frequently executed code during runtime |
| AOT compilation | Compiles code ahead of execution |
| Profile-guided optimization | Uses execution profiles to optimize compilation |

Android uses runtime and installation-time optimization strategies depending on platform version, application behavior, and device configuration.

# 🗁 Process ID and Thread ID

Linux assigns identifiers to processes and threads.

### 🖆 Process ID

A PID identifies a process within the running operating system.

Every application process has a PID.

### 🖆 Thread ID

A TID identifies an individual thread.

Threads within a process share the process's memory space and resources, while maintaining their own execution state.

### 🖆 Inspecting process IDs

```bash
adb shell ps -A
```

### 🖆 Filtering application processes

```bash
adb shell ps -A | grep com.example.app
```

### 🖆 Inspecting threads

```bash
adb shell ps -T -p <PID>
```

### 🖆 Inspecting process status

```bash
adb shell cat /proc/<PID>/status
```

Useful fields include:

| Field | Description |
|---|---|
| `Name` | Process name |
| `Pid` | Process identifier |
| `PPid` | Parent process identifier |
| `Uid` | User identity |
| `Gid` | Group identity |
| `Threads` | Number of threads |

# 🗁 Android Main Process

Every Android application normally has a default process.

Application components run in this process unless a different process is configured.

The default process name is generally the application's package name.

For example:

```text
com.example.app
```

### 🖆 Main process responsibilities

* Host the Application object.
* Execute the main application thread.
* Manage application components.
* Handle lifecycle callbacks.
* Interact with Android framework APIs.
* Coordinate application-level operations.

### 🖆 Main process structure

```mermaid
flowchart TD
    A[Application Process] --> B[Application Object]
    A --> C[Main Thread]
    A --> D[Worker Threads]
    C --> E[Activity Lifecycle]
    C --> F[Service Lifecycle]
    C --> G[Broadcast Receiver Callbacks]
    D --> H[Background Operations]
```

An application can have additional processes when components are explicitly configured to run separately.

# 🗁 Android Multiple Processes

Android supports applications that use multiple processes.

A component can be configured to run in a separate process using the `android:process` attribute.

This can help isolate selected components or support specific architectural requirements.

### 🖆 Defining a separate process

```xml
<service
    android:name=".BackgroundService"
    android:process=":background"
    android:exported="false" />
```

The colon indicates a private process associated with the application.

The resulting process name is typically:

```text
com.example.app:background
```

### 🖆 Global process names

A process name without the leading colon can be used to specify a process name that may be shared across applications, subject to Android identity and security requirements.

This requires careful design and is not appropriate for ordinary application isolation.

### 🖆 Multiple-process architecture

```mermaid
flowchart TD
    A[Android Application] --> B[Main Process]
    A --> C[Background Process]
    A --> D[Isolated Process]
    B --> E[Main Activities]
    B --> F[Application UI]
    C --> G[Background Component]
    D --> H[Isolated Work]
    B <--> I[IPC]
    C <--> I
    D <--> I
```

### 🖆 Important considerations

* Each process has separate memory.
* Static variables are not automatically shared.
* Application objects are created independently in each process.
* In-memory caches are process-specific.
* Communication requires IPC.
* Multiple processes increase memory and management overhead.

# 🗁 Android Process Isolation

Android isolates application processes using Linux security mechanisms.

Each application normally runs under its own UID.

The Linux kernel enforces access restrictions between processes.

### 🖆 Isolation mechanisms

* Linux UID and GID.
* Process address-space separation.
* Filesystem permissions.
* SELinux policies.
* Seccomp restrictions.
* Binder IPC access controls.

### 🖆 Process isolation architecture

```mermaid
flowchart TD
    A[Linux Kernel] --> B[Application A Process]
    A --> C[Application B Process]
    A --> D[System Service Process]
    B --> E[Private Memory A]
    C --> F[Private Memory B]
    D --> G[System Service Memory]
    B <--> H[Controlled IPC]
    C <--> H
    D <--> H
```

Applications cannot normally read or modify another application's memory directly.

Authorized IPC mechanisms provide controlled communication between processes.

# 🗁 Android Process Priority

Android assigns process importance according to the application's current state and the components it hosts.

The system uses process importance to determine which processes are more important to preserve when memory becomes limited.

### 🖆 Process importance categories

| Process category | Description |
|---|---|
| Foreground process | Performing work directly visible or actively important to the user |
| Visible process | Hosting visible activities that are not currently foreground |
| Service process | Hosting services performing work |
| Cached process | Retained for faster future application startup |
| Empty process | Contains no active application components but may remain temporarily cached |

These categories represent general process importance concepts. Exact classification depends on the Android version, process state, component behavior, and system policy.

### 🖆 Process importance hierarchy

```mermaid
flowchart TD
    A[Foreground Process] --> B[Visible Process]
    B --> C[Service Process]
    C --> D[Cached Process]
    D --> E[Empty Process]
```

Processes higher in the hierarchy generally have greater importance to the user and are less likely to be terminated under memory pressure.

# 🗁 Foreground Processes

A foreground process performs work that is directly important to the user's current interaction.

Examples include:

* An application with a resumed Activity.
* A process executing a foreground service.
* A process hosting a component actively receiving a system callback.
* A process hosting a service required by a visible application.

Foreground processes receive high scheduling and memory-management importance.

### 🖆 Foreground process characteristics

* Important to the current user experience.
* Generally protected from ordinary low-memory termination.
* May execute time-sensitive application operations.
* Can still be terminated under exceptional system conditions.

# 🗁 Visible Processes

A visible process hosts an Activity that is visible to the user but may not currently be in the foreground.

For example, an Activity may remain partially visible while another Activity appears above it.

### 🖆 Visible process characteristics

* User can still see part of the application interface.
* More important than ordinary cached processes.
* Normally preserved during moderate memory pressure.
* May not receive direct user interaction at that moment.

# 🗁 Service Processes

A service process hosts one or more Android Services.

A service can perform operations without displaying an Activity.

However, a running service does not automatically guarantee that its process will remain alive indefinitely.

### 🖆 Service process examples

* Media playback.
* Active navigation.
* Data synchronization.
* Foreground user-visible operations.

Modern Android places additional restrictions on background service execution.

Applications should use the appropriate background-work APIs instead of relying on indefinitely running services.

# 🗁 Cached Processes

Cached processes contain application state that may be useful for quickly returning to an application.

They are not necessarily performing active work.

Android may keep cached processes in memory when sufficient resources are available.

When the system needs memory, cached processes are among the first candidates for termination.

### 🖆 Cached process characteristics

* No immediately active foreground interaction.
* May remain in memory for faster application startup.
* Can be terminated without notifying the application.
* Must not be treated as persistent storage.
* May need to recreate state when launched again.

# 🗁 Empty Processes

An empty process is a process that no longer hosts active application components but may remain temporarily available.

The system can retain such processes to improve startup performance.

They have relatively low importance and are candidates for termination when resources are needed.

# 🗁 Android Low Memory Management

Android devices have limited memory resources.

When memory becomes insufficient, Android must reclaim resources to keep important system and application operations functioning.

The Android memory-management system can terminate less important application processes.

### 🖆 Low-memory management flow

```mermaid
flowchart TD
    A[Available Memory Decreases] --> B[Memory Pressure]
    B --> C[Evaluate Process Importance]
    C --> D[Select Eligible Process]
    D --> E[Terminate Process]
    E --> F[Reclaim Memory]
    F --> G{Memory Sufficient?}
    G -->|Yes| H[Continue System Operation]
    G -->|No| C
```

### 🖆 Low Memory Killer Daemon

Android uses the Low Memory Killer Daemon (lmkd) to monitor memory pressure and reclaim memory by terminating selected processes.

The daemon works with kernel memory-pressure information and Android process importance information.

Its behavior varies according to Android version and device configuration.

### 🖆 lmkd responsibilities

* Monitor memory pressure.
* Receive memory-related information.
* Evaluate process importance.
* Select processes for termination.
* Reclaim memory under pressure.

### 🖆 Inspecting lmkd

```bash
adb shell ps -A | grep lmkd
```

Available diagnostic information depends on device configuration and Android version.

# 🗁 Process Termination

Android may terminate an application process when the system needs memory or when the process is no longer required.

Process termination is not necessarily an application error.

### 🖆 Common termination reasons

* Low memory.
* Application process no longer needed.
* System resource pressure.
* Application crash.
* Explicit force-stop operation.
* Device shutdown or restart.
* System or device policy.

### 🖆 Process termination behavior

When Android terminates a process:

* All threads in that process stop.
* In-memory objects are lost.
* Open process resources are released by the operating system.
* Pending application callbacks do not execute.
* The application may be recreated later.

Applications should save important state before they lose the opportunity to do so.

# 🗁 Process Recreation

Android may recreate an application process when the user returns to an application whose previous process was terminated.

The system can recreate application components and restore state when supported by the application's lifecycle implementation.

### 🖆 Process recreation flow

```mermaid
flowchart TD
    A[Application Running] --> B[Process Terminated]
    B --> C[User Returns to Application]
    C --> D[Activity Manager Requests Process]
    D --> E[Zygote Creates Process]
    E --> F[Application Initialization]
    F --> G[Activity Recreation]
    G --> H[Restore Available Saved State]
    H --> I[Application Resumes]
```

### 🖆 Important distinction

Process recreation does not mean that every in-memory object is restored.

Applications must explicitly persist important information.

Common state-management mechanisms include:

* `onSaveInstanceState()`.
* `ViewModel`.
* `SavedStateHandle`.
* DataStore.
* Room.
* Files and databases.

# 🗁 Android Process and Application Lifecycle

The application process and its individual components have related but different lifecycles.

An Activity can be destroyed while the application process remains alive.

A process can also be terminated independently of normal component lifecycle callbacks.

### 🖆 Process and Activity relationship

```mermaid
flowchart TD
    A[Application Process] --> B[Activity Lifecycle]
    A --> C[Service Lifecycle]
    A --> D[Receiver Lifecycle]
    A --> E[Provider Lifecycle]
    B --> F[Activity Created]
    B --> G[Activity Resumed]
    B --> H[Activity Paused]
    B --> I[Activity Stopped]
    A --> J[Process Termination]
```

### 🖆 Important lifecycle differences

| Concept | Description |
|---|---|
| Activity lifecycle | Controls the state of an Activity |
| Service lifecycle | Controls the state of a Service |
| Application lifecycle | Provides application-level callbacks |
| Process lifecycle | Represents the lifetime of the Linux process |

The application should not assume that Activity destruction means process termination.

Similarly, process termination does not guarantee that every component receives a final lifecycle callback.

# 🗁 Application Process Lifecycle Callbacks

Android provides application-level callbacks that can help developers monitor application state.

The `Application` class provides callbacks such as:

* `onCreate()`.
* `onTerminate()`.

However, `onTerminate()` is not called when Android kills an application process on a production device.

For foreground and background state observation, AndroidX provides `ProcessLifecycleOwner`.

### 🖆 Example

```kotlin
class MyApplication : Application() {

    override fun onCreate() {
        super.onCreate()

        Log.d(
            "Application",
            "Application process initialized"
        )
    }
}
```

Register the Application class in the manifest:

```xml
<application
    android:name=".MyApplication"
    android:label="Process Demo">

</application>
```

### 🖆 Observing process foreground and background state

With AndroidX Lifecycle:

```kotlin
class MyApplication : Application(),
    DefaultLifecycleObserver {

    override fun onCreate() {
        super.onCreate()

        ProcessLifecycleOwner.get()
            .lifecycle
            .addObserver(this)
    }

    override fun onStart(owner: LifecycleOwner) {
        Log.d("Process", "Application entered foreground")
    }

    override fun onStop(owner: LifecycleOwner) {
        Log.d("Process", "Application entered background")
    }
}
```

`ProcessLifecycleOwner` provides application-level foreground and background lifecycle events. It does not report whether the Linux process has been terminated.

# 🗁 Android Process Communication

Android processes use IPC to exchange information.

Because separate processes have independent memory spaces, they cannot directly share ordinary in-memory objects.

Android provides several IPC mechanisms.

### 🖆 Common IPC mechanisms

| Mechanism | Purpose |
|---|---|
| Binder | Core Android IPC mechanism |
| AIDL | Defines Binder interfaces |
| Messenger | Message-based IPC using Binder |
| ContentProvider | Structured data sharing |
| Intents | Component communication |
| Broadcasts | Event distribution |
| Sockets | Network-style local communication |

### 🖆 Process communication architecture

```mermaid
flowchart TD
    A[Application Process A] --> B[IPC Mechanism]
    B --> C[Application Process B]
    B --> D[System Service]
    B --> E[Other Authorized Process]
```

IPC access should be protected through appropriate permissions and input validation.

# 🗁 Process Memory Management

Each Android process has its own virtual address space.

The Android memory-management system manages memory allocation, garbage collection, and resource reclamation.

### 🖆 Process memory areas

A process may contain several memory regions:

| Memory region | Purpose |
|---|---|
| Code and libraries | Executable code and shared libraries |
| Heap | Dynamically allocated objects |
| Stack | Thread execution state and local variables |
| Native memory | Memory allocated outside the managed heap |
| Mapped memory | Files and shared memory mappings |

### 🖆 Managed heap

Android Runtime manages Java and Kotlin objects through garbage collection.

Garbage collection identifies objects that are no longer reachable and reclaims their memory.

### 🖆 Native memory

Applications can allocate native memory through C or C++ code and Android Native Development Kit (NDK) interfaces.

Native memory is not managed by the ART garbage collector in the same way as ordinary managed objects.

### 🖆 Memory architecture

```mermaid
flowchart TD
    A[Application Process Memory] --> B[Managed Heap]
    A --> C[Native Heap]
    A --> D[Thread Stacks]
    A --> E[Code and Libraries]
    A --> F[Memory Mappings]
    B --> G[ART Garbage Collection]
```

# 🗁 Inspecting Android Processes with ADB

Android Debug Bridge (ADB) provides commands for inspecting processes on a connected device.

### 🖆 List all processes

```bash
adb shell ps -A
```

### 🖆 Search for an application

```bash
adb shell ps -A | grep com.example.app
```

### 🖆 Display process hierarchy

```bash
adb shell pstree
```

The availability of `pstree` depends on the Android build.

### 🖆 Inspect process details

```bash
adb shell cat /proc/<PID>/status
```

### 🖆 Inspect process memory

```bash
adb shell dumpsys meminfo com.example.app
```

### 🖆 Inspect application process information

```bash
adb shell dumpsys activity processes
```

### 🖆 Inspect process-related system information

```bash
adb shell dumpsys activity
```

The output can be extensive. Use targeted commands and filters when investigating specific applications.

# 🗁 Android Process Monitoring

Process monitoring helps developers understand application resource usage and execution behavior.

Useful monitoring information includes:

* Process ID.
* Thread count.
* Memory consumption.
* CPU usage.
* Process importance.
* Application state.
* Process termination events.

### 🖆 Useful tools

| Tool | Purpose |
|---|---|
| ADB | Inspect processes and system state |
| Android Studio Profiler | Analyze CPU, memory, and network activity |
| Logcat | Inspect runtime messages and crashes |
| `dumpsys meminfo` | Inspect memory usage |
| `top` | Inspect CPU and process activity |
| Perfetto | Analyze system performance and scheduling |

### 🖆 Inspect CPU usage

```bash
adb shell top
```

### 🖆 Inspect memory usage

```bash
adb shell dumpsys meminfo com.example.app
```

### 🖆 Inspect application logs

```bash
adb logcat
```

Process monitoring is useful for diagnosing memory leaks, excessive background work, unexpected process restarts, and performance problems.

# 🗁 Common Android Process Problems

### 🖆 Application process repeatedly terminates

Possible causes:

* Memory pressure.
* Unhandled exceptions.
* Native crashes.
* Excessive resource consumption.
* System restrictions.

Investigation:

* Inspect Logcat.
* Review crash traces.
* Examine memory usage.
* Check process importance.
* Review native crash reports.

### 🖆 Application state disappears

Possible causes:

* Process termination.
* Activity recreation.
* Device configuration changes.
* In-memory-only state management.

Solution:

* Persist important application data.
* Use ViewModel for configuration-related state.
* Use SavedStateHandle for small restorable state.
* Use databases or files for durable information.

### 🖆 Background process does not remain active

Possible causes:

* Background execution restrictions.
* Process termination.
* Incorrect service usage.
* Device-specific power management.

Solution:

* Use WorkManager for deferrable background work.
* Use foreground services for eligible user-visible operations.
* Follow Android background execution restrictions.
* Persist work state.

### 🖆 Excessive memory consumption

Possible causes:

* Memory leaks.
* Large object allocations.
* Unreleased native resources.
* Inefficient image handling.
* Unnecessary background processes.

Solution:

* Use Android Studio Profiler.
* Analyze heap dumps.
* Release resources appropriately.
* Optimize image and data processing.
* Reduce unnecessary process creation.

# 🗁 Android Process Management Best Practices

* Do not assume application processes remain alive indefinitely.
* Persist important data outside process memory.
* Avoid depending on `onTerminate()` for cleanup.
* Keep the main thread responsive.
* Use background execution APIs appropriately.
* Avoid unnecessary multiple-process configurations.
* Monitor memory and CPU consumption.
* Handle process recreation correctly.
* Protect IPC interfaces.
* Test behavior under memory pressure.
* Use Android Studio Profiler and Perfetto for performance analysis.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Application Processes

1. Connect an Android device using ADB.
2. Launch an application.
3. Run `adb shell ps -A`.
4. Find the application process.
5. Record its PID and UID.
6. Inspect its process status.
7. Close the application and observe its process behavior.

### 🖆 Exercise: Observe Zygote

1. Connect an Android device through ADB.
2. Execute `adb shell ps -A | grep zygote`.
3. Identify available Zygote processes.
4. Launch a new application.
5. Observe application process creation.
6. Explain the role of Zygote.

### 🖆 Exercise: Create Multiple Application Processes

1. Create an Android application.
2. Add a Service component.
3. Configure the Service with `android:process=":background"`.
4. Launch the application.
5. Start the Service.
6. Inspect the application processes using ADB.
7. Compare the process names and PIDs.

### 🖆 Exercise: Inspect Memory Usage

1. Launch an Android application.
2. Execute `adb shell dumpsys meminfo com.example.app`.
3. Record the memory usage.
4. Perform memory-intensive operations.
5. Inspect memory usage again.
6. Use Android Studio Profiler to investigate allocations.

### 🖆 Exercise: Test Process Recreation

1. Create an application with an Activity.
2. Store some temporary state in memory.
3. Navigate away from the application.
4. Simulate process termination in a development environment.
5. Return to the application.
6. Observe Activity recreation.
7. Implement state restoration.
8. Repeat the test.

### 🖆 Exercise: Observe Low-Memory Behavior

1. Monitor application processes.
2. Open several applications.
3. Observe memory consumption.
4. Inspect process importance.
5. Review system logs.
6. Investigate process termination behavior.
7. Document how Android prioritizes application processes.

# 🗁 Key Takeaways

* Android applications normally execute inside Linux processes.
* Zygote creates application processes using process forking.
* ART provides the application execution environment.
* Each process has its own PID, memory space, and threads.
* Android supports multiple processes for one application.
* Linux UIDs, filesystem permissions, and SELinux provide process isolation.
* Android assigns process importance according to application state.
* Foreground processes generally have higher importance than cached processes.
* lmkd helps reclaim memory by terminating eligible processes.
* Android may recreate terminated application processes.
* In-memory data is lost when a process terminates.
* IPC mechanisms allow controlled communication between processes.
* ADB and Android Studio Profiler help inspect process behavior.

# 🗁 Knowledge Check

1. What is an Android application process?
2. What is the role of Zygote?
3. How does Zygote create application processes?
4. What is the responsibility of ART?
5. What is the difference between PID and TID?
6. What is the default Android application process?
7. How can an application component run in a separate process?
8. Why does Android isolate application processes?
9. What are foreground, visible, service, and cached processes?
10. What is the role of lmkd?
11. Why can Android terminate cached processes?
12. What happens to in-memory objects when a process terminates?
13. How does Android recreate an application process?
14. What is the difference between Activity lifecycle and process lifecycle?
15. Why should applications not depend on `onTerminate()`?
16. What is IPC?
17. How can ADB inspect application memory usage?
18. Why is process recreation important for Android application design?

**You are ready to move on when:** you can explain how Android creates and isolates application processes, understand Zygote and ART, identify process importance levels, inspect processes using ADB, and design applications that correctly handle process termination and recreation.
