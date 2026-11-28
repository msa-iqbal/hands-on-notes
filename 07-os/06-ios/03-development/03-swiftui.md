# SwiftUI

SwiftUI is Apple's declarative user interface framework for building applications across Apple platforms, including iOS, iPadOS, macOS, watchOS, tvOS, and visionOS.

It allows developers to describe application interfaces using Swift code. Instead of manually managing every interface update, developers define how the interface should appear for a particular application state. SwiftUI updates the rendered interface when relevant state changes.

SwiftUI integrates with other Apple frameworks, supports reusable components, and provides tools for previews, animations, navigation, accessibility, and data-driven interfaces.

# 🗁 SwiftUI Architecture

SwiftUI uses a declarative programming model.

Developers describe the desired interface, while the framework manages the process of updating the rendered interface in response to changes.

### 🖆 Declarative UI Model

In an imperative interface, developers explicitly perform operations to update interface elements.

In a declarative interface, developers describe the expected interface for the current state.

```mermaid id="gq5n2s"
flowchart TD
    A["Application State"]
    B["SwiftUI View Description"]
    C["SwiftUI Rendering System"]
    D["Rendered Interface"]
    E["State Changes"]

    A --> B
    B --> C
    C --> D
    E --> A
    D --> E
```

### 🖆 SwiftUI Application Structure

A SwiftUI application commonly contains:

| Component | Responsibility |
|---|---|
| App | Defines the application entry point |
| Scene | Defines a user-interface scene |
| View | Describes a portion of the interface |
| State | Stores mutable interface state |
| ViewModel | Holds presentation logic when using a suitable architecture |
| Model | Represents application data |
| Modifier | Configures the appearance or behavior of a view |

### 🖆 Basic SwiftUI Application

```swift
import SwiftUI

@main
struct NotesApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

The `@main` attribute identifies the application entry point.

`WindowGroup` defines a scene that presents the application's interface.

# 🗁 Views

A SwiftUI view describes a portion of an application interface.

Views conform to the `View` protocol and provide a `body` property.

### 🖆 Creating a View

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Text("Hello, SwiftUI!")
    }
}
```

### 🖆 View Composition

SwiftUI interfaces are constructed by composing smaller views.

```swift
import SwiftUI

struct ProfileView: View {
    var body: some View {
        VStack {
            Text("Muhammad Iqbal")
                .font(.title)

            Text("Software Engineer")
                .font(.subheadline)

            Text("Learning SwiftUI")
                .foregroundStyle(.secondary)
        }
        .padding()
    }
}
```

### 🖆 Reusable Views

Reusable views help separate interface responsibilities.

```swift
import SwiftUI

struct ProfileHeader: View {
    let name: String
    let role: String

    var body: some View {
        VStack(alignment: .leading) {
            Text(name)
                .font(.title)

            Text(role)
                .foregroundStyle(.secondary)
        }
    }
}

struct ContentView: View {
    var body: some View {
        ProfileHeader(
            name: "Ali",
            role: "Developer"
        )
        .padding()
    }
}
```

# 🗁 Basic Interface Components

SwiftUI provides built-in views for displaying text, images, controls, and other interface elements.

### 🖆 Text

`Text` displays textual content.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack {
            Text("Welcome")
                .font(.largeTitle)

            Text("Learn SwiftUI")
                .font(.body)

            Text("Application Information")
                .foregroundStyle(.secondary)
        }
    }
}
```

### 🖆 Image

`Image` displays images from asset catalogs, system symbols, or other supported sources.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack {
            Image(systemName: "swift")
                .font(.system(size: 60))

            Image("AppLogo")
                .resizable()
                .scaledToFit()
                .frame(width: 120, height: 120)
        }
    }
}
```

### 🖆 Button

`Button` responds to user interaction.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Button("Save") {
            print("Save button tapped")
        }
    }
}
```

### 🖆 Label

`Label` combines an icon and text.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Label(
            "Settings",
            systemImage: "gear"
        )
    }
}
```

