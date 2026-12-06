# iOS Background Work

Background work allows iOS applications to perform certain operations when they are not actively displayed on the screen.

It is useful for:

* Downloading and uploading files.
* Refreshing application data.
* Processing large datasets.
* Synchronizing local and remote data.
* Scheduling notifications.
* Completing important ongoing tasks.
* Processing media.
* Maintaining selected background services.

iOS strictly manages background execution to optimize battery life, memory usage, and system performance.

Applications cannot assume that they will continue executing indefinitely after entering the background.

# 🗁 Background Execution Fundamentals

### 🖆 Application Lifecycle States

An iOS application generally operates in several execution states.

| State | Description |
|---|---|
| Not Running | Application is not executing |
| Inactive | Application is running but not receiving events |
| Active | Application is in the foreground and interacting with the user |
| Background | Application executes limited background work |
| Suspended | Application remains in memory but does not execute code |

### 🖆 Application State Transition

```mermaid id="b3tq6z"
stateDiagram-v2
    [*] --> NotRunning
    NotRunning --> Inactive: Launch
    Inactive --> Active: Become Active
    Active --> Inactive: Interruption
    Inactive --> Background: Enter Background
    Background --> Suspended: System Suspends
    Suspended --> Background: System Resumes
    Background --> Active: Return to Foreground
    Active --> NotRunning: Termination
    Suspended --> NotRunning: System Terminates
```

The operating system determines when an application can execute background tasks.

# 🗁 Background Execution Approaches

iOS provides different mechanisms for background operations.

### 🖆 Available Background Technologies

| Technology | Purpose |
|---|---|
| BackgroundTasks | Scheduled background processing |
| BGAppRefreshTask | Periodic application refresh |
| BGProcessingTask | Deferred processing tasks |
| URLSession Background Configuration | Background file transfers |
| beginBackgroundTask | Short continuation of important work |
| Push Notifications | Server-triggered application updates |
| Background Audio | Continuous audio playback |
| Core Location | Approved location-related background execution |
| Background Assets | Managed downloading of large assets |
| ActivityKit | Live Activities and their updates |

Each mechanism has specific eligibility requirements and execution limitations.

### 🖆 Background Work Architecture

```mermaid id="n8e1tx"
flowchart TD
    A["iOS Application"] --> B{"Background Requirement"}
    B -->|"Refresh Data"| C["BGAppRefreshTask"]
    B -->|"Process Data"| D["BGProcessingTask"]
    B -->|"Transfer Files"| E["Background URLSession"]
    B -->|"Finish Short Operation"| F["beginBackgroundTask"]
    B -->|"Receive Server Event"| G["Push Notification"]
    B -->|"Continuous Audio"| H["Background Audio Mode"]
    C --> I["System Managed Execution"]
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I
```

# 🗁 BackgroundTasks Framework

The BackgroundTasks framework allows applications to schedule work that iOS may execute when system conditions are appropriate.

It supports:

* Application refresh.
* Deferred processing.
* Maintenance operations.
* Database cleanup.
* Content synchronization.

### 🖆 Import BackgroundTasks

```swift
import BackgroundTasks
```

### 🖆 Background Task Types

| Task Type | Purpose |
|---|---|
| BGAppRefreshTask | Refresh application content |
| BGProcessingTask | Perform longer processing operations |
| BGContinuedProcessingTask | Continue supported user-initiated processing while the app transitions to the background |

`BGContinuedProcessingTask` is available on supported newer iOS versions. Its availability and scheduling requirements differ from ordinary refresh and processing tasks.

# 🗁 BGAppRefreshTask

`BGAppRefreshTask` is designed for relatively short background refresh operations.

Common use cases include:

* Refreshing news feeds.
* Updating dashboard information.
* Synchronizing lightweight application data.
* Fetching recent content.

The system determines when the task should execute.

### 🖆 Configure Background Capabilities

In Xcode:

1. Select the application target.
2. Open Signing & Capabilities.
3. Add Background Modes if required by the feature.
4. Configure the appropriate background capabilities.
5. Add the permitted task identifier to Info.plist.

Add the following Info.plist key:

```text
BGTaskSchedulerPermittedIdentifiers
```

Example value:

```text
com.example.app.refresh
```

The identifier must match the identifier used when registering and scheduling the task.

### 🖆 Register a Background Refresh Task

Register background task handlers during application initialization, before the application finishes launching.

```swift
import BackgroundTasks

func registerBackgroundTasks() {

    BGTaskScheduler.shared.register(
        forTaskWithIdentifier: "com.example.app.refresh",
        using: nil
    ) { task in

        guard let refreshTask = task as? BGAppRefreshTask else {
            task.setTaskCompleted(success: false)
            return
        }

        handleAppRefresh(task: refreshTask)
    }
}
```

### 🖆 Handle the Refresh Task

```swift
import BackgroundTasks

func handleAppRefresh(
    task: BGAppRefreshTask
) {

    scheduleAppRefresh()

    let operation = Task {

        do {

            try await refreshApplicationData()

            task.setTaskCompleted(
                success: true
            )

        } catch {

            task.setTaskCompleted(
                success: false
            )
        }
    }

    task.expirationHandler = {
        operation.cancel()
    }
}
```

The task should report completion promptly and respond to expiration.

### 🖆 Schedule a Refresh Task

```swift
import BackgroundTasks

func scheduleAppRefresh() {

    let request = BGAppRefreshTaskRequest(
        identifier: "com.example.app.refresh"
    )

    request.earliestBeginDate = Date(
        timeIntervalSinceNow: 30 * 60
    )

    do {

        try BGTaskScheduler.shared.submit(
            request
        )

        print("Refresh scheduled")

    } catch {

        print("Scheduling failed:", error)
    }
}
```

`earliestBeginDate` specifies the earliest requested execution time, not a guaranteed execution time.

# 🗁 BGProcessingTask

`BGProcessingTask` is designed for deferred background operations that may require more processing time or system resources.

Common use cases include:

* Database maintenance.
* Data processing.
* Large synchronization operations.
* Local file processing.
* Application cleanup.

### 🖆 Register a Processing Task

```swift
import BackgroundTasks

func registerProcessingTask() {

    BGTaskScheduler.shared.register(
        forTaskWithIdentifier: "com.example.app.processing",
        using: nil
    ) { task in

        guard let processingTask = task as? BGProcessingTask else {
            task.setTaskCompleted(success: false)
            return
        }

        handleProcessingTask(
            task: processingTask
        )
    }
}
```

### 🖆 Schedule a Processing Task

```swift
import BackgroundTasks

func scheduleProcessingTask() {

    let request = BGProcessingTaskRequest(
        identifier: "com.example.app.processing"
    )

    request.requiresNetworkConnectivity = true
    request.requiresExternalPower = false

    request.earliestBeginDate = Date(
        timeIntervalSinceNow: 60 * 60
    )

    do {

        try BGTaskScheduler.shared.submit(
            request
        )

        print("Processing task scheduled")

    } catch {

        print("Scheduling failed:", error)
    }
}
```

### 🖆 Handle a Processing Task

```swift
import BackgroundTasks

func handleProcessingTask(
    task: BGProcessingTask
) {

    scheduleProcessingTask()

    let operation = Task {

        do {

            try await performDatabaseMaintenance()

            task.setTaskCompleted(
                success: true
            )

        } catch {

            task.setTaskCompleted(
                success: false
            )
        }
    }

    task.expirationHandler = {
        operation.cancel()
    }
}
```

Processing tasks should be designed to handle interruptions and resume safely when scheduled again.

# 🗁 Application Lifecycle Integration

Background task registration and scheduling can be integrated into the application's lifecycle.

### 🖆 SwiftUI App Integration

