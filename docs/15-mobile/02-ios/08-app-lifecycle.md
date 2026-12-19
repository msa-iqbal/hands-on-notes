# iOS App Lifecycle

The iOS application lifecycle describes how an application starts, becomes active, moves into the background, returns to the foreground, and eventually terminates.

Understanding the lifecycle is essential for managing application resources, preserving user data, handling interruptions, and maintaining a responsive user experience.

iOS provides lifecycle management through UIKit and SwiftUI.

The lifecycle involves several important concepts:

* Application launch and initialization.
* Application and scene states.
* Foreground and background execution.
* Scene lifecycle events.
* Application termination.
* State preservation and restoration.
* Background tasks.
* Resource management.
* Lifecycle integration with SwiftUI.

# 🗁 Introduction to the iOS Application Lifecycle

An iOS application does not necessarily remain active while running.

The operating system manages application execution based on user interaction, available resources, and system conditions.

### 🖆 Application Lifecycle Overview

```mermaid
flowchart TD
    A["Not Running"] --> B["Launching"]
    B --> C["Foreground"]
    C --> D["Active"]
    D --> E["Inactive"]
    E --> C
    E --> F["Background"]
    F --> G["Suspended"]
    G --> H["Terminated"]
    F --> C
```

An application may move between these states during normal usage.

The operating system can also terminate a suspended application when resources are required.

### 🖆 Application Lifecycle States

| State | Description |
|---|---|
| Not Running | Application is not executing |
| Launching | Application is starting |
| Inactive | Application is running but not receiving normal user interaction |
| Active | Application is in the foreground and receiving user interaction |
| Background | Application is executing in the background |
| Suspended | Application remains in memory but is not executing code |

The lifecycle terminology is useful for understanding application behavior, but modern scene-based applications should also account for individual scene states.

# 🗁 Application Launch Process

The application launch process initializes the application and prepares its interface.

### 🖆 Launch Sequence

```mermaid
flowchart TD
    A["User Opens Application"] --> B["iOS Starts Process"]
    B --> C["Initialize Runtime"]
    C --> D["Application Delegate"]
    D --> E["Configure Application"]
    E --> F["Create or Connect Scene"]
    F --> G["Create Window"]
    G --> H["Load Root View Controller"]
    H --> I["Display Interface"]
    I --> J["Application Becomes Active"]
```

The exact sequence depends on the application's lifecycle configuration.

### 🖆 Application Entry Point

UIKit applications commonly use `UIApplicationMain`, which is managed through the `@main` application delegate declaration.

```swift
import UIKit

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions:
            [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {

        print("Application launched")

        return true
    }
}
```

The `didFinishLaunchingWithOptions` method is an appropriate place for application-level initialization.

Examples include:

* Initial application configuration.
* Logging initialization.
* Analytics configuration.
* Dependency registration.
* Service setup.

Avoid performing long-running operations synchronously during launch.

# 🗁 AppDelegate

`AppDelegate` handles application-level lifecycle events and configuration.

It is responsible for application-wide concerns rather than the lifecycle of an individual scene.

### 🖆 Common AppDelegate Methods

| Method | Purpose |
|---|---|
| `application(_:didFinishLaunchingWithOptions:)` | Initializes the application |
| `applicationDidBecomeActive(_:)` | Application becomes active |
| `applicationWillResignActive(_:)` | Application is about to become inactive |
| `applicationDidEnterBackground(_:)` | Application enters the background |
| `applicationWillEnterForeground(_:)` | Application is moving toward the foreground |
| `applicationWillTerminate(_:)` | Application is about to terminate |

### 🖆 AppDelegate Lifecycle Example

```swift
import UIKit

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions:
            [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {

        print("Application launched")

        return true
    }

    func applicationDidBecomeActive(
        _ application: UIApplication
    ) {
        print("Application became active")
    }

    func applicationWillResignActive(
        _ application: UIApplication
    ) {
        print("Application will resign active")
    }

    func applicationDidEnterBackground(
        _ application: UIApplication
    ) {
        print("Application entered background")
    }

    func applicationWillEnterForeground(
        _ application: UIApplication
    ) {
        print("Application will enter foreground")
    }

    func applicationWillTerminate(
        _ application: UIApplication
    ) {
        print("Application will terminate")
    }
}
```

