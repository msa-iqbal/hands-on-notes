# Android Project Structure

An Android project is organized into modules, source sets, source code, resources, configuration files, and build scripts. Understanding this structure is essential for developing, maintaining, testing, and scaling Android applications.

Android Studio generates an initial project structure when a new project is created. The exact files and directories depend on the project template, Android Studio version, selected programming language, and UI framework.

A well-organized Android project separates application logic, user interface code, resources, configuration, and testing code.

# 🗁 What Is an Android Project?

An Android project is the complete development workspace containing everything required to build an Android application or library.

It typically includes:

* Application source code.
* UI components.
* Resource files.
* Application manifest.
* Build configuration.
* Dependencies.
* Unit tests.
* Instrumented tests.
* Gradle wrapper files.
* Build output directories.

Android Studio manages these files through its Project tool window, while Gradle handles project configuration and build execution.

# 🗁 Default Android Project Structure

A typical Android application project using Kotlin and Gradle Kotlin DSL may look like this:

```text
MyAndroidApp/
│
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/example/myandroidapp/
│   │   │   │       └── MainActivity.kt
│   │   │   │
│   │   │   ├── res/
│   │   │   │   ├── drawable/
│   │   │   │   ├── mipmap/
│   │   │   │   ├── values/
│   │   │   │   └── xml/
│   │   │   │
│   │   │   └── AndroidManifest.xml
│   │   │
│   │   ├── test/
│   │   │   └── java/
│   │   │
│   │   └── androidTest/
│   │       └── java/
│   │
│   ├── build/
│   ├── build.gradle.kts
│   └── proguard-rules.pro
│
├── gradle/
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
│
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── local.properties
└── .gitignore
```

This is an illustrative structure. Modern Android Studio templates may use different source directories, additional configuration files, version catalogs, and generated resources.

# 🗁 Root Project Directory

The root directory contains the project-level configuration and all project modules.

Example:

```text
MyAndroidApp/
├── app/
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── gradlew
```

Important responsibilities include:

* Defining project modules.
* Configuring shared build plugins.
* Managing Gradle settings.
* Defining dependency repositories.
* Configuring build behavior.
* Providing the Gradle wrapper.

# 🗁 Modules

An Android project can contain multiple modules.

A module is an independent logical unit that has its own source code, resources, and build configuration.

Common module types include:

| Module Type | Purpose |
|---|---|
| Application Module | Produces an installable Android application |
| Android Library Module | Provides reusable Android code and resources |
| Kotlin or Java Library Module | Provides reusable JVM-based functionality |
| Dynamic Feature Module | Provides optional application features delivered separately when supported |

Example multi-module project:

```text
MyAndroidApp/
│
├── app/
│
├── core/
│   ├── common/
│   ├── network/
│   └── database/
│
├── feature/
│   ├── home/
│   ├── profile/
│   └── settings/
│
├── build.gradle.kts
└── settings.gradle.kts
```

A multi-module architecture helps separate responsibilities and improve code reuse, build organization, and maintainability.

# 🗁 Application Module

The `app` module is commonly the primary application module.

It contains the source code, resources, manifest, and build configuration required to generate the application package.

Example:

```text
app/
├── src/
│   ├── main/
│   ├── test/
│   └── androidTest/
│
├── build.gradle.kts
└── proguard-rules.pro
```

The module's `build.gradle.kts` file defines Android-specific configuration and dependencies.

# 🗁 Source Sets

A source set is a logical collection of source files and resources associated with a particular build configuration.

Common Android source sets include:

| Source Set | Purpose |
|---|---|
| `main` | Shared application source code and resources |
| `test` | Local unit tests executed on the development machine |
| `androidTest` | Instrumented tests executed on an Android device or emulator |
| `debug` | Debug-specific source code and resources |
| `release` | Release-specific source code and resources |

Additional source sets can be created for product flavors and other build variants.

# 🗁 Main Source Directory

The `src/main/` directory contains the application's primary implementation.

Example:

```text
app/src/main/
│
├── java/
├── res/
└── AndroidManifest.xml
```

Although the directory is named `java`, it can contain Kotlin source files as well as Java source files.

Some project templates use other source directory conventions, such as `kotlin/`.

# 🗁 Java and Kotlin Source Directory

The source directory contains application code.

Example:

```text
app/src/main/java/com/example/myandroidapp/
│
├── MainActivity.kt
├── HomeActivity.kt
├── data/
├── domain/
├── ui/
└── utils/
```

