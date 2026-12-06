# iOS Navigation

Navigation is a fundamental part of iOS application development. It allows users to move between screens, access different sections, open detailed content, and return to previous destinations.

iOS provides several navigation mechanisms through UIKit and SwiftUI.

Common navigation approaches include:

* Stack-based navigation.
* Tab-based navigation.
* Modal presentation.
* Split-view navigation.
* Programmatic navigation.
* Deep linking.
* Universal links.
* Navigation state restoration.

Understanding these approaches helps developers build intuitive, maintainable, and scalable application navigation systems.

# 🗁 Navigation Fundamentals

Navigation describes how users move through an application's interface.

### 🖆 Navigation Hierarchy

A typical application may have a hierarchy like this:

```mermaid
flowchart TD
    A["Application"] --> B["Home"]
    B --> C["Product List"]
    B --> D["Profile"]
    C --> E["Product Details"]
    E --> F["Reviews"]
    D --> G["Account Settings"]
```

### 🖆 Common Navigation Patterns

| Pattern | Description | Typical Usage |
|---|---|---|
| Stack navigation | Pushes and pops screens | Detail pages and workflows |
| Tab navigation | Switches between major sections | Home, Search, Profile |
| Modal navigation | Presents temporary content | Login and forms |
| Split-view navigation | Displays multiple related columns | iPad and macOS applications |
| Deep linking | Opens a specific application destination | Notifications and external links |
| Programmatic navigation | Changes destinations through application logic | Authentication and workflows |

# 🗁 UIKit Navigation

UIKit provides navigation components for managing view controllers.

The primary navigation mechanisms are:

* `UINavigationController`
* `UITabBarController`
* Modal presentation
* Custom container view controllers

# 🗁 UINavigationController

`UINavigationController` manages a stack of view controllers.

It provides a navigation bar and supports forward and backward navigation.

### 🖆 Navigation Stack

A navigation stack follows the Last In, First Out (LIFO) principle.

```mermaid
flowchart TD
    A["HomeViewController"] --> B["ProductViewController"]
    B --> C["ProductDetailsViewController"]
    C --> D["ReviewsViewController"]
```

Each newly pushed view controller becomes the top of the stack.

### 🖆 Create a Navigation Controller

```swift
import UIKit

let homeViewController = HomeViewController()

let navigationController = UINavigationController(
    rootViewController: homeViewController
)
```

The root view controller is the initial screen in the navigation stack.

### 🖆 Push a View Controller

`pushViewController` adds a new view controller to the navigation stack.

```swift
let detailsViewController = DetailsViewController()

navigationController?.pushViewController(
    detailsViewController,
    animated: true
)
```

### 🖆 Pop a View Controller

`popViewController` removes the top view controller and returns to the previous screen.

```swift
navigationController?.popViewController(
    animated: true
)
```

### 🖆 Return to the Root View Controller

```swift
navigationController?.popToRootViewController(
    animated: true
)
```

### 🖆 Replace the Navigation Stack

`setViewControllers` replaces the current navigation stack.

```swift
navigationController?.setViewControllers(
    [homeViewController, profileViewController],
    animated: true
)
```

This is useful when resetting navigation after login, logout, or completion of a workflow.

### 🖆 Inspect the Navigation Stack

```swift
if let controllers = navigationController?.viewControllers {
    for controller in controllers {
        print(type(of: controller))
    }
}
```

### 🖆 Navigation Controller Properties

| Property or Method | Purpose |
|---|---|
| `viewControllers` | Returns the navigation stack |
| `topViewController` | Returns the top controller |
| `visibleViewController` | Returns the currently visible controller |
| `pushViewController()` | Adds a controller |
| `popViewController()` | Removes the top controller |
| `popToRootViewController()` | Returns to the root |
| `setViewControllers()` | Replaces the stack |

# 🗁 Navigation Bar

The navigation bar displays contextual information and navigation controls.

### 🖆 Configure Navigation Title

