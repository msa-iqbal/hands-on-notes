# iOS State Restoration

State restoration is the process of preserving an application's interface and relevant user context so that the application can return to a meaningful state after interruptions, background transitions, or process termination.

iOS applications may be suspended or terminated by the system. When users reopen an application, they generally expect to continue where they left off rather than restart every workflow.

State restoration helps maintain continuity by preserving information such as navigation position, selected content, open documents, and user interface state.

# 🗁 State Restoration Overview

State restoration involves saving application state, retaining or persisting the necessary information, and reconstructing the interface when the application becomes active again.

### 🖆 What Is Application State?

Application state represents the information describing what an application is currently doing.

Examples include:

* Current navigation destination.
* Selected tab.
* Open document.
* Search query.
* Selected filters.
* Scroll position.
* Expanded interface sections.
* In-progress user input.
* Current workflow step.

### 🖆 State Restoration Flow

```mermaid
flowchart TD
    A["User Interacts with Application"]
    B["Application State Changes"]
    C["Capture Relevant State"]
    D["Persist State"]
    E["Application Enters Background"]
    F["Application Process May Terminate"]
    G["User Relaunches Application"]
    H["Load Saved State"]
    I["Reconstruct Interface"]
    J["Restore User Context"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
```

State restoration should preserve useful user context without unnecessarily storing transient or sensitive information.

# 🗁 State Restoration and Application Lifecycle

State restoration is closely related to application lifecycle management.

However, application lifecycle callbacks are not a reliable guarantee that the application will receive an opportunity to save state before termination.

### 🖆 Important Lifecycle Events

| Event | State Restoration Responsibility |
|---|---|
| Application launch | Load previously persisted state |
| Scene connection | Restore scene-specific interface state |
| Application becomes inactive | Preserve important transient changes |
| Scene enters background | Save relevant scene state |
| Application enters background | Persist outstanding application state |
| Application terminates | Do not rely exclusively on termination callbacks |

### 🖆 Important Distinction

Application suspension does not automatically destroy the application's memory.

However, the system may terminate a suspended process.

Therefore:

* In-memory state is temporary.
* Persisted state can survive process termination.
* Restoration must be designed explicitly.
* Important user changes should be saved before they are at risk of being lost.

# 🗁 UIKit State Restoration

UIKit provides state restoration mechanisms for restoring interface-related information.

The implementation depends on the application architecture and the components being restored.

### 🖆 Restoration Identifiers

UIKit views and view controllers can use restoration identifiers to identify interface elements during restoration.

Example:

```swift
import UIKit

class ProfileViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()

        restorationIdentifier = "ProfileViewController"
    }
}
```

A restoration identifier helps UIKit identify a component when restoring a view-controller hierarchy.

### 🖆 Restoration Identifier for Views

```swift
let searchField = UITextField()

searchField.restorationIdentifier = "SearchField"
```

Restoration identifiers should be unique within the relevant restoration hierarchy.

### 🖆 View Controller Restoration

UIKit supports restoration-related methods and protocols that allow an application to preserve and reconstruct interface state.

For example, a view controller can participate in state encoding:

```swift
import UIKit

class DocumentViewController: UIViewController {

    var documentID: String?

    override func encodeRestorableState(
        with coder: NSCoder
    ) {
        super.encodeRestorableState(with: coder)

        coder.encode(
            documentID,
            forKey: "documentID"
        )
    }

    override func decodeRestorableState(
        with coder: NSCoder
    ) {
        super.decodeRestorableState(with: coder)

        documentID = coder.decodeObject(
            forKey: "documentID"
        ) as? String
    }
}
```

The application must also configure the appropriate restoration architecture and ensure that the view-controller hierarchy can be reconstructed.

# 🗁 Scene-Based State Restoration

Modern UIKit applications commonly use scenes to manage individual application windows.

Each scene can maintain its own state.

This is particularly important for applications that support multiple windows on iPadOS.

### 🖆 UISceneSession

A `UISceneSession` represents the identity of a scene managed by the system.

It provides a place to associate persistent scene-specific information.

### 🖆 Scene Restoration Activity

UIKit can use `NSUserActivity` to describe a user activity that should be restored.

Example:

```swift
import UIKit

func createDocumentActivity(
    documentID: String
) -> NSUserActivity {

    let activity = NSUserActivity(
        activityType: "com.example.myapp.open-document"
    )

    activity.title = "Open Document"

    activity.userInfo = [
        "documentID": documentID
    ]

    activity.isEligibleForHandoff = true
    activity.isEligibleForSearch = true

    return activity
}
```

The activity contains enough information to identify the user's current task.

