# Android Resources

Android resources are external files and values used by an application to define its user interface, content, configuration, and appearance.

Resources allow developers to separate application content from source code, making applications easier to maintain, localize, customize, and support across different devices.

Common Android resources include:

* Strings.
* Colors.
* Dimensions.
* Drawables.
* Images.
* Layouts.
* Styles.
* Themes.
* Menus.
* Animations.
* Fonts.
* XML configurations.

Android stores application resources inside the `res/` directory. The Android build system processes these resources and generates identifiers that application code can reference through the `R` class.

# 🗁 What Are Android Resources?

Android resources are application assets that are managed separately from Kotlin or Java source code.

For example, instead of writing a button label directly in Kotlin:

```kotlin
button.text = "Welcome"
```

You can define the text in a string resource:

```xml
<string name="welcome_message">Welcome</string>
```

Then reference it:

```kotlin
button.text = getString(R.string.welcome_message)
```

This separation improves maintainability and makes localization easier.

# 🗁 Android Resource Directory Structure

Resources are stored inside the application's `res/` directory.

Typical structure:

```text
app/
└── src/
    └── main/
        ├── java/
        │   └── com/example/myapp/
        ├── kotlin/
        │   └── com/example/myapp/
        ├── res/
        │   ├── drawable/
        │   ├── drawable-hdpi/
        │   ├── drawable-mdpi/
        │   ├── drawable-xhdpi/
        │   ├── layout/
        │   ├── mipmap-hdpi/
        │   ├── mipmap-mdpi/
        │   ├── mipmap-xhdpi/
        │   ├── values/
        │   ├── values-bn/
        │   ├── values-night/
        │   ├── menu/
        │   ├── anim/
        │   ├── animator/
        │   ├── font/
        │   ├── color/
        │   ├── xml/
        │   └── raw/
        └── AndroidManifest.xml
```

Each resource directory has a specific purpose.

# 🗁 Common Resource Directories

| Directory | Purpose |
|---|---|
| `drawable/` | Images and drawable XML files |
| `mipmap/` | Application launcher icons |
| `layout/` | XML user interface layouts |
| `values/` | Strings, colors, dimensions, styles, and other values |
| `menu/` | Menu definitions |
| `anim/` | View animation resources |
| `animator/` | Property animation resources |
| `font/` | Font files and font-family definitions |
| `color/` | Color state-list resources |
| `xml/` | General XML configuration files |
| `raw/` | Arbitrary files accessed as raw resources |

# 🗁 Resource Naming Rules

Android resource names follow specific naming conventions.

Common rules:

* Use lowercase letters.
* Use numbers where appropriate.
* Use underscores to separate words.
* Avoid spaces.
* Avoid special characters.
* Use meaningful names.
* Use valid resource directory names.

Examples:

```text
app_logo.png
primary_color.xml
activity_main.xml
welcome_message
screen_padding
```

Invalid examples:

```text
AppLogo.png
Primary-Color.xml
Activity Main.xml
```

# 🗁 Resource Identifiers and the R Class

Android generates an `R` class containing identifiers for application resources.

Example:

```kotlin
R.string.app_name
R.color.primary
R.drawable.app_logo
R.layout.activity_main
R.id.submit_button
R.dimen.screen_padding
```

The `R` class allows Kotlin and Java code to reference resources safely through generated identifiers.

You generally should not modify the generated `R` class manually.

# 🗁 String Resources

String resources store text separately from application source code.

They are defined in:

```text
res/values/strings.xml
```

Example:

```xml
<resources>
    <string name="app_name">My Application</string>
    <string name="welcome_message">Welcome to Android</string>
    <string name="login">Login</string>
    <string name="logout">Logout</string>
</resources>
```

Access a string in Kotlin:

```kotlin
val message = getString(R.string.welcome_message)
```

Reference a string in XML:

```xml
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/welcome_message" />
```

Using string resources is preferable to hardcoding user-visible text.

# 🗁 String Placeholders

String resources support formatted values.

Example:

```xml
<resources>
    <string name="welcome_user">Welcome, %1$s</string>
    <string name="user_age">Age: %1$d</string>
</resources>
```

Use them in Kotlin:

```kotlin
val welcome = getString(
    R.string.welcome_user,
    "Alex"
)

val age = getString(
    R.string.user_age,
    25
)
```

Result:

```text
Welcome, Alex
Age: 25
```