```swift
override func viewDidLoad() {
    super.viewDidLoad()

    title = "Products"

    navigationItem.prompt = "Available Products"
}
```

### 🖆 Configure Large Titles

```swift
navigationController?.navigationBar.prefersLargeTitles = true

navigationItem.largeTitleDisplayMode = .always
```

Available large-title display modes include:

* `.automatic`
* `.always`
* `.never`

### 🖆 Add a Navigation Bar Button

```swift
navigationItem.rightBarButtonItem = UIBarButtonItem(
    title: "Edit",
    style: .plain,
    target: self,
    action: #selector(editButtonTapped)
)
```

```swift
@objc func editButtonTapped() {
    print("Edit tapped")
}
```

### 🖆 Configure Multiple Navigation Items

```swift
navigationItem.leftBarButtonItem = UIBarButtonItem(
    title: "Cancel",
    style: .plain,
    target: self,
    action: #selector(cancelTapped)
)

navigationItem.rightBarButtonItem = UIBarButtonItem(
    title: "Save",
    style: .done,
    target: self,
    action: #selector(saveTapped)
)
```

# 🗁 UITabBarController

`UITabBarController` manages multiple independent sections of an application.

Each tab can contain its own navigation controller.

### 🖆 Tab Navigation Structure

```mermaid
flowchart TD
    A["UITabBarController"] --> B["Home Tab"]
    A --> C["Search Tab"]
    A --> D["Favorites Tab"]
    A --> E["Profile Tab"]

    B --> F["Home Navigation Stack"]
    C --> G["Search Navigation Stack"]
    D --> H["Favorites Navigation Stack"]
    E --> I["Profile Navigation Stack"]
```

### 🖆 Create a Tab Bar Controller

```swift
import UIKit

class MainTabBarController: UITabBarController {

    override func viewDidLoad() {
        super.viewDidLoad()

        let homeVC = HomeViewController()
        let searchVC = SearchViewController()
        let profileVC = ProfileViewController()

        homeVC.tabBarItem = UITabBarItem(
            title: "Home",
            image: UIImage(systemName: "house"),
            tag: 0
        )

        searchVC.tabBarItem = UITabBarItem(
            title: "Search",
            image: UIImage(systemName: "magnifyingglass"),
            tag: 1
        )

        profileVC.tabBarItem = UITabBarItem(
            title: "Profile",
            image: UIImage(systemName: "person"),
            tag: 2
        )

        viewControllers = [
            UINavigationController(rootViewController: homeVC),
            UINavigationController(rootViewController: searchVC),
            UINavigationController(rootViewController: profileVC)
        ]
    }
}
```

### 🖆 Select a Tab Programmatically

```swift
selectedIndex = 1
```

### 🖆 Read the Selected Tab

```swift
let currentTab = selectedIndex
```

### 🖆 Tab Bar Best Practices

* Use tabs for major application sections.
* Keep tab labels short and meaningful.
* Use recognizable system symbols.
* Preserve independent navigation stacks when appropriate.
* Avoid creating too many top-level tabs.
* Keep tab destinations consistent.

# 🗁 Modal Navigation

Modal presentation displays content temporarily over the current interface.

It is appropriate for tasks that require focused user attention.

Examples include:

* Login screens.
* Registration forms.
* Settings dialogs.
* Confirmation workflows.
* Content creation interfaces.

### 🖆 Present a View Controller

```swift
let detailsVC = DetailsViewController()

detailsVC.modalPresentationStyle = .automatic

present(
    detailsVC,
    animated: true
)
```

### 🖆 Dismiss a Presented Controller

```swift
dismiss(
    animated: true
)
```

### 🖆 Presentation Styles

| Style | Description |
|---|---|
| `.automatic` | Uses the system's preferred presentation |
| `.fullScreen` | Covers the entire screen |
| `.pageSheet` | Presents a sheet |
| `.formSheet` | Presents a form-style sheet |
| `.overFullScreen` | Covers the screen while preserving the presenting view underneath |
| `.currentContext` | Presents within the current presentation context |

