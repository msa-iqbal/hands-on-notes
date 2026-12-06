# iOS Testing

Testing is an essential part of iOS application development. It helps verify that application components behave correctly, identifies defects early, and protects existing functionality when the application changes.

A well-tested iOS application should be reliable across different devices, operating system versions, screen sizes, network conditions, and user interactions.

Apple provides several testing technologies:

* **XCTest:** Framework for unit tests, performance tests, and UI tests.
* **XCUITest:** Framework for automating user interface interactions.
* **Swift Testing:** Modern testing framework introduced with Xcode 16.
* **TestFlight:** Platform for distributing beta builds to testers.
* **Instruments:** Performance analysis and profiling tools.
* **Xcode Cloud:** Continuous integration and delivery service.

# 🗁 Testing Fundamentals

Software testing evaluates whether an application meets its functional and non-functional requirements.

In iOS development, testing generally covers:

| Testing Type | Purpose |
|---|---|
| Unit testing | Tests individual functions, methods, and classes |
| Integration testing | Tests interactions between application components |
| UI testing | Tests application behavior through its interface |
| Performance testing | Measures execution time and resource usage |
| Regression testing | Ensures existing functionality remains correct |
| Accessibility testing | Verifies usability with accessibility features |
| Security testing | Identifies security weaknesses |
| Compatibility testing | Checks behavior across devices and iOS versions |
| Manual testing | Evaluates functionality through human interaction |

# 🗁 Testing Pyramid

The testing pyramid describes how different testing levels should be organized.

```mermaid
flowchart TD
    A[UI Tests] --> B[Integration Tests]
    B --> C[Unit Tests]
    C --> D[Individual Functions and Components]
```

A practical testing strategy generally includes:

* Many focused unit tests.
* A smaller number of integration tests.
* A limited number of end-to-end UI tests.

Unit tests are usually faster and easier to maintain. UI tests are valuable for verifying complete user workflows but can be slower and more sensitive to interface changes.

# 🗁 XCTest Framework

XCTest is Apple's testing framework for Swift and Objective-C applications.

Import XCTest into a test file:

```swift
import XCTest
```

XCTest provides:

* Test case classes.
* Assertions.
* Test setup and teardown.
* Asynchronous testing support.
* Performance measurement.
* UI automation through XCUITest.

# 🗁 Test Target Structure

When creating an iOS application in Xcode, you can add a unit testing target and a UI testing target.

A typical project structure:

```text
MyApplication/
├── MyApplication/
│   ├── App/
│   ├── Models/
│   ├── Views/
│   ├── ViewModels/
│   └── Services/
│
├── MyApplicationTests/
│   ├── ModelTests.swift
│   ├── ViewModelTests.swift
│   └── ServiceTests.swift
│
├── MyApplicationUITests/
│   ├── LoginUITests.swift
│   └── NavigationUITests.swift
│
└── MyApplication.xcodeproj
```

The test targets are separate from the application target.

| Target | Responsibility |
|---|---|
| Application target | Contains production application code |
| Unit test target | Tests individual application components |
| UI test target | Automates application interface interactions |

# 🗁 Creating a Unit Test Target

To add a unit testing target in Xcode:

1. Open the project.
2. Select the project in the Project Navigator.
3. Open the target management interface.
4. Select the option to add a target.
5. Choose the Unit Testing Bundle.
6. Configure the target name and application association.
7. Finish creating the target.

Xcode creates a test target and an initial test file.

# 🗁 Understanding XCTestCase

Unit test classes commonly inherit from `XCTestCase`.

```swift
import XCTest
@testable import MyApplication

final class CalculatorTests: XCTestCase {

    func testAddition() {
        let result = 10 + 20

        XCTAssertEqual(result, 30)
    }
}
```

The `@testable import` declaration makes eligible internal declarations accessible to the test target.

A test method typically:

1. Creates the required test data.
2. Executes the functionality being tested.
3. Verifies the result using assertions.

# 🗁 Test Method Naming

Use descriptive test names that explain the expected behavior.

A common convention is:

```text
test_methodName_condition_expectedResult
```

Examples:

```swift
func testLoginWithValidCredentialsReturnsSuccess() {}

func testLoginWithInvalidPasswordReturnsFailure() {}

func testEmptyEmailReturnsValidationError() {}
```

Good test names make failures easier to understand.

# 🗁 XCTest Assertions

Assertions compare actual results against expected behavior.

| Assertion | Purpose |
|---|---|
| `XCTAssertEqual` | Verifies equality |
| `XCTAssertNotEqual` | Verifies inequality |
| `XCTAssertTrue` | Verifies a Boolean value is true |
| `XCTAssertFalse` | Verifies a Boolean value is false |
| `XCTAssertNil` | Verifies a value is nil |
| `XCTAssertNotNil` | Verifies a value is not nil |
| `XCTAssertGreaterThan` | Verifies a value is greater than another |
| `XCTAssertLessThan` | Verifies a value is less than another |
| `XCTFail` | Explicitly marks a test as failed |

Example:

```swift
import XCTest

final class ValidationTests: XCTestCase {

    func testValidEmail() {
        let email = "user@example.com"

        XCTAssertTrue(email.contains("@"))
    }

    func testInvalidEmail() {
        let email = "invalid-email"

        XCTAssertFalse(email.contains("@"))
    }

    func testOptionalValue() {
        let name: String? = nil

        XCTAssertNil(name)
    }

    func testNonEmptyName() {
        let name = "Muhammad"

        XCTAssertNotNil(name)
    }
}
```

For production validation logic, test the actual validation function rather than testing only simple string operations.

# 🗁 Testing Application Models

Consider a model representing a user.

```swift
struct User {
    let id: Int
    let name: String
    let email: String
}
```

Create a test:

```swift
import XCTest
@testable import MyApplication

final class UserTests: XCTestCase {

    func testUserInitialization() {
        let user = User(
            id: 1,
            name: "Alex",
            email: "alex@example.com"
        )

        XCTAssertEqual(user.id, 1)
        XCTAssertEqual(user.name, "Alex")
        XCTAssertEqual(user.email, "alex@example.com")
    }
}
```

Model tests should verify initialization, computed properties, validation rules, equality, and other model-specific behavior.

# 🗁 Testing Business Logic

Business logic should be testable independently of the user interface.

Example calculator service:

```swift
struct Calculator {

    func add(_ first: Int, _ second: Int) -> Int {
        first + second
    }

    func subtract(_ first: Int, _ second: Int) -> Int {
        first - second
    }

    func multiply(_ first: Int, _ second: Int) -> Int {
        first * second
    }
}
```

Test the operations:

```swift
import XCTest
@testable import MyApplication

final class CalculatorTests: XCTestCase {

    private let calculator = Calculator()

    func testAddition() {
        XCTAssertEqual(calculator.add(10, 5), 15)
    }

    func testSubtraction() {
        XCTAssertEqual(calculator.subtract(10, 5), 5)
    }

    func testMultiplication() {
        XCTAssertEqual(calculator.multiply(10, 5), 50)
    }
}
```

Each test should verify one meaningful behavior.

# 🗁 Test Setup and Teardown

XCTest provides lifecycle methods for preparing and cleaning up test environments.

| Method | Purpose |
|---|---|
| `setUp()` | Runs before each test method |
| `tearDown()` | Runs after each test method |
| `setUpWithError()` | Performs throwing setup operations |
| `tearDownWithError()` | Performs throwing cleanup operations |
| `setUpClass()` | Runs once before a test case's test methods |
| `tearDownClass()` | Runs once after a test case's test methods |

Example:

```swift
import XCTest

final class DatabaseTests: XCTestCase {

    var database: TestDatabase!

    override func setUp() {
        super.setUp()

        database = TestDatabase()
    }

    override func tearDown() {
        database.clear()
        database = nil

        super.tearDown()
    }

    func testDatabaseInitialization() {
        XCTAssertNotNil(database)
    }
}
```

Use setup and teardown methods to isolate test data and prevent state from leaking between tests.

# 🗁 Testing Asynchronous Operations

Many iOS operations are asynchronous:

* Network requests.
* Database queries.
* File operations.
* Background processing.
* Completion-handler-based services.

XCTest provides expectations for testing asynchronous callbacks.

```swift
import XCTest
@testable import MyApplication

final class NetworkTests: XCTestCase {

    func testNetworkRequest() {
        let expectation = expectation(
            description: "Network request completes"
        )

        URLSession.shared.dataTask(
            with: URL(string: "https://example.com")!
        ) { data, response, error in

            XCTAssertNil(error)
            XCTAssertNotNil(response)

            expectation.fulfill()
        }.resume()

        wait(for: [expectation], timeout: 10)
    }
}
```

Use controlled test endpoints or mocked networking for predictable unit tests. Public internet services are not reliable test dependencies.

# 🗁 Testing with async/await

Modern Swift supports asynchronous test methods.

```swift
import XCTest
@testable import MyApplication

final class AsyncServiceTests: XCTestCase {

    func testFetchData() async throws {
        let service = DataService()

        let result = try await service.fetchData()

        XCTAssertFalse(result.isEmpty)
    }
}
```

XCTest supports `async` and `async throws` test methods.

Use `await` for asynchronous operations and `try` when testing throwing functions.

# 🗁 Testing Errors

Use `XCTAssertThrowsError` to verify synchronous throwing operations.

```swift
enum ValidationError: Error {
    case invalidEmail
}

func validateEmail(_ email: String) throws {
    guard email.contains("@") else {
        throw ValidationError.invalidEmail
    }
}
```

Test the error:

```swift
func testInvalidEmailThrowsError() {
    XCTAssertThrowsError(
        try validateEmail("invalid-email")
    ) { error in

        XCTAssertEqual(
            error as? ValidationError,
            ValidationError.invalidEmail
        )
    }
}
```

For asynchronous throwing functions, use `do-catch` and verify the expected error.

# 🗁 Dependency Injection for Testing

Dependency injection makes application components easier to test.

Instead of directly creating network services inside a view model, inject a protocol-based dependency.

```swift
protocol UserServiceProtocol {
    func fetchUser() async throws -> User
}
```

Production implementation:

```swift
final class UserService: UserServiceProtocol {

    func fetchUser() async throws -> User {
        // Perform a real network request.
        User(
            id: 1,
            name: "Alex",
            email: "alex@example.com"
        )
    }
}
```

View model:

```swift
@MainActor
final class UserViewModel: ObservableObject {

    @Published private(set) var user: User?

    private let service: UserServiceProtocol

    init(service: UserServiceProtocol) {
        self.service = service
    }

    func loadUser() async throws {
        user = try await service.fetchUser()
    }
}
```

Test implementation:

```swift
struct MockUserService: UserServiceProtocol {

    func fetchUser() async throws -> User {
        User(
            id: 10,
            name: "Test User",
            email: "test@example.com"
        )
    }
}
```

Test the view model:

```swift
import XCTest
@testable import MyApplication

final class UserViewModelTests: XCTestCase {

    @MainActor
    func testLoadUser() async throws {
        let service = MockUserService()

        let viewModel = UserViewModel(service: service)

        try await viewModel.loadUser()

        XCTAssertEqual(viewModel.user?.id, 10)
        XCTAssertEqual(viewModel.user?.name, "Test User")
    }
}
```

This approach avoids unnecessary network dependencies during unit testing.

# 🗁 Mocking and Stubbing

Mocks and stubs replace real dependencies during testing.

| Technique | Purpose |
|---|---|
| Stub | Returns predefined data |
| Mock | Records or verifies interactions |
| Fake | Provides a simplified working implementation |
| Spy | Records interactions while retaining behavior |

For example, a mock payment service can simulate successful and failed transactions without contacting a real payment provider.

```swift
protocol PaymentService {
    func processPayment(amount: Double) async throws -> Bool
}

struct MockPaymentService: PaymentService {

    let shouldSucceed: Bool

    func processPayment(amount: Double) async throws -> Bool {
        shouldSucceed
    }
}
```

Test both outcomes:

```swift
func testSuccessfulPayment() async throws {
    let service = MockPaymentService(shouldSucceed: true)

    let result = try await service.processPayment(amount: 100)

    XCTAssertTrue(result)
}

func testFailedPayment() async throws {
    let service = MockPaymentService(shouldSucceed: false)

    let result = try await service.processPayment(amount: 100)

    XCTAssertFalse(result)
}
```

# 🗁 Swift Testing Framework

Swift Testing is Apple's modern testing framework introduced with Xcode 16.

It provides a declarative approach using:

* `@Test`
* `#expect`
* `#require`
* Parameterized tests.
* Test traits.
* Tags.
* Asynchronous test support.

Import the framework:

```swift
import Testing
```

A simple test:

```swift
import Testing

@Test
func addition() {
    let result = 10 + 20

    #expect(result == 30)
}
```

Swift Testing uses `#expect` for conditions.

Unlike XCTest, it does not require test classes to inherit from `XCTestCase`.

# 🗁 Testing with #expect

```swift
import Testing

@Test
func userValidation() {
    let username = "developer"

    #expect(!username.isEmpty)
    #expect(username.count >= 5)
}
```

Use `#require` when a test cannot continue without a value.

```swift
import Testing

@Test
func optionalUser() throws {
    let user: String? = "Alex"

    let value = try #require(user)

    #expect(value == "Alex")
}
```

# 🗁 Parameterized Tests

Parameterized tests execute the same test logic with different input values.

```swift
import Testing

@Test(
    arguments: [
        (2, 3, 5),
        (10, 5, 15),
        (20, 30, 50)
    ]
)
func addition(
    first: Int,
    second: Int,
    expected: Int
) {
    #expect(first + second == expected)
}
```

Parameterized tests reduce duplicated test code and make it easier to cover multiple scenarios.

# 🗁 XCTest vs Swift Testing

| Feature | XCTest | Swift Testing |
|---|---|---|
| Introduced | Earlier Apple testing framework | Xcode 16 |
| Test declaration | Test methods in `XCTestCase` | `@Test` |
| Assertions | `XCTAssert...` | `#expect`, `#require` |
| Async support | Yes | Yes |
| Parameterized tests | Usually implemented with loops or separate tests | Built-in |
| UI automation | XCUITest | Not a replacement for XCUITest |
| Performance testing | Supported | Use suitable measurement tools and APIs |

Both frameworks can coexist in the same project.

Use XCTest when working with existing test suites, UI automation, or APIs specifically built around XCTest. Use Swift Testing for modern Swift-focused tests where its declarative and parameterized features are useful.

# 🗁 UI Testing with XCUITest

UI testing verifies application behavior through actual interface interactions.

XCUITest can:

* Launch the application.
* Tap buttons.
* Enter text.
* Scroll views.
* Navigate between screens.
* Verify labels and elements.
* Test user workflows.

Import XCTest:

```swift
import XCTest
```

Create a UI test:

```swift
final class LoginUITests: XCTestCase {

    func testLoginScreenDisplays() throws {
        let app = XCUIApplication()

        app.launch()

        XCTAssertTrue(
            app.staticTexts["Welcome"].exists
        )
    }
}
```

The `XCUIApplication` object represents the application being tested.

# 🗁 UI Test Lifecycle

The general UI testing workflow:

```mermaid id="i7g0k5"
flowchart TD
    A[Start UI Test] --> B[Launch Application]
    B --> C[Locate UI Elements]
    C --> D[Perform User Interaction]
    D --> E[Verify Expected Result]
    E --> F{Test Passed?}
    F -->|Yes| G[Complete Test]
    F -->|No| H[Report Failure]
```

# 🗁 Finding UI Elements

XCUITest provides queries for locating interface elements.

| Query | Purpose |
|---|---|
| `buttons` | Finds buttons |
| `staticTexts` | Finds static text |
| `textFields` | Finds text fields |
| `secureTextFields` | Finds secure text fields |
| `switches` | Finds switches |
| `tables` | Finds table views |
| `collectionViews` | Finds collection views |
| `otherElements` | Finds other accessible elements |

Example:

```swift
let app = XCUIApplication()

let loginButton = app.buttons["Login"]

XCTAssertTrue(loginButton.exists)
```