In scene-based applications, several foreground and background events are handled through `SceneDelegate` instead of the corresponding application delegate callbacks.

# 🗁 Scene Lifecycle

Modern iOS applications support scenes.

A scene represents an instance of an application's user interface and its associated resources.

Depending on the platform and application configuration, an application may have multiple scenes.

For example, an iPad application can support multiple windows displaying different parts of the same application.

### 🖆 Scene Architecture

```mermaid
flowchart TD
    A["Application Process"] --> B["AppDelegate"]
    B --> C["Scene Session"]
    C --> D["SceneDelegate"]
    D --> E["UIWindow"]
    E --> F["Root View Controller"]
    F --> G["Application Interface"]
```

### 🖆 SceneDelegate

`SceneDelegate` manages the lifecycle of an individual scene.

```swift
import UIKit

class SceneDelegate: UIResponder, UIWindowSceneDelegate {

    var window: UIWindow?

    func scene(
        _ scene: UIScene,
        willConnectTo session: UISceneSession,
        options connectionOptions: UIScene.ConnectionOptions
    ) {
        guard let windowScene = scene as? UIWindowScene else {
            return
        }

        let window = UIWindow(windowScene: windowScene)

        window.rootViewController = ViewController()

        self.window = window

        window.makeKeyAndVisible()

        print("Scene connected")
    }

    func sceneDidBecomeActive(_ scene: UIScene) {
        print("Scene became active")
    }

    func sceneWillResignActive(_ scene: UIScene) {
        print("Scene will resign active")
    }

    func sceneWillEnterForeground(_ scene: UIScene) {
        print("Scene will enter foreground")
    }

    func sceneDidEnterBackground(_ scene: UIScene) {
        print("Scene entered background")
    }

    func sceneDidDisconnect(_ scene: UIScene) {
        print("Scene disconnected")
    }
}
```

### 🖆 Scene Lifecycle Methods

| Method | Purpose |
|---|---|
| `scene(_:willConnectTo:options:)` | Connects a scene to the application |
| `sceneDidBecomeActive(_:)` | Scene becomes active |
| `sceneWillResignActive(_:)` | Scene is about to become inactive |
| `sceneWillEnterForeground(_:)` | Scene is entering the foreground |
| `sceneDidEnterBackground(_:)` | Scene enters the background |
| `sceneDidDisconnect(_:)` | Scene disconnects from the application |

### 🖆 Multiple Scenes

A scene-based application can manage multiple interface instances.

```mermaid
flowchart TD
    A["Application"] --> B["Scene Session 1"]
    A --> C["Scene Session 2"]
    B --> D["Window 1"]
    C --> E["Window 2"]
    D --> F["Document A"]
    E --> G["Document B"]
```

Each scene maintains its own interface and lifecycle state.

# 🗁 Foreground and Background States

iOS manages application execution differently depending on whether the application is visible to the user.

### 🖆 Foreground State

An application is in the foreground when its interface is visible.

The application may be:

* Active and receiving user interaction.
* Inactive because of a temporary interruption.

Examples of interruptions include:

* Incoming phone calls.
* System alerts.
* Control Center.
* Notification interactions.
* Application switching.

### 🖆 Background State

An application enters the background when the user switches to another application or returns to the Home Screen.

The application may receive limited execution time to complete important work.

Examples include:

* Saving application data.
* Finishing an ongoing operation.
* Updating application state.
* Preparing resources for the next launch.

### 🖆 Suspended State

A suspended application remains in memory but does not execute normal application code.

The operating system may terminate suspended applications to free memory.

Applications should never assume that they will receive a termination callback before being removed from memory.

# 🗁 Handling Background and Foreground Transitions

Applications should save important state and manage resources when transitioning between lifecycle states.

