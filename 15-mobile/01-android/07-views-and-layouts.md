# Android Views and Layouts

Android Views and Layouts are fundamental building blocks of the traditional Android user interface system.

A View represents an individual UI element, such as a Button, TextView, EditText, ImageView, or CheckBox.

A ViewGroup is a special type of View that can contain and arrange other Views. Common ViewGroups include LinearLayout, ConstraintLayout, FrameLayout, and RelativeLayout.

Together, Views and Layouts define how an Android application's interface is structured, displayed, and interacted with.

Although Jetpack Compose is the recommended modern approach for many new Android interfaces, the traditional View system remains widely used in existing applications and Android development projects.

# 🗁 What Is an Android View?

A View is the basic building block of an Android user interface.

It occupies a rectangular area on the screen and can:

* Display information.
* Receive user interaction.
* Handle touch events.
* Respond to keyboard input.
* Draw graphics.
* Change its visual appearance.
* Participate in accessibility services.

Examples of common Views include:

| View | Purpose |
|---|---|
| `TextView` | Displays text |
| `EditText` | Accepts text input |
| `Button` | Performs an action |
| `ImageView` | Displays images |
| `CheckBox` | Represents a selectable option |
| `RadioButton` | Represents a mutually exclusive option |
| `Switch` | Represents an on/off setting |
| `ProgressBar` | Displays progress |
| `RecyclerView` | Displays efficiently managed collections |
| `WebView` | Displays web content |

# 🗁 What Is a ViewGroup?

A ViewGroup is a container that can hold other Views or ViewGroups.

It controls how its children are measured, positioned, and displayed.

Examples include:

* LinearLayout.
* FrameLayout.
* ConstraintLayout.
* RelativeLayout.
* ScrollView.
* RecyclerView.

The relationship between Views and ViewGroups forms a hierarchy called the View hierarchy.

```mermaid
flowchart TD
    A["View Hierarchy"]
    B["ViewGroup: LinearLayout"]
    C["TextView"]
    D["Button"]
    E["ViewGroup: FrameLayout"]
    F["ImageView"]
    G["ProgressBar"]

    A --> B
    A --> E
    B --> C
    B --> D
    E --> F
    E --> G
```

# 🗁 Android UI Architecture

An Android application can define its user interface using XML layouts or programmatically using Kotlin.

The Activity or Fragment hosts the View hierarchy.

```mermaid
flowchart TD
    A["Android Activity"]
    B["setContentView()"]
    C["Root ViewGroup"]
    D["Child Views"]
    E["Rendered User Interface"]

    A --> B
    B --> C
    C --> D
    D --> E
```

The Android framework measures and lays out Views before drawing them on the screen.

# 🗁 Create an XML Layout

XML is commonly used to describe Android View hierarchies.

Layout files are stored in:

```text
app/
└── src/
    └── main/
        └── res/
            └── layout/
                └── activity_main.xml
```

Example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="24dp">

    <TextView
        android:id="@+id/titleText"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Welcome to Android"
        android:textSize="24sp" />

    <Button
        android:id="@+id/submitButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Submit" />

</LinearLayout>
```

The XML describes a vertical layout containing a TextView and a Button.

# 🗁 Load an XML Layout

An Activity can load an XML layout using `setContentView()`.

Example:

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_main)
    }
}
```

`R.layout.activity_main` references the generated resource identifier for the XML layout.

# 🗁 View Attributes

XML View attributes configure the appearance, dimensions, behavior, and accessibility of UI elements.

Common attributes include:

| Attribute | Purpose |
|---|---|
| `android:id` | Identifies a View |
| `android:layout_width` | Sets the View width |
| `android:layout_height` | Sets the View height |
| `android:text` | Sets displayed text |
| `android:textSize` | Sets text size |
| `android:textColor` | Sets text color |
| `android:background` | Sets background |
| `android:padding` | Adds internal spacing |
| `android:visibility` | Controls visibility |
| `android:enabled` | Enables or disables interaction |
| `android:clickable` | Controls click handling |
| `android:contentDescription` | Provides accessibility information |

Example:

```xml
<TextView
    android:id="@+id/descriptionText"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="Android UI Development"
    android:textSize="18sp"
    android:textColor="#222222"
    android:padding="16dp" />
```