The actual appearance of some presentation styles depends on the device and presentation environment.

### 🖆 Configure a Sheet

```swift
let controller = FormViewController()

controller.modalPresentationStyle = .pageSheet

if let sheet = controller.sheetPresentationController {
    sheet.detents = [.medium(), .large()]
    sheet.prefersGrabberVisible = true
    sheet.prefersScrollingExpandsWhenScrolledToEdge = true
}

present(controller, animated: true)
```

# 🗁 SwiftUI Navigation

SwiftUI provides declarative navigation APIs.

The primary navigation components include:

* `NavigationStack`
* `NavigationSplitView`
* `NavigationLink`
* `navigationDestination`
* `TabView`
* `sheet`
* `fullScreenCover`

# 🗁 NavigationStack

`NavigationStack` provides stack-based navigation in SwiftUI.

It manages a navigation path and allows users to move between destinations.

### 🖆 Basic Navigation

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

### 🖆 NavigationLink with a Destination

```swift
NavigationStack {
    NavigationLink(
        destination: DetailsView()
    ) {
        Text("View Details")
    }
}
```

### 🖆 Navigation Destination Modifier

`navigationDestination` maps a data type to a destination view.

```swift
import SwiftUI

struct Product: Hashable {
    let id: Int
    let name: String
}

struct ProductListView: View {

    let products = [
        Product(id: 1, name: "Laptop"),
        Product(id: 2, name: "Keyboard"),
        Product(id: 3, name: "Mouse")
    ]

    var body: some View {
        NavigationStack {
            List(products, id: \.id) { product in
                NavigationLink(value: product) {
                    Text(product.name)
                }
            }
            .navigationTitle("Products")
            .navigationDestination(for: Product.self) { product in
                ProductDetailsView(product: product)
            }
        }
    }
}

struct ProductDetailsView: View {

    let product: Product

    var body: some View {
        VStack {
            Text(product.name)
                .font(.title)

            Text("Product ID: \(product.id)")
        }
        .navigationTitle("Details")
    }
}
```

### 🖆 NavigationStack with Navigation Path

A navigation path allows application code to control the navigation stack.

```swift
import SwiftUI

enum AppRoute: Hashable {
    case profile
    case settings
    case details(Int)
}

struct HomeView: View {

    @State private var path: [AppRoute] = []

    var body: some View {
        NavigationStack(path: $path) {
            VStack(spacing: 16) {
                Button("Open Profile") {
                    path.append(.profile)
                }

                Button("Open Settings") {
                    path.append(.settings)
                }

                Button("Open Product 10") {
                    path.append(.details(10))
                }

                Button("Return Home") {
                    path.removeAll()
                }
            }
            .navigationTitle("Home")
            .navigationDestination(for: AppRoute.self) { route in
                switch route {
                case .profile:
                    ProfileView()

                case .settings:
                    SettingsView()

                case .details(let id):
                    Text("Product ID: \(id)")
                }
            }
        }
    }
}
```

This approach is useful when navigation depends on application logic, authentication, or external links.

# 🗁 NavigationSplitView

`NavigationSplitView` provides multi-column navigation.

It is particularly useful on iPad and macOS, where larger displays can show multiple related sections simultaneously.

### 🖆 Basic NavigationSplitView

```swift
import SwiftUI

struct Category: Identifiable, Hashable {
    let id: Int
    let name: String
}

struct NavigationSplitExample: View {

    let categories = [
        Category(id: 1, name: "Technology"),
        Category(id: 2, name: "Science"),
        Category(id: 3, name: "Business")
    ]

    @State private var selectedCategory: Category?

    var body: some View {
        NavigationSplitView {
            List(
                categories,
                selection: $selectedCategory
            ) { category in
                Text(category.name)
            }
            .navigationTitle("Categories")
        } detail: {
            if let selectedCategory {
                Text(selectedCategory.name)
                    .navigationTitle("Details")
            } else {
                Text("Select a category")
            }
        }
    }
}
```

