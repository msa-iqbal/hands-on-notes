# Android Application Lifecycle

The Android Application Lifecycle describes how an Android application starts, moves between foreground and background states, responds to system events, and eventually terminates.

Android applications do not have a single lifecycle callback that represents every aspect of their execution. Instead, their lifecycle is influenced by several related mechanisms:

* Application process lifecycle.
* Activity lifecycle.
* Service lifecycle.
* Broadcast Receiver execution.
* Content Provider initialization.
* Background execution restrictions.

Understanding these lifecycles is essential for managing application state, memory, resources, and background operations correctly.

# 🗁 Understanding the Application Lifecycle

An Android application typically starts when the user launches one of its components.

The system creates an application process when necessary, initializes the application environment, and starts the requested component.

The application can then move between foreground and background states depending on user interaction and system activity.

### 🖆 Application lifecycle overview

```mermaid
flowchart TD
    A[Application Not Running] --> B[Process Creation]
    B --> C[Application Initialization]
    C --> D[Application in Foreground]
    D --> E[Application in Background]
    E --> F{Process Required?}
    F -->|Yes| G[Process Remains Available]
    F -->|No| H[Process May Be Terminated]
    G --> D
    H --> I[Application Not Running]
    I --> B
```

### 🖆 Application lifecycle characteristics

* Android manages application process creation.
* Application components have independent lifecycle callbacks.
* The process may remain alive after the application moves to the background.
* The system may terminate background processes.
* Applications must preserve important state independently of process memory.
* Process termination does not guarantee a final application callback.

# 🗁 Application Class

The `Application` class represents the application-level execution environment within a process.

Android creates an instance of the configured `Application` class before creating the application's components in that process.

It is commonly used for application-wide initialization.

### 🖆 Application responsibilities

* Initialize application-wide dependencies.
* Configure logging.
* Initialize libraries.
* Set up dependency injection.
* Register application-level lifecycle observers.
* Maintain process-specific application state.

### 🖆 Creating an Application class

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

Register the class in `AndroidManifest.xml`:

```xml
<application
    android:name=".MyApplication"
    android:label="Lifecycle Demo">

    <!-- Application components -->

</application>
```

### 🖆 Important considerations

* `Application.onCreate()` runs once for each application process initialization.
* Applications using multiple processes may have multiple Application instances.
* It runs before the application's components are created in that process.
* It should not perform long-running operations on the main thread.
* It should not be treated as a permanent storage mechanism.

# 🗁 Application Process Lifecycle

The application process lifecycle describes the lifetime of the Linux process hosting application components.

Android controls process creation and termination according to system requirements.

Unlike Activity lifecycle callbacks, the application process does not provide a reliable callback immediately before the operating system terminates it.

### 🖆 Process lifecycle stages

```mermaid
flowchart TD
    A[Process Does Not Exist] --> B[Process Created]
    B --> C[Application Initialized]
    C --> D[Components Execute]
    D --> E[Process Backgrounded]
    E --> F{System Needs Resources?}
    F -->|No| G[Process Remains Cached]
    F -->|Yes| H[Process Terminated]
    G --> D
    H --> A
```

### 🖆 Important process lifecycle events

| Event | Description |
|---|---|
| Process creation | Android starts a Linux process |
| Application initialization | Application object is initialized |
| Component execution | Activities, services, or other components execute |
| Background transition | No foreground user interaction remains |
| Cached state | Process may remain available for reuse |
| Process termination | Operating system removes the process |

### 🖆 Application process termination

A process may be terminated because of:

* Memory pressure.
* Application crashes.
* Explicit force-stop operations.
* System resource management.
* Device shutdown or restart.

Applications should save important data before process termination becomes possible.

# 🗁 Application Foreground and Background States

An application is generally considered in the foreground when its user-facing Activity is visible and active.

It moves toward the background when the user navigates away and no application Activity remains visible.

However, background execution does not necessarily mean that the process is immediately terminated.

### 🖆 Foreground state

A foreground application is actively visible to the user.

Typical operations include:

* Displaying an Activity.
* Processing user interaction.
* Playing interactive media.
* Handling active application workflows.

### 🖆 Background state

An application is in the background when it no longer has visible user-facing activities.

The process may remain alive and perform permitted work.

Typical operations include:

* Deferrable synchronization.
* Scheduled background work.
* Eligible foreground-service operations.
* Background processing under platform restrictions.

### 🖆 Foreground and background transitions

