# Android Application Components

Android application components are the fundamental building blocks of an Android application.

They define how an application interacts with users, handles background operations, communicates with other applications, and manages structured data.

Android provides four primary application components:

* Activities
* Services
* Broadcast Receivers
* Content Providers

Each component has a specific responsibility and participates in the Android application lifecycle.

# 🗁 Understanding Android Application Components

Android applications are not simply collections of screens. They consist of independently managed components that communicate through the Android framework.

The Android system manages component creation, lifecycle transitions, permissions, and inter-process communication.

### 🖆 Four primary application components

| Component | Responsibility |
|---|---|
| Activity | Provides a user interface and handles user interaction |
| Service | Performs operations without requiring a user interface |
| Broadcast Receiver | Responds to broadcast messages |
| Content Provider | Manages and exposes structured application data |

### 🖆 Application component architecture

```mermaid
flowchart TD
    A[Android Application] --> B[Application Components]
    B --> C[Activity]
    B --> D[Service]
    B --> E[Broadcast Receiver]
    B --> F[Content Provider]
    C --> G[User Interface]
    D --> H[Background Operations]
    E --> I[Broadcast Events]
    F --> J[Structured Data Access]
```

# 🗁 Android Application Component Model

Android components are managed by the Android framework rather than being instantiated and controlled exclusively by application code.

The system uses component declarations, intents, permissions, and lifecycle management to coordinate application behavior.

### 🖆 Component interaction

```mermaid
flowchart TD
    A[Android System] --> B[Activity Manager]
    A --> C[Package Manager]
    A --> D[Content Provider Management]
    B --> E[Application Process]
    C --> F[Component Declarations]
    E --> G[Activities and Services]
    E --> H[Broadcast Receivers]
    E --> I[Content Providers]
```

### 🖆 Component identification

Android identifies components using package names and component class names.

For example:

```text
com.example.app.MainActivity
com.example.app.DownloadService
com.example.app.NetworkReceiver
com.example.app.UserProvider
```

A component can be referenced through an explicit intent or discovered through an implicit intent when it declares a matching intent filter.

# 🗁 Activity Component

An Activity represents a user-facing entry point into an application.

It commonly provides a screen where users can view information, interact with controls, enter data, or navigate through application features.

Examples include:

* Login screen
* Dashboard
* Settings screen
* Product details screen
* Registration screen

### 🖆 Activity responsibilities

* Display user interfaces.
* Handle user interactions.
* Manage screen-specific state.
* Coordinate navigation.
* Request data from application logic.
* Interact with Android system services.

### 🖆 Activity lifecycle

Android manages activities through lifecycle callbacks.

```mermaid
flowchart TD
    A[Activity Created] --> B[onCreate]
    B --> C[onStart]
    C --> D[onResume]
    D --> E[Activity Running]
    E --> F[onPause]
    F --> G{Activity Returning?}
    G -->|Yes| D
    G -->|No| H[onStop]
    H --> I{Activity Finishing?}
    I -->|Yes| J[onDestroy]
    I -->|No| K[Activity Stopped]
    K --> L[onRestart]
    L --> C
```

### 🖆 Activity declaration

Activities are declared in `AndroidManifest.xml`.

```xml
<activity
    android:name=".MainActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

The `MAIN` action and `LAUNCHER` category identify the application entry point.

### 🖆 Activity example

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
    }
}
```

# 🗁 Service Component

A Service is an Android application component designed to perform operations without providing a user interface.

Services are commonly used for operations that should continue independently of a particular activity's visibility.

Examples include:

* Music playback.
* Active navigation.
* Ongoing data synchronization.
* Certain device-connected operations.
* Background work coordinated with application lifecycle requirements.

A Service does not automatically create a separate thread. Its callbacks normally execute on the application's main thread unless work is explicitly moved to another thread or execution mechanism.

### 🖆 Service types

| Type | Description |
|---|---|
| Started Service | Started through `startService()` or `startForegroundService()` |
| Bound Service | Allows other components to bind and interact with it |
| Foreground Service | Performs user-noticeable work with a persistent notification |

A service can be both started and bound.

### 🖆 Service lifecycle

```mermaid
flowchart TD
    A[Application Requests Service] --> B{Service Operation}
    B -->|Start| C[onCreate]
    B -->|Bind| C
    C --> D[onStartCommand or onBind]
    D --> E[Service Running]
    E --> F{Still Required?}
    F -->|Yes| E
    F -->|No| G[Stop or Unbind]
    G --> H[onDestroy]
```

