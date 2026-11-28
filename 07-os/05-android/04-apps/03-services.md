# Android Services

An Android Service is an application component designed to perform operations without requiring a user interface.

Services are commonly used for operations that need to continue independently of direct user interaction, such as:

* Playing audio.
* Managing an ongoing navigation session.
* Maintaining a connection to an external device.
* Performing application-related background operations.
* Handling work associated with another application component.

A Service does not automatically run on a separate thread. By default, its callbacks execute on the application's main thread.

Long-running or blocking operations must be handled using appropriate threading or asynchronous execution mechanisms.

# 🗁 Understanding Android Services

A Service is one of the fundamental Android application components.

Unlike an Activity, a Service does not provide a user interface. It provides a component lifecycle through which an application can perform work.

### 🖆 Service architecture

```mermaid
flowchart TD
    A[Android Application] --> B[Activity or Other Component]
    B --> C[Service Request]
    C --> D[Android Framework]
    D --> E[Service Instance]
    E --> F[Service Logic]
    F --> G[Background or Asynchronous Work]
```

### 🖆 Service responsibilities

* Perform operations without a dedicated user interface.
* Support ongoing application functionality.
* Expose functionality to other application components when appropriate.
* Manage work associated with service lifecycle events.
* Provide a component that can be started or bound by other components.

# 🗁 Types of Android Services

Android provides three commonly discussed service interaction models.

| Type | Description | Example |
|---|---|---|
| Started Service | Started through `startService()` or `startForegroundService()` | An ongoing operation |
| Bound Service | Allows other components to interact with the service through a binding interface | A media playback controller |
| Foreground Service | Performs user-noticeable work with a persistent notification | Navigation or active audio playback |

A service can be both started and bound.

Foreground Service is not a separate base class. It is a service operating under foreground execution requirements.

# 🗁 Started Services

A Started Service begins when an application component calls `startService()`.

The service continues running until it stops itself or another authorized component stops it.

### 🖆 Started Service lifecycle

```mermaid
flowchart TD
    A[Application Component] --> B[startService]
    B --> C[Service Created]
    C --> D[onStartCommand]
    D --> E[Service Performs Work]
    E --> F{Work Complete?}
    F -->|Yes| G[stopSelf]
    F -->|No| E
    G --> H[onDestroy]
```

### 🖆 Creating a Started Service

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

        Log.d("DownloadService", "Service started")

        return START_NOT_STICKY
    }

    override fun onDestroy() {
        super.onDestroy()

        Log.d("DownloadService", "Service destroyed")
    }
}
```

Returning `null` from `onBind()` indicates that the service does not provide a binding interface.

### 🖆 Starting a Service

```kotlin
val intent = Intent(this, DownloadService::class.java)

startService(intent)
```

### 🖆 Stopping a Service

```kotlin
val intent = Intent(this, DownloadService::class.java)

stopService(intent)
```

A service can also stop itself:

```kotlin
stopSelf()
```

Started services should define clear stopping conditions and manage their resources appropriately.

# 🗁 onStartCommand()

`onStartCommand()` is invoked when a started service receives a start request.

It returns an integer that tells Android how to handle the service if its process is terminated.

### 🖆 Return values

| Return value | Behavior |
|---|---|
| `START_NOT_STICKY` | The system does not automatically recreate the service after process termination |
| `START_STICKY` | The system may recreate the service, potentially delivering a null Intent |
| `START_REDELIVER_INTENT` | The system may recreate the service and redeliver the last delivered Intent |

### 🖆 Example

```kotlin
override fun onStartCommand(
    intent: Intent?,
    flags: Int,
    startId: Int
): Int {

    val operation = intent?.getStringExtra("OPERATION")

    Log.d("DownloadService", "Operation: $operation")

    return START_NOT_STICKY
}
```

These return values do not guarantee uninterrupted execution. Android can restrict or terminate background work according to system policies.

# 🗁 Bound Services

A Bound Service allows other application components to communicate with it through an `IBinder` interface.

A component binds using `bindService()` and receives an `IBinder` through `onServiceConnected()`.

Bound services are useful when a component needs to call service methods or receive service-provided information.

### 🖆 Bound Service architecture

```mermaid
flowchart TD
    A[Activity] --> B[bindService]
    B --> C[Android Framework]
    C --> D[Bound Service]
    D --> E[IBinder]
    E --> F[Service Connection]
    F --> A
    A --> G[Call Service Methods]
