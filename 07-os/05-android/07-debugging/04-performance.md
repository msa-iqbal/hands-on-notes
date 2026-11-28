# Android Performance Optimization

Android performance optimization is the process of improving application responsiveness, execution efficiency, memory usage, battery consumption, and resource utilization.

A well-optimized Android application should start quickly, respond smoothly to user interactions, render frames consistently, and use system resources efficiently.

Android developers use profiling tools, performance metrics, system diagnostics, and code optimization techniques to identify and eliminate performance bottlenecks.

# 🗁 Understanding Android Performance

Application performance depends on several interacting components:

* CPU utilization.
* Memory consumption.
* UI rendering.
* Network communication.
* Database operations.
* Storage access.
* Background execution.
* Battery consumption.
* Application startup time.

Performance problems can affect user experience even when an application does not crash.

### 🖆 Performance optimization objectives

* Reduce application startup time.
* Improve UI responsiveness.
* Minimize dropped frames.
* Reduce unnecessary CPU operations.
* Optimize memory allocations.
* Prevent memory leaks.
* Improve database query efficiency.
* Reduce unnecessary network requests.
* Minimize battery consumption.
* Optimize background processing.

### 🖆 Android performance architecture

```mermaid
flowchart TD
    A[Android Application] --> B[CPU Performance]
    A --> C[Memory Performance]
    A --> D[UI Rendering]
    A --> E[Network Performance]
    A --> F[Storage Performance]
    A --> G[Battery Efficiency]
    B --> H[Application Performance]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
```

# 🗁 Android Performance Metrics

Performance metrics help developers measure application behavior and identify optimization opportunities.

### 🖆 Common performance metrics

| Metric | Description |
|---|---|
| Startup time | Time required to launch the application |
| Frame time | Time required to produce a frame |
| Frame rate | Number of rendered frames per second |
| CPU utilization | Amount of CPU resources consumed |
| Memory usage | Memory consumed by the application |
| Heap allocation | Objects allocated in managed memory |
| Network latency | Time required for network communication |
| Database latency | Time required to execute database operations |
| Battery consumption | Energy consumed during application activity |
| Jank | Visible stuttering caused by delayed frame presentation |

### 🖆 Frame rendering targets

Android interfaces commonly target 60 frames per second, corresponding to approximately 16.67 milliseconds per frame.

Higher-refresh-rate displays require shorter frame intervals.

| Refresh rate | Frame interval |
|---|---:|
| 60 Hz | 16.67 ms |
| 90 Hz | 11.11 ms |
| 120 Hz | 8.33 ms |
| 144 Hz | 6.94 ms |

These are display frame intervals, not guaranteed application rendering times.

### 🖆 Performance measurement cycle

```mermaid
flowchart TD
    A[Identify Performance Problem] --> B[Measure Baseline]
    B --> C[Profile Application]
    C --> D[Identify Bottleneck]
    D --> E[Optimize Implementation]
    E --> F[Measure Again]
    F --> G{Performance Improved?}
    G -->|No| C
    G -->|Yes| H[Regression Testing]
```

# 🗁 Android Studio Profiler

Android Studio Profiler provides tools for analyzing application resource consumption.

It helps developers understand how an application uses CPU, memory, and network resources.

### 🖆 Profiler capabilities

| Profiler | Purpose |
|---|---|
| CPU Profiler | Analyze CPU activity and method execution |
| Memory Profiler | Inspect memory usage and allocations |
| Network Profiler | Inspect supported network activity |
| Energy Profiler | Investigate energy-related behavior where supported |
| System Trace | Analyze scheduling, rendering, and system activity |

### 🖆 Opening Android Studio Profiler

1. Open the Android project.
2. Run the application on a supported device or emulator.
3. Open the Profiler tool window.
4. Select the target application process.
5. Choose the relevant profiling view.
6. Reproduce the performance problem.
7. Capture and analyze the profiling data.

### 🖆 Profiling workflow