### 🖆 Restoring Scene Activity

An application can provide a scene delegate callback to handle restored activity.

```swift
import UIKit

class SceneDelegate: UIResponder, UIWindowSceneDelegate {

    func stateRestorationActivity(
        for scene: UIScene
    ) -> NSUserActivity? {

        return createDocumentActivity(
            documentID: "document-123"
        )
    }

    func scene(
        _ scene: UIScene,
        willConnectTo session: UISceneSession,
        options connectionOptions: UIScene.ConnectionOptions
    ) {
        if let activity = connectionOptions.userActivities.first {
            restoreActivity(activity)
        }
    }

    private func restoreActivity(_ activity: NSUserActivity) {
        guard let documentID =
            activity.userInfo?["documentID"] as? String else {
            return
        }

        print("Restore document: \(documentID)")
    }
}
```

A complete implementation should also handle the scene's restoration activity and any user activities delivered through the relevant scene lifecycle callbacks.

### 🖆 Multiple Scene State

Different scenes can represent different application contexts.

For example:

```text
Application
├── Scene A
│   ├── Document 101
│   └── Navigation State
├── Scene B
│   ├── Document 202
│   └── Navigation State
└── Scene C
    ├── Search Results
    └── Navigation State
```

Each scene should restore its own context rather than relying on one global interface state.

# 🗁 SwiftUI State Restoration

SwiftUI provides declarative state-management tools that help preserve interface context.

Two useful mechanisms are:

* `@SceneStorage`
* `@AppStorage`

They have different persistence scopes and purposes.

### 🖆 SceneStorage

`@SceneStorage` stores lightweight state associated with a particular scene.

It is useful for information such as:

* Selected navigation destination.
* Search text.
* Selected tab.
* Interface presentation state.
* Small pieces of scene-specific context.

Example:

```swift
import SwiftUI

struct SearchView: View {

    @SceneStorage("searchQuery")
    private var searchQuery = ""

    var body: some View {
        NavigationStack {
            TextField(
                "Search",
                text: $searchQuery
            )
            .padding()
            .navigationTitle("Search")
        }
    }
}
```

SwiftUI manages the restoration of scene storage values when the scene is restored.

The storage is intended for lightweight state, not large application datasets.

### 🖆 AppStorage

`@AppStorage` provides a SwiftUI interface to values stored in `UserDefaults`.

It is appropriate for application preferences that should persist across launches.

Example:

```swift
import SwiftUI

struct SettingsView: View {

    @AppStorage("darkModeEnabled")
    private var darkModeEnabled = false

    var body: some View {
        Toggle(
            "Dark Mode",
            isOn: $darkModeEnabled
        )
    }
}
```

The value is shared according to the application's UserDefaults configuration rather than being independently scoped to each scene.

### 🖆 SceneStorage vs AppStorage

| Feature | SceneStorage | AppStorage |
|---|---|---|
| Storage scope | Scene-specific | Application preferences |
| Main purpose | Restore interface context | Persist settings |
| Typical data | Search query, navigation state | Theme, preferences |
| Multiple scenes | Independent scene values | Shared application values |
| Backing behavior | Managed by SwiftUI | UserDefaults |

# 🗁 Navigation State Restoration

Navigation state is an important part of application restoration.

Users often expect to return to the same screen or navigation destination after reopening an application.

SwiftUI's `NavigationStack` supports data-driven navigation.

### 🖆 Define Navigation Routes

```swift
import SwiftUI

enum AppRoute: Hashable, Codable {
    case profile
    case settings
    case document(UUID)
}
```

The route model describes the navigation destinations that can be restored.

### 🖆 Store Navigation Path

```swift
import SwiftUI

struct ContentView: View {

    @SceneStorage("navigationPath")
    private var navigationData = Data()

    @State private var path: [AppRoute] = []

    var body: some View {
        NavigationStack(path: $path) {
            List {
                NavigationLink(
                    "Profile",
                    value: AppRoute.profile
                )

                NavigationLink(
                    "Settings",
                    value: AppRoute.settings
                )
            }
            .navigationDestination(
                for: AppRoute.self
            ) { route in
                switch route {
                case .profile:
                    Text("Profile")

                case .settings:
                    Text("Settings")

                case .document(let id):
                    Text("Document: \(id)")
                }
            }
        }
        .onAppear {
            restoreNavigation()
        }
        .onChange(of: path) {
            saveNavigation()
        }
    }

    private func saveNavigation() {
        do {
            navigationData = try JSONEncoder().encode(path)
        } catch {
            print("Navigation state could not be saved: \(error)")
        }
    }

    private func restoreNavigation() {
        do {
            path = try JSONDecoder().decode(
                [AppRoute].self,
                from: navigationData
            )
        } catch {
            path = []
        }
    }
}
```

