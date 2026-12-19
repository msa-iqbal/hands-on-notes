# Android Runtime

The Android Runtime is the execution environment responsible for running Android application code. It provides the virtual machine, core libraries, memory management, garbage collection, and runtime services required by applications.

Modern Android primarily uses **Android Runtime (ART)** to execute applications. ART replaced the older Dalvik virtual machine beginning with Android 5.0.

Understanding ART is essential for understanding how Android applications execute, how bytecode is processed, and how application performance and memory are managed.

# 🗁 What Is Android Runtime?

Android Runtime (ART) is the managed runtime environment used by Android applications.

Its responsibilities include:

* Executing application bytecode.
* Compiling application code into machine code.
* Managing application memory.
* Performing garbage collection.
* Providing core Java and Android runtime libraries.
* Supporting application process execution.
* Enforcing runtime isolation through process and security boundaries.

Android applications are commonly developed using Kotlin or Java. Their source code is compiled into JVM-compatible bytecode and packaged into DEX files for Android execution.

ART executes this application code within the Android operating environment.

# 🗁 Android Runtime Architecture

ART works with several components to execute an Android application.

The main components include:

* DEX bytecode.
* ART virtual machine.
* Ahead-of-time compilation.
* Just-in-time compilation.
* Profile-guided optimization.
* Garbage collector.
* Core runtime libraries.

### 🖆 Runtime architecture diagram

```mermaid
flowchart TD
    A[Kotlin or Java Source Code] --> B[Kotlin or Java Compiler]
    B --> C[JVM Bytecode]
    C --> D[D8 or R8]
    D --> E[DEX Bytecode]
    E --> F[Android Application Package]
    F --> G[ART Runtime]
    G --> H[Execution and Compilation]
    H --> I[Native Machine Code]
    G --> J[Garbage Collection]
    G --> K[Core Runtime Libraries]
```

The diagram represents a simplified build and execution pipeline. Android build tools may perform additional transformations, optimization, and packaging steps.

# 🗁 Dalvik Virtual Machine

Dalvik was the original Android virtual machine used before ART.

It was designed specifically for Android devices with limited memory and processing resources.

### 🖆 Dalvik characteristics

* Executed Dalvik Executable (DEX) bytecode.
* Used a register-based virtual machine architecture.
* Applied just-in-time compilation in later Android versions.
* Used a process-per-application execution model.
* Was optimized for mobile hardware constraints.

### 🖆 Dalvik execution model

Dalvik applications were packaged using DEX bytecode.

The Dalvik virtual machine interpreted or compiled bytecode during application execution, depending on the Android version.

```mermaid
flowchart TD
    A[Application Source Code] --> B[Compiler]
    B --> C[DEX Bytecode]
    C --> D[Dalvik Virtual Machine]
    D --> E[Interpretation or JIT Compilation]
    E --> F[CPU Execution]
```

### 🖆 Limitations of Dalvik

Dalvik's execution model had limitations that motivated the development of ART.

Important considerations included:

* Runtime compilation overhead.
* Application startup costs.
* Garbage collection pauses.
* Execution performance under certain workloads.
* Optimization opportunities across application execution.

ART introduced a different compilation and execution strategy to improve application performance.

# 🗁 Android Runtime (ART)

ART is the modern Android application runtime.

It was introduced as an experimental runtime in Android 4.4 and became the default runtime in Android 5.0.

ART supports multiple execution and compilation techniques.

### 🖆 ART characteristics

* Supports ahead-of-time compilation.
* Supports just-in-time compilation.
* Uses profile-guided optimization.
* Provides garbage collection.
* Supports debugging and runtime instrumentation.
* Executes DEX bytecode.
* Uses optimized runtime libraries.

### 🖆 ART execution model

```mermaid
flowchart TD
    A[Android Application] --> B[DEX Bytecode]
    B --> C[ART Runtime]
    C --> D{Execution Strategy}
    D --> E[Interpreter]
    D --> F[JIT Compiler]
    D --> G[AOT Compiled Code]
    E --> H[CPU Execution]
    F --> H
    G --> H
    C --> I[Garbage Collector]
    C --> J[Runtime Libraries]
```

ART chooses execution strategies according to runtime requirements, available compilation information, and optimization profiles.

# 🗁 DEX Bytecode

DEX stands for Dalvik Executable.

It is the bytecode format used by Android applications.

Android build tools transform compiled application code into DEX files that ART can execute.

### 🖆 DEX file characteristics

* Designed for Android application execution.
* Uses a register-based instruction format.
* Stores class and method information.
* Contains references to strings and types.
* Supports multiple DEX files in large applications.
* Uses a compact representation suitable for mobile applications.

### 🖆 DEX files inside an APK

An Android application package may contain one or more DEX files.

A simplified APK structure:

```text
application.apk
├── AndroidManifest.xml
├── classes.dex
├── classes2.dex
├── resources.arsc
├── res/
├── assets/
├── lib/
└── META-INF/
```

`classes.dex` normally contains the primary application bytecode.

Additional DEX files may be included when an application contains more code than can be represented in a single DEX file.

### 🖆 Inspecting DEX files

Android build tools can inspect and disassemble DEX bytecode.

For example, using `dexdump` from Android build tools:

```bash
dexdump classes.dex
```

The output contains information about classes, methods, and DEX instructions.

# 🗁 Ahead-of-Time Compilation (AOT)

Ahead-of-time compilation converts application bytecode into native machine code before the code is executed.

ART can use AOT compilation to reduce the amount of runtime compilation required.

### 🖆 AOT compilation process

```mermaid
flowchart TD
    A[DEX Bytecode] --> B[ART Compiler]
    B --> C[Native Machine Code]
    C --> D[Compiled Application Code]
    D --> E[Application Execution]
```

### 🖆 Benefits of AOT

* Reduces interpretation overhead.
* Can improve execution performance.
* Reduces compilation work during application execution.
* Can improve performance for frequently executed code.

### 🖆 Limitations of AOT

* Requires compilation resources.
* Can increase storage requirements.
* May compile code that is rarely executed.
* Compilation can consume CPU time and battery power.

Modern ART uses compilation strategies that balance execution performance, storage, and compilation cost.

# 🗁 Just-in-Time Compilation (JIT)

Just-in-time compilation converts bytecode into native machine code while the application is running.

ART introduced a JIT compiler in Android 7.0.

The runtime can identify frequently executed methods and compile them to improve performance.

### 🖆 JIT compilation process

```mermaid
flowchart TD
    A[DEX Bytecode] --> B[ART Interpreter]
    B --> C[Application Execution]
    C --> D[Runtime Profiling]
    D --> E{Frequently Executed Code?}
    E -->|Yes| F[JIT Compiler]
    E -->|No| B
    F --> G[Native Machine Code]
    G --> H[Optimized Execution]
```

### 🖆 Benefits of JIT

* Compiles code based on actual execution behavior.
* Avoids compiling every method in advance.
* Reduces unnecessary compilation.
* Allows optimization based on runtime profiling.

### 🖆 Limitations of JIT

* Compilation consumes CPU resources.
* Initial execution may involve interpretation overhead.
* Compilation activity can affect startup and runtime performance.

# 🗁 Profile-Guided Optimization

Profile-guided optimization uses information about application execution to determine which code should receive additional compilation and optimization.

ART collects execution profiles to identify frequently used methods and code paths.

These profiles can guide later compilation operations.

### 🖆 Profile-guided optimization process

```mermaid
flowchart TD
    A[Application Installation] --> B[Application Execution]
    B --> C[Runtime Profiling]
    C --> D[Profile Data]
    D --> E[ART Compilation]
    E --> F[Optimized Application Code]
    F --> G[Improved Future Execution]
```

### 🖆 Benefits

* Prioritizes frequently executed methods.
* Avoids unnecessary compilation.
* Balances startup performance and runtime performance.
* Can reduce compilation overhead.
* Helps ART optimize application behavior based on real usage.

Profile-guided optimization is particularly useful because application execution patterns differ between applications and users.

# 🗁 ART Compilation Modes

ART can use different compilation strategies depending on Android version, device configuration, installation state, and runtime profiling information.

Common compilation concepts include:

| Compilation strategy | Description |
|---|---|
| Interpretation | Executes bytecode through the runtime interpreter |
| JIT | Compiles selected code while the application runs |
| AOT | Compiles code before execution |
| Profile-guided compilation | Uses execution profiles to guide optimization |

### 🖆 Compilation strategy comparison

| Feature | JIT | AOT |
|---|---|---|
| Compilation time | Runtime | Before execution |
| Runtime compilation overhead | Present | Usually reduced |
| Profile-based optimization | Supported | Supported |
| Compilation resource usage | During execution | During compilation |
| Storage requirements | Depends on compiled code | Can increase due to native code |

Modern ART combines these approaches rather than relying exclusively on one compilation strategy.

# 🗁 Garbage Collection

Garbage collection (GC) is the automatic process of identifying and reclaiming memory occupied by objects that are no longer reachable.

Android applications commonly allocate objects in the managed heap.

ART's garbage collector manages this memory.

### 🖆 Garbage collection example

Consider the following Kotlin code:

```kotlin
fun createUser() {
    val user = User("Iqbal")
}
```

When `createUser()` finishes, the local reference is no longer available.

If the object has no other reachable references, it may eventually become eligible for garbage collection.

### 🖆 Garbage collection process