# 🗁 Layout Dimensions

Android provides three common dimension values for View sizing.

| Value | Description |
|---|---|
| `match_parent` | Uses the available size provided by the parent |
| `wrap_content` | Uses the size required by the content and View |
| Fixed dimension | Uses a specified dimension, such as `200dp` |

Example:

```xml
<TextView
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="Android Development" />
```

Avoid unnecessary fixed dimensions because screen sizes, display densities, and user accessibility settings vary.

# 🗁 Android Dimension Units

Android uses different units for measuring interface dimensions.

| Unit | Purpose |
|---|---|
| `dp` | Density-independent pixels for layout dimensions |
| `sp` | Scaled pixels for text sizing |
| `px` | Physical pixels |
| `pt` | Points |
| `in` | Inches |
| `mm` | Millimeters |

Use `dp` for most layout dimensions and `sp` for text.

Example:

```xml
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Hello Android"
    android:textSize="18sp"
    android:padding="16dp" />
```

Using `sp` allows text sizing to respond to the user's font-size preferences.

# 🗁 Layout Gravity and Gravity

Android provides two related attributes for positioning content.

* `android:gravity` controls how content is positioned inside a View.
* `android:layout_gravity` controls how a View is positioned inside its parent when the parent supports that attribute.

Example:

```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Centered Content" />

</LinearLayout>
```

The `gravity` attribute belongs to the LinearLayout and positions its content within the available space.

# 🗁 LinearLayout

LinearLayout arranges its child Views in a single direction.

It supports:

* Vertical orientation.
* Horizontal orientation.
* Weight-based space distribution.
* Gravity-based positioning.

Example:

```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Username" />

    <EditText
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter username" />

    <Button
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Login" />

</LinearLayout>
```

# 🗁 LinearLayout Orientation

The `android:orientation` attribute controls the arrangement direction.

Vertical:

```xml
android:orientation="vertical"
```

Horizontal:

```xml
android:orientation="horizontal"
```

A vertical LinearLayout places children from top to bottom.

A horizontal LinearLayout places children from start to end.

# 🗁 LinearLayout Weight

The `layout_weight` attribute distributes available space among child Views.

Example:

```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="horizontal">

    <Button
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:text="One" />

    <Button
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_weight="2"
        android:text="Two" />

</LinearLayout>
```

The second Button receives twice the weighted share of the available horizontal space, subject to the layout's measurement rules.

# 🗁 FrameLayout

FrameLayout is a simple container designed to display child Views, commonly stacked on top of each other.

It is useful for:

* Fragment containers.
* Overlays.
* Loading indicators.
* Image overlays.
* Simple layered interfaces.

Example:

```xml
<FrameLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <ImageView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:scaleType="centerCrop"
        android:src="@drawable/background_image" />

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:text="Welcome"
        android:textSize="24sp" />

</FrameLayout>
```

Child Views are drawn in stacking order, with later children generally appearing above earlier children when they overlap.

# 🗁 ConstraintLayout

ConstraintLayout allows developers to position Views relative to other Views or the parent container.

It is particularly useful for complex responsive interfaces.

Advantages include:

* Flexible positioning.
* Reduced nested layout hierarchies.
* Relative positioning.
* Chains.
* Guidelines.
* Barriers.
* Bias-based positioning.

Example:

```xml
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/titleText"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Welcome"
        android:textSize="24sp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintBottom_toBottomOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

The TextView is constrained to the center of its parent.

# 🗁 Constraint Types

ConstraintLayout supports several relationships.

| Constraint | Purpose |
|---|---|
| `layout_constraintTop_toTopOf` | Connects top edges |
| `layout_constraintBottom_toBottomOf` | Connects bottom edges |
| `layout_constraintStart_toStartOf` | Connects start edges |
| `layout_constraintEnd_toEndOf` | Connects end edges |
| `layout_constraintTop_toBottomOf` | Positions below another View |
| `layout_constraintBottom_toTopOf` | Positions above another View |
| `layout_constraintStart_toEndOf` | Positions after another View |
| `layout_constraintEnd_toStartOf` | Positions before another View |

Constraints can reference either the parent container or another View.

# 🗁 Constraint Bias

Bias controls a View's relative position between opposing constraints.

For example:

```xml
app:layout_constraintHorizontal_bias="0.3"
```

A horizontal bias of `0.3` positions the View closer to the start side between its horizontal constraints.

The default bias is generally `0.5`, which centers the View between opposing constraints.

# 🗁 Constraint Chains

A chain connects multiple Views along the same axis.

Common chain styles include:

* Spread.
* Spread inside.
* Packed.

Chains provide a convenient way to distribute multiple Views within a ConstraintLayout.

Example:

```xml
app:layout_constraintHorizontal_chainStyle="spread"
```

The chain style controls how the available space is distributed among its members.

# 🗁 RelativeLayout

RelativeLayout positions child Views in relation to the parent or other Views.

Example:

```xml
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/titleText"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Dashboard"
        android:layout_centerHorizontal="true"
        android:layout_alignParentTop="true" />

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Continue"
        android:layout_below="@id/titleText"
        android:layout_centerHorizontal="true" />

</RelativeLayout>
```

RelativeLayout is still supported, but ConstraintLayout is often more flexible for complex interfaces.

# 🗁 ScrollView

ScrollView allows users to scroll through content that exceeds the available vertical screen space.

It supports a single direct child View, which can itself contain multiple Views.

Example:

```xml
<ScrollView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fillViewport="true">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp">

        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Long content goes here..." />

    </LinearLayout>

</ScrollView>
```

Use `HorizontalScrollView` when horizontal scrolling is required.

# 🗁 TextView

TextView displays text in an Android interface.

Example:

```xml
<TextView
    android:id="@+id/messageText"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Hello Android"
    android:textSize="20sp"
    android:textColor="#222222"
    android:textStyle="bold" />
```

Update text programmatically:

```kotlin
val messageText = findViewById<TextView>(R.id.messageText)

messageText.text = "Welcome to Android Development"
```

# 🗁 EditText

EditText accepts text input from users.

Example:

```xml
<EditText
    android:id="@+id/usernameInput"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:hint="Enter username"
    android:inputType="text"
    android:maxLines="1" />
```

Read its value:

```kotlin
val usernameInput = findViewById<EditText>(R.id.usernameInput)

val username = usernameInput.text.toString()
```

The `inputType` attribute controls the expected input and can influence the displayed keyboard.

Common input types include:

| Input Type | Purpose |
|---|---|
| `text` | General text |
| `textEmailAddress` | Email address |
| `textPassword` | Password |
| `number` | Numeric input |
| `phone` | Telephone number |
| `textMultiLine` | Multiple lines of text |
| `numberDecimal` | Decimal number |

# 🗁 Button

A Button allows users to trigger an action.

Example:

```xml
<Button
    android:id="@+id/submitButton"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Submit" />
```

Handle click events:

```kotlin
val submitButton = findViewById<Button>(R.id.submitButton)

submitButton.setOnClickListener {
    Toast.makeText(
        this,
        "Button clicked",
        Toast.LENGTH_SHORT
    ).show()
}
```

# 🗁 ImageView

ImageView displays images from drawable resources or other supported image sources.

Example:

```xml
<ImageView
    android:id="@+id/profileImage"
    android:layout_width="120dp"
    android:layout_height="120dp"
    android:src="@drawable/profile"
    android:contentDescription="User profile image"
    android:scaleType="centerCrop" />
```

Common scale types include:

| Scale Type | Description |
|---|---|
| `center` | Centers the image without scaling |
| `centerCrop` | Scales and crops to fill the View |
| `centerInside` | Scales down to fit inside the View |
| `fitCenter` | Fits the image inside while preserving aspect ratio |
| `fitXY` | Scales independently to fill both dimensions |

For network images, use an image-loading library such as Coil or Glide rather than performing manual network operations on the main thread.

# 🗁 CheckBox

CheckBox represents an independent selectable option.

Example:

```xml
<CheckBox
    android:id="@+id/termsCheckbox"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Accept terms and conditions" />
```

Read its state:

```kotlin
val termsCheckbox = findViewById<CheckBox>(R.id.termsCheckbox)

