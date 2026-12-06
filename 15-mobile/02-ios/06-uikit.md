# UIKit

UIKit is Apple's native user interface framework for building applications on iOS and other Apple platforms.

It provides the essential components for creating and managing application interfaces, including:

* Views and view hierarchies.
* View controllers.
* Navigation controllers.
* Table views and collection views.
* Buttons, labels, and text fields.
* Gesture recognizers.
* Animation and transitions.
* Touch and event handling.
* Application lifecycle integration.

UIKit uses an imperative programming model. Developers explicitly configure interface elements, manage their relationships, and update the interface when application data changes.

Although SwiftUI is Apple's newer declarative UI framework, UIKit remains important for maintaining existing applications, implementing advanced interface behavior, and integrating with system APIs.

# 🗁 Introduction to UIKit

UIKit provides the foundation for traditional iOS application interfaces.

### 🖆 UIKit Architecture

A typical UIKit application follows this structure:

```mermaid
flowchart TD
    A["iOS Application"] --> B["Application Lifecycle"]
    B --> C["Scene"]
    C --> D["Window"]
    D --> E["Root View Controller"]
    E --> F["View Controller"]
    F --> G["View Hierarchy"]
    G --> H["User Interface"]
```

### 🖆 UIKit vs SwiftUI

| Feature | UIKit | SwiftUI |
|---|---|---|
| Programming model | Imperative | Declarative |
| Interface definition | Swift code, Storyboards, XIBs | Swift code |
| Main UI component | UIView | View |
| Screen management | UIViewController | View composition |
| State management | Manually managed or architecture-based | Built-in state system |
| Layout | Auto Layout, frames | Declarative layout |
| Interface updates | Explicit updates | State-driven updates |
| Legacy support | Extensive | Depends on OS availability |
| Interoperability | Can host SwiftUI | Can embed UIKit |

UIKit and SwiftUI can coexist in the same application.

# 🗁 UIKit Project Structure

A UIKit application created using Xcode may contain the following files:

```text
MyUIKitApp/
├── AppDelegate.swift
├── SceneDelegate.swift
├── ViewController.swift
├── Main.storyboard
├── Assets.xcassets/
├── Info.plist
└── Supporting Files/
```

The exact structure depends on the Xcode template and application configuration.

### 🖆 AppDelegate

`AppDelegate` handles application-level lifecycle events and configuration.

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

### 🖆 SceneDelegate

`SceneDelegate` manages a particular application scene when the project uses the scene lifecycle.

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
    }
}
```

Not every modern UIKit application uses a `SceneDelegate`; lifecycle configuration depends on the application architecture.

# 🗁 UIView

`UIView` is the fundamental building block of UIKit interfaces.

It represents a rectangular region that can display content and respond to user interactions.

Examples include:

* Labels.
* Buttons.
* Image views.
* Text fields.
* Containers.
* Custom drawing surfaces.

### 🖆 Create a UIView

```swift
import UIKit

let containerView = UIView()

containerView.backgroundColor = .systemBlue

containerView.frame = CGRect(
    x: 20,
    y: 100,
    width: 300,
    height: 200
)
```

### 🖆 Add a Subview

```swift
let label = UILabel()

label.text = "Hello UIKit"
label.textColor = .white
label.textAlignment = .center

containerView.addSubview(label)
```

### 🖆 View Hierarchy

UIKit organizes interface elements into a parent-child hierarchy.

```mermaid
flowchart TD
    A["UIViewController"] --> B["Root UIView"]
    B --> C["Header UIView"]
    B --> D["Content UIView"]
    B --> E["Footer UIView"]
    C --> F["UILabel"]
    D --> G["UIImageView"]
    D --> H["UIButton"]
    E --> I["UILabel"]
