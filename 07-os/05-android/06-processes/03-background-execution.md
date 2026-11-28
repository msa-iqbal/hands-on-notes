# Android Background Execution

Android Background Execution describes how applications perform tasks when they are not actively visible to the user.

Android places restrictions on background execution to protect battery life, memory, system performance, and user privacy.

Applications must select appropriate background execution mechanisms according to the task's requirements, duration, persistence, and user visibility.

Common background execution mechanisms include:

* WorkManager.
* JobScheduler.
* Foreground Services.
* AlarmManager.
* Kotlin Coroutines.
* Executors and background threads.

# 🗁 Understanding Background Execution

Background execution occurs when an application performs operations outside its immediate foreground user interaction.

Examples include:

* Synchronizing application data.
* Uploading files.
* Downloading content.
* Processing images.
* Sending scheduled notifications.
* Monitoring an ongoing user-visible operation.
* Updating local databases.

Android distinguishes between ordinary background work and ongoing work that must remain visible to the user.

### 🖆 Background execution architecture

```mermaid
flowchart TD
    A[Application Task] --> B{Execution Requirement}
    B -->|Deferrable Persistent Work| C[WorkManager]
    B -->|System Scheduled Job| D[JobScheduler]
    B -->|Ongoing User Visible Work| E[Foreground Service]
    B -->|Time Based Event| F[AlarmManager]
    B -->|Concurrent In Process Work| G[Coroutines or Executors]
    C --> H[Background Execution]
    D --> H
    E --> H
    F --> H
    G --> H
```

### 🖆 Background execution characteristics

* Background work may be delayed by the operating system.
* The application process may be terminated.
* Some execution mechanisms preserve scheduled work across process death.
* Battery optimization can affect execution timing.
* Modern Android versions enforce background execution restrictions.
* User-visible ongoing work may require a foreground service.

# 🗁 Android Background Execution Restrictions

Android introduced background execution restrictions to reduce unnecessary resource consumption.

Applications cannot assume that background services or processes will continue running indefinitely.

Restrictions vary according to Android version, application target SDK, device configuration, and permission state.

### 🖆 Common restrictions

| Restriction | Description |
|---|---|
| Background service limits | Restrict starting and running ordinary background services |
| Background activity launch limits | Restrict unexpectedly displaying Activities |
| Battery optimization | Limits unnecessary background resource consumption |
| Doze mode | Defers selected background activity while the device is idle |
| App Standby | Restricts activity for applications that are not actively used |
| Exact alarm restrictions | Control access to precise scheduled alarms |
| Foreground service requirements | Require appropriate service declarations and permissions |

### 🖆 Background restriction flow

```mermaid
flowchart TD
    A[Application Moves to Background] --> B[Android Evaluates Execution]
    B --> C{Execution Mechanism}
    C -->|Ordinary Background Service| D[Apply Background Restrictions]
    C -->|WorkManager| E[Schedule Eligible Work]
    C -->|Foreground Service| F[Apply Foreground Service Rules]
    C -->|AlarmManager| G[Apply Alarm Restrictions]
    D --> H[Execution May Be Limited]
    E --> I[System Executes When Eligible]
    F --> J[User Visible Ongoing Work]
    G --> K[Scheduled Alarm Delivery]
```

# 🗁 Main Thread and Background Threads

Android applications normally have a main thread responsible for UI interaction and event processing.

Long-running operations should not block this thread.

Blocking the main thread can make an application unresponsive and may cause an Application Not Responding (ANR) condition.

### 🖆 Main thread responsibilities

* Process UI events.
* Execute lifecycle callbacks.
* Update application views.
* Handle input events.
* Perform lightweight operations.

### 🖆 Background thread responsibilities

* Network communication.
* File processing.
* Database operations.
* Image processing.
* Computationally intensive tasks.

### 🖆 Thread execution architecture

```mermaid
flowchart TD
    A[Android Application Process] --> B[Main Thread]
    A --> C[Background Threads]
    B --> D[UI Events]
    B --> E[Lifecycle Callbacks]
    B --> F[View Updates]
    C --> G[Network Operations]
    C --> H[File Operations]
    C --> I[Data Processing]
    C --> J[Database Operations]
```

