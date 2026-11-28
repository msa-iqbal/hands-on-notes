# Android Activities

An Activity is an Android application component that provides an entry point for user interaction.

An application commonly uses multiple activities to represent different screens, workflows, and user-facing features.

For example, an e-commerce application might contain:

* Login Activity
* Home Activity
* Product Details Activity
* Shopping Cart Activity
* Checkout Activity
* Settings Activity

Activities are managed by the Android framework, which controls their creation, lifecycle, task placement, and interaction with the system.

# 🗁 Understanding Activity Architecture

An Activity acts as a user-facing component that connects application logic with the Android user interface.

It can display layouts, process user input, navigate to other activities, and interact with system services.

### 🖆 Activity architecture

```mermaid
flowchart TD
    A[Android System] --> B[Activity Manager]
    B --> C[Application Process]
    C --> D[Activity Instance]
    D --> E[Application Logic]
    D --> F[User Interface]
    F --> G[User Interaction]
    G --> D
```

### 🖆 Activity responsibilities

* Display a screen.
* Handle user interactions.
* Manage screen-specific state.
* Coordinate navigation.
* Request application data.
* Communicate with other components.
* Respond to lifecycle changes.

# 🗁 Creating an Activity

Activities are usually implemented as Kotlin or Java classes that inherit from `Activity` or one of its subclasses.

Android applications commonly use `ComponentActivity` or `AppCompatActivity`, depending on their architecture and dependencies.

### 🖆 Basic Activity structure

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_main)
    }
}
```

### 🖆 Important elements

| Element | Purpose |
|---|---|
| `MainActivity` | Activity class |
| `AppCompatActivity` | Activity base class from AndroidX |
| `onCreate()` | Initializes the activity |
| `savedInstanceState` | Contains previously saved state when available |
| `setContentView()` | Sets the activity's content layout |

Modern Android applications may use Jetpack Compose instead of XML layouts.

### 🖆 Activity with Jetpack Compose

```kotlin
class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            Text("Hello Android")
        }
    }
}
```

# 🗁 Activity Declaration

An Activity must be declared in the application's manifest unless it is generated or configured through an appropriate build-time mechanism.

### 🖆 AndroidManifest.xml

```xml
<application
    android:label="Example App"
    android:theme="@style/Theme.Example">

    <activity
        android:name=".MainActivity"
        android:exported="true">

        <intent-filter>
            <action android:name="android.intent.action.MAIN" />

            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>

    </activity>

</application>
```

### 🖆 Important manifest attributes

| Attribute | Description |
|---|---|
| `android:name` | Activity class name |
| `android:exported` | Controls external component accessibility |
| `android:theme` | Defines the activity theme |
| `android:label` | Defines the activity label |
| `android:launchMode` | Controls activity instance reuse behavior |
| `android:screenOrientation` | Configures orientation behavior, subject to platform rules |

The `MAIN` action and `LAUNCHER` category identify an activity that can serve as an application launcher entry point.

# 🗁 Activity Lifecycle

The Activity Lifecycle describes the states an activity moves through while being created, displayed, paused, stopped, restarted, or destroyed.

Android invokes lifecycle callbacks to notify an activity about these transitions.

### 🖆 Lifecycle callbacks

| Callback | Responsibility |
|---|---|
| `onCreate()` | Initializes the activity |
| `onStart()` | Makes the activity visible |
| `onResume()` | Prepares the activity for user interaction |
| `onPause()` | Activity loses foreground interaction |
| `onStop()` | Activity is no longer visible |
| `onRestart()` | Activity is about to restart after being stopped |
| `onDestroy()` | Activity is being destroyed |

### 🖆 Activity lifecycle flow

```mermaid
flowchart TD
    A[Activity Created] --> B[onCreate]
    B --> C[onStart]
    C --> D[onResume]
    D --> E[Activity Running]
    E --> F[onPause]
    F --> G{Activity Visible?}
    G -->|Yes| D
    G -->|No| H[onStop]
    H --> I{Activity Restarting?}
    I -->|Yes| J[onRestart]
    J --> C
    I -->|No| K[onDestroy]
```

The lifecycle is not always a simple linear sequence. Multi-window behavior, configuration changes, process termination, and system-managed transitions can affect callback sequences.

# 🗁 onCreate()

`onCreate()` is called when an activity instance is created.

It is generally used for initial setup.

Common operations include:

* Initializing application state.
* Setting up the user interface.
* Configuring event listeners.
* Restoring saved instance state.
* Initializing activity-scoped objects.

### 🖆 Example

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_main)

        Log.d("ActivityLifecycle", "onCreate called")
    }
}
```