```mermaid
flowchart TD
    A[Application Visible] --> B[User Leaves Application]
    B --> C[Activity Stops]
    C --> D[Application Backgrounded]
    D --> E{Background Work Required?}
    E -->|No| F[Remain Cached]
    E -->|Yes| G[Use Appropriate Background API]
    F --> H[User Returns]
    G --> H
    H --> I[Application Foregrounded]
```

# 🗁 ProcessLifecycleOwner

AndroidX Lifecycle provides `ProcessLifecycleOwner` to observe application-level foreground and background transitions.

It exposes lifecycle events for the application process rather than an individual Activity.

### 🖆 ProcessLifecycleOwner responsibilities

* Observe application foreground transitions.
* Observe application background transitions.
* Provide lifecycle-aware process state.
* Support application-wide lifecycle observers.

### 🖆 Adding the dependency

```kotlin
dependencies {
    implementation(
        "androidx.lifecycle:lifecycle-process:<version>"
    )
}
```

Use the appropriate current AndroidX Lifecycle version in the project.

### 🖆 Implementing a process lifecycle observer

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
        Log.d(
            "ProcessLifecycle",
            "Application entered foreground"
        )
    }

    override fun onStop(owner: LifecycleOwner) {
        Log.d(
            "ProcessLifecycle",
            "Application entered background"
        )
    }
}
```

### 🖆 ProcessLifecycleOwner behavior

| Callback | Meaning |
|---|---|
| `onStart()` | Application process lifecycle entered the started state |
| `onResume()` | Application process lifecycle entered the resumed state |
| `onPause()` | Application process lifecycle left the resumed state |
| `onStop()` | Application process lifecycle left the started state |

`ProcessLifecycleOwner` uses Activity lifecycle events to determine application-level state. Its events are deliberately delayed to avoid reporting brief configuration changes as application background transitions.

It does not indicate that the Linux process has been terminated.

# 🗁 Application Lifecycle vs Activity Lifecycle

The Application class and Activity class serve different lifecycle responsibilities.

The Application object represents application-level initialization within a process.

An Activity represents an individual user interface screen.

### 🖆 Lifecycle comparison

| Feature | Application lifecycle | Activity lifecycle |
|---|---|---|
| Scope | Application process | Individual Activity |
| Initialization | `Application.onCreate()` | `Activity.onCreate()` |
| Foreground observation | ProcessLifecycleOwner | `onResume()` |
| Background observation | ProcessLifecycleOwner | `onStop()` |
| Recreation | New process initialization | Activity recreation |
| Main purpose | Application-wide initialization | User interface management |

### 🖆 Relationship between lifecycles

```mermaid
flowchart TD
    A[Application Process Starts] --> B[Application.onCreate]
    B --> C[Activity.onCreate]
    C --> D[Activity.onStart]
    D --> E[Activity.onResume]
    E --> F[User Interaction]
    F --> G[Activity.onPause]
    G --> H[Activity.onStop]
    H --> I{Process Still Alive?}
    I -->|Yes| J[Application Remains Available]
    I -->|No| K[Process Terminated]
```

An Activity can be destroyed while its application process remains alive.

# 🗁 Application Initialization Order

Android initializes application components according to the component startup process.

For a typical Activity launch, the Application object is created before the Activity instance.

### 🖆 Typical Activity startup sequence

```mermaid
sequenceDiagram
    participant S as Android System
    participant P as Application Process
    participant A as Application
    participant C as Activity

    S->>P: Create process
    P->>A: Instantiate Application
    A->>A: onCreate()
    S->>C: Create Activity
    C->>C: onCreate()
    C->>C: onStart()
    C->>C: onResume()
```

### 🖆 Important initialization considerations

* Application initialization should remain lightweight.
* Activity-specific initialization belongs in the Activity or its associated architecture components.
* Expensive operations should be moved away from the main thread.
* Dependency initialization should avoid unnecessary startup delays.
* Each process initializes its own Application instance.

# 🗁 Application Component Lifecycle Interaction

An Android application may contain multiple components.

Each component has its own lifecycle behavior.

### 🖆 Component lifecycle responsibilities

| Component | Lifecycle responsibility |
|---|---|
| Application | Process-level initialization |
| Activity | User interface and interaction |
| Service | Long-running or component-related operations |
| Broadcast Receiver | Responding to broadcast events |
| Content Provider | Managing structured data access |

### 🖆 Component interaction

```mermaid
flowchart TD
    A[Application Process] --> B[Application Object]
    A --> C[Activity]
    A --> D[Service]
    A --> E[Broadcast Receiver]
    A --> F[Content Provider]
    C --> G[User Interface]
    D --> H[Background Operation]
    E --> I[Broadcast Event]
    F --> J[Data Access]