Common format specifiers:

| Specifier | Meaning |
|---|---|
| `%s` | String |
| `%d` | Integer |
| `%f` | Floating-point number |
| `%1$s` | First string argument |
| `%2$d` | Second integer argument |

Positional arguments are useful when translating strings into languages that require a different word order.

# 🗁 Plurals Resources

Plural resources support different text forms depending on quantity.

Define them in `strings.xml`:

```xml
<resources>
    <plurals name="notification_count">
        <item quantity="one">%d notification</item>
        <item quantity="other">%d notifications</item>
    </plurals>
</resources>
```

Access them in Kotlin:

```kotlin
val count = 5

val message = resources.getQuantityString(
    R.plurals.notification_count,
    count,
    count
)
```

Android selects the appropriate plural category according to the current locale.

Plural categories can vary by language, so do not assume every language uses only singular and plural forms.

# 🗁 String Arrays

String arrays store collections of related text values.

Example:

```xml
<resources>
    <string-array name="programming_languages">
        <item>Kotlin</item>
        <item>Java</item>
        <item>Python</item>
        <item>JavaScript</item>
    </string-array>
</resources>
```

Access them:

```kotlin
val languages = resources.getStringArray(
    R.array.programming_languages
)
```

String arrays are useful for dropdowns, selection lists, and simple predefined collections.

# 🗁 Color Resources

Color resources define reusable colors.

They are commonly stored in:

```text
res/values/colors.xml
```

Example:

```xml
<resources>
    <color name="primary">#6750A4</color>
    <color name="secondary">#625B71</color>
    <color name="background">#FFFFFF</color>
    <color name="text_primary">#1C1B1F</color>
    <color name="error">#B3261E</color>
</resources>
```

Reference a color in XML:

```xml
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Android"
    android:textColor="@color/primary" />
```

Access a color in Kotlin:

```kotlin
val color = ContextCompat.getColor(
    this,
    R.color.primary
)
```

Using color resources makes application styling easier to update consistently.

# 🗁 Color Formats

Android supports common color representations.

| Format | Description |
|---|---|
| `#RGB` | RGB with three hexadecimal digits |
| `#ARGB` | Alpha, red, green, and blue |
| `#RRGGBB` | RGB with six hexadecimal digits |
| `#AARRGGBB` | Alpha, red, green, and blue with eight hexadecimal digits |

Example:

```xml
<color name="blue">#0000FF</color>
<color name="red">#FFFF0000</color>
<color name="transparent_black">#80000000</color>
```

In the eight-digit format, the first two hexadecimal digits represent alpha transparency.

# 🗁 Color State Lists

A color state list allows a View's color to change according to its state.

Create:

```text
res/color/button_text_color.xml
```

Example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">

    <item
        android:state_enabled="false"
        android:color="#999999" />

    <item
        android:state_pressed="true"
        android:color="#FFFFFF" />

    <item android:color="#6750A4" />

</selector>
```

Reference it:

```xml
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Submit"
    android:textColor="@color/button_text_color" />
```

Android selects the first matching state item.

# 🗁 Dimension Resources

Dimension resources store reusable layout measurements.

They are defined in:

```text
res/values/dimens.xml
```

Example:

```xml
<resources>
    <dimen name="screen_padding">16dp</dimen>
    <dimen name="card_corner_radius">12dp</dimen>
    <dimen name="title_text_size">24sp</dimen>
    <dimen name="button_height">48dp</dimen>
</resources>
```

Reference them in XML:

```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="@dimen/screen_padding">

</LinearLayout>
```

Access them in Kotlin:

```kotlin
val padding = resources.getDimension(
    R.dimen.screen_padding
)
```

`getDimension()` returns a pixel value converted from the resource's specified unit.

# 🗁 Drawable Resources

Drawable resources represent visual content that can be displayed in an Android interface.

They include:

* PNG images.
* JPEG images.
* WebP images.
* Vector drawables.
* Shape drawables.
* Layer-list drawables.
* State-list drawables.
* Ripple drawables.

Common directory:

```text
res/drawable/
```

Example:

```xml
<ImageView
    android:layout_width="120dp"
    android:layout_height="120dp"
    android:src="@drawable/app_logo"
    android:contentDescription="@string/app_logo_description" />