Use accessibility identifiers for stable element lookup.

# 🗁 Accessibility Identifiers

Accessibility identifiers allow UI tests to locate elements independently of their visible text.

In SwiftUI:

```swift
Button("Login") {
    // Login action
}
.accessibilityIdentifier("loginButton")
```

In UIKit:

```swift
loginButton.accessibilityIdentifier = "loginButton"
```

Use the identifier in a UI test:

```swift
let loginButton = app.buttons["loginButton"]

XCTAssertTrue(loginButton.exists)
```

Accessibility identifiers should be stable and meaningful.

# 🗁 Testing Text Fields

A login screen may contain email and password fields.

SwiftUI example:

```swift
TextField("Email", text: $email)
    .accessibilityIdentifier("emailField")

SecureField("Password", text: $password)
    .accessibilityIdentifier("passwordField")
```

UI test:

```swift
func testLoginFormInput() {
    let app = XCUIApplication()

    app.launch()

    let emailField = app.textFields["emailField"]
    let passwordField = app.secureTextFields["passwordField"]

    emailField.tap()
    emailField.typeText("user@example.com")

    passwordField.tap()
    passwordField.typeText("password123")

    XCTAssertEqual(emailField.value as? String, "user@example.com")
}
```

The test should account for keyboard behavior and application startup state.

# 🗁 Testing Button Interactions

```swift
func testLoginButtonInteraction() {
    let app = XCUIApplication()

    app.launch()

    let loginButton = app.buttons["loginButton"]

    XCTAssertTrue(loginButton.exists)
    XCTAssertTrue(loginButton.isEnabled)

    loginButton.tap()

    XCTAssertTrue(
        app.staticTexts["Login Successful"].waitForExistence(
            timeout: 5
        )
    )
}
```

Use `waitForExistence(timeout:)` for elements that appear asynchronously.

Avoid arbitrary sleep statements because they make tests slower and less reliable.

# 🗁 Testing Navigation

```swift
func testNavigationToProfile() {
    let app = XCUIApplication()

    app.launch()

    app.buttons["profileButton"].tap()

    XCTAssertTrue(
        app.staticTexts["Profile"].exists
    )
}
```

Test both successful navigation and expected behavior when navigation is unavailable.

# 🗁 Testing Lists and Collection Views

For a list:

```swift
func testListDisplaysItems() {
    let app = XCUIApplication()

    app.launch()

    let firstItem = app.staticTexts["item-1"]

    XCTAssertTrue(
        firstItem.waitForExistence(timeout: 5)
    )
}
```

Use stable accessibility identifiers for dynamic rows.

# 🗁 UI Test Setup and Launch Arguments

UI tests can launch the application with arguments and environment variables.

```swift
func testLaunchInUITestMode() {
    let app = XCUIApplication()

    app.launchArguments += [
        "-ui-testing",
        "-reset-state"
    ]

    app.launchEnvironment["API_MODE"] = "mock"

    app.launch()

    XCTAssertTrue(app.exists)
}
```

The application must explicitly interpret these arguments and environment variables.

For example, it can use a mock service during UI testing rather than contacting a production backend.

# 🗁 Accessibility Testing

Accessibility testing ensures that users with different abilities can operate the application.

Important areas include:

* VoiceOver labels.
* Accessibility hints.
* Dynamic Type.
* Sufficient color contrast.
* Button sizes.
* Keyboard navigation where applicable.
* Reduced Motion support.
* Semantic interface structure.

SwiftUI example:

```swift
Button {
    submitForm()
} label: {
    Image(systemName: "paperplane.fill")
}
.accessibilityLabel("Submit form")
.accessibilityHint("Sends the completed form")
```

A control should communicate its purpose without relying exclusively on visual appearance.

# 🗁 Dynamic Type Testing

Dynamic Type allows users to adjust text size.

SwiftUI provides scalable text styles.

```swift
Text("Welcome")
    .font(.title)
```

Test the application with different accessibility text sizes.

Avoid fixed-height containers that clip text when larger font sizes are enabled.

