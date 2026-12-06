# Android Fragments

A Fragment is a reusable Android UI component that represents a portion of an application's user interface and behavior.

Fragments are hosted inside an Activity or another Fragment. They allow developers to divide complex interfaces into smaller, manageable, and reusable components.

Fragments are commonly used for:

* Multi-screen application interfaces.
* Tablet and large-screen layouts.
* Navigation between application screens.
* Reusable UI components.
* Master-detail interfaces.
* Modular application architecture.

Although Jetpack Compose and single-Activity architectures are common in modern Android development, Fragments remain important in existing Android applications and applications built with the Android Views system.

# 🗁 What Is a Fragment?

A Fragment represents a reusable portion of an application's UI.

Unlike an Activity, a Fragment cannot independently exist as an application entry point. It must be hosted by an Activity or another Fragment.

A Fragment has its own lifecycle, UI lifecycle, state, and event-handling methods.

Examples include:

* Home Fragment.
* Profile Fragment.
* Settings Fragment.
* Dashboard Fragment.
* Product List Fragment.
* Product Details Fragment.

# 🗁 Activity vs Fragment

| Feature | Activity | Fragment |
|---|---|---|
| Purpose | Represents an application component and window | Represents a portion of a UI |
| Independent entry point | Yes | No |
| Manifest declaration | Required | Not required |
| Lifecycle | Activity lifecycle | Fragment and view lifecycle |
| Hosting | Managed by Android | Hosted by an Activity or Fragment |
| Reusability | Can be launched as a component | Can be reused in different hosts |
| UI | Can host a complete screen | Usually hosts part of a screen |

An Activity can contain multiple Fragments, and a Fragment can contain child Fragments.

# 🗁 Fragment Architecture

A Fragment is managed by a `FragmentManager`.

The FragmentManager coordinates Fragment creation, attachment, removal, replacement, and navigation-related operations.

```mermaid
flowchart TD
    A["Android Operating System"]
    B["MainActivity"]
    C["FragmentManager"]
    D["HomeFragment"]
    E["ProfileFragment"]
    F["SettingsFragment"]

    A --> B
    B --> C
    C --> D
    C --> E
    C --> F
```

A Fragment's lifecycle is connected to its host's lifecycle. The FragmentManager also manages Fragment transactions and restoration.

# 🗁 Fragment Dependencies

For applications using Android Views and Fragments, add the AndroidX Fragment dependency.

Example using Gradle Kotlin DSL:

```kotlin
dependencies {
    implementation("androidx.fragment:fragment-ktx:<version>")
}
```

Replace `<version>` with a compatible stable version from the official AndroidX release information.

Many Android project templates already include the necessary dependency.

# 🗁 Create a Fragment

Create a Kotlin class that extends `Fragment`.

Example:

```kotlin
package com.example.myapp

import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.fragment.app.Fragment

class HomeFragment : Fragment() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Initialize non-UI Fragment state.
    }

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        return inflater.inflate(
            R.layout.fragment_home,
            container,
            false
        )
    }
}
```

Important elements:

* `Fragment` is the base class.
* `onCreate()` initializes non-UI Fragment state.
* `onCreateView()` creates the Fragment's UI.
* `LayoutInflater` converts an XML layout resource into a View hierarchy.
* `container` represents the parent ViewGroup.
* `false` prevents the inflated layout from being attached automatically.

# 🗁 Create an XML Layout

Create a file named `fragment_home.xml` inside the `res/layout/` directory.

Example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp">

    <TextView
        android:id="@+id/homeTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Home Fragment"
        android:textSize="24sp" />

</LinearLayout>
```

The Fragment displays this layout when Android creates its View hierarchy.

# 🗁 Host a Fragment in an Activity

An Activity can host a Fragment using `FragmentContainerView`.

Example XML layout:

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.fragment.app.FragmentContainerView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/fragmentContainer"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

Set the layout in the Activity:

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_main)
    }
}
```

The container provides a location where Fragments can be displayed.

# 🗁 Add a Fragment Programmatically

Use `supportFragmentManager` to manage Fragments from an `AppCompatActivity`.

Example:

```kotlin
supportFragmentManager.beginTransaction()
    .add(
        R.id.fragmentContainer,
        HomeFragment()
    )
    .commit()
```

This adds `HomeFragment` to the container.

When the Activity is recreated, the FragmentManager can restore previously managed Fragments. Therefore, avoid blindly adding the same initial Fragment every time `onCreate()` executes.

