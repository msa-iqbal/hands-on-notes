# Android Testing

Android testing is the process of verifying that an application behaves correctly, performs reliably, and provides a consistent user experience across different devices, Android versions, screen sizes, and operating conditions.

Testing helps developers identify defects before applications reach production.

Android provides several testing approaches, including:

* Unit testing.
* Integration testing.
* Instrumentation testing.
* UI testing.
* End-to-end testing.
* Performance testing.
* Compatibility testing.
* Security testing.
* Automated testing.

This document covers Android testing fundamentals, testing frameworks, JUnit, Mockito, Espresso, UI Automator, Compose testing, test doubles, test architecture, continuous integration, and testing best practices.

# 🗁 Understanding Android Testing

Android applications contain multiple layers, including presentation, business logic, data access, networking, and platform integrations.

Each layer requires an appropriate testing strategy.

```mermaid
flowchart TD
    A["Android Application"] --> B["Presentation Layer"]
    A --> C["Business Logic Layer"]
    A --> D["Data Layer"]
    A --> E["Platform Integration"]

    B --> F["UI Tests"]
    C --> G["Unit Tests"]
    D --> H["Repository and Integration Tests"]
    E --> I["Instrumentation Tests"]

    F --> J["Test Results"]
    G --> J
    H --> J
    I --> J
```

# 🗁 Why Android Testing Matters

Testing helps developers:

* Detect bugs early.
* Prevent regressions.
* Verify business logic.
* Validate user interactions.
* Ensure compatibility across Android versions.
* Improve application stability.
* Validate API integrations.
* Protect sensitive application behavior.
* Reduce production failures.
* Maintain code quality.

# 🗁 Types of Android Testing

| Testing Type | Purpose |
|---|---|
| Unit Testing | Tests individual functions and classes |
| Integration Testing | Tests interactions between components |
| Instrumentation Testing | Runs tests on Android devices or emulators |
| UI Testing | Validates user interface behavior |
| End-to-End Testing | Tests complete application workflows |
| Performance Testing | Measures speed and resource usage |
| Compatibility Testing | Verifies behavior across devices and versions |
| Security Testing | Identifies security weaknesses |

# 🗁 Local Tests and Instrumented Tests

Android projects generally organize tests into two main source directories.

```text
app/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── res/
│   │
│   ├── test/
│   │   └── java/
│   │
│   └── androidTest/
│       └── java/
```

**Local unit tests**

Located in:

```text
src/test/
```

These tests generally run on the development machine's JVM.

They are suitable for testing business logic and other code that does not require the Android framework.

**Instrumented tests**

Located in:

```text
src/androidTest/
```

These tests run on an Android device or emulator.

They are useful for testing Android framework interactions, application components, databases, and user interfaces.

# 🗁 Android Testing Frameworks

Common Android testing tools include:

| Tool | Purpose |
|---|---|
| JUnit | Unit testing framework |
| Mockito | Mocking dependencies |
| MockK | Mocking framework for Kotlin |
| Espresso | Android UI testing |
| UI Automator | Cross-application UI automation |
| Compose Testing | Jetpack Compose UI testing |
| Robolectric | Android framework testing on the JVM |
| AndroidX Test | Android testing infrastructure |
| Gradle | Build and test execution |
| Firebase Test Lab | Testing on hosted devices |

# 🗁 JUnit

JUnit is a widely used testing framework for Java and Kotlin applications.

It allows developers to create test cases and verify expected behavior.

Example dependency:

```kotlin
dependencies {
    testImplementation("junit:junit:4.13.2")
}
```

Android projects may also use JUnit 5 with suitable configuration and compatible tooling.

# 🗁 Writing Your First Unit Test

Consider a simple calculator.

Production code:

```kotlin
class Calculator {

    fun add(a: Int, b: Int): Int {
        return a + b
    }

    fun subtract(a: Int, b: Int): Int {
        return a - b
    }

    fun multiply(a: Int, b: Int): Int {
        return a * b
    }

    fun divide(a: Int, b: Int): Int {
        require(b != 0) {
            "Division by zero is not allowed"
        }

        return a / b
    }
}
```

Test code:

```kotlin
import org.junit.Assert.assertEquals
import org.junit.Test

class CalculatorTest {

    private val calculator = Calculator()

    @Test
    fun addition_returnsCorrectResult() {

        val result = calculator.add(10, 5)

        assertEquals(15, result)
    }

    @Test
    fun subtraction_returnsCorrectResult() {

        val result = calculator.subtract(10, 5)

        assertEquals(5, result)
    }

    @Test
    fun multiplication_returnsCorrectResult() {

        val result = calculator.multiply(10, 5)

        assertEquals(50, result)
    }
}
```

A test method generally follows three stages:

1. Arrange: Prepare the test data and dependencies.
2. Act: Execute the operation.
3. Assert: Verify the expected result.

This is commonly called the Arrange-Act-Assert pattern.

# 🗁 Common JUnit Annotations

| Annotation | Purpose |
|---|---|
| `@Test` | Marks a test method |
| `@Before` | Runs before each test |
| `@After` | Runs after each test |
| `@BeforeClass` | Runs once before all tests |
| `@AfterClass` | Runs once after all tests |
| `@Ignore` | Temporarily disables a test |

Example:

```kotlin
class CalculatorTest {

    private lateinit var calculator: Calculator

    @Before
    fun setUp() {
        calculator = Calculator()
    }

    @Test
    fun add_returnsCorrectResult() {

        val result = calculator.add(4, 6)

        assertEquals(10, result)
    }
}
```

These annotations belong to JUnit 4.

JUnit 5 uses different lifecycle annotations, such as `@BeforeEach` and `@AfterEach`.

# 🗁 Assertions

Assertions verify whether actual results match expected results.

Common JUnit assertions:

| Assertion | Purpose |
|---|---|
| `assertEquals()` | Checks equality |
| `assertNotEquals()` | Checks inequality |
| `assertTrue()` | Checks whether a condition is true |
| `assertFalse()` | Checks whether a condition is false |
| `assertNull()` | Checks whether a value is null |
| `assertNotNull()` | Checks whether a value is not null |
| `assertSame()` | Checks object identity |
| `assertNotSame()` | Checks different object identities |
| `fail()` | Explicitly fails a test |

Example:

```kotlin
@Test
fun user_isAuthenticated() {

    val authenticated = true

    assertTrue(authenticated)
}
```

# 🗁 Testing Exceptions

Tests should verify expected error conditions.

Example:

```kotlin
@Test
fun divideByZero_throwsException() {

    val calculator = Calculator()

    try {

        calculator.divide(10, 0)

        fail("Expected IllegalArgumentException")

    } catch (exception: IllegalArgumentException) {

        assertEquals(
            "Division by zero is not allowed",
            exception.message
        )
    }
}
```

JUnit 4 also provides `assertThrows()` in supported versions.

```kotlin
@Test
fun divideByZero_throwsException() {

    val calculator = Calculator()

    assertThrows(IllegalArgumentException::class.java) {
        calculator.divide(10, 0)
    }
}
```

# 🗁 Parameterized Tests

Parameterized tests execute the same test logic using multiple inputs.

Example using JUnit 4:

```kotlin
@RunWith(Parameterized::class)
class AdditionTest(
    private val first: Int,
    private val second: Int,
    private val expected: Int
) {

    @Test
    fun addition_returnsExpectedResult() {

        val calculator = Calculator()

        assertEquals(
            expected,
            calculator.add(first, second)
        )
    }

    companion object {

        @JvmStatic
        @Parameterized.Parameters
        fun data(): Collection<Array<Int>> {
            return listOf(
                arrayOf(1, 2, 3),
                arrayOf(5, 5, 10),
                arrayOf(10, 20, 30)
            )
        }
    }
}
```

Parameterized testing reduces duplication when verifying multiple input combinations.

# 🗁 Testing Business Logic

Business logic should be separated from Android-specific APIs whenever possible.

Example:

```kotlin
class DiscountCalculator {

    fun calculate(
        price: Double,
        discount: Double
    ): Double {

        require(price >= 0)
        require(discount in 0.0..100.0)

        return price - (price * discount / 100)
    }
}
```

Test:

```kotlin
class DiscountCalculatorTest {

    private val calculator = DiscountCalculator()

    @Test
    fun calculate_appliesDiscountCorrectly() {

        val result = calculator.calculate(
            price = 1000.0,
            discount = 20.0
        )

        assertEquals(800.0, result, 0.001)
    }
}
```

Pure business logic is generally easier to test because it does not depend on Android framework objects.

# 🗁 Mocking Dependencies

Applications often depend on external systems, such as:

* APIs.
* Databases.
* Repositories.
* Authentication services.
* File systems.
* Payment gateways.

