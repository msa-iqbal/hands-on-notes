# Android Navigation

Android Navigation is the process of moving users between different screens, destinations, and application flows.

A well-designed navigation system helps users understand where they are, move between features, return to previous screens, and complete tasks without losing relevant application state.

Android supports several navigation approaches:

* Activity-based navigation.
* Fragment-based navigation.
* Jetpack Navigation Component.
* Navigation with Jetpack Compose.
* Deep links and app links.
* Nested navigation graphs.
* Bottom navigation and navigation drawers.

This document covers Android navigation architecture, implementation, navigation history, arguments, deep links, and best practices.

# 🗁 What Is Android Navigation?

Navigation describes how users move through an application's interface.

For example, an e-commerce application may contain:

* Home screen.
* Product listing.
* Product details.
* Shopping cart.
* Checkout.
* User profile.

A typical navigation flow looks like this:

```mermaid
flowchart TD
    A["Home"] --> B["Product List"]
    B --> C["Product Details"]
    C --> D["Shopping Cart"]
    D --> E["Checkout"]
    A --> F["Profile"]
    F --> G["Account Settings"]
```

Navigation determines:

* Which screen is displayed.
* How users move between screens.
* How the Back action behaves.
* How navigation state is preserved.
* How external links open specific screens.
* How different application sections are organized.

# 🗁 Navigation Approaches

Android provides multiple ways to implement navigation.

| Approach | Description |
|---|---|
| Activity navigation | Moves between application Activities |
| Fragment navigation | Replaces or manages Fragments inside an Activity |
| Navigation Component | Provides structured navigation using navigation graphs |
| Compose Navigation | Provides navigation for Jetpack Compose applications |
| Deep links | Open specific destinations from external links |
| App links | Open verified web URLs directly in an application |

For modern applications, Jetpack Navigation is generally preferable to manually managing complex navigation flows.

# 🗁 Activity-Based Navigation

Activities represent application screens or major application entry points.

The `Intent` class is commonly used to navigate between Activities.

Example project structure:

```text
app/
└── src/
    └── main/
        ├── java/
        │   └── com/example/myapp/
        │       ├── MainActivity.kt
        │       └── ProfileActivity.kt
        └── AndroidManifest.xml
```

# 🗁 Explicit Intent Navigation

An explicit Intent identifies the exact component that should be launched.

Example:

```kotlin
val intent = Intent(this, ProfileActivity::class.java)

startActivity(intent)
```

Required import:

```kotlin
import android.content.Intent
```

The target Activity must be declared in the application manifest when required by the component configuration.

```xml
<activity
    android:name=".ProfileActivity" />
```

A complete Activity example:

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_main)

        findViewById<Button>(R.id.profileButton)
            .setOnClickListener {
                val intent = Intent(this, ProfileActivity::class.java)
                startActivity(intent)
            }
    }
}
```

# 🗁 Passing Data Between Activities

Intent extras allow one Activity to pass data to another.

Example:

```kotlin
val intent = Intent(this, ProfileActivity::class.java)

intent.putExtra("username", "Muhammad")

startActivity(intent)
```

Receive the value:

```kotlin
class ProfileActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_profile)

        val username = intent.getStringExtra("username")

        findViewById<TextView>(R.id.usernameText).text = username
    }
}
```

Use consistent keys when passing data.

For larger or structured data, prefer appropriate Parcelable types or a shared data source rather than passing large objects through Intent extras.

# 🗁 Parcelable and Serializable

Android supports transferring objects through Bundles and Intent extras.

`Parcelable` is commonly preferred for Android-specific object transfer.

Example:

```kotlin
@Parcelize
data class User(
    val id: Int,
    val name: String,
    val email: String
) : Parcelable
```

Required plugin:

```kotlin
plugins {
    id("kotlin-parcelize")
}
```

Pass the object:

```kotlin
val intent = Intent(this, ProfileActivity::class.java)

intent.putExtra("user", user)