```

A parent view manages its child views and their layout.

# 🗁 UIViewController

`UIViewController` manages a screen or a portion of an application's interface.

It is responsible for:

* Managing a view hierarchy.
* Handling screen-related lifecycle events.
* Responding to user interactions.
* Coordinating navigation.
* Managing presentation and dismissal.
* Connecting application data with interface elements.

### 🖆 Create a View Controller

```swift
import UIKit

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()

        view.backgroundColor = .systemBackground

        print("View loaded")
    }
}
```

### 🖆 Common View Controller Methods

| Method | Purpose |
|---|---|
| `viewDidLoad()` | Called after the view loads into memory |
| `viewWillAppear(_:)` | Called before the view appears |
| `viewDidAppear(_:)` | Called after the view appears |
| `viewWillDisappear(_:)` | Called before the view disappears |
| `viewDidDisappear(_:)` | Called after the view disappears |
| `viewWillLayoutSubviews()` | Called before laying out subviews |
| `viewDidLayoutSubviews()` | Called after laying out subviews |

### 🖆 View Controller Lifecycle

```mermaid
flowchart TD
    A["Create View Controller"] --> B["loadView()"]
    B --> C["viewDidLoad()"]
    C --> D["viewWillAppear()"]
    D --> E["Layout Subviews"]
    E --> F["viewDidAppear()"]
    F --> G["viewWillDisappear()"]
    G --> H["viewDidDisappear()"]
```

The lifecycle methods can be overridden to perform tasks at appropriate stages.

# 🗁 Interface Components

UIKit provides reusable controls for constructing application interfaces.

### 🖆 UILabel

`UILabel` displays static or dynamically updated text.

```swift
let titleLabel = UILabel()

titleLabel.text = "Welcome"
titleLabel.font = .boldSystemFont(ofSize: 24)
titleLabel.textColor = .label
titleLabel.textAlignment = .center
titleLabel.numberOfLines = 0
```

### 🖆 UIButton

`UIButton` provides an interactive button.

```swift
let button = UIButton(type: .system)

button.setTitle("Submit", for: .normal)

button.addTarget(
    self,
    action: #selector(submitButtonTapped),
    for: .touchUpInside
)
```

Add the action method to a view controller:

```swift
@objc func submitButtonTapped() {
    print("Button tapped")
}
```

### 🖆 UIImageView

`UIImageView` displays images.

```swift
let imageView = UIImageView()

imageView.image = UIImage(named: "AppLogo")
imageView.contentMode = .scaleAspectFit
imageView.clipsToBounds = true
```

### 🖆 UITextField

`UITextField` collects single-line text input.

```swift
let textField = UITextField()

textField.placeholder = "Enter your email"
textField.borderStyle = .roundedRect
textField.keyboardType = .emailAddress
textField.autocapitalizationType = .none
```

### 🖆 UITextView

`UITextView` provides multiline text editing and display.

```swift
let textView = UITextView()

textView.text = "Enter your description"
textView.font = .systemFont(ofSize: 16)
textView.backgroundColor = .secondarySystemBackground
```

### 🖆 UISwitch

`UISwitch` provides a Boolean toggle control.

```swift
let settingsSwitch = UISwitch()

settingsSwitch.isOn = true

settingsSwitch.addTarget(
    self,
    action: #selector(switchChanged),
    for: .valueChanged
)
```

```swift
@objc func switchChanged(_ sender: UISwitch) {
    print("Enabled:", sender.isOn)
}
```

### 🖆 UISlider

`UISlider` allows users to select a value within a range.

```swift
let slider = UISlider()

slider.minimumValue = 0
slider.maximumValue = 100
slider.value = 50

slider.addTarget(
    self,
    action: #selector(sliderChanged),
    for: .valueChanged
)
```

### 🖆 UIActivityIndicatorView

`UIActivityIndicatorView` displays a loading indicator.

```swift
let indicator = UIActivityIndicatorView(style: .large)

