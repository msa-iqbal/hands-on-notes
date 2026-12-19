# iOS Background Tasks

iOS background tasks allow applications to perform specific operations when they are not actively being used by the user.

Unlike desktop operating systems, iOS tightly controls background execution to optimize battery life, memory usage, and system performance.

Applications cannot assume that background execution will continue indefinitely. Instead, they must use system-supported background execution APIs according to the requirements of each task.

# 🗁 Background Execution Overview

Background execution allows an application to perform work outside its normal foreground lifecycle.

Common use cases include:

* Refreshing application content.
* Uploading files.
* Downloading resources.
* Processing queued operations.
* Completing selected user-initiated tasks.
* Maintaining eligible real-time communication activities.
* Scheduling maintenance operations.

### 🖆 Foreground vs Background Execution

| Feature | Foreground Execution | Background Execution |
|---|---|---|
| User interaction | Available | Generally unavailable |
| Execution time | While application is active | System-controlled |
| Resource availability | Normal application limits | More restricted |
| Scheduling | Application-controlled | Often system-controlled |
| Battery impact | Expected during usage | Carefully managed |
| Execution guarantee | While active and permitted | Depends on system policy |

### 🖆 Background Execution Architecture

```mermaid
flowchart TD
    A["iOS Application"]
    B["Background Work Requirement"]
    C["Select Background API"]
    D["Register or Request Task"]
    E["iOS Background Scheduler"]
    F["System Grants Execution"]
    G["Application Performs Work"]
    H["Application Completes Task"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

The system determines when many background tasks can execute. Scheduling requests do not guarantee an exact execution time.

# 🗁 Background Execution Mechanisms

iOS provides different mechanisms for different background workloads.

### 🖆 BackgroundTasks Framework

The BackgroundTasks framework provides APIs for scheduling deferred processing and application refresh operations.

Important task types include:

| Task Type | Purpose |
|---|---|
| `BGAppRefreshTask` | Short application content refresh |
| `BGProcessingTask` | Longer deferred processing |
| `BGContinuedProcessingTask` | Eligible user-initiated processing that continues after leaving the foreground |

The availability and behavior of individual task types depend on the iOS version and application configuration.

### 🖆 Background URLSession

`URLSession` supports background transfers that can continue outside normal foreground execution.

It is useful for:

* Large file downloads.
* Large file uploads.
* Transfers that should survive application suspension.
* Transfers that can be managed by the system independently of the foreground interface.

### 🖆 Background Modes

Background modes enable specific categories of background execution when an application genuinely requires them.

Examples include:

* Audio playback.
* Location updates.
* Bluetooth communication.
* VoIP-related functionality.
* External accessory communication.

Background modes are not general-purpose mechanisms for keeping an application continuously running.

### 🖆 Push Notifications

Remote notifications can inform an application about new information.

Silent notifications may provide an opportunity for background content updates, subject to system scheduling and delivery conditions.

They do not guarantee immediate application execution.

# 🗁 BackgroundTasks Framework

The BackgroundTasks framework provides a system-managed mechanism for scheduling background work.

It is imported using:

```swift
import BackgroundTasks
```

### 🖆 Main Framework Components

| Component | Responsibility |
|---|---|
| `BGTaskScheduler` | Registers and submits background tasks |
| `BGTask` | Represents a scheduled background task |
| `BGAppRefreshTask` | Represents a refresh task |
| `BGProcessingTask` | Represents a processing task |
| `BGContinuedProcessingTask` | Represents eligible continued processing |

### 🖆 Background Task Lifecycle

```mermaid
sequenceDiagram
    participant App as Application
    participant Scheduler as BGTaskScheduler
    participant System as iOS
    participant Handler as Task Handler

    App->>Scheduler: Register task identifier
    App->>Scheduler: Submit task request
    Scheduler->>System: Schedule request
    System->>App: Grant execution opportunity
    App->>Handler: Execute task
    Handler->>App: Complete operation
    App->>System: Report completion