### 🖆 Important considerations

* Call the superclass implementation.
* Avoid blocking operations.
* Initialize only resources required by the activity.
* Restore appropriate state when available.

# 🗁 onStart()

`onStart()` is called when an activity becomes visible to the user.

The activity may still be transitioning toward the foreground.

### 🖆 Example

```kotlin
override fun onStart() {
    super.onStart()

    Log.d("ActivityLifecycle", "onStart called")
}
```

Typical responsibilities include registering resources needed while the activity is visible.

# 🗁 onResume()

`onResume()` is called when the activity enters the foreground and becomes ready for user interaction.

This is commonly called the resumed state.

### 🖆 Example

```kotlin
override fun onResume() {
    super.onResume()

    Log.d("ActivityLifecycle", "onResume called")
}
```

Typical responsibilities include:

* Starting foreground-only animations.
* Resuming camera previews when appropriate.
* Resuming UI-related updates.
* Enabling interaction-dependent resources.

An activity can be visible without being the currently resumed activity, particularly in multi-window and multi-resume scenarios.

# 🗁 onPause()

`onPause()` is called when an activity loses foreground interaction.

This can happen when another activity or system interface takes focus.

### 🖆 Example

```kotlin
override fun onPause() {
    super.onPause()

    Log.d("ActivityLifecycle", "onPause called")
}
```

Typical responsibilities include:

* Pausing animations.
* Temporarily stopping foreground-only updates.
* Releasing resources that should not remain active.
* Persisting small amounts of transient state.

Avoid performing lengthy operations in `onPause()` because the callback should complete quickly.

# 🗁 onStop()

`onStop()` is called when the activity is no longer visible.

This commonly happens when another activity completely covers it or the user navigates away.

### 🖆 Example

```kotlin
override fun onStop() {
    super.onStop()

    Log.d("ActivityLifecycle", "onStop called")
}
```

Typical responsibilities include:

* Releasing resources needed only while visible.
* Unregistering visibility-dependent listeners.
* Stopping UI-related work.
* Persisting appropriate application state.

# 🗁 onRestart()

`onRestart()` is called when a stopped activity is about to start again.

It is followed by `onStart()`.

### 🖆 Example

```kotlin
override fun onRestart() {
    super.onRestart()

    Log.d("ActivityLifecycle", "onRestart called")
}
```

This callback can be used for operations required when returning to an activity after it has been stopped.

# 🗁 onDestroy()

`onDestroy()` is called before an activity instance is destroyed.

This can happen when:

* The activity finishes.
* The system destroys the activity during a configuration change.
* The system is otherwise destroying the activity instance.

### 🖆 Example

```kotlin
override fun onDestroy() {
    super.onDestroy()

    Log.d("ActivityLifecycle", "onDestroy called")
}
```

Use this callback for final cleanup of resources owned by the activity instance.

Do not rely on `onDestroy()` as a guaranteed notification before process termination. Android can terminate an application process without invoking it.

# 🗁 Activity Lifecycle Logging

Lifecycle logging helps developers understand how an activity behaves during navigation and system events.

### 🖆 Complete example

```kotlin
class MainActivity : AppCompatActivity() {

    private val tag = "ActivityLifecycle"

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        Log.d(tag, "onCreate")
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

### 🖆 Inspect lifecycle logs

```bash
adb logcat -s ActivityLifecycle
```

Use this command while launching the application, navigating between screens, and pressing the Back button.

# 🗁 Activity Navigation

Activities can launch other activities using Intents.

An explicit Intent identifies the target activity directly.

### 🖆 Launching another Activity

```kotlin
val intent = Intent(this, DetailsActivity::class.java)

startActivity(intent)
```

### 🖆 Passing data between Activities

Use Intent extras to transfer small amounts of data.

```kotlin
val intent = Intent(this, DetailsActivity::class.java)

intent.putExtra("USER_ID", 101)