```mermaid
flowchart TD
    A[Launch Application] --> B[Open Android Studio Profiler]
    B --> C[Select Application Process]
    C --> D[Choose Profiling Tool]
    D --> E[Reproduce Performance Problem]
    E --> F[Capture Profile]
    F --> G[Analyze Results]
    G --> H[Identify Bottleneck]
    H --> I[Optimize Code]
```

# 🗁 CPU Performance Optimization

CPU performance optimization focuses on reducing unnecessary computation and improving execution efficiency.

### 🖆 Common CPU performance problems

* Excessive computation.
* Inefficient algorithms.
* Unnecessary loops.
* Repeated object creation.
* Heavy operations on the main thread.
* Excessive background tasks.
* Inefficient data processing.
* Unnecessary polling.

### 🖆 CPU profiling

Android Studio CPU Profiler helps developers investigate method execution and CPU activity.

It can provide information about:

* Method execution.
* Thread activity.
* CPU utilization.
* Call stacks.
* Execution duration.
* Frequently executed code paths.

### 🖆 CPU profiling workflow

```mermaid
flowchart TD
    A[High CPU Utilization] --> B[Capture CPU Profile]
    B --> C[Inspect Thread Activity]
    C --> D[Find Expensive Methods]
    D --> E[Analyze Algorithms]
    E --> F[Reduce Unnecessary Computation]
    F --> G[Measure CPU Usage Again]
```

### 🖆 Example: Inefficient repeated calculation

```kotlin
fun calculateTotal(items: List<Int>): Int {

    var total = 0

    for (item in items) {
        total += item
    }

    return total
}
```

For a simple sum, Kotlin provides a concise collection operation:

```kotlin
fun calculateTotal(items: List<Int>): Int {
    return items.sum()
}
```

The second implementation improves readability, but it should not automatically be assumed to be faster. Profile the actual workload before choosing an optimization.

### 🖆 CPU optimization techniques

* Choose efficient algorithms.
* Avoid unnecessary repeated calculations.
* Reduce redundant work.
* Use appropriate data structures.
* Avoid excessive object creation.
* Batch operations when appropriate.
* Profile before optimizing.
* Keep expensive computation off the main thread.

# 🗁 Memory Performance Optimization

Memory optimization reduces unnecessary memory consumption and helps prevent memory-related failures.

Android applications use managed memory for Java and Kotlin objects and may also allocate native memory.

### 🖆 Common memory problems

* Memory leaks.
* Large object allocations.
* Excessive image memory usage.
* Unbounded collections.
* Unnecessary object retention.
* Excessive caching.
* Repeated allocations.
* Large temporary objects.

### 🖆 Memory management overview

```mermaid
flowchart TD
    A[Application Allocates Object] --> B[Object Added to Heap]
    B --> C[Application Uses Object]
    C --> D{Object Still Reachable?}
    D -->|Yes| E[Object Remains Available]
    D -->|No| F[Eligible for Garbage Collection]
    F --> G[Memory Can Be Reclaimed]
```

### 🖆 Memory Profiler

Android Studio Memory Profiler helps inspect:

* Heap usage.
* Object allocations.
* Retained objects.
* Garbage collection.
* Heap dumps.
* Memory usage over time.

### 🖆 Capturing a heap dump

1. Open Android Studio Profiler.
2. Select the application process.
3. Open Memory Profiler.
4. Reproduce the memory problem.
5. Capture a heap dump.
6. Inspect object instances and references.
7. Identify unexpectedly retained objects.
8. Correct the ownership or lifecycle problem.

### 🖆 Memory optimization techniques

* Release unnecessary references.
* Avoid retaining destroyed Activity instances.
* Use appropriate image sizes.
* Limit cache growth.
* Avoid unnecessary allocations.
* Use efficient collection structures.
* Close resources that require explicit cleanup.
* Inspect retained objects with heap dumps.

# 🗁 Memory Leak Detection

A memory leak occurs when an object remains reachable even though the application no longer needs it.

Garbage collection cannot reclaim an object while it remains reachable through references.

### 🖆 Common Android memory leak causes