### 🖆 Save Data When Entering Background

```swift
import UIKit

class SceneDelegate: UIResponder, UIWindowSceneDelegate {

    func sceneDidEnterBackground(_ scene: UIScene) {

        saveApplicationState()

        print("Application state saved")
    }

    private func saveApplicationState() {
        UserDefaults.standard.set(
            Date().timeIntervalSince1970,
            forKey: "lastBackgroundTime"
        )
    }
}
```

For complex application data, use an appropriate persistence system instead of storing everything in UserDefaults.

### 🖆 Refresh Data When Returning to Foreground

```swift
func sceneWillEnterForeground(_ scene: UIScene) {

    refreshApplicationData()
}

private func refreshApplicationData() {
    print("Refreshing application data")
}
```

The application should check whether refreshing is necessary instead of automatically performing expensive operations every time.

# 🗁 SwiftUI Application Lifecycle

SwiftUI provides the `App` protocol for defining the application entry point.

It also provides environment values and lifecycle modifiers for responding to application and scene state changes.

### 🖆 SwiftUI App Entry Point

```swift
import SwiftUI

@main
struct MyApplication: App {

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

### 🖆 ScenePhase

`ScenePhase` describes the operational phase of a scene.

Common values include:

| Value | Description |
|---|---|
| `.active` | Scene is active |
| `.inactive` | Scene is inactive |
| `.background` | Scene is in the background |

### 🖆 Observe ScenePhase

```swift
import SwiftUI

struct ContentView: View {

    @Environment(\.scenePhase) private var scenePhase

    var body: some View {
        Text("Application")
            .onChange(of: scenePhase) { _, newPhase in

                switch newPhase {

                case .active:
                    print("Scene active")

                case .inactive:
                    print("Scene inactive")

                case .background:
                    print("Scene in background")

                @unknown default:
                    break
                }
            }
    }
}
```

The two-parameter `onChange` closure is available on iOS 17 and later.

### 🖆 Handle ScenePhase in App

```swift
import SwiftUI

@main
struct MyApplication: App {

    @Environment(\.scenePhase) private var scenePhase

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .onChange(of: scenePhase) { _, newPhase in

            switch newPhase {

            case .active:
                print("Application active")

            case .inactive:
                print("Application inactive")

            case .background:
                print("Application background")

            @unknown default:
                break
            }
        }
    }
}
```

### 🖆 Save Data During Background Transition

```swift
import SwiftUI

struct ContentView: View {

    @Environment(\.scenePhase) private var scenePhase

    @AppStorage("username") private var username = ""

    var body: some View {
        TextField("Username", text: $username)
            .padding()
            .onChange(of: scenePhase) { _, newPhase in

                if newPhase == .background {
                    saveData()
                }
            }
    }

    private func saveData() {
        print("Saving user data")
    }
}
```

`@AppStorage` automatically persists changes to its associated UserDefaults key. The example demonstrates where additional application-specific persistence operations can be triggered.

# 🗁 Application State Preservation

State preservation allows an application to retain important information across interruptions and launches.

Examples include:

* Current navigation destination.
* Selected tab.
* User preferences.
* Unsaved form data.
* Current document.
* Scroll position.

### 🖆 State Preservation Strategy

```mermaid
flowchart TD
    A["Application State"] --> B["Identify Important Data"]
    B --> C["Choose Persistence Strategy"]
    C --> D["Save State"]
    D --> E["Application Interrupted"]
    E --> F["Application Relaunched"]
    F --> G["Restore State"]
    G --> H["Validate Restored Data"]
    H --> I["Reconstruct Interface"]
```

### 🖆 UserDefaults

`UserDefaults` is suitable for lightweight preferences and settings.

```swift
UserDefaults.standard.set(
    "Muhammad",
    forKey: "username"
)

let username = UserDefaults.standard.string(
    forKey: "username"
)
```

### 🖆 SceneStorage

SwiftUI provides `@SceneStorage` for lightweight scene-specific restoration data.

```swift
import SwiftUI

