# iOS Application Lifecycle

The iOS application lifecycle describes how an application starts, becomes active, moves into the background, becomes inactive, and eventually terminates.

Understanding the lifecycle is essential for managing application state, responding to system events, handling interruptions, preserving user data, and performing background work.

iOS manages application execution through the application and scene lifecycle APIs. The exact lifecycle callbacks depend on whether an application uses UIKit, SwiftUI, or a combination of both.

# 🗁 Application Lifecycle Overview

An iOS application can move through several execution states.

### 🖆 Main Application States

| State | Description |
|---|---|
| Not Running | The application is not executing |
| Inactive | The application is running but not receiving normal user events |
| Active | The application is in the foreground and receiving user interaction |
| Background | The application is executing outside the foreground |
| Suspended | The application remains in memory but does not execute code |

These states describe the traditional UIKit application lifecycle. Scene-based applications also have individual scene lifecycle states.

### 🖆 Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> NotRunning
    NotRunning --> Inactive: Launch
    Inactive --> Active: Become active
    Active --> Inactive: Interruption
    Inactive --> Background: Leave foreground
    Background --> Inactive: Return to foreground
    Background --> Suspended: System suspends
    Suspended --> Inactive: Resume
    Background --> NotRunning: Termination
    Suspended --> NotRunning: System removes process