This example demonstrates explicit navigation-path persistence. In production, restoration should also validate saved destinations and ensure referenced resources still exist.

# 🗁 Form and User Input Restoration

Applications often contain forms and workflows where users enter information over time.

Losing this information can create a poor user experience.

### 🖆 Example Form State

```swift
import SwiftUI

struct RegistrationView: View {

    @SceneStorage("registrationName")
    private var name = ""

    @SceneStorage("registrationEmail")
    private var email = ""

    var body: some View {
        Form {
            TextField("Name", text: $name)

            TextField("Email", text: $email)
                .keyboardType(.emailAddress)
        }
        .navigationTitle("Registration")
    }
}
```

This example is suitable for lightweight, non-sensitive form values.

For more substantial workflows, persist drafts in an appropriate data store.

### 🖆 Form Restoration Considerations

* Save important changes promptly.
* Validate restored values.
* Restore the correct workflow step.
* Avoid restoring expired or invalid data.
* Do not store passwords or authentication secrets in ordinary scene storage.
* Provide a way to discard incomplete drafts.

# 🗁 Document-Based State Restoration

Document-oriented applications should preserve the identity of the document currently being edited.

Examples include:

* Text editors.
* Drawing applications.
* Spreadsheet applications.
* PDF readers.
* Note-taking applications.

### 🖆 Document Restoration Strategy

Instead of storing the entire document inside restoration metadata, store a stable document identifier or location.

The application can then retrieve the document from persistent storage.

```swift
import SwiftUI

struct DocumentView: View {

    @SceneStorage("activeDocumentID")
    private var activeDocumentID = ""

    var body: some View {
        VStack {
            Text("Active Document")

            Text(activeDocumentID)
        }
        .onAppear {
            if activeDocumentID.isEmpty {
                activeDocumentID = UUID().uuidString
            }
        }
    }
}
```

A production document application should validate document access, handle missing files, and coordinate document updates where necessary.

# 🗁 Persisting Application Data

State restoration and data persistence are related but distinct responsibilities.

State restoration preserves the user's interaction context, while data persistence preserves application information.

### 🖆 Common Persistence Options

| Technology | Appropriate Data |
|---|---|
| UserDefaults | Small preferences |
| SceneStorage | Lightweight scene state |
| AppStorage | SwiftUI application preferences |
| SwiftData | Structured persistent models |
| Core Data | Object graph persistence |
| SQLite | Relational records |
| FileManager | Documents and files |
| Keychain | Credentials and secrets |

### 🖆 Restoration Data Flow

```mermaid
flowchart TD
    A["Application State"]
    B["Classify Data"]
    C["Scene-Specific State"]
    D["Application Preferences"]
    E["Structured Application Data"]
    F["Sensitive Credentials"]
    G["SceneStorage"]
    H["UserDefaults"]
    I["SwiftData or Core Data"]
    J["Keychain"]

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    C --> G
    D --> H
    E --> I
    F --> J
```

Choose storage according to data size, lifetime, security requirements, and sharing requirements.

# 🗁 State Restoration Security

Restored state must be treated as persisted application data.

Applications should not assume that previously saved state remains valid forever.

### 🖆 Security Considerations

* Avoid storing authentication secrets in restoration metadata.
* Validate restored identifiers.
* Verify access permissions before reopening resources.
* Avoid restoring sensitive information on inappropriate screens.
* Protect confidential files using suitable Data Protection settings.
* Clear invalid or expired state.
* Handle account changes and logout correctly.

### 🖆 Authentication Restoration

A restored navigation destination should not automatically bypass authentication.

For example, an application may remember that the user was viewing a protected document, but it should still verify that the user is authorized to access it.

```mermaid
flowchart TD
    A["Restore Protected Destination"]
    B["Check Authentication State"]
    C{"Authenticated?"}
    D["Verify Resource Authorization"]
    E{"Access Allowed?"}
    F["Open Destination"]
    G["Show Login Screen"]
    H["Show Access Denied"]

    A --> B
    B --> C
    C -->|Yes| D
    C -->|No| G
    D --> E
    E -->|Yes| F
    E -->|No| H
```

# 🗁 Restoration Failure Handling

Restoration can fail for several reasons.

For example:

* A saved document no longer exists.
* A database migration changes the data structure.
* A navigation destination is no longer supported.
* A user signs out.
* A scene restoration identifier becomes invalid.
* A persisted value cannot be decoded.

### 🖆 Recovery Strategies