struct EditorView: View {

    @SceneStorage("documentText")
    private var documentText = ""

    var body: some View {
        TextEditor(text: $documentText)
            .padding()
    }
}
```

`SceneStorage` is useful for restoring interface state, but it should not replace a proper document persistence system.

# 🗁 Background Execution

iOS limits background execution to preserve battery life and system performance.

Applications cannot continue arbitrary code execution indefinitely after entering the background.

The system provides specific background execution mechanisms for supported use cases.

### 🖆 Background Execution Types

| Mechanism | Purpose |
|---|---|
| Background Tasks | Scheduled background processing |
| Background URL Sessions | Long-running uploads and downloads |
| Background App Refresh | Opportunistic background updates |
| Background Audio | Supported audio playback |
| Location Updates | Supported location-based functionality |
| Background Processing | Deferred processing tasks |
| Remote Notifications | Server-triggered background updates |

Each mechanism requires appropriate configuration and must follow Apple's platform policies.

# 🗁 BackgroundTasks Framework

The BackgroundTasks framework allows applications to schedule work for execution when the system determines that suitable conditions are available.

Two commonly used task types are:

* `BGAppRefreshTask`
* `BGProcessingTask`

### 🖆 BGAppRefreshTask

`BGAppRefreshTask` supports short background refresh operations.

Typical use cases include:

* Refreshing application content.
* Updating small data sets.
* Checking for new information.
* Preparing content for the next application launch.

### 🖆 BGProcessingTask

`BGProcessingTask` supports longer processing operations.

Typical use cases include:

* Database maintenance.
* Large data processing.
* Content indexing.
* Deferred synchronization.

### 🖆 Register Background Tasks

Background task identifiers must be configured in the application.

Add permitted identifiers to the `BGTaskSchedulerPermittedIdentifiers` entry in the application configuration.

Example:

```text
com.example.myapp.refresh
com.example.myapp.processing
```

Register the tasks during application initialization.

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

            self.handleAppRefresh(
                task as! BGAppRefreshTask
            )
        }

        return true
    }

    private func handleAppRefresh(_ task: BGAppRefreshTask) {

        scheduleAppRefresh()

        let operation = Task {
            do {
                try await refreshData()
                task.setTaskCompleted(success: true)
            } catch {
                task.setTaskCompleted(success: false)
            }
        }

        task.expirationHandler = {
            operation.cancel()
        }
    }

    private func refreshData() async throws {
        print("Refreshing data")
    }

    private func scheduleAppRefresh() {

        let request = BGAppRefreshTaskRequest(
            identifier: "com.example.myapp.refresh"
        )

        request.earliestBeginDate = Date(
            timeIntervalSinceNow: 60 * 60
        )

        do {
            try BGTaskScheduler.shared.submit(request)
        } catch {
            print("Unable to schedule refresh:", error)
        }
    }
}
```

This is a simplified example. Production implementations should account for task expiration, cancellation, error handling, and scheduling constraints.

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
        print("Unable to schedule processing task:", error)
    }
}
```

The system determines when scheduled tasks can execute. `earliestBeginDate` does not guarantee an exact execution time.

# 🗁 Background URL Sessions

Background URL sessions support uploads and downloads that can continue while an application is suspended or not running.

### 🖆 Configure a Background Session

```swift
import Foundation

let configuration = URLSessionConfiguration.background(
    withIdentifier: "com.example.myapp.download"
)

configuration.isDiscretionary = false

let session = URLSession(
    configuration: configuration,
    delegate: self,
    delegateQueue: nil
)
```

### 🖆 Start a Background Download

```swift
let url = URL(
    string: "https://example.com/file.zip"
)!

let downloadTask = session.downloadTask(
    with: url
)

downloadTask.resume()
```

### 🖆 Handle Download Completion

```swift
extension DownloadManager: URLSessionDownloadDelegate {

