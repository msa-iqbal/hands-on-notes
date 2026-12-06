# View Controllers

View Controllers are a fundamental part of UIKit application development. They manage application screens, coordinate user interactions, and control the presentation of interface content.

A View Controller acts as an intermediary between the application's data and its visual interface. It manages a view hierarchy and responds to lifecycle events, user actions, navigation requests, and system events.

Although SwiftUI provides a modern declarative approach to interface development, understanding UIKit View Controllers remains important for maintaining existing applications and integrating UIKit components into SwiftUI projects.

# 🗁 Introduction to View Controllers

A View Controller is an object responsible for managing a portion of an application's user interface.

In UIKit, most screen-based interfaces are managed by subclasses of `UIViewController`.

### 🖆 Main Responsibilities

* Manage a screen's view hierarchy.
* Configure interface elements.
* Handle user interactions.
* Coordinate data presentation.
* Respond to lifecycle events.
* Manage navigation and presentation.
* Coordinate with other View Controllers.
* Adapt interfaces to system changes.

### 🖆 View Controller Architecture

```mermaid id="s8f3kp"
flowchart TD
    A["View Controller"] --> B["View"]
    A --> C["Model"]
    A --> D["User Interaction"]
    A --> E["Navigation"]

    B --> F["Labels / Buttons / Images"]
    C --> G["Application Data"]
    D --> H["Actions and Events"]
    E --> I["Other View Controllers"]
```

# 🗁 UIViewController

`UIViewController` is the base class for managing UIKit application screens.

Developers create custom View Controllers by subclassing it.

### 🖆 Basic View Controller

```swift
import UIKit

class HomeViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()

        view.backgroundColor = .systemBackground

        print("Home screen loaded")
    }
}
```

### 🖆 Understanding the Code

| Component | Purpose |
|---|---|
| `import UIKit` | Imports UIKit |
| `UIViewController` | Base View Controller class |
| `viewDidLoad()` | Called after the view is loaded into memory |
| `super.viewDidLoad()` | Calls the superclass implementation |
| `view` | Root view managed by the controller |
| `.systemBackground` | Adaptive system background color |

# 🗁 View Controller Lifecycle

A View Controller passes through several lifecycle methods as its view is loaded, displayed, hidden, and removed.

Understanding these methods helps developers perform setup, update interfaces, and manage resources at appropriate times.

### 🖆 Main Lifecycle Methods

| Method | Description |
|---|---|
| `loadView()` | Creates the controller's root view |
| `viewDidLoad()` | Called after the view is loaded |
| `viewWillAppear(_:)` | Called before the view appears |
| `viewIsAppearing(_:)` | Called as the view is about to appear, on supported iOS versions |
| `viewDidAppear(_:)` | Called after the view appears |
| `viewWillDisappear(_:)` | Called before the view disappears |
| `viewDidDisappear(_:)` | Called after the view disappears |

### 🖆 Lifecycle Flow

```mermaid id="l9nq7u"
flowchart TD
    A["Create View Controller"] --> B["loadView()"]
    B --> C["viewDidLoad()"]
    C --> D["viewWillAppear()"]
    D --> E["viewIsAppearing()"]
    E --> F["viewDidAppear()"]
    F --> G["viewWillDisappear()"]
    G --> H["viewDidDisappear()"]
```

The `viewIsAppearing(_:)` method is available on iOS 17 and later. Lifecycle behavior can vary depending on how a controller is presented, removed, or managed by a container.

### 🖆 Example Lifecycle Implementation

```swift
import UIKit

class ProfileViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()

        print("1. View loaded")
    }

    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)

        print("2. View will appear")
    }

    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)

        print("3. View appeared")
    }

    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)

        print("4. View will disappear")
    }

    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)

        print("5. View disappeared")
    }
}
```

### 🖆 Choosing the Correct Lifecycle Method

| Requirement | Recommended Method |
|---|---|
| Initial interface setup | `viewDidLoad()` |
| Refresh data before display | `viewWillAppear(_:)` |
| Update layout using final appearance geometry | `viewIsAppearing(_:)` |
| Start appearance-related animations | `viewDidAppear(_:)` |
| Prepare to leave the screen | `viewWillDisappear(_:)` |
| Stop appearance-related activity | `viewDidDisappear(_:)` |

Avoid placing expensive repeated operations inside lifecycle methods that execute every time a screen appears.

# 🗁 Creating a View Controller

A UIKit View Controller can be created using Xcode or directly through Swift code.

### 🖆 Create a Swift File

