# Android Activities

An Activity is an Android application component that provides an entry point for user interaction with an application.

It represents a screen or a focused unit of interaction, such as a login screen, home screen, settings screen, or product details screen.

Activities are responsible for hosting the user interface, handling user interactions, coordinating application behavior, and participating in the Android lifecycle.

Although modern Android applications often use a single-Activity architecture with Jetpack Compose and Navigation, understanding Activities remains essential for Android development because they are fundamental to the Android application framework.

# 🗁 What Is an Activity?

An Activity is a component that Android uses to manage a user-facing application interaction.

Examples include:

* Login screen.
* Registration screen.
* Home screen.
* Profile screen.
* Settings screen.
* Product details screen.
* Payment screen.

An Activity typically:

* Creates and displays a user interface.
* Handles user interactions.
* Manages screen-related state.
* Communicates with other application components.
* Starts other Activities.
* Responds to lifecycle events.
* Coordinates with the Android operating system.

An Activity does not necessarily represent an entire application. An application can contain multiple Activities, although many modern applications use one Activity to host multiple screens.

# 🗁 Activity Architecture

An Activity is managed by the Android operating system.

The operating system controls when an Activity is created, displayed, paused, resumed, stopped, or destroyed.

```mermaid
flowchart TD
    A["Android Operating System"]
    B["Application Process"]
    C["MainActivity"]
    D["User Interface"]
    E["User Interaction"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> C
```

The application requests Activity operations through Android APIs, while the operating system manages component execution and lifecycle transitions.

# 🗁 Create an Activity

Android Studio can generate an Activity when creating a project or adding a new component.

To create an Activity:

1. Open an Android project.
2. Select the application package in the Project tool window.
3. Right-click the package.
4. Select New.
5. Choose the appropriate Activity template.
6. Configure the Activity name and options.
7. Finish the wizard.

Android Studio generates the required source code and may update the application manifest depending on the selected template.

# 🗁 Activity Class

An Activity is commonly implemented by extending `ComponentActivity` or another suitable Activity class.

Example:

```kotlin
package com.example.myapp

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.Text

class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            Text(text = "Welcome to Android")
        }
    }
}
```

In this example:

* `MainActivity` defines an Activity.
* `ComponentActivity` provides Android Activity integration.
* `onCreate()` is called during Activity creation.
* `setContent {}` hosts a Jetpack Compose user interface.
* `Text()` displays text on the screen.

# 🗁 Activity with XML Layout

Traditional Android applications commonly use XML layouts with `AppCompatActivity`.

Example Activity:

```kotlin
package com.example.myapp

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_main)
    }
}
```

Example XML layout:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp">

    <TextView
        android:id="@+id/titleText"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Welcome to Android"
        android:textSize="24sp" />