Mocking allows developers to replace real dependencies with controlled test objects.

Mockito and MockK are common mocking libraries.

# 🗁 Mockito

Mockito is a Java-oriented mocking framework that can also be used in Kotlin projects.

Dependency:

```kotlin
dependencies {
    testImplementation("org.mockito:mockito-core:<version>")
}
```

Consider a repository interface:

```kotlin
interface UserRepository {

    fun getUserName(): String
}
```

Service:

```kotlin
class UserService(
    private val repository: UserRepository
) {

    fun getDisplayName(): String {
        return repository.getUserName()
    }
}
```

Test using Mockito:

```kotlin
import org.junit.Assert.assertEquals
import org.junit.Test
import org.mockito.Mockito.mock
import org.mockito.Mockito.`when`

class UserServiceTest {

    @Test
    fun getDisplayName_returnsRepositoryValue() {

        val repository = mock(UserRepository::class.java)

        `when`(repository.getUserName())
            .thenReturn("Alice")

        val service = UserService(repository)

        assertEquals(
            "Alice",
            service.getDisplayName()
        )
    }
}
```

# 🗁 MockK

MockK is designed with Kotlin language features in mind.

Dependency:

```kotlin
dependencies {
    testImplementation("io.mockk:mockk:<version>")
}
```

Example:

```kotlin
class UserServiceTest {

    @Test
    fun getDisplayName_returnsRepositoryValue() {

        val repository = mockk<UserRepository>()

        every {
            repository.getUserName()
        } returns "Alice"

        val service = UserService(repository)

        assertEquals(
            "Alice",
            service.getDisplayName()
        )
    }
}
```

MockK provides Kotlin-friendly support for:

* Final classes.
* Object mocking.
* Extension function mocking.
* Coroutines.
* Verification of function calls.

Use mocking selectively. Excessive mocking can make tests tightly coupled to implementation details.

# 🗁 Test Doubles

A test double is an object that replaces a real dependency during testing.

Common types:

| Type | Purpose |
|---|---|
| Dummy | Passed as an argument but not actively used |
| Stub | Returns predefined responses |
| Mock | Verifies expected interactions |
| Fake | Provides a working simplified implementation |
| Spy | Wraps an object and observes interactions |

Example fake repository:

```kotlin
class FakeUserRepository : UserRepository {

    override fun getUserName(): String {
        return "Test User"
    }
}
```

A fake implementation is often sufficient for simple unit tests.

# 🗁 Testing Kotlin Coroutines

Android applications frequently use Kotlin coroutines for asynchronous work.

Testing coroutine-based code requires controlling coroutine execution.

Dependency:

```kotlin
dependencies {
    testImplementation(
        "org.jetbrains.kotlinx:kotlinx-coroutines-test:<version>"
    )
}
```

Example:

```kotlin
class UserRepository {

    suspend fun getUserName(): String {
        return "Alice"
    }
}
```

Test:

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class UserRepositoryTest {

    @Test
    fun getUserName_returnsExpectedValue() = runTest {

        val repository = UserRepository()

        val result = repository.getUserName()

        assertEquals("Alice", result)
    }
}
```

Use `runTest` to execute coroutine tests with a controlled test scheduler.

For more complex coroutine code, inject dispatchers instead of hardcoding dispatchers throughout the application.

# 🗁 Testing Flows

Kotlin Flow is commonly used to expose asynchronous streams of data.

Example:

```kotlin
class CounterRepository {

    fun counter(): Flow<Int> = flow {
        emit(1)
        emit(2)
        emit(3)
    }
}
```

Test:

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
@Test
fun counter_emitsExpectedValues() = runTest {

    val repository = CounterRepository()

    val values = repository.counter().toList()

    assertEquals(
        listOf(1, 2, 3),
        values
    )
}
```

For long-lived or hot flows, use appropriate collection strategies and test utilities such as Turbine when useful.

# 🗁 Integration Testing

Integration testing verifies whether multiple application components work correctly together.

Examples:

* Repository and database.
* Repository and API service.
* ViewModel and repository.
* Authentication and session management.
* Local storage and data synchronization.

A repository integration test might verify that data retrieved from a local database is correctly mapped into a domain model.

Integration tests should use realistic component interactions while keeping external dependencies controlled where practical.

# 🗁 Robolectric

Robolectric allows many Android framework interactions to be tested on the JVM without launching a full emulator.

It is useful for tests involving:

* Context.
* Resources.
* Activities.
* Android framework behavior.
* Application configuration.

Dependency:

```kotlin
dependencies {
    testImplementation("org.robolectric:robolectric:<version>")
}
```

Example:

```kotlin
@RunWith(RobolectricTestRunner::class)
class MainActivityTest {

    @Test
    fun activity_isCreated() {

        val controller =
            Robolectric.buildActivity(MainActivity::class.java)

        val activity = controller
            .create()
            .start()
            .resume()
            .get()

        assertNotNull(activity)
    }
}
```

Robolectric does not replace all device testing. Hardware behavior, vendor-specific behavior, and certain platform interactions still require real devices or emulators.

# 🗁 Android Instrumentation Testing

Instrumentation tests run inside an Android environment.

They are useful for verifying:

* Android framework interactions.
* Activities and lifecycle behavior.
* Database operations.
* Permissions.
* UI behavior.
* Application integration.

Common dependencies:

```kotlin
dependencies {
    androidTestImplementation(
        "androidx.test:runner:<version>"
    )

    androidTestImplementation(
        "androidx.test.ext:junit:<version>"
    )

    androidTestImplementation(
        "androidx.test:rules:<version>"
    )
}
```

# 🗁 AndroidJUnitRunner

`AndroidJUnitRunner` is an instrumentation test runner.

Configure it in the application module's Gradle file:

```kotlin
android {
    defaultConfig {
        testInstrumentationRunner =
            "androidx.test.runner.AndroidJUnitRunner"
    }
}
```

This enables Android instrumentation tests to execute through the Android testing infrastructure.

# 🗁 Espresso UI Testing

Espresso is an Android UI testing framework.

It allows tests to interact with application UI elements and verify their behavior.

Common operations:

* Find views.
* Click buttons.
* Enter text.
* Check displayed text.
* Verify visibility.
* Validate UI state.

Dependency:

```kotlin
dependencies {
    androidTestImplementation(
        "androidx.test.espresso:espresso-core:<version>"
    )
}
```

# 🗁 Writing an Espresso Test

Consider an Activity containing a button and a text view.

Example test:

```kotlin
@RunWith(AndroidJUnit4::class)
class MainActivityTest {

    @Test
    fun buttonClick_updatesText() {

        ActivityScenario.launch(
            MainActivity::class.java
        )

        onView(
            withId(R.id.buttonSubmit)
        ).perform(
            click()
        )

        onView(
            withId(R.id.textResult)
        ).check(
            matches(withText("Submitted"))
        )
    }
}
```

Important Espresso functions:

| Function | Purpose |
|---|---|
| `onView()` | Finds a UI element |
| `withId()` | Matches a view by resource ID |
| `withText()` | Matches text content |
| `perform()` | Performs an action |
| `click()` | Clicks a view |
| `typeText()` | Enters text |
| `check()` | Performs an assertion |
| `matches()` | Checks a view matcher |

# 🗁 Espresso View Matchers

View matchers identify UI elements.

Examples:

```kotlin
withId(R.id.buttonSubmit)

withText("Submit")

withContentDescription("Close")

isDisplayed()

isEnabled()
```

Example:

```kotlin
onView(
    withId(R.id.buttonSubmit)
).check(
    matches(isDisplayed())
)
```

# 🗁 Espresso View Actions

View actions simulate user interactions.

Examples:

```kotlin
click()

longClick()

typeText("Hello")

clearText()

scrollTo()

closeSoftKeyboard()
```

Example:

```kotlin
onView(
    withId(R.id.editTextName)
).perform(
    typeText("Alice"),
    closeSoftKeyboard()
)
```

# 🗁 Espresso Idling Resources

Espresso automatically synchronizes with many UI operations, but it may not automatically understand arbitrary asynchronous work.

An `IdlingResource` allows tests to wait for application-defined asynchronous operations.

Common scenarios:

* Network requests.
* Background processing.
* Custom asynchronous tasks.
* Delayed UI updates.

Use idling resources rather than adding arbitrary sleeps to UI tests.

# 🗁 UI Automator

UI Automator is an Android UI testing framework that can interact with system UI and multiple applications.

It is useful for testing:

* Permission dialogs.
* System settings.
* Notification shade.
* Launcher interactions.
* Other applications.
* Cross-application workflows.

Dependency:

```kotlin
dependencies {
    androidTestImplementation(
        "androidx.test.uiautomator:uiautomator:<version>"
    )
}
```