```

Components can start or interact with other components through Android framework APIs.

# 🗁 Application State Management

Application state represents information required to maintain the correct behavior of an application.

State may include:

* User interface values.
* Navigation information.
* Authentication state.
* Temporary operation progress.
* Application settings.
* User-generated content.
* Download or synchronization status.

Not all state should be stored in the same place.

### 🖆 State storage categories

| Storage mechanism | Appropriate use |
|---|---|
| Local variables | Short-lived method state |
| ViewModel | UI-related state across configuration changes |
| SavedStateHandle | Small state that should survive process recreation |
| DataStore | Persistent preferences and small structured state |
| Room | Structured persistent application data |
| Files | Documents and larger application data |

### 🖆 State management architecture

```mermaid
flowchart TD
    A[Application State] --> B{State Type}
    B -->|Temporary UI State| C[ViewModel]
    B -->|Small Restorable State| D[SavedStateHandle]
    B -->|Preferences| E[DataStore]
    B -->|Structured Data| F[Room Database]
    B -->|Documents and Files| G[File Storage]
```

# 🗁 Activity Recreation and Application State

Android may recreate an Activity because of configuration changes or process restoration.

Activity recreation does not necessarily mean that the entire application process has been terminated.

### 🖆 Configuration change example

A device rotation can cause an Activity to be destroyed and recreated when the Activity does not handle that configuration change itself.

The application should preserve relevant state across recreation.

### 🖆 ViewModel example

```kotlin
class CounterViewModel : ViewModel() {

    private val _count = MutableStateFlow(0)

    val count: StateFlow<Int> = _count

    fun increment() {
        _count.value++
    }
}
```

An Activity can obtain the ViewModel:

```kotlin
class MainActivity : AppCompatActivity() {