indicator.startAnimating()
```

# 🗁 Auto Layout

Auto Layout is UIKit's constraint-based layout system.

It allows interface elements to adapt to different screen sizes, orientations, and device configurations.

### 🖆 Auto Layout Concepts

Constraints define relationships between interface elements.

Common attributes include:

* Top.
* Bottom.
* Leading.
* Trailing.
* Width.
* Height.
* Center X.
* Center Y.

### 🖆 Create Constraints Programmatically

```swift
import UIKit

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()

        let label = UILabel()

        label.text = "Welcome"
        label.translatesAutoresizingMaskIntoConstraints = false

        view.addSubview(label)

        NSLayoutConstraint.activate([
            label.centerXAnchor.constraint(
                equalTo: view.centerXAnchor
            ),

            label.centerYAnchor.constraint(
                equalTo: view.centerYAnchor
            )
        ])
    }
}
```

### 🖆 Constraint Relationships

```mermaid
flowchart TD
    A["Parent View"] --> B["Child View"]
    B --> C["Top Constraint"]
    B --> D["Leading Constraint"]
    B --> E["Width Constraint"]
    B --> F["Height Constraint"]
    B --> G["Center Constraint"]
```

### 🖆 Stack Views

`UIStackView` simplifies the arrangement of multiple views.

```swift
let firstLabel = UILabel()
firstLabel.text = "First"

let secondLabel = UILabel()
secondLabel.text = "Second"

let stackView = UIStackView(
    arrangedSubviews: [
        firstLabel,
        secondLabel
    ]
)

stackView.axis = .vertical
stackView.spacing = 12
stackView.alignment = .fill
stackView.distribution = .fillEqually
```

### 🖆 Stack View Properties

| Property | Purpose |
|---|---|
| `axis` | Horizontal or vertical arrangement |
| `spacing` | Space between arranged views |
| `alignment` | Cross-axis alignment |
| `distribution` | Main-axis space distribution |
| `isLayoutMarginsRelativeArrangement` | Uses layout margins for arrangement |

# 🗁 UITableView

`UITableView` displays data in a vertically scrolling list of rows.

It is commonly used for:

* Contact lists.
* Settings screens.
* Messages.
* Transaction histories.
* Product listings.

### 🖆 Basic UITableView Implementation

```swift
import UIKit

class UserListViewController: UIViewController,
                              UITableViewDataSource {

    private let tableView = UITableView()

    private let users = [
        "Alex",
        "John",
        "Sarah",
        "David"
    ]

    override func viewDidLoad() {
        super.viewDidLoad()

        tableView.dataSource = self

        view.addSubview(tableView)

        tableView.frame = view.bounds
    }

    func tableView(
        _ tableView: UITableView,
        numberOfRowsInSection section: Int
    ) -> Int {
        users.count
    }

    func tableView(
        _ tableView: UITableView,
        cellForRowAt indexPath: IndexPath
    ) -> UITableViewCell {

        let cell = UITableViewCell(
            style: .default,
            reuseIdentifier: nil
        )

        cell.textLabel?.text = users[indexPath.row]

        return cell
    }
}
```

For production applications, use reusable cells and register or dequeue them with reuse identifiers rather than creating a new cell for every request.

### 🖆 UITableView Components

| Component | Purpose |
|---|---|
| `UITableView` | Main list container |
| `UITableViewCell` | Individual row |
| `UITableViewDataSource` | Supplies list data |
| `UITableViewDelegate` | Handles interactions and presentation |
| `IndexPath` | Identifies a row and section |

### 🖆 Cell Reuse

Cell reuse improves performance by recycling existing cells.

```swift
tableView.register(
    UITableViewCell.self,
    forCellReuseIdentifier: "UserCell"
)
```

Dequeue a reusable cell:

```swift
let cell = tableView.dequeueReusableCell(
    withIdentifier: "UserCell",
    for: indexPath
)
```

# 🗁 UICollectionView

`UICollectionView` displays data in customizable layouts.

It supports:

* Grid layouts.
* Horizontal collections.
* Vertical collections.
* Custom layouts.
* Supplementary views.
* Section-based data.
* Compositional layouts.

### 🖆 UICollectionView Architecture

```mermaid
flowchart TD
    A["UICollectionView"] --> B["Layout"]
    A --> C["Data Source"]
    A --> D["Delegate"]
    A --> E["Cells"]
    C --> F["Collection Data"]
    B --> G["Item Positioning"]
    D --> H["User Interactions"]
```

### 🖆 Basic Collection View Setup

```swift
import UIKit