```mermaid
flowchart TD
    A[Application Allocates Objects] --> B[Managed Heap]
    B --> C[Garbage Collector]
    C --> D[Identify Reachable Objects]
    D --> E[Identify Unreachable Objects]
    E --> F[Reclaim Eligible Memory]
    F --> G[Available Heap Memory]
```

### 🖆 Garbage collection responsibilities

* Identify reachable objects.
* Identify unreachable objects.
* Reclaim memory.
* Manage heap allocation.
* Maintain runtime memory consistency.
* Reduce memory pressure.

### 🖆 Garbage collection and application performance

Garbage collection requires CPU resources and may affect application responsiveness.

Android applications should avoid unnecessary object allocation, especially in frequently executed code.

Useful practices include:

* Reuse objects when appropriate.
* Avoid unnecessary temporary allocations.
* Release references to objects that are no longer needed.
* Avoid memory leaks.
* Use efficient data structures.
* Profile memory allocation behavior.

Garbage collection does not eliminate memory leaks. Objects that remain reachable through unintended references cannot be reclaimed.

# 🗁 Android Heap Memory

The managed heap is the memory area where ART manages Java and Kotlin objects.

Each Android application normally has its own process and managed heap.

### 🖆 Heap characteristics

* Stores managed objects.
* Supports automatic memory management.
* Is managed by ART.
* Has device- and application-dependent limits.
* Can grow and shrink according to runtime behavior and memory pressure.

### 🖆 Heap allocation example

```kotlin
data class Employee(
    val id: Int,
    val name: String
)

fun main() {
    val employee = Employee(
        id = 101,
        name = "Iqbal"
    )
}
```

The `Employee` instance is a managed object allocated in the application's memory space.

The runtime tracks references to the object and determines when its memory can be reclaimed.

# 🗁 ART and Native Code

Android applications can execute both managed code and native code.

Managed code is typically written in Kotlin or Java and executed by ART.

Native code is commonly written in C or C++ and compiled for the device's CPU architecture.

Android supports native development through the Android Native Development Kit (NDK).

### 🖆 Managed and native execution

```mermaid
flowchart TD
    A[Android Application] --> B[Managed Code]
    A --> C[Native Code]
    B --> D[ART Runtime]
    D --> E[Managed Execution]
    C --> F[Native Libraries]
    F --> G[Native Execution]
    E --> H[Application Process]
    G --> H
```

### 🖆 Managed code

Managed code benefits from:

* Automatic memory management.
* Runtime type information.
* Runtime exception handling.
* ART execution and optimization.

### 🖆 Native code

Native code provides:

* Direct access to native system libraries.
* Performance-sensitive implementation options.
* Integration with existing C and C++ libraries.
* Access to platform capabilities through native interfaces.

Native code requires explicit memory-management practices and careful handling of memory safety.

# 🗁 Core Runtime Libraries

Android provides core libraries that support application development and runtime execution.

These libraries provide common programming capabilities.

Examples include:

* Collections.
* Input and output.
* File operations.
* Networking.
* Concurrency.
* Reflection.
* Date and time operations.
* Utility classes.

Kotlin applications also use the Kotlin standard library.

### 🖆 Runtime library relationship

```mermaid
flowchart TD
    A[Android Application] --> B[Kotlin or Java APIs]
    B --> C[Core Runtime Libraries]
    C --> D[ART Runtime]
    D --> E[Android Framework APIs]
    E --> F[Android System Services]
```

The exact library and framework implementation depends on the Android version and API level.

# 🗁 Runtime Process and Application Isolation

Android normally executes each application in its own Linux process.

ART runs inside the application's process and manages its managed code execution.

The Android application sandbox provides process and permission boundaries between applications.

### 🖆 Application runtime isolation

```mermaid
flowchart TD
    A[Android Operating System] --> B[Application Process A]
    A --> C[Application Process B]
    A --> D[Application Process C]
    B --> E[ART Instance]
    C --> F[ART Instance]
    D --> G[ART Instance]
    E --> H[Application A]
    F --> I[Application B]
    G --> J[Application C]
```

Each application process has its own runtime state and managed heap.

Android may use process sharing in specialized configurations, but ordinary applications are isolated by default.

# 🗁 ART and Application Startup

When Android launches an application, the system prepares an application process and initializes the runtime environment needed to execute its code.

A simplified startup sequence is:

```mermaid
sequenceDiagram
    participant U as User
    participant L as Launcher
    participant AMS as Activity Manager
    participant Z as Zygote
    participant ART as ART Runtime
    participant APP as Application

    U->>L: Tap application icon
    L->>AMS: Request application launch
    AMS->>Z: Request application process
    Z->>Z: Fork application process
    Z-->>AMS: Return process information
    AMS->>ART: Initialize application execution
    ART->>APP: Load application classes
    APP->>APP: Initialize Application object
    APP->>APP: Create launcher Activity
```