```

### 🖆 Creating a Bound Service

```kotlin
class LocalService : Service() {

    private val binder = LocalBinder()

    inner class LocalBinder : Binder() {
        fun getService(): LocalService {
            return this@LocalService
        }
    }

    override fun onBind(intent: Intent): IBinder {
        return binder
    }

    fun getMessage(): String {
        return "Hello from LocalService"
    }
}
```

### 🖆 Binding from an Activity

```kotlin
private var localService: LocalService? = null
private var isBound = false

private val connection = object : ServiceConnection {

    override fun onServiceConnected(
        name: ComponentName?,
        service: IBinder?
    ) {
        val binder = service as LocalService.LocalBinder

        localService = binder.getService()
        isBound = true

        Log.d(
            "MainActivity",
            localService?.getMessage() ?: ""
        )
    }

    override fun onServiceDisconnected(name: ComponentName?) {
        localService = null
        isBound = false
    }
}
```

### 🖆 Starting the binding

```kotlin
val intent = Intent(this, LocalService::class.java)

bindService(
    intent,
    connection,
    Context.BIND_AUTO_CREATE
)
```

### 🖆 Unbinding the Service

```kotlin
if (isBound) {
    unbindService(connection)
    isBound = false
}
```

A service that is only bound generally remains active while at least one client is bound to it. Once all clients unbind, Android can destroy it.

A service that is also started can continue running after its clients unbind.

# 🗁 Foreground Services

A Foreground Service performs work that is noticeable to the user.

Android requires foreground services to display a persistent notification.

Common examples include:

* Audio playback.
* Active navigation.
* Ongoing communication.
* User-initiated data transfer.
* Certain device-connected operations.

### 🖆 Foreground Service architecture

```mermaid
flowchart TD
    A[Application] --> B[Start Foreground Service]
    B --> C[Service Starts]
    C --> D[startForeground]
    D --> E[Persistent Notification]
    E --> F[User-Noticeable Operation]
    F --> G[Stop Foreground Work]
    G --> H[Remove Notification]
    H --> I[Stop Service]
```

### 🖆 Creating a Foreground Service

```kotlin
class MusicService : Service() {

    override fun onCreate() {
        super.onCreate()

        createNotificationChannel()
    }

    override fun onStartCommand(
        intent: Intent?,
        flags: Int,
        startId: Int
    ): Int {

        val notification = NotificationCompat.Builder(
            this,
            "music_channel"
        )
            .setContentTitle("Music Player")
            .setContentText("Audio playback is active")
            .setSmallIcon(R.drawable.ic_music)
            .build()

        ServiceCompat.startForeground(
            this,
            1,
            notification,
            ServiceInfo.FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK
        )

        return START_NOT_STICKY
    }

    override fun onBind(intent: Intent?): IBinder? {
        return null
    }
}
```

This example uses AndroidX Core's `ServiceCompat` API and a media playback foreground-service type. The manifest and runtime configuration must also satisfy the requirements for the selected service type.

### 🖆 Creating a Notification Channel

Android 8.0 and later require notification channels for notifications.

```kotlin
private fun createNotificationChannel() {

    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {

        val channel = NotificationChannel(
            "music_channel",
            "Music Playback",
            NotificationManager.IMPORTANCE_LOW
        )

        val manager = getSystemService(
            NotificationManager::class.java
        )

        manager.createNotificationChannel(channel)
    }
}
```

### 🖆 Starting a Foreground Service

```kotlin
val intent = Intent(this, MusicService::class.java)