```

# 🗁 Raster Images

Raster images consist of pixels.

Common formats include:

* PNG.
* JPEG.
* WebP.

Example directory:

```text
res/drawable/
├── logo.png
├── background.jpg
└── profile.webp
```

Raster images are appropriate for photographs, detailed artwork, and other pixel-based graphics.

Choose image dimensions and compression carefully to avoid unnecessary memory consumption.

# 🗁 Density-Specific Drawables

Android devices have different screen densities.

Density-specific resource directories allow applications to provide appropriately scaled image assets.

| Directory | Density |
|---|---|
| `drawable-mdpi/` | Medium density |
| `drawable-hdpi/` | High density |
| `drawable-xhdpi/` | Extra-high density |
| `drawable-xxhdpi/` | Extra-extra-high density |
| `drawable-xxxhdpi/` | Extra-extra-extra-high density |

Approximate density scale factors:

| Density | Scale |
|---|---:|
| mdpi | 1x |
| hdpi | 1.5x |
| xhdpi | 2x |
| xxhdpi | 3x |
| xxxhdpi | 4x |

For example, an image designed at 48 pixels for mdpi should be approximately 96 pixels for xhdpi.

Android selects an appropriate density-specific resource when resolving drawable references.

# 🗁 Vector Drawables

Vector drawables represent graphics using XML-based vector paths.

They are useful for:

* Icons.
* Simple illustrations.
* Scalable UI graphics.
* Interface symbols.

Example:

```xml
<vector
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="24dp"
    android:height="24dp"
    android:viewportWidth="24"
    android:viewportHeight="24">

    <path
        android:fillColor="#000000"
        android:pathData="M12,2L2,22h20L12,2z" />

</vector>
```

Save the file inside:

```text
res/drawable/ic_triangle.xml
```

Reference it:

```xml
<ImageView
    android:layout_width="24dp"
    android:layout_height="24dp"
    android:src="@drawable/ic_triangle"
    android:contentDescription="@string/triangle_icon_description" />
```

Vector drawables can scale without the pixelation associated with raster images, although complex vectors may have rendering costs.

# 🗁 Shape Drawables

Shape drawables define basic shapes using XML.

Supported shapes include:

* Rectangle.
* Oval.
* Line.
* Ring.

Example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="rectangle">

    <solid android:color="#6750A4" />

    <corners android:radius="12dp" />

    <stroke
        android:width="2dp"
        android:color="#4F378B" />

    <padding
        android:left="12dp"
        android:top="8dp"
        android:right="12dp"
        android:bottom="8dp" />

</shape>
```

Save it as:

```text
res/drawable/rounded_card.xml
```

Apply it:

```xml
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:background="@drawable/rounded_card"
    android:text="Rounded Card"
    android:padding="16dp" />
```

# 🗁 Layer List Drawables

A layer-list drawable combines multiple drawable resources into a single drawable.

Example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<layer-list xmlns:android="http://schemas.android.com/apk/res/android">

    <item>
        <shape android:shape="rectangle">
            <solid android:color="#CCCCCC" />
            <corners android:radius="12dp" />
        </shape>
    </item>

    <item
        android:left="2dp"
        android:top="2dp"
        android:right="2dp"
        android:bottom="2dp">

        <shape android:shape="rectangle">
            <solid android:color="#FFFFFF" />
            <corners android:radius="10dp" />
        </shape>

    </item>

</layer-list>
```

Layer lists are useful for composing backgrounds and simple visual effects.

# 🗁 Ripple Drawables

Ripple drawables provide visual feedback when users interact with a View.

Example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<ripple xmlns:android="http://schemas.android.com/apk/res/android"
    android:color="#6650A4">

    <item>
        <shape android:shape="rectangle">
            <solid android:color="#6750A4" />
            <corners android:radius="12dp" />
        </shape>
    </item>

</ripple>
```

Save it as:

```text
res/drawable/button_ripple.xml
```

Use it as a View background.

Ripple effects provide touch feedback and help communicate interactive behavior.

# 🗁 Mipmap Resources

Mipmap resources are commonly used for application launcher icons.

Example:

```text
res/
├── mipmap-mdpi/
│   └── ic_launcher.png
├── mipmap-hdpi/
│   └── ic_launcher.png
├── mipmap-xhdpi/
│   └── ic_launcher.png
├── mipmap-xxhdpi/
│   └── ic_launcher.png
└── mipmap-xxxhdpi/
    └── ic_launcher.png
```

