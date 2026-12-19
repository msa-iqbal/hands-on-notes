# SwiftUI

SwiftUI is Apple's declarative user interface framework for building applications across Apple platforms, including iOS, iPadOS, macOS, watchOS, and tvOS.

It allows developers to create interfaces using Swift code instead of manually managing every interface update.

SwiftUI automatically updates the interface when its underlying state changes. It also provides reusable views, built-in layout systems, navigation, animations, accessibility support, and integration with UIKit.

# 🗁 Introduction to SwiftUI

SwiftUI uses a declarative programming approach.

Instead of describing every step required to construct and update an interface, developers describe what the interface should look like for a given application state.

### 🖆 Imperative UI vs Declarative UI

| Imperative Approach | Declarative Approach |
|---|---|
| Describes how to update the interface | Describes what the interface should display |
| Requires explicit UI updates | Updates automatically when observed state changes |
| Commonly used in UIKit | Used by SwiftUI |
| More manual interface management | State-driven interface rendering |

### 🖆 SwiftUI Architecture

```mermaid
flowchart TD
    A["Application State"] --> B["SwiftUI View"]
    B --> C["View Composition"]
    C --> D["Layout and Rendering"]
    D --> E["User Interface"]

    F["User Interaction"] --> G["State Update"]
    G --> A
```

# 🗁 SwiftUI Project Setup

SwiftUI projects are created using Xcode.

### 🖆 Create a SwiftUI Project

1. Open Xcode.
2. Select **Create a new Xcode project**.
3. Choose the iOS platform.
4. Select the **App** template.
5. Enter the product name.
6. Select Swift as the language.
7. Select SwiftUI as the interface.
8. Configure the project.
9. Create the project.

### 🖆 Basic Project Structure

```text
MySwiftUIApp/
├── MySwiftUIApp.swift
├── ContentView.swift
├── Assets.xcassets/
└── Preview Content/
```

### 🖆 Application Entry Point

File: `MySwiftUIApp.swift`

```swift
import SwiftUI

@main
struct MySwiftUIApp: App {

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

The `App` protocol defines the application entry point, while `WindowGroup` provides the application's primary scene.

# 🗁 Understanding SwiftUI Views

A View is the fundamental building block of a SwiftUI interface.

Most SwiftUI views conform to the `View` protocol and provide their interface through a computed `body` property.

### 🖆 Basic View

```swift
import SwiftUI

struct ContentView: View {

    var body: some View {
        Text("Hello, SwiftUI!")
    }
}
```

### 🖆 View Composition

SwiftUI allows developers to combine smaller views into larger interfaces.

```swift
import SwiftUI

struct ContentView: View {

    var body: some View {
        VStack(spacing: 16) {
            Text("Welcome")
                .font(.largeTitle)
                .bold()

            Text("Learn SwiftUI development.")

            Button("Get Started") {
                print("Button tapped")
            }
        }
        .padding()
    }
}
```

### 🖆 Extracting Reusable Views

```swift
import SwiftUI

struct WelcomeHeader: View {

    var title: String

    var body: some View {
        Text(title)
            .font(.largeTitle)
            .fontWeight(.bold)
    }
}

struct ContentView: View {