startActivity(intent)
```

The receiving activity can retrieve the value:

```kotlin
val userId = intent.getIntExtra("USER_ID", -1)
```

For more complex data, consider passing identifiers and retrieving the actual data through a repository or other appropriate data layer.

### 🖆 Activity navigation flow

```mermaid
flowchart TD
    A[MainActivity] --> B[Create Explicit Intent]
    B --> C[startActivity]
    C --> D[Android Framework]
    D --> E[DetailsActivity Created or Reused]
    E --> F[Details Screen Displayed]
    F --> G[User Navigates Back]
    G --> H[MainActivity Resumes]
```

# 🗁 Activity Back Stack

Android manages activities using tasks and back stacks.

A task is a collection of activities that users interact with while completing a particular workflow.

The back stack generally follows a last-in, first-out structure.

### 🖆 Back stack example

```mermaid
flowchart TD
    A[MainActivity] --> B[DetailsActivity]
    B --> C[CheckoutActivity]
    C --> D[PaymentActivity]
```

The top activity is the currently active activity.

When the user presses Back, Android normally removes the top activity and reveals the previous one.

### 🖆 Back stack operations

| Operation | Description |
|---|---|
| `startActivity()` | Launches another activity |
| `finish()` | Finishes the current activity |
| `finishAffinity()` | Finishes activities in the current task associated with the calling activity's affinity |
| `FLAG_ACTIVITY_NEW_TASK` | Requests launching an activity in a task context |
| `FLAG_ACTIVITY_CLEAR_TOP` | Clears activities above an existing target activity in the task |

Back navigation behavior can also be influenced by task configuration and modern predictive Back APIs.

# 🗁 Activity Launch Modes

Launch modes control how Android creates or reuses activity instances.

They influence task and back-stack behavior.

### 🖆 Standard launch mode

`standard` creates a new activity instance for each launch.

```xml
<activity
    android:name=".DetailsActivity"
    android:launchMode="standard" />
```

### 🖆 SingleTop launch mode

`singleTop` reuses an existing activity if it is already at the top of the target task.

```xml
<activity
    android:name=".DetailsActivity"
    android:launchMode="singleTop" />
```

When an existing instance is reused, Android delivers the new intent through `onNewIntent()`.

### 🖆 SingleTask launch mode

`singleTask` uses task-level instance management and can bring an existing activity instance to the foreground, clearing activities above it when appropriate.

```xml
<activity
    android:name=".DashboardActivity"
    android:launchMode="singleTask" />
```

### 🖆 SingleInstance launch mode

`singleInstance` places the activity in a task that contains only that activity.

```xml
<activity
    android:name=".SpecialActivity"
    android:launchMode="singleInstance" />
```

### 🖆 Launch mode comparison

| Launch mode | Behavior |
|---|---|
| `standard` | Creates a new instance |
| `singleTop` | Reuses the instance if it is already at the top |
| `singleTask` | Reuses an appropriate existing task instance |
| `singleInstance` | Keeps the activity in its own task |

Launch modes should be selected according to navigation requirements rather than used as general performance optimizations.

# 🗁 Handling onNewIntent()

When Android delivers a new Intent to an existing activity instance, it can invoke `onNewIntent()` instead of creating another instance.

This behavior commonly occurs with launch modes such as `singleTop`.

### 🖆 Example

```kotlin
class DetailsActivity : AppCompatActivity() {

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)

        setIntent(intent)

        val itemId = intent.getIntExtra("ITEM_ID", -1)

        Log.d("DetailsActivity", "Received item: $itemId")
    }
}
```

Calling `setIntent()` updates the Intent returned by the activity's `getIntent()` method.

# 🗁 Saving and Restoring Activity State

Android may destroy and recreate an activity during configuration changes.

Examples include:

* Screen rotation.
* Window resizing.
* Certain display changes.
* Changes to device configuration.

The system can provide a `Bundle` containing saved instance state when recreating an activity.

### 🖆 Saving state

Use `onSaveInstanceState()` to save small amounts of transient UI state.

```kotlin
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)

    outState.putString("USERNAME", "developer")
    outState.putInt("COUNTER", 10)
}
```

### 🖆 Restoring state

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    val username = savedInstanceState?.getString("USERNAME")
    val counter = savedInstanceState?.getInt("COUNTER", 0)
}
```

### 🖆 State restoration flow

```mermaid
flowchart TD
    A[Activity Running] --> B[Configuration Change]
    B --> C[Old Activity Instance Destroyed]
    C --> D[New Activity Instance Created]
    D --> E[onCreate]
    E --> F[Read Saved Instance State]
    F --> G[Restore UI State]
    G --> H[Activity Running]
```