### 🖆 Service declaration

```xml
<service
    android:name=".DownloadService"
    android:exported="false" />
```

### 🖆 Service example

```kotlin
class DownloadService : Service() {

    override fun onBind(intent: Intent?): IBinder? {
        return null
    }

    override fun onStartCommand(
        intent: Intent?,
        flags: Int,
        startId: Int
    ): Int {
        return START_NOT_STICKY
    }
}
```

This example illustrates a basic started-service structure. Actual long-running work must follow Android background-execution restrictions.

# 🗁 Broadcast Receiver Component

A Broadcast Receiver responds to broadcast messages sent by Android or other applications.

Broadcasts communicate that an event has occurred.

Examples include:

* Device boot completed.
* Battery state changed.
* Connectivity state changed.
* A custom application event occurred.
* A package was installed or removed.

A receiver generally performs short operations and should not block its callback.

### 🖆 Broadcast Receiver responsibilities

* Receive broadcast intents.
* Inspect intent actions and data.
* Respond to relevant system or application events.
* Delegate longer operations to appropriate background-work mechanisms.

### 🖆 Broadcast Receiver execution flow

```mermaid
flowchart TD
    A[System or Application Event] --> B[Broadcast Intent]
    B --> C[Broadcast Delivery]
    C --> D[Broadcast Receiver]
    D --> E[onReceive]
    E --> F[Handle Short Operation]
    F --> G[Callback Completes]
```

### 🖆 Broadcast Receiver declaration

A receiver can be declared in the manifest:

```xml
<receiver
    android:name=".NetworkReceiver"
    android:exported="false">
    <intent-filter>
        <action android:name="com.example.app.ACTION_SYNC" />
    </intent-filter>
</receiver>
```

Broadcast restrictions and receiver-export rules depend on the action, Android version, and application configuration.

### 🖆 Broadcast Receiver example

```kotlin
class NetworkReceiver : BroadcastReceiver() {

    override fun onReceive(
        context: Context,
        intent: Intent
    ) {
        if (intent.action == "com.example.app.ACTION_SYNC") {
            Log.d("NetworkReceiver", "Sync event received")
        }
    }
}
```

# 🗁 Content Provider Component

A Content Provider manages application data and exposes it through a standardized interface.

It allows applications and system components to query, insert, update, and delete structured data when access is permitted.

Content Providers commonly use SQLite databases, files, or other data sources internally.

Examples include:

* Contacts Provider.
* Media Provider.
* Calendar Provider.
* Application-specific data providers.

### 🖆 Content Provider responsibilities

* Manage structured application data.
* Expose data through content URIs.
* Support CRUD operations.
* Enforce data-access permissions.
* Coordinate access between application processes.

### 🖆 Content Provider architecture

```mermaid
flowchart TD
    A[Client Application] --> B[ContentResolver]
    B --> C[Content Provider]
    C --> D[Data Access Logic]
    D --> E[SQLite Database or Other Storage]
    E --> D
    D --> C
    C --> B
    B --> A
```

### 🖆 Content Provider declaration

```xml
<provider
    android:name=".UserProvider"
    android:authorities="com.example.app.users"
    android:exported="false" />
```

The `authorities` attribute identifies the provider.

### 🖆 Content Provider example

```kotlin
class UserProvider : ContentProvider() {

    override fun onCreate(): Boolean {
        return true
    }

    override fun query(
        uri: Uri,
        projection: Array<out String>?,
        selection: String?,
        selectionArgs: Array<out String>?,
        sortOrder: String?
    ): Cursor? {
        return null
    }

    override fun getType(uri: Uri): String? {
        return null
    }

    override fun insert(
        uri: Uri,
        values: ContentValues?
    ): Uri? {
        return null
    }

    override fun delete(
        uri: Uri,
        selection: String?,
        selectionArgs: Array<out String>?
    ): Int {
        return 0
    }

    override fun update(
        uri: Uri,
        values: ContentValues?,
        selection: String?,
        selectionArgs: Array<out String>?
    ): Int {
        return 0
    }
}
```

This is a structural example. A production provider must implement URI matching, data operations, validation, and access control.

# 🗁 Understanding Intents and Components

An Intent is a messaging object used to request an action from another Android component.

Intents are essential for communication between activities, services, and broadcast receivers.

### 🖆 Intent types