class ProductCollectionViewController:
    UIViewController,
    UICollectionViewDataSource {

    private var collectionView: UICollectionView!

    private let products = [
        "Laptop",
        "Phone",
        "Tablet",
        "Monitor"
    ]

    override func viewDidLoad() {
        super.viewDidLoad()

        let layout = UICollectionViewFlowLayout()

        layout.itemSize = CGSize(
            width: 150,
            height: 120
        )

        layout.minimumInteritemSpacing = 12
        layout.minimumLineSpacing = 12

        collectionView = UICollectionView(
            frame: view.bounds,
            collectionViewLayout: layout
        )

        collectionView.backgroundColor = .systemBackground

        collectionView.register(
            UICollectionViewCell.self,
            forCellWithReuseIdentifier: "ProductCell"
        )

        collectionView.dataSource = self

        view.addSubview(collectionView)
    }

    func collectionView(
        _ collectionView: UICollectionView,
        numberOfItemsInSection section: Int
    ) -> Int {
        products.count
    }

    func collectionView(
        _ collectionView: UICollectionView,
        cellForItemAt indexPath: IndexPath
    ) -> UICollectionViewCell {

        let cell = collectionView.dequeueReusableCell(
            withReuseIdentifier: "ProductCell",
            for: indexPath
        )

        cell.backgroundColor = .systemBlue

        return cell
    }
}
```

# 🗁 Navigation Controller

`UINavigationController` manages hierarchical navigation between view controllers.

It provides a navigation bar and a navigation stack.

### 🖆 Navigation Stack

```mermaid
flowchart TD
    A["HomeViewController"] --> B["ProfileViewController"]
    B --> C["SettingsViewController"]
    C --> D["DetailsViewController"]
```

### 🖆 Push Navigation

```swift
let profileVC = ProfileViewController()

navigationController?.pushViewController(
    profileVC,
    animated: true
)
```

### 🖆 Pop Navigation

```swift
navigationController?.popViewController(
    animated: true
)
```

### 🖆 Return to Root

```swift
navigationController?.popToRootViewController(
    animated: true
)
```

### 🖆 Configure Navigation Controller

```swift
let homeVC = ViewController()

let navigationController = UINavigationController(
    rootViewController: homeVC
)
```

# 🗁 Tab Bar Controller

`UITabBarController` provides tab-based navigation.

### 🖆 Basic Tab Bar Setup

```swift
import UIKit

let homeVC = UIViewController()
homeVC.view.backgroundColor = .systemBackground

homeVC.tabBarItem = UITabBarItem(
    title: "Home",
    image: UIImage(systemName: "house"),
    tag: 0
)

let profileVC = UIViewController()
profileVC.view.backgroundColor = .systemBackground

profileVC.tabBarItem = UITabBarItem(
    title: "Profile",
    image: UIImage(systemName: "person"),
    tag: 1
)

let tabBarController = UITabBarController()

tabBarController.viewControllers = [
    UINavigationController(rootViewController: homeVC),
    UINavigationController(rootViewController: profileVC)
]
```

# 🗁 Modal Presentation

UIKit supports presenting one view controller over another.

### 🖆 Present a View Controller

```swift
let detailsVC = DetailsViewController()

detailsVC.modalPresentationStyle = .automatic