### 🖆 Important distinction

A background thread is not the same as Android background execution.

A background thread executes work on a separate thread within the application process.

If Android terminates that process, the thread and its work also stop.

For work that must be scheduled or persisted independently of the current process, use an appropriate system-managed API.

# 🗁 Kotlin Coroutines for Background Work

Kotlin Coroutines provide a structured way to perform asynchronous operations.

They allow developers to write concurrent code without manually managing every thread.

Coroutines are commonly used for:

* Network requests.
* Database operations.
* File processing.
* Concurrent computations.
* Lifecycle-aware application operations.

### 🖆 Coroutine dispatchers

| Dispatcher | Purpose |
|---|---|
| `Dispatchers.Main` | Main thread execution |
| `Dispatchers.IO` | Blocking I/O operations |
| `Dispatchers.Default` | CPU-intensive operations |
| `Dispatchers.Unconfined` | Specialized execution behavior |

### 🖆 Example

```kotlin
class Repository {

    suspend fun loadData(): String =
        withContext(Dispatchers.IO) {
            // Perform an I/O operation.
            "Data loaded"
        }
}
```

### 🖆 Launching a coroutine from an Activity

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        lifecycleScope.launch {
            val result = withContext(Dispatchers.IO) {
                loadData()
            }

            Log.d("BackgroundWork", result)
        }
    }

    private fun loadData(): String {
        return "Background operation completed"
    }
}
```

### 🖆 Coroutine lifecycle considerations

* `lifecycleScope` is cancelled when its Lifecycle is destroyed.
* `viewModelScope` is cancelled when its ViewModel is cleared.
* Coroutines do not independently survive process termination.
* Long-running persistent work should use a system-managed scheduling mechanism.
* Blocking operations should use an appropriate dispatcher.

# 🗁 Executor Framework

Java Executors provide thread management and task execution capabilities.

They are useful when an application needs controlled execution of background tasks.

### 🖆 Common executor types

| Executor | Purpose |
|---|---|
| SingleThreadExecutor | Executes tasks sequentially on one worker thread |
| FixedThreadPool | Uses a fixed number of worker threads |
| CachedThreadPool | Reuses available threads and may create additional threads |
| ScheduledThreadPool | Executes scheduled and periodic tasks |

### 🖆 Example

```kotlin
class BackgroundExecutor {

    private val executor =
        Executors.newSingleThreadExecutor()

    fun executeTask() {
        executor.execute {
            val result = performWork()

            Log.d("Executor", result)
        }
    }

    fun shutdown() {
        executor.shutdown()
    }

    private fun performWork(): String {
        return "Task completed"
    }
}
```

Executors manage threads within the application process. They do not provide persistent scheduling across process termination.

# 🗁 WorkManager

WorkManager is an AndroidX library for scheduling deferrable and guaranteed-to-run background work.

It is appropriate for tasks that should eventually execute even if the application process exits.

Examples include:

* Uploading application data.
* Synchronizing records.
* Sending queued information.
* Processing files.
* Performing periodic maintenance.
* Downloading application content.

WorkManager delegates scheduling to suitable platform mechanisms and manages work persistence.

### 🖆 WorkManager architecture

```mermaid
flowchart TD
    A[Application] --> B[WorkManager API]
    B --> C[WorkRequest]
    C --> D[Work Database]
    C --> E[Scheduling Mechanism]
    E --> F[JobScheduler or Compatible Mechanism]
    F --> G[Worker Execution]
    G --> H[Work Result]
    H --> I[Work State Updated]
```

### 🖆 WorkManager components

| Component | Responsibility |
|---|---|
| WorkManager | Schedules and manages work |
| Worker | Contains background task implementation |
| WorkRequest | Defines a work request |
| Constraints | Defines execution requirements |
| WorkInfo | Exposes work status |
| WorkManager Database | Stores persistent work information |

### 🖆 Adding the dependency

```kotlin
dependencies {
    implementation(
        "androidx.work:work-runtime-ktx:<version>"
    )
}
```

Use the appropriate current WorkManager version in the project.

### 🖆 Creating a Worker

```kotlin
class UploadWorker(
    context: Context,
    parameters: WorkerParameters
) : Worker(context, parameters) {

    override fun doWork(): Result {

        return try {
            uploadData()

            Result.success()

        } catch (exception: Exception) {

            Result.retry()
        }
    }

    private fun uploadData() {
        // Upload application data.
    }
}
```

### 🖆 Scheduling work

```kotlin
val uploadRequest =
    OneTimeWorkRequestBuilder<UploadWorker>()
        .build()