### 🖆 ProgressView

`ProgressView` displays task progress.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack {
            ProgressView()

            ProgressView(value: 0.65)
        }
        .padding()
    }
}
```

# 🗁 Layout Containers

SwiftUI provides layout containers that arrange child views.

### 🖆 VStack

`VStack` arranges views vertically.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack {
            Text("First")
            Text("Second")
            Text("Third")
        }
    }
}
```

### 🖆 HStack

`HStack` arranges views horizontally.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        HStack {
            Image(systemName: "person")

            Text("User Profile")
        }
    }
}
```

### 🖆 ZStack

`ZStack` layers views on top of one another.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        ZStack {
            Color.blue

            Text("Welcome")
                .foregroundStyle(.white)
                .font(.largeTitle)
        }
        .frame(height: 200)
    }
}
```

### 🖆 LazyVStack

`LazyVStack` creates child views as needed for display.

```swift
import SwiftUI

struct ContentView: View {
    let items = Array(1...100)

    var body: some View {
        ScrollView {
            LazyVStack {
                ForEach(items, id: \.self) { item in
                    Text("Item \(item)")
                        .frame(maxWidth: .infinity)
                        .padding()
                }
            }
        }
    }
}
```

### 🖆 LazyHStack

`LazyHStack` lazily creates horizontally arranged child views.

```swift
import SwiftUI

struct ContentView: View {
    let items = Array(1...20)

    var body: some View {
        ScrollView(.horizontal) {
            LazyHStack {
                ForEach(items, id: \.self) { item in
                    Text("Item \(item)")
                        .padding()
                }
            }
        }
    }
}
```

### 🖆 LazyVGrid

`LazyVGrid` displays content in a lazily created vertical grid.

```swift
import SwiftUI

struct ContentView: View {
    let columns = [
        GridItem(.flexible()),
        GridItem(.flexible())
    ]

    let items = Array(1...20)

    var body: some View {
        ScrollView {
            LazyVGrid(columns: columns) {
                ForEach(items, id: \.self) { item in
                    Text("Item \(item)")
                        .frame(maxWidth: .infinity)
                        .padding()
                        .background(.blue.opacity(0.1))
                }
            }
        }
    }
}
```

### 🖆 ScrollView

`ScrollView` provides a scrollable content region.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        ScrollView {
            VStack(spacing: 16) {
                ForEach(1...30, id: \.self) { number in
                    Text("Row \(number)")
                        .frame(maxWidth: .infinity)
                        .padding()
                }
            }
        }
    }
}
```

# 🗁 View Modifiers

View modifiers configure appearance, layout, and behavior.

Modifiers return modified views and can be chained.

### 🖆 Common Modifiers

| Modifier | Purpose |
|---|---|
| `padding()` | Adds internal spacing around a view |
| `frame()` | Controls layout dimensions and alignment |
| `background()` | Adds a background |
| `foregroundStyle()` | Configures foreground styling |
| `font()` | Sets text or symbol font |
| `cornerRadius()` | Applies rounded corners |
| `clipShape()` | Clips content to a shape |
| `overlay()` | Places another view over a view |
| `opacity()` | Controls transparency |
| `shadow()` | Adds a shadow |
| `rotationEffect()` | Rotates a view |
| `scaleEffect()` | Scales a view |

### 🖆 Applying Modifiers

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Text("SwiftUI")
            .font(.largeTitle)
            .foregroundStyle(.white)
            .padding()
            .background(.blue)
            .clipShape(
                RoundedRectangle(cornerRadius: 12)
            )
    }
}
```

### 🖆 Modifier Order