present(
    detailsVC,
    animated: true
)
```

### 🖆 Dismiss a View Controller

```swift
dismiss(
    animated: true
)
```

### 🖆 Presentation Styles

Common presentation styles include:

| Style | Description |
|---|---|
| `.automatic` | Uses the system's preferred presentation |
| `.fullScreen` | Covers the presenting screen |
| `.pageSheet` | Presents a sheet |
| `.formSheet` | Presents a form-style sheet |
| `.overFullScreen` | Covers the screen while preserving the presenting view underneath |

Actual appearance depends on the device and presentation context.

# 🗁 Storyboards and XIB Files

UIKit supports visual interface design through Storyboards and XIB files.

### 🖆 Storyboards

A Storyboard represents application screens and their relationships in a visual editor.

Developers can configure:

* View controllers.
* Interface elements.
* Auto Layout constraints.
* Navigation relationships.
* Segues.
* Initial view controllers.

### 🖆 XIB Files

XIB files define individual interface components or view hierarchies.

They are useful for reusable custom views and table or collection view cells.

### 🖆 Storyboard vs XIB

| Feature | Storyboard | XIB |
|---|---|---|
| Screen organization | Multiple screens | Usually one interface hierarchy |
| Navigation relationships | Supported visually | Not intended for screen-flow management |
| Reusable components | Possible | Common use case |
| Interface design | Visual editor | Visual editor |

# 🗁 Event Handling

UIKit uses target-action, delegate, and gesture-recognition patterns to handle user interactions.

### 🖆 Target-Action Pattern

```swift
button.addTarget(
    self,
    action: #selector(buttonTapped),
    for: .touchUpInside
)

@objc func buttonTapped() {
    print("Button tapped")
}
```

### 🖆 Delegate Pattern

Delegates allow one object to communicate events or decisions to another object.

Example using `UITextFieldDelegate`:

```swift
import UIKit

class LoginViewController: UIViewController,
                           UITextFieldDelegate {

    let usernameField = UITextField()

    override func viewDidLoad() {
        super.viewDidLoad()

        usernameField.delegate = self
    }

    func textFieldShouldReturn(
        _ textField: UITextField
    ) -> Bool {

        textField.resignFirstResponder()

        return true
    }
}
```

### 🖆 Gesture Recognizers

UIKit provides gesture recognizers for common touch interactions.

| Gesture Recognizer | Purpose |
|---|---|
| `UITapGestureRecognizer` | Tap |
| `UILongPressGestureRecognizer` | Long press |
| `UIPanGestureRecognizer` | Drag or pan |
| `UISwipeGestureRecognizer` | Swipe |
| `UIPinchGestureRecognizer` | Pinch |
| `UIRotationGestureRecognizer` | Rotation |

Example:

```swift
let tapGesture = UITapGestureRecognizer(
    target: self,
    action: #selector(handleTap)
)

view.addGestureRecognizer(tapGesture)

@objc func handleTap() {
    print("View tapped")
}
```

# 🗁 Animation

UIKit provides animation APIs for changing view properties smoothly.

### 🖆 UIView Animation

```swift
UIView.animate(
    withDuration: 0.3,
    animations: {
        self.view.backgroundColor = .systemBlue
    }
)
```

### 🖆 Animate View Position

```swift
UIView.animate(
    withDuration: 0.5,
    animations: {
        self.button.center.x += 100
    }
)
```

### 🖆 Animation Options

UIKit supports animation configuration such as:

* Duration.
* Delay.
* Animation curves.
* Repeat behavior.
* Autoreverse.
* Spring damping.
* Initial velocity.

Example:

```swift
UIView.animate(
    withDuration: 0.6,
    delay: 0,
    usingSpringWithDamping: 0.7,
    initialSpringVelocity: 0.5,
    options: [.curveEaseInOut],
    animations: {
        self.view.transform = CGAffineTransform(
            scaleX: 1.1,
            y: 1.1
        )
    }
)
```

# 🗁 Application Lifecycle

UIKit applications operate through application and scene lifecycle events.

### 🖆 Application Lifecycle

Important application delegate methods include:

| Method | Purpose |
|---|---|
| `application(_:didFinishLaunchingWithOptions:)` | Application launch configuration |
| `applicationDidBecomeActive(_:)` | Application becomes active |
| `applicationWillResignActive(_:)` | Application is about to become inactive |
| `applicationDidEnterBackground(_:)` | Application enters background |
| `applicationWillEnterForeground(_:)` | Application is moving toward foreground |
| `applicationWillTerminate(_:)` | Application is about to terminate |

Some lifecycle events are handled at the scene level when scenes are enabled.

### 🖆 Scene Lifecycle

Common scene delegate methods include:

* `scene(_:willConnectTo:options:)`
* `sceneDidBecomeActive(_:)`
* `sceneWillResignActive(_:)`
* `sceneWillEnterForeground(_:)`
* `sceneDidEnterBackground(_:)`

### 🖆 Lifecycle Flow

```mermaid
flowchart TD
    A["Not Running"] --> B["Launch"]
    B --> C["Foreground"]
    C --> D["Active"]
    D --> E["Inactive"]
    E --> C
    E --> F["Background"]
    F --> G["Suspended"]
    G --> H["Terminated"]