```

The system may defer or decline scheduling requests based on resource availability, user behavior, application configuration, and other conditions.

# 🗁 BGAppRefreshTask

`BGAppRefreshTask` is designed for short operations that refresh application content.

Typical examples include:

* Fetching updated account information.
* Refreshing a dashboard.
* Synchronizing lightweight metadata.
* Updating cached content.
* Checking for new application data.

### 🖆 Configure Background Refresh

First, configure the permitted task identifier in the application configuration.

For example:

```text
BGTaskSchedulerPermittedIdentifiers
    com.example.myapp.refresh
```

The permitted identifier must match the identifier used by the application.

Depending on the Xcode project configuration, this entry can be added through the appropriate Info.plist configuration.

### 🖆 Register a Refresh Task

Register the task handler during application initialization.

```swift
import UIKit
import BackgroundTasks

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions:
            [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {

        BGTaskScheduler.shared.register(
            forTaskWithIdentifier: "com.example.myapp.refresh",
            using: nil
        ) { task in

            guard let refreshTask = task as? BGAppRefreshTask else {
                task.setTaskCompleted(success: false)
                return
            }

            self.handleAppRefresh(task: refreshTask)
        }

        return true
    }

    private func handleAppRefresh(task: BGAppRefreshTask) {
        // Perform a short refresh operation.
        task.setTaskCompleted(success: true)
    }
}
```

Registration must occur before the application finishes launching.

### 🖆 Schedule a Refresh Task

```swift
import BackgroundTasks

func scheduleAppRefresh() {
    let request = BGAppRefreshTaskRequest(
        identifier: "com.example.myapp.refresh"
    )

    request.earliestBeginDate = Date(
        timeIntervalSinceNow: 15 * 60
    )

    do {
        try BGTaskScheduler.shared.submit(request)
    } catch {
        print("Unable to schedule refresh: \(error)")
    }
}
```

`earliestBeginDate` specifies the earliest requested execution time. It does not specify an exact execution time.

### 🖆 Refresh Task Best Practices

* Keep refresh operations short.
* Fetch only necessary information.
* Update local caches efficiently.
* Handle network failures.
* Persist results before completing the task.
* Schedule another refresh when appropriate.

# 🗁 BGProcessingTask

`BGProcessingTask` supports deferred processing operations that may require more resources or execution time than a normal refresh task.

Typical use cases include:

* Database maintenance.
* Large data processing.
* Cache cleanup.
* Local data indexing.
* Preparing application resources.
* Deferred synchronization.

### 🖆 Processing Task Configuration

A processing task request can specify resource requirements.

| Property | Purpose |
|---|---|
| `earliestBeginDate` | Earliest requested execution time |
| `requiresNetworkConnectivity` | Requests network availability |
| `requiresExternalPower` | Requests external power availability |

These properties describe scheduling requirements, not guarantees.

### 🖆 Schedule a Processing Task

```swift
import BackgroundTasks

func scheduleProcessingTask() {
    let request = BGProcessingTaskRequest(
        identifier: "com.example.myapp.processing"
    )

    request.requiresNetworkConnectivity = true
    request.requiresExternalPower = true

    do {
        try BGTaskScheduler.shared.submit(request)
    } catch {
        print("Processing task scheduling failed: \(error)")
    }
}
```

### 🖆 Register a Processing Task

```swift
import BackgroundTasks

func registerProcessingTask() {
    BGTaskScheduler.shared.register(
        forTaskWithIdentifier: "com.example.myapp.processing",
        using: nil
    ) { task in

        guard let processingTask = task as? BGProcessingTask else {
            task.setTaskCompleted(success: false)
            return
        }

        self.handleProcessingTask(task: processingTask)
    }
}
```

### 🖆 Processing Task Execution

A processing task should:

1. Validate its execution conditions.
2. Start the required operation.
3. Monitor cancellation.
4. Persist completed work.
5. Report the final result.

```swift
func handleProcessingTask(task: BGProcessingTask) {
    let operation = Operation()

    task.expirationHandler = {
        operation.cancel()
    }

    let queue = OperationQueue()
    queue.addOperation(operation)

    operation.completionBlock = {
        let succeeded = !operation.isCancelled

        task.setTaskCompleted(success: succeeded)
    }
}
```

This illustrates cancellation and completion handling. Production code should also account for operation failures and ensure that completion is reported exactly once.

# 🗁 BGContinuedProcessingTask

`BGContinuedProcessingTask` supports eligible user-initiated work that should continue after the user leaves the application.

Possible use cases include:

* Processing a user-selected collection of files.
* Exporting a document.
* Preparing a large user-requested operation.
* Other supported long-running tasks initiated by an explicit user action.

This API is subject to platform availability, supported task configuration, and system resource policies.

### 🖆 Important Characteristics

* The operation begins from an appropriate user-initiated workflow.
* The application requests continued processing.
* The system manages execution opportunities.
* The task should report progress where appropriate.
* Cancellation must be handled correctly.

Do not use this mechanism as a general-purpose way to keep an application alive.

# 🗁 Background URLSession

Background URLSession allows the system to manage network transfers outside normal foreground application execution.

It is particularly useful for large uploads and downloads.

### 🖆 Background Session Configuration

A background session uses a persistent identifier.

```swift
import Foundation