    private val viewModel: CounterViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.count.collect { count ->
                    Log.d("Counter", "Count: $count")
                }
            }
        }
    }
}
```

A ViewModel generally survives configuration-driven Activity recreation but does not independently survive application process death.

# 🗁 SavedStateHandle

`SavedStateHandle` provides a mechanism for preserving small pieces of state across system-initiated process recreation when the saved-state mechanism is available.

It is commonly used with ViewModel.

### 🖆 Example

```kotlin
class FormViewModel(
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {

    val username = savedStateHandle.getStateFlow(
        "username",
        ""
    )

    fun updateUsername(value: String) {
        savedStateHandle["username"] = value
    }
}
```

### 🖆 Appropriate use cases

* Selected item identifiers.
* Search queries.
* Small form values.
* Navigation arguments.
* Temporary UI state.

It should not be used as a replacement for databases or persistent storage of large datasets.

# 🗁 Application Lifecycle and Background Work

Android restricts background execution to protect battery life and system performance.

Applications should select background execution mechanisms according to the nature of the task.

### 🖆 Background execution options

| Mechanism | Appropriate use |
|---|---|
| WorkManager | Deferrable, persistent background work |
| Foreground Service | Ongoing work noticeable to the user |
| AlarmManager | Time-based scheduling under applicable restrictions |
| JobScheduler | System-managed scheduled jobs |
| Coroutines | Concurrent work within an existing process and appropriate lifecycle scope |

### 🖆 Background work architecture

```mermaid
flowchart TD
    A[Application Needs Background Work] --> B{Task Requirement}
    B -->|Deferrable Persistent Work| C[WorkManager]
    B -->|Ongoing User-Visible Work| D[Foreground Service]
    B -->|Scheduled Time-Based Event| E[AlarmManager]
    B -->|System-Managed Job| F[JobScheduler]
    B -->|Concurrent In-Process Work| G[Coroutine]
```

A coroutine does not independently guarantee that work survives process termination.

For persistent work, use an appropriate system-managed scheduling API.

# 🗁 Application Lifecycle and Resource Management

Applications must manage resources according to component and process lifecycle states.

Resources may include:

* Camera sessions.
* Microphone access.
* Location subscriptions.
* Sensors.
* Database connections.
* Network listeners.
* UI observers.

### 🖆 Resource management principles

* Acquire resources when they are needed.
* Release resources when their owning component no longer needs them.
* Avoid holding unnecessary references to Activities.
* Cancel lifecycle-bound work when appropriate.
* Avoid assuming that cleanup callbacks always run before process termination.

### 🖆 Lifecycle-aware resource handling

```kotlin
class LocationActivity : AppCompatActivity() {

    override fun onStart() {
        super.onStart()

        startLocationUpdates()
    }

    override fun onStop() {
        stopLocationUpdates()

        super.onStop()
    }

    private fun startLocationUpdates() {
        Log.d("Location", "Start location updates")
    }

    private fun stopLocationUpdates() {
        Log.d("Location", "Stop location updates")
    }
}
```

The exact resource acquisition and release points depend on whether the feature must remain active while the Activity is visible, resumed, or running in the background.

# 🗁 Application Lifecycle and Memory Pressure

Android can terminate background processes when system memory becomes insufficient.

An application should not rely on receiving a final callback before termination.

### 🖆 Memory pressure lifecycle

```mermaid
flowchart TD
    A[Application Running] --> B[Application Backgrounded]
    B --> C[Process Cached]
    C --> D[System Memory Pressure]
    D --> E[Process Selected for Termination]
    E --> F[Process Removed]
    F --> G[User Returns]
    G --> H[Process Recreated]
    H --> I[Restore Persisted State]
```

### 🖆 Important practices

* Save important data before leaving critical workflows.
* Persist user-generated content promptly.
* Avoid relying on static variables for durable state.
* Reconstruct application state from persistent storage.
* Handle Activity recreation correctly.
* Test behavior under process termination.

# 🗁 Application Lifecycle Callbacks and Their Limitations

Android provides lifecycle callbacks for application components, but not all system transitions produce callbacks.

### 🖆 Important callback behavior

| Callback | Purpose | Important limitation |
|---|---|---|
| `Application.onCreate()` | Initialize application process | Runs for each new process |
| `Application.onTerminate()` | Called in certain emulated environments | Not called for normal production process termination |
| `Activity.onPause()` | Activity loses foreground focus | Not a reliable process-death notification |
| `Activity.onStop()` | Activity is no longer visible | Process may remain alive |
| `Service.onDestroy()` | Service cleanup | Not guaranteed before process termination |
| `ProcessLifecycleOwner.onStop()` | Application moved to background | Does not indicate process termination |

### 🖆 Important design principle

Application correctness must not depend on receiving a final lifecycle callback.

Persist important information during normal operation rather than waiting for termination.

# 🗁 Testing Application Lifecycle

Lifecycle testing verifies that an application behaves correctly during startup, navigation, background execution, configuration changes, and process recreation.

### 🖆 Test scenarios

| Scenario | Expected behavior |
|---|---|
| Fresh application launch | Application initializes correctly |
| Navigate to another Activity | Component lifecycle callbacks execute correctly |
| Send application to background | Background transition is handled |
| Return to application | UI state is restored appropriately |
| Rotate device | Activity handles recreation |
| Revoke permission | Application responds to changed authorization |
| Terminate background process | Application can recreate itself |
| Restart device | Persistent application data remains available |

### 🖆 Testing with ADB

Launch an application:

```bash
adb shell monkey -p com.example.app 1
```

Send the application to the background:

```bash
adb shell input keyevent KEYCODE_HOME
```

Inspect application processes:

```bash
adb shell ps -A | grep com.example.app
```

Force-stop the application:

```bash
adb shell am force-stop com.example.app
```

Launch it again:

```bash
adb shell monkey -p com.example.app 1
```

A force-stop is not equivalent to ordinary low-memory process termination. It places the package in a stopped state and prevents normal background execution until the user or another permitted action explicitly starts it again.

# 🗁 Common Application Lifecycle Problems

### 🖆 Application loses user data

**Possible causes:**

* State stored only in memory.
* Activity recreation not handled.
* Process termination.
* Persistent storage not implemented.

**Recommended solution:**

* Use ViewModel for configuration-related UI state.
* Use SavedStateHandle for small restorable state.
* Use Room or DataStore for persistent information.
* Save important user data promptly.

### 🖆 Application performs excessive background work

**Possible causes:**

* Unrestricted background threads.
* Incorrect Service implementation.
* Unnecessary polling.
* Missing lifecycle-aware cancellation.

**Recommended solution:**

* Use WorkManager for deferrable work.
* Use foreground services only when appropriate.
* Cancel unnecessary operations.
* Use lifecycle-aware coroutine scopes.

### 🖆 Application initialization is slow

**Possible causes:**

* Heavy operations in `Application.onCreate()`.
* Synchronous database initialization.
* Excessive dependency initialization.
* Blocking network requests.

**Recommended solution:**

* Keep startup initialization lightweight.
* Move expensive operations off the main thread.
* Initialize dependencies lazily where appropriate.
* Measure startup performance.

### 🖆 Application cleanup does not execute

**Possible causes:**

* Process terminated by the operating system.
* Cleanup relies on `onTerminate()`.
* Service or Activity is destroyed unexpectedly.

**Recommended solution:**

* Persist critical state continuously.
* Use lifecycle-aware resource management.
* Avoid depending on final process callbacks.
* Make operations safe to repeat after recreation.

# 🗁 Application Lifecycle Best Practices

* Keep `Application.onCreate()` lightweight.
* Use Application for process-wide initialization, not Activity-specific state.
* Understand the distinction between Activity and process lifecycle.
* Use ProcessLifecycleOwner for application foreground and background observation.
* Persist important state outside process memory.
* Use ViewModel for UI state across configuration changes.
* Use SavedStateHandle for small restorable state.
* Use Room and DataStore for persistent information.
* Use WorkManager for deferrable persistent background work.
* Release resources according to their ownership and lifecycle.
* Never depend on `Application.onTerminate()` for production cleanup.
* Test process recreation and background execution behavior.

# 🗁 Practical Exercises

### 🖆 Exercise: Observe Application Initialization

1. Create a custom Application class.
2. Override `onCreate()`.
3. Register it in the manifest.
4. Add an Activity to the application.
5. Log Application and Activity initialization.
6. Observe the callback order.

### 🖆 Exercise: Observe Foreground and Background Transitions

1. Add the AndroidX Lifecycle Process dependency.
2. Implement `ProcessLifecycleOwner`.
3. Log foreground and background transitions.
4. Launch the application.
5. Press the Home button.
6. Return to the application.
7. Compare the lifecycle events.

### 🖆 Exercise: Preserve UI State

1. Create a counter application.
2. Store the counter value in a ViewModel.
3. Rotate the device.
4. Verify that the counter value remains available.
5. Add SavedStateHandle.
6. Test state restoration after system-initiated process recreation.

### 🖆 Exercise: Test Process Termination

1. Launch the application.
2. Store important data in persistent storage.
3. Navigate away from the application.
4. Test process termination in a development environment.
5. Launch the application again.
6. Verify that persistent data is restored.
7. Compare the result with data stored only in memory.

### 🖆 Exercise: Implement Background Work

1. Create a WorkManager worker.
2. Schedule a deferrable background task.
3. Move the application to the background.
4. Observe the task execution.
5. Restart the application.
6. Verify the work state and result.

### 🖆 Exercise: Test Resource Management

1. Create an Activity that uses a location or sensor resource.
2. Start resource updates when appropriate.
3. Stop updates when the component no longer needs them.
4. Navigate away from the Activity.
5. Return to the Activity.
6. Verify that resources are not unnecessarily duplicated.

# 🗁 Key Takeaways

* Android applications have process-level and component-level lifecycles.
* The Application class provides process-level initialization.
* Application processes may remain alive after moving to the background.
* ProcessLifecycleOwner observes application foreground and background transitions.
* Activity lifecycle and process lifecycle are separate concepts.
* Android may terminate background processes without a final callback.
* ViewModel preserves UI state across configuration changes.
* SavedStateHandle supports restoration of small state after system-initiated process recreation.
* Room and DataStore provide persistent storage mechanisms.
* WorkManager supports deferrable persistent background work.
* Resource management should follow component ownership and lifecycle.
* Applications must be designed to survive process recreation.

# 🗁 Knowledge Check

1. What is the Android Application Lifecycle?
2. What is the purpose of the Application class?
3. When does `Application.onCreate()` execute?
4. Why can an application have multiple Application instances?
5. What is the difference between application foreground and background states?
6. What does ProcessLifecycleOwner observe?
7. How does Application lifecycle differ from Activity lifecycle?
8. Why should `Application.onTerminate()` not be used for production cleanup?
9. What happens when Android terminates an application process?
10. How does ViewModel help preserve UI state?
11. What is the purpose of SavedStateHandle?
12. When should WorkManager be used?
13. Why are coroutines alone insufficient for persistent background work?
14. How should applications manage resources during lifecycle transitions?
15. Why should important data be persisted continuously?

**You are ready to move on when:** you can explain application and process lifecycle behavior, distinguish process state from Activity state, implement lifecycle observation, preserve application state, and design applications that handle background execution and process recreation correctly.