### 🖆 NavigationSplitView Columns

Common configurations include:

* Sidebar and detail.
* Sidebar, content, and detail.
* Adaptive column presentation.

# 🗁 TabView Navigation

`TabView` provides tab-based navigation in SwiftUI.

### 🖆 Basic Tab Navigation

```swift
import SwiftUI

struct MainTabView: View {

    var body: some View {
        TabView {

            HomeView()
                .tabItem {
                    Label("Home", systemImage: "house")
                }

            SearchView()
                .tabItem {
                    Label("Search", systemImage: "magnifyingglass")
                }

            ProfileView()
                .tabItem {
                    Label("Profile", systemImage: "person")
                }
        }
    }
}
```

### 🖆 Programmatically Select a Tab

```swift
import SwiftUI

enum AppTab {
    case home
    case search
    case profile
}

struct MainTabView: View {

    @State private var selectedTab: AppTab = .home

    var body: some View {
        TabView(selection: $selectedTab) {

            HomeView()
                .tabItem {
                    Label("Home", systemImage: "house")
                }
                .tag(AppTab.home)

            SearchView()
                .tabItem {
                    Label("Search", systemImage: "magnifyingglass")
                }
                .tag(AppTab.search)

            ProfileView()
                .tabItem {
                    Label("Profile", systemImage: "person")
                }
                .tag(AppTab.profile)
        }
    }
}
```

The selection value must be compatible with the tab tags.

# 🗁 SwiftUI Modal Navigation

SwiftUI provides several modifiers for presenting content.

### 🖆 Sheet Presentation

```swift
import SwiftUI

struct HomeView: View {

    @State private var showDetails = false

    var body: some View {
        Button("Open Details") {
            showDetails = true
        }
        .sheet(isPresented: $showDetails) {
            DetailsView()
        }
    }
}
```

### 🖆 Full-Screen Presentation

```swift
import SwiftUI

struct HomeView: View {

    @State private var showLogin = false

    var body: some View {
        Button("Login") {
            showLogin = true
        }
        .fullScreenCover(isPresented: $showLogin) {
            LoginView()
        }
    }
}
```

### 🖆 Sheet with a Presentation Detent

```swift
.sheet(isPresented: $showDetails) {
    DetailsView()
        .presentationDetents([.medium, .large])
        .presentationDragIndicator(.visible)
}
```

### 🖆 Item-Based Sheet Presentation

Use `sheet(item:)` when the presented view depends on a selected data object.

```swift
import SwiftUI

struct Product: Identifiable {
    let id: Int
    let name: String
}

struct ProductListView: View {

    @State private var selectedProduct: Product?

    let products = [
        Product(id: 1, name: "Laptop"),
        Product(id: 2, name: "Phone")
    ]

    var body: some View {
        List(products) { product in
            Button(product.name) {
                selectedProduct = product
            }
        }
        .sheet(item: $selectedProduct) { product in
            Text(product.name)
                .padding()
        }
    }
}
```

# 🗁 Alerts and Confirmation Dialogs

Alerts and confirmation dialogs are useful for presenting important decisions.

### 🖆 SwiftUI Alert

```swift
import SwiftUI

struct DeleteView: View {

    @State private var showAlert = false

    var body: some View {
        Button("Delete") {
            showAlert = true
        }
        .alert(
            "Delete Item?",
            isPresented: $showAlert
        ) {
            Button("Cancel", role: .cancel) {}

            Button("Delete", role: .destructive) {
                print("Item deleted")
            }
        } message: {
            Text("This action cannot be undone.")
        }
    }
}
```

### 🖆 Confirmation Dialog