Modifier order matters because each modifier can wrap or transform the result of the previous modifier.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack {
            Text("First")
                .padding()
                .background(.blue.opacity(0.2))

            Text("Second")
                .background(.blue.opacity(0.2))
                .padding()
        }
    }
}
```

The two views can produce different layouts because the background is applied at different stages.

# 🗁 State Management

SwiftUI uses property wrappers and related mechanisms to manage state and data dependencies.

When relevant state changes, SwiftUI reevaluates the affected view descriptions and updates the rendered interface as needed.

### 🖆 @State

`@State` stores mutable state owned by a view.

```swift
import SwiftUI

struct CounterView: View {
    @State private var count = 0

    var body: some View {
        VStack {
            Text("Count: \(count)")

            Button("Increment") {
                count += 1
            }
        }
    }
}
```

Use `@State` for local view state.

### 🖆 @Binding

`@Binding` provides a two-way connection to state owned elsewhere.

```swift
import SwiftUI

struct ParentView: View {
    @State private var username = ""

    var body: some View {
        UsernameEditor(username: $username)
    }
}

struct UsernameEditor: View {
    @Binding var username: String

    var body: some View {
        TextField("Username", text: $username)
            .textFieldStyle(.roundedBorder)
            .padding()
    }
}
```

The child view can read and update the value without owning its storage.

### 🖆 @Observable

The Observation framework supports observable reference types.

```swift
import Observation
import SwiftUI

@Observable
final class UserModel {
    var username = "Ali"
    var isLoggedIn = false
}

struct ContentView: View {
    @State private var user = UserModel()

    var body: some View {
        VStack {
            Text(user.username)

            Button("Update") {
                user.username = "Sara"
            }
        }
    }
}
```

`@Observable` enables property-level observation for supported observable types.

### 🖆 @Environment

`@Environment` reads values provided by the surrounding view hierarchy.

```swift
import SwiftUI

struct ContentView: View {
    @Environment(\.colorScheme) private var colorScheme

    var body: some View {
        Text(
            colorScheme == .dark
                ? "Dark Mode"
                : "Light Mode"
        )
    }
}
```

### 🖆 @EnvironmentObject

`@EnvironmentObject` provides access to an observable object supplied by an ancestor.

```swift
import SwiftUI

final class AppSettings: ObservableObject {
    @Published var username = "Guest"
}

struct RootView: View {
    @StateObject private var settings = AppSettings()

    var body: some View {
        ProfileView()
            .environmentObject(settings)
    }
}

struct ProfileView: View {
    @EnvironmentObject private var settings: AppSettings

    var body: some View {
        Text("Welcome, \(settings.username)")
    }
}
```

The required environment object must be supplied by an ancestor. Otherwise, accessing it can cause a runtime failure.

### 🖆 @StateObject

`@StateObject` creates and manages the lifetime of an `ObservableObject` owned by a view.

```swift
import SwiftUI

final class CounterModel: ObservableObject {
    @Published var count = 0

    func increment() {
        count += 1
    }
}

struct CounterView: View {
    @StateObject private var model = CounterModel()

    var body: some View {
        VStack {
            Text("Count: \(model.count)")

            Button("Increment") {
                model.increment()
            }
        }
    }
}
```

For new code, consider the Observation framework when the deployment target and architecture support it.

### 🖆 @ObservedObject

`@ObservedObject` observes an `ObservableObject` owned elsewhere.

```swift
import SwiftUI

final class ProfileModel: ObservableObject {
    @Published var name = "Ali"
}

struct ProfileView: View {
    @ObservedObject var model: ProfileModel

    var body: some View {
        Text(model.name)
    }
}
```

### 🖆 State Ownership Overview

| Mechanism | Main Purpose |
|---|---|
| `@State` | View-owned mutable state |
| `@Binding` | Access to state owned by another view |
| `@Observable` | Makes a model observable |
| `@Environment` | Reads values from the environment |
| `@EnvironmentObject` | Reads a shared observable object |
| `@StateObject` | Owns an `ObservableObject` instance |
| `@ObservedObject` | Observes an externally owned `ObservableObject` |

# 🗁 Input Controls

SwiftUI provides controls for collecting user input.

### 🖆 TextField

`TextField` collects text input.

```swift
import SwiftUI