```swift
import SwiftUI
import BackgroundTasks

@main
struct MyApplication: App {

    init() {

        registerBackgroundTasks()
    }

    var body: some Scene {

        WindowGroup {

            ContentView()
                .onAppear {

                    scheduleAppRefresh()
                }
        }
    }
}
```

Register handlers during initialization and schedule work at appropriate application lifecycle points.

Avoid repeatedly submitting duplicate requests every time a view appears.

# 🗁 Short Background Tasks

Sometimes an application needs a short period of background execution to complete an operation already in progress.

`UIApplication.beginBackgroundTask` provides a limited execution extension.

Common use cases include:

* Finishing a file save.
* Completing a small upload preparation operation.
* Saving important application state.
* Finishing a short database transaction.

### 🖆 Begin a Background Task

```swift
import UIKit

func performImportantWork() {

    var backgroundTaskID: UIBackgroundTaskIdentifier =
        .invalid

    backgroundTaskID = UIApplication.shared
        .beginBackgroundTask(
            withName: "SaveImportantData"
        ) {

            UIApplication.shared.endBackgroundTask(
                backgroundTaskID
            )

            backgroundTaskID = .invalid
        }

    Task {

        defer {

            if backgroundTaskID != .invalid {

                UIApplication.shared.endBackgroundTask(
                    backgroundTaskID
                )

                backgroundTaskID = .invalid
            }
        }

        await saveImportantData()
    }
}
```

The expiration handler should stop or safely finalize the work.

Always call `endBackgroundTask` when the operation finishes.

This API does not provide unlimited background execution.

# 🗁 Background URLSession

Background URLSession allows supported file uploads and downloads to continue when an application is suspended or terminated by the system.

It is especially useful for:

* Large file downloads.
* Video downloads.
* Document uploads.
* Media synchronization.
* Long-running transfers.

### 🖆 Create Background URLSession

```swift
import Foundation

final class BackgroundTransferManager: NSObject {

    static let shared = BackgroundTransferManager()

    private let sessionIdentifier =
        "com.example.app.background-transfer"

    lazy var session: URLSession = {

        let configuration =
            URLSessionConfiguration.background(
                withIdentifier: sessionIdentifier
            )

        configuration.sessionSendsLaunchEvents = true

        configuration.isDiscretionary = false

        return URLSession(
            configuration: configuration,
            delegate: self,
            delegateQueue: nil
        )
    }()
}
```

### 🖆 Download a File

```swift
import Foundation

extension BackgroundTransferManager {

    func download(
        from url: URL
    ) {

        let task = session.downloadTask(
            with: url
        )

        task.resume()
    }
}
```

### 🖆 Handle Download Completion

```swift
import Foundation

extension BackgroundTransferManager:
    URLSessionDownloadDelegate {

    func urlSession(
        _ session: URLSession,
        downloadTask: URLSessionDownloadTask,
        didFinishDownloadingTo location: URL
    ) {

        let fileManager = FileManager.default

        let documentsURL = fileManager.urls(
            for: .documentDirectory,
            in: .userDomainMask
        )[0]

        let destinationURL = documentsURL
            .appendingPathComponent(
                downloadTask.originalRequest?
                    .url?.lastPathComponent ?? "download"
            )

        do {

            if fileManager.fileExists(
                atPath: destinationURL.path
            ) {

                try fileManager.removeItem(
                    at: destinationURL
                )
            }

            try fileManager.moveItem(
                at: location,
                to: destinationURL
            )

            print("Download saved")

        } catch {

            print("File saving failed:", error)
        }
    }
}
```

The temporary download location is only valid during the delegate callback. Move the file to a persistent location before returning.

### 🖆 Handle Transfer Completion

```swift
extension BackgroundTransferManager {

    func urlSession(
        _ session: URLSession,
        task: URLSessionTask,
        didCompleteWithError error: Error?
    ) {

        if let error = error {

            print("Transfer failed:", error)

        } else {

            print("Transfer completed")
        }
    }
}
```

### 🖆 Handle Background Session Events