1. Open the Xcode project.
2. Right-click the appropriate project group.
3. Select **New File**.
4. Choose Swift File.
5. Name it `HomeViewController.swift`.
6. Import UIKit.
7. Create a subclass of `UIViewController`.

Example:

```swift
import UIKit

class HomeViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()

        configureInterface()
    }

    private func configureInterface() {
        view.backgroundColor = .systemBackground
    }
}
```

# 🗁 Creating User Interface Elements Programmatically

UIKit allows developers to create interface elements using Swift code.

Common UIKit components include:

| Component | Purpose |
|---|---|
| `UILabel` | Display text |
| `UIButton` | Handle button interactions |
| `UIImageView` | Display images |
| `UITextField` | Accept text input |
| `UITextView` | Display and edit multiline text |
| `UITableView` | Display list-based content |
| `UICollectionView` | Display flexible collections |
| `UIScrollView` | Support scrolling |
| `UIStackView` | Arrange views in a stack |

### 🖆 Example UILabel

```swift
import UIKit

class HomeViewController: UIViewController {

    private let titleLabel = UILabel()

    override func viewDidLoad() {
        super.viewDidLoad()

        titleLabel.text = "Welcome to iOS"
        titleLabel.font = .boldSystemFont(ofSize: 28)
        titleLabel.textAlignment = .center

        titleLabel.translatesAutoresizingMaskIntoConstraints = false

        view.addSubview(titleLabel)

        NSLayoutConstraint.activate([
            titleLabel.centerXAnchor.constraint(
                equalTo: view.centerXAnchor
            ),
            titleLabel.centerYAnchor.constraint(
                equalTo: view.centerYAnchor
            )
        ])
    }
}
```

### 🖆 Example UIButton

```swift
import UIKit

class HomeViewController: UIViewController {

    private let actionButton = UIButton(type: .system)

    override func viewDidLoad() {
        super.viewDidLoad()

        actionButton.setTitle("Get Started", for: .normal)

        actionButton.addTarget(
            self,
            action: #selector(buttonTapped),
            for: .touchUpInside
        )

        actionButton.translatesAutoresizingMaskIntoConstraints = false

        view.addSubview(actionButton)

        NSLayoutConstraint.activate([
            actionButton.centerXAnchor.constraint(
                equalTo: view.centerXAnchor
            ),
            actionButton.centerYAnchor.constraint(
                equalTo: view.centerYAnchor
            )
        ])
    }

    @objc private func buttonTapped() {
        print("Button tapped")
    }
}
```

# 🗁 View Hierarchy

A View Controller manages a hierarchy of views.

The root view is accessible through the `view` property. Additional interface elements are added as subviews.

### 🖆 View Hierarchy Example

```mermaid id="x7m2pr"
flowchart TD
    A["UIViewController"] --> B["Root UIView"]
    B --> C["UILabel"]
    B --> D["UIButton"]
    B --> E["UIImageView"]
    B --> F["UIStackView"]
    F --> G["UITextField"]
    F --> H["UIButton"]
```

### 🖆 Adding Subviews

```swift
let label = UILabel()
let button = UIButton(type: .system)

view.addSubview(label)
view.addSubview(button)
```

### 🖆 Removing a Subview

```swift
label.removeFromSuperview()
```

### 🖆 Accessing Parent and Child Views

UIKit provides properties and methods to inspect view relationships.

```swift
let parentView = label.superview
let childViews = view.subviews
```

# 🗁 Auto Layout and Constraints

Auto Layout defines relationships between interface elements to calculate their positions and sizes.

It helps create responsive interfaces for different screen sizes and orientations.

### 🖆 Common Layout Constraints

| Constraint | Purpose |
|---|---|
| `topAnchor` | Top position |
| `bottomAnchor` | Bottom position |
| `leadingAnchor` | Leading edge |
| `trailingAnchor` | Trailing edge |
| `centerXAnchor` | Horizontal center |
| `centerYAnchor` | Vertical center |
| `widthAnchor` | Width |
| `heightAnchor` | Height |

### 🖆 Auto Layout Example

```swift
import UIKit

class HomeViewController: UIViewController {

    private let titleLabel = UILabel()

    override func viewDidLoad() {
        super.viewDidLoad()

        titleLabel.text = "My Application"
        titleLabel.font = .boldSystemFont(ofSize: 24)

        titleLabel.translatesAutoresizingMaskIntoConstraints = false

        view.addSubview(titleLabel)

        NSLayoutConstraint.activate([
            titleLabel.topAnchor.constraint(
                equalTo: view.safeAreaLayoutGuide.topAnchor,
                constant: 30
            ),
            titleLabel.centerXAnchor.constraint(
                equalTo: view.centerXAnchor
            )
        ])
    }
}
```