Example:

```kotlin
@RunWith(AndroidJUnit4::class)
class SystemUiTest {

    @Test
    fun openSettingsApplication() {

        val device = UiDevice.getInstance(
            InstrumentationRegistry.getInstrumentation()
        )

        device.pressHome()

        val context =
            InstrumentationRegistry.getInstrumentation().context

        val intent = context.packageManager
            .getLaunchIntentForPackage(
                "com.android.settings"
            )

        assertNotNull(intent)

        intent!!.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)

        context.startActivity(intent)

        device.wait(
            Until.hasObject(
                By.pkg("com.android.settings")
            ),
            5000
        )

        assertTrue(
            device.hasObject(
                By.pkg("com.android.settings")
            )
        )
    }
}
```

The package name and UI behavior can differ across Android devices.

# 🗁 Jetpack Compose Testing

Jetpack Compose provides dedicated testing APIs for declarative UI.

Compose tests interact with composables through semantic properties rather than traditional Android View IDs.

Typical operations include:

* Finding nodes.
* Clicking nodes.
* Entering text.
* Checking text.
* Verifying visibility.
* Asserting semantic properties.

Example composable:

```kotlin
@Composable
fun GreetingScreen() {

    var name by remember {
        mutableStateOf("")
    }

    Column {

        TextField(
            value = name,
            onValueChange = {
                name = it
            },
            label = {
                Text("Name")
            }
        )

        Text("Hello, $name")
    }
}
```

# 🗁 Compose UI Test Example

A Compose UI test can use `createComposeRule()`.

Example:

```kotlin
@get:Rule
val composeTestRule = createComposeRule()

@Test
fun greeting_displaysEnteredName() {

    composeTestRule.setContent {
        GreetingScreen()
    }

    composeTestRule
        .onNodeWithText("Name")
        .performTextInput("Alice")

    composeTestRule
        .onNodeWithText("Hello, Alice")
        .assertIsDisplayed()
}
```

Common Compose testing functions:

| Function | Purpose |
|---|---|
| `setContent()` | Sets the composable under test |
| `onNodeWithText()` | Finds a node by text |
| `onNodeWithTag()` | Finds a node by test tag |
| `performClick()` | Clicks a node |
| `performTextInput()` | Enters text |
| `assertIsDisplayed()` | Checks visibility |
| `assertExists()` | Checks node existence |
| `assertDoesNotExist()` | Checks node absence |

# 🗁 Compose Test Tags

Test tags identify composables independently of their displayed text.

Example:

```kotlin
Button(
    onClick = onSubmit,
    modifier = Modifier.testTag("submit_button")
) {
    Text("Submit")
}
```

Test:

```kotlin
composeTestRule
    .onNodeWithTag("submit_button")
    .performClick()
```

Test tags are useful when UI text changes or when multiple elements display similar content.

# 🗁 Testing ViewModels

ViewModels commonly contain presentation logic and expose UI state through StateFlow or LiveData.

Example:

```kotlin
class CounterViewModel : ViewModel() {

    private val _count = MutableStateFlow(0)

    val count = _count.asStateFlow()

    fun increment() {
        _count.update { it + 1 }
    }
}
```

Test:

```kotlin
class CounterViewModelTest {

    @Test
    fun increment_updatesCount() {

        val viewModel = CounterViewModel()

        viewModel.increment()

        assertEquals(
            1,
            viewModel.count.value
        )
    }
}
```

ViewModels should generally be tested independently of Activities and UI rendering.

# 🗁 Testing Room Database

Room databases can be tested using an in-memory database.

This avoids modifying a production database during testing.

Example:

```kotlin
@RunWith(AndroidJUnit4::class)
class UserDaoTest {

    private lateinit var database: AppDatabase
    private lateinit var userDao: UserDao

    @Before
    fun setUp() {

        val context =
            ApplicationProvider.getApplicationContext<Context>()

        database = Room.inMemoryDatabaseBuilder(
            context,
            AppDatabase::class.java
        )
            .allowMainThreadQueries()
            .build()

        userDao = database.userDao()
    }

    @After
    fun tearDown() {
        database.close()
    }

    @Test
    fun insertUser_canReadUser() = runBlocking {

        val user = User(
            id = 1,
            name = "Alice"
        )

        userDao.insert(user)

        val result = userDao.getUserById(1)

        assertEquals("Alice", result?.name)
    }
}
```