When iOS relaunches an application to deliver background session events, reconnect to the session using the same identifier.

In a UIKit application delegate:

```swift
import UIKit

class AppDelegate: NSObject, UIApplicationDelegate {

    var backgroundSessionCompletionHandler: (() -> Void)?

    func application(
        _ application: UIApplication,
        handleEventsForBackgroundURLSession identifier: String,
        completionHandler: @escaping () -> Void
    ) {

        backgroundSessionCompletionHandler = completionHandler

        _ = BackgroundTransferManager.shared.session
    }
}
```

Call the saved completion handler after URLSession finishes delivering background events.

```swift
extension BackgroundTransferManager {

    func urlSessionDidFinishEvents(
        forBackgroundURLSession session: URLSession
    ) {

        DispatchQueue.main.async {

            // Invoke the completion handler supplied
            // by the application's delegate.
        }
    }
}
```

In a complete implementation, connect the session delegate to the application delegate's stored completion handler and invoke it exactly once after event delivery finishes.

# 🗁 Push Notifications and Background Updates

Remote push notifications allow a server to send notifications to an application through Apple Push Notification service (APNs).

They can also trigger certain background update opportunities.

### 🖆 Push Notification Architecture

```mermaid id="5p9rjz"
flowchart TD
    A["Backend Server"] --> B["Apple Push Notification Service"]
    B --> C["iOS Device"]
    C --> D["Application"]
    D --> E["Process Notification"]
    E --> F["Refresh Application Data"]
```

### 🖆 Background Push Notifications

A background push notification can notify an application that new content is available.

Example payload:

```json
{
  "aps": {
    "content-available": 1
  },
  "type": "content-update"
}
```

For background notifications, configure the Remote notifications background mode when required.

### 🖆 Handle Remote Notifications

```swift
import UIKit

class AppDelegate: NSObject, UIApplicationDelegate {

    func application(
        _ application: UIApplication,
        didReceiveRemoteNotification userInfo: [AnyHashable: Any],
        fetchCompletionHandler completionHandler:
            @escaping (UIBackgroundFetchResult) -> Void
    ) {

        Task {

            do {

                try await refreshApplicationData()

                completionHandler(.newData)

            } catch {

                completionHandler(.failed)
            }
        }
    }
}
```

Background notifications are opportunistic. Delivery and execution are not guaranteed.

The application should not depend on silent push notifications as its only synchronization mechanism.

# 🗁 Background Audio

iOS allows applications to continue supported audio playback when running in the background.

Common use cases include:

* Music players.
* Podcast applications.
* Audiobooks.
* Audio streaming services.

### 🖆 Configure Background Audio

In Xcode:

1. Select the application target.
2. Open Signing & Capabilities.
3. Add Background Modes.
4. Enable Audio, AirPlay, and Picture in Picture where appropriate.
5. Configure the audio session.

### 🖆 Configure AVAudioSession

```swift
import AVFoundation

func configureAudioSession() throws {

    let audioSession = AVAudioSession.sharedInstance()

    try audioSession.setCategory(
        .playback,
        mode: .default
    )

    try audioSession.setActive(true)
}
```

The application must implement legitimate audio functionality and handle interruptions appropriately.

# 🗁 Background Location Updates

Applications that genuinely require location updates while running in the background can use Core Location background capabilities.

Examples include:

* Navigation applications.
* Fitness tracking.
* Location-based services.
* Delivery tracking.

### 🖆 Configure Location Background Mode

In Xcode:

1. Open Signing & Capabilities.
2. Add Background Modes.
3. Enable Location updates.
4. Configure the appropriate location authorization.
5. Add required privacy usage descriptions.

### 🖆 Enable Background Location Updates

```swift
import CoreLocation

let locationManager = CLLocationManager()

func configureBackgroundLocation() {

    locationManager.delegate = self

    locationManager.allowsBackgroundLocationUpdates = true

    locationManager.pausesLocationUpdatesAutomatically = true

    locationManager.requestAlwaysAuthorization()
}
```