startActivity(intent)
```

Receive it using the typed API:

```kotlin
val user = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
    intent.getParcelableExtra("user", User::class.java)
} else {
    @Suppress("DEPRECATION")
    intent.getParcelableExtra<User>("user")
}
```

For simple values, use primitive extras or strings instead of introducing unnecessary serialization.

# 🗁 Returning Results Between Activities

Modern Android development provides the Activity Result API.

It is preferred over the older `startActivityForResult()` approach.

Register a launcher:

```kotlin
private val profileLauncher =
    registerForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { result ->

        if (result.resultCode == Activity.RESULT_OK) {
            val updatedName = result.data?.getStringExtra("updated_name")
        }
    }
```

Launch the Activity:

```kotlin
val intent = Intent(this, ProfileActivity::class.java)

profileLauncher.launch(intent)
```

Return a result from the second Activity:

```kotlin
val result = Intent().apply {
    putExtra("updated_name", "Updated User")
}

setResult(Activity.RESULT_OK, result)

finish()
```

Register Activity Result launchers before the Activity or Fragment is created, such as during property initialization or an appropriate early lifecycle callback.

# 🗁 Fragment-Based Navigation

Fragments represent reusable portions of an application's user interface.

An Activity can host multiple Fragments and manage transitions between them.

Example:

```text
MainActivity
    |
    └── FragmentContainerView
            |
            ├── HomeFragment
            ├── ProfileFragment
            └── SettingsFragment
```

A Fragment container provides a location where Fragments can be displayed.

Example XML:

```xml
<androidx.fragment.app.FragmentContainerView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/fragment_container"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

# 🗁 Fragment Transactions

FragmentManager manages Fragment transactions.

Example:

```kotlin
supportFragmentManager.beginTransaction()
    .replace(R.id.fragment_container, ProfileFragment())
    .addToBackStack(null)
    .commit()
```

Important methods:

| Method | Purpose |
|---|---|
| `add()` | Adds a Fragment |
| `replace()` | Replaces the current Fragment in a container |
| `remove()` | Removes a Fragment |
| `hide()` | Hides a Fragment |
| `show()` | Shows a previously hidden Fragment |
| `addToBackStack()` | Adds the transaction to the back stack |
| `commit()` | Schedules the transaction |

Fragment transactions should be managed carefully to avoid duplicate destinations and inconsistent back-stack behavior.

# 🗁 Fragment Back Stack

The Fragment back stack stores previous Fragment transactions.

For example:

```text
HomeFragment
    |
    v
ProductFragment
    |
    v
ProductDetailsFragment
```

Pressing Back can return through the previous destinations:

```text
ProductDetailsFragment
    |
    v
ProductFragment
    |
    v
HomeFragment
```

Adding a transaction to the back stack:

```kotlin
supportFragmentManager.beginTransaction()
    .replace(R.id.fragment_container, ProductFragment())
    .addToBackStack("product")
    .commit()
```

A transaction added to the back stack can be reversed when the user navigates backward.

# 🗁 What Is Jetpack Navigation?

Jetpack Navigation is an AndroidX library that simplifies application navigation.

It provides:

* Navigation graphs.
* Navigation destinations.
* Navigation actions.
* Back-stack management.
* Safe argument passing with Navigation Safe Args.
* Deep-link handling.
* Navigation integration with Fragments.
* Navigation integration with Jetpack Compose.

The Navigation Component separates navigation structure from individual UI components.

# 🗁 Navigation Component Architecture

The main components are:

| Component | Responsibility |
|---|---|
| Navigation graph | Defines application destinations and navigation paths |
| NavHost | Displays the current navigation destination |
| NavController | Controls navigation between destinations |
| Destination | Represents a screen or navigation target |
| NavAction | Defines a navigation operation |
| NavArgument | Defines data passed to a destination |

Architecture:

```mermaid
flowchart TD
    A["User Interaction"] --> B["NavController"]
    B --> C["Navigation Graph"]
    C --> D["Destination Selection"]
    D --> E["NavHost"]
    E --> F["Current Screen"]
```