Reference a launcher icon in the manifest:

```xml
<application
    android:icon="@mipmap/ic_launcher"
    android:roundIcon="@mipmap/ic_launcher_round"
    android:label="@string/app_name">

</application>
```

Android Studio provides Image Asset Studio to generate launcher icon resources.

# 🗁 Layout Resources

Layout resources define the structure of Android user interfaces.

They are stored in:

```text
res/layout/
```

Example:

```text
res/layout/
├── activity_main.xml
├── activity_login.xml
├── activity_dashboard.xml
└── item_user.xml
```

Load a layout in an Activity:

```kotlin
setContentView(R.layout.activity_main)
```

Inflate a layout inside a Fragment or adapter:

```kotlin
val view = LayoutInflater.from(context)
    .inflate(R.layout.item_user, parent, false)
```

Layout resources can also be qualified for different configurations.

# 🗁 Menu Resources

Menu resources define application menus using XML.

They are stored in:

```text
res/menu/
```

Example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">

    <item
        android:id="@+id/action_settings"
        android:title="@string/settings" />

    <item
        android:id="@+id/action_logout"
        android:title="@string/logout" />

</menu>
```

Inflate a menu in an Activity:

```kotlin
override fun onCreateOptionsMenu(menu: Menu): Boolean {
    menuInflater.inflate(R.menu.main_menu, menu)
    return true
}
```

Handle selection:

```kotlin
override fun onOptionsItemSelected(item: MenuItem): Boolean {
    return when (item.itemId) {
        R.id.action_settings -> {
            // Open settings.
            true
        }

        R.id.action_logout -> {
            // Perform logout.
            true
        }

        else -> super.onOptionsItemSelected(item)
    }
}
```

# 🗁 Animation Resources

Android supports multiple animation mechanisms.

Traditional View animations are commonly stored in:

```text
res/anim/
```

Example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<alpha xmlns:android="http://schemas.android.com/apk/res/android"
    android:duration="500"
    android:fromAlpha="0.0"
    android:toAlpha="1.0" />
```

Load and apply the animation:

```kotlin
val animation = AnimationUtils.loadAnimation(
    this,
    R.anim.fade_in
)

view.startAnimation(animation)
```

View animations primarily affect visual transformations and do not necessarily change the underlying View properties.

# 🗁 Property Animator Resources

Property animations modify actual object properties.

They are stored in:

```text
res/animator/
```

Example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<objectAnimator
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:duration="500"
    android:propertyName="alpha"
    android:valueFrom="0.0"
    android:valueTo="1.0"
    android:valueType="floatType" />
```

Load and start:

```kotlin
val animator = AnimatorInflater.loadAnimator(
    this,
    R.animator.fade_in
)

animator.setTarget(view)
animator.start()
```

Property animations are suitable for changing properties such as alpha, translation, rotation, and scale.

# 🗁 Font Resources

Custom font files can be stored in:

```text
res/font/
```

Example:

```text
res/font/
├── roboto_regular.ttf
├── roboto_bold.ttf
└── custom_font.xml
```

Apply a font in XML:

```xml
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/welcome_message"
    android:fontFamily="@font/roboto_regular" />
```

Load a font in Kotlin:

```kotlin
val typeface = ResourcesCompat.getFont(
    this,
    R.font.roboto_regular
)

textView.typeface = typeface
```

Font resources can also define downloadable or bundled font families.

# 🗁 Raw Resources

The `raw/` directory stores arbitrary files that need to be accessed as raw resources.

Examples include:

* JSON files.
* Text files.
* Audio files.
* Video files.
* Predefined datasets.

Example:

```text
res/raw/
├── countries.json
├── sample_data.txt
└── notification_sound.mp3
```

Read a raw resource:

```kotlin
val inputStream = resources.openRawResource(
    R.raw.sample_data
)

val content = inputStream.bufferedReader().use {
    it.readText()
}
```

The `raw/` directory is suitable when a file should remain accessible as a raw resource rather than being processed as another resource type.

# 🗁 XML Resources

The `xml/` directory stores general XML configuration files.

Examples include:

* Backup configuration.
* Network security configuration.
* File provider paths.
* Preferences.
* Other application-specific XML definitions.

Example structure:

```text
res/xml/
├── backup_rules.xml
├── data_extraction_rules.xml
├── network_security_config.xml
└── file_paths.xml
```

Reference an XML resource:

```kotlin
val resourceId = R.xml.backup_rules
```

The actual interpretation depends on the configuration file and the Android API using it.

# 🗁 Styles

Styles define reusable visual properties for Views.

They are usually declared inside a values resource file.

Example:

```xml
<resources>

    <style name="TitleTextStyle">
        <item name="android:textSize">24sp</item>
        <item name="android:textStyle">bold</item>
        <item name="android:textColor">@color/primary</item>
    </style>