A common approach is to perform initial Fragment setup only when there is no restored state:

```kotlin
if (savedInstanceState == null) {
    supportFragmentManager.beginTransaction()
        .add(R.id.fragmentContainer, HomeFragment())
        .commit()
}
```

# 🗁 Fragment Transactions

A Fragment transaction describes changes to the Fragments managed by a FragmentManager.

Common transaction operations include:

| Operation | Purpose |
|---|---|
| `add()` | Adds a Fragment |
| `replace()` | Replaces a Fragment in a container |
| `remove()` | Removes a Fragment |
| `hide()` | Hides a Fragment's UI |
| `show()` | Shows a previously hidden Fragment |
| `attach()` | Reattaches a detached Fragment |
| `detach()` | Detaches a Fragment's UI |

Example:

```kotlin
supportFragmentManager.beginTransaction()
    .replace(R.id.fragmentContainer, ProfileFragment())
    .commit()
```

The `replace()` operation removes the existing Fragment from the specified container and adds the new Fragment.

# 🗁 Fragment Back Stack

A Fragment transaction can be added to the FragmentManager's back stack.

This allows users to navigate back to a previous Fragment state.

Example:

```kotlin
supportFragmentManager.beginTransaction()
    .replace(R.id.fragmentContainer, ProfileFragment())
    .addToBackStack(null)
    .commit()
```

When the user presses Back, the FragmentManager can pop the transaction from its back stack and restore the previous Fragment state.

```mermaid
flowchart TD
    A["HomeFragment"]
    B["ProfileFragment"]
    C["SettingsFragment"]

    A -->|"Open Profile"| B
    B -->|"Open Settings"| C
    C -->|"Back"| B
    B -->|"Back"| A
```

Adding a transaction to the back stack is optional. Without it, the transaction is not available for restoration through FragmentManager's Back stack.

# 🗁 Fragment Lifecycle

Fragments have lifecycle callbacks that describe their relationship with the host Activity and their own UI.

Important lifecycle callbacks include:

| Callback | Purpose |
|---|---|
| `onAttach()` | Fragment becomes associated with its host |
| `onCreate()` | Initializes non-UI Fragment state |
| `onCreateView()` | Creates the Fragment's View |
| `onViewCreated()` | Called after the View is created |
| `onStart()` | Fragment becomes visible |
| `onResume()` | Fragment becomes active |
| `onPause()` | Fragment loses foreground interaction |
| `onStop()` | Fragment is no longer visible |
| `onDestroyView()` | Fragment's View is destroyed |
| `onDestroy()` | Fragment instance is being destroyed |
| `onDetach()` | Fragment is disconnected from its host |

# 🗁 Fragment Lifecycle Diagram

```mermaid
flowchart TD
    A["onAttach()"]
    B["onCreate()"]
    C["onCreateView()"]
    D["onViewCreated()"]
    E["onStart()"]
    F["onResume()"]
    G["onPause()"]
    H["onStop()"]
    I["onDestroyView()"]
    J["onDestroy()"]
    K["onDetach()"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
```

This is a simplified lifecycle path. Actual callback sequences depend on the Fragment's state, host state, and FragmentManager operations.

# 🗁 onAttach()

`onAttach()` is called when the Fragment becomes associated with its host.

Example:

```kotlin
override fun onAttach(context: Context) {
    super.onAttach(context)

    // Fragment is attached to its host.
}
```

It is useful when the Fragment needs access to its host context.

# 🗁 onCreate()

`onCreate()` initializes non-UI Fragment state.