val accepted = termsCheckbox.isChecked
```

Multiple CheckBoxes can be selected independently.

# 🗁 RadioButton and RadioGroup

RadioButton represents a selectable option.

RadioGroup manages a set of RadioButtons and normally allows only one option to be selected at a time.

Example:

```xml
<RadioGroup
    android:id="@+id/genderGroup"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:orientation="vertical">

    <RadioButton
        android:id="@+id/optionOne"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Option One" />

    <RadioButton
        android:id="@+id/optionTwo"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Option Two" />

</RadioGroup>
```

Read the selected option:

```kotlin
val genderGroup = findViewById<RadioGroup>(R.id.genderGroup)

val selectedId = genderGroup.checkedRadioButtonId
```

# 🗁 Switch

Switch represents an on/off setting.

Example:

```xml
<Switch
    android:id="@+id/notificationSwitch"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Enable notifications" />
```

Handle state changes:

```kotlin
val notificationSwitch =
    findViewById<Switch>(R.id.notificationSwitch)

notificationSwitch.setOnCheckedChangeListener { _, isChecked ->
    if (isChecked) {
        // Enable the setting.
    } else {
        // Disable the setting.
    }
}
```

For newer Android interfaces, consider the Material Components `MaterialSwitch` where appropriate.

# 🗁 ProgressBar

ProgressBar indicates that an operation is in progress or represents a measurable completion state.

Example:

```xml
<ProgressBar
    android:id="@+id/loadingProgress"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:indeterminate="true" />
```

Control visibility:

```kotlin
val progressBar = findViewById<ProgressBar>(R.id.loadingProgress)

progressBar.visibility = View.VISIBLE
```

Hide it when the operation completes:

```kotlin
progressBar.visibility = View.GONE
```

# 🗁 RecyclerView

RecyclerView efficiently displays large or dynamic collections of data.

It reuses item Views instead of creating a separate View for every data item.

Common RecyclerView components include:

* RecyclerView.
* Adapter.
* ViewHolder.
* LayoutManager.
* ItemDecoration.

Example XML:

```xml
<androidx.recyclerview.widget.RecyclerView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/recyclerView"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

Example setup:

```kotlin
val recyclerView = findViewById<RecyclerView>(R.id.recyclerView)

recyclerView.layoutManager = LinearLayoutManager(this)

recyclerView.adapter = MyAdapter(items)
```

A RecyclerView adapter and ViewHolder must be implemented to display the actual data.

Common layout managers include:

* `LinearLayoutManager`.
* `GridLayoutManager`.
* `StaggeredGridLayoutManager`.

# 🗁 View Events

Views support different event listeners for handling user interaction.

Common event types include:

| Event | Listener |
|---|---|
| Click | `setOnClickListener()` |
| Long click | `setOnLongClickListener()` |
| Touch | `setOnTouchListener()` |
| Focus change | `setOnFocusChangeListener()` |
| Key input | `setOnKeyListener()` |
| Checked state | `setOnCheckedChangeListener()` |
| Text changes | `addTextChangedListener()` |

Example click event:

```kotlin
button.setOnClickListener {
    // Handle click.
}
```

Example text change:

```kotlin
editText.addTextChangedListener {
    val value = it.toString()

    // Respond to text changes.
}
```

# 🗁 View Visibility

Android Views support three primary visibility states.

| State | Description |
|---|---|
| `VISIBLE` | View is visible |
| `INVISIBLE` | View is hidden but retains its layout space |
| `GONE` | View is hidden and does not occupy layout space |

Example:

```kotlin
view.visibility = View.VISIBLE

view.visibility = View.INVISIBLE

view.visibility = View.GONE
```

Use the appropriate state depending on whether the layout should preserve the View's space.

# 🗁 View Padding and Margins

Padding and margins control spacing in Android layouts.

* Padding creates space inside a View, between its content and its boundaries.
* Margins create space outside a View, separating it from neighboring elements.

```mermaid
flowchart TD
    A["Parent Layout"]
    B["View Margin"]
    C["View Boundary"]
    D["View Padding"]
    E["View Content"]

    A --> B
    B --> C
    C --> D
    D --> E
```

Example:

```xml
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:padding="16dp"
    android:layout_margin="12dp"
    android:text="Spacing Example" />
```

