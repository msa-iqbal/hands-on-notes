# Android Application Components

Android application components are the fundamental building blocks used to construct Android applications.

Each component has a specific responsibility and participates in the Android application lifecycle.

Android provides four primary application components:

* Activities
* Services
* Broadcast Receivers
* Content Providers

The `Application` class and Android Manifest also play important roles in application initialization, configuration, and component registration.

Understanding these components is essential for designing Android applications, managing application lifecycles, and communicating with the Android operating system.

# 🗁 Overview of Android Components

Android applications are built from components that interact with users, system services, and other applications.

### 🖆 Primary components

| Component | Responsibility |
|---|---|
| Activity | Provides a user interface |
| Service | Performs operations without requiring a user interface |
| Broadcast Receiver | Responds to broadcast messages |
| Content Provider | Manages and shares structured application data |
| Application | Maintains application-level initialization and state |
| Android Manifest | Declares application configuration and components |

### 🖆 Component architecture

```mermaid
flowchart TD
    A[Android Application] --> B[Activity]
    A --> C[Service]
    A --> D[Broadcast Receiver]
    A --> E[Content Provider]
    A --> F[Application Class]
    A --> G[Android Manifest]

    B --> H[User Interface]
    C --> I[Background Operations]
    D --> J[Broadcast Events]
    E --> K[Data Access]
    F --> L[Application Initialization]
    G --> M[Component Registration]
```

# 🗁 Activity

An Activity represents a screen or a focused interaction entry point in an Android application.

It provides a user interface through which users interact with application functionality.

Examples include:

* Login screen.
* Registration screen.
* Dashboard.
* Product details screen.
* Settings screen.
* Profile screen.

An application may contain multiple Activities, although modern Android applications commonly use a single Activity with multiple destinations managed through navigation libraries.

### 🖆 Activity responsibilities

* Displaying user interfaces.
* Handling user interactions.
* Managing screen lifecycle events.
* Coordinating UI-related application logic.
* Starting other Activities.
* Receiving results from other application components.

### 🖆 Activity lifecycle

An Activity moves through several lifecycle states as users interact with the application or the operating system changes its visibility.

```mermaid
flowchart TD
    A[Activity Created] --> B[onCreate]
    B --> C[onStart]
    C --> D[onResume]
    D --> E[Activity Running]
    E --> F{Activity State Change}
    F -->|Partially Obscured| G[onPause]
    G -->|Returns to Foreground| D
    G -->|No Longer Visible| H[onStop]
    H -->|Becomes Visible| C
    H -->|Finishes| I[onDestroy]
    E -->|Finishes| G
```

### 🖆 Activity lifecycle callbacks

| Callback | Purpose |
|---|---|
| `onCreate()` | Initializes the Activity |
| `onStart()` | Makes the Activity visible |
| `onResume()` | Places the Activity in the foreground for interaction |
| `onPause()` | Indicates that the Activity is losing foreground focus |
| `onStop()` | Indicates that the Activity is no longer visible |
| `onRestart()` | Called before a stopped Activity starts again |
| `onDestroy()` | Called when the Activity is being destroyed |

### 🖆 Kotlin Activity example

```kotlin
package com.example.app

import android.os.Bundle
import androidx.activity.ComponentActivity

class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_main)
    }

    override fun onStart() {
        super.onStart()
    }

    override fun onResume() {
        super.onResume()
    }

    override fun onPause() {
        super.onPause()
    }

    override fun onStop() {
        super.onStop()
    }

    override fun onDestroy() {
        super.onDestroy()
    }
}
```

### 🖆 Starting another Activity

Applications commonly use an `Intent` to request that Android launch another Activity.

```kotlin
val intent = Intent(this, ProfileActivity::class.java)

startActivity(intent)
```

Android resolves the request and starts the target Activity if it is available and permitted.

# 🗁 Service

A Service is an Android application component designed to perform operations without providing a user interface.

Services are commonly used for operations that need to continue independently of a particular Activity.

Examples include:

* Music playback.
* Active navigation.
* Ongoing data synchronization.
* Device communication.
* Long-running user-visible operations.