| Intent type | Description |
|---|---|
| Explicit Intent | Identifies a specific component |
| Implicit Intent | Describes an action without specifying an exact component |

### 🖆 Explicit Intent example

```kotlin
val intent = Intent(this, DetailsActivity::class.java)
startActivity(intent)
```

This launches a specific activity.

### 🖆 Implicit Intent example

```kotlin
val intent = Intent(Intent.ACTION_VIEW).apply {
    data = Uri.parse("https://example.com")
}

startActivity(intent)
```

Android resolves an appropriate activity capable of handling the requested action.

### 🖆 Intent communication

```mermaid
flowchart TD
    A[Source Component] --> B[Create Intent]
    B --> C{Intent Type}
    C -->|Explicit| D[Target Component Identified]
    C -->|Implicit| E[Intent Resolution]
    D --> F[Android Framework]
    E --> F
    F --> G[Target Component Invoked]
```

# 🗁 Understanding Intent Filters

An Intent Filter describes the types of intents a component is capable of handling.

It can specify:

* Actions.
* Categories.
* Data types.
* URI schemes.
* URI hosts and paths.

### 🖆 Intent Filter example

```xml
<activity
    android:name=".WebActivity"
    android:exported="true">

    <intent-filter>
        <action android:name="android.intent.action.VIEW" />

        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />

        <data
            android:scheme="https"
            android:host="example.com" />
    </intent-filter>

</activity>
```

This declares an activity capable of handling matching web-view intents.

Intent filters participate in component resolution. They do not replace permission checks or other access-control mechanisms.

# 🗁 Understanding AndroidManifest.xml

The Android manifest file describes essential information about an application and its components.

The Android framework and Package Manager use this information during application installation and component resolution.

### 🖆 Common manifest declarations

| Element | Purpose |
|---|---|
| `<manifest>` | Root application package declaration |
| `<application>` | Application-level configuration |
| `<activity>` | Declares an activity |
| `<service>` | Declares a service |
| `<receiver>` | Declares a broadcast receiver |
| `<provider>` | Declares a content provider |
| `<uses-permission>` | Requests a permission |
| `<intent-filter>` | Declares supported intent patterns |

### 🖆 Example manifest

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="false"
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

        <service
            android:name=".DownloadService"
            android:exported="false" />

        <receiver
            android:name=".NetworkReceiver"
            android:exported="false" />

        <provider
            android:name=".UserProvider"
            android:authorities="com.example.app.users"
            android:exported="false" />

    </application>

</manifest>
```

The manifest declarations must correspond to component classes and valid application configuration.

# 🗁 Component Lifecycle Management

Each Android component has its own lifecycle and execution rules.

The Android framework controls when components are created, started, stopped, and destroyed.

### 🖆 Component lifecycle comparison

| Component | Lifecycle entry points |
|---|---|
| Activity | `onCreate()`, `onStart()`, `onResume()`, `onPause()`, `onStop()`, `onDestroy()` |
| Service | `onCreate()`, `onStartCommand()`, `onBind()`, `onUnbind()`, `onDestroy()` |
| Broadcast Receiver | `onReceive()` |
| Content Provider | `onCreate()` and CRUD methods |

### 🖆 Lifecycle responsibilities

* Activities manage screen-related lifecycle transitions.
* Services manage started or bound operations.
* Broadcast Receivers handle incoming broadcast events.
* Content Providers manage access to application data.

### 🖆 Component lifecycle overview

```mermaid
flowchart TD
    A[Android System] --> B[Activity Lifecycle]
    A --> C[Service Lifecycle]
    A --> D[Broadcast Receiver Lifecycle]
    A --> E[Content Provider Lifecycle]
    B --> F[Screen and User Interaction]
    C --> G[Started and Bound Operations]
    D --> H[Broadcast Event Handling]
    E --> I[Structured Data Access]
```

# 🗁 Application Component Communication

Android components communicate using framework mechanisms rather than directly depending on one another's internal implementation.

Common communication mechanisms include:

* Intents.
* Bound services and Binder.
* Broadcasts.
* ContentResolver and ContentProvider.
* Application-level interfaces.
* Shared repositories and data layers.

### 🖆 Component communication example

```mermaid
flowchart TD
    A[Main Activity] -->|Explicit Intent| B[Details Activity]
    A -->|Bind Request| C[Download Service]
    D[System Broadcast] --> E[Broadcast Receiver]
    A -->|ContentResolver Query| F[Content Provider]
    F --> G[Application Database]
