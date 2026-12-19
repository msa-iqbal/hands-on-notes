# Android Fundamentals

Android is an open-source, Linux-based operating system designed primarily for mobile devices and a wide range of connected hardware. It provides an application framework, runtime environment, system services, and development tools that allow developers to build applications for smartphones, tablets, televisions, watches, automotive systems, and other supported devices.

Android application development involves understanding the operating system, application architecture, development languages, application components, lifecycle management, user interfaces, data storage, networking, and security.

Modern Android development primarily uses **Kotlin**, **Android Studio**, **Android SDK**, and **Jetpack libraries**.

# 🗁 What Is Android?

Android is a software platform that combines an operating system with application frameworks and development APIs.

It is based on the Linux kernel and maintained as an open-source project through the Android Open Source Project (AOSP).

Google provides Android platform development tools, services, documentation, and application distribution infrastructure.

Android is used across different device categories:

* Smartphones.
* Tablets.
* Smart televisions.
* Smartwatches.
* Automotive infotainment systems.
* Embedded and specialized devices.

# 🗁 History of Android

Android was initially developed by Android Inc., which Google acquired in 2005.

The Android platform was publicly introduced in 2007, and the first commercial Android-powered smartphone was released in 2008.

Important milestones include:

| Period | Development |
|---|---|
| 2003 | Android Inc. was founded |
| 2005 | Google acquired Android Inc. |
| 2007 | Android platform was announced |
| 2008 | First commercial Android smartphone was released |
| 2010s | Android expanded across smartphones, tablets, wearables, and televisions |
| 2018 | Android 9 introduced additional platform and security improvements |
| 2019 | Android 10 introduced the numerical version naming convention |
| 2020s | Android continued expanding its privacy, security, development, and large-screen capabilities |

Android releases introduce platform changes, API updates, security improvements, and new developer capabilities.

# 🗁 Android Open Source Project (AOSP)

AOSP is the open-source project containing the Android platform source code.

It provides the foundational operating system implementation that device manufacturers and developers can use to build Android-based systems.

AOSP includes:

* Linux kernel integration.
* Android Runtime.
* Native libraries.
* Android framework components.
* System applications and services.
* Platform build tools.
* Hardware abstraction interfaces.

Android devices may include proprietary components and Google Mobile Services that are not part of the AOSP source code.

**AOSP vs Android with Google Mobile Services**

| Feature | AOSP | Android with Google Mobile Services |
|---|---|---|
| Source code | Open source components | Includes AOSP-based platform components |
| Google Play Store | Not included by default | Commonly included on licensed devices |
| Google Play Services | Not included by default | Commonly available |
| Customization | Device builders can customize the platform | Manufacturer and platform policies apply |
| Application ecosystem | Depends on included services and distribution | Includes Google-supported services where available |

AOSP is particularly important for device manufacturers, custom Android distributions, embedded systems, and developers working close to the operating system.

# 🗁 Android Architecture

Android uses a layered software architecture.

Each layer provides services and functionality to the layer above it.

The major architectural layers are:

* Applications.
* Android Application Framework.
* Android Runtime and Native Libraries.
* Hardware Abstraction Layer.
* Linux Kernel.

# 🗁 Android Architecture Diagram

```mermaid
flowchart TB
    subgraph APP["Application Layer"]
        A1["System Applications"]
        A2["Third-Party Applications"]
    end

    subgraph FRAMEWORK["Android Application Framework"]
        B1["Activity Manager"]
        B2["Window Manager"]
        B3["Package Manager"]
        B4["Resource Manager"]
        B5["Notification Manager"]
    end

    subgraph RUNTIME["Android Runtime and Native Libraries"]
        C1["Android Runtime (ART)"]
        C2["Core Libraries"]
        C3["Native C/C++ Libraries"]
    end

    subgraph HAL["Hardware Abstraction Layer"]
        D1["Camera HAL"]
        D2["Audio HAL"]
        D3["Bluetooth HAL"]
    end

    subgraph KERNEL["Linux Kernel"]
        E1["Process Management"]
        E2["Memory Management"]
        E3["Device Drivers"]
        E4["Security and Networking"]
    end

    APP --> FRAMEWORK
    FRAMEWORK --> RUNTIME
    RUNTIME --> HAL
    HAL --> KERNEL
```

# 🗁 Applications Layer

The application layer contains software that users interact with directly.

Examples include:

* Phone and messaging applications.
* Web browsers.
* Camera applications.
* Banking applications.
* Social media applications.
* Games.
* Productivity applications.

Android applications use framework APIs to access platform functionality.

Applications can be preinstalled by manufacturers or installed by users through application stores and other distribution methods.

# 🗁 Android Application Framework