* Static references to Activities.
* Long-lived callbacks retaining UI components.
* Unregistered listeners.
* Unmanaged observers.
* Incorrect lifecycle handling.
* Long-lived objects retaining short-lived contexts.
* Background operations retaining obsolete UI references.

### 🖆 Example of a problematic reference

```kotlin
object SessionManager {

    var activity: Activity? = null
}
```

A singleton can outlive an Activity. Retaining an Activity in this way can prevent the Activity from being collected.

### 🖆 Better approach

Store application-level information in an appropriate application context or use lifecycle-aware references rather than retaining Activity instances unnecessarily.

### 🖆 Leak investigation workflow

```mermaid
flowchart TD
    A[Memory Usage Increases] --> B[Capture Heap Dump]
    B --> C[Inspect Retained Objects]
    C --> D[Find Reference Chain]
    D --> E[Identify Long-Lived Owner]
    E --> F[Correct Reference Management]
    F --> G[Repeat Memory Test]
```

# 🗁 Garbage Collection

Garbage collection automatically reclaims managed memory occupied by objects that are no longer reachable.

Android uses a managed runtime to perform memory management.

### 🖆 Garbage collection concepts

| Concept | Description |
|---|---|
| Heap | Memory area used for object allocation |
| Allocation | Reserving memory for an object |
| Reachability | Whether an object can be accessed through references |
| Garbage collection | Reclaiming memory from unreachable objects |
| Heap dump | Snapshot of managed heap objects and references |

### 🖆 Garbage collection and performance

Frequent or expensive memory allocation can increase garbage collection activity.

This may contribute to:

* CPU overhead.
* Increased memory pressure.
* Frame delays.
* Temporary application pauses, depending on runtime behavior.

### 🖆 Memory optimization practices

* Avoid unnecessary temporary objects.
* Reuse expensive resources where appropriate.
* Avoid excessive string creation in performance-sensitive loops.
* Use efficient collection operations.
* Investigate allocation hotspots.
* Avoid manually invoking garbage collection as a routine optimization strategy.

# 🗁 UI Rendering Performance

UI rendering performance determines how smoothly an application displays visual updates.

Android must process UI work and produce frames within the available display frame interval.

### 🖆 Android UI rendering pipeline

```mermaid
flowchart TD
    A[User Interaction or State Change] --> B[Application UI Logic]
    B --> C[Measure and Layout]
    C --> D[Draw Operations]
    D --> E[RenderThread and GPU Work]
    E --> F[Frame Composition]
    F --> G[Display]
```

The exact rendering pipeline depends on the Android version, UI framework, hardware, and rendering configuration.

### 🖆 Common rendering problems

* Excessive layout complexity.
* Unnecessary UI updates.
* Expensive drawing operations.
* Large image decoding operations.
* Excessive recomposition.
* Heavy calculations during rendering.
* Main-thread blocking.
* Overdraw.

### 🖆 UI optimization techniques

* Simplify view hierarchies.
* Avoid unnecessary layout passes.
* Reduce expensive drawing operations.
* Load images asynchronously.
* Avoid blocking UI updates.
* Use efficient scrolling components.
* Profile actual frame rendering behavior.
* Reduce unnecessary state changes.

# 🗁 Understanding Jank

Jank refers to visible stuttering or uneven frame delivery.

It occurs when frames are delayed or missed relative to the display's refresh schedule.

### 🖆 Common causes

* Long-running main-thread operations.
* Expensive layout calculations.
* Excessive drawing.
* Large image processing operations.
* Garbage collection overhead.
* CPU contention.
* Rendering bottlenecks.

### 🖆 Jank investigation

```mermaid
flowchart TD
    A[Visible UI Stuttering] --> B[Capture System Trace]
    B --> C[Inspect Frame Timeline]
    C --> D[Identify Delayed Frame]
    D --> E[Inspect Main Thread]
    E --> F[Inspect RenderThread and GPU]
    F --> G[Find Bottleneck]
    G --> H[Optimize Rendering Work]
    H --> I[Measure Again]
```

### 🖆 Frame timing