# 🗁 Navigation Dependencies

Add compatible AndroidX Navigation dependencies.

For a Fragment-based application:

```kotlin
dependencies {
    implementation("androidx.navigation:navigation-fragment-ktx:<version>")
    implementation("androidx.navigation:navigation-ui-ktx:<version>")
}
```

For Jetpack Compose:

```kotlin
dependencies {
    implementation("androidx.navigation:navigation-compose:<version>")
}
```

Replace `<version>` with a compatible stable version.

Keep related Navigation libraries on compatible versions.

# 🗁 Creating a Navigation Graph

Create a navigation resource directory:

```text
app/
└── src/
    └── main/
        └── res/
            └── navigation/
                └── nav_graph.xml
```

Example navigation graph:

```xml
<?xml version="1.0" encoding="utf-8"?>
<navigation
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/nav_graph"
    app:startDestination="@id/homeFragment">

    <fragment
        android:id="@+id/homeFragment"
        android:name="com.example.myapp.HomeFragment"
        android:label="Home">

        <action
            android:id="@+id/action_home_to_profile"
            app:destination="@id/profileFragment" />

    </fragment>

    <fragment
        android:id="@+id/profileFragment"
        android:name="com.example.myapp.ProfileFragment"
        android:label="Profile" />

</navigation>
```

The `startDestination` identifies the first destination displayed when the navigation graph is initialized.

# 🗁 Creating a NavHost

A `NavHostFragment` hosts navigation destinations.

Example Activity layout:

```xml
<androidx.fragment.app.FragmentContainerView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/nav_host_fragment"
    android:name="androidx.navigation.fragment.NavHostFragment"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:defaultNavHost="true"
    app:navGraph="@navigation/nav_graph" />
```

`app:defaultNavHost="true"` allows the NavHost to participate in handling the system Back action.

# 🗁 NavController

`NavController` manages navigation operations.

Retrieve it from a navigation host:

```kotlin
val navController = findNavController()
```

Inside a Fragment, use:

```kotlin
findNavController()
    .navigate(R.id.profileFragment)
```

You can also navigate using a defined action:

```kotlin
findNavController()
    .navigate(R.id.action_home_to_profile)
```

Required import:

```kotlin
import androidx.navigation.fragment.findNavController
```

# 🗁 Navigation Between Fragments

Suppose an application contains:

* HomeFragment.
* ProfileFragment.
* SettingsFragment.

From HomeFragment:

```kotlin
class HomeFragment : Fragment(R.layout.fragment_home) {

    override fun onViewCreated(
        view: View,
        savedInstanceState: Bundle?
    ) {
        super.onViewCreated(view, savedInstanceState)

        view.findViewById<Button>(R.id.profileButton)
            .setOnClickListener {
                findNavController().navigate(
                    R.id.action_home_to_profile
                )
            }
    }
}
```

Navigation can be performed using destination IDs, action IDs, or directions generated by Safe Args.

# 🗁 Navigation Arguments

Navigation arguments allow one destination to receive data from another.

Example XML:

```xml
<fragment
    android:id="@+id/profileFragment"
    android:name="com.example.myapp.ProfileFragment"
    android:label="Profile">

    <argument
        android:name="username"
        app:argType="string" />

</fragment>
```

Pass the argument:

```kotlin
val bundle = bundleOf(
    "username" to "Muhammad"
)

findNavController().navigate(
    R.id.profileFragment,
    bundle
)
```

Read the argument:

```kotlin
val username = arguments?.getString("username")
```

For more structured navigation arguments, use Safe Args.

# 🗁 Safe Args

Safe Args is a Gradle plugin that generates type-safe classes for navigation arguments and actions.

It reduces errors caused by incorrect argument keys or types.

A typical project configuration uses the Navigation Safe Args plugin compatible with the project's Gradle and Navigation versions.

Example destination:

```xml
<fragment
    android:id="@+id/profileFragment"
    android:name="com.example.myapp.ProfileFragment">

    <argument
        android:name="userId"
        app:argType="integer" />

</fragment>
```