### 🖆 Safe Area

The safe area represents the portion of a view that is unobstructed by system interface elements and applicable container content.

Use `safeAreaLayoutGuide` to position content appropriately.

```swift
titleLabel.topAnchor.constraint(
    equalTo: view.safeAreaLayoutGuide.topAnchor,
    constant: 20
)
```

# 🗁 View Controller Communication

Different View Controllers frequently need to exchange information.

UIKit supports several communication techniques.

### 🖆 Passing Data Through Properties

One controller can pass information to another through its properties.

Example:

```swift
import UIKit

class ProfileViewController: UIViewController {

    var username: String = ""

    override func viewDidLoad() {
        super.viewDidLoad()

        print("Username: \(username)")
    }
}
```

The presenting controller can configure the destination before displaying it.

```swift
let profileVC = ProfileViewController()

profileVC.username = "Alex"

navigationController?.pushViewController(
    profileVC,
    animated: true
)
```

### 🖆 Delegation

Delegation allows one object to communicate events or results to another object through a protocol.

Example:

```swift
import UIKit

protocol ProfileDelegate: AnyObject {
    func didUpdateUsername(_ username: String)
}

class ProfileViewController: UIViewController {

    weak var delegate: ProfileDelegate?

    func updateProfile() {
        delegate?.didUpdateUsername("Alex")
    }
}
```

### 🖆 Closures

Closures provide another way to communicate results.

```swift
import UIKit

class ProfileViewController: UIViewController {

    var onUsernameUpdated: ((String) -> Void)?

    func updateProfile() {
        onUsernameUpdated?("Alex")
    }
}
```

When using closures for communication, consider ownership and retain cycles. Capture references weakly when necessary.

### 🖆 Communication Techniques

| Technique | Suitable Usage |
|---|---|
| Properties | Passing initial data |
| Delegation | Reporting events to another object |
| Closures | Returning results or handling callbacks |
| Notifications | Broadcasting events to multiple observers |
| Shared model | Accessing common application state |

# 🗁 Navigation Controllers

`UINavigationController` manages a stack of View Controllers and provides hierarchical navigation.

It is commonly used when users navigate from one screen to another.

### 🖆 Navigation Stack

```mermaid id="6gzj4x"
flowchart TD
    A["Navigation Controller"] --> B["Home View Controller"]
    B --> C["Profile View Controller"]
    C --> D["Settings View Controller"]
```

### 🖆 Creating a Navigation Controller

```swift
import UIKit

let homeVC = HomeViewController()

let navigationController = UINavigationController(
    rootViewController: homeVC
)
```

### 🖆 Push Navigation

Push adds a new View Controller to the navigation stack.

```swift
let profileVC = ProfileViewController()

navigationController?.pushViewController(
    profileVC,
    animated: true
)
```

### 🖆 Pop Navigation

Pop removes the top View Controller and returns to the previous screen.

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

# 🗁 Modal Presentation

Modal presentation displays a View Controller above the current interface.

It is useful for workflows that are separate from the main navigation hierarchy.

### 🖆 Present a View Controller

```swift
let detailsVC = DetailsViewController()

present(
    detailsVC,
    animated: true
)
```

### 🖆 Dismiss a View Controller

```swift
dismiss(animated: true)
```

### 🖆 Modal Presentation Styles

UIKit supports different modal presentation styles.

| Style | Description |
|---|---|
| `.fullScreen` | Covers the presenting screen |
| `.pageSheet` | Presents a sheet-style interface |
| `.formSheet` | Presents a form-style sheet |
| `.overFullScreen` | Covers the screen while allowing the presenting view to remain underneath |
| `.currentContext` | Presents within a designated presentation context |

Availability and visual behavior depend on the device, operating system, and presentation configuration.

### 🖆 Configure Presentation Style

```swift
let detailsVC = DetailsViewController()

detailsVC.modalPresentationStyle = .pageSheet

present(detailsVC, animated: true)
```

# 🗁 Tab Bar Controllers

`UITabBarController` manages multiple View Controllers using a tab-based interface.

It is commonly used for applications with several primary sections.

### 🖆 Tab Bar Structure

```mermaid id="0d9zsv"
flowchart TD
    A["UITabBarController"] --> B["Home"]
    A --> C["Search"]
    A --> D["Profile"]
    A --> E["Settings"]
```