For a 60 Hz display, the display refresh interval is approximately 16.67 milliseconds.

If application work cannot produce frames within the required timing, visible stuttering may occur.

# 🗁 Overdraw Optimization

Overdraw occurs when the same screen pixels are drawn multiple times during a frame.

Excessive overdraw can increase GPU workload.

### 🖆 Example of overdraw

A screen may contain:

* A background.
* A parent container background.
* A child container background.
* A foreground image.
* An overlay.

If several layers cover the same pixels, those pixels may be rendered repeatedly.

### 🖆 Reducing overdraw

* Remove unnecessary backgrounds.
* Avoid redundant overlapping views.
* Simplify nested layouts.
* Use appropriate clipping.
* Avoid unnecessary opaque layers.
* Inspect rendering behavior using Android development tools.

### 🖆 Overdraw visualization

```mermaid
flowchart TD
    A[Screen Rendering] --> B[Background Layer]
    B --> C[Parent View]
    C --> D[Child View]
    D --> E[Overlay]
    E --> F[Final Display]
```

The diagram illustrates overlapping rendering layers rather than a requirement that every layer always causes overdraw.

# 🗁 Application Startup Optimization

Application startup performance measures how quickly an application becomes usable after launch.

Slow startup can negatively affect the first impression and overall user experience.

### 🖆 Startup types

| Startup type | Description |
|---|---|
| Cold start | Application process must be created |
| Warm start | Existing process is reused, but the Activity may need recreation |
| Hot start | Existing process and Activity are reused |

### 🖆 Startup phases

```mermaid
flowchart TD
    A[User Launches Application] --> B[Create or Reuse Process]
    B --> C[Initialize Application]
    C --> D[Create Activity]
    D --> E[Inflate or Compose UI]
    E --> F[First Frame]
    F --> G[Application Becomes Interactive]
```

### 🖆 Common startup problems

* Heavy Application initialization.
* Synchronous database operations.
* Blocking network requests.
* Excessive dependency initialization.
* Unnecessary work before the first frame.
* Large asset loading.
* Expensive dependency injection setup.

### 🖆 Startup optimization techniques

* Defer nonessential initialization.
* Avoid synchronous network operations.
* Minimize work in `Application.onCreate()`.
* Initialize expensive components lazily when appropriate.
* Use background execution for suitable operations.
* Reduce unnecessary dependencies.
* Measure startup using Android benchmarking tools.

### 🖆 Android startup measurement

Android provides Macrobenchmark capabilities for measuring application startup and other user-facing performance scenarios.

Startup metrics can include:

* Time to initial display.
* Time to fully drawn.
* Frame timing.
* Startup-related trace information.

# 🗁 Network Performance Optimization

Network performance affects how quickly an application communicates with remote services.

Slow network operations can delay user interactions and increase resource consumption.

### 🖆 Common network problems

* High network latency.
* Large response payloads.
* Excessive requests.
* Repeated polling.
* Poor connection handling.
* Inefficient serialization.
* Unnecessary data transfers.
* Missing caching strategies.

### 🖆 Network optimization techniques

* Reduce unnecessary requests.
* Use pagination for large datasets.
* Compress suitable payloads.
* Cache reusable responses.
* Avoid duplicate requests.
* Use appropriate connection timeouts.
* Support request cancellation.
* Perform network operations asynchronously.
* Prefer efficient response formats.
* Use appropriate retry policies.

### 🖆 Network request workflow

```mermaid
flowchart TD
    A[User Requests Data] --> B[Check Local Cache]
    B --> C{Valid Cached Data?}
    C -->|Yes| D[Display Cached Data]
    C -->|No| E[Send Network Request]
    E --> F[Receive Response]
    F --> G[Validate Response]
    G --> H[Update Local Data]
    H --> I[Display Result]
```

# 🗁 Database Performance Optimization

Database performance affects how quickly an application reads, writes, updates, and deletes persistent data.

Inefficient database operations can create unnecessary CPU, storage, and UI delays.

### 🖆 Common database problems