```swift
import SwiftUI

struct ActionView: View {

    @State private var showDialog = false

    var body: some View {
        Button("More Actions") {
            showDialog = true
        }
        .confirmationDialog(
            "Choose an Action",
            isPresented: $showDialog
        ) {
            Button("Share") {
                print("Share")
            }

            Button("Delete", role: .destructive) {
                print("Delete")
            }

            Button("Cancel", role: .cancel) {}
        }
    }
}
```

# 🗁 Deep Linking

Deep linking allows an application to navigate directly to a specific destination using a URL.

For example:

```text
myapp://products/100
```

This URL could open the details screen for product `100`.

### 🖆 Deep Linking Workflow

```mermaid
flowchart TD
    A["User Opens URL"] --> B["iOS URL Handling"]
    B --> C["Application Receives URL"]
    C --> D["Parse URL"]
    D --> E["Validate Destination"]
    E --> F["Update Navigation State"]
    F --> G["Display Destination"]
```

### 🖆 Configure a Custom URL Scheme

Add a URL Types entry in the application target's Info configuration.

Example scheme:

```text
myapp
```

The application can then receive URLs using this scheme.

### 🖆 Handle URLs in UIKit

In a scene-based application, handle incoming URL contexts through `SceneDelegate`.

```swift
func scene(
    _ scene: UIScene,
    openURLContexts URLContexts: Set<UIOpenURLContext>
) {
    guard let url = URLContexts.first?.url else {
        return
    }

    handleDeepLink(url)
}
```

Implement URL handling:

```swift
func handleDeepLink(_ url: URL) {

    guard url.scheme == "myapp" else {
        return
    }

    guard url.host == "products" else {
        return
    }

    let productID = url.pathComponents.last

    print("Product ID:", productID ?? "Unknown")
}
```

The application should validate all URL components before performing navigation.

### 🖆 Handle URLs in SwiftUI

SwiftUI provides `onOpenURL` for receiving incoming URLs.

```swift
import SwiftUI

struct ContentView: View {

    var body: some View {
        NavigationStack {
            Text("Home")
                .navigationTitle("Home")
        }
        .onOpenURL { url in
            handleDeepLink(url)
        }
    }

    private func handleDeepLink(_ url: URL) {
        print("Received URL:", url)
    }
}
```

### 🖆 Route Deep Links with NavigationStack

```swift
import SwiftUI

enum AppRoute: Hashable {
    case product(Int)
    case profile
}

struct RootView: View {

    @State private var path: [AppRoute] = []

    var body: some View {
        NavigationStack(path: $path) {
            Text("Home")
                .navigationDestination(for: AppRoute.self) { route in
                    switch route {
                    case .product(let id):
                        Text("Product \(id)")

                    case .profile:
                        Text("Profile")
                    }
                }
        }
        .onOpenURL { url in
            guard url.scheme == "myapp",
                  url.host == "products",
                  let id = Int(url.pathComponents.last ?? "")
            else {
                return
            }

            path = [.product(id)]
        }
    }
}
```

# 🗁 Universal Links

Universal Links allow an application to handle standard HTTPS URLs associated with its domain.

Example:

```text
https://example.com/products/100
```

If the application is installed and configured correctly, iOS can open the associated destination inside the application.

Otherwise, the URL can open the website.

### 🖆 Universal Links Requirements

1. A website with a valid HTTPS domain.
2. An Apple App ID.
3. Associated Domains capability in Xcode.
4. An `apple-app-site-association` file on the website.
5. Correct application-side URL handling.

### 🖆 Associated Domains

Add the Associated Domains capability in Xcode.

Example domain entry:

```text
applinks:example.com
```

### 🖆 Apple App Site Association

The website must host an `apple-app-site-association` file at an appropriate location, commonly:

```text
https://example.com/.well-known/apple-app-site-association
```

Example configuration:

```json
{
  "applinks": {
    "details": [
      {
        "appIDs": [
          "TEAMID.com.example.myapp"
        ],
        "components": [
          {
            "/": "/products/*",
            "comment": "Product detail links"
          }
        ]
      }
    ]
  }
}
```

