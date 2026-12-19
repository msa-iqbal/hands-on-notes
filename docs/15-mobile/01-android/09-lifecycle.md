# Android Activity and Application Lifecycle

The Android lifecycle describes how the Android operating system manages application components as they are created, started, resumed, paused, stopped, and destroyed.

Android applications do not control their execution environment completely. The operating system manages processes, activities, services, and other components according to system resources, user interactions, and application state.

Understanding lifecycle behavior is essential for building applications that:

* Preserve user data during configuration changes.
* Handle interruptions correctly.
* Avoid memory leaks.
* Manage background and foreground operations.
* Release resources when they are no longer needed.
* Restore application state after process recreation.
* Provide a consistent user experience.

# 🗁 What Is the Android Lifecycle?

The Android lifecycle represents the sequence of states and callback methods through which an Android component moves during its existence.

An Activity, for example, can move through these states:

* Created.
* Started.
* Resumed.
* Paused.
* Stopped.
* Destroyed.

Android calls lifecycle callback methods to notify an Activity about these transitions.

The Activity responds by initializing UI components, starting or stopping appropriate operations, saving temporary state, and releasing resources.

# 🗁 Android Lifecycle Components

Android has several application components with their own lifecycle behavior.

| Component | Lifecycle responsibility |
|---|---|
| Activity | Manages a screen and user interaction |
| Service | Performs operations without directly providing a user interface |
| Fragment | Manages a reusable portion of an Activity's UI |
| Application | Provides application-wide initialization and process-level callbacks |
| ViewModel | Holds UI-related state across configuration changes |
| Process | Represents the operating-system process hosting application components |

Each component has different lifecycle rules.

This document focuses primarily on Activity and application lifecycle management.

# 🗁 Activity Lifecycle Overview

An Activity moves through several lifecycle states as the user interacts with the application or the system changes its visibility.

The main lifecycle callbacks are:

| Callback | Purpose |
|---|---|
| `onCreate()` | Initializes the Activity |
| `onStart()` | Makes the Activity visible |
| `onResume()` | Makes the Activity active and ready for interaction |
| `onPause()` | Indicates that the Activity is losing foreground interaction |
| `onStop()` | Indicates that the Activity is no longer visible |
| `onRestart()` | Called when a stopped Activity is about to start again |
| `onDestroy()` | Called when the Activity is being destroyed |

# 🗁 Activity Lifecycle Diagram

```mermaid
flowchart TD
    A["Activity created"] --> B["onCreate()"]
    B --> C["onStart()"]
    C --> D["onResume()"]
    D --> E{"Losing foreground interaction?"}
    E -->|Yes| F["onPause()"]
    F --> G{"Still visible?"}
    G -->|Yes| D
    G -->|No| H["onStop()"]
    H --> I{"Activity restarting?"}
    I -->|Yes| J["onRestart()"]
    J --> C
    I -->|No| K["onDestroy()"]
```

This diagram represents a typical lifecycle path. Actual callback sequences depend on the system, navigation, multi-window behavior, and whether the Activity is recreated or its process is terminated.

# 🗁 onCreate()

`onCreate()` is called when an Activity is first created.

It is generally used for initial Activity setup.

Common responsibilities include:

* Initializing the user interface.
* Setting the content view.
* Initializing ViewModels.
* Configuring UI event listeners.
* Restoring previously saved state.
* Setting up adapters and other UI-related objects.