Typical contents include:

* Activities.
* Fragments.
* Composable functions.
* ViewModels.
* Data models.
* Repository classes.
* Database implementations.
* Network clients.
* Utility functions.

The package structure should reflect the application's architecture and responsibilities.

# 🗁 Package Names

A package organizes related classes and helps avoid naming conflicts.

Example:

```kotlin
package com.example.myandroidapp
```

A package name generally follows reverse-domain naming conventions.

Example:

```text
com.company.product
com.example.shoppingapp
org.organization.application
```

The Kotlin or Java package declaration identifies the package of a source file.

The Android `namespace` and application `applicationId` are related but serve different purposes:

* **Namespace:** Determines the package used for generated code such as `R` and `BuildConfig`.
* **Application ID:** Identifies the installed application and its distribution identity.

They can have different values.

# 🗁 Recommended Package Organization

For a small application, a simple package structure may be sufficient.

```text
com.example.myapp/
│
├── MainActivity.kt
├── ui/
│   ├── screens/
│   ├── components/
│   └── theme/
│
├── data/
│   ├── model/
│   ├── repository/
│   ├── local/
│   └── remote/
│
├── domain/
│   ├── model/
│   └── usecase/
│
└── utils/
```

For larger applications, organizing code by feature can improve modularity.

```text
com.example.myapp/
│
├── core/
│   ├── network/
│   ├── database/
│   └── common/
│
├── feature/
│   ├── authentication/
│   │   ├── data/
│   │   ├── domain/
│   │   └── presentation/
│   │
│   ├── home/
│   └── profile/
│
└── MainActivity.kt
```

The appropriate structure depends on application complexity, team size, and architectural requirements.

# 🗁 Resources Directory

The `res/` directory contains application resources that are compiled and packaged with the application.

Resources separate visual assets and configuration values from application source code.

Common resource directories include:

| Directory | Purpose |
|---|---|
| `drawable/` | Images and drawable XML resources |
| `mipmap/` | Application launcher icons |
| `values/` | Strings, colors, dimensions, and styles |
| `layout/` | XML layout files |
| `menu/` | XML menu definitions |
| `navigation/` | Navigation graph resources |
| `xml/` | General XML configuration resources |
| `anim/` | View animation resources |
| `animator/` | Property animation resources |
| `font/` | Font resources |
| `raw/` | Raw files |
| `color/` | Color state lists |

Not every application needs all these directories.

Jetpack Compose projects may use fewer XML layout resources because much of the UI is defined directly in Kotlin.

# 🗁 Drawable Directory

The `drawable/` directory stores visual resources.

Examples include:

* PNG images.
* JPEG images.
* WebP images.
* Vector drawables.
* Shape drawables.
* Selector resources.

Example:

```text
res/drawable/
├── logo.png
├── background.xml
└── ic_settings.xml
```

Example vector drawable:

```xml
<?xml version="1.0" encoding="utf-8"?>
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="24dp"
    android:height="24dp"
    android:viewportWidth="24"
    android:viewportHeight="24">

    <path
        android:fillColor="#000000"
        android:pathData="M12,2A10,10 0,1 0,12 22A10,10 0,1 0,12 2" />

</vector>
```

Vector drawables are useful for scalable graphics that do not require separate raster images for every density.

# 🗁 Mipmap Directory

The `mipmap/` directory commonly contains application launcher icons.

Example:

```text
res/
├── mipmap-mdpi/
├── mipmap-hdpi/
├── mipmap-xhdpi/
├── mipmap-xxhdpi/
└── mipmap-xxxhdpi/
```

Android Studio can generate launcher icon resources using its Image Asset tools.

# 🗁 Values Directory

The `values/` directory stores XML resources containing reusable values.

Common files include:

```text
res/values/
├── strings.xml
├── colors.xml
├── dimens.xml
└── themes.xml
```

**strings.xml**

Stores application text.

```xml
<resources>
    <string name="app_name">My Android App</string>
    <string name="welcome_message">Welcome to Android</string>
</resources>
```

**colors.xml**

Stores reusable color values.

```xml
<resources>
    <color name="primary">#6750A4</color>
    <color name="secondary">#625B71</color>
    <color name="background">#FFFFFF</color>
</resources>
```

**dimens.xml**

Stores reusable dimensions.

```xml
<resources>
    <dimen name="screen_padding">16dp</dimen>
    <dimen name="title_size">24sp</dimen>
</resources>
```