The Android Application Framework provides high-level APIs and system services for application development.

Important framework components include:

| Component | Responsibility |
|---|---|
| Activity Manager | Coordinates activity and task behavior |
| Window Manager | Manages application windows and display interactions |
| Package Manager | Manages application packages and package information |
| Resource Manager | Provides access to application resources |
| Notification Manager | Manages notifications |
| Location Manager | Provides access to location services |
| Connectivity Manager | Provides information about network connectivity |
| Power Manager | Provides access to power-related system controls |
| Sensor Manager | Provides access to device sensors |

Developers generally interact with these services through Android APIs rather than directly communicating with the underlying operating system.

# 🗁 Android Runtime (ART)

Android Runtime is the execution environment responsible for running Android applications.

ART provides:

* Application execution.
* Memory management.
* Garbage collection.
* Runtime verification.
* Compilation and optimization.
* Core runtime services.

Android applications are typically compiled into DEX bytecode, which ART executes using runtime compilation and optimization techniques.

**DEX (Dalvik Executable)** is a bytecode format designed for the Android runtime environment.

ART replaced the older Dalvik runtime beginning with Android 5.0.

# 🗁 Native Libraries

Android includes native libraries, primarily implemented in C and C++, to provide lower-level platform functionality.

Examples include:

| Library or Technology | Purpose |
|---|---|
| SQLite | Embedded relational database |
| OpenGL ES | Graphics rendering |
| Vulkan | Modern graphics and compute API |
| Media Framework | Audio and video processing |
| Bionic | Android C library |
| SSL/TLS Libraries | Cryptographic and secure communication capabilities |
| Web rendering components | Web content rendering and integration |

Application developers can access many of these capabilities through higher-level Android APIs.

Native code can also be integrated using the Android Native Development Kit (NDK).

# 🗁 Hardware Abstraction Layer (HAL)

The Hardware Abstraction Layer provides standard interfaces between Android framework services and device-specific hardware implementations.

It allows Android system components to interact with different hardware manufacturers without requiring every framework component to understand the hardware implementation details.

Examples include:

* Camera HAL.
* Audio HAL.
* Bluetooth HAL.
* Sensors HAL.
* Graphics HAL.
* GPS-related hardware interfaces.

Device manufacturers implement hardware-specific components to support their devices.

# 🗁 Linux Kernel

The Linux kernel forms the foundation of the Android operating system.

It provides essential operating system functionality, including:

* Process scheduling.
* Memory management.
* Device drivers.
* Power management.
* Networking.
* Security enforcement.
* Inter-process communication mechanisms.

Android uses Linux kernel capabilities while adding Android-specific features and modifications.

# 🗁 Android Development Languages

Android supports multiple programming languages, but Kotlin is the primary recommended language for modern application development.

# 🗁 Kotlin

Kotlin is a statically typed programming language designed for modern application development.

It provides concise syntax, null safety, object-oriented programming, functional programming features, and Java interoperability.

Example:

```kotlin
fun main() {
    val applicationName = "My Android App"
    val version = 1

    println("$applicationName - Version $version")
}
```

Important Kotlin concepts include:

* Variables and data types.
* Functions.
* Classes and objects.
* Collections.
* Null safety.
* Data classes.
* Interfaces.
* Extension functions.
* Coroutines.
* Higher-order functions.

# 🗁 Java

Java remains an important language in the Android ecosystem.

Many existing Android applications and libraries use Java.

Example:

```java
public class Main {
    public static void main(String[] args) {
        String applicationName = "My Android App";
        int version = 1;

        System.out.println(
            applicationName + " - Version " + version
        );
    }
}
```

Kotlin and Java can coexist within the same Android project.

# 🗁 Android Development Tools

Android development requires a collection of tools for writing, building, testing, debugging, and publishing applications.

| Tool | Purpose |
|---|---|
| Android Studio | Official Android IDE |
| Android SDK | Platform APIs and development tools |
| SDK Manager | Installs and manages SDK components |
| AVD Manager | Creates and manages virtual Android devices |
| Android Emulator | Runs virtual Android devices |
| ADB | Communicates with Android devices |
| Gradle | Automates builds and dependency management |
| Android Profiler | Analyzes application performance |
| Logcat | Displays system and application logs |
| Android Debug Bridge | Provides device communication and debugging capabilities |

# 🗁 Android SDK

The Android Software Development Kit provides the APIs, libraries, command-line tools, and build utilities required to develop Android applications.

The SDK includes:

* Android platform APIs.
* Platform Tools.
* Build Tools.
* Emulator.
* System images.
* SDK command-line tools.
* Debugging and testing utilities.

Developers use the SDK to compile applications, communicate with devices, and test different Android versions.