</LinearLayout>
```

`setContentView()` connects an XML layout resource to the Activity's window.

# 🗁 Activity Lifecycle

The Activity lifecycle describes the states an Activity moves through during its existence.

Android invokes lifecycle callback methods to notify an Activity about important changes.

The primary lifecycle callbacks are:

| Callback | Purpose |
|---|---|
| `onCreate()` | Initializes the Activity |
| `onStart()` | Makes the Activity visible |
| `onResume()` | Brings the Activity into the foreground for interaction |
| `onPause()` | Indicates that the Activity is losing foreground focus |
| `onStop()` | Indicates that the Activity is no longer visible |
| `onRestart()` | Called before a stopped Activity starts again |
| `onDestroy()` | Called before the Activity is destroyed |

# 🗁 Activity Lifecycle Diagram

```mermaid
flowchart TD
    A["onCreate()"]
    B["onStart()"]
    C["onResume()"]
    D["Running / Interactive"]
    E["onPause()"]
    F{"Activity visible?"}
    G["onStop()"]
    H["onRestart()"]
    I["onDestroy()"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|Yes| C
    F -->|No| G
    G --> H
    H --> B
    G --> I
    E --> I
```

This diagram illustrates a common lifecycle path. Actual callback sequences depend on the event, Android version, and whether the Activity is finishing or being recreated.

# 🗁 onCreate()

`onCreate()` is called when Android creates an Activity instance.

It is commonly used to:

* Initialize Activity-level state.
* Set up the user interface.
* Restore previously saved state.
* Initialize UI-related dependencies.
* Register necessary observers.
* Configure application-specific screen behavior.

Example:

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    setContent {
        Text("Hello, Android!")
    }
}
```

The `savedInstanceState` parameter may contain previously saved Activity state.

It can be `null` when no saved state is available.

Always call the superclass implementation when overriding standard Activity lifecycle callbacks unless the API documentation explicitly specifies otherwise.

# 🗁 onStart()

`onStart()` is called when the Activity becomes visible to the user.

It is commonly used for operations that should occur when the Activity becomes visible.

Example:

```kotlin
override fun onStart() {
    super.onStart()

    // Activity is becoming visible.
}
```

An Activity may become visible without immediately receiving user interaction.

# 🗁 onResume()

`onResume()` is called when the Activity enters the foreground and becomes ready for user interaction.

It is commonly used to:

* Resume UI-related operations.
* Restart animations.
* Refresh foreground-only data.
* Reacquire resources required while the Activity is active.

Example:

```kotlin
override fun onResume() {
    super.onResume()

    // Activity is active and interactive.
}
```

An Activity in the resumed state is generally the user's current interactive Activity.

# 🗁 onPause()

`onPause()` is called when an Activity is losing foreground focus.

Possible causes include:

* Another Activity appearing in front.
* A dialog-like Activity taking focus.
* The user navigating away.
* An interruption requiring another interface to receive focus.

Example:

```kotlin
override fun onPause() {
    super.onPause()

    // Pause short-lived foreground interactions.
}
```

Keep `onPause()` relatively lightweight.

Do not perform lengthy database operations or network requests directly in this callback.

# 🗁 onStop()

`onStop()` is called when an Activity is no longer visible.

It is appropriate for operations that should stop when the Activity is hidden.

Example:

```kotlin
override fun onStop() {
    super.onStop()

    // Release resources not required while hidden.
}
```

The operating system may later restart the Activity or destroy its process.

# 🗁 onRestart()

`onRestart()` is called when a stopped Activity is about to start again.

It is followed by `onStart()`.

Example:

```kotlin
override fun onRestart() {
    super.onRestart()

    // Prepare for the Activity to become visible again.
}
```

# 🗁 onDestroy()

`onDestroy()` is called before an Activity instance is destroyed.

This can happen when:

* The Activity is finishing.
* The system recreates it after a configuration change.
* The Activity is otherwise being destroyed.

Example:

```kotlin
override fun onDestroy() {
    super.onDestroy()

    // Clean up Activity-owned resources.
}
```

Do not rely on `onDestroy()` for guaranteed persistence or critical cleanup. Android can terminate an application's process without invoking this callback.

# 🗁 Lifecycle Callback Example

The following example logs Activity lifecycle events:

```kotlin
package com.example.myapp

import android.os.Bundle
import android.util.Log
import androidx.activity.ComponentActivity

class MainActivity : ComponentActivity() {

    private val tag = "MainActivity"

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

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

Run the application and inspect Logcat to observe lifecycle callback execution.

# 🗁 Activity State

An Activity can move between different lifecycle states.

Important conceptual states include:

| State | Description |
|---|---|
| Created | Activity instance has been created |
| Started | Activity is visible |
| Resumed | Activity is in the foreground and interactive |
| Paused | Activity has lost foreground focus |
| Stopped | Activity is no longer visible |
| Destroyed | Activity instance has been destroyed |

These states describe lifecycle behavior rather than a permanent state stored inside the Activity.

# 🗁 Activity and Configuration Changes

Configuration changes occur when the device environment changes in a way that can affect the application's resources or layout.

Examples include:

* Screen rotation.
* Window size changes.
* Display density changes.
* Font scale changes.
* Locale changes.
* Dark mode changes.

By default, Android may destroy and recreate an Activity to apply the new configuration.

A common lifecycle sequence during recreation is:

```mermaid
sequenceDiagram
    participant OS as Android System
    participant A as Activity

    OS->>A: onPause()
    OS->>A: onStop()
    OS->>A: onDestroy()
    OS->>A: Create new Activity instance
    OS->>A: onCreate(savedInstanceState)
    OS->>A: onStart()
    OS->>A: onResume()
```

The exact callback sequence can vary depending on the configuration change and current Activity state.

# 🗁 Handling Configuration Changes

Applications should preserve important UI state across configuration changes.

Useful approaches include:

* `ViewModel`.
* `SavedStateHandle`.
* `onSaveInstanceState()`.
* Persistent storage for durable application data.

A `ViewModel` can retain UI-related state across Activity recreation while its associated scope remains alive.

Example:

```kotlin
import androidx.lifecycle.ViewModel

class MainViewModel : ViewModel() {

    var counter: Int = 0
        private set

    fun increment() {
        counter++
    }
}
```

For small amounts of state that must survive process recreation, use saved-state mechanisms such as `SavedStateHandle`.

A ViewModel alone does not guarantee that data survives application process death.

# 🗁 Save Activity State

`onSaveInstanceState()` allows an Activity to save a small amount of transient UI state.

Example:

```kotlin
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)

    outState.putInt("counter", 10)
}
```

Restore the value in `onCreate()`:

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    val counter = savedInstanceState?.getInt("counter") ?: 0
}
```