Centralized resources make applications easier to maintain and localize.

# 🗁 Layout Directory

The `layout/` directory contains XML files that define user interfaces using the traditional Android Views system.

Example:

```text
res/layout/
├── activity_main.xml
├── activity_login.xml
└── item_user.xml
```

Example layout:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:id="@+id/titleText"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/welcome_message"
        android:textSize="24sp" />

</LinearLayout>
```

Compose-based applications can define their interfaces using Kotlin composable functions instead of XML layouts.

# 🗁 AndroidManifest.xml

The `AndroidManifest.xml` file provides essential information about an Android application to the operating system and build tools.

It describes application components, permissions, features, and other configuration.

Important manifest declarations include:

* Application configuration.
* Activities.
* Services.
* Broadcast receivers.
* Content providers.
* Permissions.
* Hardware and software features.
* Intent filters.

Example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:allowBackup="true"
        android:label="@string/app_name"
        android:theme="@style/Theme.MyAndroidApp">

        <activity
            android:name=".MainActivity"
            android:exported="true">

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

        </activity>

    </application>

</manifest>
```

This example declares an activity as the application's launcher entry point.

For applications targeting Android 12 or higher, components containing intent filters must explicitly declare `android:exported`.

# 🗁 Test Directory

The `src/test/` directory contains local unit tests.

These tests usually run on the development machine's JVM rather than an Android device.

Example:

```text
app/src/test/
└── java/
    └── com/example/myandroidapp/
        └── ExampleUnitTest.kt
```

Example Kotlin unit test:

```kotlin
import org.junit.Assert.assertEquals
import org.junit.Test

class CalculatorTest {

    @Test
    fun addition_isCorrect() {
        val result = 10 + 20

        assertEquals(30, result)
    }
}
```

Local unit tests are useful for testing business logic, calculations, data transformations, and other components that do not require a running Android environment.

# 🗁 AndroidTest Directory

The `src/androidTest/` directory contains instrumented tests.

These tests execute on an Android device or emulator.

Example:

```text
app/src/androidTest/
└── java/
    └── com/example/myandroidapp/
        └── ExampleInstrumentedTest.kt
```

Instrumented tests are useful for:

* UI testing.
* Database integration testing.
* Android framework interactions.
* Application component testing.
* Device-dependent functionality.

# 🗁 Build Directory

Gradle generates build output in directories named `build/`.

Example:

```text
app/build/
├── generated/
├── intermediates/
├── outputs/
│   ├── apk/
│   └── bundle/
└── tmp/
```

The directory can contain:

* Compiled code.
* Generated source files.
* Processed resources.
* Intermediate build artifacts.
* APK files.
* Android App Bundles.
* Test reports.

Build output is generated automatically and should not normally be committed to Git.

# 🗁 Module-Level Gradle File

Each module can have its own `build.gradle.kts` file.

For an application module, this file configures Android-specific settings, plugins, build types, SDK levels, and dependencies.

Example:

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.myapp"

    compileSdk = 36

    defaultConfig {
        applicationId = "com.example.myapp"

        minSdk = 23

        targetSdk = 36

        versionCode = 1
        versionName = "1.0"
    }

    buildTypes {
        release {
            isMinifyEnabled = false
        }
    }
}

dependencies {
    implementation("androidx.core:core-ktx:1.17.0")
    implementation("androidx.activity:activity-compose:1.11.0")
}
```

The dependency and plugin versions are illustrative. Use versions compatible with the project's Android Gradle Plugin, Gradle, Kotlin configuration, and target environment.

# 🗁 Project-Level Gradle File

The root `build.gradle.kts` file commonly declares plugins that can be applied by project modules.

Example:

```kotlin
plugins {
    id("com.android.application") version "8.13.0" apply false
    id("org.jetbrains.kotlin.android") version "2.2.0" apply false
}
```

The exact plugin configuration depends on the project template and Android Gradle Plugin version.

Some modern projects use different Kotlin plugin arrangements or centralized plugin declarations.

# 🗁 settings.gradle.kts

The `settings.gradle.kts` file configures the Gradle project and identifies its modules.

Example:

```kotlin
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(
        RepositoriesMode.FAIL_ON_PROJECT_REPOS
    )

    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "MyAndroidApp"