```

### 🖆 Choosing a communication mechanism

| Requirement | Suitable mechanism |
|---|---|
| Navigate between screens | Activity Intent |
| Request a background service | Service Intent |
| Receive event notifications | Broadcast Receiver |
| Access structured shared data | Content Provider |
| Interact continuously with a service | Bound Service |
| Schedule deferrable background work | WorkManager |

# 🗁 Component Security and Exported State

Android components can be exposed to other applications or restricted to their owning application.

The `android:exported` attribute controls whether a component can be launched or accessed by other applications, subject to applicable platform rules and permissions.

### 🖆 Non-exported component

```xml
<activity
    android:name=".InternalActivity"
    android:exported="false" />
```

Other applications cannot directly launch this activity through normal exported-component access.

### 🖆 Exported component

```xml
<activity
    android:name=".ShareActivity"
    android:exported="true" />
```

Other applications may be able to launch this activity, subject to any applicable permissions and framework restrictions.

### 🖆 Component access control

```mermaid
flowchart TD
    A[External Application] --> B[Component Access Request]
    B --> C{Component Exported?}
    C -->|No| D[External Access Restricted]
    C -->|Yes| E[Check Required Permissions]
    E --> F{Authorized?}
    F -->|No| G[Access Denied]
    F -->|Yes| H[Component Access Allowed]
```

### 🖆 Security considerations

* Set `android:exported` explicitly.
* Avoid exposing internal components unnecessarily.
* Protect sensitive components with permissions.
* Validate incoming intents and their data.
* Restrict access to sensitive provider data.
* Avoid trusting input received from external applications.
* Use secure data-sharing mechanisms.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify application components

1. Create or open an Android application.
2. Locate `AndroidManifest.xml`.
3. Identify all declared activities.
4. Identify any declared services.
5. Identify broadcast receivers.
6. Identify content providers.
7. Record each component's exported state.

### 🖆 Exercise: Create an activity

1. Create a new activity named `DetailsActivity`.
2. Declare it in the manifest.
3. Add a button to the main activity.
4. Create an explicit intent.
5. Launch the details activity.
6. Observe the activity lifecycle through Logcat.

Example:

```kotlin
val intent = Intent(this, DetailsActivity::class.java)
startActivity(intent)
```

### 🖆 Exercise: Create a broadcast receiver

1. Create a receiver class.
2. Override `onReceive()`.
3. Declare the receiver in the manifest or register it dynamically.
4. Send a matching application broadcast.
5. Observe the receiver's execution in Logcat.

### 🖆 Exercise: Explore a service

1. Create a basic service.
2. Declare it in the manifest.
3. Start it from an activity.
4. Inspect service callbacks.
5. Stop the service.
6. Review the lifecycle messages.

### 🖆 Exercise: Explore a content provider

1. Create a basic Content Provider class.
2. Define an authority.
3. Declare the provider in the manifest.
4. Implement a simple query operation.
5. Access the provider through ContentResolver.
6. Test data-access permissions.

### 🖆 Exercise: Inspect component declarations using ADB

Install an application and inspect its package information:

```bash
adb shell dumpsys package com.example.app
```

Search the output for activities, services, receivers, providers, and permissions.

# 🗁 Key Takeaways

* Android applications are built from four primary components.
* Activities provide user-facing screens.
* Services perform operations without requiring a user interface.
* Broadcast Receivers respond to broadcast messages.
* Content Providers manage and expose structured data.
* Intents enable communication between Android components.
* Intent Filters describe which implicit intents a component can handle.
* AndroidManifest.xml declares application components and configuration.
* Each component follows its own lifecycle and execution rules.
* Exported state and permissions control component accessibility.
* The Android framework manages component execution and lifecycle transitions.

# 🗁 Knowledge Check

1. What are the four primary Android application components?
2. What is the main responsibility of an Activity?
3. Does a Service automatically run on a separate thread?
4. What is the difference between a started service and a bound service?
5. What is the purpose of a Broadcast Receiver?
6. What problem does a Content Provider solve?
7. What is the difference between explicit and implicit intents?
8. What is the purpose of an Intent Filter?
9. Where are Android application components declared?
10. What does `android:exported` control?
11. How do ContentResolver and ContentProvider interact?
12. Which communication mechanism is appropriate for navigating between activities?

**You are ready to move on when:** you can explain the responsibilities and lifecycles of all four Android application components, declare them in the manifest, connect them through intents and framework APIs, and apply appropriate component access controls.