A Service does not automatically run on a separate thread. By default, its callbacks execute on the application's main thread.

Developers must use appropriate threading and asynchronous execution mechanisms for operations that could block the main thread.

### 🖆 Service responsibilities

* Managing ongoing operations.
* Supporting foreground operations.
* Providing application functionality to other components.
* Managing service lifecycle events.
* Coordinating background work when appropriate.

### 🖆 Service types

| Service type | Description |
|---|---|
| Started Service | Started through `startService()` or `startForegroundService()` |
| Bound Service | Allows other components to bind and interact with it |
| Foreground Service | Performs user-noticeable work with a persistent notification |

A Service can be both started and bound.

### 🖆 Service lifecycle

```mermaid
flowchart TD
    A[Application Component] --> B[Start Service]
    B --> C[onCreate]
    C --> D[onStartCommand]
    D --> E[Service Running]
    E --> F{Service Operation}
    F -->|Another Start Request| D
    F -->|Stop Request| G[onDestroy]
    E --> H[Client Binds]
    H --> I[onBind]
    I --> J[Client Interaction]
    J --> K[Client Unbinds]
    K --> L[onUnbind]
    L --> G
```

### 🖆 Kotlin Service example

```kotlin
package com.example.app

import android.app.Service
import android.content.Intent
import android.os.IBinder

class MusicService : Service() {

    override fun onCreate() {
        super.onCreate()
    }

    override fun onStartCommand(
        intent: Intent?,
        flags: Int,
        startId: Int
    ): Int {
        return START_NOT_STICKY
    }

    override fun onBind(intent: Intent?): IBinder? {
        return null
    }

    override fun onDestroy() {
        super.onDestroy()
    }
}
```

This example illustrates the Service lifecycle structure. It does not implement actual music playback.

### 🖆 Starting a Service

```kotlin
val intent = Intent(this, MusicService::class.java)

startService(intent)
```

### 🖆 Stopping a Service

```kotlin
val intent = Intent(this, MusicService::class.java)

stopService(intent)
```

### 🖆 Foreground Services

Foreground Services are intended for operations that are noticeable to users.

Examples include:

* Music playback.
* Active navigation.
* Ongoing calls.
* Certain device-connected operations.

A Foreground Service must display a notification and comply with the applicable Android version's foreground-service type and permission requirements.

### 🖆 Background execution limitations

Android places restrictions on background execution to preserve battery life and system performance.

For deferrable background tasks, developers should generally consider WorkManager rather than keeping a Service running indefinitely.

# 🗁 Broadcast Receiver

A Broadcast Receiver responds to broadcast messages sent by Android or applications.

Broadcasts communicate that an event has occurred.

Examples include:

* Battery status changes.
* Device boot completion.
* Connectivity-related events.
* Application-defined events.
* Certain system configuration changes.

A Broadcast Receiver does not provide a user interface.

### 🖆 Broadcast Receiver responsibilities

* Receiving broadcast messages.
* Inspecting broadcast actions.
* Responding to relevant events.
* Triggering appropriate application operations.
* Coordinating with other application components.

### 🖆 Broadcast communication

```mermaid
flowchart TD
    A[Event Occurs] --> B[Broadcast Sender]
    B --> C[Android Broadcast System]
    C --> D[Registered Receivers]
    D --> E[Receiver A]
    D --> F[Receiver B]
    D --> G[Receiver C]
    E --> H[Application Response]
    F --> I[Application Response]
    G --> J[Application Response]
```

### 🖆 Kotlin Broadcast Receiver example

```kotlin
package com.example.app

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent

class ExampleReceiver : BroadcastReceiver() {

    override fun onReceive(
        context: Context,
        intent: Intent
    ) {
        when (intent.action) {
            Intent.ACTION_AIRPLANE_MODE_CHANGED -> {
                // Handle the airplane mode broadcast.
            }
        }
    }
}
```

### 🖆 Registering a Broadcast Receiver

A receiver can be registered dynamically while the application is running.