WorkManager.getInstance(context)
    .enqueue(uploadRequest)
```

### 🖆 WorkManager execution states

| State | Description |
|---|---|
| ENQUEUED | Waiting for execution |
| RUNNING | Currently executing |
| SUCCEEDED | Completed successfully |
| FAILED | Completed unsuccessfully |
| BLOCKED | Waiting for prerequisite work |
| CANCELLED | Work was cancelled |

### 🖆 WorkManager result types

| Result | Description |
|---|---|
| `Result.success()` | Work completed successfully |
| `Result.failure()` | Work failed permanently |
| `Result.retry()` | Work should be retried according to its backoff policy |

# 🗁 One-Time Work Requests

A One-Time WorkRequest schedules a task that should execute once.

It can be used for uploads, synchronization, file processing, and other deferrable operations.

### 🖆 Example

```kotlin
val request =
    OneTimeWorkRequestBuilder<UploadWorker>()
        .build()

WorkManager.getInstance(context)
    .enqueue(request)
```

### 🖆 One-time work characteristics

* Executes once when scheduling conditions are satisfied.
* Can be delayed by system scheduling.
* Supports constraints.
* Supports input and output data.
* Can be chained with other work requests.
* Persists scheduling information.

# 🗁 Periodic Work Requests

Periodic work executes repeatedly according to a configured interval.

It is useful for recurring maintenance and synchronization tasks.

### 🖆 Example

```kotlin
val periodicRequest =
    PeriodicWorkRequestBuilder<SyncWorker>(
        15,
        TimeUnit.MINUTES
    ).build()

WorkManager.getInstance(context)
    .enqueueUniquePeriodicWork(
        "periodic_sync",
        ExistingPeriodicWorkPolicy.UPDATE,
        periodicRequest
    )
```

The minimum repeat interval for periodic WorkManager work is 15 minutes.

Periodic work is not an exact timer. Android controls the actual execution time according to constraints, scheduling, and system conditions.

# 🗁 WorkManager Constraints

Constraints specify conditions that must be satisfied before a worker can execute.

### 🖆 Common constraints

| Constraint | Description |
|---|---|
| NetworkType | Required network connection |
| RequiresCharging | Device must be charging |
| RequiresBatteryNotLow | Battery must not be low |
| RequiresStorageNotLow | Storage must not be low |
| RequiresDeviceIdle | Device must be idle |

### 🖆 Example

```kotlin
val constraints =
    Constraints.Builder()
        .setRequiredNetworkType(
            NetworkType.CONNECTED
        )
        .setRequiresCharging(true)
        .build()

val request =
    OneTimeWorkRequestBuilder<UploadWorker>()
        .setConstraints(constraints)
        .build()

WorkManager.getInstance(context)
    .enqueue(request)
```

WorkManager waits until the configured constraints are satisfied before starting eligible work.

If a constraint becomes unsatisfied during execution, WorkManager can stop the worker and retry it later according to its scheduling behavior.

# 🗁 WorkManager Input and Output Data

WorkManager supports small input and output data objects.

This allows a worker to receive configuration values and return results.

### 🖆 Passing input data

```kotlin
val inputData =
    workDataOf(
        "file_id" to "document-001",
        "upload_url" to "https://example.com/upload"
    )

val request =
    OneTimeWorkRequestBuilder<UploadWorker>()
        .setInputData(inputData)
        .build()
```

### 🖆 Reading input data

```kotlin
class UploadWorker(
    context: Context,
    parameters: WorkerParameters
) : Worker(context, parameters) {

    override fun doWork(): Result {

        val fileId =
            inputData.getString("file_id")
                ?: return Result.failure()

        val uploadUrl =
            inputData.getString("upload_url")
                ?: return Result.failure()

        uploadFile(fileId, uploadUrl)

        return Result.success()
    }

    private fun uploadFile(
        fileId: String,
        uploadUrl: String
    ) {
        // Perform upload operation.
    }
}
```

### 🖆 Returning output data

```kotlin
val output = workDataOf(
    "uploaded" to true,
    "file_id" to "document-001"
)