For longer-lived state, use appropriate architecture components such as ViewModel and persistent storage. Saved instance state is intended for small amounts of transient state, not large application datasets.

# 🗁 Activity and Configuration Changes

Configuration changes can cause an activity to be recreated.

The default behavior allows Android to apply the new configuration by creating a new activity instance.

### 🖆 Common configuration changes

| Configuration | Example |
|---|---|
| Orientation | Portrait to landscape |
| Screen size | Window resizing |
| Locale | Language change |
| Font scale | System text-size change |
| UI mode | Light mode to dark mode |

### 🖆 Configuration change handling

Applications should generally allow Android to recreate activities and restore their state correctly.

The `android:configChanges` attribute can be used to declare that an activity handles selected configuration changes itself.

```xml
<activity
    android:name=".MainActivity"
    android:configChanges="orientation|screenSize" />
```

When a declared configuration change occurs, Android can call `onConfigurationChanged()` instead of recreating the activity for that change.

```kotlin
override fun onConfigurationChanged(newConfig: Configuration) {
    super.onConfigurationChanged(newConfig)

    Log.d("MainActivity", "Configuration changed")
}
```

Manual configuration handling requires the application to update affected resources and UI elements correctly.

# 🗁 Activity Context

An Activity is also a Context.

Context provides access to application resources and Android framework services.

Activities commonly use their context to:

* Access resources.
* Start activities.
* Start or bind services.
* Access system services.
* Create UI-related objects.
* Access application preferences.

### 🖆 Activity context example

```kotlin
val intent = Intent(this, DetailsActivity::class.java)

startActivity(intent)
```

Here, `this` refers to the current Activity and is used as the Context.

### 🖆 Activity Context vs Application Context

| Context | Scope |
|---|---|
| Activity Context | Associated with an activity instance |
| Application Context | Associated with the application process |

Activity contexts should be used for operations that require an activity-specific theme or UI window.

Application context is useful for application-wide operations that do not depend on a particular activity instance.

Avoid retaining an Activity Context in long-lived objects because it can prevent the activity from being garbage-collected.

# 🗁 Activity Result API

The Activity Result API provides a structured way to receive results from activities and other external operations.

It replaces the older `startActivityForResult()` and `onActivityResult()` pattern for modern application development.

### 🖆 Registering an Activity Result Launcher

```kotlin
class MainActivity : AppCompatActivity() {

    private val detailsLauncher =
        registerForActivityResult(
            ActivityResultContracts.StartActivityForResult()
        ) { result ->

            if (result.resultCode == Activity.RESULT_OK) {
                val value = result.data?.getStringExtra("RESULT")
                Log.d("MainActivity", "Result: $value")
            }
        }

    private fun openDetails() {
        val intent = Intent(this, DetailsActivity::class.java)
        detailsLauncher.launch(intent)
    }
}
```

### 🖆 Returning a result

```kotlin
val resultIntent = Intent().apply {
    putExtra("RESULT", "Operation completed")
}

setResult(Activity.RESULT_OK, resultIntent)
finish()
```

The Activity Result API also provides predefined contracts for operations such as selecting content, requesting permissions, and capturing media.

# 🗁 Finishing an Activity

An activity can finish itself when its task is complete or the user has completed a workflow.

### 🖆 finish()

```kotlin
finish()
```

This finishes the current activity instance.

### 🖆 finishAffinity()

```kotlin
finishAffinity()
```

This finishes activities in the current task associated with the calling activity's affinity.

It should be used only when the desired task behavior requires it.

# 🗁 Activity Management with ADB

ADB provides commands for inspecting and interacting with Android activities.

### 🖆 Inspect activity and task information

```bash
adb shell dumpsys activity activities
```

Displays information about activity records and tasks.

### 🖆 Inspect activity manager state

```bash
adb shell dumpsys activity
```

Displays broader Activity Manager information.

### 🖆 Launch an activity

```bash
adb shell am start -n com.example.app/.MainActivity
```

### 🖆 Launch an activity with an extra

```bash
adb shell am start \
  -n com.example.app/.DetailsActivity \
  --es USERNAME developer
```

### 🖆 Force-stop an application

```bash
adb shell am force-stop com.example.app
```

### 🖆 Inspect package activity declarations

```bash
adb shell dumpsys package com.example.app
```

These commands are useful for debugging activity launch behavior, task management, and application navigation.

# 🗁 Common Activity Problems

### 🖆 Activity recreation