```kotlin
val receiver = ExampleReceiver()

val filter = IntentFilter(
    Intent.ACTION_AIRPLANE_MODE_CHANGED
)

ContextCompat.registerReceiver(
    this,
    receiver,
    filter,
    ContextCompat.RECEIVER_EXPORTED
)
```

The appropriate exported flag depends on the intended sender and broadcast. Use `RECEIVER_NOT_EXPORTED` when the receiver should only receive broadcasts from the application or eligible system sources that do not require an exported receiver.

A dynamically registered receiver should be unregistered when it is no longer needed.

```kotlin
unregisterReceiver(receiver)
```

### 🖆 Manifest registration

Some Broadcast Receivers can also be declared in the Android Manifest.

```xml
<receiver
    android:name=".ExampleReceiver"
    android:exported="false">

    <intent-filter>
        <action android:name="com.example.app.CUSTOM_EVENT" />
    </intent-filter>

</receiver>
```

Manifest-declared receivers are subject to Android background execution restrictions. Many implicit broadcasts cannot be received through manifest registration by ordinary applications.

# 🗁 Content Provider

A Content Provider manages and exposes structured application data through a standardized interface.

It allows authorized applications and system components to access data without directly accessing another application's private database files.

Examples include:

* Contacts.
* Media files.
* Calendar information.
* Application-managed records.
* Shared structured datasets.

Content Providers commonly use a URI to identify the requested data.

### 🖆 Content Provider responsibilities

* Exposing structured data.
* Managing data access.
* Supporting query operations.
* Supporting insert, update, and delete operations.
* Enforcing access permissions.
* Abstracting the underlying storage implementation.

### 🖆 Content Provider architecture

```mermaid
flowchart TD
    A[Client Application] --> B[ContentResolver]
    B --> C[Content Provider]
    C --> D[Data Access Layer]
    D --> E[(SQLite Database)]
    D --> F[Files]
    D --> G[Other Storage]

    C --> H[Query Result]
    H --> B
    B --> A
```

### 🖆 Content URI

A Content URI identifies data managed by a Content Provider.

A typical Content URI has the following structure:

```text
content://authority/path/id
```

For example:

```text
content://com.example.provider/users/101
```

Its parts are:

| Part | Description |
|---|---|
| `content://` | Content Provider URI scheme |
| `authority` | Identifies the Content Provider |
| `path` | Identifies a data collection |
| `id` | Optionally identifies a particular record |

### 🖆 ContentResolver

Applications use `ContentResolver` to communicate with Content Providers.

Common operations include:

| Method | Purpose |
|---|---|
| `query()` | Reads data |
| `insert()` | Adds data |
| `update()` | Modifies data |
| `delete()` | Removes data |
| `getType()` | Retrieves a MIME type |

### 🖆 Query example

```kotlin
val uri = ContactsContract.Contacts.CONTENT_URI

val cursor = contentResolver.query(
    uri,
    null,
    null,
    null,
    null
)

cursor?.use {
    while (it.moveToNext()) {
        val id = it.getString(
            it.getColumnIndexOrThrow(
                ContactsContract.Contacts._ID
            )
        )
    }
}
```

Accessing contacts requires the appropriate runtime permission and must follow Android's applicable data-access requirements.

# 🗁 Application Class

The `Application` class represents the application-level object instantiated when the application process is created.

It provides a place for application-wide initialization and state management.

Examples of initialization tasks include:

* Initializing application-wide libraries.
* Configuring logging.
* Setting up dependency injection.
* Initializing application-level services.
* Registering process-level callbacks.

### 🖆 Application lifecycle

```mermaid
flowchart TD
    A[Application Process Created] --> B[Application Object Created]
    B --> C[attachBaseContext]
    C --> D[onCreate]
    D --> E[Application Components Initialize]
    E --> F[Application Runs]
    F --> G[Process Terminated]
```

The Application object exists within a process. If an application uses multiple processes, each process can have its own Application instance.

### 🖆 Kotlin Application example

```kotlin
package com.example.app

import android.app.Application

class MyApplication : Application() {

    override fun onCreate() {
        super.onCreate()

        initializeApplication()
    }

    private fun initializeApplication() {
        // Initialize application-wide dependencies.
    }
}
```