Replace the example team identifier and bundle identifier with the application's actual values.

### 🖆 Universal Link vs Custom URL Scheme

| Feature | Custom URL Scheme | Universal Link |
|---|---|---|
| URL format | `myapp://` | `https://` |
| Domain ownership | Not required | Required |
| Website fallback | Must be implemented separately | Can open the website |
| Application association | URL scheme registration | Associated Domains |
| Preferred for web sharing | Less suitable | Generally preferred |

# 🗁 Navigation State Management

Navigation state represents the current location and navigation history of an application.

Managing navigation state centrally becomes important as applications grow.

### 🖆 Navigation State in UIKit

UIKit exposes the navigation stack through `viewControllers`.

```swift
let controllers = navigationController?.viewControllers ?? []

print("Stack size:", controllers.count)
```

The navigation stack can be modified using push, pop, and set operations.

### 🖆 Navigation State in SwiftUI

SwiftUI allows navigation state to be controlled using a bound path.

```swift
@State private var path: [AppRoute] = []
```

Push a destination:

```swift
path.append(.profile)
```

Return to the root:

```swift
path.removeAll()
```

Remove the last destination:

```swift
if !path.isEmpty {
    path.removeLast()
}
```

### 🖆 Navigation State Flow

```mermaid
flowchart TD
    A["User Action"] --> B["Navigation Event"]
    B --> C["Update Navigation State"]
    C --> D["Navigation System"]
    D --> E["Render Destination"]
    E --> F["User Sees Screen"]
```

# 🗁 Navigation Architecture

For larger applications, navigation logic should be separated from individual screen implementations.

This improves maintainability, testability, and coordination between application features.

### 🖆 Coordinator Pattern

The Coordinator pattern moves navigation responsibilities into dedicated objects.

A coordinator determines which screen should be presented and how navigation transitions should occur.

```mermaid
flowchart TD
    A["Application"] --> B["App Coordinator"]
    B --> C["Authentication Coordinator"]
    B --> D["Main Coordinator"]
    D --> E["Home Screen"]
    D --> F["Profile Screen"]
    D --> G["Settings Screen"]
```

### 🖆 Basic Coordinator Protocol

```swift
import UIKit

protocol Coordinator: AnyObject {
    func start()
}
```

### 🖆 Main Coordinator

```swift
import UIKit

final class MainCoordinator: Coordinator {

    private let navigationController: UINavigationController

    init(navigationController: UINavigationController) {
        self.navigationController = navigationController
    }

    func start() {
        let homeVC = HomeViewController()

        homeVC.coordinator = self

        navigationController.setViewControllers(
            [homeVC],
            animated: false
        )
    }

    func showProfile() {
        let profileVC = ProfileViewController()

        navigationController.pushViewController(
            profileVC,
            animated: true
        )
    }
}
```

### 🖆 View Controller Integration

```swift
import UIKit

class HomeViewController: UIViewController {

    weak var coordinator: MainCoordinator?

    override func viewDidLoad() {
        super.viewDidLoad()

        title = "Home"
    }

    func openProfile() {
        coordinator?.showProfile()
    }
}
```

This is a simplified Coordinator implementation. Larger applications may use multiple coordinators, dependency injection, and explicit ownership management.

### 🖆 Benefits of the Coordinator Pattern

* Separates navigation from view controllers.
* Reduces screen-to-screen coupling.
* Makes navigation flows easier to test.
* Supports complex application workflows.
* Helps organize authentication and onboarding flows.

# 🗁 Navigation State Restoration

State restoration allows an application to preserve or reconstruct its navigation state after interruptions or process termination.

It helps users return to meaningful application content.

### 🖆 UIKit Restoration

UIKit supports state restoration through restoration identifiers and restoration callbacks.

Example:

```swift
override func viewDidLoad() {
    super.viewDidLoad()

    restorationIdentifier = "HomeViewController"
}
```