Example:

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    // Initialize Fragment-level state.
}
```

Avoid accessing the Fragment's View hierarchy here because the View has not yet been created.

# 🗁 onCreateView()

`onCreateView()` creates and returns the Fragment's View hierarchy.

Example:

```kotlin
override fun onCreateView(
    inflater: LayoutInflater,
    container: ViewGroup?,
    savedInstanceState: Bundle?
): View {
    return inflater.inflate(
        R.layout.fragment_home,
        container,
        false
    )
}
```

This callback is responsible for inflating the XML layout or creating the required View hierarchy.

# 🗁 onViewCreated()

`onViewCreated()` is called after the Fragment's View has been created.

It is commonly used for:

* Initializing View references.
* Setting click listeners.
* Configuring RecyclerViews.
* Observing UI state.
* Setting up view-related behavior.

Example:

```kotlin
override fun onViewCreated(
    view: View,
    savedInstanceState: Bundle?
) {
    super.onViewCreated(view, savedInstanceState)

    val title = view.findViewById<TextView>(R.id.homeTitle)

    title.text = "Welcome Home"
}
```

This is generally a better place for View initialization than `onCreate()`.

# 🗁 onDestroyView()

`onDestroyView()` is called when the Fragment's View hierarchy is destroyed.

The Fragment instance may remain alive after its View is destroyed.

This distinction is important because a Fragment can outlive its UI.

Example:

```kotlin
override fun onDestroyView() {
    super.onDestroyView()

    // Release references to View-related objects.
}
```

In applications using View Binding, clear the binding reference here.

# 🗁 Fragment Lifecycle vs View Lifecycle

A Fragment has two related but distinct lifecycles:

* Fragment lifecycle: Represents the lifetime of the Fragment instance.
* View lifecycle: Represents the lifetime of the Fragment's UI hierarchy.

A Fragment can remain in memory while its View is destroyed.

```mermaid
flowchart TD
    A["Fragment Created"]
    B["Fragment View Created"]
    C["View Lifecycle Active"]
    D["Fragment View Destroyed"]
    E["Fragment Instance Still Exists"]
    F["Fragment Destroyed"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|"View recreated"| B
    E --> F
```

This is why View-related references should not be retained after `onDestroyView()`.

# 🗁 View Binding in Fragments

View Binding provides type-safe access to XML layout Views.

Example:

```kotlin
private var _binding: FragmentHomeBinding? = null

private val binding: FragmentHomeBinding
    get() = requireNotNull(_binding)

override fun onCreateView(
    inflater: LayoutInflater,
    container: ViewGroup?,
    savedInstanceState: Bundle?
): View {
    _binding = FragmentHomeBinding.inflate(
        inflater,
        container,
        false
    )

    return binding.root
}

override fun onViewCreated(
    view: View,
    savedInstanceState: Bundle?
) {
    super.onViewCreated(view, savedInstanceState)

    binding.homeTitle.text = "Welcome Home"
}

override fun onDestroyView() {
    super.onDestroyView()

    _binding = null
}
```

Enable View Binding in the module-level Gradle file:

```kotlin
android {
    buildFeatures {
        viewBinding = true
    }
}
```

The generated binding class name is based on the XML layout filename. For `fragment_home.xml`, Android generates `FragmentHomeBinding`.

# 🗁 Communicate Between Fragments

Fragments sometimes need to exchange information.

Common approaches include:

* Shared ViewModel.
* Fragment Result API.
* Navigation arguments.
* A shared repository.
* Parent-child Fragment communication.

Prefer lifecycle-aware approaches instead of tightly coupling Fragments to each other.

# 🗁 Shared ViewModel

A shared ViewModel can allow multiple Fragments in the same Activity to observe and update shared UI state.

Example:

```kotlin
class SharedViewModel : ViewModel() {

    private val _message = MutableLiveData<String>()

    val message: LiveData<String> = _message

    fun updateMessage(value: String) {
        _message.value = value
    }
}
```

Access the Activity-scoped ViewModel from a Fragment:

```kotlin
private val viewModel: SharedViewModel by activityViewModels()
```

Update shared state:

```kotlin
viewModel.updateMessage("Hello from HomeFragment")
```

Observe shared state:

```kotlin
viewModel.message.observe(viewLifecycleOwner) { message ->
    // Update the UI.
}
```

Use `viewLifecycleOwner` when observing UI-related LiveData so that the observer follows the Fragment's View lifecycle.

# 🗁 Fragment Result API

The Fragment Result API provides a way to communicate a result between Fragments using a shared FragmentManager.

In the Fragment that sends the result:

```kotlin
val result = Bundle().apply {
    putString("username", "Alex")
}

parentFragmentManager.setFragmentResult(
    "user_request",
    result
)
```

In the Fragment that receives the result:

```kotlin
parentFragmentManager.setFragmentResultListener(
    "user_request",
    viewLifecycleOwner
) { _, bundle ->

    val username = bundle.getString("username")
}
```

The request key identifies the result channel.

Use the same FragmentManager and matching request key for the sender and receiver.

# 🗁 Fragment Arguments

Fragments can receive initial data through arguments.

Example:

```kotlin
val fragment = ProfileFragment().apply {
    arguments = Bundle().apply {
        putString("username", "Alex")
    }
}
```

Read the value:

```kotlin
val username = arguments?.getString("username")
```

Arguments should be supplied before the Fragment is added to the FragmentManager.

For Navigation Component applications, navigation arguments provide a more structured way to pass data between destinations.

# 🗁 Child Fragments

A Fragment can host another Fragment using its child FragmentManager.

This is useful when building nested interfaces.

Example:

```kotlin
childFragmentManager.beginTransaction()
    .replace(R.id.childFragmentContainer, DetailsFragment())
    .commit()
```

The child Fragment's lifecycle is managed in relation to its parent Fragment.

Use nested Fragments only when they provide a clear architectural benefit.

# 🗁 DialogFragment

`DialogFragment` is a Fragment designed to display dialog interfaces.

It helps manage dialog lifecycle behavior and state restoration.

Example:

```kotlin
class ConfirmDialogFragment : DialogFragment() {

    override fun onCreateDialog(
        savedInstanceState: Bundle?
    ): Dialog {
        return AlertDialog.Builder(requireContext())
            .setTitle("Confirmation")
            .setMessage("Do you want to continue?")
            .setPositiveButton("Yes") { _, _ ->
                // Handle confirmation.
            }
            .setNegativeButton("No", null)
            .create()
    }
}
```

Display the dialog:

```kotlin
ConfirmDialogFragment().show(
    supportFragmentManager,
    "confirm_dialog"
)
```

Import the required classes:

```kotlin
import androidx.appcompat.app.AlertDialog
import androidx.fragment.app.DialogFragment
```

# 🗁 Navigation Component and Fragments

The Android Navigation Component provides a structured approach to navigation between Fragments and other destinations.

It commonly uses:

* Navigation Graph.
* NavHost.
* NavController.
* Navigation destinations.
* Actions.
* Navigation arguments.

A navigation graph defines the relationships between destinations.

```mermaid
flowchart TD
    A["HomeFragment"]
    B["ProfileFragment"]
    C["SettingsFragment"]
    D["DetailsFragment"]

    A -->|"Open Profile"| B
    A -->|"Open Details"| D
    B -->|"Open Settings"| C
    C -->|"Back"| B
```

Navigation can be initiated through a `NavController`.

Example:

```kotlin
findNavController().navigate(
    R.id.action_homeFragment_to_profileFragment
)
```

This requires the relevant Navigation Component dependency and an action defined in the navigation graph.

# 🗁 Fragment and Jetpack Compose

Jetpack Compose is a modern alternative to building Android interfaces with XML Views.

A Compose UI can be hosted inside a Fragment using `ComposeView`.

Example:

```kotlin
class HomeFragment : Fragment() {

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {

        return ComposeView(requireContext()).apply {
            setViewCompositionStrategy(
                ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed
            )

            setContent {
                Text("Hello from Compose")
            }
        }
    }
}
```

Import the Compose and lifecycle-related APIs required by the project.

The selected composition disposal strategy ensures that the Compose UI is disposed of with the Fragment's View lifecycle.

For a new Compose-first application, hosting all screens in an Activity and using Compose Navigation is often simpler than introducing Fragments unnecessarily.

# 🗁 Fragment Testing

Fragments can be tested independently using AndroidX Fragment testing APIs.

The Fragment testing library provides `launchFragmentInContainer()` for hosting a Fragment in a test environment.

Example:

```kotlin
@RunWith(AndroidJUnit4::class)
class HomeFragmentTest {

    @Test
    fun fragmentDisplaysWelcomeMessage() {
        launchFragmentInContainer<HomeFragment>()

        onView(withId(R.id.homeTitle))
            .check(matches(withText("Home Fragment")))
    }
}
```

Typical test dependencies include:

```kotlin
dependencies {
    debugImplementation(
        "androidx.fragment:fragment-testing:<version>"
    )

    androidTestImplementation(
        "androidx.test.ext:junit:<version>"
    )

    androidTestImplementation(
        "androidx.test.espresso:espresso-core:<version>"
    )
}
```

Use compatible dependency versions and configure the test environment according to the project.

# 🗁 Common Fragment Problems

# 🗁 Fragment Already Added

**Problem:** Android reports that a Fragment is already added.

**Possible causes:**

* Adding the same Fragment instance more than once.
* Repeating initial setup after state restoration.
* Incorrect transaction management.

**Solutions:**

* Create a new Fragment instance when adding a new destination.
* Check whether the Fragment already exists.
* Restore Fragment state through FragmentManager.
* Avoid unnecessary transactions during Activity recreation.

# 🗁 Null View Binding

**Problem:** Accessing a Fragment's View Binding after its View has been destroyed causes an exception or invalid access.

**Possible causes:**

* Retaining a binding reference after `onDestroyView()`.
* Accessing Views before `onCreateView()`.
* Updating UI after the View lifecycle has ended.

**Solutions:**

* Initialize binding in `onCreateView()`.
* Access Views only while the View exists.
* Clear binding in `onDestroyView()`.
* Use `viewLifecycleOwner` for UI observers.

# 🗁 Fragment Not Displaying

**Problem:** A Fragment does not appear in the Activity.

**Possible causes:**

* Incorrect container ID.
* Fragment transaction not committed.
* Fragment container has zero dimensions.
* Fragment is hidden or detached.
* Incorrect layout configuration.

**Troubleshooting:**

1. Verify the Fragment container.
2. Check the transaction.
3. Inspect Logcat.
4. Confirm the Fragment lifecycle.
5. Verify the XML layout dimensions.

# 🗁 Fragment Best Practices

* Use Fragments for reusable UI sections and navigation destinations where appropriate.
* Prefer `FragmentContainerView` for hosting Fragments.
* Use AndroidX Fragment APIs.
* Keep business logic outside Fragment classes.
* Use ViewModels for UI state.
* Use Fragment Result API for simple result communication.
* Use navigation arguments for destination-specific data.
* Clear View Binding references in `onDestroyView()`.
* Observe UI state with `viewLifecycleOwner`.
* Avoid retaining Activity or View references.
* Avoid unnecessary nested Fragments.
* Handle configuration changes through lifecycle-aware components.
* Test Fragment recreation and navigation behavior.
* Do not mix Compose and Views without a clear architectural reason.

# 🗁 Practical Exercises

**Exercise 1: Create a Fragment**

* Create an Android project.
* Create `HomeFragment`.
* Add an XML layout.
* Display a welcome message.
* Host it inside `MainActivity`.

**Exercise 2: Create Multiple Fragments**

* Create `HomeFragment`.
* Create `ProfileFragment`.
* Create `SettingsFragment`.
* Add buttons for navigation.
* Replace Fragments using Fragment transactions.

**Exercise 3: Implement Back Stack**

* Navigate from Home to Profile.
* Navigate from Profile to Settings.
* Add transactions to the back stack.
* Test Back navigation.

**Exercise 4: Use View Binding**

* Enable View Binding.
* Access TextViews and Buttons through the generated binding.
* Clear the binding reference in `onDestroyView()`.

**Exercise 5: Communicate Between Fragments**

* Create a shared ViewModel.
* Update a value in one Fragment.
* Observe the value in another Fragment.
* Verify that both Fragments receive updates.

**Exercise 6: Use Fragment Result API**

* Create two Fragments.
* Send a result from the first Fragment.
* Receive the result in the second Fragment.
* Display the returned data.

**Exercise 7: Implement Navigation Component**

* Create a navigation graph.
* Add multiple Fragment destinations.
* Define navigation actions.
* Pass arguments between destinations.
* Test navigation and Back behavior.

**Exercise 8: Build a Compose-Based Fragment**

* Create a Fragment.
* Host Compose UI using `ComposeView`.
* Configure the composition disposal strategy.
* Test View recreation.

# 🗁 Official Documentation

* [Fragments Overview](https://developer.android.com/guide/fragments)
* [Fragment Lifecycle](https://developer.android.com/guide/fragments/lifecycle)
* [Fragment Transactions](https://developer.android.com/guide/fragments/transactions)
* [Fragment Manager](https://developer.android.com/guide/fragments/fragmentmanager)
* [Fragment Communication](https://developer.android.com/guide/fragments/communicate)
* [Fragment Result API](https://developer.android.com/guide/fragments/communicate#fragment-result)
* [View Binding](https://developer.android.com/topic/libraries/view-binding)
* [Navigation Component](https://developer.android.com/guide/navigation)
* [Testing Fragments](https://developer.android.com/guide/fragments/test)

# 🗁 Final Notes

Fragments provide a modular way to build and manage Android user interfaces.

Understanding Fragment creation, lifecycle management, View lifecycle, transactions, communication, and navigation is essential when working with the Android Views architecture.

The most important distinction is that a Fragment instance and its View hierarchy have separate lifecycles. Correctly managing this distinction prevents common memory leaks and lifecycle-related bugs.

The next topic is Intents, which explains how Android components communicate and how applications request actions from other components.