With generated directions:

```kotlin
val action =
    HomeFragmentDirections.actionHomeToProfile(userId = 10)

findNavController().navigate(action)
```

The generated API depends on the navigation graph and configured plugin.

# 🗁 Back Navigation

Back navigation allows users to return to previous destinations.

The Navigation Component manages the navigation back stack automatically.

Example:

```kotlin
findNavController().navigateUp()
```

The system Back action is generally handled by the NavHost.

For custom Back behavior, use the appropriate AndroidX Back APIs rather than manually intercepting key events.

# 🗁 Pop Back Stack

`popBackStack()` removes the current destination from the navigation back stack.

Example:

```kotlin
findNavController().popBackStack()
```

You can also return to a specific destination:

```kotlin
findNavController().popBackStack(
    R.id.homeFragment,
    false
)
```

The second parameter controls whether the target destination itself is removed.

# 🗁 Navigation Options

Navigation options control how destinations are added to or removed from the back stack.

Example:

```kotlin
findNavController().navigate(
    R.id.profileFragment,
    null,
    navOptions {
        launchSingleTop = true
    }
)
```

Important options include:

| Option | Purpose |
|---|---|
| `launchSingleTop` | Avoids creating another copy at the top of the back stack |
| `popUpTo` | Removes destinations up to a specified destination |
| `inclusive` | Controls whether the target of `popUpTo` is also removed |
| `restoreState` | Restores previously saved destination state when available |
| `saveState` | Saves state for destinations removed by `popUpTo` |

These options are useful for implementing bottom navigation and other complex navigation patterns.

# 🗁 Nested Navigation Graphs

A nested navigation graph groups related destinations.

Example:

```text
Main Navigation Graph
    |
    ├── Authentication Graph
    │       ├── Login
    │       └── Register
    |
    ├── Main Graph
    │       ├── Home
    │       ├── Search
    │       └── Profile
    |
    └── Checkout Graph
            ├── Cart
            ├── Address
            └── Payment
```

Nested graphs help organize large applications into independent navigation flows.

They are especially useful for:

* Authentication.
* Onboarding.
* Checkout.
* User account management.
* Multi-step forms.

# 🗁 Bottom Navigation

Bottom navigation provides access to the main sections of an application.

Example:

```text
+----------------------------------+
|                                  |
|          Current Screen          |
|                                  |
+----------------------------------+
|   Home    Search    Cart Profile |
+----------------------------------+
```

For Fragment-based navigation, use `BottomNavigationView` with a Navigation graph.

XML:

```xml
<com.google.android.material.bottomnavigation.BottomNavigationView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/bottom_navigation"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_gravity="bottom" />
```

Connect it to the NavController:

```kotlin
val navController =
    findNavController(R.id.nav_host_fragment)

val bottomNavigation =
    findViewById<BottomNavigationView>(R.id.bottom_navigation)

bottomNavigation.setupWithNavController(navController)
```

The menu item IDs should correspond to the appropriate top-level destination IDs.

This integration supports navigation between top-level sections and coordinates with the Navigation Component's back-stack behavior.

# 🗁 Navigation Drawer

A navigation drawer provides access to application destinations through a side panel.

It is useful when an application has several major sections or secondary navigation items.

Common elements include:

* Navigation header.
* Menu items.
* Account information.
* Application settings.
* Logout action.

For Material-based applications, `NavigationView` can be integrated with a NavController.

# 🗁 Navigation in Jetpack Compose

Jetpack Compose provides declarative UI development.

Compose Navigation uses a `NavController`, a navigation host, and composable destinations.

Add the dependency:

```kotlin
implementation("androidx.navigation:navigation-compose:<version>")
```

# 🗁 Creating a Compose NavController

Create a controller using `rememberNavController()`.

Example:

```kotlin
@Composable
fun MyApp() {

    val navController = rememberNavController()

    NavHost(
        navController = navController,
        startDestination = "home"
    ) {

        composable("home") {
            HomeScreen(
                onNavigateToProfile = {
                    navController.navigate("profile")
                }
            )
        }

        composable("profile") {
            ProfileScreen()
        }
    }
}
```