```

# 🗁 UIKit and SwiftUI Interoperability

UIKit and SwiftUI can be integrated in both directions.

### 🖆 Use UIKit Views in SwiftUI

`UIViewRepresentable` wraps a UIKit view so it can be used inside a SwiftUI hierarchy.

```swift
import SwiftUI
import UIKit

struct UIKitLabel: UIViewRepresentable {

    func makeUIView(context: Context) -> UILabel {
        let label = UILabel()

        label.text = "UIKit View"
        label.textAlignment = .center

        return label
    }

    func updateUIView(
        _ uiView: UILabel,
        context: Context
    ) {
        // Update the UIKit view.
    }
}
```

### 🖆 Use UIKit View Controllers in SwiftUI

`UIViewControllerRepresentable` wraps a UIKit view controller.

```swift
import SwiftUI
import UIKit

struct UIKitControllerWrapper: UIViewControllerRepresentable {

    func makeUIViewController(
        context: Context
    ) -> UIViewController {

        let controller = UIViewController()

        controller.view.backgroundColor = .systemBlue

        return controller
    }

    func updateUIViewController(
        _ uiViewController: UIViewController,
        context: Context
    ) {
        // Update the controller.
    }
}
```

### 🖆 Host SwiftUI Inside UIKit

`UIHostingController` embeds a SwiftUI view in a UIKit application.

```swift
import UIKit
import SwiftUI

let hostingController = UIHostingController(
    rootView: ContentView()
)
```

This is useful when gradually migrating an existing UIKit application to SwiftUI.

# 🗁 Accessibility

UIKit provides accessibility APIs for supporting users with different abilities.

### 🖆 Accessibility Properties

```swift
button.accessibilityLabel = "Submit form"

button.accessibilityHint = "Submits your information"

button.accessibilityTraits = .button
```

### 🖆 Accessibility Best Practices

* Provide meaningful accessibility labels.
* Configure appropriate accessibility traits.
* Support Dynamic Type.
* Maintain sufficient color contrast.
* Test with VoiceOver.
* Avoid relying exclusively on color.
* Group related accessibility elements appropriately.

# 🗁 Testing UIKit Applications

UIKit applications can be tested using XCTest and XCUITest.

### 🖆 Unit Testing

Unit tests verify application logic independently of the complete interface.

```swift
import XCTest

final class CalculatorTests: XCTestCase {

    func testAddition() {

        let result = 10 + 20

        XCTAssertEqual(result, 30)
    }
}
```

### 🖆 UI Testing

UI tests interact with application interfaces through accessibility identifiers and other supported queries.

Example:

```swift
import XCTest

final class LoginUITests: XCTestCase {

    func testLoginButtonExists() {

        let app = XCUIApplication()

        app.launch()

        let loginButton = app.buttons["Login"]

        XCTAssertTrue(loginButton.exists)
    }
}
```

### 🖆 Testing Tools

| Tool | Purpose |
|---|---|
| XCTest | Unit and integration testing |
| XCUITest | Automated interface testing |
| Instruments | Performance analysis |
| Accessibility Inspector | Accessibility inspection |
| Xcode Debugger | Runtime debugging |

# 🗁 Performance Optimization

UIKit performance depends on efficient view management, rendering, memory usage, and data processing.

### 🖆 Reuse Table and Collection Cells

Use cell reuse to reduce unnecessary view creation.

### 🖆 Avoid Expensive Main-Thread Work

Keep expensive operations away from the main thread.

Use concurrency APIs for suitable background tasks and update UIKit interfaces on the main thread.

### 🖆 Optimize Image Handling

* Use appropriately sized images.
* Avoid repeatedly decoding large images during scrolling.
* Cache reusable image data.
* Avoid unnecessary image transformations.

### 🖆 Reduce Unnecessary Layout Work

* Avoid excessive nested view hierarchies.
* Use Auto Layout efficiently.
* Avoid repeatedly changing constraints without need.
* Use stack views where they simplify layout.

### 🖆 Use Instruments

Instruments helps analyze:

* CPU usage.
* Memory allocations.
* Memory leaks.
* Animation performance.
* Application launch time.
* Main-thread activity.

# 🗁 Memory Management

UIKit uses Automatic Reference Counting (ARC) to manage object memory.

### 🖆 Strong References

Strong references keep objects alive.

```swift
class User {
    var name = "Alex"
}