### 🖆 Creating a Tab Bar Controller

```swift
import UIKit

let tabBarController = UITabBarController()

let homeVC = HomeViewController()
let profileVC = ProfileViewController()

homeVC.tabBarItem = UITabBarItem(
    title: "Home",
    image: UIImage(systemName: "house"),
    selectedImage: UIImage(systemName: "house.fill")
)

profileVC.tabBarItem = UITabBarItem(
    title: "Profile",
    image: UIImage(systemName: "person"),
    selectedImage: UIImage(systemName: "person.fill")
)

tabBarController.viewControllers = [
    UINavigationController(rootViewController: homeVC),
    UINavigationController(rootViewController: profileVC)
]
```

# 🗁 Container View Controllers

Container View Controllers manage other View Controllers as child controllers.

Common UIKit containers include:

* `UINavigationController`.
* `UITabBarController`.
* `UISplitViewController`.
* Custom container controllers.

### 🖆 Child View Controller Management

UIKit provides methods for managing child controllers.

```swift
addChild(childViewController)

view.addSubview(childViewController.view)

childViewController.didMove(toParent: self)
```

When removing a child:

```swift
childViewController.willMove(toParent: nil)

childViewController.view.removeFromSuperview()

childViewController.removeFromParent()
```

These methods maintain the proper parent-child relationship between controllers.

# 🗁 Storyboards and View Controllers

Storyboards provide a visual interface for creating and connecting UIKit View Controllers.

A storyboard can contain multiple scenes and relationships.

### 🖆 Storyboard Components

| Component | Purpose |
|---|---|
| Scene | Represents a View Controller and its interface |
| View Controller | Manages a screen |
| Segue | Defines a transition between scenes |
| IBOutlet | Connects an interface element to code |
| IBAction | Connects a user event to code |

### 🖆 IBOutlet Example

```swift
import UIKit

class HomeViewController: UIViewController {

    @IBOutlet weak var titleLabel: UILabel!

    override func viewDidLoad() {
        super.viewDidLoad()

        titleLabel.text = "Welcome"
    }
}
```

### 🖆 IBAction Example

```swift
import UIKit

class HomeViewController: UIViewController {

    @IBAction func buttonTapped(_ sender: UIButton) {
        print("Button tapped")
    }
}
```

### 🖆 Segues

Segues define transitions between storyboard scenes.

A segue can be triggered through:

* Interface Builder connections.
* Code.
* A user interaction.

Example:

```swift
performSegue(
    withIdentifier: "ShowProfile",
    sender: self
)
```

Prepare destination data when using a storyboard segue:

```swift
override func prepare(
    for segue: UIStoryboardSegue,
    sender: Any?
) {
    if let destination = segue.destination
        as? ProfileViewController {
        destination.username = "Alex"
    }
}
```

# 🗁 View Controller Lifecycle and Resource Management

Lifecycle methods provide opportunities to prepare and release resources.

### 🖆 Initial Setup

Use `viewDidLoad()` for setup that should happen once per loaded view instance.

Examples:

* Configure interface elements.
* Register table or collection view cells.
* Set initial properties.
* Configure static constraints.

### 🖆 Appearance Updates

Use appearance-related methods when information should be refreshed as the screen becomes visible.

Examples:

* Refresh displayed data.
* Update navigation bar appearance.
* Start or stop animations.
* Register or unregister temporary observers.

### 🖆 Resource Management

Avoid performing expensive synchronous operations on the main thread.

For asynchronous operations, use appropriate concurrency mechanisms and cancel unnecessary work when a screen is no longer relevant.

# 🗁 Memory Management

UIKit View Controllers are reference types and participate in Swift's Automatic Reference Counting (ARC).

### 🖆 Strong References

A strong reference keeps an object alive while the reference exists.

```swift
class HomeViewController: UIViewController {

    var profileVC: ProfileViewController?
}
```

### 🖆 Weak References

A weak reference does not keep the referenced object alive.

It is commonly used for delegates.

```swift
protocol ProfileDelegate: AnyObject {
    func profileDidUpdate()
}

class ProfileViewController: UIViewController {

    weak var delegate: ProfileDelegate?
}
```

### 🖆 Retain Cycles

A retain cycle occurs when objects strongly reference each other and prevent deallocation.

Closures can also create retain cycles.

Example:

```swift
class HomeViewController: UIViewController {

    var onUpdate: (() -> Void)?

    override func viewDidLoad() {
        super.viewDidLoad()

        onUpdate = { [weak self] in
            self?.refreshInterface()
        }
    }

    private func refreshInterface() {
        print("Interface refreshed")
    }
}
```

Using `[weak self]` avoids a strong capture of the View Controller in this example.

# 🗁 UIKit and SwiftUI Integration

Modern iOS applications can combine UIKit and SwiftUI.

Apple provides integration types for embedding one framework inside the other.

### 🖆 Use UIKit View Controller in SwiftUI

`UIViewControllerRepresentable` allows SwiftUI to create and manage a UIKit View Controller.

```swift
import SwiftUI
import UIKit

class CustomViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()

        view.backgroundColor = .systemBlue
    }
}

struct CustomViewControllerWrapper:
    UIViewControllerRepresentable {

    func makeUIViewController(
        context: Context
    ) -> CustomViewController {
        CustomViewController()
    }

    func updateUIViewController(
        _ uiViewController: CustomViewController,
        context: Context
    ) {
        // Update the UIKit controller when needed.
    }
}
```

Use it in SwiftUI:

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        CustomViewControllerWrapper()
            .ignoresSafeArea()
    }
}
```

### 🖆 Use SwiftUI View in UIKit

`UIHostingController` embeds a SwiftUI view inside UIKit.

```swift
import SwiftUI
import UIKit

let swiftUIView = ContentView()

let hostingController = UIHostingController(
    rootView: swiftUIView
)
```

The hosting controller can be presented or added as a child View Controller.

# 🗁 Common View Controller Problems

### 🖆 View Not Updating

Possible causes:

* UI updates are not executed on the main thread.
* Data changes are not reflected in the interface.
* Incorrect view references.
* Lifecycle methods are misunderstood.

Use main-actor isolation for UI-related work.

```swift
Task { @MainActor in
    titleLabel.text = "Updated"
}
```

### 🖆 Navigation Controller Is Nil

Possible causes:

* The View Controller is not embedded in a navigation controller.
* The wrong controller instance is being used.
* Navigation hierarchy is configured incorrectly.

Verify the controller's parent:

```swift
print(navigationController as Any)
```

### 🖆 IBOutlet Is Nil

Possible causes:

* The outlet is not connected in Interface Builder.
* The wrong storyboard scene is instantiated.
* The outlet is accessed before the view loads.

Access outlets after the view has been loaded.

### 🖆 Auto Layout Constraint Conflicts

Possible causes:

* Contradictory constraints.
* Missing required layout relationships.
* Incorrect priorities.
* Duplicate constraints.

Inspect the Xcode console for Auto Layout warnings and constraint identifiers.

# 🗁 Best Practices

* Keep View Controllers focused on coordinating their screens.
* Avoid placing all business logic inside View Controllers.
* Separate data models and services.
* Use appropriate lifecycle methods.
* Prefer Auto Layout for responsive interfaces.
* Respect safe area boundaries.
* Use navigation controllers for hierarchical navigation.
* Use modal presentation for independent workflows.
* Use delegation or closures for structured communication.
* Avoid retain cycles.
* Perform UI updates on the main thread.
* Keep interface components reusable.
* Test important navigation and lifecycle behavior.
* Use SwiftUI and UIKit together when their integration provides practical value.

# 🗁 Official Documentation and References

### 🖆 Apple Documentation

* [UIViewController](https://developer.apple.com/documentation/uikit/uiviewcontroller)
* [View Controller Programming Guide](https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/)
* [UINavigationController](https://developer.apple.com/documentation/uikit/uinavigationcontroller)
* [UITabBarController](https://developer.apple.com/documentation/uikit/uitabbarcontroller)
* [UIView](https://developer.apple.com/documentation/uikit/uiview)
* [Auto Layout](https://developer.apple.com/documentation/uikit/nslayoutconstraint)
* [UIHostingController](https://developer.apple.com/documentation/swiftui/uihostingcontroller)
* [UIViewControllerRepresentable](https://developer.apple.com/documentation/swiftui/uiviewcontrollerrepresentable)
* [Swift Automatic Reference Counting](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/)

# 🗁 Summary

View Controllers are a central part of UIKit development. They manage screen content, lifecycle events, user interaction, and navigation.

Important concepts include:

* `UIViewController` and its lifecycle.
* Programmatic interface development.
* View hierarchy and Auto Layout.
* Communication between controllers.
* Navigation and modal presentation.
* Tab bar and container controllers.
* Storyboards and segues.
* Memory management.
* UIKit and SwiftUI integration.