include(":app")
```

In multi-module projects, additional modules are included here.

Example:

```kotlin
include(
    ":app",
    ":core:common",
    ":core:network",
    ":feature:home"
)
```

# 🗁 gradle.properties

The `gradle.properties` file contains Gradle project configuration properties.

Example:

```properties
org.gradle.jvmargs=-Xmx4g -Dfile.encoding=UTF-8

android.useAndroidX=true

kotlin.code.style=official
```

These settings influence Gradle execution and project configuration.

Avoid placing passwords, API secrets, or signing credentials in version-controlled Gradle properties files.

# 🗁 Gradle Wrapper

The Gradle Wrapper allows a project to use a specific Gradle version without requiring developers to install that version manually.

Important wrapper files include:

```text
gradle/
└── wrapper/
    ├── gradle-wrapper.jar
    └── gradle-wrapper.properties

gradlew
gradlew.bat
```

The `gradle-wrapper.properties` file identifies the Gradle distribution.

Example:

```properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.13-bin.zip
networkTimeout=10000
validateDistributionUrl=true
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

The Gradle version must be compatible with the Android Gradle Plugin used by the project.

# 🗁 Gradle Wrapper Commands

Use the Gradle Wrapper to execute build tasks.

**Linux and macOS**

```bash
./gradlew tasks
```

**Windows**

```powershell
.\gradlew.bat tasks
```

Build the project:

```bash
./gradlew build
```

Clean generated build output:

```bash
./gradlew clean
```

Build a debug APK:

```bash
./gradlew assembleDebug
```

Run local unit tests:

```bash
./gradlew test
```

Run connected instrumented tests:

```bash
./gradlew connectedAndroidTest
```

# 🗁 local.properties

The `local.properties` file contains local machine-specific configuration.

A common example is the Android SDK directory.

```properties
sdk.dir=/home/username/Android/Sdk
```

Windows example:

```properties
sdk.dir=C\:\\Users\\Username\\AppData\\Local\\Android\\Sdk
```

This file is generally generated or maintained locally by Android Studio.

It should not normally be committed to version control because the SDK path differs between development machines.

# 🗁 proguard-rules.pro

The `proguard-rules.pro` file can contain rules for code shrinking, optimization, and obfuscation through the configured Android build pipeline.

Example:

```proguard
# Keep a specific class and its members.
-keep class com.example.myapp.model.User {
    *;
}
```

Modern Android projects commonly use R8 for code shrinking and optimization.

R8 processes keep rules and related configuration to determine which code and resources can be removed or transformed.

Do not add unnecessary keep rules because they can reduce optimization effectiveness.

# 🗁 Application Build Configuration

Android projects commonly define different build configurations.

Important concepts include:

* Build types.
* Product flavors.
* Build variants.
* Application ID.
* Namespace.
* SDK configuration.
* Version information.
* Signing configuration.

# 🗁 Build Types

Build types define different configurations for building an application.

Common build types include:

| Build Type | Purpose |
|---|---|
| Debug | Development and debugging |
| Release | Distribution and production |

Example:

```kotlin
android {
    buildTypes {
        debug {
            applicationIdSuffix = ".debug"
            versionNameSuffix = "-debug"
        }

        release {
            isMinifyEnabled = true
        }
    }
}
```

The debug application ID suffix allows debug and production variants to be installed side by side when configured appropriately.

# 🗁 Product Flavors

Product flavors allow developers to create different application editions from a shared codebase.

Examples include:

* Free and paid editions.
* Development and production environments.
* Regional editions.
* Branded application variants.

Example:

```kotlin
android {
    flavorDimensions += "environment"

    productFlavors {
        create("development") {
            dimension = "environment"
            applicationIdSuffix = ".dev"
        }

        create("production") {
            dimension = "environment"
        }
    }
}
```

# 🗁 Build Variants

A build variant is a specific combination of build type and product flavor.

For example:

```text
developmentDebug
developmentRelease
productionDebug
productionRelease
```

Gradle creates the available variants according to the project's configuration.

Build variants help manage multiple application environments and distribution editions.

# 🗁 Version Information

Android applications use version information to identify releases.

Important fields include:

| Property | Description |
|---|---|
| `versionCode` | Integer version identifier used by Android and application distribution systems |
| `versionName` | Human-readable version string displayed to users and distribution systems |

Example:

```kotlin
defaultConfig {
    versionCode = 5
    versionName = "1.4.0"
}
```

The `versionCode` must increase when publishing an update through distribution systems that require monotonically increasing version codes.

# 🗁 Namespace and Application ID

Although these values may initially be identical, they have different responsibilities.