ContextCompat.startForegroundService(this, intent)
```

A service started this way must promote itself to foreground execution within the platform's required time limit.

### 🖆 Stopping a Foreground Service

```kotlin
stopForeground(STOP_FOREGROUND_REMOVE)
stopSelf()
```

Foreground services are subject to platform restrictions, notification requirements, and foreground-service-type policies.

# 🗁 Service Lifecycle

Android manages service lifecycle callbacks according to how the service is started and bound.

### 🖆 Service lifecycle callbacks

| Callback | Responsibility |
|---|---|
| `onCreate()` | Initializes the service instance |
| `onStartCommand()` | Handles a start request |
| `onBind()` | Returns the service binding interface |
| `onUnbind()` | Handles the removal of bound clients |
| `onRebind()` | Handles a new binding after an unbind when rebinding is enabled |
| `onDestroy()` | Performs final service cleanup |

### 🖆 Started Service lifecycle

```mermaid
flowchart TD
    A[Service Requested] --> B[onCreate]
    B --> C[onStartCommand]
    C --> D[Service Running]
    D --> E{Stop Requested?}
    E -->|No| D
    E -->|Yes| F[onDestroy]
```

### 🖆 Bound Service lifecycle

```mermaid
flowchart TD
    A[Client Calls bindService] --> B[onCreate]
    B --> C[onBind]
    C --> D[Client Connected]
    D --> E[Client Uses Service]
    E --> F[Client Unbinds]
    F --> G[onUnbind]
    G --> H{Another Client Bound?}
    H -->|Yes| E
    H -->|No| I[onDestroy]
```

The exact callbacks depend on whether the service is started, bound, or both.

# 🗁 Service Declaration

Services must be declared in the Android manifest.

### 🖆 AndroidManifest.xml

```xml
<application>

    <service
        android:name=".DownloadService"
        android:exported="false" />

</application>
```

### 🖆 Important service attributes

| Attribute | Description |
|---|---|
| `android:name` | Service implementation class |
| `android:exported` | Controls whether other applications can access the service |
| `android:permission` | Specifies a permission required to interact with the service |
| `android:foregroundServiceType` | Declares the foreground-service types supported by the service |

For internal application services, `android:exported="false"` is generally appropriate.

# 🗁 Foreground Service Types and Permissions

Modern Android versions require foreground services to declare their intended service types.

The required permissions depend on the service type and Android version.

### 🖆 Example manifest configuration

```xml
<manifest>

    <uses-permission
        android:name="android.permission.FOREGROUND_SERVICE" />

    <uses-permission
        android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />

    <application>

        <service
            android:name=".MusicService"
            android:exported="false"
            android:foregroundServiceType="mediaPlayback" />

    </application>

</manifest>
```

The `FOREGROUND_SERVICE_MEDIA_PLAYBACK` permission is required for the media playback type on Android versions that enforce type-specific foreground-service permissions.

Some foreground-service types also require runtime permissions, additional prerequisites, or special eligibility conditions.

### 🖆 Common foreground-service types

| Type | Typical use |
|---|---|
| `camera` | Camera operations |
| `connectedDevice` | Connected device interaction |
| `dataSync` | Data synchronization |
| `location` | Location-related operations |
| `mediaPlayback` | Audio or video playback |
| `mediaProjection` | Screen or media projection |
| `microphone` | Audio recording |
| `phoneCall` | Ongoing phone calls |
| `shortService` | Short, critical operations |

Use only the type that accurately describes the work being performed.

# 🗁 Android Background Execution Limits

Android restricts background execution to preserve battery life, system performance, and user privacy.

A service started while an application is in the background may be subject to additional restrictions.

### 🖆 Background execution flow

```mermaid
flowchart TD
    A[Application Requests Background Work] --> B[Android Checks Execution Policy]
    B --> C{Execution Allowed?}
    C -->|Yes| D[Work Can Proceed]
    C -->|No| E[Request Restricted or Deferred]
    E --> F[Use an Appropriate Background API]
```

### 🖆 Background execution considerations

* Background services are restricted on modern Android versions.
* Foreground services require a visible notification.
* Foreground-service starts are subject to background-start restrictions.
* Some foreground-service types require specific permissions and conditions.
* Background work may be deferred by the system.
* Doze and App Standby can affect execution and network access.

Do not use a continuously running service for work that can be handled by a scheduled or deferrable background-work API.

# 🗁 WorkManager and Services

WorkManager is an AndroidX library for scheduling persistent background work.

It is suitable for operations that should execute even if the application exits or the device restarts, subject to system scheduling and constraints.

Examples include:

* Uploading application data.
* Synchronizing records.
* Processing queued operations.
* Periodic maintenance tasks.
* Retrying failed work.

### 🖆 WorkManager architecture

```mermaid
flowchart TD
    A[Application] --> B[WorkManager]
    B --> C[WorkRequest]
    C --> D[System Scheduler]
    D --> E[Worker Execution]
    E --> F[Operation Completed]