struct ContentView: View {
    @State private var username = ""

    var body: some View {
        TextField("Enter username", text: $username)
            .textFieldStyle(.roundedBorder)
            .padding()
    }
}
```

### 🖆 SecureField

`SecureField` collects sensitive text such as passwords.

```swift
import SwiftUI

struct LoginView: View {
    @State private var password = ""

    var body: some View {
        SecureField("Password", text: $password)
            .textFieldStyle(.roundedBorder)
            .padding()
    }
}
```

### 🖆 Toggle

`Toggle` represents a Boolean setting.

```swift
import SwiftUI

struct ContentView: View {
    @State private var notificationsEnabled = true

    var body: some View {
        Toggle(
            "Notifications",
            isOn: $notificationsEnabled
        )
        .padding()
    }
}
```

### 🖆 Slider

`Slider` allows users to select a value from a range.

```swift
import SwiftUI

struct ContentView: View {
    @State private var volume = 0.5

    var body: some View {
        VStack {
            Slider(value: $volume, in: 0...1)

            Text("Volume: \(volume)")
        }
        .padding()
    }
}
```

### 🖆 Picker

`Picker` allows users to select an option.

```swift
import SwiftUI

struct ContentView: View {
    @State private var selectedLanguage = "Swift"

    private let languages = [
        "Swift",
        "Kotlin",
        "Java"
    ]

    var body: some View {
        Picker(
            "Language",
            selection: $selectedLanguage
        ) {
            ForEach(languages, id: \.self) { language in
                Text(language)
            }
        }
    }
}
```

### 🖆 DatePicker

`DatePicker` collects date and time information.

```swift
import SwiftUI

struct ContentView: View {
    @State private var selectedDate = Date()

    var body: some View {
        DatePicker(
            "Select Date",
            selection: $selectedDate,
            displayedComponents: .date
        )
        .padding()
    }
}
```

# 🗁 Lists and Data Presentation

SwiftUI provides list-oriented views for displaying collections of data.

### 🖆 List

`List` displays rows in a scrollable list.

```swift
import SwiftUI

struct ContentView: View {
    let names = [
        "Ali",
        "Sara",
        "John"
    ]

    var body: some View {
        List(names, id: \.self) { name in
            Text(name)
        }
    }
}
```

### 🖆 Identifiable Data

The `Identifiable` protocol provides stable identity for data elements.

```swift
import SwiftUI

struct User: Identifiable {
    let id: UUID
    let name: String

    init(name: String) {
        self.id = UUID()
        self.name = name
    }
}

struct ContentView: View {
    let users = [
        User(name: "Ali"),
        User(name: "Sara"),
        User(name: "John")
    ]

    var body: some View {
        List(users) { user in
            Text(user.name)
        }
    }
}
```

### 🖆 ForEach

`ForEach` creates views from a collection of identifiable data or an explicitly identified collection.

```swift
import SwiftUI

struct ContentView: View {
    let numbers = [10, 20, 30]

    var body: some View {
        VStack {
            ForEach(numbers, id: \.self) { number in
                Text("Value: \(number)")
            }
        }
    }
}
```

Stable identifiers are important when collection elements can be inserted, removed, or reordered.

# 🗁 Navigation

SwiftUI provides navigation containers for moving between application screens.

### 🖆 NavigationStack

`NavigationStack` provides stack-based navigation.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        NavigationStack {
            NavigationLink(
                "Open Profile",
                destination: ProfileView()
            )
            .navigationTitle("Home")
        }
    }
}

struct ProfileView: View {
    var body: some View {
        Text("User Profile")
            .navigationTitle("Profile")
    }
}
```

### 🖆 Navigation Destination