`allowMainThreadQueries()` is acceptable in this isolated test setup but should not be used as a production database configuration.

# 🗁 Testing Retrofit APIs

Retrofit applications should test API integration and response handling.

A common approach is to use a mock HTTP server.

MockWebServer can simulate API responses without depending on a live backend.

Dependency:

```kotlin
dependencies {
    testImplementation(
        "com.squareup.okhttp3:mockwebserver:<version>"
    )
}
```

Example test response:

```kotlin
server.enqueue(
    MockResponse()
        .setResponseCode(200)
        .setBody(
            """
            {
                "id": 1,
                "name": "Alice"
            }
            """.trimIndent()
        )
)
```

Verify that:

* The request URL is correct.
* HTTP methods are correct.
* Headers are correct.
* Response data is parsed correctly.
* Error responses are handled.
* Timeouts and network failures are handled.

Avoid relying on live production APIs for ordinary automated tests.

# 🗁 Testing Data Validation

Input validation should be tested against normal, boundary, and invalid values.

Example:

```kotlin
class EmailValidator {

    fun isValid(email: String): Boolean {
        return Patterns.EMAIL_ADDRESS
            .matcher(email)
            .matches()
    }
}
```

Example test cases:

| Input | Expected Result |
|---|---|
| `alice@example.com` | Valid |
| `user.name@example.com` | Valid |
| `invalid-email` | Invalid |
| Empty string | Invalid |
| `user@` | Invalid |

For JVM unit tests, Android framework-dependent utilities such as `Patterns` may require Robolectric or a different validation implementation.

# 🗁 Testing Permissions

Permission testing is important for applications using:

* Camera.
* Location.
* Microphone.
* Contacts.
* Notifications.
* Bluetooth.
* Media access.

Test scenarios should include:

1. Permission granted.
2. Permission denied.
3. Permission denied repeatedly.
4. Permission revoked through system settings.
5. Permission unavailable or restricted.
6. User changes permission while the application is in the background.

Do not assume a permission remains granted indefinitely.

# 🗁 Testing Application Lifecycle

Applications should be tested under different lifecycle conditions.

Important scenarios:

* Activity creation.
* Activity recreation.
* Screen rotation.
* Application backgrounding.
* Application foregrounding.
* Process recreation.
* Configuration changes.
* Navigation between screens.

Use `ActivityScenario` for Activity lifecycle testing.

Example:

```kotlin
@Test
fun activity_recreatesSuccessfully() {

    val scenario = ActivityScenario.launch(
        MainActivity::class.java
    )

    scenario.recreate()

    scenario.onActivity { activity ->
        assertNotNull(activity)
    }
}
```

Test that important UI state is restored or correctly reloaded after recreation.

# 🗁 Testing Accessibility

Accessibility testing verifies that applications can be used by people with different accessibility needs.

Check:

* Content descriptions.
* Screen reader navigation.
* Text scaling.
* Touch target sizes.
* Color contrast.
* Focus order.
* Keyboard navigation.
* Semantic information.

For Compose applications, use appropriate semantics and test accessibility-related properties.

Automated checks can identify some accessibility problems, but manual testing with accessibility services is also important.

# 🗁 Performance Testing

Performance testing evaluates application responsiveness and resource consumption.

Important metrics:

| Metric | Purpose |
|---|---|
| Startup Time | Measures application launch duration |
| Frame Rendering | Measures UI smoothness |
| Memory Usage | Tracks memory consumption |
| CPU Usage | Measures processing overhead |
| Battery Consumption | Evaluates energy usage |
| Network Latency | Measures communication delay |
| Application Not Responding | Identifies unresponsive behavior |

Useful tools include:

* Android Studio Profiler.
* Macrobenchmark.
* Microbenchmark.
* Perfetto.
* Android Vitals.
* Firebase Performance Monitoring.

# 🗁 Macrobenchmark

Macrobenchmark measures application-level performance scenarios.

Examples:

* Cold startup.
* Warm startup.
* Scrolling.
* Navigation.
* Complex user workflows.

Macrobenchmark is useful for evaluating performance from the perspective of real user interactions.

# 🗁 Microbenchmark

Microbenchmark measures smaller units of work.

Examples:

* Algorithm execution.
* Data processing.
* Object creation.
* Collection operations.
* Serialization.

Use microbenchmarks to compare performance-sensitive code paths.

# 🗁 Compatibility Testing