Use this mechanism for lightweight UI state rather than large application data.

# 🗁 Activity Navigation

Activities can navigate to other Activities using explicit or implicit Intents.

An Intent is a messaging object used to request an action from another application component.

Common navigation operations include:

* Opening another Activity.
* Passing data between Activities.
* Launching an external application.
* Opening a web page.
* Sharing content.

# 🗁 Create a Second Activity

Create another Activity named `DetailsActivity`.

Example:

```kotlin
package com.example.myapp

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.Text

class DetailsActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            Text("Details Screen")
        }
    }
}
```

If the Activity is not automatically registered, declare it in `AndroidManifest.xml`.

```xml
<activity
    android:name=".DetailsActivity"
    android:exported="false" />
```

# 🗁 Explicit Intent

An explicit Intent identifies the exact component that should be started.

Example:

```kotlin
val intent = Intent(this, DetailsActivity::class.java)

startActivity(intent)
```

Import:

```kotlin
import android.content.Intent
```

This is commonly used for navigation between Activities within the same application.

# 🗁 Pass Data Between Activities

Intent extras allow developers to pass small amounts of data between Activities.

Example:

```kotlin
val intent = Intent(this, DetailsActivity::class.java)

intent.putExtra("username", "Muhammad")

startActivity(intent)
```

Receive the value:

```kotlin
val username = intent.getStringExtra("username")
```

For multiple related values, consider using a supported `Parcelable` data class.

Example:

```kotlin
import android.os.Parcelable
import kotlinx.parcelize.Parcelize

@Parcelize
data class User(
    val id: Int,
    val name: String
) : Parcelable
```

Pass the object:

```kotlin
val intent = Intent(this, DetailsActivity::class.java)

intent.putExtra("user", User(1, "Alex"))

startActivity(intent)
```

Receive it using the typed API:

```kotlin
val user = if (android.os.Build.VERSION.SDK_INT >= 33) {
    intent.getParcelableExtra("user", User::class.java)
} else {
    @Suppress("DEPRECATION")
    intent.getParcelableExtra<User>("user")
}
```

Avoid passing large objects through Intent extras. Use a database, repository, or another appropriate data-sharing mechanism for larger datasets.

# 🗁 Implicit Intent

An implicit Intent describes an action without specifying a particular application component.

Android determines which installed application can handle the requested action.

Example: open a web page.

```kotlin
val intent = Intent(
    Intent.ACTION_VIEW,
    Uri.parse("https://developer.android.com")
)

startActivity(intent)
```

The application should handle the possibility that no suitable application is available when invoking actions that are not guaranteed to have a handler.

# 🗁 Activity Result API

The Activity Result API provides a modern way to receive results from another Activity or system component.

It replaces the older `startActivityForResult()` and `onActivityResult()` approach for most use cases.

Example using `StartActivityForResult`:

```kotlin
private val detailsLauncher =
    registerForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { result ->

        if (result.resultCode == RESULT_OK) {
            val message = result.data?.getStringExtra("message")
        }
    }
```

Launch the Activity:

```kotlin
val intent = Intent(this, DetailsActivity::class.java)

detailsLauncher.launch(intent)
```

Import the required APIs:

```kotlin
import androidx.activity.result.contract.ActivityResultContracts
```

The Activity Result API also provides contracts for common tasks such as:

* Requesting permissions.
* Selecting content.
* Taking pictures.
* Opening documents.
* Capturing video.

# 🗁 Return Data from an Activity

An Activity can return a result to the calling Activity.

In the result-producing Activity:

```kotlin
val resultIntent = Intent().apply {
    putExtra("message", "Operation completed")
}

setResult(RESULT_OK, resultIntent)

finish()
```

The calling Activity receives the result through its registered Activity Result callback.

Use an appropriate result code to communicate success, cancellation, or another relevant outcome.

# 🗁 Activity Launch Modes

Launch modes control how Android creates and manages Activity instances in the task stack.

The primary launch modes are:

| Launch Mode | Description |
|---|---|
| `standard` | Creates a new Activity instance for each launch |
| `singleTop` | Reuses the existing instance if it is already at the top of the task |
| `singleTask` | Uses an existing task instance when available and manages activities above it according to task behavior |
| `singleInstance` | Places the Activity in a task containing only that Activity |

Launch modes are configured in the manifest.

Example:

```xml
<activity
    android:name=".MainActivity"
    android:launchMode="singleTop" />
```

Choose launch modes carefully because they influence navigation behavior, back-stack management, and task handling.

# 🗁 onNewIntent()

When an existing Activity instance receives a new Intent under applicable launch modes or task behaviors, Android can call `onNewIntent()` instead of creating a new instance.

Example:

```kotlin
override fun onNewIntent(intent: Intent) {
    super.onNewIntent(intent)

    setIntent(intent)

    // Process the new Intent.
}
```

Calling `setIntent(intent)` updates the Intent returned by `getIntent()`.

# 🗁 Activity Task and Back Stack

A task is a collection of Activities that users interact with to complete a particular workflow.

Activities are commonly organized in a last-in, first-out back stack.

For example:

```text
HomeActivity
    |
    v
ProductActivity
    |
    v
CheckoutActivity
```

Pressing Back generally returns to the previous Activity in the task.

```mermaid
flowchart BT
    A["HomeActivity"]
    B["ProductActivity"]
    C["CheckoutActivity"]

    A --> B
    B --> C
```

When the user presses Back from `CheckoutActivity`, Android generally reveals `ProductActivity`.

The actual behavior depends on task configuration, navigation APIs, and the system's back-navigation behavior.

# 🗁 finish()

The `finish()` method requests that the current Activity be finished.

Example:

```kotlin
finish()
```

It is commonly used after:

* Completing a workflow.
* Closing a screen.
* Returning a result.
* Ending an authentication screen after successful login.

`finish()` removes the current Activity from its task rather than directly terminating the entire application process.

# 🗁 Back Navigation

Android supports system Back navigation to move through the user's navigation history.

Developers should ensure that:

* Back navigation behaves predictably.
* Important unsaved data is handled appropriately.
* Navigation does not unexpectedly create duplicate screens.
* Custom Back behavior follows Android platform conventions.

Modern applications can use the AndroidX Activity APIs and Navigation libraries to integrate with system Back behavior.

Avoid overriding deprecated Back-handling APIs when a modern supported API is available.

# 🗁 Single-Activity Architecture

Modern Android applications commonly use a single-Activity architecture.

In this approach:

* One Activity hosts the application UI.
* Multiple screens are represented by composable functions or Fragments.
* Navigation components manage transitions.
* ViewModels manage UI-related state.
* Reusable UI components are shared across screens.

Example:

```text
MainActivity
    |
    └── Application UI
          |
          ├── Home Screen
          ├── Profile Screen
          ├── Settings Screen
          └── Details Screen
```

This architecture can simplify navigation and reduce the number of Activity components that developers need to manage.