**Problem:** The activity is recreated unexpectedly.

Possible causes:

* Configuration changes.
* System resource pressure.
* Explicit activity recreation.
* Application navigation behavior.

Recommended approach:

* Save transient state.
* Use ViewModel for configuration-resilient UI state.
* Persist important data independently of the activity instance.

### 🖆 Duplicate activity instances

**Problem:** Multiple instances of the same activity appear in the back stack.

Possible causes:

* Repeated calls to `startActivity()`.
* Incorrect launch-mode selection.
* Unexpected task behavior.

Recommended approach:

* Review navigation flow.
* Understand task and back-stack behavior.
* Use launch modes or Intent flags only when required.

### 🖆 Memory leaks

**Problem:** An activity remains in memory after it should be destroyed.

Possible causes:

* Static references to activities.
* Long-lived callbacks retaining activity references.
* Unreleased listeners.
* Incorrect lifecycle management.

Recommended approach:

* Avoid storing activity references in singleton objects.
* Remove listeners when no longer needed.
* Use lifecycle-aware components.
* Inspect memory usage with Android Studio Profiler.

### 🖆 Slow activity startup

**Problem:** An activity takes too long to become interactive.

Possible causes:

* Heavy work inside `onCreate()`.
* Synchronous database queries.
* Blocking network operations.
* Expensive UI initialization.

Recommended approach:

* Keep the main thread responsive.
* Move appropriate work to background execution.
* Load nonessential data asynchronously.
* Measure startup performance.

# 🗁 Practical Exercises

### 🖆 Exercise: Implement an Activity Lifecycle Logger

1. Create a new Android application.
2. Implement all major lifecycle callbacks.
3. Add Logcat messages to each callback.
4. Launch the application.
5. Rotate the device.
6. Navigate to another activity.
7. Press Back.
8. Observe the callback sequence.

### 🖆 Exercise: Build a Two-Activity Application

1. Create `MainActivity`.
2. Create `DetailsActivity`.
3. Add a button to the main screen.
4. Launch the details screen using an explicit Intent.
5. Pass a user ID through Intent extras.
6. Display the received ID.
7. Navigate back to the main screen.

### 🖆 Exercise: Experiment with Launch Modes

1. Configure an activity with `standard`.
2. Launch the same activity several times.
3. Inspect the back stack.
4. Change the launch mode to `singleTop`.
5. Launch the activity while it is already at the top.
6. Implement `onNewIntent()`.
7. Compare the results.

### 🖆 Exercise: Save and Restore Activity State

1. Add a counter to an activity.
2. Increment the counter using a button.
3. Save the counter using `onSaveInstanceState()`.
4. Restore it after activity recreation.
5. Rotate the device.
6. Verify that the counter is preserved.

### 🖆 Exercise: Inspect Activities with ADB

1. Install an Android application.
2. Launch its main activity.
3. Open another activity.
4. Inspect activity records using `dumpsys`.
5. Finish the top activity.
6. Observe how the back stack changes.

# 🗁 Key Takeaways

* An Activity is a user-facing Android application component.
* Activities are managed by the Android framework.
* The Activity Lifecycle defines how an activity transitions between states.
* Lifecycle callbacks provide opportunities for initialization and cleanup.
* Intents are used to launch activities and transfer small amounts of data.
* Android manages activities through tasks and back stacks.
* Launch modes influence activity instance creation and reuse.
* Configuration changes can recreate activity instances.
* Saved instance state and ViewModel help preserve UI state.
* Activity Result API provides a modern mechanism for receiving operation results.
* ADB helps inspect activity state, tasks, and launch behavior.

# 🗁 Knowledge Check

1. What is an Activity in Android?
2. What happens inside `onCreate()`?
3. What is the difference between `onStart()` and `onResume()`?
4. When is `onPause()` called?
5. What is the purpose of `onStop()`?
6. Why should lengthy operations be avoided in lifecycle callbacks?
7. What is an Android task?
8. How does the activity back stack work?
9. What is the difference between `standard` and `singleTop` launch modes?
10. What is the purpose of `onNewIntent()`?
11. How can an activity preserve transient state?
12. What is the difference between Activity Context and Application Context?
13. What is the Activity Result API?
14. Which ADB command can display activity and task information?

**You are ready to move on when:** you can create activities, explain their lifecycle, implement navigation, manage back-stack behavior, preserve UI state, and inspect activity execution using ADB.