    var body: some View {
        VStack {
            WelcomeHeader(title: "Welcome")
            Text("My application")
        }
    }
}
```

Reusable views help reduce duplication and improve maintainability.

# 🗁 SwiftUI Layout Containers

SwiftUI provides layout containers for arranging interface elements.

### 🖆 VStack

`VStack` arranges views vertically.

```swift
VStack(spacing: 12) {
    Text("First")
    Text("Second")
    Text("Third")
}
```

### 🖆 HStack

`HStack` arranges views horizontally.

```swift
HStack(spacing: 12) {
    Text("Name")
    Spacer()
    Text("Alex")
}
```

### 🖆 ZStack

`ZStack` layers views on top of one another.

```swift
ZStack {
    Color.blue

    Text("Welcome")
        .font(.largeTitle)
        .foregroundStyle(.white)
}
```

### 🖆 LazyVStack

`LazyVStack` creates its child views as needed when they approach the visible region.

```swift
ScrollView {
    LazyVStack(spacing: 12) {
        ForEach(1...100, id: \.self) { number in
            Text("Item \(number)")
                .frame(maxWidth: .infinity)
                .padding()
                .background(.gray.opacity(0.15))
                .clipShape(RoundedRectangle(cornerRadius: 10))
        }
    }
    .padding()
}
```

### 🖆 LazyHStack

`LazyHStack` provides lazy horizontal layout.

```swift
ScrollView(.horizontal) {
    LazyHStack(spacing: 12) {
        ForEach(1...20, id: \.self) { number in
            Text("Card \(number)")
                .frame(width: 150, height: 100)
                .background(.blue.opacity(0.15))
                .clipShape(RoundedRectangle(cornerRadius: 12))
        }
    }
    .padding()
}
```

### 🖆 Layout Container Comparison

| Container | Arrangement | Main Usage |
|---|---|---|
| `VStack` | Vertical | Forms and vertical sections |
| `HStack` | Horizontal | Rows and toolbars |
| `ZStack` | Layered | Overlays and backgrounds |
| `LazyVStack` | Lazy vertical | Long scrolling content |
| `LazyHStack` | Lazy horizontal | Horizontal collections |
| `Grid` | Two-dimensional | Structured grid layouts |
| `LazyVGrid` | Lazy vertical grid | Large grid collections |
| `LazyHGrid` | Lazy horizontal grid | Horizontal grid collections |

# 🗁 Text and Typography

SwiftUI provides the `Text` view for displaying text.

### 🖆 Basic Text

```swift
Text("Hello World")
```

### 🖆 Text Styling

```swift
Text("SwiftUI Development")
    .font(.title)
    .fontWeight(.bold)
    .foregroundStyle(.blue)
```

### 🖆 Multiline Text

```swift
Text("SwiftUI makes it easier to build modern interfaces across Apple platforms.")
    .font(.body)
    .multilineTextAlignment(.center)
    .lineLimit(3)
```

### 🖆 Text Modifiers

| Modifier | Purpose |
|---|---|
| `.font()` | Configure typography |
| `.fontWeight()` | Configure font weight |
| `.foregroundStyle()` | Configure foreground appearance |
| `.multilineTextAlignment()` | Align multiline text |
| `.lineLimit()` | Limit displayed lines |
| `.italic()` | Apply italic styling |
| `.underline()` | Underline text |
| `.bold()` | Apply bold styling |

# 🗁 Buttons and User Interaction

SwiftUI provides interactive controls for handling user actions.

### 🖆 Basic Button

```swift
Button("Submit") {
    print("Submitted")
}
```

### 🖆 Button with Custom Label

```swift
Button {
    print("Login tapped")
} label: {
    Label("Login", systemImage: "person.fill")
}
```

### 🖆 Button Styling

```swift
Button("Continue") {
    print("Continue")
}
.buttonStyle(.borderedProminent)
.tint(.blue)
```

### 🖆 Button with State

```swift
import SwiftUI

struct CounterView: View {

    @State private var count = 0

    var body: some View {
        VStack(spacing: 16) {
            Text("Count: \(count)")
                .font(.largeTitle)

            Button("Increase") {
                count += 1
            }

            Button("Reset") {
                count = 0
            }
        }
        .padding()
    }
}
```

# 🗁 State Management

State management is one of the most important concepts in SwiftUI.

SwiftUI uses property wrappers to manage application data and update views when relevant state changes.

### 🖆 @State

`@State` manages local state owned by a view.

```swift
import SwiftUI

struct CounterView: View {

    @State private var count = 0

    var body: some View {
        VStack {
            Text("Count: \(count)")

            Button("Increase") {
                count += 1
            }
        }
    }
}
```

Use `@State` for simple values that belong to a view.

### 🖆 @Binding

`@Binding` allows a child view to read and modify state owned by another view.

```swift
import SwiftUI

struct ParentView: View {