# 🗁 Performance Testing

Performance testing evaluates the efficiency of application operations.

Important metrics include:

| Metric | Purpose |
|---|---|
| Launch time | Measures application startup |
| CPU usage | Measures processor consumption |
| Memory usage | Measures application memory consumption |
| Energy impact | Measures battery-related resource usage |
| Network latency | Measures request response time |
| Scrolling performance | Evaluates interface responsiveness |
| Rendering time | Measures interface drawing performance |

# 🗁 XCTest Performance Measurement

XCTest provides `measure` for measuring code execution performance.

```swift
import XCTest

final class PerformanceTests: XCTestCase {

    func testArraySortingPerformance() {
        let numbers = Array(1...100_000).shuffled()

        measure {
            _ = numbers.sorted()
        }
    }
}
```

Xcode records performance measurements and allows comparison between runs.

Avoid placing unnecessary setup work inside the measured block.

# 🗁 Measuring Asynchronous Performance

For asynchronous operations, use supported XCTest performance measurement APIs and ensure the measured operation represents the actual work.

A simple asynchronous test:

```swift
func testAsyncOperationPerformance() async throws {
    let service = DataService()

    let start = ContinuousClock.now

    _ = try await service.fetchData()

    let elapsed = start.duration(to: .now)

    print("Elapsed: \(elapsed)")
}
```

For repeatable performance benchmarks, control external dependencies and use consistent test data.

# 🗁 Instruments

Instruments is Apple's profiling tool for analyzing application performance.

Common instruments include:

| Instrument | Purpose |
|---|---|
| Time Profiler | Identifies CPU-intensive functions |
| Allocations | Tracks memory allocation |
| Leaks | Detects memory leaks |
| Network | Analyzes network activity |
| Core Animation | Investigates rendering performance |
| Energy Log | Analyzes energy consumption |
| Swift Concurrency | Helps investigate concurrency behavior |

Open Instruments through Xcode:

1. Select Product.
2. Select Profile.
3. Choose an instrument.
4. Start profiling.
5. Reproduce the behavior.
6. Analyze the collected data.

# 🗁 Memory Testing

Memory-related problems can cause crashes and poor application performance.

Common issues include:

* Retain cycles.
* Unreleased resources.
* Excessive image caching.
* Large in-memory collections.
* Unnecessary object retention.

Use the Memory Graph Debugger to inspect object references.

Example retain cycle:

```swift
class ViewModel {

    var completion: (() -> Void)?

    func setup() {
        completion = {
            self.performAction()
        }
    }

    func performAction() {
        print("Action performed")
    }
}
```

The closure strongly captures `self`.

Use a weak capture when appropriate:

```swift
func setup() {
    completion = { [weak self] in
        self?.performAction()
    }
}
```

A weak capture is not automatically correct for every closure. Choose ownership semantics based on the intended object lifecycle.

# 🗁 Network Testing

Network-dependent features should be tested under different conditions.

Test scenarios include:

* Successful responses.
* Server errors.
* Invalid response data.
* Connection timeouts.
* Offline conditions.
* Slow network connections.
* Authentication failures.
* Expired credentials.
* Retry behavior.

Use `URLProtocol` subclasses, dependency injection, or dedicated mock servers to control network responses in tests.

Do not make unit tests dependent on production services.

# 🗁 Database Testing

Database tests should verify:

* Record creation.
* Record retrieval.
* Record updates.
* Record deletion.
* Relationship handling.
* Data migrations.
* Transaction behavior.
* Persistence across application launches.

For Core Data, use an in-memory persistent store during unit testing when appropriate.

This helps isolate test data from the application's real persistent storage.

# 🗁 Testing Notifications

Notification functionality should be tested independently.

Test cases include:

* Permission granted.
* Permission denied.
* Local notification scheduling.
* Notification cancellation.
* Notification categories and actions.
* Foreground presentation.
* Remote notification registration.
* Notification response handling.
* Deep linking.
* Badge updates.

Avoid assuming that a notification will always be delivered at an exact time. iOS controls notification presentation and background execution.

# 🗁 Security Testing

Security testing helps identify vulnerabilities in application code and configuration.