Required imports:

```kotlin
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
```

# 🗁 Compose Navigation Routes

Routes identify navigation destinations.

In simple examples, routes can be represented as strings.

```kotlin
navController.navigate("home")
navController.navigate("profile")
navController.navigate("settings")
```

For larger applications, use a structured route model.

Modern Navigation Compose supports type-safe routes using Kotlin serialization.

Example:

```kotlin
@Serializable
data object Home

@Serializable
data class Profile(
    val userId: Int
)
```

Configure the navigation graph:

```kotlin
@Composable
fun AppNavigation() {

    val navController = rememberNavController()

    NavHost(
        navController = navController,
        startDestination = Home
    ) {

        composable<Home> {
            HomeScreen(
                onOpenProfile = { userId ->
                    navController.navigate(Profile(userId))
                }
            )
        }

        composable<Profile> { backStackEntry ->

            val profile = backStackEntry.toRoute<Profile>()

            ProfileScreen(userId = profile.userId)
        }
    }
}
```

This approach requires compatible Navigation Compose and Kotlin serialization configuration.

# 🗁 Passing Arguments in Compose Navigation

With typed routes:

```kotlin
@Serializable
data class ProductDetails(
    val productId: Int
)
```

Navigate:

```kotlin
navController.navigate(
    ProductDetails(productId = 100)
)
```

Receive:

```kotlin
composable<ProductDetails> { backStackEntry ->

    val route = backStackEntry.toRoute<ProductDetails>()

    ProductDetailsScreen(productId = route.productId)
}
```

Prefer passing identifiers and small navigation arguments rather than large application objects.

Load the actual data from an appropriate repository or data source.

# 🗁 Compose Back Navigation

Navigate backward:

```kotlin
navController.popBackStack()
```

Navigate up:

```kotlin
navController.navigateUp()
```

Clear previous destinations when changing the application flow:

```kotlin
navController.navigate(Home) {
    popUpTo(navController.graph.id) {
        inclusive = true
    }
    launchSingleTop = true
}
```

Use `popUpTo` carefully because it changes navigation history.

# 🗁 Deep Links

A deep link is a link that opens a specific destination inside an application.

For example:

```text
https://example.com/products/100
```

The application can interpret the URL and open the corresponding product details screen.

Deep links are useful for:

* Email links.
* Website links.
* Notifications.
* Messaging applications.
* Marketing campaigns.
* External application integrations.

# 🗁 Navigation Component Deep Links

A Fragment destination can declare a deep link.

Example:

```xml
<fragment
    android:id="@+id/productDetailsFragment"
    android:name="com.example.myapp.ProductDetailsFragment"
    android:label="Product Details">

    <deepLink
        app:uri="https://example.com/products/{productId}" />

    <argument
        android:name="productId"
        app:argType="string" />

</fragment>
```

The application must also have the appropriate manifest configuration for external deep-link entry points.

Navigation Component can then interpret the matching URI and populate the destination arguments.

# 🗁 Android App Links

Android App Links are verified HTTP or HTTPS links associated with a website and an Android application.

They allow supported web URLs to open directly in the associated application after domain verification.

A typical manifest declaration:

```xml
<activity
    android:name=".MainActivity"
    android:exported="true">

    <intent-filter android:autoVerify="true">

        <action android:name="android.intent.action.VIEW" />

        <category android:name="android.intent.category.DEFAULT" />

        <category android:name="android.intent.category.BROWSABLE" />

        <data
            android:scheme="https"
            android:host="example.com" />

    </intent-filter>

</activity>
```

The website must publish a valid Digital Asset Links file:

```text
https://example.com/.well-known/assetlinks.json
```

The file associates the website with the Android application using the package name and signing certificate fingerprint.

App Links verification is different from simply declaring a custom URL scheme.

# 🗁 Handling External Intents

An Activity can receive an external Intent.