    func urlSession(
        _ session: URLSession,
        downloadTask: URLSessionDownloadTask,
        didFinishDownloadingTo location: URL
    ) {

        print("Downloaded file:", location)
    }
}
```

The downloaded file is temporary and should be moved to an appropriate permanent location during the delegate callback.

When background session events are delivered after relaunch, the application must recreate the session using the same identifier and handle the system's background event completion callback.

# 🗁 Background Audio and Location

Some applications need specific background capabilities.

Examples include:

* Music players.
* Navigation applications.
* Fitness tracking applications.
* Location-aware services.

These capabilities must be enabled and implemented according to Apple's requirements.

### 🖆 Background Audio

An audio application may configure the appropriate background audio capability.

The application should use supported audio session APIs and handle interruptions correctly.

### 🖆 Background Location

Location-based applications can use Core Location to receive supported location updates.

The required location authorization and background capabilities depend on the application's functionality.

Background execution should never be used simply to keep an application running continuously.

# 🗁 Push Notifications and Lifecycle

Push notifications can bring an application into a relevant user workflow.

They can also trigger supported background processing.

### 🖆 Notification Flow

```mermaid
flowchart TD
    A["Application Server"] --> B["Apple Push Notification Service"]
    B --> C["iOS Device"]
    C --> D["Notification Delivered"]
    D --> E["User Interaction or Background Delivery"]
    E --> F["Application Handles Event"]
    F --> G["Update Relevant Content"]
```

### 🖆 Notification Response Handling

UIKit applications commonly handle notification interactions through `UNUserNotificationCenterDelegate`.

```swift
import UserNotifications