let configuration = URLSessionConfiguration.background(
    withIdentifier: "com.example.myapp.background-transfer"
)

configuration.sessionSendsLaunchEvents = true

let session = URLSession(
    configuration: configuration,
    delegate: nil,
    delegateQueue: nil
)
```

For production background transfer workflows, use a session delegate to receive completion and transfer events.

### 🖆 Download a File

```swift
import Foundation

let configuration = URLSessionConfiguration.background(
    withIdentifier: "com.example.myapp.download"
)

let session = URLSession(
    configuration: configuration,
    delegate: nil,
    delegateQueue: nil
)

let url = URL(
    string: "https://example.com/file.zip"
)!

let task = session.downloadTask(with: url)
task.resume()
```

The downloaded file must be moved from its temporary location into an appropriate persistent application directory when the download completion callback is received.

### 🖆 Upload a File

```swift
import Foundation

let configuration = URLSessionConfiguration.background(
    withIdentifier: "com.example.myapp.upload"
)

let session = URLSession(
    configuration: configuration,
    delegate: nil,
    delegateQueue: nil
)

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("upload.zip")

let request = URL(
    string: "https://example.com/upload"
)!

let task = session.uploadTask(
    with: URLRequest(url: request),
    fromFile: fileURL
)

task.resume()
```

Background uploads from files are generally more suitable for transfers that must be managed independently of the application's foreground execution.

### 🖆 Background Session Restoration

When a background transfer generates events while the application is not running, iOS can relaunch the application to deliver those events.

The application must recreate the session using the same identifier and implement the appropriate delegate callbacks.

A simplified UIKit callback is:

```swift
func application(
    _ application: UIApplication,
    handleEventsForBackgroundURLSession identifier: String,
    completionHandler: @escaping () -> Void
) {
    // Recreate the matching background URLSession.
    // Store the completion handler until all events are processed.
}
```

The completion handler should be called after the session delegate reports that all background events have been delivered.

# 🗁 Background Modes

Background modes enable specific categories of supported background activity.

They are configured through the application's Signing & Capabilities settings.

### 🖆 Common Background Modes

| Background Mode | Typical Use |
|---|---|
| Audio | Continuous audio playback |
| Location updates | Eligible location tracking |
| Voice over IP | Supported real-time communication workflows |
| External accessory communication | Supported accessory interaction |
| Bluetooth LE accessories | Eligible Bluetooth communication |
| Background fetch | Legacy background content fetching |
| Remote notifications | Processing eligible remote notifications |
| Background processing | Supported deferred processing |

The exact modes available depend on the platform and SDK.

### 🖆 Background Mode Configuration

The configuration is represented by the `UIBackgroundModes` information property-list key.

For example:

```xml
<key>UIBackgroundModes</key>
<array>
    <string>audio</string>
    <string>location</string>
</array>
```

Only declare modes that correspond to genuine application functionality.

# 🗁 Background Location Updates

Location-based applications may need to receive location updates while not in the foreground.

Core Location provides APIs for eligible location monitoring.

### 🖆 Core Location Configuration

```swift
import CoreLocation

final class LocationManager: NSObject, CLLocationManagerDelegate {

    private let manager = CLLocationManager()