Background location behavior depends on authorization, system policies, application configuration, and the location service being used.

Do not request Always authorization unless the application has a legitimate requirement.

# 🗁 Background Assets

Background Assets is an Apple framework for managing the delivery of large application assets.

It can be useful for:

* Downloading large content packages.
* Preparing assets for application features.
* Managing on-demand content.
* Delivering resources outside the normal foreground workflow.

The framework supports system-managed asset delivery with scheduling and download management.

Its availability and configuration depend on the target iOS version and application requirements.

# 🗁 Live Activities and Background Updates

ActivityKit supports Live Activities that display ongoing information on the Lock Screen and, on supported devices, the Dynamic Island.

Common examples include:

* Delivery tracking.
* Sports scores.
* Timer progress.
* Ride status.
* Ongoing task progress.

Live Activities are not a general-purpose background execution mechanism.

### 🖆 Live Activity Architecture

```mermaid id="5j7h6q"
flowchart TD
    A["Application"] --> B["ActivityKit"]
    B --> C["Live Activity"]
    C --> D["Lock Screen"]
    C --> E["Dynamic Island"]
    F["Server"] --> G["APNs"]
    G --> C
```

### 🖆 Define Activity Attributes

```swift
import ActivityKit

struct DeliveryAttributes: ActivityAttributes {

    public struct ContentState: Codable, Hashable {

        var status: String
        var estimatedMinutes: Int
    }

    var orderNumber: String
}
```

### 🖆 Request a Live Activity

```swift
import ActivityKit

func startDeliveryActivity() throws {

    let attributes = DeliveryAttributes(
        orderNumber: "ORD-1001"
    )

    let state = DeliveryAttributes.ContentState(
        status: "Preparing",
        estimatedMinutes: 20
    )

    let content = ActivityContent(
        state: state,
        staleDate: Date().addingTimeInterval(60 * 60)
    )

    let activity = try Activity.request(
        attributes: attributes,
        content: content
    )

    print("Activity ID:", activity.id)
}
```

Live Activity authorization and system presentation settings should be checked where appropriate.

# 🗁 Background Processing Architecture

A reliable background processing architecture separates task scheduling, execution, and persistence.

### 🖆 Recommended Architecture

```mermaid id="s0i8kr"
flowchart TD
    A["Application"] --> B["Background Scheduler"]
    B --> C["Task Handler"]
    C --> D["Background Operation"]
    D --> E["Local Persistence"]
    D --> F["Remote API"]
    E --> G["Update Application State"]
    F --> G
    G --> H["Task Completion"]
```

### 🖆 Recommended Project Structure

```text
Background/
├── BackgroundTaskManager.swift
├── AppRefreshManager.swift
├── ProcessingManager.swift
├── BackgroundTransferManager.swift
├── NotificationManager.swift
└── BackgroundOperation.swift
```

### 🖆 Component Responsibilities

| Component | Responsibility |
|---|---|
| BackgroundTaskManager | Register and schedule background tasks |
| AppRefreshManager | Refresh application data |
| ProcessingManager | Perform deferred processing |
| BackgroundTransferManager | Manage uploads and downloads |
| NotificationManager | Handle notification workflows |
| BackgroundOperation | Execute specific background work |

# 🗁 Background Work Best Practices

### 🖆 Respect System Scheduling

* Do not assume an exact execution time.
* Use the appropriate background API.
* Request only the work required.
* Avoid unnecessary background activity.
* Handle delayed execution gracefully.

### 🖆 Handle Task Expiration

* Implement expiration handlers.
* Cancel unnecessary operations.
* Save intermediate progress when practical.
* Release resources.
* Report task completion.

### 🖆 Make Operations Idempotent

An operation is idempotent when repeating it does not produce unintended additional effects.

This is important because background tasks may be interrupted and retried.

Examples:

* Synchronize records using stable identifiers.
* Track completed upload operations.
* Avoid creating duplicate database entries.
* Use server-side idempotency keys for suitable API operations.