### 🖆 Registering the Application class

```xml
<application
    android:name=".MyApplication"
    android:label="@string/app_name"
    android:theme="@style/Theme.MyApplication">

</application>
```

The `Application` class should not be used as a replacement for a database, persistent storage, or lifecycle-aware state management.

# 🗁 Android Manifest

The Android Manifest is an XML configuration file that describes essential information about an Android application.

It is normally located at:

```text
app/src/main/AndroidManifest.xml
```

The manifest provides information to Android build tools and the operating system.

### 🖆 Manifest responsibilities

* Declaring application components.
* Declaring required permissions.
* Defining application metadata.
* Declaring supported features.
* Defining component export settings.
* Declaring intent filters.
* Specifying application configuration.

### 🖆 Manifest structure

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission
        android:name="android.permission.INTERNET" />

    <application
        android:name=".MyApplication"
        android:label="@string/app_name"
        android:theme="@style/Theme.MyApplication">

        <activity
            android:name=".MainActivity"
            android:exported="true">

            <intent-filter>
                <action
                    android:name="android.intent.action.MAIN" />

                <category
                    android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

        </activity>

        <service
            android:name=".MusicService"
            android:exported="false" />

        <receiver
            android:name=".ExampleReceiver"
            android:exported="false" />

    </application>

</manifest>
```

This is a simplified example. Actual declarations depend on the application's features, target SDK, and Android version.

### 🖆 Important Manifest elements

| Element | Purpose |
|---|---|
| `manifest` | Root configuration element |
| `uses-permission` | Declares permission requirements |
| `uses-feature` | Declares hardware or software feature requirements |
| `application` | Defines application-level configuration |
| `activity` | Declares an Activity |
| `service` | Declares a Service |
| `receiver` | Declares a Broadcast Receiver |
| `provider` | Declares a Content Provider |
| `intent-filter` | Describes the intents a component can handle |
| `meta-data` | Defines additional component or application metadata |

# 🗁 Intents and Component Communication

An Intent is a messaging object used to request an action from another Android component.

Intents are commonly used to:

* Start Activities.
* Start Services.
* Deliver broadcasts.
* Pass data between components.
* Request operations from other applications.

### 🖆 Explicit Intent

An explicit Intent identifies the target component directly.

```kotlin
val intent = Intent(
    this,
    ProfileActivity::class.java
)

startActivity(intent)
```

Explicit Intents are commonly used for communication between components within the same application.

### 🖆 Implicit Intent

An implicit Intent describes an action without directly identifying a component.

Android resolves the Intent against available component declarations.

```kotlin
val intent = Intent(
    Intent.ACTION_VIEW,
    Uri.parse("https://example.com")
)

startActivity(intent)
```

Android may display a component chooser if multiple applications can handle the requested action.

### 🖆 Intent communication diagram

```mermaid
flowchart TD
    A[Source Component] --> B[Create Intent]
    B --> C{Intent Type}
    C -->|Explicit| D[Identified Target]
    C -->|Implicit| E[Intent Resolution]
    E --> F[Matching Component]
    D --> G[Android System]
    F --> G
    G --> H[Target Component Executes]
```

# 🗁 Android Component Interaction

Android components are independent building blocks, but they can work together to implement application functionality.

Consider a media application:

* An Activity displays the media player interface.
* A Service handles playback operations.
* A Broadcast Receiver responds to relevant system or application events.
* A Content Provider may expose application-managed media information.
* The Application class initializes shared dependencies.

### 🖆 Example application architecture

```mermaid
flowchart TD
    U[User] --> A[Player Activity]
    A -->|Start or Control| S[Playback Service]
    S -->|Playback State| A
    B[Broadcast Receiver] -->|Event Notification| S
    A -->|Read Media Data| P[Content Provider]
    P --> D[(Media Metadata)]
    APP[Application Class] --> A
    APP --> S
    M[Android Manifest] --> A
    M --> S
    M --> B
    M --> P