    override init() {
        super.init()

        manager.delegate = self
        manager.requestAlwaysAuthorization()
    }

    func startTracking() {
        manager.startUpdatingLocation()
    }

    func locationManager(
        _ manager: CLLocationManager,
        didUpdateLocations locations: [CLLocation]
    ) {
        guard let location = locations.last else {
            return
        }

        print(location.coordinate)
    }
}
```

Background location behavior depends on authorization, capability configuration, location services, and the selected Core Location API.

### 🖆 Location Best Practices

* Request only the authorization level required.
* Explain why location access is necessary.
* Use suitable location accuracy.
* Stop updates when no longer needed.
* Avoid unnecessary continuous tracking.
* Handle authorization changes.
* Respect user privacy.

# 🗁 Background Audio

Applications that provide continuous audio playback can use the audio background mode when their functionality qualifies.

Typical examples include:

* Music players.
* Podcast applications.
* Audiobook applications.
* Audio streaming services.

### 🖆 Audio Session Configuration

```swift
import AVFoundation

func configureAudioSession() throws {
    let session = AVAudioSession.sharedInstance()

    try session.setCategory(
        .playback,
        mode: .default
    )

    try session.setActive(true)
}
```

The application must also configure the appropriate background capability and implement audio interruption handling.

### 🖆 Audio Interruption Handling

Audio interruptions can occur because of phone calls, alarms, or other system events.

Applications should respond to interruption notifications and restore playback appropriately when permitted.

# 🗁 Remote Notifications and Background Updates

Remote notifications allow a server to notify an application about new information.

A silent push notification can provide an opportunity for the application to perform a background update.

### 🖆 Remote Notification Flow

```mermaid
sequenceDiagram
    participant Server as Application Server
    participant APNs as Apple Push Notification Service
    participant iOS as iOS
    participant App as Application

    Server->>APNs: Send remote notification
    APNs->>iOS: Deliver notification
    iOS->>App: Background execution opportunity
    App->>Server: Fetch updated information
    Server-->>App: Return application data
    App->>App: Update local storage