Example:

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_main)

        val title = findViewById<TextView>(R.id.title)

        title.text = getString(R.string.welcome_message)
    }
}
```

For Jetpack Compose:

```kotlin
class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            MyApplicationTheme {
                MainScreen()
            }
        }
    }
}
```

`onCreate()` should perform initialization, not long-running operations that block the main thread.

# 🗁 onStart()

`onStart()` is called when the Activity becomes visible to the user.

At this stage, the Activity may not yet be in the foreground interaction state.

Typical responsibilities include:

* Registering listeners needed while the Activity is visible.
* Starting UI-related observation.
* Preparing visual components.
* Registering appropriate lifecycle-aware observers.

Example:

```kotlin
override fun onStart() {
    super.onStart()

    // Activity is becoming visible.
}
```

An Activity can be visible while another Activity has foreground interaction, particularly in multi-window scenarios.

# 🗁 onResume()

`onResume()` is called when the Activity enters the resumed state.

The Activity is generally the foreground interaction target and can receive user input.

Common responsibilities include:

* Starting foreground-only UI operations.
* Resuming animations.
* Resuming camera or sensor interaction when appropriate.
* Restoring interactive behavior.
* Restarting operations that were paused.

Example:

```kotlin
override fun onResume() {
    super.onResume()

    // Resume operations that require active interaction.
}
```

Do not assume that every resumed Activity is the only visible Activity on the screen.

Modern Android supports multi-window behavior and multiple resumed activities, with a distinction between resumed and top-resumed states.

# 🗁 onPause()

`onPause()` is called when an Activity is losing the resumed state.

This can happen when:

* Another Activity comes to the foreground.
* A dialog or system interface interrupts interaction.
* The user enters another application.
* The Activity is partially obscured.
* The system changes the Activity's interaction state.

Common responsibilities include:

* Pausing animations.
* Pausing camera previews.
* Stopping foreground-only interactions.
* Releasing resources that should not remain active.
* Saving small pieces of transient state when necessary.

Example:

```kotlin
override fun onPause() {
    super.onPause()

    // Pause operations that require foreground interaction.
}
```

Keep `onPause()` fast.

Avoid database transactions, network requests, or lengthy operations inside this callback.

# 🗁 onStop()

`onStop()` is called when an Activity is no longer visible to the user.

Typical responsibilities include:

* Stopping UI-related updates.
* Unregistering listeners.
* Releasing resources not needed while stopped.
* Saving persistent data when appropriate.
* Stopping expensive visual operations.

Example:

```kotlin
override fun onStop() {
    super.onStop()

    // Stop operations that require Activity visibility.
}
```

An Activity may remain in memory after `onStop()` and can later become visible again.

# 🗁 onRestart()

`onRestart()` is called when a stopped Activity is about to start again.

It is followed by `onStart()`.

Example:

```kotlin
override fun onRestart() {
    super.onRestart()

    // Prepare the Activity for becoming visible again.
}
```

A typical sequence is:

```text
onStop()
    |
    v
onRestart()
    |
    v
onStart()
    |
    v
onResume()
```

`onRestart()` is not called when an Activity is created for the first time.

# 🗁 onDestroy()

`onDestroy()` is called before an Activity is destroyed through normal lifecycle management.

Common reasons include:

* The Activity calls `finish()`.
* The system recreates the Activity after a configuration change.
* The Activity is otherwise being permanently removed.

Example:

```kotlin
override fun onDestroy() {
    super.onDestroy()

    // Release Activity-owned resources.
}
```

Important points:

* `onDestroy()` is not guaranteed when the operating system terminates the application process.
* Do not rely on it as the only place to save important data.
* Release resources at the appropriate lifecycle stage.
* Avoid retaining Activity references in long-lived objects.

# 🗁 Complete Activity Lifecycle Example

The following example logs lifecycle callbacks.

```kotlin
class MainActivity : AppCompatActivity() {

    private val tag = "ActivityLifecycle"

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Log.d(tag, "onCreate")