It does not mean that Activities are obsolete. Activities remain important for application entry points, external integrations, and component boundaries.

# 🗁 Activity with Jetpack Compose

Jetpack Compose provides a declarative approach to building Android interfaces.

An Activity can host Compose content using `setContent`.

Example:

```kotlin
class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            HomeScreen()
        }
    }
}

@Composable
fun HomeScreen() {
    Text(text = "Home Screen")
}
```

Compose separates UI declarations from Activity lifecycle management.

For multi-screen applications, Compose Navigation or the current AndroidX Navigation Compose APIs can manage screen navigation.

# 🗁 Activity and ViewModel

An Activity should generally avoid containing all application business logic.

A ViewModel provides a lifecycle-aware holder for UI-related data and logic.

Example:

```kotlin
import androidx.lifecycle.ViewModel

class CounterViewModel : ViewModel() {

    var count: Int = 0
        private set

    fun increment() {
        count++
    }
}
```

An Activity can obtain a ViewModel using the appropriate AndroidX lifecycle APIs.

```kotlin
import androidx.activity.viewModels

class MainActivity : ComponentActivity() {

    private val viewModel: CounterViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        viewModel.increment()
    }
}
```

In production applications, observable state such as `StateFlow` is often used to expose updates to the UI.

A ViewModel should not retain references to an Activity, View, or other lifecycle-bound UI object.

# 🗁 Activity and Application Context

Android provides different context types for accessing application resources and system services.

Two commonly used contexts are:

| Context | Description |
|---|---|
| Activity Context | Associated with a particular Activity and its UI configuration |
| Application Context | Associated with the overall application process |

Example:

```kotlin
val activityContext = this

val applicationContext = applicationContext
```

Use Activity context when an operation requires an Activity, such as displaying certain UI elements or starting an Activity with the appropriate task behavior.

Use Application context for operations that need application-wide access and do not depend on a particular Activity.

Avoid retaining Activity contexts in long-lived objects because this can cause memory leaks.

# 🗁 Activity Permissions

Activities often initiate permission requests for application features.

Examples include:

* Camera access.
* Location access.
* Microphone access.
* Notification permission.
* Contacts access.

Use the Activity Result API and Android permission model to request permissions.

Example:

```kotlin
private val requestPermission =
    registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { isGranted ->

        if (isGranted) {
            // Permission granted.
        } else {
            // Permission denied.
        }
    }
```

Request permissions when the application needs the associated functionality, and explain their purpose to users.

# 🗁 Activity Security

Activities are application entry points and should be configured carefully.

Important security practices include:

* Keep internal Activities non-exported unless external access is required.
* Validate incoming Intent data.
* Avoid trusting unverified external extras.
* Protect sensitive information.
* Use appropriate permission checks.
* Avoid exposing internal application functionality through unnecessary intent filters.
* Handle deep links and external navigation securely.

Example internal Activity declaration:

```xml
<activity
    android:name=".InternalActivity"
    android:exported="false" />
```

For Activities that must be accessible to other applications, carefully define the supported actions, categories, data schemes, and permissions.

# 🗁 Common Activity Problems

# 🗁 Activity Recreation

**Problem:** The Activity is recreated unexpectedly after screen rotation or another configuration change.

**Possible causes:**

* Configuration changes.
* Process recreation.
* Explicit Activity recreation.
* System resource constraints.

**Solutions:**

* Keep UI state in a ViewModel.
* Save small transient state using saved-state APIs.
* Persist important data appropriately.
* Avoid storing essential application data only in Activity fields.

# 🗁 Activity Memory Leak

**Problem:** An Activity remains in memory longer than expected.

**Possible causes:**

* Static references to an Activity.
* Long-lived callbacks holding Activity references.
* Unreleased listeners.
* Incorrectly scoped asynchronous operations.

**Solutions:**

* Avoid storing Activity references in singleton objects.
* Use lifecycle-aware components.
* Remove listeners when appropriate.
* Scope coroutines and observers correctly.
* Use Application context when an Activity context is unnecessary.

# 🗁 Application Crash During Navigation

**Problem:** The application crashes while opening another Activity.

**Possible causes:**