# 🗁 View Backgrounds

A View's background can be configured using:

* Color resources.
* Drawable resources.
* Shape drawables.
* State-list drawables.
* Ripple drawables.

Example:

```xml
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:background="@drawable/rounded_background"
    android:padding="16dp"
    android:text="Styled View" />
```

Example shape drawable:

```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android">

    <solid android:color="#3F51B5" />

    <corners android:radius="12dp" />

    <padding
        android:left="12dp"
        android:top="8dp"
        android:right="12dp"
        android:bottom="8dp" />

</shape>
```

Save the drawable as `rounded_background.xml` inside `res/drawable/`.

# 🗁 Styles and Themes

Styles define reusable appearance properties for individual Views.

Themes define application-wide or Activity-wide visual properties.

Example style:

```xml
<style name="CustomButtonStyle">
    <item name="android:textColor">#FFFFFF</item>
    <item name="android:padding">16dp</item>
</style>
```

Apply it:

```xml
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Continue"
    style="@style/CustomButtonStyle" />
```

For modern Android applications, Material Design components and themes provide consistent styling and interaction patterns.

# 🗁 Resource References in Layouts

Android layouts commonly reference resources stored under the `res/` directory.

Examples:

| Resource | Reference |
|---|---|
| String | `@string/app_name` |
| Color | `@color/primary` |
| Drawable | `@drawable/logo` |
| Dimension | `@dimen/screen_padding` |
| Style | `@style/CustomButtonStyle` |
| ID | `@+id/titleText` |

Using resources improves maintainability, localization, and consistency.

# 🗁 View Binding

View Binding provides type-safe access to Views defined in XML layouts.

Enable it in the application module's Gradle file:

```kotlin
android {
    buildFeatures {
        viewBinding = true
    }
}
```

Example:

```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityMainBinding.inflate(layoutInflater)

        setContentView(binding.root)

        binding.titleText.text = "Welcome"
    }
}
```

The generated binding class is based on the XML filename.

For `activity_main.xml`, Android generates `ActivityMainBinding`.

View Binding reduces repetitive `findViewById()` calls and helps prevent invalid View references.

# 🗁 findViewById()

`findViewById()` retrieves a View using its resource ID.

Example:

```kotlin
val titleText = findViewById<TextView>(R.id.titleText)

titleText.text = "Android Development"
```

Although still supported, View Binding is generally more convenient for accessing XML layout Views.

# 🗁 Programmatically Create Views

Views can also be created using Kotlin code.

Example:

```kotlin
val textView = TextView(this).apply {
    text = "Created Programmatically"
    textSize = 20f
}

val layout = LinearLayout(this).apply {
    orientation = LinearLayout.VERTICAL
    addView(textView)
}

setContentView(layout)
```

Programmatic View creation is useful for dynamically generated interfaces and reusable UI components.

However, XML layouts and View Binding are often easier to maintain for conventional screen structures.

# 🗁 View Measurement and Layout

Android uses a three-stage process to render the View hierarchy:

* Measure.
* Layout.
* Draw.

**Measure:** Determines the size required by each View.

**Layout:** Determines the position of each View inside its parent.

**Draw:** Renders the View content onto the screen.

```mermaid
flowchart TD
    A["View Hierarchy"]
    B["Measure Phase"]
    C["Layout Phase"]
    D["Draw Phase"]
    E["Displayed Interface"]

    A --> B
    B --> C
    C --> D
    D --> E
```

Complex or deeply nested layouts can increase measurement and rendering costs.

# 🗁 Layout Performance

Efficient layouts help improve application responsiveness.

Best practices include:

* Avoid unnecessary nested ViewGroups.
* Prefer ConstraintLayout for complex relative positioning where appropriate.
* Use RecyclerView for large collections.
* Avoid repeated expensive layout calculations.
* Avoid blocking the main thread.
* Use appropriate image sizes.
* Avoid unnecessary View invalidation.
* Profile rendering performance when problems occur.

A simpler View hierarchy can reduce layout measurement overhead, but actual performance should be measured rather than assumed.

# 🗁 Responsive Layouts

Android applications must support different screen sizes and device configurations.

Common considerations include:

* Small phones.
* Large phones.
* Tablets.
* Foldable devices.
* Landscape orientation.
* Multi-window environments.
* Different display densities.
* Different font scales.

Android provides resource qualifiers and responsive layout techniques to support these variations.

Example resource directories:

```text
res/
├── layout/
│   └── activity_main.xml
├── layout-land/
│   └── activity_main.xml
├── layout-sw600dp/
│   └── activity_main.xml
└── values/
    └── dimens.xml
```

The Android resource system selects the most appropriate resource configuration for the current device.

Avoid assuming that every Android device has the same width or orientation.

# 🗁 Accessibility

Accessible interfaces allow users with different abilities to use an application effectively.

Important practices include:

* Provide meaningful content descriptions for informative images.
* Use accessible text sizes.
* Maintain sufficient color contrast.
* Provide clear labels for input fields.
* Ensure interactive controls have appropriate touch targets.
* Do not communicate information through color alone.
* Support screen readers.
* Preserve logical focus order.

Example:

```xml
<ImageView
    android:layout_width="120dp"
    android:layout_height="120dp"
    android:src="@drawable/profile"
    android:contentDescription="Profile photograph" />
```

Decorative images that do not convey meaningful information can use an empty content description when appropriate.

# 🗁 Material Design Components

Material Design provides reusable Android UI components and design guidelines.

Examples include:

* MaterialButton.
* TextInputLayout.
* TextInputEditText.
* MaterialCardView.
* MaterialToolbar.
* MaterialSwitch.
* FloatingActionButton.
* NavigationBarView.
* BottomNavigationView.

Material components help maintain a consistent appearance and interaction model.

Example MaterialButton:

```xml
<com.google.android.material.button.MaterialButton
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Continue" />
```

Add the Material Components dependency when required:

```kotlin
dependencies {
    implementation("com.google.android.material:material:<version>")
}
```

Use a compatible stable library version and an appropriate Material theme.

# 🗁 Android Views vs Jetpack Compose

Android supports both the traditional View system and Jetpack Compose.

| Feature | Android Views | Jetpack Compose |
|---|---|---|
| UI definition | XML or Kotlin | Kotlin |
| UI model | Imperative | Declarative |
| Layout | ViewGroups | Composable layouts |
| State updates | View updates and observers | State-driven recomposition |
| Reusability | Custom Views and layouts | Composable functions |
| Navigation | Activities, Fragments, Navigation | Navigation Compose |
| Main use | Existing and new View-based interfaces | Modern declarative interfaces |

Both systems can coexist in the same application.

Choose the architecture based on project requirements, existing code, team experience, and long-term maintenance considerations.

# 🗁 Common UI Problems

# 🗁 View Not Displaying

**Problem:** A View does not appear on the screen.

Possible causes:

* Incorrect layout dimensions.
* View visibility set to `GONE` or `INVISIBLE`.
* Incorrect parent layout constraints.
* View positioned outside the visible area.
* Incorrect resource reference.

Troubleshooting:

1. Inspect the XML layout.
2. Check View dimensions.
3. Verify visibility.
4. Inspect parent constraints.
5. Use Android Studio Layout Inspector.

# 🗁 Application Crashes When Accessing a View

**Problem:** The application crashes while accessing a View.

Possible causes:

* Incorrect resource ID.
* View not included in the current layout.
* Access before layout initialization.
* Null View reference.

Solutions:

* Verify the View ID.
* Confirm the correct layout is loaded.
* Use View Binding.
* Access Fragment Views only during their View lifecycle.

# 🗁 Text Is Too Small or Too Large

**Problem:** Text appears incorrectly sized on different devices.

Possible causes:

* Using `px` instead of `sp`.
* Fixed layout dimensions.
* Incorrect font configuration.
* Unsupported assumptions about screen density.

Solutions:

* Use `sp` for text.
* Use `dp` for layout dimensions.
* Support user font scaling.
* Test on different device configurations.

# 🗁 Layout Overlapping

**Problem:** Views overlap unexpectedly.

Possible causes:

* Incorrect constraints.
* Improper layout gravity.
* Incorrect child order in FrameLayout.
* Fixed dimensions.
* Incorrect nested layout structure.

Solutions:

* Inspect layout constraints.
* Use Layout Inspector.
* Test different screen sizes.
* Prefer responsive layout structures.

# 🗁 UI Freezes

**Problem:** The interface becomes unresponsive.

Possible causes:

* Network operations on the main thread.
* Large database queries.
* Expensive calculations.
* Excessive layout work.
* Heavy image processing.

Solutions:

* Move long-running work off the main thread.
* Use appropriate asynchronous APIs.
* Optimize data loading.
* Profile rendering performance.
* Avoid unnecessary View updates.

# 🗁 Android Views Best Practices

* Use appropriate ViewGroups.
* Prefer View Binding for XML-based interfaces.
* Use `dp` for layout dimensions and `sp` for text.
* Use resource files for reusable values.
* Keep layouts simple and maintainable.
* Use RecyclerView for large collections.
* Use ConstraintLayout where it simplifies complex positioning.
* Follow accessibility guidelines.
* Support different screen sizes.
* Avoid blocking the main thread.
* Use Material Design components when appropriate.
* Test layouts on different Android devices.
* Use Layout Inspector and Profiler to investigate UI issues.

# 🗁 Practical Exercises

**Exercise 1: Build a Basic Layout**

* Create an Android project.
* Add a LinearLayout.
* Add a TextView.
* Add an EditText.
* Add a Button.
* Display the entered text when the button is clicked.

**Exercise 2: Practice Layout Types**

* Create a vertical LinearLayout.
* Create a horizontal LinearLayout.
* Build a FrameLayout with overlapping Views.
* Create a ConstraintLayout screen.
* Compare their positioning behavior.

**Exercise 3: Create a Login Screen**

* Add username and password fields.
* Add a login button.
* Add a remember-me CheckBox.
* Add input validation.
* Display appropriate feedback.

**Exercise 4: Work with Images**

* Add an ImageView.
* Load an image from drawable resources.
* Experiment with different scale types.
* Add an appropriate content description.

**Exercise 5: Build a Settings Screen**

* Add multiple Switch controls.
* Add CheckBoxes where appropriate.
* Add a RadioGroup.
* Handle user interactions.
* Display selected settings.

**Exercise 6: Create a RecyclerView**

* Create a data class.
* Create a RecyclerView adapter.
* Implement a ViewHolder.
* Display a list of items.
* Add click handling.

**Exercise 7: Use View Binding**

* Enable View Binding.
* Replace `findViewById()` with generated binding properties.
* Update the UI through binding.
* Test the Activity after configuration changes.

**Exercise 8: Build a Responsive Dashboard**

* Create a dashboard using ConstraintLayout.
* Support portrait and landscape orientations.
* Add appropriate layout resource variants.
* Test on phone and tablet configurations.
* Inspect the result using Layout Inspector.

# 🗁 Official Documentation

* [Android Views Overview](https://developer.android.com/develop/ui/views)
* [Layouts](https://developer.android.com/develop/ui/views/layout/declaring-layout)
* [LinearLayout](https://developer.android.com/develop/ui/views/layout/linear)
* [ConstraintLayout](https://developer.android.com/develop/ui/views/layout/constraint-layout)
* [FrameLayout](https://developer.android.com/reference/android/widget/FrameLayout)
* [TextView](https://developer.android.com/reference/android/widget/TextView)
* [EditText](https://developer.android.com/reference/android/widget/EditText)
* [RecyclerView](https://developer.android.com/develop/ui/views/layout/recyclerview)
* [View Binding](https://developer.android.com/topic/libraries/view-binding)
* [Accessibility](https://developer.android.com/guide/topics/ui/accessibility)
* [Material Components](https://m3.material.io/develop/android)
* [Layout Inspector](https://developer.android.com/studio/debug/layout-inspector)

# 🗁 Final Notes

Android Views and Layouts provide the foundation for building traditional Android user interfaces.

Understanding View hierarchies, layout containers, UI widgets, event handling, dimensions, View Binding, accessibility, and rendering performance is essential when developing View-based Android applications.

Even when working with Jetpack Compose, understanding the traditional View system is valuable because many Android libraries, legacy applications, and platform integrations still use Views.

The next topic is Resources, which explains how Android manages strings, colors, dimensions, drawables, styles, themes, and other application resources.