```

This architecture illustrates component responsibilities. Actual applications may use additional components and platform APIs.

# 🗁 Component Security and Exported State

Android applications operate within a security model that restricts access to application components and data.

The `android:exported` attribute determines whether other applications can launch or interact with a declared component through its external entry points.

### 🖆 Exported components

| Value | Meaning |
|---|---|
| `true` | Component is available to other applications, subject to applicable access controls |
| `false` | Component is not generally available to other applications through external component launching |

For applications targeting Android 12 or later, components with intent filters must explicitly declare `android:exported`.

### 🖆 Example private Activity

```xml
<activity
    android:name=".InternalActivity"
    android:exported="false" />
```

### 🖆 Example exported Activity

```xml
<activity
    android:name=".ShareActivity"
    android:exported="true">

    <intent-filter>
        <action
            android:name="android.intent.action.SEND" />

        <category
            android:name="android.intent.category.DEFAULT" />

        <data android:mimeType="text/plain" />
    </intent-filter>

</activity>
```

Exporting a component creates an external entry point. Validate incoming data and apply suitable permissions and authorization checks.

# 🗁 Android Component Comparison

| Component | UI | Main purpose | Common interaction |
|---|---|---|---|
| Activity | Yes | User interaction | Intent |
| Service | No | Operations and ongoing work | Intent or binding |
| Broadcast Receiver | No | Responding to broadcasts | Broadcast Intent |
| Content Provider | No | Structured data access | ContentResolver |
| Application | No | Process-level initialization | Application context |
| Manifest | No | Application configuration | Android system and build tools |

# 🗁 Practical Exercises

### 🖆 Exercise: Create an Activity

1. Create a new Android project.
2. Add a `ProfileActivity`.
3. Declare it in the Android Manifest.
4. Add a button to the main screen.
5. Use an explicit Intent to open the profile screen.
6. Observe the Activity lifecycle callbacks.

### 🖆 Exercise: Create a Service

1. Create a Service class.
2. Register it in the Android Manifest.
3. Start the Service from an Activity.
4. Observe its lifecycle callbacks.
5. Stop the Service.
6. Inspect the application logs.

### 🖆 Exercise: Create a Broadcast Receiver

1. Create a class extending `BroadcastReceiver`.
2. Override `onReceive()`.
3. Register the receiver dynamically.
4. Send an application-defined broadcast.
5. Observe the receiver response.
6. Unregister the receiver when appropriate.

### 🖆 Exercise: Explore a Content Provider

1. Open an Android project.
2. Inspect a Content Provider declaration.
3. Identify its authority.
4. Examine the Content URI structure.
5. Use `ContentResolver` to query an accessible provider.
6. Inspect the returned Cursor.

### 🖆 Exercise: Inspect the Android Manifest

1. Open `AndroidManifest.xml`.
2. Identify the application declaration.
3. Locate the launcher Activity.
4. Inspect declared permissions.
5. Identify Services and Receivers.
6. Review each component's exported state.

# 🗁 Key Takeaways

* Android applications are composed of independent application components.
* Activities provide user-facing interaction entry points.
* Services support operations that do not require a user interface.
* Broadcast Receivers respond to broadcast messages.
* Content Providers expose structured data through a standardized interface.
* The Application class supports process-level initialization.
* The Android Manifest declares application configuration and components.
* Intents support communication between Android components.
* Android enforces component isolation and access controls.
* Components must be designed around their lifecycle and execution constraints.

# 🗁 Knowledge Check

1. What are the four primary Android application components?
2. What is the responsibility of an Activity?
3. Does a Service automatically execute on a background thread?
4. What is the difference between a started Service and a bound Service?
5. What is the purpose of a Broadcast Receiver?
6. How does a Content Provider expose application data?
7. What is the role of `ContentResolver`?
8. What is the purpose of the Application class?
9. Why is the Android Manifest important?
10. What is the difference between explicit and implicit Intents?
11. What does `android:exported` control?
12. Why should Android components follow their lifecycle requirements?

**You are ready to move on when:** you can explain the responsibilities of Android's primary application components, implement basic component communication, declare components in the Android Manifest, and understand how Android manages their lifecycles.