A navigation destination can be registered for a data type.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        NavigationStack {
            List {
                NavigationLink(
                    "User 1",
                    value: 1
                )

                NavigationLink(
                    "User 2",
                    value: 2
                )
            }
            .navigationDestination(for: Int.self) { id in
                Text("User ID: \(id)")
            }
            .navigationTitle("Users")
        }
    }
}
```

### 🖆 Programmatic Navigation

A navigation path can control the navigation stack.

```swift
import SwiftUI

struct ContentView: View {
    @State private var path: [Int] = []

    var body: some View {
        NavigationStack(path: $path) {
            VStack {
                Button("Open User 10") {
                    path.append(10)
                }

                Button("Open User 20") {
                    path.append(20)
                }
            }
            .navigationDestination(for: Int.self) { id in
                Text("User ID: \(id)")
            }
            .navigationTitle("Home")
        }
    }
}
```

### 🖆 Sheet Presentation

A sheet presents content modally.

```swift
import SwiftUI

struct ContentView: View {
    @State private var showSettings = false

    var body: some View {
        Button("Open Settings") {
            showSettings = true
        }
        .sheet(isPresented: $showSettings) {
            SettingsView()
        }
    }
}

struct SettingsView: View {
    var body: some View {
        Text("Settings")
            .padding()
    }
}
```

# 🗁 View Lifecycle

SwiftUI views are value types that describe interface content.

The lifetime of a view value is not the same as the lifetime of the underlying application data or persistent state.

### 🖆 onAppear and onDisappear

These modifiers execute closures when a view appears or disappears within the interface hierarchy.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Text("Welcome")
            .onAppear {
                print("View appeared")
            }
            .onDisappear {
                print("View disappeared")
            }
    }
}
```

These callbacks should not be treated as exact indicators of application foreground or background transitions.

### 🖆 task Modifier

The `task` modifier runs asynchronous work associated with a view's lifecycle.

```swift
import SwiftUI

struct ContentView: View {
    @State private var message = "Loading..."

    var body: some View {
        Text(message)
            .task {
                try? await Task.sleep(
                    for: .seconds(2)
                )

                message = "Loaded"
            }
    }
}
```

SwiftUI can cancel lifecycle-associated tasks when the view disappears or when task identity changes.

# 🗁 Animations and Transitions

SwiftUI supports declarative animation through state changes and animation modifiers.

### 🖆 Basic Animation

```swift
import SwiftUI

struct ContentView: View {
    @State private var expanded = false

    var body: some View {
        VStack {
            RoundedRectangle(cornerRadius: 12)
                .fill(.blue)
                .frame(
                    width: expanded ? 200 : 100,
                    height: expanded ? 200 : 100
                )

            Button("Animate") {
                withAnimation(.easeInOut(duration: 0.4)) {
                    expanded.toggle()
                }
            }
        }
    }
}
```

### 🖆 Animation Modifier

```swift
import SwiftUI

struct ContentView: View {
    @State private var selected = false

    var body: some View {
        Circle()
            .fill(selected ? .green : .blue)
            .frame(
                width: selected ? 150 : 100,
                height: selected ? 150 : 100
            )
            .animation(
                .spring(),
                value: selected
            )
            .onTapGesture {
                selected.toggle()
            }
    }
}
```

### 🖆 Transitions

Transitions define how views enter or leave the interface hierarchy.

```swift
import SwiftUI

struct ContentView: View {
    @State private var showMessage = false

    var body: some View {
        VStack {
            Button("Toggle Message") {
                withAnimation {
                    showMessage.toggle()
                }
            }

            if showMessage {
                Text("Hello, SwiftUI!")
                    .transition(.opacity)
            }
        }
    }
}
```

# 🗁 Gestures

SwiftUI provides gesture recognizers for touch interactions.