```

### 🖆 Worker example

```kotlin
class SyncWorker(
    context: Context,
    parameters: WorkerParameters
) : Worker(context, parameters) {

    override fun doWork(): Result {

        Log.d("SyncWorker", "Synchronization started")

        return Result.success()
    }
}
```

### 🖆 Scheduling work

```kotlin
val syncRequest = OneTimeWorkRequestBuilder<SyncWorker>()
    .build()

WorkManager.getInstance(applicationContext)
    .enqueue(syncRequest)
```

### 🖆 Service vs WorkManager

| Feature | Service | WorkManager |
|---|---|---|
| Primary purpose | Component-based execution | Persistent scheduled work |
| Lifecycle | Android component lifecycle | Work request lifecycle |
| Scheduling | Started or bound by components | Managed by WorkManager |
| Deferred execution | Not its primary purpose | Supported |
| Constraints | Managed by application and platform policies | Built-in constraints |
| Persistent work | Requires additional design | Designed for persistent work |

WorkManager does not guarantee immediate execution. Use it when work can be scheduled and deferred according to system constraints.

# 🗁 Service Threading Model

A Service does not automatically create a background thread.

Its lifecycle callbacks normally execute on the application's main thread.

Performing long-running operations directly inside service callbacks can block the main thread and cause an Application Not Responding condition.

### 🖆 Main-thread execution

```mermaid
flowchart TD
    A[Android Main Thread] --> B[Service Callback]
    B --> C[Long Running Operation]
    C --> D[Main Thread Blocked]
    D --> E[Poor UI Responsiveness]
```

### 🖆 Background-thread execution

```mermaid
flowchart TD
    A[Service Callback] --> B[Start Background Work]
    B --> C[Background Executor]
    C --> D[Long Running Operation]
    D --> E[Main Thread Remains Responsive]
```

### 🖆 Executor example

```kotlin
class DownloadService : Service() {

    private val executor = Executors.newSingleThreadExecutor()

    override fun onStartCommand(
        intent: Intent?,
        flags: Int,
        startId: Int
    ): Int {

        executor.execute {

            // Perform background work here.

            stopSelf(startId)
        }

        return START_NOT_STICKY
    }

    override fun onBind(intent: Intent?): IBinder? {
        return null
    }

    override fun onDestroy() {
        executor.shutdown()

        super.onDestroy()
    }
}
```

This example demonstrates basic background execution. Production services should also handle cancellation, failures, shutdown behavior, and multiple start requests correctly.

# 🗁 Service Security

Services can expose application functionality to other components and applications.

Their accessibility must be configured carefully.

### 🖆 Security considerations

* Set `android:exported="false"` for internal services.
* Use explicit Intents for internal service communication.
* Protect externally accessible services with appropriate permissions.
* Validate all incoming Intent data.
* Avoid exposing sensitive operations without authorization.
* Keep service interfaces as small as practical.

### 🖆 Internal service example

```xml
<service
    android:name=".InternalService"
    android:exported="false" />
```

### 🖆 Permission-protected service example

```xml
<permission
    android:name="com.example.app.ACCESS_SERVICE"
    android:protectionLevel="signature" />

<service
    android:name=".ProtectedService"
    android:exported="true"
    android:permission="com.example.app.ACCESS_SERVICE" />