var user: User? = User()
```

### 🖆 Weak References

Weak references do not keep an object alive.

```swift
class ProfileViewController: UIViewController {

    weak var delegate: ProfileDelegate?
}
```

### 🖆 Retain Cycles

A retain cycle occurs when objects hold strong references to each other, preventing deallocation.

Closures can also create retain cycles.

Use weak or unowned captures where appropriate.

```swift
someService.loadData { [weak self] result in
    guard let self else {
        return
    }

    self.handle(result)
}
```

# 🗁 UIKit Best Practices

* Use view controllers for screen-level responsibilities.
* Keep business logic separate from presentation logic.
* Prefer Auto Layout over hardcoded screen coordinates.
* Reuse table and collection view cells.
* Use delegates and target-action appropriately.
* Keep view hierarchies manageable.
* Handle application and scene lifecycle events correctly.
* Use ARC-aware memory management.
* Perform expensive operations away from the main thread.
* Keep UIKit interface updates on the main thread.
* Support accessibility and Dynamic Type.
* Test across different device sizes and OS versions.
* Use Instruments to identify performance problems.
* Use SwiftUI interoperability when it provides practical value.

# 🗁 Common UIKit Problems

### 🖆 Auto Layout Constraint Conflicts

Common causes:

* Contradictory constraints.
* Incorrect priorities.
* Missing dimensions.
* Incorrect view relationships.

Use Xcode's constraint diagnostics to identify conflicting constraints.

### 🖆 Interface Not Updating

Possible causes:

* UI updates occur outside the main thread.
* The view is not connected correctly.
* The data source does not reflect the latest data.
* The interface update method is not called.

### 🖆 Memory Leaks

Possible causes:

* Strong reference cycles.
* Closures capturing their owner strongly.
* Objects retained longer than necessary.

Use Xcode's Memory Graph Debugger and Instruments to investigate.

### 🖆 Table View Performance Problems

Possible causes:

* Missing cell reuse.
* Expensive image processing.
* Synchronous network requests.
* Complex cell layouts.

Use reusable cells, asynchronous loading, and efficient layout configuration.

# 🗁 Official Documentation and References

### 🖆 Apple Resources

* [UIKit Documentation](https://developer.apple.com/documentation/uikit)
* [UIView Documentation](https://developer.apple.com/documentation/uikit/uiview)
* [UIViewController Documentation](https://developer.apple.com/documentation/uikit/uiviewcontroller)
* [Auto Layout Guide](https://developer.apple.com/library/archive/documentation/UserExperience/Conceptual/AutolayoutPG/)
* [UITableView Documentation](https://developer.apple.com/documentation/uikit/uitableview)
* [UICollectionView Documentation](https://developer.apple.com/documentation/uikit/uicollectionview)
* [UINavigationController Documentation](https://developer.apple.com/documentation/uikit/uinavigationcontroller)
* [XCTest Documentation](https://developer.apple.com/documentation/xctest)
* [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)

# 🗁 Summary

UIKit is a mature framework for developing native Apple application interfaces.

Its major concepts include:

* UIView and view hierarchies.
* UIViewController and lifecycle management.
* Interface controls.
* Auto Layout.
* Table views and collection views.
* Navigation and modal presentation.
* Event handling and gesture recognizers.
* Animation.
* UIKit and SwiftUI interoperability.
* Accessibility.
* Testing and performance optimization.
* Memory management.