# 🗁 Android Studio

Android Studio is the official integrated development environment for Android application development.

It is based on IntelliJ IDEA and provides tools for the complete Android development workflow.

Important features include:

* Kotlin and Java editing.
* Code completion and refactoring.
* Visual layout editor.
* Jetpack Compose preview.
* Gradle integration.
* Emulator management.
* Debugging tools.
* Performance profiling.
* Version control integration.

Android Studio is covered in detail in the next document.

# 🗁 Android Application Structure

An Android application is generally organized into modules, source sets, source code, resources, and build configuration.

A simplified structure is:

```text
MyAndroidApp/
│
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   ├── res/
│   │   │   └── AndroidManifest.xml
│   │   │
│   │   ├── test/
│   │   └── androidTest/
│   │
│   └── build.gradle.kts
│
├── gradle/
│   └── wrapper/
│
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
└── gradlew.bat
```

The `app` directory commonly contains the main application module.

The `src/main` directory contains the primary application source code and resources.

# 🗁 Android Application Components

Android applications are built using several important components.

**Activity**

An Activity represents an application entry point that provides a user interface.

**Service**

A Service supports operations that can continue without a direct user interface. Modern Android versions impose background execution restrictions, so services must be used according to their intended lifecycle and platform requirements.

**Broadcast Receiver**

A Broadcast Receiver responds to broadcast messages from the Android system or other applications when permitted.

**Content Provider**

A Content Provider manages and exposes structured application data through a defined interface.

**Intent**

An Intent represents an action or message used to communicate with application components.

These components are explained individually in later documents.

# 🗁 Android Application Lifecycle

Android controls application processes and component lifecycles according to user interaction and system resource requirements.

The operating system may pause, stop, or terminate an application when necessary.

Developers must manage application state and resources appropriately.

Important lifecycle concepts include:

* Application process lifecycle.
* Activity lifecycle.
* Service lifecycle.
* Fragment lifecycle.
* Saved instance state.
* Configuration changes.
* Process recreation.

A simplified activity lifecycle:

```mermaid
flowchart TD
    A["Activity Created"] --> B["onCreate()"]
    B --> C["onStart()"]
    C --> D["onResume()"]
    D --> E["Running"]
    E --> F["onPause()"]
    F --> G{"Visible?"}
    G -->|Yes| D
    G -->|No| H["onStop()"]
    H --> I{"Restarted?"}
    I -->|Yes| J["onRestart()"]
    J --> C
    I -->|No| K["Activity Destroyed"]
```

The Android system does not guarantee that every callback will occur in every termination scenario. Applications should not depend on `onDestroy()` for essential data persistence.

# 🗁 Android User Interface Technologies

Android supports multiple UI development approaches.

**Jetpack Compose**

Jetpack Compose is a declarative UI toolkit that uses Kotlin to describe application interfaces.

Example:

```kotlin
@Composable
fun WelcomeScreen() {
    Text(
        text = "Welcome to Android Development"
    )
}
```

**Android Views**

The traditional View system uses UI components such as:

* TextView.
* Button.
* EditText.
* ImageView.
* RecyclerView.
* LinearLayout.
* ConstraintLayout.

Views can be created programmatically or defined through XML layout resources.

Both Compose and Views are supported. They can also be integrated into the same application.

# 🗁 Android Resources

Resources are externalized application assets and values that are separated from source code.

Common resource types include:

| Resource | Directory | Purpose |
|---|---|---|
| Layouts | `res/layout/` | XML UI layouts |
| Drawables | `res/drawable/` | Images and drawable resources |
| Mipmaps | `res/mipmap/` | Application launcher icons |
| Strings | `res/values/` | Text resources |
| Colors | `res/values/` | Color definitions |
| Dimensions | `res/values/` | UI dimensions |
| Styles and Themes | `res/values/` | UI styling |
| Menus | `res/menu/` | Menu definitions |
| Raw files | `res/raw/` | Raw application files |

Resources allow applications to support localization, different screen configurations, and device-specific variations.

# 🗁 Android Data Storage

Android provides multiple storage mechanisms for application data.

Important options include:

* DataStore for application preferences and structured settings.
* SharedPreferences for legacy key-value storage.
* Room for structured relational databases.
* SQLite for embedded database operations.
* Internal storage for private application files.
* App-specific external storage for application files.
* MediaStore for shared media collections.

The appropriate storage method depends on the data type, security requirements, and application behavior.

# 🗁 Android Networking

Android applications communicate with remote systems using network protocols and APIs.

Common technologies include:

* HTTP and HTTPS.
* REST APIs.
* JSON.
* Retrofit.
* OkHttp.
* Ktor Client.
* Kotlin Coroutines.