Important areas include:

* Authentication and authorization.
* Keychain storage.
* Sensitive data exposure.
* Network transport security.
* Certificate validation.
* Deep link validation.
* Insecure local storage.
* Logging sensitive information.
* API request authorization.
* Dependency vulnerabilities.

Never place private API keys or backend credentials directly inside the application bundle.

# 🗁 Compatibility Testing

An iOS application should be tested across supported devices and operating system versions.

Consider:

* iPhone screen sizes.
* iPad layouts.
* Portrait and landscape orientations.
* Different iOS versions.
* Dynamic Island and safe areas.
* Display scaling.
* Different keyboard configurations.
* Accessibility settings.
* Light and dark appearance.

Use Xcode's available simulator devices to test different configurations.

# 🗁 Testing on Simulators

The Simulator allows developers to run applications without a physical iOS device.

Common testing activities include:

* Testing different screen sizes.
* Checking layout behavior.
* Testing application navigation.
* Verifying local database operations.
* Testing UI interactions.
* Simulating location.
* Testing different appearance settings.

The simulator is useful for development, but it does not perfectly reproduce all physical-device behavior.

# 🗁 Testing on Physical Devices

Physical-device testing is necessary for validating hardware-dependent and real-world behavior.

Test:

* Camera access.
* Microphone access.
* Bluetooth.
* Location services.
* Push notifications.
* Biometric authentication.
* Battery consumption.
* Device performance.
* Background execution.
* Real network conditions.

Use development provisioning profiles and appropriate device registration when required.

# 🗁 Code Coverage

Code coverage measures how much source code is executed during testing.

Xcode can collect code coverage for supported test targets.

Enable code coverage:

1. Open the test scheme.
2. Select Edit Scheme.
3. Select Test.
4. Enable Code Coverage.
5. Run the tests.
6. Review the coverage report.

Coverage helps identify untested areas, but high coverage does not guarantee correctness.

A test suite must verify meaningful behavior, not merely execute code.

# 🗁 Test Plans

Xcode Test Plans allow developers to organize and configure test execution.

A test plan can define:

* Test configurations.
* Environment variables.
* Test arguments.
* Test selection.
* Execution settings.
* Code coverage settings.
* Localization configurations.

Test plans are useful when the same application must be tested under multiple environments.

For example:

```text
Application Test Plan
├── Development
│   ├── Mock API
│   └── Debug Configuration
│
├── Staging
│   ├── Staging API
│   └── Integration Tests
│
└── Release
    ├── Production-like Configuration
    └── Regression Tests
```

# 🗁 Running Tests in Xcode

There are several ways to execute tests.

| Action | Shortcut |
|---|---|
| Run application | `Command + R` |
| Run tests | `Command + U` |
| Build project | `Command + B` |
| Clean build folder | `Shift + Command + K` |

You can also run individual test methods or entire test classes from the Test Navigator.

# 🗁 Continuous Integration

Continuous Integration (CI) automatically builds and tests application changes.

A typical iOS CI workflow:

```mermaid id="8ev5f9"
flowchart TD
    A[Developer Pushes Code] --> B[Version Control Repository]
    B --> C[CI Pipeline Starts]
    C --> D[Resolve Dependencies]
    D --> E[Build Application]
    E --> F[Run Unit Tests]
    F --> G[Run UI Tests]
    G --> H{All Checks Passed?}
    H -->|Yes| I[Archive Build]
    H -->|No| J[Report Failure]
    I --> K[Distribute Build]
```

A CI pipeline can execute:

1. Dependency resolution.
2. Code compilation.
3. Static analysis.
4. Unit tests.
5. UI tests.
6. Code coverage collection.
7. Application archiving.
8. Beta distribution.

# 🗁 Running Tests with xcodebuild

`xcodebuild` is Apple's command-line build tool.

List available schemes:

```bash
xcodebuild -list
```

Run tests:

```bash
xcodebuild test \
  -project MyApplication.xcodeproj \
  -scheme MyApplication \
  -destination 'platform=iOS Simulator,name=iPhone 17'
```

The simulator name must match an available simulator on the build machine.