* Missing Activity declaration.
* Invalid Intent target.
* Incorrect class name.
* Missing required extras.
* Incorrect component configuration.

**Troubleshooting:**

1. Inspect Logcat.
2. Identify the exception.
3. Verify the Activity class.
4. Check the manifest.
5. Validate Intent data.
6. Test the navigation flow again.

# 🗁 Activity Not Found

An `ActivityNotFoundException` can occur when an Intent requests an Activity that Android cannot resolve.

Example handling:

```kotlin
try {
    startActivity(intent)
} catch (exception: ActivityNotFoundException) {
    Log.e("Navigation", "No Activity can handle this request", exception)
}
```

This is especially relevant when launching implicit Intents that depend on other installed applications.

# 🗁 Activity Best Practices

* Keep Activities focused on coordinating UI and lifecycle behavior.
* Avoid placing all business logic inside Activity classes.
* Use ViewModels for UI-related state.
* Prefer modern Activity Result APIs.
* Handle configuration changes appropriately.
* Keep lifecycle callbacks lightweight.
* Avoid long-running operations on the main thread.
* Use explicit Intents for internal Activity navigation.
* Validate data received through external Intents.
* Use suitable launch modes only when necessary.
* Avoid unnecessary Activity instances.
* Follow Android Back-navigation conventions.
* Use lifecycle-aware APIs for asynchronous work.
* Test Activity behavior across different device configurations.

# 🗁 Practical Exercises

**Exercise 1: Create an Activity**

* Create a Kotlin Android project.
* Identify its main Activity.
* Inspect the Activity superclass.
* Locate the `onCreate()` method.
* Display a welcome message.

**Exercise 2: Observe the Lifecycle**

* Override all major lifecycle callbacks.
* Add Logcat messages.
* Launch the application.
* Navigate to another application.
* Return to the original Activity.
* Observe callback execution.

**Exercise 3: Create Multiple Activities**

* Create `MainActivity`.
* Create `DetailsActivity`.
* Add a button to the main screen.
* Open the details screen using an explicit Intent.
* Test Back navigation.

**Exercise 4: Pass Data Between Activities**

* Add a text input to the main screen.
* Read the entered value.
* Pass it through an Intent extra.
* Display it in the details screen.

**Exercise 5: Return Activity Results**

* Launch a second Activity using the Activity Result API.
* Return a result using `setResult()`.
* Receive the result in the original Activity.
* Display the returned value.

**Exercise 6: Save Activity State**

* Add a counter to an Activity.
* Save its value using `onSaveInstanceState()`.
* Rotate the device.
* Verify that the value is restored.

**Exercise 7: Explore Launch Modes**

* Configure an Activity with `singleTop`.
* Launch it repeatedly.
* Override `onNewIntent()`.
* Observe how Android reuses the Activity instance.

**Exercise 8: Build a Single-Activity Application**

* Create one Activity.
* Build multiple Compose screens.
* Implement navigation between screens.
* Add a ViewModel.
* Test Back navigation.

# 🗁 Official Documentation

* [Activities Overview](https://developer.android.com/guide/components/activities/intro-activities)
* [Activity Lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle)
* [Activity State Changes](https://developer.android.com/guide/components/activities/state-changes)
* [Tasks and Back Stack](https://developer.android.com/guide/components/activities/tasks-and-back-stack)
* [Intents and Intent Filters](https://developer.android.com/guide/components/intents-filters)
* [Activity Result APIs](https://developer.android.com/training/basics/intents/result)
* [ViewModel Overview](https://developer.android.com/topic/libraries/architecture/viewmodel)
* [AndroidX Activity](https://developer.android.com/jetpack/androidx/releases/activity)

# 🗁 Final Notes

Activities are fundamental Android components that connect application functionality with the Android operating system.

Understanding Activity creation, lifecycle callbacks, state restoration, navigation, Intents, tasks, and launch modes is essential for building reliable Android applications.

Modern Android development often uses a single Activity with multiple Compose screens or Fragments, but the Activity lifecycle remains central to application behavior.

After understanding Activities, the next step is to learn Fragments and how they provide reusable portions of an Activity's user interface.