return Result.success(output)
```

WorkManager Data is intended for relatively small serializable values, not large files or complete datasets.

# 🗁 WorkManager Chaining

WorkManager supports dependency relationships between work requests.

A task can execute after another task completes successfully.

### 🖆 Sequential work

```kotlin
val download =
    OneTimeWorkRequestBuilder<DownloadWorker>()
        .build()

val process =
    OneTimeWorkRequestBuilder<ProcessWorker>()
        .build()

val upload =
    OneTimeWorkRequestBuilder<UploadWorker>()
        .build()

WorkManager.getInstance(context)
    .beginWith(download)
    .then(process)
    .then(upload)
    .enqueue()
```

### 🖆 Work chain architecture

```mermaid
flowchart TD
    A[Download Worker] --> B[Process Worker]
    B --> C[Upload Worker]
    C --> D[Workflow Completed]
```

### 🖆 Parallel work

```kotlin
val downloadImages =
    OneTimeWorkRequestBuilder<DownloadImagesWorker>()
        .build()

val downloadDocuments =
    OneTimeWorkRequestBuilder<DownloadDocumentsWorker>()
        .build()

val processFiles =
    OneTimeWorkRequestBuilder<ProcessFilesWorker>()
        .build()

WorkManager.getInstance(context)
    .beginWith(
        listOf(
            downloadImages,
            downloadDocuments
        )
    )
    .then(processFiles)
    .enqueue()
```

### 🖆 Parallel work architecture

```mermaid
flowchart TD
    A[Start Workflow] --> B[Download Images]
    A --> C[Download Documents]
    B --> D[Process Files]
    C --> D
    D --> E[Workflow Completed]
```

# 🗁 WorkManager Unique Work

Unique work prevents multiple instances of a logically identical operation from being scheduled unintentionally.

It is useful for synchronization, uploads, and recurring maintenance tasks.

### 🖆 Example

```kotlin
val request =
    OneTimeWorkRequestBuilder<SyncWorker>()
        .build()

WorkManager.getInstance(context)
    .enqueueUniqueWork(
        "application_sync",
        ExistingWorkPolicy.KEEP,
        request
    )
```

### 🖆 ExistingWorkPolicy options

| Policy | Behavior |
|---|---|
| KEEP | Keep existing unfinished work |
| REPLACE | Replace existing unfinished work |
| APPEND | Add new work after existing work |
| APPEND_OR_REPLACE | Append when possible or create replacement work |

Unique periodic work uses `ExistingPeriodicWorkPolicy`, which has its own supported policy values.

# 🗁 JobScheduler

JobScheduler is an Android platform API for scheduling jobs that execute when specified conditions are satisfied.

It allows the operating system to manage job execution according to system resources and scheduling requirements.

### 🖆 JobScheduler use cases

* Background synchronization.
* Deferred uploads.
* Scheduled data processing.
* Maintenance operations.
* Tasks requiring network availability.

### 🖆 JobScheduler architecture

```mermaid
flowchart TD
    A[Application] --> B[JobInfo]
    B --> C[JobScheduler]
    C --> D[Android System]
    D --> E[Evaluate Constraints]
    E --> F[Execute JobService]
    F --> G[Job Completed]
```

### 🖆 Defining a JobService

```kotlin
class SyncJobService : JobService() {

    override fun onStartJob(params: JobParameters?): Boolean {

        Log.d("JobScheduler", "Job started")

        jobFinished(params, false)

        return false
    }

    override fun onStopJob(params: JobParameters?): Boolean {
        Log.d("JobScheduler", "Job stopped")

        return true
    }
}
```

Register the service in the manifest:

```xml
<service
    android:name=".SyncJobService"
    android:permission="android.permission.BIND_JOB_SERVICE"
    android:exported="true" />
```

### 🖆 Scheduling a job

```kotlin
val component =
    ComponentName(
        context,
        SyncJobService::class.java
    )