### 🖆 Tap Gesture

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Text("Tap Me")
            .onTapGesture {
                print("Tapped")
            }
    }
}
```

### 🖆 Long Press Gesture

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Text("Press and Hold")
            .onLongPressGesture {
                print("Long press detected")
            }
    }
}
```

### 🖆 Drag Gesture

```swift
import SwiftUI

struct ContentView: View {
    @State private var offset = CGSize.zero

    var body: some View {
        Circle()
            .fill(.blue)
            .frame(width: 100, height: 100)
            .offset(offset)
            .gesture(
                DragGesture()
                    .onChanged { value in
                        offset = value.translation
                    }
                    .onEnded { _ in
                        withAnimation {
                            offset = .zero
                        }
                    }
            )
    }
}
```

# 🗁 Styling and Theming

SwiftUI provides styling APIs for creating consistent application interfaces.

### 🖆 Color and Typography

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack {
            Text("Dashboard")
                .font(.largeTitle)
                .fontWeight(.bold)

            Text("Application overview")
                .font(.subheadline)
                .foregroundStyle(.secondary)
        }
        .padding()
    }
}
```

### 🖆 Shapes

SwiftUI provides built-in shapes such as:

* Rectangle
* RoundedRectangle
* Circle
* Ellipse
* Capsule

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack(spacing: 16) {
            Circle()
                .fill(.blue)
                .frame(width: 80, height: 80)

            RoundedRectangle(cornerRadius: 16)
                .fill(.green)
                .frame(height: 80)

            Capsule()
                .fill(.orange)
                .frame(height: 40)
        }
        .padding()
    }
}
```

### 🖆 Dark Mode Support

SwiftUI can respond to the system color scheme.

```swift
import SwiftUI

struct ContentView: View {
    @Environment(\.colorScheme) private var colorScheme

    var body: some View {
        Text("Current Appearance")
            .foregroundStyle(
                colorScheme == .dark ? .white : .black
            )
    }
}
```

Prefer semantic system colors and adaptive assets where possible.

# 🗁 Accessibility

SwiftUI provides accessibility modifiers for making interfaces usable with assistive technologies.

### 🖆 Accessibility Labels

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Image(systemName: "person.crop.circle")
            .accessibilityLabel("User profile")
    }
}
```

### 🖆 Accessibility Hints

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Button("Delete") {
            print("Delete requested")
        }
        .accessibilityHint("Deletes the selected document")
    }
}
```

### 🖆 Accessibility Best Practices

* Provide meaningful accessibility labels.
* Use semantic controls.
* Support Dynamic Type.
* Maintain sufficient color contrast.
* Avoid communicating information through color alone.
* Test interfaces with VoiceOver.
* Group related accessibility elements appropriately.

# 🗁 SwiftUI Previews

Previews allow developers to inspect SwiftUI views in Xcode without repeatedly launching the complete application.

### 🖆 Basic Preview

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Text("Preview Example")
    }
}

#Preview {
    ContentView()
}
```

### 🖆 Preview with Different Configurations

```swift
import SwiftUI

#Preview("Light Appearance") {
    ContentView()
        .preferredColorScheme(.light)
}

#Preview("Dark Appearance") {
    ContentView()
        .preferredColorScheme(.dark)
}
```

Previews help developers evaluate layout, styling, and interface variations during development.

# 🗁 SwiftUI and UIKit Integration

SwiftUI and UIKit can be used together.

This is useful when an application needs an existing UIKit component or functionality that is not directly available through SwiftUI.

### 🖆 Using UIKit Views in SwiftUI

`UIViewRepresentable` allows a UIKit view to be embedded inside SwiftUI.

```swift
import SwiftUI
import UIKit

struct CustomLabel: UIViewRepresentable {
    func makeUIView(context: Context) -> UILabel {
        let label = UILabel()

        label.text = "UIKit inside SwiftUI"
        label.textAlignment = .center

        return label
    }