Android applications run across many device configurations.

Compatibility testing should consider:

* Different Android versions.
* Different screen sizes.
* Different resolutions.
* Different manufacturers.
* Different hardware capabilities.
* Different system languages.
* Different font scaling settings.
* Different navigation modes.

Test on both emulators and physical devices.

# 🗁 Firebase Test Lab

Firebase Test Lab provides cloud-based testing on physical and virtual Android devices.

It can help verify application behavior across multiple device configurations.

Typical workflow:

```mermaid
flowchart TD
    A["Build Android APK or AAB"] --> B["Upload Test Artifact"]
    B --> C["Select Device Configuration"]
    C --> D["Execute Automated Tests"]
    D --> E["Collect Logs and Screenshots"]
    E --> F["Review Test Results"]
```

Use Firebase Test Lab when broader device coverage is needed without maintaining a large local device collection.

# 🗁 Test Coverage

Test coverage measures how much application code is exercised by tests.

Common coverage metrics:

| Metric | Description |
|---|---|
| Line Coverage | Percentage of executed source lines |
| Branch Coverage | Percentage of executed decision branches |
| Function Coverage | Percentage of executed functions |
| Instruction Coverage | Percentage of executed bytecode instructions |

Coverage helps identify untested areas, but high coverage does not automatically mean high-quality tests.

Focus on meaningful behavior and important edge cases.

# 🗁 Running Android Tests

Run local unit tests using Gradle:

```bash
./gradlew test
```

Run instrumented tests:

```bash
./gradlew connectedAndroidTest
```

Run tests for a specific build variant:

```bash
./gradlew testDebugUnitTest
```

Run instrumented tests for a specific variant:

```bash
./gradlew connectedDebugAndroidTest
```

Run tests from Android Studio:

1. Open the project.
2. Locate the test source file.
3. Right-click the test class or method.
4. Select Run.
5. Review the test results.

# 🗁 Continuous Integration Testing

Continuous Integration (CI) automatically executes tests when code changes are submitted.

A typical CI workflow:

```mermaid
flowchart TD
    A["Developer Pushes Code"] --> B["CI Pipeline Starts"]
    B --> C["Checkout Repository"]
    C --> D["Configure Android SDK"]
    D --> E["Build Application"]
    E --> F["Run Unit Tests"]
    F --> G["Run Instrumented Tests"]
    G --> H["Generate Reports"]
    H --> I{"All Checks Passed?"}
    I -->|Yes| J["Allow Merge or Continue Deployment"]
    I -->|No| K["Report Failure"]
```

CI tools commonly used for Android projects include:

* GitHub Actions.
* GitLab CI.
* Jenkins.
* Bitrise.
* CircleCI.

Example GitHub Actions workflow:

```yaml
name: Android Tests

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Set Up JDK
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Set Up Gradle
        uses: gradle/actions/setup-gradle@v4

      - name: Run Unit Tests
        run: ./gradlew test
```

Use Java and Gradle versions compatible with the project's Android Gradle Plugin and build configuration.

# 🗁 Test-Driven Development

Test-Driven Development (TDD) is a development approach in which tests are written before implementation.

The common TDD cycle:

```mermaid
flowchart TD
    A["Write a Failing Test"] --> B["Run Test"]
    B --> C["Confirm Failure"]
    C --> D["Implement Minimum Code"]
    D --> E["Run Test Again"]
    E --> F["Confirm Success"]
    F --> G["Refactor Code"]
    G --> A
```

The cycle is commonly called Red-Green-Refactor.

* Red: Write a test that fails.
* Green: Implement enough code to pass.
* Refactor: Improve the implementation while keeping tests passing.

# 🗁 Testing Best Practices

* Test business logic independently.
* Keep unit tests fast and deterministic.
* Use integration tests for component interactions.
* Use instrumentation tests for Android-specific behavior.
* Use Espresso for traditional View-based UI testing.
* Use Compose testing APIs for Compose interfaces.
* Use UI Automator for system UI interactions.
* Prefer dependency injection for testability.
* Use fakes and mocks appropriately.
* Avoid unnecessary network dependencies.
* Test success and failure scenarios.
* Test boundary conditions.
* Verify lifecycle behavior.
* Test multiple Android versions.
* Include accessibility testing.
* Automate tests in CI.
* Avoid arbitrary delays in asynchronous tests.
* Keep tests independent of execution order.
* Review failures rather than blindly retrying them.
* Measure meaningful behavior instead of targeting coverage percentages alone.