Example:

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    val data: Uri? = intent?.data

    data?.let { uri ->
        Log.d("DeepLink", "Received URI: $uri")
    }
}
```

When processing external input:

* Validate the URI.
* Validate identifiers and arguments.
* Do not trust external parameters.
* Avoid exposing sensitive destinations.
* Apply appropriate authentication and authorization checks.

A deep link should never bypass server-side access control.

# 🗁 Navigation and Notifications

Notifications can open a specific application destination.

For Activity-based navigation, use a `PendingIntent`.

Example:

```kotlin
val intent = Intent(this, MainActivity::class.java).apply {
    action = Intent.ACTION_VIEW
    data = Uri.parse("https://example.com/products/100")
}

val pendingIntent = PendingIntent.getActivity(
    this,
    100,
    intent,
    PendingIntent.FLAG_UPDATE_CURRENT or
        PendingIntent.FLAG_IMMUTABLE
)
```

The Activity can process the incoming URI and navigate to the appropriate destination.

For Navigation Component applications, use `NavDeepLinkBuilder` where appropriate to create a PendingIntent associated with a destination.

# 🗁 Navigation State Restoration

Navigation state represents the current destination and its navigation history.

AndroidX Navigation provides state restoration capabilities, but correct restoration depends on:

* Proper navigation graph configuration.
* Stable destination identifiers or route definitions.
* Appropriate state-saving options.
* Correct handling of application process recreation.
* Avoiding unnecessary navigation during Activity recreation.

For Compose applications, create the NavController using `rememberNavController()` within the appropriate composition so its saveable state can participate in restoration.

Do not store the entire navigation back stack manually unless the architecture specifically requires it.

# 🗁 Multiple Back Stacks

Applications with bottom navigation may need independent navigation histories for each section.

Example:

```text
Home Stack
    Home
      |
    Product
      |
    Product Details

Search Stack
    Search
      |
    Search Results

Profile Stack
    Profile
      |
    Settings