**Namespace**

Defines the namespace used by generated Android code, including resource identifiers.

**Application ID**

Identifies the application package installed on an Android device.

Example:

```kotlin
android {
    namespace = "com.example.myapp"

    defaultConfig {
        applicationId = "com.company.product"
    }
}
```

Changing the application ID generally changes the identity of the installed application and its distribution listing.

Changing the namespace affects generated code references and package organization.

# 🗁 Android Project Resource Organization

Resource directories can contain configuration-specific variations.

Android selects appropriate resources according to device configuration.

For example:

```text
res/
├── drawable/
├── drawable-hdpi/
├── drawable-xhdpi/
├── drawable-xxhdpi/
├── values/
├── values-bn/
├── values-en/
├── values-night/
└── layout/
```

Examples:

* `values-bn/` contains Bengali-localized values.
* `values-en/` contains English-localized values.
* `values-night/` contains night-mode resources.
* Density-specific drawable directories contain images optimized for different screen densities.

Resource qualifiers help applications adapt to different devices and configurations.

# 🗁 Project Structure Best Practices

Follow these practices when organizing Android projects:

* Keep source code organized by responsibility or feature.
* Separate UI, domain, and data logic.
* Use meaningful package names.
* Avoid putting all classes in a single package.
* Keep reusable components in appropriate modules.
* Separate application resources from business logic.
* Centralize dependency versions where practical.
* Use the Gradle Wrapper.
* Keep local machine configuration out of source control.
* Do not commit build output directories.
* Keep secrets outside source-controlled files.
* Use appropriate build variants for development and production.
* Write unit and instrumented tests.
* Avoid creating unnecessary modules for very small projects.

# 🗁 Recommended .gitignore Entries

Android Studio generally generates a `.gitignore` file for Android projects.

A simplified example:

```gitignore
# Gradle
.gradle/
build/
**/build/

# Android Studio
.idea/
*.iml

# Local machine configuration
local.properties

# Generated files
captures/
.externalNativeBuild/
.cxx/

# Signing credentials
*.jks
*.keystore

# Environment secrets
.env
```

The actual ignore rules should reflect the project's build system, team workflow, and version control requirements.

Do not blindly ignore all IDE configuration. Some shared project settings may be intentionally committed.

# 🗁 Practical Exercises

Practice these exercises to understand Android project organization.

**Exercise 1: Explore a New Project**

* Create a new Android Studio project.
* Open the Project tool window.
* Explore the `app` module.
* Locate `src/main/`.
* Identify the manifest and resource directories.

**Exercise 2: Inspect the Manifest**

* Open `AndroidManifest.xml`.
* Identify the application declaration.
* Locate the launcher activity.
* Examine the activity attributes.

**Exercise 3: Explore Resource Files**

* Locate `strings.xml`.
* Add an application string.
* Reference the string from a UI component.
* Explore drawable and mipmap resources.

**Exercise 4: Inspect Gradle Configuration**

* Open the root Gradle configuration.
* Open the application module Gradle file.
* Identify SDK levels.
* Review dependencies.
* Locate the build types.

**Exercise 5: Create a Package Structure**

Create the following packages:

```text
com.example.myapp/
├── data/
├── domain/
├── ui/
└── utils/
```

Create one example class in each package.

**Exercise 6: Understand Build Variants**

* Add a debug application ID suffix.
* Configure a release build type.
* Inspect the available build variants.
* Build a debug APK.

**Exercise 7: Add a Unit Test**

* Create a class containing a simple function.
* Write a JUnit test.
* Execute the test through Android Studio.
* Review the test results.

# 🗁 Official Documentation

* [Android Project Structure](https://developer.android.com/studio/projects)
* [Android Build Configuration](https://developer.android.com/build)
* [Configure Build Variants](https://developer.android.com/build/build-variants)
* [Android Manifest](https://developer.android.com/guide/topics/manifest/manifest-intro)
* [Android Resources](https://developer.android.com/guide/topics/resources/providing-resources)
* [Gradle Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html)
* [Android Testing](https://developer.android.com/training/testing)

# 🗁 Final Notes

Understanding Android project structure makes it easier to navigate source code, manage dependencies, organize resources, configure builds, and maintain application architecture.

The most important elements to understand are modules, source sets, resource directories, `AndroidManifest.xml`, Gradle configuration, and build variants.

After understanding the project structure, the next step is to learn Activities, which provide one of the fundamental entry points for Android application interaction.