# 🗁 Common Testing Mistakes

**Mistake: Testing Everything Through the UI**

UI tests are generally slower and more fragile than unit tests.

Better approach:

* Test business logic with unit tests.
* Reserve UI tests for important user interactions.

**Mistake: Depending on Live APIs**

Network failures can make tests unreliable.

Better approach:

* Use controlled test servers or fake repositories.

**Mistake: Ignoring Edge Cases**

Testing only successful inputs leaves important defects undiscovered.

Better approach:

* Test empty, invalid, boundary, and unexpected values.

**Mistake: Excessive Mocking**

Over-mocking can produce tests that verify implementation details rather than application behavior.

Better approach:

* Use simple fakes when they are sufficient.

**Mistake: Using Arbitrary Sleep Calls**

Fixed delays make tests slower and unreliable.

Better approach:

* Use synchronization mechanisms such as Espresso IdlingResource or coroutine test utilities.

**Mistake: Testing Only on Emulators**

Some hardware and manufacturer-specific issues may not appear in emulators.

Better approach:

* Include physical devices in the testing strategy.

# 🗁 Practical Exercises

**Exercise 1: Unit Testing**

* Create a calculator class.
* Write JUnit tests.
* Test valid operations.
* Test invalid input.
* Verify exception behavior.

**Exercise 2: Business Logic Testing**

* Create an authentication validator.
* Test email validation.
* Test password rules.
* Test empty input.
* Test boundary conditions.

**Exercise 3: Mocking**

* Create a repository interface.
* Implement a service.
* Mock the repository with Mockito or MockK.
* Verify expected behavior.

**Exercise 4: Coroutine Testing**

* Create a coroutine-based repository.
* Return data using a suspend function.
* Test success and failure scenarios.
* Use `runTest`.

**Exercise 5: ViewModel Testing**

* Create a counter ViewModel.
* Test state updates.
* Test multiple operations.
* Verify initial state.

**Exercise 6: Room Database Testing**

* Create an in-memory database.
* Insert a record.
* Retrieve the record.
* Update and delete records.
* Verify database behavior.

**Exercise 7: Espresso UI Testing**

* Create a login screen.
* Enter username and password.
* Tap the login button.
* Verify the result.
* Test invalid credentials.

**Exercise 8: Compose UI Testing**

* Create a composable screen.
* Add semantic identifiers.
* Find UI elements.
* Perform interactions.
* Verify state changes.

**Exercise 9: UI Automator**

* Open system settings.
* Navigate to application settings.
* Verify a system UI element.
* Test permission-related workflows.

**Exercise 10: CI Automation**

* Configure GitHub Actions.
* Build the Android application.
* Execute unit tests.
* Generate test reports.
* Verify pull-request checks.

# 🗁 Official Documentation

* [Android Testing Fundamentals](https://developer.android.com/training/testing/fundamentals)
* [Local Unit Tests](https://developer.android.com/training/testing/local-tests)
* [Instrumented Tests](https://developer.android.com/training/testing/instrumented-tests)
* [AndroidX Test](https://developer.android.com/training/testing/instrumented-tests/androidx-test-libraries)
* [Espresso](https://developer.android.com/training/testing/espresso)
* [UI Automator](https://developer.android.com/training/testing/other-components/ui-automator)
* [Compose Testing](https://developer.android.com/develop/ui/compose/testing)
* [Robolectric](https://robolectric.org/)
* [Mockito](https://site.mockito.org/)
* [MockK](https://mockk.io/)
* [Kotlin Coroutines Testing](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/)
* [Android Macrobenchmark](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview)
* [Android Microbenchmark](https://developer.android.com/topic/performance/benchmarking/microbenchmark-overview)
* [Firebase Test Lab](https://firebase.google.com/docs/test-lab)
* [Android Vitals](https://developer.android.com/topic/performance/vitals)
* [JUnit](https://junit.org/junit4/)

# 🗁 Final Notes

Android testing is essential for building reliable applications.

A strong testing strategy combines fast unit tests, meaningful integration tests, targeted UI automation, and real-device compatibility testing.

JUnit, Mockito, Espresso, UI Automator, Compose testing, Robolectric, and Firebase Test Lab provide complementary capabilities for different testing requirements.

The next topic is Android Performance, covering startup optimization, memory management, rendering, profiling, battery efficiency, networking, and application responsiveness.