    @State private var username = "Alex"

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

### 🖆 @StateObject

`@StateObject` creates and manages the lifetime of an `ObservableObject` owned by a view.

```swift
import SwiftUI

final class UserViewModel: ObservableObject {

    @Published var username = "Alex"

    func updateUsername() {
        username = "Muhammad"
    }
}

struct UserView: View {

    @StateObject private var viewModel = UserViewModel()

    var body: some View {
        VStack {
            Text(viewModel.username)

            Button("Update") {
                viewModel.updateUsername()
            }
        }
    }
}
```

### 🖆 @ObservedObject

`@ObservedObject` observes an externally managed `ObservableObject`.

```swift
import SwiftUI

struct UserDetailsView: View {

    @ObservedObject var viewModel: UserViewModel

    var body: some View {
        Text(viewModel.username)
    }
}
```

### 🖆 @EnvironmentObject

`@EnvironmentObject` provides a shared observable object to descendant views.

```swift
import SwiftUI

final class AppSettings: ObservableObject {

    @Published var isDarkMode = false
}

struct ContentView: View {

    @EnvironmentObject var settings: AppSettings

    var body: some View {
        Toggle(
            "Dark Mode",
            isOn: $settings.isDarkMode
        )
        .padding()
    }
}
```

Inject the object at an ancestor:

```swift
ContentView()
    .environmentObject(AppSettings())
```

### 🖆 Modern Observation with @Observable

The Observation framework provides a modern alternative to `ObservableObject`.

```swift
import SwiftUI
import Observation

@Observable
final class UserModel {
    var username = "Alex"
}

struct ContentView: View {

    @State private var user = UserModel()

    var body: some View {
        VStack {
            Text(user.username)

            Button("Update") {
                user.username = "Muhammad"
            }
        }
    }
}
```

### 🖆 State Property Wrapper Comparison

| Property Wrapper | Purpose |
|---|---|
| `@State` | View-owned state |
| `@Binding` | Shared read-write connection to external state |
| `@StateObject` | Owns an `ObservableObject` |
| `@ObservedObject` | Observes an externally managed `ObservableObject` |
| `@EnvironmentObject` | Reads a shared observable object from the environment |
| `@Environment` | Reads values provided by the environment |
| `@Observable` | Makes a reference type observable using Observation |

For new applications, prefer modern Observation where appropriate. The older `ObservableObject` approach remains useful and is widely encountered in existing applications.

# 🗁 Text Input and Forms

SwiftUI provides controls for collecting user input.

### 🖆 TextField

```swift
import SwiftUI

struct LoginView: View {

    @State private var email = ""

    var body: some View {
        TextField("Enter email", text: $email)
            .textFieldStyle(.roundedBorder)
            .keyboardType(.emailAddress)
            .textInputAutocapitalization(.never)
            .autocorrectionDisabled()
            .padding()
    }
}
```

### 🖆 SecureField

`SecureField` provides a protected text-entry interface commonly used for passwords.

```swift
struct PasswordView: View {

    @State private var password = ""

    var body: some View {
        SecureField("Enter password", text: $password)
            .textFieldStyle(.roundedBorder)
            .padding()
    }
}
```

### 🖆 Form

`Form` organizes input controls into structured sections.

```swift
struct RegistrationView: View {

    @State private var name = ""
    @State private var email = ""
    @State private var notificationsEnabled = true

    var body: some View {
        NavigationStack {
            Form {
                Section("Personal Information") {
                    TextField("Name", text: $name)
                    TextField("Email", text: $email)
                }

                Section("Preferences") {
                    Toggle(
                        "Enable Notifications",
                        isOn: $notificationsEnabled
                    )
                }
            }
            .navigationTitle("Registration")
        }
    }
}
```

# 🗁 Lists and Collections

SwiftUI provides `List` and collection views for displaying structured data.

### 🖆 List

```swift
import SwiftUI

struct UserListView: View {

    let users = [
        "Alex",
        "John",
        "Sarah",
        "David"
    ]

    var body: some View {
        List(users, id: \.self) { user in
            Text(user)
        }
    }
}
```

### 🖆 ForEach

`ForEach` creates views from a collection of data.

```swift
struct ProductListView: View {

    let products = [
        "Laptop",
        "Keyboard",
        "Mouse"
    ]

    var body: some View {
        VStack {
            ForEach(products, id: \.self) { product in
                Text(product)
            }
        }
    }
}
```

### 🖆 Grid Layout

```swift
import SwiftUI

struct ProductGridView: View {

    let columns = [
        GridItem(.flexible()),
        GridItem(.flexible())
    ]

    let products = [
        "Laptop",
        "Keyboard",
        "Mouse",
        "Monitor"
    ]

    var body: some View {
        LazyVGrid(columns: columns, spacing: 16) {
            ForEach(products, id: \.self) { product in
                Text(product)
                    .frame(maxWidth: .infinity)
                    .padding()
                    .background(.blue.opacity(0.15))
                    .clipShape(RoundedRectangle(cornerRadius: 12))
            }
        }
        .padding()
    }
}
```

# 🗁 Images and Icons

SwiftUI provides `Image` for displaying images and system symbols.

### 🖆 System Images

```swift
Image(systemName: "house.fill")
    .font(.largeTitle)
    .foregroundStyle(.blue)
```

System symbols are provided through SF Symbols.

Official resource: [SF Symbols](https://developer.apple.com/sf-symbols/)

### 🖆 Asset Images

```swift
Image("AppLogo")
    .resizable()
    .scaledToFit()
    .frame(width: 120, height: 120)
```

### 🖆 Image Display Modes

| Modifier | Purpose |
|---|---|
| `.resizable()` | Allows image resizing |
| `.scaledToFit()` | Preserves the entire image |
| `.scaledToFill()` | Fills available space while preserving aspect ratio |
| `.clipShape()` | Clips the image to a shape |
| `.aspectRatio()` | Controls image aspect ratio |

# 🗁 Navigation in SwiftUI

SwiftUI provides navigation components for moving between screens.

### 🖆 NavigationStack

`NavigationStack` provides stack-based navigation.

```swift
import SwiftUI

struct HomeView: View {

    var body: some View {
        NavigationStack {
            NavigationLink("Open Profile") {
                ProfileView()
            }
            .navigationTitle("Home")
        }
    }
}

struct ProfileView: View {

    var body: some View {
        Text("Profile Screen")
            .navigationTitle("Profile")
    }
}
```

### 🖆 Navigation with Values

SwiftUI supports type-based navigation using `navigationDestination`.

```swift
import SwiftUI

struct Product: Hashable {
    let id: Int
    let name: String
}

struct ProductListView: View {

    let products = [
        Product(id: 1, name: "Laptop"),
        Product(id: 2, name: "Phone")
    ]

    var body: some View {
        NavigationStack {
            List(products, id: \.id) { product in
                NavigationLink(value: product) {
                    Text(product.name)
                }
            }
            .navigationDestination(for: Product.self) { product in
                ProductDetailView(product: product)
            }
        }
    }
}

struct ProductDetailView: View {

    let product: Product

    var body: some View {
        Text(product.name)
            .navigationTitle("Product Details")
    }
}
```

### 🖆 TabView

`TabView` provides tab-based navigation.

```swift
import SwiftUI

struct MainTabView: View {

    var body: some View {
        TabView {
            HomeView()
                .tabItem {
                    Label("Home", systemImage: "house")
                }

            ProfileView()
                .tabItem {
                    Label("Profile", systemImage: "person")
                }
        }
    }
}
```

# 🗁 Sheets and Modal Presentation

SwiftUI uses presentation modifiers to display modal interfaces.

### 🖆 Sheet

```swift
import SwiftUI

struct HomeView: View {

    @State private var showSheet = false

    var body: some View {
        Button("Open Sheet") {
            showSheet = true
        }
        .sheet(isPresented: $showSheet) {
            DetailsView()
        }
    }
}

struct DetailsView: View {

    var body: some View {
        Text("Details Screen")
            .padding()
    }
}
```

### 🖆 Full-Screen Cover

```swift
struct HomeView: View {

    @State private var showFullScreen = false

    var body: some View {
        Button("Open Full Screen") {
            showFullScreen = true
        }
        .fullScreenCover(isPresented: $showFullScreen) {
            FullScreenView()
        }
    }
}
```

# 🗁 Modifiers

Modifiers change the appearance or behavior of SwiftUI views.

### 🖆 Common Modifiers

| Modifier | Purpose |
|---|---|
| `.padding()` | Adds internal spacing |
| `.frame()` | Controls dimensions and alignment |
| `.background()` | Adds a background |
| `.foregroundStyle()` | Configures foreground appearance |
| `.font()` | Configures typography |
| `.cornerRadius()` | Applies rounded corners |
| `.clipShape()` | Clips content to a shape |
| `.overlay()` | Places another view over content |
| `.shadow()` | Adds a shadow |
| `.opacity()` | Controls transparency |

### 🖆 Modifier Example

```swift
Text("SwiftUI")
    .font(.title)
    .fontWeight(.bold)
    .foregroundStyle(.white)
    .padding()
    .frame(maxWidth: .infinity)
    .background(.blue)
    .clipShape(RoundedRectangle(cornerRadius: 12))
    .shadow(radius: 4)
```

### 🖆 Modifier Order

Modifier order matters because each modifier generally produces a new view with modified behavior or appearance.

For example:

```swift
Text("Hello")
    .padding()
    .background(.blue)
```

This places a background behind the padded view.

Compare:

```swift
Text("Hello")
    .background(.blue)
    .padding()
```

Here, the background is applied before the padding.

# 🗁 Custom View Modifiers

Custom modifiers allow developers to reuse common styling.

### 🖆 Create a Custom Modifier

```swift
import SwiftUI

struct PrimaryCardModifier: ViewModifier {

    func body(content: Content) -> some View {
        content
            .padding()
            .background(.blue.opacity(0.12))
            .clipShape(RoundedRectangle(cornerRadius: 12))
    }
}
```

### 🖆 Use the Modifier

```swift
extension View {

    func primaryCardStyle() -> some View {
        modifier(PrimaryCardModifier())
    }
}
```

Example:

```swift
Text("Account Information")
    .primaryCardStyle()
```

# 🗁 SwiftUI Lifecycle

SwiftUI applications commonly use the `App` protocol to define application structure.

### 🖆 App Entry Point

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

`ScenePhase` provides information about the current operational phase of a scene.

Common values include:

* `.active`
* `.inactive`
* `.background`

Example:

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

The two-parameter `onChange` closure shown here is supported on iOS 17 and later.

# 🗁 Animations

SwiftUI provides built-in animation capabilities.

### 🖆 Basic Animation

```swift
import SwiftUI

struct AnimationView: View {

    @State private var isExpanded = false

    var body: some View {
        VStack {
            RoundedRectangle(cornerRadius: 12)
                .fill(.blue)
                .frame(
                    width: isExpanded ? 250 : 120,
                    height: 120
                )

            Button("Animate") {
                withAnimation(.spring()) {
                    isExpanded.toggle()
                }
            }
        }
    }
}
```

### 🖆 Animation Types

| Animation | Description |
|---|---|
| `.linear` | Constant animation speed |
| `.easeIn` | Starts slowly |
| `.easeOut` | Ends slowly |
| `.easeInOut` | Starts and ends slowly |
| `.spring()` | Spring-based animation |
| `.bouncy` | Bouncy animation on supported OS versions |

### 🖆 Transition

Transitions control how views appear and disappear.

```swift
import SwiftUI

struct TransitionView: View {

    @State private var showMessage = false

    var body: some View {
        VStack {
            if showMessage {
                Text("Welcome!")
                    .transition(.opacity)
            }

            Button("Toggle") {
                withAnimation {
                    showMessage.toggle()
                }
            }
        }
    }
}
```

# 🗁 Gesture Handling

SwiftUI supports touch gestures and interactive controls.

### 🖆 Tap Gesture

```swift
Text("Tap Here")
    .onTapGesture {
        print("Tapped")
    }
```

### 🖆 Long Press Gesture

```swift
Text("Press and Hold")
    .onLongPressGesture {
        print("Long pressed")
    }
```

### 🖆 Drag Gesture

```swift
import SwiftUI

struct DragView: View {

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

# 🗁 Data Flow and Environment

SwiftUI provides mechanisms for passing values and dependencies through a view hierarchy.

### 🖆 Environment Values

Environment values provide contextual information to views.

Example:

```swift
import SwiftUI

struct AppearanceView: View {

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

### 🖆 Custom Environment Values

Developers can define custom environment values to pass application-specific information through the view hierarchy.

```swift
import SwiftUI

private struct AppNameKey: EnvironmentKey {
    static let defaultValue = "My Application"
}

extension EnvironmentValues {

    var appName: String {
        get {
            self[AppNameKey.self]
        }
        set {
            self[AppNameKey.self] = newValue
        }
    }
}
```

Provide the value:

```swift
ContentView()
    .environment(\.appName, "Task Manager")
```

Read the value:

```swift
struct ContentView: View {

    @Environment(\.appName) private var appName

    var body: some View {
        Text(appName)
    }
}
```

# 🗁 Data Persistence

SwiftUI interfaces can work with several persistence technologies.

Common options include:

| Technology | Purpose |
|---|---|
| `@AppStorage` | Simple preferences backed by UserDefaults |
| `UserDefaults` | Lightweight settings storage |
| SwiftData | Modern model persistence |
| Core Data | Object graph persistence |
| FileManager | File and directory operations |
| Keychain | Secure credential storage |

### 🖆 AppStorage

`@AppStorage` connects a view property to a UserDefaults key.

```swift
import SwiftUI

struct SettingsView: View {

    @AppStorage("username") private var username = ""

    var body: some View {
        TextField("Username", text: $username)
            .padding()
    }
}
```

### 🖆 UserDefaults

```swift
UserDefaults.standard.set(
    "Alex",
    forKey: "username"
)

let username = UserDefaults.standard.string(
    forKey: "username"
)
```

Do not use UserDefaults for passwords or other sensitive credentials.

# 🗁 Networking with SwiftUI

SwiftUI works with standard Swift networking APIs such as `URLSession`.

### 🖆 Fetch Data from an API

```swift
import Foundation

struct User: Codable, Identifiable {
    let id: Int
    let name: String
    let email: String
}

func fetchUsers() async throws -> [User] {

    let url = URL(
        string: "https://jsonplaceholder.typicode.com/users"
    )!

    let (data, response) = try await URLSession.shared.data(
        from: url
    )

    guard let response = response as? HTTPURLResponse,
          (200...299).contains(response.statusCode) else {
        throw URLError(.badServerResponse)
    }

    return try JSONDecoder().decode(
        [User].self,
        from: data
    )
}
```

### 🖆 Display API Data

```swift
import SwiftUI

struct UserListView: View {

    @State private var users: [User] = []
    @State private var errorMessage: String?

    var body: some View {
        NavigationStack {
            List(users) { user in
                VStack(alignment: .leading) {
                    Text(user.name)
                    Text(user.email)
                        .font(.caption)
                }
            }
            .navigationTitle("Users")
            .task {
                do {
                    users = try await fetchUsers()
                } catch {
                    errorMessage = error.localizedDescription
                }
            }
            .alert(
                "Unable to Load Users",
                isPresented: Binding(
                    get: { errorMessage != nil },
                    set: { if !$0 { errorMessage = nil } }
                )
            ) {
                Button("OK") {
                    errorMessage = nil
                }
            } message: {
                Text(errorMessage ?? "")
            }
        }
    }
}
```

For larger applications, move networking and data-fetching responsibilities into dedicated services or ViewModels.

# 🗁 SwiftUI Preview

Xcode provides previews for inspecting SwiftUI interfaces during development.

### 🖆 Preview Macro

```swift
import SwiftUI

struct ContentView: View {

    var body: some View {
        Text("Hello SwiftUI")
            .font(.largeTitle)
    }
}

#Preview {
    ContentView()
}
```

Previews help developers:

* Inspect interfaces quickly.
* Test different data values.
* Review layout variations.
* Check supported appearance modes.
* Improve interface development speed.

# 🗁 Accessibility

SwiftUI provides built-in accessibility support and modifiers.

### 🖆 Accessibility Label

```swift
Image(systemName: "person.fill")
    .accessibilityLabel("User profile")
```

### 🖆 Accessibility Hint

```swift
Button("Delete") {
    print("Delete")
}
.accessibilityHint("Deletes the selected item")
```

### 🖆 Accessibility Best Practices

* Provide meaningful labels.
* Use appropriate control types.
* Support Dynamic Type.
* Maintain sufficient color contrast.
* Avoid communicating information through color alone.
* Test with VoiceOver.
* Provide clear interaction feedback.

# 🗁 UIKit Integration

SwiftUI and UIKit can work together in the same application.

### 🖆 Embed UIKit View in SwiftUI

Use `UIViewRepresentable` to wrap a UIKit view.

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
        // Update the UIKit view when needed.
    }
}
```

### 🖆 Embed SwiftUI in UIKit

Use `UIHostingController` to host a SwiftUI view inside UIKit.

```swift
import UIKit
import SwiftUI

let hostingController = UIHostingController(
    rootView: ContentView()
)
```

# 🗁 SwiftUI Best Practices

* Break complex interfaces into smaller reusable views.
* Keep business logic outside view declarations.
* Use `@State` for locally owned state.
* Use `@Binding` when a child needs to modify parent-owned state.
* Prefer modern Observation for new observable models where appropriate.
* Use `@Environment` for contextual dependencies and system values.
* Avoid unnecessary state duplication.
* Use `LazyVStack` and lazy grids for large collections.
* Prefer stable identifiers in dynamic collections.
* Use semantic colors and system typography.
* Support accessibility and Dynamic Type.
* Avoid force-unwrapping external data.
* Handle asynchronous operations and errors properly.
* Use previews during interface development.
* Test on multiple device sizes and appearance modes.
* Keep UIKit integration isolated behind representable wrappers when appropriate.

# 🗁 Common SwiftUI Problems

### 🖆 View Does Not Update

Possible causes:

* State is not marked or managed correctly.
* An observable model is not connected to the view.
* State is modified outside the expected data flow.
* A reference-type model is not observable.

Check whether the property wrapper matches the ownership and observation requirements.

### 🖆 Incorrect List Updates

Possible causes:

* Duplicate identifiers.
* Unstable collection identifiers.
* Incorrect data mutations.

Use stable and unique identifiers for dynamic collections.

### 🖆 Preview Does Not Load

Possible causes:

* Compilation errors.
* Unsupported preview configuration.
* Missing resources.
* Incorrect dependencies.

Check the Xcode Issue Navigator and preview diagnostics.

### 🖆 Layout Problems

Possible causes:

* Incorrect frame constraints.
* Excessive fixed dimensions.
* Nested layout conflicts.
* Missing scroll containers.
* Different device dimensions.

Prefer flexible layouts and test on multiple screen sizes.

# 🗁 Official Documentation and References

### 🖆 Apple Resources

* [SwiftUI Documentation](https://developer.apple.com/documentation/swiftui)
* [SwiftUI Tutorials](https://developer.apple.com/tutorials/swiftui)
* [Swift Language Guide](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/)
* [Observation Framework](https://developer.apple.com/documentation/observation)
* [SwiftUI Data Flow](https://developer.apple.com/documentation/swiftui/managing-model-data-in-your-app)
* [SwiftUI Navigation](https://developer.apple.com/documentation/swiftui/navigationstack)
* [SF Symbols](https://developer.apple.com/sf-symbols/)
* [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)

# 🗁 Summary

SwiftUI provides a modern declarative approach to developing native Apple application interfaces.

The most important concepts include:

* SwiftUI views and view composition.
* Layout containers and modifiers.
* Buttons, forms, and collections.
* State management and data flow.
* Navigation and modal presentation.
* Animations and gestures.
* Application lifecycle.
* Networking and persistence.
* Accessibility and previews.
* UIKit integration.