| Failure | Recommended Handling |
|---|---|
| Missing document | Show an appropriate unavailable state |
| Invalid navigation path | Return to a valid destination |
| Corrupted state | Discard invalid state and use defaults |
| Expired authentication | Require authentication |
| Deleted account data | Clear related restoration information |
| Unsupported state version | Migrate or reset saved state |

### 🖆 Versioned Restoration Data

For custom restoration data, versioning can help applications handle changes in data structures.

```swift
struct SavedApplicationState: Codable {
    var version: Int
    var selectedTab: Int
    var searchQuery: String
}
```

When decoding saved state, validate its version and migrate or reset it when necessary.

# 🗁 Testing State Restoration

State restoration should be tested under realistic application lifecycle conditions.

### 🖆 Important Test Scenarios

| Scenario | Expected Result |
|---|---|
| Move application to background | Important state is saved |
| Return to foreground | Current interface remains consistent |
| Terminate and relaunch | Persisted state is restored |
| Open multiple scenes | Each scene restores its own context |
| Delete an open document | Application handles missing resource |
| Sign out | Protected restoration state is cleared or revalidated |
| Update application version | Older state is migrated or safely reset |
| Corrupt saved data | Application recovers without crashing |

### 🖆 Testing with Xcode

Useful techniques include:

* Set breakpoints in restoration callbacks.
* Inspect scene sessions.
* Monitor persistence operations.
* Test on a physical device.
* Simulate background and foreground transitions.
* Verify behavior after process termination.
* Test restoration after application updates.

Remember that suspending an application and terminating its process are different operations. A proper restoration test must verify that persisted state can be recovered without relying on the original process remaining alive.

# 🗁 Best Practices

### 🖆 State Design

* Preserve only meaningful user context.
* Keep restoration data small.
* Separate scene state from application preferences.
* Use stable identifiers for documents and resources.
* Avoid persisting unnecessary transient interface details.

### 🖆 Persistence

* Save important changes promptly.
* Use appropriate storage technologies.
* Validate data during restoration.
* Version custom serialized state.
* Handle persistence failures gracefully.

### 🖆 User Experience

* Restore the user's previous workflow where appropriate.
* Avoid unexpected navigation changes.
* Handle deleted or unavailable resources.
* Preserve independent scene contexts.
* Provide clear recovery behavior.

### 🖆 Security

* Do not store credentials in ordinary restoration data.
* Revalidate authentication and authorization.
* Protect sensitive application resources.
* Clear user-specific state after logout when appropriate.

# 🗁 Practical Exercises

### 🖆 Exercise: Restore a Search Screen

Create a SwiftUI search screen.

Persist:

* Search query.
* Selected filter.
* Current navigation destination.

Move the application to the background and verify that the scene restores correctly.

### 🖆 Exercise: Restore Navigation

Create a `NavigationStack` with multiple destinations.

Serialize the navigation path and restore it after restarting the application.

### 🖆 Exercise: Restore a Document

Create a document editor.

Persist the document identifier and retrieve the document when the application is reopened.

Handle missing or deleted documents.

### 🖆 Exercise: Multiple Scene Restoration

Create an application that supports multiple windows.

Open different documents in different scenes and verify that each scene restores its own document.

### 🖆 Exercise: Restoration Security

Create a protected screen that requires authentication.

Verify that restoring the screen does not bypass authentication or resource authorization.

# 🗁 Summary

iOS state restoration preserves meaningful application and interface context across lifecycle transitions and process termination.

Important concepts include:

* Application state and restoration.
* UIKit restoration identifiers.
* View-controller state encoding and decoding.
* Scene-based restoration.
* `NSUserActivity`.
* SwiftUI `SceneStorage`.
* SwiftUI `AppStorage`.
* Navigation state persistence.
* Document restoration.
* Data persistence and storage selection.
* Restoration security.
* Failure handling and testing.

A reliable restoration system preserves useful user context, validates restored information, and reconstructs the interface without depending on the original application process remaining alive.

# 🗁 Further Learning

* UIKit State Restoration: <https://developer.apple.com/documentation/uikit/view_controllers/restoring_your_app_s_state>
* UISceneSession: <https://developer.apple.com/documentation/uikit/uiscenesession>
* NSUserActivity: <https://developer.apple.com/documentation/foundation/nsuseractivity>
* SwiftUI SceneStorage: <https://developer.apple.com/documentation/swiftui/scenestorage>
* SwiftUI AppStorage: <https://developer.apple.com/documentation/swiftui/appstorage>
* NavigationStack: <https://developer.apple.com/documentation/swiftui/navigationstack>
* Human Interface Guidelines: <https://developer.apple.com/design/human-interface-guidelines>