        setContentView(R.layout.activity_main)
    }

    override fun onStart() {
        super.onStart()
        Log.d(tag, "onStart")
    }

    override fun onResume() {
        super.onResume()
        Log.d(tag, "onResume")
    }

    override fun onPause() {
        super.onPause()
        Log.d(tag, "onPause")
    }

    override fun onStop() {
        super.onStop()
        Log.d(tag, "onStop")
    }

    override fun onRestart() {
        super.onRestart()
        Log.d(tag, "onRestart")
    }

    override fun onDestroy() {
        super.onDestroy()
        Log.d(tag, "onDestroy")
    }
}
```

Import:

```kotlin
import android.os.Bundle
import android.util.Log
import androidx.appcompat.app.AppCompatActivity
```

Observe the output through Android Studio Logcat.

# 🗁 Typical Lifecycle Sequences

**Launching an Activity**

```text
onCreate()
onStart()
onResume()
```

**Opening Another Full-Screen Activity**

The original Activity may receive:

```text
onPause()
onStop()
```

The new Activity receives:

```text
onCreate()
onStart()
onResume()
```

**Returning to the Previous Activity**

The previous Activity may receive:

```text
onRestart()
onStart()
onResume()
```

**Finishing an Activity**

A typical sequence is:

```text
onPause()
onStop()
onDestroy()
```

**Configuration Change**

A typical Activity recreation sequence is:

```text
Old Activity:
onPause()
onStop()
onDestroy()

New Activity:
onCreate()
onStart()
onResume()
```

The exact sequence can vary depending on the Activity's current state and the system operation.

# 🗁 Activity State and Saved Instance State

Android can destroy and recreate an Activity when configuration changes occur.

Examples include:

* Screen rotation.
* Window size changes.
* Language changes.
* Font scale changes.
* Night-mode changes.

When an Activity is recreated, its previous in-memory instance is no longer available.

Android provides saved instance state APIs to preserve small amounts of temporary UI state.

The primary methods are:

* `onSaveInstanceState()`
* `onCreate(savedInstanceState)`
* `onRestoreInstanceState()`

# 🗁 Saving Activity State

Override `onSaveInstanceState()` to save small pieces of transient state.

Example:

```kotlin
class MainActivity : AppCompatActivity() {

    private var counter = 0

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        counter = savedInstanceState?.getInt("counter") ?: 0

        setContentView(R.layout.activity_main)
    }

    override fun onSaveInstanceState(outState: Bundle) {
        outState.putInt("counter", counter)

        super.onSaveInstanceState(outState)
    }
}
```

The saved value can be restored when the Activity is recreated.

The Bundle should contain relatively small, lightweight state rather than large objects or complete application datasets.

# 🗁 Restoring Activity State

The saved instance state Bundle is available through `onCreate()`.

It can also be handled using `onRestoreInstanceState()`.

Example:

```kotlin
override fun onRestoreInstanceState(savedInstanceState: Bundle) {
    super.onRestoreInstanceState(savedInstanceState)

    counter = savedInstanceState.getInt("counter")
}
```

`onRestoreInstanceState()` is called after `onStart()` when there is saved instance state to restore.

You can restore the state in `onCreate()` instead when that better fits the initialization flow.

Avoid restoring the same state twice unnecessarily.

# 🗁 View State Restoration

Android Views can automatically save and restore some of their own state.

For example, standard editable text Views can preserve their text when they have valid IDs and state saving is enabled.

Example:

```xml
<EditText
    android:id="@+id/username"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:hint="@string/username" />
```

Android can restore the text when the Activity is recreated under supported conditions.

Custom Views may need to implement their own state-saving behavior.

# 🗁 ViewModel and Configuration Changes

A ViewModel stores UI-related data independently from a specific Activity instance.

When an Activity is recreated due to a configuration change, its ViewModel can remain available through the same ViewModel store.

Example:

```kotlin
class MainViewModel : ViewModel() {

    var counter: Int = 0
}
```

Activity:

```kotlin
class MainActivity : AppCompatActivity() {