</resources>
```

Apply the style:

```xml
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/welcome_message"
    style="@style/TitleTextStyle" />
```

Styles reduce duplicated XML attributes across layouts.

# 🗁 Themes

Themes define the visual appearance and behavior of an entire application or Activity.

They can control:

* Primary and secondary colors.
* Window backgrounds.
* Typography.
* System bar appearance.
* Default widget styling.
* Material component appearance.

Example:

```xml
<resources>

    <style name="Theme.MyApp"
        parent="Theme.Material3.DayNight.NoActionBar">

        <item name="colorPrimary">@color/primary</item>
        <item name="colorSecondary">@color/secondary</item>

    </style>

</resources>
```

Apply a theme in the manifest:

```xml
<application
    android:theme="@style/Theme.MyApp">

</application>
```

The parent theme must be available through the project's dependencies and compatible with the selected Material library.

# 🗁 Night Mode Resources

Android supports resource qualifiers for dark-mode configurations.

Example:

```text
res/
├── values/
│   └── colors.xml
└── values-night/
    └── colors.xml
```

Default colors:

```xml
<resources>
    <color name="background">#FFFFFF</color>
    <color name="text_primary">#222222</color>
</resources>
```

Night-mode colors:

```xml
<resources>
    <color name="background">#121212</color>
    <color name="text_primary">#FFFFFF</color>
</resources>
```

Reference the same resource in layouts:

```xml
android:background="@color/background"
```

Android automatically selects the appropriate resource when the device is using the corresponding night-mode configuration.

# 🗁 Resource Qualifiers

Resource qualifiers allow Android to select resources according to device configuration.

Common qualifiers include:

| Qualifier | Purpose |
|---|---|
| `en` | English language |
| `bn` | Bengali language |
| `land` | Landscape orientation |
| `port` | Portrait orientation |
| `night` | Night-mode configuration |
| `sw600dp` | Smallest width of at least 600dp |
| `hdpi` | High-density display |
| `xhdpi` | Extra-high-density display |
| `v24` | API level 24 or higher |

Examples:

```text
res/
├── values/
├── values-bn/
├── values-night/
├── layout/
├── layout-land/
├── layout-sw600dp/
├── drawable/
├── drawable-hdpi/
└── drawable-xhdpi/
```

Android chooses the best matching resource based on the current configuration and resource selection rules.

# 🗁 Resource Selection

The Android resource system evaluates available resource configurations and selects the most appropriate matching resource.

For example, consider localized string resources:

```text
res/
├── values/
│   └── strings.xml
├── values-bn/
│   └── strings.xml
└── values-fr/
    └── strings.xml
```

When the application runs in Bengali, Android can use the Bengali resource directory.

If a matching resource is unavailable, Android falls back to another suitable resource, normally the default configuration.

Always provide a complete default resource set so that the application can operate when specialized resources are unavailable.

# 🗁 Localization

Localization allows an application to support different languages and regional conventions.

Default English resources:

```xml
<resources>
    <string name="app_name">My Application</string>
    <string name="welcome_message">Welcome</string>
    <string name="login">Login</string>
</resources>
```

Bengali resources in `res/values-bn/strings.xml`:

```xml
<resources>
    <string name="app_name">আমার অ্যাপ্লিকেশন</string>
    <string name="welcome_message">স্বাগতম</string>
    <string name="login">লগইন</string>
</resources>
```

The application references the same resource identifiers:

```kotlin
val welcome = getString(R.string.welcome_message)
```

Android selects the appropriate localized string resources according to the user's language configuration.

Avoid hardcoding language-specific text in Kotlin or Java source files.

# 🗁 Locale Configuration

Android provides locale-related resource qualifiers and APIs.

Applications should generally respect the system language preferences.

For applications that allow users to select an independent application language, Android provides per-app language support.

Useful resources:

* Locale-aware resource directories.
* AndroidX AppCompat locale support.
* Per-app language preferences.
* Locale-aware formatting.

For localized numbers, dates, and currencies, use locale-aware formatting APIs instead of manually constructing strings.

# 🗁 Resource Access in Kotlin

Resources can be accessed through a Context or Resources instance.

Examples:

```kotlin
val appName = getString(R.string.app_name)