```

Switching between sections should preserve each section's navigation state when that behavior is required.

Navigation Component supports multiple back-stack behavior through `saveState`, `restoreState`, and `popUpTo`.

Compose Navigation can implement similar behavior through navigation options.

# 🗁 Navigation Architecture Best Practices

* Use a consistent navigation architecture.
* Prefer Navigation Component for structured Fragment navigation.
* Use Navigation Compose for Compose-based navigation.
* Keep navigation logic separate from business logic.
* Use type-safe arguments where available.
* Pass identifiers instead of large objects.
* Validate external deep-link input.
* Handle Back navigation consistently.
* Avoid creating duplicate destinations.
* Use nested graphs for independent application flows.
* Preserve navigation state when switching major application sections.
* Use a single clear navigation owner for each navigation graph.
* Avoid navigating repeatedly from recomposition or repeated state emissions.
* Test navigation after configuration changes and process recreation.

# 🗁 Common Navigation Mistakes

**Mistake: Using Intents for Every Small Screen Transition**

Creating many Activities can complicate state management and navigation history.

Better approach:

* Use Activity navigation for appropriate application boundaries.
* Use Fragments or Compose destinations for screen-level navigation.

**Mistake: Passing Large Objects Through Navigation Arguments**

Large objects increase serialization and restoration complexity.

Better approach:

* Pass a stable identifier.
* Retrieve the actual object from a repository.

**Mistake: Ignoring Back-Stack Behavior**

Users may encounter unexpected navigation loops or duplicated screens.

Better approach:

* Understand `popBackStack()`.
* Use `popUpTo` where appropriate.
* Test system Back and navigation Up behavior.

**Mistake: Navigating During Every Recomposition**

Compose can recompose frequently.

Better approach:

* Trigger navigation from user events or carefully controlled side effects.
* Avoid performing navigation as an unconditional composable body operation.

**Mistake: Trusting Deep-Link Parameters**

External URLs can contain invalid or manipulated values.

Better approach:

* Validate every external argument.
* Check authorization before displaying protected information.

**Mistake: Using Multiple Controllers for One Navigation Flow**

Uncoordinated controllers can produce confusing navigation behavior.

Better approach:

* Establish clear navigation ownership.
* Use separate controllers only for intentionally independent navigation stacks.

# 🗁 Navigation Testing

Test navigation behavior under normal and unusual conditions.

Important scenarios:

* Opening a destination.
* Returning with the system Back action.
* Navigating Up.
* Passing arguments.
* Handling missing or invalid arguments.
* Switching bottom-navigation sections.
* Opening deep links.
* Restoring state after Activity recreation.
* Handling notification navigation.
* Preventing duplicate destinations.

Useful testing tools include:

* AndroidX Navigation Testing.
* Espresso.
* Compose UI Testing.
* ActivityScenario.
* FragmentScenario.

# 🗁 Practical Exercises

**Exercise 1: Activity Navigation**

* Create HomeActivity and ProfileActivity.
* Navigate between them using explicit Intents.
* Pass a username.
* Display the received value.

**Exercise 2: Fragment Transactions**

* Create HomeFragment and SettingsFragment.
* Display them inside a Fragment container.
* Navigate between them.
* Add transactions to the back stack.
* Test Back navigation.

**Exercise 3: Navigation Component**

* Create a navigation graph.
* Add HomeFragment and ProfileFragment.
* Configure HomeFragment as the start destination.
* Create a navigation action.
* Navigate using NavController.

**Exercise 4: Navigation Arguments**

* Add a `userId` argument.
* Pass a value from HomeFragment.
* Receive it in ProfileFragment.
* Display the value.

**Exercise 5: Bottom Navigation**

* Create Home, Search, and Profile destinations.
* Add a BottomNavigationView.
* Connect it to NavController.
* Test navigation between sections.

**Exercise 6: Compose Navigation**

* Create Home and Profile composables.
* Configure a NavHost.
* Navigate using NavController.
* Pass a typed route argument.

**Exercise 7: Deep Links**

* Configure a product details deep link.
* Open it from a browser or ADB.
* Extract the product identifier.
* Display the correct destination.

**Exercise 8: Navigation State**

* Create multiple top-level navigation sections.
* Navigate several levels inside each section.
* Switch between sections.
* Verify that each section restores its expected back stack.

# 🗁 Useful ADB Commands

Test an Activity directly:

```bash
adb shell am start \
  -n com.example.myapp/.MainActivity
```

Open a deep link:

```bash
adb shell am start \
  -a android.intent.action.VIEW \
  -d "https://example.com/products/100"
```

Inspect the current Activity and task information:

```bash
adb shell dumpsys activity activities
```

These commands are useful for testing navigation from outside the application.

# 🗁 Official Documentation

* [Navigation Overview](https://developer.android.com/guide/navigation)
* [Navigation Component](https://developer.android.com/guide/navigation/design)
* [Navigation with Fragments](https://developer.android.com/guide/navigation/navigation-getting-started)
* [Navigation with Compose](https://developer.android.com/develop/ui/compose/navigation)
* [Navigation Principles](https://developer.android.com/guide/navigation/principles)
* [Navigation Arguments](https://developer.android.com/guide/navigation/use-graph/pass-data)
* [Deep Links](https://developer.android.com/guide/navigation/design/deep-link)
* [Android App Links](https://developer.android.com/training/app-links)
* [Activity Result APIs](https://developer.android.com/training/basics/intents/result)
* [FragmentManager](https://developer.android.com/guide/fragments/fragmentmanager)

# 🗁 Final Notes

Android navigation provides the structure through which users move between application screens and features.

For small applications, explicit Intents and simple Fragment transactions may be sufficient. Larger applications benefit from structured navigation graphs, centralized navigation ownership, type-safe arguments, and well-defined back-stack behavior.

Choose the navigation approach that matches the application's UI architecture, and test both forward and backward navigation thoroughly.

The next topic is Android Storage, which covers databases, files, preferences, DataStore, and other mechanisms for storing application data.