val jobInfo =
    JobInfo.Builder(1001, component)
        .setRequiredNetworkType(
            JobInfo.NETWORK_TYPE_ANY
        )
        .setRequiresCharging(true)
        .build()

val scheduler =
    context.getSystemService(
        JobScheduler::class.java
    )

scheduler.schedule(jobInfo)
```

### 🖆 JobScheduler methods

| Method | Purpose |
|---|---|
| `schedule()` | Schedule a job |
| `cancel()` | Cancel a specific job |
| `cancelAll()` | Cancel all jobs owned by the application |
| `getAllPendingJobs()` | Retrieve pending jobs |

WorkManager is generally preferable for ordinary persistent background work because it provides a higher-level API and compatibility behavior across Android versions.

# 🗁 Foreground Services

A Foreground Service performs ongoing work that is noticeable to the user.

Unlike an ordinary background service, a foreground service must provide a user-visible notification.

Common examples include:

* Music playback.
* Active navigation.
* Ongoing communication.
* Fitness tracking.
* User-initiated data transfer.

### 🖆 Foreground Service architecture

```mermaid
flowchart TD
    A[User Starts Operation] --> B[Application Starts Foreground Service]
    B --> C[Service Calls startForeground]
    C --> D[Notification Displayed]
    D --> E[Ongoing User Visible Work]
    E --> F[Operation Completes]
    F --> G[Service Stops]
```

### 🖆 Defining a Foreground Service

```kotlin
class MusicService : Service() {