* Missing indexes.
* Inefficient queries.
* Repeated database access.
* Large result sets.
* Unnecessary transactions.
* Excessive writes.
* Database operations on the main thread.
* Inefficient object mapping.

### 🖆 Database optimization techniques

* Add indexes for frequently queried columns.
* Inspect query execution plans where supported.
* Use pagination.
* Avoid loading unnecessary columns.
* Batch related operations.
* Use transactions appropriately.
* Avoid repeated queries inside loops.
* Perform database operations off the main thread.
* Profile actual database workloads.

### 🖆 Example: Avoiding repeated database queries

Inefficient approach:

```kotlin
for (userId in userIds) {
    repository.getUser(userId)
}
```

If every call performs a separate database query, this can create unnecessary database overhead.

A better design may use a single batch query:

```kotlin
repository.getUsers(userIds)
```

The repository should implement an efficient query that retrieves the required records together.

# 🗁 Battery Performance Optimization

Battery optimization reduces unnecessary energy consumption.

Applications consume energy through CPU activity, network communication, sensors, location services, and background processing.

### 🖆 Common battery problems

* Frequent background tasks.
* Excessive network polling.
* Continuous location updates.
* Unnecessary wake locks.
* High-frequency sensor access.
* Excessive CPU activity.
* Unnecessary synchronization.
* Repeated resource initialization.

### 🖆 Battery optimization techniques

* Schedule deferrable work appropriately.
* Avoid unnecessary background execution.
* Batch network operations when suitable.
* Use location updates at appropriate intervals.
* Release resources when they are no longer needed.
* Avoid unnecessary wake locks.
* Stop sensor updates when they are not required.
* Respect system background execution restrictions.

### 🖆 Battery consumption workflow

```mermaid
flowchart TD
    A[High Battery Consumption] --> B[Collect Energy Diagnostics]
    B --> C[Inspect CPU Activity]
    C --> D[Inspect Network Activity]
    D --> E[Inspect Background Work]
    E --> F[Inspect Sensors and Wake Locks]
    F --> G[Identify Unnecessary Activity]
    G --> H[Optimize Resource Usage]
```

# 🗁 Background Processing Optimization

Background processing allows applications to perform work without blocking the user interface.

Android provides several mechanisms for background execution.

### 🖆 Common background execution options

| Mechanism | Typical use |
|---|---|
| Kotlin Coroutines | Asynchronous application operations |
| WorkManager | Deferrable and persistent background work |
| Foreground Service | User-noticeable ongoing operations |
| JobScheduler | System-scheduled background jobs |
| AlarmManager | Time-based scheduling |
| ExecutorService | Managed thread-based execution |

### 🖆 Choosing the correct mechanism

Use the execution mechanism that matches the task's lifecycle and system requirements.

Examples:

* Use coroutines for structured asynchronous work.
* Use WorkManager for deferrable persistent work.
* Use foreground services for qualifying ongoing user-visible tasks.
* Use AlarmManager for appropriate time-based scheduling.
* Avoid creating unmanaged threads for routine application work.

### 🖆 Background execution flow

```mermaid
flowchart TD
    A[Background Task Required] --> B{Task Requirements}
    B -->|Persistent Deferrable Work| C[WorkManager]
    B -->|Ongoing User-Visible Work| D[Foreground Service]
    B -->|Time-Based Scheduling| E[AlarmManager]
    B -->|Application Async Work| F[Coroutines or Executor]
    C --> G[System Execution]
    D --> G
    E --> G
    F --> G
```

# 🗁 Jetpack Compose Performance Optimization

Jetpack Compose uses a declarative UI model based on state and recomposition.

Performance optimization involves reducing unnecessary recomposition, avoiding expensive calculations during composition, and managing state efficiently.

### 🖆 Common Compose performance problems

* Unnecessary recomposition.
* Expensive calculations inside composables.
* Unstable parameters.
* Large composable functions.
* Incorrect state ownership.
* Excessive object allocation.
* Inefficient lazy list item keys.
* Unnecessary state reads.