For navigation controllers, restoration configuration should also account for the navigation stack and the data required to reconstruct each destination.

### 🖆 SwiftUI Navigation Path Persistence

A SwiftUI navigation path can be encoded when its route types support `Codable`.

```swift
enum AppRoute: Hashable, Codable {
    case profile
    case settings
    case product(Int)
}
```

Persist a navigation path:

```swift
import SwiftUI

struct NavigationView: View {

    @State private var path: [AppRoute] = []

    @SceneStorage("navigationPath")
    private var storedPath = Data()

    var body: some View {
        NavigationStack(path: $path) {
            Text("Home")
                .navigationDestination(for: AppRoute.self) { route in
                    switch route {
                    case .profile:
                        Text("Profile")

                    case .settings:
                        Text("Settings")

                    case .product(let id):
                        Text("Product \(id)")
                    }
                }
        }
        .onAppear {
            if let restoredPath = try? JSONDecoder().decode(
                [AppRoute].self,
                from: storedPath
            ) {
                path = restoredPath
            }
        }
        .onChange(of: path) { _, newPath in
            storedPath = (try? JSONEncoder().encode(newPath)) ?? Data()
        }
    }
}
```

Persisting a route does not guarantee that the destination's underlying data still exists. Validate restored routes and reload their required data.

# 🗁 Authentication Navigation

Authentication flows often require navigation changes based on the user's login state.

### 🖆 Authentication Flow

```mermaid
flowchart TD
    A["Application Launch"] --> B{"Authenticated?"}
    B -->|No| C["Login Screen"]
    C --> D["Validate Credentials"]
    D --> E{"Login Successful?"}
    E -->|No| C
    E -->|Yes| F["Main Application"]
    B -->|Yes| F
    F --> G["Logout"]
    G --> C
```

### 🖆 SwiftUI Authentication Example

```swift
import SwiftUI

struct RootView: View {

    @State private var isAuthenticated = false

    var body: some View {
        Group {
            if isAuthenticated {
                MainTabView()
            } else {
                LoginView(
                    onLogin: {
                        isAuthenticated = true
                    }
                )
            }
        }
    }
}

struct LoginView: View {

    let onLogin: () -> Void

    var body: some View {
        VStack {
            Text("Login")
                .font(.largeTitle)

            Button("Sign In") {
                onLogin()
            }
        }
    }
}
```

This example demonstrates navigation based on authentication state. Real applications should use a dedicated authentication service and secure credential handling.

# 🗁 Navigation Testing

Navigation testing verifies that users can move between destinations correctly.

### 🖆 UIKit Navigation Testing

Test whether a navigation controller contains the expected screen.

```swift
import XCTest
import UIKit

final class NavigationTests: XCTestCase {

    func testPushViewController() {

        let homeVC = UIViewController()

        let navigationController = UINavigationController(
            rootViewController: homeVC
        )

        let detailsVC = UIViewController()

        navigationController.pushViewController(
            detailsVC,
            animated: false
        )

        XCTAssertEqual(
            navigationController.viewControllers.count,
            2
        )

        XCTAssertTrue(
            navigationController.topViewController === detailsVC
        )
    }
}
```

### 🖆 SwiftUI Navigation Testing

SwiftUI navigation can be tested through UI automation.

```swift
import XCTest

final class NavigationUITests: XCTestCase {

    func testOpenProfile() {

        let app = XCUIApplication()

        app.launch()

        app.buttons["Open Profile"].tap()

        XCTAssertTrue(
            app.staticTexts["Profile Screen"].exists
        )
    }
}
```

### 🖆 Navigation Test Cases

| Test Case | Expected Result |
|---|---|
| Open a destination | Correct screen appears |
| Return to previous screen | Previous screen appears |
| Return to root | Root screen appears |
| Select another tab | Correct tab becomes active |
| Present a modal | Modal appears |
| Dismiss a modal | Presenting screen becomes visible |
| Open a valid deep link | Correct destination opens |
| Open an invalid deep link | Invalid destination is rejected |
| Restore navigation | Valid previous state is reconstructed |
| Logout | Protected navigation state is cleared |