    func updateUIView(
        _ uiView: UILabel,
        context: Context
    ) {
        uiView.text = "Updated UIKit Label"
    }
}
```

### 🖆 Using SwiftUI in UIKit

`UIHostingController` embeds SwiftUI content inside a UIKit application.

```swift
import SwiftUI
import UIKit

struct GreetingView: View {
    var body: some View {
        Text("Hello from SwiftUI")
    }
}

let hostingController = UIHostingController(
    rootView: GreetingView()
)
```

# 🗁 SwiftUI Application Architecture

SwiftUI does not require a single application architecture.

Developers can choose an architecture according to application complexity and maintainability requirements.

### 🖆 Model-View Architecture

A simple application can separate data models and interface views.

```mermaid id="u8h73m"
flowchart TD
    A["Model"]
    B["SwiftUI View"]
    C["User Interaction"]
    D["State Update"]
    E["Updated Interface"]

    A --> B
    B --> C
    C --> D
    D --> A
    D --> E
```

### 🖆 MVVM Architecture

Model-View-ViewModel separates presentation logic from the interface.

```mermaid id="sv4g1k"
flowchart TD
    A["SwiftUI View"]
    B["ViewModel"]
    C["Model"]
    D["Repository or Service"]
    E["External Data Source"]

    A --> B
    B --> C
    B --> D
    D --> E
    E --> D
    D --> B
    B --> A
```

### 🖆 Example MVVM Structure

```text
NotesApp/
├── App/
│   └── NotesApp.swift
├── Models/
│   └── Note.swift
├── Views/
│   └── NotesView.swift
├── ViewModels/
│   └── NotesViewModel.swift
└── Services/
    └── NotesService.swift
```

### 🖆 Model Example

```swift
import Foundation

struct Note: Identifiable {
    let id: UUID
    var title: String
    var content: String

    init(
        id: UUID = UUID(),
        title: String,
        content: String
    ) {
        self.id = id
        self.title = title
        self.content = content
    }
}
```

### 🖆 ViewModel Example

```swift
import Foundation
import Observation

@Observable
final class NotesViewModel {
    private(set) var notes: [Note] = []

    func addNote(title: String, content: String) {
        let note = Note(
            title: title,
            content: content
        )

        notes.append(note)
    }

    func deleteNote(id: UUID) {
        notes.removeAll { $0.id == id }
    }
}
```

### 🖆 View Example

```swift
import SwiftUI

struct NotesView: View {
    @State private var viewModel = NotesViewModel()

    var body: some View {
        NavigationStack {
            List(viewModel.notes) { note in
                VStack(alignment: .leading) {
                    Text(note.title)
                        .font(.headline)

                    Text(note.content)
                        .foregroundStyle(.secondary)
                }
            }
            .navigationTitle("Notes")
            .toolbar {
                Button("Add Sample") {
                    viewModel.addNote(
                        title: "New Note",
                        content: "SwiftUI example"
                    )
                }
            }
        }
    }
}
```

# 🗁 SwiftUI Performance

Efficient SwiftUI applications require careful management of view identity, state, data, and rendering work.

### 🖆 Performance Considerations

* Keep view bodies focused and readable.
* Extract reusable views when appropriate.
* Use stable identifiers for dynamic collections.
* Prefer lazy containers for large scrolling collections.
* Avoid expensive computations during frequent view updates.
* Keep long-running work out of synchronous view construction.
* Use appropriate task cancellation.
* Avoid unnecessary state ownership.
* Profile before optimizing.
* Use Instruments to investigate performance problems.

### 🖆 View Update Concept

```mermaid id="7e4p0z"
flowchart TD
    A["State Changes"]
    B["Affected View Dependencies"]
    C["View Body Reevaluated"]
    D["Updated View Description"]
    E["Rendering Update"]

    A --> B
    B --> C
    C --> D
    D --> E