### 🖆 Example: Remembering expensive calculations

Less efficient implementation:

```kotlin
@Composable
fun UserScreen(users: List<User>) {

    val activeUsers = users.filter {
        it.isActive
    }

    Text("Active users: ${activeUsers.size}")
}
```

The filtering operation may be repeated whenever the composable recomposes.

An alternative:

```kotlin
@Composable
fun UserScreen(users: List<User>) {

    val activeUsers = remember(users) {
        users.filter { it.isActive }
    }

    Text("Active users: ${activeUsers.size}")
}
```

`remember` retains the calculated value while the key remains unchanged.

For more complex state-driven calculations, other approaches may be more appropriate.

### 🖆 Compose optimization techniques

* Use stable state ownership.
* Avoid unnecessary state changes.
* Use `remember` for appropriate retained calculations.
* Use `derivedStateOf` when derived state can reduce unnecessary updates.
* Provide stable keys in lazy lists.
* Avoid expensive work during composition.
* Use `remember` and `rememberSaveable` according to their different persistence requirements.
* Profile recomposition rather than assuming it is a problem.

### 🖆 Lazy list example

```kotlin
@Composable
fun UserList(users: List<User>) {

    LazyColumn {

        items(
            items = users,
            key = { user -> user.id }
        ) { user ->

            Text(user.name)
        }
    }
}
```

Stable item keys help Compose identify list items across updates.

# 🗁 Image Loading Optimization

Images can consume significant memory and processing resources.

Loading large images without appropriate scaling can create memory pressure.

### 🖆 Common image loading problems

* Loading original-resolution images unnecessarily.
* Decoding images on the main thread.
* Keeping too many images in memory.
* Repeated image decoding.
* Missing cache strategies.
* Excessive image transformations.

### 🖆 Image optimization techniques

* Load images at the required display size.
* Use an appropriate image format.
* Decode images asynchronously.
* Cache reusable image results.
* Use image-loading libraries when appropriate.
* Avoid retaining unnecessary bitmap references.
* Use thumbnails for large image collections.

### 🖆 Image loading workflow

```mermaid
flowchart TD
    A[Image Requested] --> B[Check Memory Cache]
    B --> C{Image Available?}
    C -->|Yes| D[Display Cached Image]
    C -->|No| E[Check Disk Cache]
    E --> F{Image Available?}
    F -->|Yes| G[Decode Image]
    F -->|No| H[Download Image]
    H --> I[Cache Image]
    I --> G
    G --> D
```

# 🗁 Android Performance Testing

Performance testing evaluates application behavior under different conditions.

It helps developers identify regressions and verify optimization results.

### 🖆 Performance testing categories

| Test type | Purpose |
|---|---|
| Startup testing | Measure application launch time |
| UI performance testing | Measure rendering and frame behavior |
| CPU testing | Evaluate processor utilization |
| Memory testing | Measure memory consumption |
| Network testing | Evaluate communication latency and throughput |
| Battery testing | Investigate energy consumption |
| Stress testing | Evaluate behavior under heavy workloads |
| Benchmark testing | Compare performance across implementations |

### 🖆 Android benchmarking tools

| Tool | Purpose |
|---|---|
| Macrobenchmark | Measure application-level performance |
| Microbenchmark | Measure small code operations |
| Android Studio Profiler | Analyze runtime resource usage |
| Perfetto | Capture and inspect system traces |
| FrameMetrics | Collect frame timing information where supported |
| `dumpsys` | Inspect Android system service diagnostics |

### 🖆 Performance testing workflow

```mermaid
flowchart TD
    A[Define Performance Requirement] --> B[Prepare Test Environment]
    B --> C[Measure Baseline]
    C --> D[Run Performance Test]
    D --> E[Collect Metrics]
    E --> F[Compare Results]
    F --> G[Identify Regression]
    G --> H[Optimize Implementation]
    H --> I[Repeat Test]
```

# 🗁 Perfetto and System Tracing

Perfetto is a system tracing and performance analysis platform used to investigate Android and other supported system workloads.