    override fun onCreate() {
        super.onCreate()

        val notification =
            NotificationCompat.Builder(
                this,
                "music_channel"
            )
                .setContentTitle("Music Playback")
                .setContentText("Playing audio")
                .setSmallIcon(R.drawable.ic_music)
                .build()

        ServiceCompat.startForeground(
            this,
            1001,
            notification,
            ServiceInfo.FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK
        )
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
}
```

The example assumes a compatible AndroidX Core dependency and a notification channel have been configured.

### 🖆 Manifest declaration

```xml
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
```

Foreground service permissions and type-specific requirements depend on the Android version and target SDK.

### 🖆 Foreground Service characteristics

* Represents ongoing user-visible work.
* Requires a notification.
* Must declare appropriate service types.
* Is subject to background-start restrictions.
* Must stop when the foreground operation is finished.
* Is not guaranteed to survive every system condition.

# 🗁 Foreground Service Types

Modern Android requires foreground services to declare the type of work they perform.

### 🖆 Common service types

| Service type | Typical purpose |
|---|---|
| `dataSync` | Data upload and download |
| `mediaPlayback` | Audio and video playback |
| `location` | Location-related operations |
| `camera` | Camera operations |
| `microphone` | Audio recording |
| `connectedDevice` | Interaction with external devices |
| `phoneCall` | Ongoing phone calls |
| `mediaProjection` | Screen or media projection |
| `health` | Health-related foreground operations |
| `remoteMessaging` | Messaging across devices |
| `shortService` | Short-duration critical operations |

Each type has specific permission, eligibility, and execution requirements.

Applications should select only the service types that accurately describe their work.

# 🗁 Foreground Service Start Restrictions

Android restricts when applications can start foreground services from the background.

These restrictions prevent applications from unexpectedly starting ongoing user-visible operations.

### 🖆 Common restrictions

* Background applications cannot freely start foreground services.
* Some foreground service types require additional permissions.
* Some types require runtime permissions.
* Some types have additional time limits.
* Background-start exemptions depend on platform rules and user actions.

### 🖆 Starting a Foreground Service

```kotlin
val intent = Intent(
    context,
    MusicService::class.java
)

ContextCompat.startForegroundService(
    context,
    intent
)
```

When using `startForegroundService()`, the service must promote itself to foreground execution within the platform's required time.

Applications must also satisfy the applicable service-start restrictions before initiating the operation.

# 🗁 AlarmManager

AlarmManager schedules operations to occur at specified times.

It is useful for time-based events that are not necessarily tied to continuous background execution.

Examples include:

* Reminders.
* Scheduled notifications.
* Calendar events.
* Time-sensitive application operations.

### 🖆 AlarmManager architecture

```mermaid
flowchart TD
    A[Application] --> B[AlarmManager]
    B --> C[System Alarm Service]
    C --> D[Scheduled Time Reached]
    D --> E[PendingIntent Delivered]
    E --> F[Broadcast Receiver]
    F --> G[Application Handles Event]
```

### 🖆 Scheduling an alarm

```kotlin
val alarmManager =
    context.getSystemService(
        AlarmManager::class.java
    )

val intent = Intent(
    context,
    ReminderReceiver::class.java
)

val pendingIntent =
    PendingIntent.getBroadcast(
        context,
        1001,
        intent,
        PendingIntent.FLAG_UPDATE_CURRENT or
            PendingIntent.FLAG_IMMUTABLE
    )

alarmManager.set(
    AlarmManager.RTC_WAKEUP,
    System.currentTimeMillis() + 60_000,
    pendingIntent
)
```

### 🖆 Alarm types

| Alarm type | Description |
|---|---|
| `RTC` | Uses wall-clock time without waking the device |
| `RTC_WAKEUP` | Uses wall-clock time and can wake the device |
| `ELAPSED_REALTIME` | Uses elapsed time since boot |
| `ELAPSED_REALTIME_WAKEUP` | Uses elapsed time and can wake the device |

### 🖆 Exact and inexact alarms

An exact alarm is intended to trigger at a specific time.

An inexact alarm allows Android to optimize delivery and combine alarms to reduce battery consumption.

Exact alarms are subject to additional restrictions and access requirements on modern Android versions.

Use inexact alarms whenever precise timing is not essential.

# 🗁 Doze Mode

Doze mode is an Android power-saving feature that reduces background activity when a device is unused and meets the system's idle conditions.

It helps reduce battery consumption when the device is not actively being used.

### 🖆 Doze mode behavior

Depending on the device and Android version, Doze can:

* Defer standard application network access.
* Defer selected jobs.
* Defer selected synchronization operations.
* Restrict standard alarm delivery.
* Provide maintenance windows for eligible deferred work.

### 🖆 Doze mode architecture

```mermaid
flowchart TD
    A[Device Becomes Idle] --> B[Doze Conditions Satisfied]
    B --> C[Doze Mode]
    C --> D[Restrict Background Activity]
    D --> E[Defer Jobs and Network Operations]
    E --> F[Maintenance Window]
    F --> G[Execute Eligible Deferred Work]
    G --> H[Return to Idle]
```

### 🖆 Testing Doze mode

Connect a device using ADB.

Inspect device idle state:

```bash
adb shell dumpsys deviceidle
```

Force the device into idle mode for testing:

```bash
adb shell dumpsys deviceidle force-idle
```

Restore normal behavior:

```bash
adb shell dumpsys deviceidle unforce
```

These commands are intended for development and testing.

# 🗁 App Standby

App Standby is a power-management mechanism that limits background activity for applications that are not actively used.

Android can place applications into different standby states according to usage patterns and system policy.

### 🖆 App Standby characteristics

* Limits unnecessary background execution.
* Can affect scheduled jobs.
* Can affect network activity.
* May influence alarm delivery.
* Helps reduce battery consumption.

### 🖆 Inspecting App Standby buckets

```bash
adb shell am get-standby-bucket com.example.app
```

Set an application standby bucket for testing:

```bash
adb shell am set-standby-bucket com.example.app rare
```

Possible bucket names include:

* Active.
* Working set.
* Frequent.
* Rare.
* Restricted.

The exact behavior and available states depend on the Android version.

# 🗁 Background Execution and Battery Optimization

Android uses battery optimization mechanisms to reduce unnecessary application activity.

Applications should avoid continuous polling, unnecessary wakeups, and unrestricted background processing.

### 🖆 Common battery optimization practices

* Use WorkManager for deferrable tasks.
* Use appropriate alarm types.
* Avoid frequent network polling.
* Use efficient synchronization strategies.
* Batch background operations where possible.
* Avoid unnecessary wake locks.
* Respect Doze and App Standby behavior.

### 🖆 Inspecting battery-related information

```bash
adb shell dumpsys batterystats
```

Reset battery statistics for a controlled test:

```bash
adb shell dumpsys batterystats --reset
```

Battery statistics can help identify excessive wakeups and background resource consumption.

# 🗁 Background Execution Decision Matrix

Choosing the correct execution mechanism is essential for reliable Android applications.

| Requirement | Recommended mechanism |
|---|---|
| Deferrable persistent upload | WorkManager |
| Periodic synchronization | Periodic WorkManager |
| Ongoing music playback | Foreground Service |
| Active navigation | Foreground Service |
| Exact scheduled reminder | AlarmManager with applicable access |
| System-managed scheduled job | JobScheduler |
| Short asynchronous operation | Kotlin Coroutines |
| CPU-intensive in-process computation | Dispatchers.Default |
| Blocking I/O operation | Dispatchers.IO |
| Sequential in-process tasks | Executor or Coroutines |

### 🖆 Choosing an execution mechanism

```mermaid
flowchart TD
    A[Background Task] --> B{Must Be User Visible?}
    B -->|Yes| C[Foreground Service]
    B -->|No| D{Must Execute at Exact Time?}
    D -->|Yes| E[AlarmManager]
    D -->|No| F{Must Persist Across Process Death?}
    F -->|Yes| G[WorkManager or JobScheduler]
    F -->|No| H[Coroutine or Executor]
```

# 🗁 Background Execution Monitoring

Monitoring helps developers identify scheduling problems, failed work, excessive resource consumption, and unexpected process termination.

### 🖆 Useful tools

| Tool | Purpose |
|---|---|
| WorkManager APIs | Inspect scheduled work |
| Android Studio Profiler | Monitor CPU and memory |
| Logcat | Inspect runtime messages |
| ADB | Inspect services and scheduled jobs |
| dumpsys jobscheduler | Inspect scheduled jobs |
| dumpsys alarm | Inspect scheduled alarms |
| dumpsys batterystats | Inspect battery activity |

### 🖆 Inspect scheduled jobs

```bash
adb shell dumpsys jobscheduler
```

### 🖆 Inspect scheduled alarms

```bash
adb shell dumpsys alarm
```

### 🖆 Inspect running services

```bash
adb shell dumpsys activity services
```

### 🖆 Inspect WorkManager execution

```kotlin
val workInfos =
    WorkManager.getInstance(context)
        .getWorkInfosForUniqueWork("application_sync")
```

WorkManager also provides APIs for observing work state through LiveData and Kotlin Flow.

# 🗁 Common Background Execution Problems

### 🖆 Background service stops unexpectedly

**Possible causes:**

* Android background execution restrictions.
* Process termination.
* Service lifecycle implementation problems.
* Device power-management policies.

**Recommended solution:**

* Use WorkManager for deferrable persistent tasks.
* Use foreground services for eligible user-visible operations.
* Handle interruption and retry conditions.
* Avoid assuming that ordinary services remain alive indefinitely.

### 🖆 WorkManager task executes later than expected

**Possible causes:**

* Unsatisfied constraints.
* Doze mode.
* App Standby.
* Battery optimization.
* System scheduling decisions.

**Recommended solution:**

* Inspect configured constraints.
* Check the worker's state.
* Verify network and charging requirements.
* Design tasks to tolerate delayed execution.
* Avoid treating WorkManager as an exact timer.

### 🖆 Foreground Service fails to start

**Possible causes:**

* Missing foreground service permissions.
* Missing service type declaration.
* Background-start restrictions.
* Missing runtime permissions.
* Incorrect notification configuration.

**Recommended solution:**

* Declare the correct service type.
* Add applicable manifest permissions.
* Verify runtime permission requirements.
* Start the service only when permitted.
* Promote the service to foreground execution promptly.

### 🖆 Background network requests fail

**Possible causes:**

* Doze mode.
* Network restrictions.
* Process termination.
* Connectivity changes.
* Expired authentication credentials.

**Recommended solution:**

* Use WorkManager for deferrable network operations.
* Check network constraints.
* Implement retry policies.
* Handle authentication renewal.
* Make network operations idempotent where possible.

### 🖆 Scheduled task executes more than once

**Possible causes:**

* Duplicate scheduling.
* Retry behavior.
* Application restart.
* Work replacement policies.
* Network request repetition.

**Recommended solution:**

* Use unique work where appropriate.
* Design operations to be idempotent.
* Track operation identifiers.
* Handle duplicate requests safely.

# 🗁 Background Execution Best Practices

* Select execution APIs according to the actual task requirements.
* Use WorkManager for deferrable persistent work.
* Use Foreground Services for eligible ongoing user-visible operations.
* Use AlarmManager for time-based events.
* Use JobScheduler when direct platform-level job scheduling is required.
* Avoid long-running work on the main thread.
* Do not assume coroutines or executors survive process termination.
* Respect Doze mode and App Standby.
* Implement retry and failure handling.
* Use unique work to avoid unnecessary duplicate scheduling.
* Design background operations to be idempotent.
* Monitor battery and memory consumption.
* Test execution behavior under background restrictions.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Background Worker

1. Add the WorkManager dependency.
2. Create a Worker class.
3. Implement a simple background operation.
4. Schedule a OneTimeWorkRequest.
5. Observe its execution state.
6. Verify the result.

### 🖆 Exercise: Add WorkManager Constraints

1. Create a Worker for file uploading.
2. Add a network connectivity constraint.
3. Add a charging constraint.
4. Schedule the work.
5. Disconnect the network.
6. Observe the worker's behavior.
7. Restore connectivity and inspect execution.

### 🖆 Exercise: Implement Periodic Synchronization

1. Create a synchronization Worker.
2. Schedule periodic work.
3. Use a unique periodic work name.
4. Observe scheduling state.
5. Test the minimum repeat interval.
6. Inspect execution logs.

### 🖆 Exercise: Create a Foreground Service

1. Create a Service class.
2. Declare its foreground service type.
3. Add the applicable permissions.
4. Create a notification channel.
5. Start the service from an eligible user action.
6. Promote it using `startForeground()`.
7. Stop the service when the operation completes.

### 🖆 Exercise: Schedule an Alarm

1. Create a BroadcastReceiver.
2. Create a PendingIntent.
3. Schedule an alarm.
4. Observe the receiver execution.
5. Test exact and inexact alarm behavior.
6. Inspect scheduled alarms using ADB.

### 🖆 Exercise: Test Doze Mode

1. Connect an Android device.
2. Schedule a background task.
3. Inspect device idle state.
4. Force Doze mode.
5. Observe task execution behavior.
6. Restore normal device state.
7. Document the results.

### 🖆 Exercise: Compare Background Execution Mechanisms

1. Implement a task using a coroutine.
2. Implement the same task using WorkManager.
3. Implement an eligible foreground service.
4. Compare execution behavior.
5. Test process termination.
6. Evaluate persistence, scheduling, and user visibility.

# 🗁 Key Takeaways

* Android restricts background execution to protect system resources.
* Main-thread operations should remain lightweight.
* Coroutines and Executors provide in-process concurrency.
* WorkManager handles deferrable persistent background tasks.
* JobScheduler provides platform-level job scheduling.
* Foreground Services support eligible ongoing user-visible operations.
* AlarmManager schedules time-based events.
* Doze mode and App Standby limit selected background activity.
* Battery optimization influences background execution.
* Background tasks should support retries and interruption.
* Persistent background work should not depend on the lifetime of the application process.

# 🗁 Knowledge Check

1. What is Android background execution?
2. Why does Android restrict background services?
3. What is the difference between a background thread and background execution?
4. Why should long-running operations not execute on the main thread?
5. What is WorkManager?
6. What is the difference between OneTimeWorkRequest and PeriodicWorkRequest?
7. What are WorkManager constraints?
8. What is unique work?
9. What is JobScheduler?
10. What is a Foreground Service?
11. Why does a Foreground Service require a notification?
12. What are Foreground Service types?
13. What is AlarmManager?
14. What is the difference between exact and inexact alarms?
15. What is Doze mode?
16. What is App Standby?
17. Why might a scheduled background task execute later than expected?
18. Why should background operations be idempotent?
19. Which API is appropriate for persistent deferrable work?
20. Which API is appropriate for ongoing user-visible work?

**You are ready to move on when:** you can distinguish in-process concurrency from system-managed background execution, select the correct Android scheduling mechanism, implement WorkManager and Foreground Services, and diagnose background execution restrictions using ADB.