class NotificationHandler: NSObject,
                           UNUserNotificationCenterDelegate {

    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse,
        withCompletionHandler completionHandler: @escaping () -> Void
    ) {

        let userInfo = response.notification.request.content.userInfo

        print("Notification opened:", userInfo)

        completionHandler()
    }
}
```

Notification interactions can be used to navigate to the appropriate application destination.

# 🗁 Application Termination

An application may terminate because of:

* User force-quitting the application.
* System memory pressure.
* Operating system decisions.
* Application crashes.
* Device shutdown or restart.

The operating system does not guarantee that `applicationWillTerminate(_:)` or `sceneDidDisconnect(_:)` will be called before every termination scenario.

### 🖆 Termination Handling

Important data should be persisted before termination becomes possible.

```swift
func saveImportantData() {

    UserDefaults.standard.set(
        Date().timeIntervalSince1970,
        forKey: "lastSavedTime"
    )
}
```

Do not depend on termination callbacks as the primary mechanism for saving important application data.

# 🗁 Memory and Resource Management

The application lifecycle is closely connected to memory and resource management.

iOS may notify applications about memory pressure before taking action to reclaim resources.

### 🖆 Memory Warning

UIKit provides a memory warning callback.

```swift
override func didReceiveMemoryWarning() {
    super.didReceiveMemoryWarning()

    print("Memory warning received")

    // Release nonessential cached resources.
}
```

Although this callback remains available, modern applications should also use appropriate memory management techniques throughout their lifecycle.

### 🖆 Resource Management Best Practices

* Release unnecessary cached data.
* Avoid retaining large images without a reason.
* Stop unnecessary timers.
* Cancel work that is no longer needed.
* Pause resource-intensive operations when appropriate.
* Release temporary objects.
* Avoid unnecessary background processing.

# 🗁 Lifecycle Testing

Lifecycle behavior should be tested under different application conditions.

### 🖆 Important Test Scenarios

| Scenario | Expected Behavior |
|---|---|
| Fresh application launch | Application initializes correctly |
| Return from background | Interface becomes usable |
| Temporary interruption | Application handles inactive state |
| Background transition | Important state is preserved |
| Memory pressure | Unnecessary resources are released |
| Application termination | Persisted data remains available |
| Application relaunch | Important state is reconstructed |
| Multiple scenes | Each scene manages its own state |
| Background task expiration | Work stops safely |
| Notification interaction | Correct destination opens |

### 🖆 Test Lifecycle in Xcode

Useful development tools include:

* Xcode debugger.
* Simulator application switching.
* Memory Graph Debugger.
* Instruments.
* Console logs.
* Background task testing options.

### 🖆 Background Task Testing

Xcode supports development-time testing of background task scheduling and execution.

Developers can use the debugger and supported testing mechanisms to trigger registered background task handlers during development.

Actual scheduling behavior should also be tested on physical devices.

# 🗁 Lifecycle Best Practices

* Perform only essential work during application launch.
* Save important data continuously rather than waiting for termination.
* Handle inactive and background transitions appropriately.
* Understand the difference between application and scene lifecycle events.
* Do not assume suspended applications continue executing.
* Use BackgroundTasks for supported scheduled operations.
* Use background URL sessions for suitable long-running transfers.
* Cancel unnecessary operations when appropriate.
* Handle background task expiration.
* Release unnecessary resources.
* Avoid relying on termination callbacks.
* Restore application state carefully.
* Test lifecycle transitions on physical devices.
* Follow Apple's background execution requirements.

# 🗁 Common Lifecycle Problems

### 🖆 Application Does Not Resume Correctly

Possible causes:

* Important state was not saved.
* Temporary resources were released incorrectly.
* Data was not reloaded after returning to the foreground.
* Application state was assumed to remain in memory.

Review the foreground transition and state restoration logic.

### 🖆 Background Task Does Not Execute

Possible causes:

* Task identifier is not configured correctly.
* Background task registration is missing.
* Scheduling requirements are not satisfied.
* The operating system has not selected the task for execution.
* Task scheduling was rejected.

Review the task registration, configuration, and scheduling behavior.

### 🖆 Application Is Terminated in the Background

Possible causes:

* System memory pressure.
* Resource consumption.
* Unsupported background execution assumptions.
* Application force-quit by the user.

Persist important data before background suspension and design the application to recover after relaunch.

### 🖆 Scene Lifecycle Events Are Not Called

Possible causes:

* The application does not use the expected scene configuration.
* The wrong lifecycle callback is being monitored.
* The application uses a different lifecycle architecture.

Check the application's scene configuration and lifecycle implementation.

# 🗁 Official Documentation and References

### 🖆 Apple UIKit Resources

* [UIApplicationDelegate](https://developer.apple.com/documentation/uikit/uiapplicationdelegate)
* [UISceneDelegate](https://developer.apple.com/documentation/uikit/uiscenedelegate)
* [Managing Your App's Life Cycle](https://developer.apple.com/documentation/uikit/managing-your-app-s-life-cycle)
* [Background Execution](https://developer.apple.com/documentation/uikit/app_and_environment/scenes/preparing_your_ui_to_run_in_the_background)

### 🖆 Apple SwiftUI Resources

* [App Protocol](https://developer.apple.com/documentation/swiftui/app)
* [ScenePhase](https://developer.apple.com/documentation/swiftui/scenephase)
* [SceneStorage](https://developer.apple.com/documentation/swiftui/scenestorage)
* [Environment Values](https://developer.apple.com/documentation/swiftui/environmentvalues)

### 🖆 Background Processing Resources

* [BackgroundTasks Framework](https://developer.apple.com/documentation/backgroundtasks)
* [BGTaskScheduler](https://developer.apple.com/documentation/backgroundtasks/bgtaskscheduler)
* [URLSession Background Transfers](https://developer.apple.com/documentation/foundation/urlsessionconfiguration/background(withidentifier:))

# 🗁 Summary

The iOS application lifecycle defines how applications initialize, execute, transition between states, and manage resources.

The most important concepts include:

* Application launch.
* AppDelegate.
* SceneDelegate.
* Foreground and background execution.
* Suspended state.
* SwiftUI ScenePhase.
* State preservation and restoration.
* BackgroundTasks framework.
* Background URL sessions.
* Push notification handling.
* Application termination.
* Memory and resource management.
* Lifecycle testing.

A proper understanding of the application lifecycle helps developers build reliable iOS applications that handle interruptions, conserve resources, and preserve important user data.