Typical application networking operations include authentication, data retrieval, data submission, file uploads, and error handling.

Network operations should be performed asynchronously rather than blocking the main UI thread.

# 🗁 Android Permissions

Android uses a permission system to protect sensitive user information and device capabilities.

Applications may require permissions for:

* Camera.
* Microphone.
* Location.
* Contacts.
* Bluetooth.
* Notifications.
* Media access.

Permissions must be declared and requested according to the relevant Android version and permission category.

Developers should request only the permissions necessary for application functionality.

# 🗁 Android Security Fundamentals

Security is an essential part of Android application development.

Important security practices include:

* Use HTTPS for network communication.
* Protect authentication credentials and tokens.
* Avoid hardcoding API secrets.
* Validate application inputs.
* Apply least-privilege permissions.
* Use Android Keystore for cryptographic key management.
* Keep SDKs and dependencies updated.
* Avoid logging sensitive information.
* Protect sensitive local data.
* Follow Android security guidance.

Security should be considered throughout application architecture and development rather than added only before release.

# 🗁 Android Application Distribution

Android applications can be distributed through different channels.

Common distribution methods include:

* Google Play Store.
* Enterprise application distribution.
* Direct APK distribution.
* Managed Google Play.
* Other supported application stores.

Important Android package formats include:

| Format | Purpose |
|---|---|
| APK | Installable Android application package |
| AAB | Publishing format used to generate optimized APKs for supported devices |
| AAR | Android library package |

For Google Play, Android App Bundles are generally used for new application submissions, subject to current platform requirements.

# 🗁 Android Version and API Level

Android uses API levels to identify platform API versions.

An API level represents the set of framework APIs available in a particular Android platform release.

Developers configure several important SDK values:

* `minSdk`: Minimum Android API level supported by the application.
* `targetSdk`: API level the application is designed and tested to target.
* `compileSdk`: API level used to compile the application.

Example Gradle configuration:

```kotlin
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
}
```

The values above are illustrative. Select SDK levels according to the current Android development requirements and the application's compatibility targets.

# 🗁 Android Development Best Practices

Follow these practices when developing Android applications:

* Prefer Kotlin for new Android development.
* Use Jetpack Compose for suitable new UI implementations.
* Understand Android Views for existing applications and interoperability.
* Separate UI, business logic, and data responsibilities.
* Follow recommended Android architecture guidance.
* Use lifecycle-aware components.
* Perform long-running operations asynchronously.
* Avoid blocking the main thread.
* Handle configuration changes and process recreation.
* Request permissions only when necessary.
* Store sensitive information securely.
* Write automated tests.
* Monitor crashes and performance.
* Keep dependencies and SDK tools updated.
* Follow platform design and accessibility guidance.

# 🗁 Android Learning Roadmap

The Android curriculum follows this sequence:

| Order | Document | Learning Focus |
|---|---|---|
| 01 | Android Fundamentals | Platform architecture and essential concepts |
| 02 | Android Studio | IDE installation and configuration |
| 03 | Project Structure | Modules, source sets, and build files |
| 04 | Activities | Activity creation and management |
| 05 | Fragments | Reusable UI components |
| 06 | Intents | Application component communication |
| 07 | Views and Layouts | Android UI development |
| 08 | Resources | Application resource management |
| 09 | Lifecycle | Application and activity lifecycle |
| 10 | Navigation | Screen navigation |
| 11 | Storage | Local data persistence |
| 12 | Networking | API integration |
| 13 | Permissions | Device capability access |
| 14 | Background Work | Background task execution |
| 15 | Notifications | User notification handling |
| 16 | Testing | Application testing |
| 17 | Performance | Performance optimization |
| 18 | Security | Application security |
| 19 | Publishing | Application release and distribution |

# 🗁 Official Documentation

Use these official resources to explore Android platform concepts in greater depth.

* [Android Developers](https://developer.android.com/)
* [Android Open Source Project](https://source.android.com/)
* [Android Platform Architecture](https://developer.android.com/guide/platform)
* [Android Application Fundamentals](https://developer.android.com/guide/components/fundamentals)
* [Kotlin Documentation](https://kotlinlang.org/docs/home.html)
* [Android API Reference](https://developer.android.com/reference)
* [Android Security Documentation](https://developer.android.com/privacy-and-security)

# 🗁 Final Notes

Android fundamentals provide the foundation for understanding how Android applications interact with the operating system, hardware, framework services, and application runtime.

Before building complex applications, understand the Android architecture, Kotlin programming language, application components, lifecycle, resources, and development tools.

These concepts will make it easier to understand the remaining Android topics and develop applications using modern Android development practices.