This is a simplified model. Actual startup involves additional system services, framework initialization, class loading, resource initialization, and lifecycle callbacks.

# 🗁 Android Runtime Performance

ART performance depends on several factors.

Important factors include:

* Compilation strategy.
* Application startup behavior.
* Memory allocation.
* Garbage collection.
* CPU architecture.
* Code execution patterns.
* Runtime profiling.
* Native library performance.
* Background workload.

### 🖆 Performance optimization practices

**Reduce unnecessary allocations**

Avoid creating unnecessary objects inside frequently executed loops.

**Optimize frequently executed methods**

Use profiling tools to identify expensive methods and execution paths.

**Avoid memory leaks**

Ensure that objects do not retain references to Activities, Views, or other resources longer than necessary.

**Use efficient data structures**

Select collections and algorithms appropriate for the workload.

**Measure before optimizing**

Use Android Studio profiling tools and runtime diagnostics to identify actual bottlenecks.

# 🗁 Inspecting Android Runtime Information

Android provides debugging and diagnostic tools that help developers inspect application processes and runtime behavior.

### 🖆 Check running application processes

Using ADB:

```bash
adb shell ps -A
```

Filter for a specific package:

```bash
adb shell ps -A | grep com.example.app
```

### 🖆 Inspect application memory

```bash
adb shell dumpsys meminfo com.example.app
```

This reports memory information for the specified application.

### 🖆 Inspect runtime and system logs

```bash
adb logcat
```

Filter logs by process ID:

```bash
adb logcat --pid=12345
```

Replace `12345` with the application's actual process ID.

### 🖆 Inspect package information

```bash
adb shell dumpsys package com.example.app
```

These commands help investigate process behavior, memory consumption, and runtime-related application problems.

# 🗁 ART vs Dalvik

| Feature | Dalvik | ART |
|---|---|---|
| Runtime role | Android virtual machine | Android runtime |
| Bytecode format | DEX | DEX |
| Execution model | Interpretation and JIT in later versions | Interpretation, JIT, and AOT |
| Compilation strategy | Primarily JIT in later versions | Hybrid compilation |
| Profile-guided optimization | Limited compared with modern ART | Supported |
| Garbage collection | Older GC implementations | Modern GC implementations |
| Android usage | Older Android versions | Modern Android versions |

ART evolved from the Android runtime architecture to provide more flexible compilation and optimization strategies.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect application memory

1. Connect an Android device or start an emulator.
2. Install an application.
3. Launch the application.
4. Identify its package name.
5. Inspect its process information.
6. Run the memory inspection command.
7. Observe the managed heap and other memory categories.

```bash
adb shell ps -A | grep com.example.app
adb shell dumpsys meminfo com.example.app
```

### 🖆 Exercise: Observe application startup

1. Force-stop an application.
2. Start logcat.
3. Launch the application.
4. Observe process creation and application initialization.
5. Identify relevant Activity Manager and ART messages.

```bash
adb shell am force-stop com.example.app
adb logcat
```

### 🖆 Exercise: Explore DEX files

1. Build a simple Android application.
2. Generate a release APK.
3. Inspect the APK contents.
4. Locate `classes.dex`.
5. Use DEX inspection tools to examine compiled classes and methods.

### 🖆 Exercise: Investigate memory allocation

1. Create an application that allocates multiple objects.
2. Use Android Studio's Memory Profiler.
3. Observe heap allocation.
4. Trigger garbage collection through the profiling interface.
5. Compare memory usage before and after collection.

# 🗁 Key Takeaways

* Android Runtime (ART) executes Android application code.
* ART replaced Dalvik as the default Android runtime in Android 5.0.
* Android applications are packaged using DEX bytecode.
* ART supports interpretation, JIT compilation, and AOT compilation.
* Profile-guided optimization helps prioritize frequently executed code.
* Garbage collection automatically reclaims eligible managed objects.
* ART manages the application heap and runtime execution.
* Android supports both managed and native code.
* Each ordinary application process has its own runtime state and memory space.
* ADB and Android Studio provide tools for investigating runtime behavior.

# 🗁 Knowledge Check

1. What is Android Runtime (ART)?
2. Why did Android replace Dalvik with ART?
3. What is DEX bytecode?
4. What is the difference between JIT and AOT compilation?
5. How does profile-guided optimization work?
6. What is the purpose of garbage collection?
7. What is the Android managed heap?
8. How does ART execute native code?
9. Why does each application normally have its own runtime process?
10. Which ADB command can inspect application memory?

**You are ready to move on when:** you can explain how Kotlin or Java application code becomes DEX bytecode, how ART executes and optimizes that code, and how memory management works inside an Android application process.