    private val viewModel: MainViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        viewModel.counter++
    }
}
```

Required dependency for the Activity ViewModel delegate:

```kotlin
implementation("androidx.activity:activity-ktx:<version>")
implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:<version>")
```

Use versions compatible with the project's dependency configuration.

A ViewModel does not automatically survive process death. Use saved-state mechanisms or persistent storage when data must be recovered after process recreation.

# 🗁 SavedStateHandle

`SavedStateHandle` allows a ViewModel to access saved state.

Example:

```kotlin
class MainViewModel(
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {

    var counter: Int
        get() = savedStateHandle["counter"] ?: 0
        set(value) {
            savedStateHandle["counter"] = value
        }
}
```

`SavedStateHandle` is suitable for small transient state that should be restored after supported system-driven process recreation.

It is not a replacement for persistent storage.

Use databases, DataStore, or other durable storage mechanisms for important application data.

# 🗁 Lifecycle and Configuration Changes

A configuration change occurs when the device or application environment changes in a way that affects resource or UI configuration.

Common examples:

| Configuration change | Example |
|---|---|
| Orientation | Portrait to landscape |
| Locale | English to Bengali |
| Night mode | Light to dark |
| Screen size | Window resizing |
| Font scale | Larger system text |
| Display density | Display configuration changes |

Android may destroy and recreate an Activity to apply the new configuration.

Resource qualifiers help Android select the correct resources after the change.

# 🗁 Handling Configuration Changes

The recommended approach is usually to allow Android to recreate the Activity and preserve important UI state using ViewModel and saved-state APIs.

Avoid declaring configuration changes in the manifest merely to prevent Activity recreation.

Example of a specialized configuration declaration:

```xml
<activity
    android:name=".MainActivity"
    android:configChanges="orientation|screenSize" />
```

When an Activity handles a declared configuration change itself, Android can call:

```kotlin
override fun onConfigurationChanged(newConfig: Configuration) {
    super.onConfigurationChanged(newConfig)

    // Respond to the configuration change.
}
```

This approach requires the application to correctly handle all affected resources and UI behavior.

Use it only when there is a specific technical reason and the application is designed to manage those changes.

# 🗁 Activity Lifecycle and Multi-Window Mode

Android supports multi-window environments where multiple applications or Activities can remain visible.

Examples include:

* Split-screen mode.
* Freeform windows on supported devices.
* Desktop-style window management.

In multi-window environments:

* An Activity may remain visible without being the primary interaction target.
* More than one Activity may be in the resumed state.
* Visibility and foreground interaction are not identical concepts.

For operations that specifically require the top interactive Activity, Android provides the top-resumed lifecycle concept.

Relevant callback:

```kotlin
override fun onTopResumedActivityChanged(isTopResumedActivity: Boolean) {
    super.onTopResumedActivityChanged(isTopResumedActivity)

    if (isTopResumedActivity) {
        // Activity has top-resumed status.
    } else {
        // Activity no longer has top-resumed status.
    }
}
```

This callback is available on supported Android versions. Check the minimum API level and compatibility requirements before using it.

# 🗁 Activity Lifecycle and Process Death

Android manages application processes according to available system resources.

An application can be stopped or terminated while it is in the background.

Important distinctions:

| Event | Meaning |
|---|---|
| Activity destruction | A specific Activity instance is destroyed |
| Process death | The operating system terminates the application process |
| Configuration recreation | Android creates a replacement Activity instance |
| Application restart | A new application process may be created |

Process termination does not guarantee that lifecycle callbacks will run first.

Therefore:

* Save important data before it is at risk.
* Do not rely on `onStop()` or `onDestroy()` for critical persistence.
* Keep durable data in persistent storage.
* Restore transient UI state using saved-state mechanisms.

# 🗁 Application Class Lifecycle

The `Application` class represents the application object within a process.

It can be used for application-wide initialization.

Example:

```kotlin
class MyApplication : Application() {

    override fun onCreate() {
        super.onCreate()

        // Initialize process-wide application dependencies.
    }
}
```

Register it in the manifest:

```xml
<application
    android:name=".MyApplication"
    android:label="@string/app_name">

</application>
```

`Application.onCreate()` runs when the application process is initialized, before its application components are created.

It is not a guaranteed application-wide shutdown callback.

# 🗁 Application Activity Lifecycle Callbacks

The `Application` class can register callbacks that observe Activity lifecycle events.

Example:

```kotlin
class MyApplication : Application() {

    override fun onCreate() {
        super.onCreate()

        registerActivityLifecycleCallbacks(
            object : ActivityLifecycleCallbacks {

                override fun onActivityCreated(
                    activity: Activity,
                    savedInstanceState: Bundle?
                ) {
                    Log.d("AppLifecycle", "Activity created")
                }

                override fun onActivityStarted(activity: Activity) {
                    Log.d("AppLifecycle", "Activity started")
                }

                override fun onActivityResumed(activity: Activity) {
                    Log.d("AppLifecycle", "Activity resumed")
                }

                override fun onActivityPaused(activity: Activity) {
                    Log.d("AppLifecycle", "Activity paused")
                }

                override fun onActivityStopped(activity: Activity) {
                    Log.d("AppLifecycle", "Activity stopped")
                }

                override fun onActivitySaveInstanceState(
                    activity: Activity,
                    outState: Bundle
                ) {
                    Log.d("AppLifecycle", "Activity state saved")
                }

                override fun onActivityDestroyed(activity: Activity) {
                    Log.d("AppLifecycle", "Activity destroyed")
                }
            }
        )
    }
}
```

Required imports:

```kotlin
import android.app.Activity
import android.app.Application
import android.os.Bundle
import android.util.Log
```

This API is useful for observing Activity transitions across an application process.

Do not use it as a replacement for proper component-specific lifecycle management.

# 🗁 Lifecycle-Aware Components

AndroidX Lifecycle provides APIs for observing lifecycle states without manually managing every callback.

Important classes include:

* `LifecycleOwner`
* `Lifecycle`
* `LifecycleObserver`
* `DefaultLifecycleObserver`
* `LifecycleEventObserver`

A `LifecycleOwner` exposes a lifecycle that other components can observe.

Activities and Fragments using AndroidX lifecycle integration provide lifecycle information to dependent components.

# 🗁 DefaultLifecycleObserver

A lifecycle observer can respond to lifecycle events.

Example:

```kotlin
class MyLifecycleObserver : DefaultLifecycleObserver {

    override fun onStart(owner: LifecycleOwner) {
        Log.d("Lifecycle", "Started")
    }

    override fun onResume(owner: LifecycleOwner) {
        Log.d("Lifecycle", "Resumed")
    }

    override fun onPause(owner: LifecycleOwner) {
        Log.d("Lifecycle", "Paused")
    }

    override fun onStop(owner: LifecycleOwner) {
        Log.d("Lifecycle", "Stopped")
    }
}
```

Register the observer:

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        lifecycle.addObserver(MyLifecycleObserver())
    }
}
```

Lifecycle-aware components can automatically coordinate their work with the owner's lifecycle.

# 🗁 Lifecycle-Aware Coroutine Collection

Kotlin coroutines can be tied to an Activity or Fragment lifecycle.

AndroidX provides lifecycle-aware coroutine APIs.

Example:

```kotlin
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.uiState.collect { state ->
            render(state)
        }
    }
}
```

Required imports:

```kotlin
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.lifecycleScope
import androidx.lifecycle.repeatOnLifecycle
import kotlinx.coroutines.launch
```

`repeatOnLifecycle()` starts the collection when the lifecycle reaches the requested state and cancels the collection when it falls below that state.

When the lifecycle becomes active again, the block is launched again.

This pattern is useful for observing UI state without unnecessarily collecting updates while the Activity is stopped.

# 🗁 Fragment Lifecycle

Fragments have their own lifecycle in addition to their host Activity's lifecycle.

A Fragment can be created, attached, started, resumed, paused, stopped, detached, and destroyed.

Important Fragment callbacks include:

| Callback | Purpose |
|---|---|
| `onAttach()` | Fragment attaches to its host |
| `onCreate()` | Initializes Fragment state |
| `onCreateView()` | Creates the Fragment's View |
| `onViewCreated()` | View creation is complete |
| `onStart()` | Fragment becomes visible |
| `onResume()` | Fragment becomes active |
| `onPause()` | Fragment loses resumed state |
| `onStop()` | Fragment becomes invisible |
| `onDestroyView()` | Fragment's View is destroyed |
| `onDestroy()` | Fragment instance is destroyed |
| `onDetach()` | Fragment detaches from its host |

The Fragment's View lifecycle is separate from the Fragment instance lifecycle.

This distinction is important because a Fragment can remain alive after its View has been destroyed.

# 🗁 Fragment View Lifecycle

A Fragment can outlive its View.

For example, a Fragment placed on the back stack may have its View destroyed while the Fragment instance remains managed by the FragmentManager.

Use `viewLifecycleOwner` when observing data that updates the Fragment's View.

Example:

```kotlin
class ProfileFragment : Fragment(R.layout.fragment_profile) {

    override fun onViewCreated(
        view: View,
        savedInstanceState: Bundle?
    ) {
        super.onViewCreated(view, savedInstanceState)

        viewModel.profile.observe(viewLifecycleOwner) { profile ->
            // Update Fragment views.
        }
    }
}
```

This ensures that the observer follows the View lifecycle rather than unnecessarily retaining references to destroyed Views.

# 🗁 Compose Lifecycle Integration

Jetpack Compose applications also interact with Android lifecycle APIs.

Compose provides lifecycle-aware state collection through AndroidX lifecycle integration.

Example:

```kotlin
@Composable
fun ProfileScreen(viewModel: ProfileViewModel) {

    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    ProfileContent(uiState)
}
```

This approach collects a Flow in a lifecycle-aware manner.

It helps avoid unnecessary UI state collection while the application is not in an appropriate lifecycle state.

Required dependencies should include compatible versions of Lifecycle runtime Compose.

# 🗁 Lifecycle and Background Work

An Activity should not perform long-running background operations directly inside lifecycle callbacks.

Examples of background operations include:

* Uploading files.
* Downloading data.
* Synchronizing application records.
* Processing large datasets.
* Performing scheduled maintenance.

Choose the appropriate Android API according to the work's requirements.

| Requirement | Recommended approach |
|---|---|
| UI-related asynchronous work | Kotlin coroutines |
| Work that should continue beyond a screen | ViewModel and suitable application-scoped architecture |
| Deferrable persistent background work | WorkManager |
| User-visible ongoing work | Appropriate foreground service |
| Scheduled alarms | AlarmManager when its exact scheduling semantics are needed |

The Activity lifecycle should not be treated as a background job scheduler.

# 🗁 Lifecycle and Memory Management

Improper lifecycle management can cause memory leaks and unnecessary resource consumption.

Common problems include:

* Retaining an Activity reference in a singleton.
* Keeping listeners registered after the Activity stops.
* Running unnecessary background operations.
* Retaining destroyed Views.
* Holding camera or sensor resources longer than necessary.
* Collecting UI data after the screen is no longer active.

Best practices:

* Use lifecycle-aware APIs.
* Release resources at appropriate lifecycle transitions.
* Avoid storing Activity or View references in long-lived objects.
* Use ViewModel for UI-related state.
* Use `viewLifecycleOwner` for Fragment View observers.
* Cancel operations when their owning lifecycle ends.
* Use application Context only when an Activity Context is unnecessary.

# 🗁 Common Lifecycle Mistakes

**Mistake: Saving Important Data Only in onDestroy()**

`onDestroy()` is not guaranteed during process termination.

Better approach:

* Persist important changes when they occur.
* Use a database or durable storage.
* Use saved instance state for small temporary UI state.

**Mistake: Performing Network Requests in onPause()**

`onPause()` should remain fast.

Better approach:

* Use coroutines or suitable background-work APIs.
* Persist data before it is at risk.
* Avoid blocking lifecycle callbacks.

**Mistake: Treating onStop() as Application Shutdown**

An Activity can stop and later restart.

Better approach:

* Use the appropriate lifecycle callback for each resource.
* Distinguish Activity visibility from process termination.

**Mistake: Assuming ViewModel Survives Process Death**

A ViewModel survives configuration changes but is not itself persistent storage.

Better approach:

* Use `SavedStateHandle` for small restorable state.
* Use Room, DataStore, or another persistent storage mechanism for durable data.

**Mistake: Ignoring Fragment View Lifecycle**

A Fragment can outlive its View.

Better approach:

* Observe UI data with `viewLifecycleOwner`.
* Clear View Binding references in `onDestroyView()` when using a binding pattern that holds a View reference.

**Mistake: Keeping Expensive Resources Active in the Background**

Camera, sensors, and other resources may consume power and conflict with other applications.

Better approach:

* Stop or release them when the Activity no longer has the required lifecycle state.
* Reacquire resources when appropriate.

# 🗁 Lifecycle Testing

Lifecycle behavior should be tested rather than assumed.

Android provides testing tools for Activity and Fragment lifecycle scenarios.

Common testing tools include:

* ActivityScenario.
* FragmentScenario.
* Espresso.
* UI Automator.
* Android Emulator.

# 🗁 ActivityScenario

`ActivityScenario` can launch an Activity and move it through lifecycle states during tests.

Example:

```kotlin
@RunWith(AndroidJUnit4::class)
class MainActivityTest {

    @Test
    fun activityCanBeCreated() {
        ActivityScenario.launch(MainActivity::class.java).use { scenario ->

            scenario.onActivity { activity ->
                assertNotNull(activity)
            }
        }
    }
}
```

Move an Activity to a specific state:

```kotlin
ActivityScenario.launch(MainActivity::class.java).use { scenario ->

    scenario.moveToState(Lifecycle.State.CREATED)

    scenario.moveToState(Lifecycle.State.RESUMED)
}
```

The exact states available depend on the testing API.

# 🗁 Testing Configuration Changes

ActivityScenario supports recreation testing.

Example:

```kotlin
@Test
fun activityRestoresStateAfterRecreation() {
    ActivityScenario.launch(MainActivity::class.java).use { scenario ->

        scenario.recreate()

        scenario.onActivity { activity ->
            // Verify that the expected state was restored.
        }
    }
}
```

This helps verify whether UI state is preserved after Activity recreation.

It does not replace testing actual process-death restoration or all device configuration scenarios.

# 🗁 Lifecycle Debugging

Android Studio provides several tools for investigating lifecycle behavior.

**Logcat**

Use lifecycle logging to inspect callback sequences.

**Debugger**

Set breakpoints inside lifecycle callbacks.

**Layout Inspector**

Inspect the current View hierarchy.

**Memory Profiler**

Investigate memory usage and possible Activity or View leaks.

**Emulator**

Test orientation changes, background transitions, and multi-window behavior.

Useful commands:

```bash
adb shell dumpsys activity activities
```

Inspect Activity and task information.

```bash
adb logcat
```

View device logs.

```bash
adb shell am force-stop com.example.myapp
```

Force-stop an application for testing process-related behavior.

A force-stop is not equivalent to every form of operating-system process termination. Use appropriate test scenarios for the behavior being investigated.

# 🗁 Activity Lifecycle Best Practices

* Initialize Activity UI in `onCreate()`.
* Keep lifecycle callbacks lightweight.
* Use `onStart()` and `onStop()` for operations tied to visibility.
* Use `onResume()` and `onPause()` for operations tied to active interaction.
* Preserve small temporary state with saved instance state.
* Use ViewModel for state that must survive configuration changes.
* Use `SavedStateHandle` for small restorable ViewModel state.
* Persist important data using durable storage.
* Do not rely on `onDestroy()` for critical cleanup or saving data.
* Use lifecycle-aware coroutine collection.
* Respect Fragment View lifecycle separately from Fragment lifecycle.
* Release camera, sensor, and other resources appropriately.
* Test configuration changes and process recreation scenarios.
* Avoid retaining Activity and View references beyond their intended lifetimes.

# 🗁 Practical Exercises

**Exercise 1: Observe Activity Lifecycle**

* Create a new Android Activity.
* Override all major lifecycle callbacks.
* Add Logcat messages.
* Launch the application.
* Observe callback sequences.
* Press Home and return to the application.

**Exercise 2: Test Activity Navigation**

* Create two Activities.
* Navigate from the first Activity to the second.
* Return using the Back action.
* Observe the lifecycle callbacks of both Activities.

**Exercise 3: Preserve Counter State**

* Add a counter to the Activity.
* Increment the counter using a button.
* Save the counter using `onSaveInstanceState()`.
* Rotate the device.
* Verify that the counter is restored.

**Exercise 4: Implement ViewModel State**

* Create a ViewModel.
* Store a counter inside it.
* Access it from the Activity.
* Rotate the device.
* Verify that the ViewModel instance is retained across configuration recreation.

**Exercise 5: Implement SavedStateHandle**

* Create a ViewModel with `SavedStateHandle`.
* Store a small text value.
* Recreate the Activity.
* Verify that the state is restored.
* Compare this behavior with ordinary ViewModel properties.

**Exercise 6: Test Fragment View Lifecycle**

* Create a Fragment.
* Observe data using `viewLifecycleOwner`.
* Navigate away from the Fragment.
* Return to it.
* Inspect the View creation and destruction callbacks.

**Exercise 7: Implement Lifecycle-Aware Flow Collection**

* Create a ViewModel exposing a StateFlow.
* Collect it using `repeatOnLifecycle()`.
* Move the application into the background.
* Return to the application.
* Observe collection behavior.

**Exercise 8: Investigate Process Recreation**

* Save important application state.
* Place the application in the background.
* Use suitable emulator or device testing techniques to simulate process termination.
* Relaunch the application.
* Verify that durable and saved UI state are restored correctly.

# 🗁 Official Documentation

* [Activity Lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle)
* [Save UI States](https://developer.android.com/topic/libraries/architecture/saving-states)
* [ViewModel Overview](https://developer.android.com/topic/libraries/architecture/viewmodel)
* [SavedStateHandle](https://developer.android.com/topic/libraries/architecture/viewmodel-savedstate)
* [Lifecycle-Aware Components](https://developer.android.com/topic/libraries/architecture/lifecycle)
* [Lifecycle-Aware Coroutines](https://developer.android.com/topic/libraries/architecture/coroutines)
* [Fragment Lifecycle](https://developer.android.com/guide/fragments/lifecycle)
* [Application Class](https://developer.android.com/reference/android/app/Application)
* [ActivityScenario](https://developer.android.com/reference/androidx/test/core/app/ActivityScenario)
* [Process Lifecycle](https://developer.android.com/reference/androidx/lifecycle/ProcessLifecycleOwner)

# 🗁 Final Notes

The Android lifecycle determines how application components respond to system events, user navigation, configuration changes, and resource constraints.

A reliable Android application must distinguish between Activity destruction, configuration recreation, and process termination.

Use lifecycle callbacks for component coordination, ViewModel for UI-related state, saved-state APIs for small restorable values, and persistent storage for important application data.

The next topic is Navigation, which explains how to move between Activities, Fragments, and application destinations while managing navigation history and user interaction.