It helps developers understand interactions between application threads, CPU scheduling, rendering, and system services.

### 🖆 Perfetto capabilities

* CPU scheduling analysis.
* Thread activity inspection.
* Application execution timelines.
* Frame rendering analysis.
* System event correlation.
* Performance bottleneck investigation.

### 🖆 Capturing a system trace

Developers can capture traces through supported Android Studio profiling workflows or Perfetto tracing interfaces.

A typical investigation involves:

1. Reproduce the performance issue.
2. Capture a system trace.
3. Open the trace in Perfetto.
4. Inspect application threads.
5. Examine CPU scheduling.
6. Analyze frame timing.
7. Identify blocking or expensive operations.
8. Optimize the relevant execution path.

### 🖆 System trace analysis

```mermaid
flowchart TD
    A[Performance Problem] --> B[Capture System Trace]
    B --> C[Open Perfetto]
    C --> D[Inspect CPU Scheduling]
    D --> E[Inspect Application Threads]
    E --> F[Inspect Rendering Timeline]
    F --> G[Identify Bottleneck]
    G --> H[Optimize Code]
```

# 🗁 Android Performance Diagnostics with ADB

ADB provides access to several Android system diagnostic commands.

### 🖆 Inspect application memory

```bash
adb shell dumpsys meminfo com.example.app
```

### 🖆 Inspect CPU information

```bash
adb shell top
```

### 🖆 Inspect running processes

```bash
adb shell ps -A
```

### 🖆 Inspect package information

```bash
adb shell dumpsys package com.example.app
```

### 🖆 Inspect graphics information

```bash
adb shell dumpsys gfxinfo com.example.app
```

### 🖆 Reset graphics profiling statistics

```bash
adb shell dumpsys gfxinfo com.example.app reset
```

### 🖆 Capture graphics profiling statistics

```bash
adb shell dumpsys gfxinfo com.example.app
```

Output varies across Android versions and devices.

# 🗁 Common Performance Problems

### 🖆 Slow application startup

**Possible causes:**

* Excessive initialization.
* Synchronous database access.
* Network requests during startup.
* Heavy dependency initialization.
* Large UI construction operations.

**Recommended approach:**

* Measure startup phases.
* Defer nonessential work.
* Avoid blocking the main thread.
* Reduce unnecessary initialization.
* Use startup benchmarking.

### 🖆 High CPU usage

**Possible causes:**

* Inefficient algorithms.
* Infinite loops.
* Excessive background processing.
* Repeated calculations.
* Frequent polling.

**Recommended approach:**

* Capture a CPU profile.
* Inspect expensive methods.
* Analyze thread activity.
* Optimize algorithms.
* Reduce unnecessary background work.

### 🖆 High memory usage

**Possible causes:**

* Memory leaks.
* Large image allocations.
* Unbounded caches.
* Excessive object creation.
* Retained Activity references.

**Recommended approach:**

* Capture heap dumps.
* Inspect object references.
* Identify large allocations.
* Fix memory leaks.
* Optimize image and cache management.

### 🖆 UI stuttering

**Possible causes:**

* Main-thread blocking.
* Expensive layout operations.
* Excessive recomposition.
* Large image decoding.
* Rendering bottlenecks.

**Recommended approach:**

* Capture a system trace.
* Inspect frame timelines.
* Identify expensive UI operations.
* Move suitable work off the main thread.
* Simplify rendering.

### 🖆 Excessive battery consumption

**Possible causes:**

* Frequent network activity.
* Unnecessary location updates.
* Excessive background jobs.
* Continuous sensor usage.
* Unnecessary wake locks.

**Recommended approach:**

* Inspect background execution.
* Reduce unnecessary network requests.
* Optimize sensor usage.
* Schedule deferrable work.
* Release resources appropriately.

# 🗁 Performance Optimization Best Practices