# 🗁 Navigation Best Practices

* Use stack navigation for hierarchical screen flows.
* Use tabs for major application sections.
* Use modal presentation for focused, temporary tasks.
* Keep navigation responsibilities separate from business logic.
* Use stable and meaningful route definitions.
* Validate deep-link destinations and incoming parameters.
* Prefer Universal Links for externally shared web destinations.
* Avoid unnecessarily deep navigation hierarchies.
* Preserve navigation state when it improves user experience.
* Clear protected navigation state when authentication changes.
* Keep navigation transitions predictable.
* Test navigation on different device sizes.
* Support accessibility for navigation controls.
* Avoid duplicating navigation state across unrelated components.

# 🗁 Common Navigation Problems

### 🖆 Navigation Controller Is Nil

Possible causes:

* The view controller is not embedded in a navigation controller.
* The controller was presented without a navigation controller.
* The navigation hierarchy was configured incorrectly.

Check the view controller's navigation controller:

```swift
print(navigationController as Any)
```

### 🖆 Navigation Stack Contains Duplicate Screens

Possible causes:

* Repeated push operations.
* Navigation events triggered multiple times.
* Missing state checks.

Inspect the current stack before performing navigation.

### 🖆 Deep Link Does Not Open the Application

Possible causes:

* Incorrect URL scheme configuration.
* Missing Associated Domains capability.
* Incorrect App ID or domain association.
* Invalid Apple App Site Association configuration.
* URL handling implemented in the wrong lifecycle location.

### 🖆 SwiftUI Navigation Does Not Update

Possible causes:

* Navigation path is not bound correctly.
* Route types do not conform to the required protocols.
* Destination mappings are missing.
* Navigation state is modified unexpectedly.

Check the navigation path and its destination definitions.

### 🖆 Modal Does Not Dismiss

Possible causes:

* Incorrect presentation ownership.
* Presentation state remains active.
* The wrong view controller is attempting dismissal.

Verify which component owns the presented interface and its presentation state.

# 🗁 Official Documentation and References

### 🖆 Apple UIKit Resources

* [UINavigationController](https://developer.apple.com/documentation/uikit/uinavigationcontroller)
* [UITabBarController](https://developer.apple.com/documentation/uikit/uitabbarcontroller)
* [UIViewController](https://developer.apple.com/documentation/uikit/uiviewcontroller)
* [View Controller Programming Guide](https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/)

### 🖆 Apple SwiftUI Resources

* [NavigationStack](https://developer.apple.com/documentation/swiftui/navigationstack)
* [NavigationSplitView](https://developer.apple.com/documentation/swiftui/navigationsplitview)
* [NavigationLink](https://developer.apple.com/documentation/swiftui/navigationlink)
* [TabView](https://developer.apple.com/documentation/swiftui/tabview)
* [SwiftUI Sheet Presentation](https://developer.apple.com/documentation/swiftui/view/sheet(ispresented:ondismiss:content:))
* [onOpenURL](https://developer.apple.com/documentation/swiftui/view/onopenurl(perform:))

### 🖆 Deep Linking Resources

* [Supporting Universal Links](https://developer.apple.com/documentation/xcode/supporting-universal-links-in-your-app)
* [Supporting Associated Domains](https://developer.apple.com/documentation/xcode/supporting-associated-domains)

# 🗁 Summary

iOS navigation provides structured mechanisms for moving between application screens and managing user workflows.

The essential concepts include:

* UIKit navigation controllers.
* Tab-based navigation.
* Modal presentation.
* SwiftUI NavigationStack.
* NavigationSplitView.
* Navigation state management.
* Deep links and Universal Links.
* Coordinator architecture.
* Authentication navigation.
* State restoration.
* Navigation testing.

A well-designed navigation system makes an application predictable, maintainable, and easier to use.