```

A signature-level permission restricts access to applications signed with the same signing certificate.

# 🗁 Service Debugging

ADB and Android Studio provide tools for inspecting service execution.

### 🖆 Inspect running services

```bash
adb shell dumpsys activity services
```

### 🖆 Inspect application process information

```bash
adb shell dumpsys activity processes
```

### 🖆 Inspect package information

```bash
adb shell dumpsys package com.example.app
```

### 🖆 Inspect service-related logs

```bash
adb logcat -s DownloadService
```

### 🖆 Force-stop an application

```bash
adb shell am force-stop com.example.app
```

Force-stopping an application terminates its process and stops its services. The application remains in a stopped state until an appropriate user or system action allows it to run again.

# 🗁 Common Service Problems

### 🖆 Service stops unexpectedly

Possible causes:

* Application process termination.
* Background execution restrictions.
* Explicit service shutdown.
* Resource pressure.
* Incorrect restart behavior.

Recommended approach:

* Select the appropriate service execution model.
* Handle process recreation correctly.
* Use WorkManager for persistent deferrable work.
* Inspect system logs and service state.

### 🖆 Application Not Responding

Possible causes:

* Blocking database queries.
* Network operations on the main thread.
* Long-running calculations inside callbacks.
* Synchronous file operations.

Recommended approach:

* Move blocking operations to background execution.
* Keep lifecycle callbacks short.
* Use appropriate concurrency mechanisms.

### 🖆 Foreground Service fails to start

Possible causes:

* Missing foreground-service permissions.
* Missing service type declaration.
* Invalid runtime prerequisites.
* Background-start restrictions.
* Failure to promote the service within the required time.

Recommended approach:

* Verify the manifest.
* Check the declared foreground-service type.
* Validate runtime permissions and eligibility.
* Inspect Logcat for the underlying exception.

### 🖆 Bound Service disconnects

Possible causes:

* Service process termination.
* Service destruction.
* Incorrect client lifecycle handling.
* Binding or unbinding mistakes.

Recommended approach:

* Handle `onServiceDisconnected()`.
* Track binding state.
* Rebind when appropriate.
* Avoid retaining invalid service references.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Started Service

1. Create a new Android application.
2. Implement a service class.
3. Override `onCreate()`.
4. Override `onStartCommand()`.
5. Declare the service in the manifest.
6. Start it from an Activity.
7. Stop it using `stopService()`.
8. Inspect lifecycle logs.

### 🖆 Exercise: Implement a Bound Service

1. Create a service extending `Service`.
2. Implement an `IBinder` interface.
3. Add a method that returns a message.
4. Bind to the service from an Activity.
5. Retrieve the service instance.
6. Call its method.
7. Unbind when the Activity no longer needs it.

### 🖆 Exercise: Build a Foreground Service

1. Create a service for a legitimate user-visible operation.
2. Create a notification channel.
3. Declare the appropriate foreground-service type.
4. Add the required manifest permissions.
5. Start the service using `startForegroundService()`.
6. Promote it using `ServiceCompat.startForeground()`.
7. Display a persistent notification.
8. Stop the service and remove its notification.

### 🖆 Exercise: Compare Service and WorkManager

1. Create a simple background operation.
2. Implement it using a Service.
3. Implement a similar operation using WorkManager.
4. Compare execution timing.
5. Test behavior after application exit.
6. Observe how the system manages each approach.

### 🖆 Exercise: Inspect Services with ADB

1. Start a service.
2. Inspect active service information.
3. Review service logs.
4. Stop the service.
5. Inspect the service state again.
6. Compare the results.

# 🗁 Key Takeaways

* A Service is an Android component that performs work without a dedicated user interface.
* Services do not automatically execute on background threads.
* Started Services are initiated through service start requests.
* Bound Services expose functionality through an `IBinder` interface.
* Foreground Services perform user-noticeable operations and display persistent notifications.
* A Service can be both started and bound.
* Android restricts background execution to manage system resources.
* Foreground Services require appropriate types, permissions, and runtime conditions.
* WorkManager is suitable for persistent, deferrable background work.
* ADB and Android Studio help inspect and debug service execution.

# 🗁 Knowledge Check

1. What is an Android Service?
2. How does a Service differ from an Activity?
3. What is the difference between a Started Service and a Bound Service?
4. What is the purpose of `onStartCommand()`?
5. What does `START_NOT_STICKY` mean?
6. What is an `IBinder`?
7. Why does a Foreground Service require a notification?
8. Does a Service automatically run on a background thread?
9. What are Android background execution limits?
10. When should WorkManager be used instead of a Service?
11. Why should internal services use `android:exported="false"`?
12. Which ADB command can inspect running services?

**You are ready to move on when:** you can implement started, bound, and foreground services, understand their lifecycle and execution constraints, and choose the correct Android background-work mechanism.