### 🖆 Manage Battery Usage

* Avoid unnecessary polling.
* Batch network requests.
* Use efficient background scheduling.
* Avoid continuous location updates without justification.
* Process only required data.
* Use network and power constraints where appropriate.

### 🖆 Persist Application State

Background work may be interrupted at any time.

Persist important information such as:

* Pending operations.
* Download progress.
* Synchronization status.
* Retry counts.
* Last successful update.
* Processing checkpoints.

# 🗁 Common Background Execution Problems

### 🖆 Background Task Not Running

Possible causes:

* Task identifier is incorrect.
* Task handler was not registered.
* Required configuration is missing.
* Scheduling conditions are not satisfied.
* The system has not selected the task for execution.
* The application has been force-quit.

Verify registration, configuration, and scheduling behavior.

### 🖆 Background Task Expires

Possible causes:

* Processing takes too long.
* Network operation is slow.
* The task does not handle cancellation.
* Excessive processing is performed.

Break work into smaller operations and respond to expiration.

### 🖆 Background Download Fails

Possible causes:

* Incorrect background session identifier.
* Authentication failure.
* Server interruption.
* Missing delegate handling.
* Incorrect temporary file management.

Verify session configuration and persist transfer information.

### 🖆 Silent Push Is Not Delivered

Possible causes:

* Incorrect APNs payload.
* Missing background remote notification capability.
* Server configuration problems.
* System throttling.
* Application force-quit.

Silent push delivery is not guaranteed. Use additional synchronization strategies.

### 🖆 Background Location Stops

Possible causes:

* Location permission changed.
* Location Services disabled.
* Incorrect background configuration.
* System resource management.
* Incorrect location service implementation.

Review authorization and the selected Core Location service.

# 🗁 Testing Background Tasks

Background execution should be tested under different system conditions.

### 🖆 Testing Scenarios

| Scenario | Expected Behavior |
|---|---|
| Application enters background | Appropriate background mechanism is used |
| Device locks | Supported operations continue as permitted |
| Network disconnects | Operation handles interruption |
| Task expires | Operation stops safely |
| Application is suspended | Work follows system scheduling rules |
| Application is terminated | Supported background mechanisms recover appropriately |
| Device restarts | Persistent state supports recovery |
| Battery is low | Work adapts to system scheduling |

### 🖆 Simulate Background Task Launch in Xcode

For supported BackgroundTasks identifiers, use Xcode's debugging tools to simulate task launches during development.

For example, a developer can use the debugger's background task simulation support to trigger a registered task.

Actual execution scheduling should also be tested on physical devices.

# 🗁 Background Execution Checklist

* [ ] Choose the appropriate background execution API.
* [ ] Register BackgroundTasks handlers during application initialization.
* [ ] Configure permitted task identifiers.
* [ ] Schedule tasks appropriately.
* [ ] Handle task expiration.
* [ ] Report task completion.
* [ ] Support cancellation.
* [ ] Persist important progress.
* [ ] Make retry operations safe.
* [ ] Configure background URLSession correctly.
* [ ] Handle background transfer callbacks.
* [ ] Use background notifications appropriately.
* [ ] Configure legitimate background modes.
* [ ] Minimize battery consumption.
* [ ] Test under real device conditions.

# 🗁 Summary

iOS background work enables applications to perform supported operations outside the foreground interface.

Important concepts include:

* Application lifecycle states.
* Background execution limitations.
* BackgroundTasks framework.
* BGAppRefreshTask.
* BGProcessingTask.
* BGContinuedProcessingTask.
* Short background tasks.
* Background URLSession.
* Background push notifications.
* Background audio.
* Background location.
* Background Assets.
* Live Activities.
* Task expiration and cancellation.
* Background architecture.
* Testing and performance optimization.

The most important design principle is to use system-managed background mechanisms for the specific task rather than assuming an application can execute continuously after entering the background.