val color = ContextCompat.getColor(
    this,
    R.color.primary
)

val dimension = resources.getDimension(
    R.dimen.screen_padding
)

val languages = resources.getStringArray(
    R.array.programming_languages
)
```

Inside an Activity, `this` can provide the required Context.

Inside a Fragment, use an appropriate Context or the Fragment's resource access methods.

# 🗁 Resource Access in XML

Resources can be referenced directly from XML.

Examples:

```xml
android:text="@string/app_name"

android:textColor="@color/primary"

android:padding="@dimen/screen_padding"

android:background="@drawable/rounded_card"

android:src="@drawable/app_logo"
```

This makes XML layouts easier to maintain and supports resource configuration changes.

# 🗁 Resource Aliases

A resource can reference another resource.

Example:

```xml
<resources>
    <color name="brand_primary">#6750A4</color>
    <color name="button_primary">@color/brand_primary</color>
</resources>
```

Resource aliases are useful for maintaining consistent references and simplifying future changes.

# 🗁 Resource Merging

Android's build system combines resources from different sources during the build process.

Resources may come from:

* Application source sets.
* Build variants.
* Product flavors.
* Android libraries.
* Dependency packages.

Resource merging allows an application to customize resources supplied by libraries or other source sets, subject to resource priority and merge rules.

If multiple resources have the same name and configuration, the build system applies its documented priority rules.

# 🗁 Resource Shrinking

Android can remove unused resources during optimized release builds.

Enable resource shrinking together with code shrinking in the application module's Gradle configuration:

```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
        }
    }
}
```

Resource shrinking reduces the size of the final application package.

Resources referenced dynamically may require explicit preservation rules because static analysis may not detect every reference.

Test release builds carefully after enabling shrinking.

# 🗁 Android Asset Packaging Tool

AAPT2 is Android's resource packaging tool.

It processes and compiles Android resources during the application build.

Its responsibilities include:

* Compiling resource files.
* Validating resource definitions.
* Processing XML resources.
* Linking compiled resources.
* Generating resource identifiers.
* Packaging resources into application outputs.

Gradle invokes the Android build tools as part of the build process.

Developers normally interact with this system through Android Gradle Plugin tasks rather than invoking AAPT2 manually.

# 🗁 Assets vs Resources

Android provides both `res/` and `assets/` directories.

They serve different purposes.

| Feature | `res/` | `assets/` |
|---|---|---|
| Resource identifiers | Generated through `R` | No generated `R` identifier for individual files |
| Resource qualifiers | Supported | Not automatically supported |
| Resource selection | Managed by Android | Managed by application code |
| Typical content | Layouts, strings, drawables | Bundled files and structured assets |
| Access | Resource APIs | AssetManager |

Example assets directory:

```text
app/src/main/assets/
├── configuration.json
├── documentation/
│   └── guide.html
└── fonts/
    └── custom-font.ttf
```

Read an asset:

```kotlin
val content = assets.open("configuration.json")
    .bufferedReader()
    .use {
        it.readText()
    }