* Measure before optimizing.
* Establish performance baselines.
* Focus on measurable bottlenecks.
* Keep the main thread responsive.
* Avoid unnecessary object allocations.
* Prevent memory leaks.
* Optimize database access.
* Reduce unnecessary network requests.
* Load images at suitable resolutions.
* Avoid unnecessary UI recomposition.
* Use background execution appropriately.
* Monitor battery-related activity.
* Test on representative physical devices.
* Compare performance before and after changes.
* Add performance regression tests for critical user journeys.

# 🗁 Practical Exercises

### 🖆 Exercise: CPU Profiling

1. Create an application with a computationally expensive operation.
2. Run the application.
3. Open CPU Profiler.
4. Record CPU activity.
5. Identify the expensive method.
6. Improve the implementation.
7. Capture another profile.
8. Compare the results.

### 🖆 Exercise: Memory Leak Investigation

1. Create a test Activity.
2. Introduce an unintended long-lived reference.
3. Navigate away from the Activity.
4. Capture a heap dump.
5. Inspect retained objects.
6. Identify the reference chain.
7. Correct the ownership problem.
8. Repeat the test.

### 🖆 Exercise: UI Rendering Optimization

1. Create a scrolling list with many items.
2. Introduce unnecessary UI work.
3. Capture a system trace.
4. Inspect frame timing.
5. Identify expensive rendering operations.
6. Optimize the UI implementation.
7. Measure frame behavior again.

### 🖆 Exercise: Application Startup Optimization

1. Create an application with several initialization operations.
2. Measure cold startup.
3. Inspect startup traces.
4. Identify unnecessary startup work.
5. Defer nonessential initialization.
6. Measure startup again.
7. Compare the results.

### 🖆 Exercise: Database Optimization

1. Create a database containing a large dataset.
2. Execute queries without appropriate indexes.
3. Measure query execution time.
4. Add suitable indexes.
5. Compare query performance.
6. Inspect query plans where supported.
7. Verify that the optimization improves the actual workload.

### 🖆 Exercise: Compose Performance

1. Create a Compose screen containing a large list.
2. Add a state-driven update.
3. Inspect recomposition behavior.
4. Add stable keys to list items.
5. Optimize expensive calculations.
6. Profile scrolling performance.
7. Compare the results.

### 🖆 Exercise: Battery Optimization

1. Create a test application with periodic network requests.
2. Inspect its background activity.
3. Identify unnecessary requests.
4. Implement appropriate scheduling or batching.
5. Compare activity patterns.
6. Verify that the application continues to satisfy its functional requirements.

# 🗁 Key Takeaways

* Android performance optimization improves responsiveness and resource efficiency.
* CPU, memory, rendering, network, storage, and battery behavior affect application performance.
* Android Studio Profiler helps identify runtime bottlenecks.
* Memory profiling helps detect leaks and excessive allocations.
* CPU profiling reveals expensive execution paths.
* UI rendering optimization reduces jank.
* Startup optimization improves the initial user experience.
* Efficient network and database operations reduce unnecessary work.
* Jetpack Compose performance depends on state management and recomposition behavior.
* Perfetto provides detailed system tracing.
* ADB exposes useful system diagnostics.
* Performance improvements should be measured and verified.

# 🗁 Knowledge Check

1. What is Android performance optimization?
2. Which resources influence application performance?
3. What is the purpose of Android Studio Profiler?
4. What is CPU profiling?
5. What is a memory leak?
6. How does garbage collection work?
7. What is a heap dump?
8. What causes UI jank?
9. What is overdraw?
10. What is the difference between cold, warm, and hot startup?
11. Why should expensive operations not block the main thread?
12. How can database indexing improve query performance?
13. What is the purpose of WorkManager?
14. How can unnecessary network requests affect battery consumption?
15. What is recomposition in Jetpack Compose?
16. How can stable keys help LazyColumn performance?
17. What is Perfetto?
18. How can `dumpsys meminfo` help investigate memory usage?
19. Why should developers measure performance before optimization?
20. What is performance regression testing?

**You are ready to move on when:** you can profile CPU and memory usage, investigate UI jank, optimize application startup, diagnose resource bottlenecks, and verify performance improvements through repeatable measurements.