List available destinations:

```bash
xcodebuild -showdestinations \
  -project MyApplication.xcodeproj \
  -scheme MyApplication
```

Run tests using a workspace:

```bash
xcodebuild test \
  -workspace MyApplication.xcworkspace \
  -scheme MyApplication \
  -destination 'platform=iOS Simulator,name=iPhone 17'
```

Use the workspace when the project is managed through a workspace, such as many CocoaPods-based projects.

# 🗁 Test Result Bundles

Xcode stores test results in `.xcresult` bundles.

These bundles can contain:

* Test execution results.
* Failure information.
* Logs.
* Attachments.
* Performance measurements.
* Code coverage information.

Export test results using:

```bash
xcrun xcresulttool get test-results summary \
  --path TestResults.xcresult
```

The exact `xcresulttool` command options can vary across Xcode releases. Check the installed version's help when automating result extraction.

# 🗁 TestFlight Beta Testing

TestFlight allows developers to distribute beta versions of applications to testers.

It supports:

* Internal testing.
* External testing.
* Build distribution.
* Tester invitations.
* Feedback collection.
* Crash reports.
* Beta build expiration.

Typical workflow:

```mermaid id="o6y8x1"
flowchart TD
    A[Build Application] --> B[Archive in Xcode]
    B --> C[Upload to App Store Connect]
    C --> D[Process Build]
    D --> E[TestFlight]
    E --> F[Invite Testers]
    F --> G[Install Beta Application]
    G --> H[Collect Feedback]
    H --> I[Fix Issues and Upload New Build]
```

TestFlight is useful for testing application behavior outside the development environment.

# 🗁 Testing Best Practices

**Unit Testing**

* Test one meaningful behavior at a time.
* Keep tests independent.
* Use descriptive test names.
* Test success and failure scenarios.
* Avoid relying on external services.
* Use dependency injection for controllable dependencies.

**UI Testing**

* Use stable accessibility identifiers.
* Prefer waiting for conditions over fixed delays.
* Test important user journeys.
* Avoid unnecessary UI test duplication.
* Reset application state when necessary.
* Keep test data predictable.

**Performance Testing**

* Measure actual bottlenecks.
* Use Instruments for profiling.
* Test realistic datasets.
* Monitor memory and CPU usage.
* Compare measurements across builds.

**Automation**

* Run tests automatically in CI.
* Keep test environments consistent.
* Collect test results and coverage.
* Prevent failed tests from reaching release stages.
* Investigate flaky tests rather than repeatedly ignoring them.

# 🗁 iOS Testing Checklist

* [ ] Create a unit testing target.
* [ ] Create a UI testing target.
* [ ] Write tests for important business logic.
* [ ] Verify model initialization and validation.
* [ ] Test success and failure scenarios.
* [ ] Test asynchronous operations.
* [ ] Use mocks or stubs for external dependencies.
* [ ] Test navigation and user interactions.
* [ ] Add accessibility identifiers.
* [ ] Test Dynamic Type and accessibility behavior.
* [ ] Measure important performance operations.
* [ ] Profile memory and CPU usage.
* [ ] Test database persistence and migrations.
* [ ] Test network failure scenarios.
* [ ] Test notification functionality.
* [ ] Perform security and compatibility testing.
* [ ] Test on physical devices.
* [ ] Configure code coverage.
* [ ] Automate test execution through CI.
* [ ] Distribute beta builds through TestFlight.

# 🗁 Official Documentation

* [XCTest](https://developer.apple.com/documentation/xctest)
* [Swift Testing](https://developer.apple.com/documentation/testing)
* [XCUITest](https://developer.apple.com/documentation/xctest/user_interface_tests)
* [Testing in Xcode](https://developer.apple.com/documentation/xcode/testing)
* [Instruments](https://developer.apple.com/documentation/xcode/instruments)
* [Xcode Command-Line Tools](https://developer.apple.com/documentation/xcode/xcode-command-line-tool-reference)
* [TestFlight](https://developer.apple.com/testflight/)
* [Xcode Cloud](https://developer.apple.com/xcode-cloud/)