```

The system controls when an application enters background and suspended states. Applications should not assume that background execution will continue indefinitely.

# 🗁 Not Running State

The Not Running state means the application process is not currently executing.

This can happen when:

* The application has not been launched.
* The user explicitly terminates the application.
* The system terminates the application process.
* The application crashes.
* The device restarts.

### 🖆 Application Launch

When a user launches an application, iOS performs several operations:

1. Resolves the application bundle.
2. Validates the application signature and execution requirements.
3. Creates or prepares the application process.
4. Loads required executable components.
5. Initializes the application runtime.
6. Executes the application entry point.
7. Configures the initial application interface.

### 🖆 Launch Flow

```mermaid
flowchart TD
    A["User Launches Application"]
    B["iOS Resolves Application Bundle"]
    C["System Validates Application"]
    D["Application Process Starts"]
    E["Runtime Initialization"]
    F["Application Entry Point"]
    G["Initial Scene or Interface"]
    H["Application Becomes Active"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

# 🗁 Inactive State

An application enters the Inactive state when it is running but temporarily cannot receive normal user interaction.

This state commonly occurs during:

* Application launch.
* Transitioning between foreground and background.
* Incoming phone calls.
* System alerts.
* Authentication interfaces.
* Other system interruptions.

### 🖆 UIKit Lifecycle Callback

UIKit provides the following application delegate callback:

```swift
func applicationWillResignActive(
    _ application: UIApplication
)
```

This callback indicates that the application is about to become inactive.

Typical responsibilities include:

* Pausing interactive activities.
* Pausing timers associated with foreground interaction.
* Reducing unnecessary visual updates.
* Saving temporary interface state.
* Disabling interaction-dependent operations.

### 🖆 Returning to Active

When the interruption ends, the application can return to the Active state.

UIKit provides:

```swift
func applicationDidBecomeActive(
    _ application: UIApplication
)
```

This callback can be used to:

* Resume paused interface activities.
* Refresh visible information.
* Re-enable interactive functionality.
* Revalidate session state where necessary.

# 🗁 Active State

The Active state represents normal foreground application execution.

The application is visible to the user and can receive interaction events.

### 🖆 Active State Responsibilities

Typical responsibilities include:

* Processing user input.
* Updating the interface.
* Performing foreground networking.
* Executing application logic.
* Managing animations.
* Handling navigation.
* Responding to accessibility events.

### 🖆 UIKit Callback

```swift
func applicationDidBecomeActive(
    _ application: UIApplication
) {
    print("Application is active")
}
```

An application should avoid repeating expensive initialization whenever it becomes active. Initialization and foreground restoration should be handled separately.

# 🗁 Background State

The Background state occurs when an application is no longer in the foreground but may still receive a limited opportunity to execute code.

Examples include:

* The user switches to another application.
* The user returns to the Home Screen.
* A system interruption causes the application to leave the foreground.
* Another application becomes visible.

### 🖆 UIKit Callback

UIKit provides:

```swift
func applicationDidEnterBackground(
    _ application: UIApplication
) {
    print("Application entered background")
}
```

This callback is commonly used to:

* Save important application state.
* Persist pending user changes.
* Release unnecessary resources.
* Stop foreground-only activities.
* Prepare the application for suspension.

### 🖆 Background Execution Limitations

iOS manages background execution to protect battery life and system resources.

An application does not automatically receive unlimited execution time after entering the background.

Depending on the task and available background APIs, the system may:

* Allow a short period of execution.
* Suspend the application.
* Schedule permitted background work.
* Terminate the application process.

# 🗁 Suspended State

The Suspended state means the application remains in memory but is not currently executing application code.

The system can suspend an application after it enters the background.

### 🖆 Suspended State Characteristics

* The application process remains allocated.
* Application threads do not execute normally.
* The application cannot assume it will receive another callback before termination.
* Memory may remain allocated while the process is retained.
* The system can terminate the process to reclaim resources.

### 🖆 Suspension Flow

```mermaid
flowchart TD
    A["Application Enters Background"]
    B["Background Execution Opportunity"]
    C["Application Completes Permitted Work"]
    D["System Suspends Application"]
    E["Application Remains in Memory"]
    F["User Returns or System Terminates Process"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

Applications should persist important data before suspension rather than relying on an eventual termination callback.

# 🗁 Application Termination

Application termination occurs when the application process stops executing.

Termination can be initiated by:

* The user.
* The operating system.
* A crash.
* A resource-management decision.
* Device shutdown or restart.

### 🖆 Termination Callback

UIKit provides:

```swift
func applicationWillTerminate(
    _ application: UIApplication
) {
    print("Application will terminate")
}
```

This callback may be called when the application is terminated while running in the foreground.

However, it is not guaranteed to execute when iOS terminates a suspended application.

### 🖆 Reliable State Preservation

Applications should save important data continuously or at meaningful state transitions.

Do not depend exclusively on `applicationWillTerminate(_:)` to save user information.

# 🗁 UIKit Application Lifecycle

UIKit applications commonly use `UIApplicationDelegate` and, for scene-based applications, `UISceneDelegate`.

### 🖆 UIApplicationDelegate

The application delegate handles application-wide lifecycle and configuration events.

Common methods include:

| Method | Responsibility |
|---|---|
| `application(_:willFinishLaunchingWithOptions:)` | Early launch configuration |
| `application(_:didFinishLaunchingWithOptions:)` | Application initialization |
| `applicationWillResignActive(_:)` | Application is about to become inactive |
| `applicationDidBecomeActive(_:)` | Application becomes active |
| `applicationDidEnterBackground(_:)` | Application enters background |
| `applicationWillEnterForeground(_:)` | Application is preparing to enter foreground |
| `applicationWillTerminate(_:)` | Application is about to terminate |

### 🖆 Application Delegate Example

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

    func applicationWillResignActive(
        _ application: UIApplication
    ) {
        print("Application will resign active")
    }

    func applicationDidBecomeActive(
        _ application: UIApplication
    ) {
        print("Application became active")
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

This example demonstrates application-level lifecycle callbacks. Scene-based applications should also handle the lifecycle of their individual scenes.

# 🗁 Scene Lifecycle

Scene-based lifecycle management allows an application to manage multiple independent user-interface instances.

A scene represents a user-interface instance managed by the system.

For example, an iPad application may support multiple windows displaying different parts of the same application.

### 🖆 UISceneSession

A `UISceneSession` represents the persistent identity of a scene.

It contains information used to identify and restore a scene.

### 🖆 UISceneDelegate

`UISceneDelegate` receives lifecycle events for an individual scene.

Important methods include:

| Method | Responsibility |
|---|---|
| `scene(_:willConnectTo:options:)` | Connect a scene to the application |
| `sceneWillEnterForeground(_:)` | Scene is preparing to enter foreground |
| `sceneDidBecomeActive(_:)` | Scene becomes active |
| `sceneWillResignActive(_:)` | Scene is about to become inactive |
| `sceneDidEnterBackground(_:)` | Scene enters background |
| `sceneDidDisconnect(_:)` | Scene disconnects from the application |

### 🖆 Scene Lifecycle Example

```swift
import UIKit

class SceneDelegate: UIResponder, UIWindowSceneDelegate {

    var window: UIWindow?

    func scene(
        _ scene: UIScene,
        willConnectTo session: UISceneSession,
        options connectionOptions: UIScene.ConnectionOptions
    ) {
        print("Scene connected")
    }

    func sceneWillEnterForeground(_ scene: UIScene) {
        print("Scene entering foreground")
    }

    func sceneDidBecomeActive(_ scene: UIScene) {
        print("Scene became active")
    }

    func sceneWillResignActive(_ scene: UIScene) {
        print("Scene will resign active")
    }

    func sceneDidEnterBackground(_ scene: UIScene) {
        print("Scene entered background")
    }

    func sceneDidDisconnect(_ scene: UIScene) {
        print("Scene disconnected")
    }
}
```

### 🖆 Application and Scene Lifecycle Relationship

```mermaid
flowchart TD
    A["Application Process"]
    B["UIApplicationDelegate"]
    C["Scene Session"]
    D["Scene Delegate"]
    E["Scene A"]
    F["Scene B"]
    G["Scene C"]

    A --> B
    A --> C
    C --> D
    D --> E
    D --> F
    D --> G
```

Application lifecycle events apply to the application process, while scene lifecycle events apply to individual interface instances.

# 🗁 SwiftUI Application Lifecycle

SwiftUI provides a declarative application lifecycle through the `App` protocol.

The application entry point is usually defined using the `@main` attribute.

### 🖆 App Protocol

```swift
import SwiftUI

@main
struct MyApp: App {

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

`WindowGroup` provides a scene that can manage one or more application windows, depending on the platform and configuration.

### 🖆 ScenePhase

SwiftUI provides the `ScenePhase` environment value to observe the lifecycle state of a scene.

Common values include:

| ScenePhase | Description |
|---|---|
| `active` | Scene is active |
| `inactive` | Scene is inactive |
| `background` | Scene is in the background |

### 🖆 Observing ScenePhase

```swift
import SwiftUI

struct ContentView: View {

    @Environment(\.scenePhase)
    private var scenePhase

    var body: some View {
        Text("Application Lifecycle")
            .onChange(of: scenePhase) {
                switch scenePhase {
                case .active:
                    print("Scene is active")

                case .inactive:
                    print("Scene is inactive")

                case .background:
                    print("Scene is in background")

                @unknown default:
                    print("Unknown scene phase")
                }
            }
    }
}
```

The `onChange` overload shown is available in modern SwiftUI versions. Projects targeting older SDKs may use the earlier `onChange(of:perform:)` form.

### 🖆 SwiftUI Lifecycle Callback

SwiftUI also supports lifecycle-related modifiers such as:

```swift
.onAppear {
    print("View appeared")
}
.onDisappear {
    print("View disappeared")
}
```

These callbacks describe view appearance and disappearance, not guaranteed application termination events.

A view can disappear while its application remains active.

# 🗁 Lifecycle and Data Persistence

Application lifecycle management is closely related to data persistence.

Users expect application state to survive interruptions, background transitions, and unexpected process termination.

### 🖆 Data That Should Be Preserved

Examples include:

* Unsaved user input.
* Current navigation destination.
* Selected application settings.
* Authentication-related state where appropriate.
* Draft documents.
* In-progress workflows.
* Pending user changes.

### 🖆 Persistence Strategies

| Storage Mechanism | Suitable Data |
|---|---|
| `UserDefaults` | Small preferences and settings |
| SwiftData | Structured application data |
| Core Data | Structured persistent object graphs |
| SQLite | Relational application data |
| FileManager | Files and documents |
| Keychain | Credentials and sensitive secrets |

Choose a persistence mechanism based on data structure, security requirements, and access patterns.

### 🖆 Save State When Necessary

A simple UIKit application can save state when entering the background.

```swift
func applicationDidEnterBackground(
    _ application: UIApplication
) {
    saveApplicationState()
}

func saveApplicationState() {
    // Persist important application data.
}
```

For important user data, save changes as they occur instead of waiting for lifecycle callbacks.

# 🗁 Lifecycle and Resource Management

iOS applications should manage resources according to their execution state.

### 🖆 Foreground Resource Management

While active, an application can perform normal user-facing work.

Examples:

* Rendering interface updates.
* Processing user input.
* Running foreground animations.
* Performing interactive network operations.

### 🖆 Background Resource Management

When entering the background, applications should:

* Stop unnecessary animations.
* Pause foreground-only operations.
* Save important state.
* Reduce unnecessary network activity.
* Release resources that are no longer required.

### 🖆 Memory Pressure

iOS can terminate applications when system memory becomes constrained.

Applications should respond to memory pressure by releasing caches and recreatable resources.

For UIKit applications, memory-related notifications and view-controller lifecycle methods can help manage memory.

# 🗁 Monitoring Application Lifecycle

Developers can inspect lifecycle events using Xcode and system logging.

### 🖆 Console Logging

Lifecycle callbacks can log state transitions.

```swift
import OSLog

let logger = Logger(
    subsystem: "com.example.myapp",
    category: "Lifecycle"
)

func applicationDidBecomeActive(
    _ application: UIApplication
) {
    logger.info("Application became active")
}
```

### 🖆 Xcode Debugging

Useful debugging techniques include:

* Set breakpoints in lifecycle callbacks.
* Inspect application state transitions.
* Monitor memory usage.
* Inspect console output.
* Test background and foreground transitions.
* Test interruption scenarios.

### 🖆 Lifecycle Testing Scenarios

| Scenario | Expected Behavior |
|---|---|
| Launch application | Initial interface appears |
| Press Home or switch apps | Application enters background |
| Return to application | Interface resumes appropriately |
| Receive a system interruption | Application handles inactivity |
| Lock the device | Application transitions appropriately |
| Reopen after process termination | Application restores persisted state |
| Open multiple windows | Scenes maintain independent state where designed |

# 🗁 Best Practices

### 🖆 Lifecycle Handling

* Understand the difference between application and scene lifecycle.
* Use the appropriate delegate or SwiftUI lifecycle APIs.
* Avoid treating view appearance as application launch.
* Do not assume termination callbacks are guaranteed.
* Keep lifecycle callbacks lightweight.

### 🖆 Data Management

* Persist important changes promptly.
* Restore user workflows where appropriate.
* Avoid relying only on termination callbacks.
* Keep sensitive information in appropriate secure storage.
* Handle incomplete operations safely.

### 🖆 Performance

* Stop unnecessary background activity.
* Release recreatable resources under memory pressure.
* Avoid expensive synchronous work during lifecycle transitions.
* Use supported background execution APIs for eligible work.
* Test lifecycle behavior on physical devices.

# 🗁 Summary

The iOS application lifecycle defines how applications transition between execution states.

Important concepts include:

* Not Running, Inactive, Active, Background, and Suspended states.
* Application launch and termination.
* UIKit application delegate callbacks.
* Scene lifecycle management.
* SwiftUI `App` and `ScenePhase`.
* Background execution and suspension.
* Application state persistence.
* Resource and memory management.
* Lifecycle debugging and testing.

Correct lifecycle management improves application reliability, user experience, data integrity, and system resource usage.

# 🗁 Further Learning

* UIKit Application Lifecycle: <https://developer.apple.com/documentation/uikit/app_and_environment/managing_your_app_s_life_cycle>
* UIApplicationDelegate: <https://developer.apple.com/documentation/uikit/uiapplicationdelegate>
* UISceneDelegate: <https://developer.apple.com/documentation/uikit/uiscenedelegate>
* SwiftUI App: <https://developer.apple.com/documentation/swiftui/app>
* ScenePhase: <https://developer.apple.com/documentation/swiftui/scenephase>
* Background Tasks: <https://developer.apple.com/documentation/backgroundtasks>