```

SwiftUI manages rendering internally. Developers should focus on correct state ownership and efficient view descriptions rather than manually updating interface elements.

# 🗁 Common SwiftUI Problems

| Problem | Possible Cause | Resolution |
|---|---|---|
| View does not update | Incorrect state ownership or observation | Use an appropriate state mechanism |
| Unexpected view recreation | Unstable identity | Use stable identifiers |
| Navigation fails | Incorrect navigation state or destination registration | Review navigation configuration |
| Environment object missing | Required object was not injected | Provide it from an ancestor |
| Preview fails | Build or preview configuration issue | Inspect Xcode diagnostics |
| Layout overflows | Incorrect sizing or constraints | Review layout containers and frames |
| Animation does not run | State change is not associated with animation | Use an appropriate animation modifier |
| Scrolling performance is poor | Expensive row construction or unstable identity | Profile and optimize collection rendering |
| Memory usage increases | Retained objects or closure capture cycles | Inspect ownership and memory allocations |

# 🗁 SwiftUI Best Practices

### 🖆 Interface Design

* Prefer small reusable views.
* Use semantic system components.
* Keep layout declarations readable.
* Use adaptive layouts.
* Support different screen sizes.
* Follow platform interaction conventions.

### 🖆 State Management

* Keep state close to the views that own it.
* Use bindings for shared editable values.
* Avoid unnecessary duplicated state.
* Use Observation or `ObservableObject` according to project requirements.
* Use environment values for suitable shared dependencies.
* Separate business logic from presentation code.

### 🖆 Application Quality

* Support accessibility.
* Handle loading and error states.
* Use stable identity for dynamic content.
* Test navigation flows.
* Profile large lists and complex interfaces.
* Use previews to validate interface variations.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Counter Application

Create an application with:

* Increment button.
* Decrement button.
* Reset button.
* Current count display.

Use `@State` to manage the counter.

### 🖆 Exercise: Build a Login Interface

Create a login screen with:

* Username field.
* Password field.
* Login button.
* Input validation.
* Error message.

Use bindings and state management appropriately.

### 🖆 Exercise: Build a Notes List

Create a notes application that supports:

* Displaying notes.
* Adding notes.
* Editing notes.
* Deleting notes.
* Navigating to note details.

Use reusable views and identifiable data.

### 🖆 Exercise: Implement MVVM

Separate a sample application into:

* Models.
* Views.
* ViewModels.
* Services.

Keep data operations outside the view implementation.

### 🖆 Exercise: Practice Navigation

Create an application with:

* Home screen.
* Profile screen.
* Settings screen.
* Detail screen.
* Modal presentation.

Use `NavigationStack` and sheet presentation.

### 🖆 Exercise: Profile Performance

Create a scrolling list with a large dataset.

Use Instruments to investigate:

* CPU utilization.
* Memory allocations.
* Rendering performance.
* Expensive view updates.

# 🗁 Summary

SwiftUI is a declarative framework for building user interfaces across Apple platforms.

Important concepts include:

* SwiftUI application architecture.
* Views and view composition.
* Layout containers and modifiers.
* State management and data flow.
* Input controls and collection views.
* Navigation and presentation.
* View lifecycle and asynchronous tasks.
* Animations and gestures.
* Styling, theming, and accessibility.
* Previews.
* UIKit interoperability.
* Application architecture.
* Performance optimization and debugging.

Understanding SwiftUI provides the foundation for building modern, reusable, and maintainable iOS interfaces.

# 🗁 Further Learning

* SwiftUI Documentation: <https://developer.apple.com/documentation/swiftui>
* SwiftUI Tutorials: <https://developer.apple.com/tutorials/swiftui>
* Observation Framework: <https://developer.apple.com/documentation/observation>
* Swift Concurrency: <https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/>
* Human Interface Guidelines: <https://developer.apple.com/design/human-interface-guidelines/>
* Accessibility Documentation: <https://developer.apple.com/accessibility/>
* Instruments: <https://developer.apple.com/tutorials/instruments>
