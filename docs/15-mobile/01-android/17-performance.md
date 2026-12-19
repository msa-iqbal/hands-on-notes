# Android Performance

Android performance optimization is the process of improving an application's responsiveness, startup speed, rendering smoothness, memory efficiency, battery consumption, and overall resource utilization.

A high-performance Android application should:

* Start quickly.
* Respond immediately to user interactions.
* Render smooth animations.
* Use memory efficiently.
* Minimize unnecessary CPU usage.
* Reduce battery consumption.
* Perform network operations efficiently.
* Handle background tasks responsibly.
* Remain stable under different device conditions.

This document covers Android performance fundamentals, profiling, startup optimization, memory management, UI rendering, networking, battery efficiency, background execution, database optimization, benchmarking, and performance best practices.

# 🗁 Understanding Android Performance

Android performance depends on several interconnected components.

```mermaid
flowchart TD
    A["Android Application"] --> B["Startup Performance"]
    A --> C["UI Rendering"]
    A --> D["Memory Management"]
    A --> E["CPU Utilization"]
    A --> F["Network Performance"]
    A --> G["Battery Efficiency"]
    A --> H["Background Execution"]

    B --> I["Application Responsiveness"]
    C --> I
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I
```

# 🗁 Important Performance Metrics

| Metric | Description |
|---|---|
| Startup Time | Time required to launch the application |
| Frame Time | Time required to render a frame |
| FPS | Frames rendered per second |
| Memory Usage | RAM consumed by the application |
| CPU Usage | Processor utilization |
| Battery Consumption | Energy consumed by application operations |
| Network Latency | Time required for network communication |
| Jank | Noticeable interruption or stuttering in UI rendering |
| ANR | Application Not Responding condition |
| Crash Rate | Frequency of application crashes |

# 🗁 Android Performance Tools

Android provides several tools for analyzing application performance.

| Tool | Purpose |
|---|---|
| Android Studio Profiler | Monitors CPU, memory, network, and energy |
| CPU Profiler | Analyzes CPU execution |
| Memory Profiler | Identifies memory allocation and leaks |
| Network Inspector | Inspects network traffic |
| Layout Inspector | Inspects application UI hierarchy |
| Perfetto | System-level performance tracing |
| Android Vitals | Monitors production application performance |
| Macrobenchmark | Measures application-level performance |
| Microbenchmark | Measures smaller code operations |
| LeakCanary | Detects memory leaks during development |

# 🗁 Android Studio Profiler

Android Studio Profiler helps developers identify performance problems.

It provides information about:

* CPU utilization.
* Memory allocation.
* Garbage collection.
* Network requests.
* Energy-related activity.

Typical workflow:

1. Open Android Studio.
2. Run the application on a device or emulator.
3. Open the Profiler window.
4. Select the running application process.
5. Record the relevant activity.
6. Analyze performance data.
7. Optimize the identified bottleneck.

Do not optimize code based only on assumptions. Measure the application first.

# 🗁 Application Startup Performance

Application startup performance measures how quickly an application becomes usable after launch.

Android startup is commonly divided into three categories:

| Startup Type | Description |
|---|---|
| Cold Start | Application process must be created |
| Warm Start | Existing process is reused, but Activity creation may be required |
| Hot Start | Existing Activity and process are reused |

Cold starts generally involve more work than warm or hot starts.

# 🗁 Application Startup Lifecycle

A simplified cold startup sequence:

```mermaid
sequenceDiagram
    participant U as User
    participant S as Android System
    participant A as Application
    participant M as Main Activity

    U->>S: Launch Application
    S->>A: Create Process
    A->>A: Initialize Application
    S->>M: Create Activity
    M->>M: Initialize UI
    M->>S: First Frame
    S-->>U: Display Application
```

Startup optimization should focus on reducing unnecessary work before the first frame appears.

# 🗁 Improving Application Startup

Important techniques:

* Avoid unnecessary initialization in `Application.onCreate()`.
* Defer nonessential work.
* Avoid synchronous network requests during startup.
* Reduce expensive dependency initialization.
* Minimize disk operations on the main thread.
* Avoid unnecessary object creation.
* Use lazy initialization where appropriate.
* Optimize dependency injection setup.
* Reduce complex initial UI composition.
* Load large resources only when needed.

Example of lazy initialization:

```kotlin
class ApplicationConfig {

    val database by lazy {
        createDatabase()
    }

    private fun createDatabase(): AppDatabase {
        // Initialize database when first required.
        TODO("Implement database creation")
    }
}
```

Lazy initialization should be used carefully when initialization has ordering, concurrency, or lifecycle requirements.

# 🗁 Android App Startup Library

The AndroidX App Startup library provides a way to initialize application components through a centralized initialization mechanism.

It can reduce scattered initialization logic and help manage dependencies between initializers.

Dependency:

```kotlin
dependencies {
    implementation(
        "androidx.startup:startup-runtime:<version>"
    )
}
```

Use it when centralized initialization provides a real benefit. It does not automatically make startup faster.

# 🗁 Baseline Profiles

Baseline Profiles help Android Runtime optimize application execution by identifying important code paths.

They can improve startup and runtime performance by allowing ahead-of-time compilation of frequently used application code.

Baseline Profiles are especially useful for frequently executed workflows.

Official documentation:

[Baseline Profiles](https://developer.android.com/topic/performance/baselineprofiles/overview)

# 🗁 Android Main Thread

Android applications use a main thread to process UI-related operations.

The main thread handles tasks such as:

* User input.
* UI updates.
* View hierarchy operations.
* Drawing coordination.
* Lifecycle callbacks.

Long-running operations on the main thread can make the application unresponsive.

# 🗁 Avoid Blocking the Main Thread

Bad example:

```kotlin
fun loadData() {

    val result = performNetworkRequest()

    textView.text = result
}
```

This approach may block the main thread if `performNetworkRequest()` performs synchronous network I/O.

Better approach:

```kotlin
lifecycleScope.launch {

    val result = withContext(Dispatchers.IO) {
        repository.loadData()
    }

    textView.text = result
}
```

For larger applications, keep network and data-access operations inside repositories or other appropriate layers rather than directly in Activities.

# 🗁 Kotlin Coroutines and Dispatchers

Coroutines allow applications to execute asynchronous work without blocking the main thread.

Common dispatchers:

| Dispatcher | Purpose |
|---|---|
| `Dispatchers.Main` | UI-related operations |
| `Dispatchers.IO` | Blocking I/O operations |
| `Dispatchers.Default` | CPU-intensive operations |
| `Dispatchers.Unconfined` | Specialized execution behavior |

Example:

```kotlin
lifecycleScope.launch {

    val result = withContext(Dispatchers.IO) {
        performDatabaseOperation()
    }

    updateUI(result)
}
```

Use the appropriate dispatcher for the workload.

Avoid creating unnecessary threads or dispatching every small operation to a background thread.

# 🗁 ANR (Application Not Responding)

An ANR occurs when an application fails to respond to certain system or user interactions within the required time.

Common causes:

* Long-running main-thread operations.
* Synchronous network requests.
* Expensive database queries.
* Deadlocks.
* Lock contention.
* Excessive computation.
* Blocking operations inside lifecycle callbacks.

Prevention techniques:

* Move expensive operations off the main thread.
* Avoid synchronous network calls.
* Keep lifecycle callbacks lightweight.
* Avoid unnecessary locks.
* Use asynchronous APIs.
* Profile slow execution paths.

# 🗁 UI Rendering Performance

Android must render application frames within the available display interval.

For example, a 60 Hz display has approximately 16.67 milliseconds available per frame.

A 90 Hz display has approximately 11.11 milliseconds per frame.

A 120 Hz display has approximately 8.33 milliseconds per frame.

When rendering misses its expected deadline, users may experience jank.

# 🗁 Understanding Frame Rendering

A simplified rendering pipeline:

```mermaid
flowchart TD
    A["User Interaction"] --> B["Main Thread"]
    B --> C["Measure and Layout"]
    C --> D["Draw Commands"]
    D --> E["Render Thread"]
    E --> F["GPU Processing"]
    F --> G["Display Frame"]
```

Actual rendering involves additional system components, synchronization, and hardware-specific behavior.

# 🗁 UI Jank

Jank is visible stuttering or irregular motion during application interaction.

Common causes:

* Complex view hierarchies.
* Excessive layout calculations.
* Large bitmap processing.
* Unnecessary recomposition.
* Main-thread blocking.
* Expensive custom drawing.
* Excessive overdraw.
* Unnecessary animations.

Use Android Studio Profiler and Perfetto to identify the actual cause.

# 🗁 Optimizing View Hierarchies

Traditional Android Views can become expensive when layouts are deeply nested or unnecessarily complex.

Best practices:

* Keep layouts simple.
* Avoid unnecessary nested containers.
* Use `ConstraintLayout` when it simplifies complex layouts.
* Avoid repeated measure and layout operations.
* Reuse layouts where appropriate.
* Avoid excessive custom drawing.
* Use `ViewStub` for expensive optional layouts when suitable.

# 🗁 RecyclerView Performance

`RecyclerView` efficiently displays large or dynamic lists by recycling item views.

Important optimization techniques:

* Use `ListAdapter`.
* Use `DiffUtil`.
* Keep item layouts lightweight.
* Avoid expensive binding operations.
* Load images asynchronously.
* Use stable IDs when they provide a meaningful benefit.
* Avoid unnecessary nested RecyclerViews.
* Avoid updating the entire dataset for small changes.

Example:

```kotlin
class UserAdapter :
    ListAdapter<User, UserViewHolder>(UserDiffCallback()) {

    override fun onCreateViewHolder(
        parent: ViewGroup,
        viewType: Int
    ): UserViewHolder {

        val view = LayoutInflater.from(parent.context)
            .inflate(
                R.layout.item_user,
                parent,
                false
            )

        return UserViewHolder(view)
    }

    override fun onBindViewHolder(
        holder: UserViewHolder,
        position: Int
    ) {
        holder.bind(getItem(position))
    }
}
```

Example DiffUtil callback:

```kotlin
class UserDiffCallback :
    DiffUtil.ItemCallback<User>() {

    override fun areItemsTheSame(
        oldItem: User,
        newItem: User
    ): Boolean {
        return oldItem.id == newItem.id
    }

    override fun areContentsTheSame(
        oldItem: User,
        newItem: User
    ): Boolean {
        return oldItem == newItem
    }
}
```

# 🗁 Jetpack Compose Performance

Jetpack Compose uses a declarative UI model.

Performance depends on efficient state management, recomposition behavior, layout operations, and rendering.

Important techniques:

* Keep composables focused.
* Avoid unnecessary state changes.
* Use stable data models where practical.
* Avoid expensive calculations during composition.
* Use `remember` for suitable cached values.
* Use `derivedStateOf` for derived state when it reduces unnecessary updates.
* Use lazy layouts for large collections.
* Avoid unnecessary object allocation.
* Use stable keys in lazy lists.
* Measure performance before adding optimization complexity.

# 🗁 Understanding Recomposition

Recomposition is the process of updating composable UI when relevant state changes.

Simplified flow:

```mermaid
flowchart TD
    A["State Changes"] --> B["Compose Runtime"]
    B --> C["Identify Affected Composables"]
    C --> D["Recompose Required Content"]
    D --> E["Update Layout and Rendering"]
```

Not every state change necessarily recomposes the entire UI.

Compose uses state observation and skipping mechanisms to avoid unnecessary work when possible.

# 🗁 Optimizing Compose Lists

Use lazy layouts for large collections.

Example:

```kotlin
@Composable
fun UserList(users: List<User>) {

    LazyColumn {

        items(
            items = users,
            key = { user -> user.id }
        ) { user ->

            UserItem(user)
        }
    }
}
```

Stable keys help Compose identify items correctly when the list changes.

Avoid using regular `Column` for very large collections when lazy composition is appropriate.

# 🗁 Memory Management

Memory management is essential for application stability.

Android applications operate under device memory constraints.

Excessive memory consumption can cause:

* Slow application behavior.
* Frequent garbage collection.
* Out-of-memory errors.
* Application process termination.
* Poor multitasking behavior.

# 🗁 Android Runtime and Garbage Collection

Android Runtime (ART) manages application execution and memory behavior.

Garbage collection reclaims memory occupied by objects that are no longer reachable.

Simplified lifecycle:

```mermaid
flowchart TD
    A["Object Created"] --> B["Object Referenced"]
    B --> C["Reference Removed"]
    C --> D["Object Becomes Unreachable"]
    D --> E["Garbage Collector"]
    E --> F["Memory Reclaimed"]
```

Developers should manage references carefully rather than trying to control garbage collection manually.

# 🗁 Memory Leaks

A memory leak occurs when objects remain reachable even though the application no longer needs them.

Common causes:

* Static references to Activities.
* Long-lived references to Views.
* Unregistered listeners.
* Unmanaged callbacks.
* Incorrect lifecycle handling.
* Retained Fragments.
* Long-running tasks holding obsolete UI references.

Bad example:

```kotlin
object ActivityHolder {

    var activity: Activity? = null
}
```

This can retain an Activity beyond its lifecycle.

Better approach:

* Avoid storing Activity references in global objects.
* Use application context for operations that do not require an Activity.
* Unregister listeners when appropriate.
* Use lifecycle-aware components.
* Avoid retaining Views in long-lived objects.

# 🗁 Detecting Memory Leaks with LeakCanary

LeakCanary helps identify memory leaks during development.

Dependency:

```kotlin
dependencies {
    debugImplementation(
        "com.squareup.leakcanary:leakcanary-android:<version>"
    )
}
```

LeakCanary observes objects expected to be garbage collected and reports suspected retention paths.

Use its reports to identify which references are keeping obsolete objects alive.

# 🗁 Bitmap Memory Optimization

Images can consume substantial memory.

For example, a 4000 × 3000 image represented as ARGB_8888 requires approximately:

$$
4000 \times 3000 \times 4 = 48,000,000 \text{ bytes}
$$

That is approximately 45.8 MiB before additional overhead.

Optimization techniques:

* Load appropriately sized images.
* Avoid decoding unnecessarily large images.
* Use image-loading libraries.
* Cache images appropriately.
* Reuse resources where supported.
* Avoid retaining unnecessary bitmap references.

Common image-loading libraries include:

* Coil.
* Glide.
* Picasso.

# 🗁 Image Loading with Coil

Coil is a Kotlin-oriented image-loading library.

Dependency:

```kotlin
dependencies {
    implementation("io.coil-kt.coil3:coil-compose:<version>")
}
```

Example:

```kotlin
@Composable
fun ProfileImage(imageUrl: String) {

    AsyncImage(
        model = imageUrl,
        contentDescription = "Profile image",
        modifier = Modifier.size(120.dp)
    )
}
```

Image-loading libraries can handle asynchronous loading, caching, and image decoding more efficiently than manually loading large bitmaps.

# 🗁 CPU Performance Optimization

CPU performance depends on how efficiently application code executes.

Common CPU-intensive tasks:

* Image processing.
* Encryption.
* Compression.
* Large data transformations.
* Complex calculations.
* JSON parsing.
* Database processing.

Optimization techniques:

* Profile hot code paths.
* Avoid repeated calculations.
* Choose efficient algorithms.
* Reduce unnecessary object creation.
* Use appropriate collection operations.
* Avoid excessive synchronization.
* Move CPU-intensive work away from the main thread.

# 🗁 Algorithm Optimization

Algorithm complexity can significantly affect application performance.

For example, searching an unsorted list:

```kotlin
fun findUser(
    users: List<User>,
    id: Int
): User? {

    return users.firstOrNull {
        it.id == id
    }
}
```

This is generally an O(n) operation.

For repeated lookups, a map may be more efficient:

```kotlin
val userMap = users.associateBy {
    it.id
}

val user = userMap[id]
```

Map lookup is generally O(1) on average.

Choose data structures according to the application's access patterns and memory constraints.

# 🗁 Network Performance Optimization

Network operations affect application responsiveness, battery usage, and data consumption.

Important techniques:

* Avoid unnecessary API requests.
* Use caching.
* Paginate large datasets.
* Compress payloads where appropriate.
* Reuse network connections.
* Use efficient serialization.
* Handle timeouts.
* Retry transient failures with backoff.
* Avoid polling when a push or synchronization strategy is more appropriate.
* Cancel obsolete requests.

# 🗁 HTTP Caching

HTTP caching reduces unnecessary network communication.

With OkHttp, configure a cache:

```kotlin
val cacheSize = 10L * 1024 * 1024

val cache = Cache(
    File(context.cacheDir, "http_cache"),
    cacheSize
)

val client = OkHttpClient.Builder()
    .cache(cache)
    .build()
```

Proper caching also requires appropriate HTTP cache headers and request policies.

# 🗁 Pagination

Pagination retrieves large datasets in smaller portions.

Example:

```text
GET /users?page=1&limit=20
GET /users?page=2&limit=20
GET /users?page=3&limit=20
```

Benefits:

* Lower memory consumption.
* Faster initial loading.
* Reduced network usage.
* Better user experience.

For modern Android applications, the Paging library can help manage paginated data.

# 🗁 Android Paging Library

Paging supports loading large datasets incrementally.

It can integrate with:

* Room.
* Retrofit.
* Kotlin Flow.
* RecyclerView.
* Jetpack Compose.

Typical architecture:

```mermaid
flowchart TD
    A["Remote API or Local Database"] --> B["PagingSource"]
    B --> C["Pager"]
    C --> D["PagingData"]
    D --> E["PagingDataAdapter or Compose"]
    E --> F["Display Items"]
```

# 🗁 Database Performance

Database operations can become expensive when queries are inefficient or datasets grow.

Optimization techniques:

* Add indexes to frequently queried columns.
* Avoid unnecessary queries.
* Select only required columns.
* Use transactions for related operations.
* Avoid main-thread database access.
* Use pagination for large datasets.
* Avoid unnecessary entity relationships.
* Inspect generated SQL queries.
* Measure query execution time.

# 🗁 Room Database Optimization

Room provides an abstraction over SQLite.

Example entity with an index:

```kotlin
@Entity(
    tableName = "users",
    indices = [
        Index(value = ["email"], unique = true)
    ]
)
data class User(
    @PrimaryKey
    val id: Int,

    val name: String,

    val email: String
)
```

The index can improve searches by email, although it adds storage and write overhead.

# 🗁 Avoiding Main-Thread Database Queries

Avoid performing database operations directly on the main thread.

Example:

```kotlin
lifecycleScope.launch {

    val users = withContext(Dispatchers.IO) {
        userDao.getAllUsers()
    }

    adapter.submitList(users)
}
```

Room also supports asynchronous query return types such as Flow and suspend functions.

# 🗁 Battery Optimization

Battery efficiency is an important part of Android performance.

Common battery-intensive operations:

* Frequent location updates.
* Continuous network requests.
* Background polling.
* Excessive wake locks.
* Frequent alarms.
* Continuous sensor access.
* Unnecessary CPU-intensive processing.

Optimization techniques:

* Batch network requests.
* Use appropriate location update intervals.
* Prefer scheduled background work.
* Avoid unnecessary wake locks.
* Reduce continuous polling.
* Respect Doze and App Standby.
* Stop operations when they are no longer required.

# 🗁 Doze Mode

Doze is an Android power-saving feature that restricts certain background activities when a device is idle.

It can affect:

* Network access.
* Job scheduling.
* Alarm delivery.
* Background synchronization.
* Wake locks.

Applications should not depend on unrestricted background execution.

# 🗁 App Standby

App Standby helps Android reduce background resource usage for applications that are not actively used.

System behavior depends on application usage, device configuration, and Android version.

Design background work around supported scheduling mechanisms rather than assuming an application can always execute immediately.

# 🗁 WorkManager Optimization

WorkManager is suitable for deferrable background tasks that should execute reliably when constraints are satisfied.

Examples:

* Data synchronization.
* Uploading logs.
* Sending queued data.
* Periodic maintenance.
* Deferred file processing.

Example:

```kotlin
val constraints = Constraints.Builder()
    .setRequiredNetworkType(
        NetworkType.CONNECTED
    )
    .build()

val request = OneTimeWorkRequestBuilder<SyncWorker>()
    .setConstraints(constraints)
    .build()

WorkManager.getInstance(context)
    .enqueue(request)
```

WorkManager does not guarantee execution at an exact clock time.

Use the appropriate scheduling API when exact timing is genuinely required and permitted by Android.

# 🗁 Battery Historian

Battery Historian helps analyze battery-related activity using Android bug reports.

It can provide insight into:

* Wake locks.
* Network activity.
* Job scheduling.
* Alarm activity.
* Battery state changes.

It is useful when investigating excessive background power consumption.

# 🗁 Android Power Management Best Practices

* Avoid unnecessary background services.
* Use WorkManager for suitable deferrable tasks.
* Batch operations when possible.
* Avoid frequent wake-ups.
* Request location updates only when required.
* Release wake locks promptly.
* Avoid continuous network polling.
* Respect system power-management policies.

# 🗁 Memory Profiling

Android Studio Memory Profiler helps developers inspect:

* Heap usage.
* Object allocations.
* Garbage collection.
* Memory retention.
* Native memory activity.

Typical workflow:

1. Open Android Studio Profiler.
2. Select Memory.
3. Record an application interaction.
4. Inspect allocation activity.
5. Take heap dumps when needed.
6. Examine retained objects.
7. Identify unnecessary references.

# 🗁 CPU Profiling

CPU profiling helps identify expensive methods and unnecessary computation.

Common recording modes include:

* Sample Java/Kotlin methods.
* Trace Java/Kotlin methods.
* Trace system calls and native execution where supported.

Use sampling for lower-overhead investigation and tracing when detailed execution information is required.

# 🗁 Perfetto

Perfetto is a system-level tracing and performance analysis platform.

It can help investigate:

* Scheduling.
* CPU execution.
* Frame rendering.
* Application startup.
* System services.
* Memory behavior.
* Thread activity.

Official resource:

[Perfetto Documentation](https://perfetto.dev/docs/)

# 🗁 Android Vitals

Android Vitals provides production performance and stability metrics.

It helps developers monitor:

* Application crashes.
* ANRs.
* Startup performance.
* Excessive wake locks.
* Battery-related behavior.
* Rendering problems.

These metrics help identify issues that may not appear during local development.

# 🗁 Benchmarking Android Applications

Benchmarking measures performance under controlled conditions.

Two important approaches:

**Macrobenchmark**

Measures application-level workflows, such as startup and scrolling.

**Microbenchmark**

Measures smaller operations, such as a function or algorithm.

Benchmarking should use consistent test conditions and representative devices.

# 🗁 Macrobenchmark Example

A simplified startup benchmark:

```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {

    @get:Rule
    val benchmarkRule = MacrobenchmarkRule()

    @Test
    fun startup() {

        benchmarkRule.measureRepeated(
            packageName = "com.example.myapp",
            metrics = listOf(
                StartupTimingMetric()
            ),
            iterations = 5,
            startupMode = StartupMode.COLD
        ) {
            pressHome()
            startActivityAndWait()
        }
    }
}
```

The benchmark module requires the appropriate Macrobenchmark configuration and dependencies.

# 🗁 APK and App Bundle Optimization

Application size can affect download time, installation time, and storage consumption.

Optimization techniques:

* Remove unused resources.
* Remove unnecessary dependencies.
* Enable resource shrinking where appropriate.
* Enable code shrinking for release builds.
* Optimize image assets.
* Avoid bundling unused language resources.
* Use Android App Bundles for distribution through supported channels.

Example release configuration:

```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true

            isShrinkResources = true

            proguardFiles(
                getDefaultProguardFile(
                    "proguard-android-optimize.txt"
                ),
                "proguard-rules.pro"
            )
        }
    }
}
```

Test release builds carefully because shrinking and obfuscation can expose configuration problems.

# 🗁 R8 Optimization

R8 is the Android code shrinker and optimizer used in release builds.

It can:

* Remove unused code.
* Optimize bytecode.
* Obfuscate class and method names.
* Reduce application size.

Use keep rules only when required by reflection, serialization, JNI, or library-specific behavior.

Excessive keep rules can reduce optimization effectiveness.

# 🗁 Network Inspector

Android Studio Network Inspector helps examine application network activity.

It can help identify:

* Request frequency.
* Request duration.
* Response data.
* Network bottlenecks.
* Unexpected network operations.

Use it to understand how application features interact with backend services.

# 🗁 Performance Testing Checklist

Before releasing an application, verify:

* Cold startup time is acceptable.
* Main-thread operations are lightweight.
* Scrolling is smooth.
* UI animations are responsive.
* Memory usage is reasonable.
* Memory leaks are investigated.
* Network requests are efficient.
* Database queries are optimized.
* Background execution is controlled.
* Battery consumption is reasonable.
* Large images are loaded efficiently.
* Release builds are tested.
* Crash and ANR metrics are monitored.

# 🗁 Common Performance Mistakes

**Mistake: Optimizing Without Measuring**

Developers sometimes optimize code that is not responsible for actual performance problems.

Better approach:

* Profile first.
* Identify bottlenecks.
* Optimize measurable problems.
* Benchmark again.

**Mistake: Performing Network Operations on the Main Thread**

Synchronous network operations can freeze the UI.

Better approach:

* Use coroutines and appropriate background execution.

**Mistake: Loading Full-Resolution Images Everywhere**

Large images can consume excessive memory.

Better approach:

* Load images at suitable dimensions using an image-loading library.

**Mistake: Excessive UI Updates**

Unnecessary state updates can increase rendering work.

Better approach:

* Update only the UI state that actually changes.

**Mistake: Ignoring Memory Leaks**

Retained Activities and Views can cause memory pressure.

Better approach:

* Use lifecycle-aware components and memory profiling.

**Mistake: Excessive Background Polling**

Frequent polling wastes battery and network resources.

Better approach:

* Use suitable scheduling, caching, and push-based communication.

**Mistake: Enabling Shrinking Without Testing**

R8 may remove code needed by reflection-based libraries when rules are incorrect.

Better approach:

* Test release builds and maintain appropriate keep rules.

# 🗁 Performance Best Practices

* Measure before optimizing.
* Keep the main thread responsive.
* Use coroutines appropriately.
* Avoid unnecessary application initialization.
* Use Baseline Profiles for important code paths.
* Optimize UI rendering.
* Use lazy layouts for large collections.
* Avoid unnecessary recomposition.
* Reuse expensive resources when appropriate.
* Prevent memory leaks.
* Load images efficiently.
* Optimize database queries.
* Cache network responses appropriately.
* Use pagination for large datasets.
* Minimize unnecessary background execution.
* Respect Android power-management policies.
* Use profiling and benchmarking tools.
* Monitor production performance through Android Vitals.

# 🗁 Practical Exercises

**Exercise 1: Startup Optimization**

* Create an application with several initialization tasks.
* Measure cold startup.
* Identify expensive initialization.
* Move nonessential work out of the startup path.
* Compare startup measurements.

**Exercise 2: Main Thread Optimization**

* Implement a CPU-intensive operation.
* Observe its effect on UI responsiveness.
* Move the operation to an appropriate dispatcher.
* Compare behavior.

**Exercise 3: Memory Leak Detection**

* Create an Activity that registers a listener.
* Intentionally retain an obsolete reference.
* Detect the leak using LeakCanary.
* Correct the lifecycle handling.

**Exercise 4: Image Optimization**

* Load a large image.
* Observe memory consumption.
* Resize or downsample the image.
* Implement Coil or Glide.
* Compare memory behavior.

**Exercise 5: RecyclerView Optimization**

* Display a large dataset.
* Implement RecyclerView with ListAdapter.
* Add DiffUtil.
* Optimize item binding.
* Measure scrolling behavior.

**Exercise 6: Compose Performance**

* Create a large LazyColumn.
* Add stable keys.
* Introduce state updates.
* Inspect recomposition behavior.
* Optimize unnecessary updates.

**Exercise 7: Database Optimization**

* Create a Room database with a large dataset.
* Measure query execution.
* Add an index.
* Compare query performance.
* Inspect the effect on write operations.

**Exercise 8: Network Optimization**

* Implement API pagination.
* Add appropriate HTTP caching.
* Reduce unnecessary requests.
* Test network performance.

**Exercise 9: Battery Optimization**

* Create a background synchronization task.
* Compare frequent polling with scheduled work.
* Inspect battery-related activity.
* Reduce unnecessary wake-ups.

**Exercise 10: Performance Benchmarking**

* Configure Macrobenchmark.
* Measure cold startup.
* Measure a scrolling workflow.
* Compare results before and after optimization.

# 🗁 Official Documentation

* [Android Performance](https://developer.android.com/topic/performance)
* [Android Studio Profiler](https://developer.android.com/studio/profile)
* [App Startup Optimization](https://developer.android.com/topic/performance/appstartup)
* [Baseline Profiles](https://developer.android.com/topic/performance/baselineprofiles/overview)
* [Android Rendering Performance](https://developer.android.com/topic/performance/vitals/render)
* [Memory Management](https://developer.android.com/topic/performance/memory)
* [Memory Profiler](https://developer.android.com/studio/profile/memory-profiler)
* [Android Runtime](https://source.android.com/docs/core/runtime)
* [Perfetto](https://perfetto.dev/docs/)
* [Android Power Management](https://developer.android.com/topic/performance/power)
* [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager)
* [Android Paging](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
* [Room Database](https://developer.android.com/training/data-storage/room)
* [Macrobenchmark](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview)
* [Microbenchmark](https://developer.android.com/topic/performance/benchmarking/microbenchmark-overview)
* [Android Vitals](https://developer.android.com/topic/performance/vitals)
* [R8 Optimization](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization)
* [Jetpack Compose Performance](https://developer.android.com/develop/ui/compose/performance)
* [LeakCanary](https://square.github.io/leakcanary/)

# 🗁 Final Notes

Android performance optimization requires measurement, profiling, and continuous improvement.

A reliable optimization strategy should focus on startup time, UI responsiveness, memory usage, CPU efficiency, network behavior, database performance, and battery consumption.

Android Studio Profiler, Perfetto, Macrobenchmark, Microbenchmark, LeakCanary, and Android Vitals provide complementary tools for identifying and resolving performance problems.