```

Use `assets/` when files need to be accessed by their paths or preserved in a structure that does not fit the Android resource system.

# 🗁 Common Resource Errors

**Problem: Resource Not Found**

Possible causes:

* Incorrect resource name.
* Incorrect resource directory.
* Invalid XML.
* Resource not included in the current build variant.

Solutions:

* Verify the resource filename.
* Check XML syntax.
* Confirm the correct resource directory.
* Rebuild the project.

**Problem: R Class Cannot Be Resolved**

Possible causes:

* Resource compilation failure.
* Invalid resource definitions.
* Incorrect package imports.
* Build configuration problems.

Solutions:

* Inspect the first resource compilation error.
* Remove incorrect imports of another package's `R` class.
* Sync Gradle.
* Rebuild the project.

**Problem: Wrong Language Displayed**

Possible causes:

* Missing localized resources.
* Incorrect locale qualifier.
* Missing default resources.
* Device language configuration.

Solutions:

* Verify directory names.
* Confirm string resource identifiers.
* Test the application with different device languages.
* Maintain complete default resources.

**Problem: Incorrect Image Quality**

Possible causes:

* Incorrect image dimensions.
* Missing density-specific assets.
* Poor image compression.
* Incorrect drawable selection.

Solutions:

* Use appropriate image dimensions.
* Provide density-specific assets when needed.
* Prefer vector drawables for suitable graphics.
* Use optimized image formats.

**Problem: Resource Merge Conflict**

Possible causes:

* Duplicate resource names.
* Conflicting library resources.
* Incorrect source-set configuration.
* Variant-specific resource collisions.

Solutions:

* Inspect the Gradle resource merge output.
* Review source-set priorities.
* Rename application-owned resources when necessary.
* Use supported resource override mechanisms.

# 🗁 Android Resource Best Practices

* Keep user-visible text inside string resources.
* Use color resources instead of hardcoded colors.
* Store reusable dimensions in `dimens.xml`.
* Use drawable resources for visual assets.
* Use vector drawables for suitable scalable graphics.
* Store launcher icons in `mipmap/`.
* Use density-specific images where appropriate.
* Organize styles and themes consistently.
* Provide localized resources for supported languages.
* Maintain complete default resource definitions.
* Use resource qualifiers carefully.
* Avoid unnecessary duplicate resources.
* Enable resource shrinking for suitable release builds.
* Test different locales, orientations, densities, and night-mode configurations.
* Use meaningful resource names.

# 🗁 Practical Exercises

**Exercise 1: Create String Resources**

* Create `strings.xml`.
* Define application name, welcome text, and button labels.
* Reference them from an XML layout.
* Access them from Kotlin.

**Exercise 2: Create Color Resources**

* Define primary, secondary, background, and text colors.
* Reference the colors from different Views.
* Change the colors in one place.
* Verify that the interface updates consistently.

**Exercise 3: Create Dimension Resources**

* Define screen padding.
* Define button height.
* Define title text size.
* Apply them to multiple layouts.

**Exercise 4: Create Drawable Resources**

* Add a PNG image.
* Create a vector drawable.
* Create a rounded rectangle shape.
* Apply them to ImageView and TextView components.

**Exercise 5: Implement Night Mode**

* Create default color resources.
* Create `values-night/colors.xml`.
* Apply colors through resource references.
* Test light and dark configurations.

**Exercise 6: Implement Bengali Localization**

* Create default English strings.
* Add Bengali strings inside `values-bn/`.
* Change the device language.
* Verify the localized interface.

**Exercise 7: Create a Custom Theme**

* Define a reusable style.
* Create an application theme.
* Apply it through the manifest.
* Test the theme on multiple Views.

**Exercise 8: Practice Resource Qualifiers**

* Create portrait and landscape layouts.
* Add a tablet-specific layout using `layout-sw600dp`.
* Test the application on different screen configurations.
* Observe how Android selects resources.

# 🗁 Official Documentation

* [App Resources Overview](https://developer.android.com/guide/topics/resources/providing-resources)
* [Accessing Resources](https://developer.android.com/guide/topics/resources/accessing-resources)
* [String Resources](https://developer.android.com/guide/topics/resources/string-resource)
* [Color Resources](https://developer.android.com/guide/topics/resources/color-list-resource)
* [Drawable Resources](https://developer.android.com/guide/topics/resources/drawable-resource)
* [Dimension Resources](https://developer.android.com/guide/topics/resources/more-resources)
* [Resource Qualifiers](https://developer.android.com/guide/topics/resources/providing-resources#AlternativeResources)
* [Localization](https://developer.android.com/guide/topics/resources/localization)
* [App Languages](https://developer.android.com/guide/topics/resources/app-languages)
* [Vector Drawables](https://developer.android.com/develop/ui/views/graphics/vector-drawable-resources)
* [Android Themes](https://developer.android.com/develop/ui/views/theming)
* [Resource Shrinking](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization)

# 🗁 Final Notes

Android resources provide a structured way to manage application content and visual assets independently from source code.

Understanding resource directories, identifiers, strings, colors, dimensions, drawables, layouts, themes, qualifiers, localization, and resource shrinking is essential for building maintainable Android applications.

Well-organized resources make applications easier to customize, translate, optimize, and support across different Android devices.

The next topic is Lifecycle, which explains how Android manages Activity and application component lifecycles, handles state changes, and responds to system-driven events.