```

Silent notifications generally use the `content-available` field.

Example payload:

```json
{
  "aps": {
    "content-available": 1
  },
  "event": "content_updated"
}
```

### 🖆 Background Notification Handler

UIKit provides a remote-notification background callback:

```swift
func application(
    _ application: UIApplication,
    didReceiveRemoteNotification userInfo: [AnyHashable: Any],
    fetchCompletionHandler completionHandler:
        @escaping (UIBackgroundFetchResult) -> Void
) {
    refreshContent { result in
        completionHandler(result)
    }
}
```

Possible results include:

* `.newData`
* `.noData`
* `.failed`

Background notification delivery and execution are controlled by iOS and are not guaranteed.

# 🗁 Task Expiration and Cancellation

Background tasks may be interrupted when the system needs resources or when the permitted execution period ends.

Applications must handle expiration and cancellation safely.

### 🖆 Expiration Handler

A background task can provide an expiration handler.

```swift
task.expirationHandler = {
    // Stop work that cannot continue.
    // Persist any completed progress.
}
```

### 🖆 Cancellation Responsibilities

When work is cancelled:

* Stop unnecessary operations.
* Preserve completed results.
* Release resources.
* Avoid leaving inconsistent data.
* Report task completion correctly.

### 🖆 Task Completion

A `BGTask` must report completion using:

```swift
task.setTaskCompleted(success: true)
```

Use `false` when the operation fails or cannot complete successfully.

For asynchronous operations, report completion only after the work has actually finished or been safely cancelled.

# 🗁 Background Task Debugging

Background execution can be difficult to test because scheduling is controlled by iOS.

Xcode provides debugging features for testing certain background task workflows.

### 🖆 Xcode Debugging

Useful techniques include:

* Inspect background task registration.
* Verify task identifiers.
* Check permitted identifiers.
* Inspect application logs.
* Test expiration handling.
* Verify task completion.
* Test network failures.
* Verify persistence after execution.

### 🖆 Testing BackgroundTasks

During development, supported Xcode debugging commands can simulate background task launches and expiration.

Example LLDB commands for a running application:

```text
e -l objc -- (void)[[BGTaskScheduler sharedScheduler] _simulateLaunchForTaskWithIdentifier:@"com.example.myapp.refresh"]
```

```text
e -l objc -- (void)[[BGTaskScheduler sharedScheduler] _simulateExpirationForTaskWithIdentifier:@"com.example.myapp.refresh"]
```

These are private debugging selectors intended for development testing, not production application code.

### 🖆 Common Problems

| Problem | Possible Cause |
|---|---|
| Task never executes | System scheduling decision or incorrect configuration |
| Registration fails | Duplicate or invalid task identifier |
| Submission fails | Invalid request or scheduling restrictions |
| Task expires | Operation takes too long |
| Download does not resume correctly | Session identifier or delegate restoration issue |
| Background update is delayed | System scheduling or notification delivery conditions |
| Data is missing after termination | State was not persisted |

# 🗁 Background Execution Best Practices

### 🖆 Scheduling

* Select the background API that matches the workload.
* Register task identifiers during application initialization.
* Submit requests only when necessary.
* Treat execution times as system-controlled.
* Handle scheduling failures.

### 🖆 Performance

* Minimize background resource consumption.
* Avoid unnecessary network requests.
* Use efficient batch processing.
* Release resources after completion.
* Stop work when the task expires.

### 🖆 Reliability

* Make operations safe to retry.
* Persist progress when appropriate.
* Handle network interruptions.
* Avoid duplicate processing.
* Report task completion correctly.
* Test process termination and relaunch scenarios.

### 🖆 Security and Privacy

* Protect transferred data using appropriate transport security.
* Store credentials in Keychain.
* Validate remote data.
* Request only necessary permissions.
* Avoid exposing sensitive information in logs.

# 🗁 Practical Exercises

### 🖆 Exercise: Schedule an App Refresh

Create a refresh task that retrieves updated dashboard information.

Implement:

* Task registration.
* Refresh scheduling.
* Network request.
* Local cache update.
* Completion reporting.

### 🖆 Exercise: Implement Background Processing

Create a processing task that performs database maintenance.

Test:

* Task registration.
* Network and power requirements.
* Execution.
* Expiration handling.
* Completion reporting.

### 🖆 Exercise: Background File Download

Create a background URLSession that downloads a large file.

Implement:

* Background session configuration.
* Download task.
* Delegate callbacks.
* File persistence.
* Background event restoration.

### 🖆 Exercise: Background Location

Create a location-based application that uses Core Location.

Implement:

* Location authorization.
* Location updates.
* Appropriate background configuration.
* Resource management.
* Authorization-change handling.

### 🖆 Exercise: Background Notification

Configure remote notifications and implement a silent notification handler.

Test:

* Notification delivery.
* Background execution opportunity.
* Content retrieval.
* Local data updates.
* Failure handling.

# 🗁 Summary

iOS background execution allows applications to perform eligible work outside normal foreground usage.

Important concepts include:

* BackgroundTasks framework.
* `BGAppRefreshTask`.
* `BGProcessingTask`.
* `BGContinuedProcessingTask`.
* Background URLSession.
* Background modes.
* Background location updates.
* Background audio.
* Remote notifications.
* Task expiration and cancellation.
* Background execution debugging.

Reliable background execution requires selecting the correct API, respecting system scheduling, managing task expiration, and persisting important application data.

# 🗁 Further Learning

* Background Tasks: <https://developer.apple.com/documentation/backgroundtasks>
* BGTaskScheduler: <https://developer.apple.com/documentation/backgroundtasks/bgtaskscheduler>
* BGAppRefreshTask: <https://developer.apple.com/documentation/backgroundtasks/bgapprefreshtask>
* BGProcessingTask: <https://developer.apple.com/documentation/backgroundtasks/bgprocessingtask>
* URLSession Background Transfers: <https://developer.apple.com/documentation/foundation/urlsessionconfiguration>
* Background Execution: <https://developer.apple.com/documentation/uikit/extending-your-app-s-background-execution-time>
* Core Location: <https://developer.apple.com/documentation/corelocation>
* User Notifications: <https://developer.apple.com/documentation/usernotifications>
