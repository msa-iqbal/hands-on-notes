# Android Studio

Android Studio is the official Integrated Development Environment (IDE) for Android application development. It provides the tools required to create, edit, build, test, debug, profile, and publish Android applications.

Android Studio is based on IntelliJ IDEA and is developed by Google for the Android development ecosystem.

It supports Kotlin, Java, Gradle, Android SDK integration, Jetpack Compose, Android Views, and Android Emulator.

Android Studio provides a complete development environment, allowing developers to manage the entire Android application development lifecycle from a single IDE.

# 🗁 What Is an IDE?

An Integrated Development Environment (IDE) is a software application that combines multiple development tools into a unified workspace.

A typical IDE provides:

* Source code editor.
* Syntax highlighting.
* Code completion.
* Error detection.
* Debugging tools.
* Build system integration.
* Project management.
* Version control integration.
* Testing tools.
* Performance profiling.

Android Studio combines these capabilities specifically for Android application development.

# 🗁 Android Studio Features

Android Studio provides several features that improve Android development productivity.

| Feature | Description |
|---|---|
| Intelligent Code Editor | Provides syntax highlighting, code completion, and refactoring |
| Kotlin Support | Supports Kotlin development and language features |
| Java Support | Supports Java-based Android projects |
| Gradle Integration | Manages application builds and dependencies |
| Layout Editor | Provides visual editing for Android Views layouts |
| Compose Preview | Displays Jetpack Compose UI previews |
| Android Emulator | Runs virtual Android devices |
| Debugger | Helps identify and resolve application errors |
| Logcat | Displays application and system logs |
| Profiler | Analyzes CPU, memory, network, and energy-related performance |
| Device Manager | Manages virtual and connected Android devices |
| SDK Manager | Installs and updates Android SDK components |
| Version Control | Integrates Git and other supported version control systems |

# 🗁 System Requirements

Android Studio is available for Windows, macOS, and Linux.

The exact system requirements depend on the Android Studio release, operating system, and development workload.

Recommended development hardware includes:

* A modern 64-bit processor.
* At least 16 GB RAM for comfortable development.
* Sufficient free disk space for the IDE, SDKs, and emulators.
* SSD storage for faster project indexing and builds.
* Hardware virtualization support for emulator acceleration where applicable.
* A compatible display with sufficient resolution.

Larger projects and multiple emulators may require additional memory and storage.

# 🗁 Download Android Studio

Download Android Studio from the official Android Developers website.

Official website:

[https://developer.android.com/studio](https://developer.android.com/studio)

The website provides installers for supported operating systems.

Always obtain Android Studio from the official source to receive legitimate installers and current release information.

# 🗁 Install Android Studio on Windows

Follow these steps to install Android Studio on Windows.

# 🗁 Download the Installer

1. Open the official Android Studio website.
2. Select the Windows installer.
3. Accept the applicable terms.
4. Download the installer.

# 🗁 Run the Installer

1. Open the downloaded installer.
2. Follow the installation wizard.
3. Select Android Studio as an installation component.
4. Include Android Virtual Device support if available and needed.
5. Choose the installation directory.
6. Complete the installation.

# 🗁 Initial Setup

When Android Studio starts for the first time:

1. Choose whether to import previous settings.
2. Select the setup type.
3. Choose the interface theme.
4. Review the SDK components to install.
5. Accept the required licenses.
6. Allow Android Studio to download the necessary components.

After setup, Android Studio opens the Welcome screen.

# 🗁 Install Android Studio on Ubuntu Linux

Android Studio can be installed on Ubuntu using several supported methods.

The official Linux archive is a straightforward option.

# 🗁 Download the Linux Package

Visit:

[https://developer.android.com/studio](https://developer.android.com/studio)

Download the Linux `.tar.gz` archive.

# 🗁 Extract the Archive

Open a terminal and navigate to the directory containing the downloaded archive.

Example:

```bash
cd ~/Downloads
```

Extract the archive:

```bash
tar -xzf android-studio-*.tar.gz
```

Move the extracted directory into an appropriate installation location.

For a per-user installation:

```bash
mkdir -p ~/Applications
mv android-studio ~/Applications/
```

# 🗁 Launch Android Studio

Run:

```bash
~/Applications/android-studio/bin/studio
```

Complete the initial setup wizard.

The first launch downloads the Android SDK and other required components.

# 🗁 Create a Desktop Application Launcher

To make Android Studio easier to launch:

1. Start Android Studio.
2. Open the Tools menu.
3. Select Create Desktop Entry.
4. Follow the instructions.

Alternatively, Android Studio's Welcome screen and settings provide options for managing launchers, depending on the installed version.

# 🗁 Install Using Snap

On Ubuntu systems where the official Snap package is available, Android Studio can also be installed using Snap.

```bash
sudo snap install android-studio --classic
```

Launch it using:

```bash
android-studio
```

Package availability and release versions may differ from the official archive.

# 🗁 Install Using JetBrains Toolbox

Android Studio is also distributed through JetBrains Toolbox.

Toolbox can manage supported JetBrains IDE installations and updates.

For Android Studio, use the official Android Studio distribution as the primary installation reference.

# 🗁 Android Studio Welcome Screen

The Welcome screen provides access to common project management operations.

Important options include:

| Option | Purpose |
|---|---|
| New Project | Creates a new Android project |
| Open | Opens an existing project |
| Get from VCS | Clones a project from a version control repository |
| Recent Projects | Displays recently opened projects |
| More Actions | Provides access to additional tools and configuration |

The available options can vary between Android Studio releases.

# 🗁 Android Studio Interface

After opening a project, the main Android Studio window provides access to source code, project files, build tools, debugging, and device management.

Important interface areas include:

* Main Menu.
* Toolbar.
* Navigation Bar.
* Project Tool Window.
* Editor Window.
* Tool Windows.
* Status Bar.
* Build Output.
* Terminal.
* Logcat.

# 🗁 Main Interface Layout

```mermaid
flowchart TB
    A["Main Menu and Toolbar"]
    B["Navigation and Project Tools"]
    C["Editor Window"]
    D["Build / Run / Debug Tool Windows"]
    E["Status Bar"]

    A --> B
    B --> C
    C --> D
    D --> E
```

# 🗁 Project Tool Window

The Project Tool Window displays the files and directories in an Android project.

It allows developers to:

* Browse source code.
* Open resource files.
* Manage project modules.
* Create packages and classes.
* Edit Gradle configuration.
* Access the Android manifest.
* Navigate between project files.

The project view can display files using different organization modes.

Common views include:

* Android.
* Project.
* Packages.
* Project Files.

The Android view provides a simplified representation of the Android application structure.

# 🗁 Code Editor

The code editor is the main area for writing and modifying application source code.

Android Studio supports:

* Kotlin.
* Java.
* XML.
* Gradle Kotlin DSL.
* Gradle Groovy DSL.
* JSON.
* Other common configuration and resource formats.

Important editor features include:

* Syntax highlighting.
* Code completion.
* Parameter information.
* Quick documentation.
* Error highlighting.
* Code formatting.
* Refactoring.
* Find and replace.
* Multiple tabs.
* Code navigation.

Useful shortcuts on common Windows and Linux keymaps include:

| Action | Shortcut |
|---|---|
| Search Everywhere | Double Shift |
| Find | Ctrl + F |
| Replace | Ctrl + R |
| Find in Files | Ctrl + Shift + F |
| Go to Declaration | Ctrl + B |
| Rename | Shift + F6 |
| Reformat Code | Ctrl + Alt + L |
| Optimize Imports | Ctrl + Alt + O |
| Comment Line | Ctrl + / |
| Run | Shift + F10 |
| Debug | Shift + F9 |
| Build Project | Ctrl + F9 |

Shortcuts may vary by operating system and selected keymap.

# 🗁 Create a New Android Project

Follow these steps to create your first Android application.

# 🗁 Open New Project Wizard

1. Start Android Studio.
2. Select New Project.
3. Choose an appropriate project template.
4. Click Next.

Common project templates include:

* Empty Activity.
* Basic Views Activity.
* No Activity.
* Other platform-specific templates.

Available templates vary by Android Studio release.

# 🗁 Configure Project Details

Enter the required project information.

| Field | Description |
|---|---|
| Name | Application project name |
| Package Name | Unique application namespace |
| Save Location | Project directory |
| Language | Kotlin or Java, where supported by the template |
| Minimum SDK | Minimum Android API level supported |
| Build Configuration Language | Gradle Kotlin DSL or Groovy DSL, depending on template support |

Example:

```text
Name: MyFirstApp
Package Name: com.example.myfirstapp
Save Location: ~/AndroidStudioProjects/MyFirstApp
Language: Kotlin
Minimum SDK: API 23
Build Configuration Language: Kotlin DSL
```

These values are examples. Choose the minimum SDK according to the intended device compatibility and application requirements.

# 🗁 Finish Project Creation

1. Review the configuration.
2. Click Finish.
3. Wait for Gradle synchronization.
4. Allow Android Studio to index project files.
5. Review the generated project structure.

Your first Android project is now ready for development.

# 🗁 Create a Simple Kotlin Android Application

For a project created using a suitable Compose-based template, the main activity may look like this:

```kotlin
package com.example.myfirstapp

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            MaterialTheme {
                Surface {
                    Greeting()
                }
            }
        }
    }
}

@Composable
fun Greeting() {
    Text(text = "Hello, Android!")
}
```

The example uses Jetpack Compose to display a text element.

The package declaration, imports, dependencies, and theme configuration must match the generated project.

# 🗁 Android SDK Manager

SDK Manager allows developers to install, update, and manage Android development components.

To open it:

1. Open Android Studio.
2. Select Tools.
3. Select SDK Manager.

Important SDK components include:

* Android SDK Platform.
* Android SDK Build-Tools.
* Android SDK Platform-Tools.
* Android SDK Command-line Tools.
* Android Emulator.
* System Images.

# 🗁 SDK Platforms

The SDK Platforms tab displays available Android platform versions.

Developers can install multiple Android API levels to:

* Compile applications against different platform versions.
* Test compatibility.
* Use platform-specific APIs.
* Configure development environments.

The SDK platform installed on a machine does not automatically determine the application's minimum supported Android version.

# 🗁 SDK Tools

The SDK Tools tab manages additional development utilities.

Important tools include:

| Tool | Purpose |
|---|---|
| Android SDK Build-Tools | Builds Android application packages |
| Android SDK Platform-Tools | Provides ADB and related tools |
| Android SDK Command-line Tools | Provides command-line SDK utilities |
| Android Emulator | Runs virtual Android devices |
| Google USB Driver | Supports certain Windows device connections |
| NDK | Supports native C and C++ development |
| CMake | Supports native build configuration |

Install only the components required for your development workflow.

# 🗁 Android SDK Directory

Android Studio commonly stores the Android SDK in the user's home directory.

Typical locations include:

**Windows**

```text
%LOCALAPPDATA%\Android\Sdk
```

**Ubuntu and other Linux distributions**

```text
~/Android/Sdk
```

**macOS**

```text
~/Library/Android/sdk
```

The actual location can be customized in Android Studio.

# 🗁 Android SDK Environment Variables

Environment variables make Android SDK command-line tools accessible from a terminal.

For Linux, add the following to `~/.bashrc` if the SDK is installed in the default location:

```bash
export ANDROID_HOME="$HOME/Android/Sdk"

export PATH="$PATH:$ANDROID_HOME/platform-tools"
export PATH="$PATH:$ANDROID_HOME/cmdline-tools/latest/bin"
```

Reload the shell configuration:

```bash
source ~/.bashrc
```

Verify ADB:

```bash
adb version
```

Verify SDK command-line tools:

```bash
sdkmanager --version
```

The `cmdline-tools/latest` directory must exist for the second command to work. Adjust the path if a different command-line tools version or SDK location is used.

`ANDROID_HOME` is the recommended environment variable for identifying the Android SDK location. Older configurations may also use `ANDROID_SDK_ROOT`.

# 🗁 Android Virtual Device Manager

Android Virtual Device (AVD) Manager allows developers to create and manage virtual Android devices.

An AVD defines a simulated device configuration, including:

* Device profile.
* Android system image.
* API level.
* Screen resolution.
* RAM allocation.
* Storage configuration.
* Hardware characteristics.

To create an AVD:

1. Open Android Studio.
2. Select Tools.
3. Open Device Manager.
4. Click Add Device or Create Virtual Device.
5. Select a hardware profile.
6. Choose an Android system image.
7. Download the image if required.
8. Review configuration settings.
9. Finish creating the virtual device.

# 🗁 Android Emulator

The Android Emulator runs Android applications inside a virtual device.

It allows developers to test applications without requiring a physical Android device.

Important emulator features include:

* Virtual touchscreen.
* Device rotation.
* Location simulation.
* Network configuration.
* Battery simulation.
* Camera simulation.
* Screenshot capture.
* Device configuration testing.

Emulator performance depends on available system resources and hardware virtualization support.

# 🗁 Run an Android Application

To run an application using the Android Emulator:

1. Open an Android project.
2. Create or select an AVD.
3. Start the emulator.
4. Wait for Android to finish booting.
5. Select the emulator in the device selector.
6. Click the Run button.
7. Wait for the application to build and install.

Android Studio uses Gradle to build the application and ADB to install and launch it on the selected device.

# 🗁 Run an Application on a Physical Android Device

You can also run applications directly on an Android smartphone.

# 🗁 Enable Developer Options

1. Open the device Settings.
2. Navigate to About Phone.
3. Locate Build Number.
4. Tap Build Number repeatedly until Developer Options are enabled.
5. Authenticate if the device requests it.

The exact menu location may vary between Android versions and manufacturers.

# 🗁 Enable USB Debugging

1. Open Settings.
2. Navigate to Developer Options.
3. Enable USB Debugging.
4. Connect the device to the development computer using a USB cable.
5. Approve the computer's debugging authorization prompt on the device.

# 🗁 Verify Device Connection

Open a terminal:

```bash
adb devices
```

Example output:

```text
List of devices attached
R58M123456A    device
```

If the device appears as `unauthorized`, unlock the phone and approve the debugging authorization prompt.

On Linux, device access may require appropriate USB permissions and udev configuration.

# 🗁 Android Debug Bridge (ADB)

ADB is a command-line tool that allows communication between a development computer and an Android device or emulator.

ADB supports:

* Installing applications.
* Uninstalling applications.
* Launching shell commands.
* Transferring files.
* Viewing device logs.
* Debugging applications.
* Managing connected devices.

Important ADB commands:

**Check connected devices**

```bash
adb devices
```

**Install an APK**

```bash
adb install app-debug.apk
```

**Uninstall an application**

```bash
adb uninstall com.example.myapp
```

**Open an Android shell**

```bash
adb shell
```

**Restart ADB**

```bash
adb kill-server
adb start-server
```

**Copy a file to the device**

```bash
adb push example.txt /sdcard/Download/
```

**Copy a file from the device**

```bash
adb pull /sdcard/Download/example.txt .
```

**Restart the device**

```bash
adb reboot
```

# 🗁 Gradle Integration

Android Studio uses Gradle as its build automation system.

Gradle handles:

* Source compilation.
* Dependency resolution.
* Build variants.
* Resource processing.
* Application packaging.
* Test execution.
* Release builds.

Android projects commonly use the Android Gradle Plugin.

Gradle configuration can use Kotlin DSL or Groovy DSL.

**Kotlin DSL example**

```kotlin
plugins {
    id("com.android.application") version "8.13.0" apply false
    id("org.jetbrains.kotlin.android") version "2.2.0" apply false
}
```

The versions are illustrative and must be compatible with the installed Gradle version and Android Studio release. Newer project templates may use different plugin configurations, including Kotlin support through the Android Gradle Plugin.

# 🗁 Build an Android Project

Android Studio provides several ways to build an application.

Using the IDE:

1. Open the Build menu.
2. Select Make Project or the appropriate build action.
3. Wait for Gradle to complete the build.
4. Review the Build Output window.

Using the Gradle wrapper from a terminal:

**Linux and macOS**

```bash
./gradlew build
```

**Windows**

```powershell
.\gradlew.bat build
```

Build a debug APK:

```bash
./gradlew assembleDebug
```

Build a release APK:

```bash
./gradlew assembleRelease
```

Generate an Android App Bundle:

```bash
./gradlew bundleRelease
```

The generated artifacts are generally stored under the module's `build/outputs/` directory.

# 🗁 Android Debugger

The debugger allows developers to inspect application execution and identify problems.

Important debugging capabilities include:

* Breakpoints.
* Step Over.
* Step Into.
* Step Out.
* Variable inspection.
* Expression evaluation.
* Call stack inspection.
* Thread inspection.

To debug an application:

1. Open the source file.
2. Click the editor gutter to add a breakpoint.
3. Select the target device.
4. Click Debug.
5. Wait for the application to start.
6. Inspect execution when the breakpoint is reached.

# 🗁 Logcat

Logcat displays messages generated by Android applications and system components.

It is useful for diagnosing:

* Application crashes.
* Runtime exceptions.
* API errors.
* Lifecycle behavior.
* Debugging output.
* System events.

Example Kotlin logging:

```kotlin
import android.util.Log

Log.d("MainActivity", "Application started")
Log.i("MainActivity", "Loading application data")
Log.w("MainActivity", "Unexpected application state")
Log.e("MainActivity", "An error occurred")
```

Common Android log levels:

| Level | Meaning |
|---|---|
| Verbose | Detailed diagnostic information |
| Debug | Debugging information |
| Info | General informational messages |
| Warn | Potential problems |
| Error | Error conditions |
| Assert | Critical assertion failures |

Avoid logging passwords, authentication tokens, personal information, or other sensitive data.

# 🗁 Android Studio Profiler

Android Studio Profiler helps developers analyze application performance.

Important profiling categories include:

* CPU usage.
* Memory allocation.
* Network activity.
* Energy-related behavior.
* Application startup and runtime performance.

Profiling helps identify performance bottlenecks and inefficient resource usage.

# 🗁 Jetpack Compose Preview

Jetpack Compose Preview allows developers to inspect composable UI elements without repeatedly launching the entire application.

Example:

```kotlin
@Preview(showBackground = true)
@Composable
fun GreetingPreview() {
    Greeting()
}
```

Preview functionality helps developers:

* Inspect UI layouts.
* Review visual changes.
* Test different configurations.
* Compare themes.
* Improve UI development speed.

Preview support depends on the composable implementation and its dependencies.

# 🗁 Layout Editor

The Layout Editor provides a visual interface for editing XML-based Android layouts.

It supports:

* Drag-and-drop UI components.
* Constraint-based positioning.
* Layout preview.
* Attribute editing.
* Design and blueprint views.

The Layout Editor is primarily used with the traditional Android Views system.

# 🗁 Version Control Integration

Android Studio provides built-in Git integration.

Developers can use it to:

* Initialize repositories.
* Clone remote projects.
* Commit changes.
* Create branches.
* Merge branches.
* Resolve merge conflicts.
* Review file differences.
* Push and pull changes.

Useful Git commands:

```bash
git init

git status

git add .

git commit -m "Initial Android project"

git branch

git log --oneline
```

For larger development projects, use Git with a remote hosting service such as GitHub or GitLab.

# 🗁 Android Studio Plugins

Android Studio supports plugins that extend IDE functionality.

Plugins can provide:

* Additional language support.
* Code analysis.
* UI development utilities.
* Framework integrations.
* Productivity tools.
* Version control enhancements.

To manage plugins:

1. Open Settings.
2. Navigate to Plugins.
3. Search for a plugin.
4. Review its description and compatibility.
5. Install it if appropriate.
6. Restart the IDE when required.

Install plugins from trusted sources and verify compatibility with your Android Studio version.

# 🗁 Android Studio Settings

Android Studio provides settings for customizing the development environment.

Important settings include:

| Setting | Purpose |
|---|---|
| Appearance | Changes IDE appearance and theme |
| Editor | Configures editor behavior |
| Keymap | Configures keyboard shortcuts |
| Plugins | Manages extensions |
| Build Tools | Configures build-related settings |
| SDK Location | Specifies Android SDK location |
| Gradle | Configures Gradle behavior |
| Version Control | Configures Git and other supported systems |
| Code Style | Controls formatting rules |
| Inspections | Configures static code analysis |

On Windows and Linux, settings are generally accessible through File → Settings.

On macOS, use Android Studio → Settings or Preferences, depending on the release.

# 🗁 Common Android Studio Problems

# 🗁 Gradle Sync Failed

**Possible causes**

* Internet connectivity problems.
* Incompatible Gradle and Android Gradle Plugin versions.
* Missing dependencies.
* Incorrect repository configuration.
* Unsupported JDK version.

**Troubleshooting**

1. Review the Gradle error message.
2. Verify internet connectivity.
3. Check the Gradle and plugin compatibility.
4. Confirm the configured JDK.
5. Review repository declarations.
6. Retry Gradle synchronization.

# 🗁 Android SDK Not Found

**Possible causes**

* Incorrect SDK directory.
* Missing SDK components.
* Invalid local SDK configuration.

**Troubleshooting**

1. Open SDK Manager.
2. Verify the SDK location.
3. Install the required platform and tools.
4. Check `local.properties` if present.
5. Synchronize the project again.

Example `local.properties`:

```properties
sdk.dir=/home/username/Android/Sdk
```

Use the actual SDK directory for your operating system and account.

This file is machine-specific and should generally not be committed to a shared repository.

# 🗁 Emulator Is Slow

**Possible causes**

* Insufficient RAM.
* Disabled hardware virtualization.
* Incompatible emulator system image.
* Limited CPU resources.
* Heavy background processes.

**Troubleshooting**

1. Check hardware virtualization support.
2. Use a compatible system image.
3. Reduce emulator memory allocation if appropriate.
4. Close unnecessary applications.
5. Update emulator components.
6. Consider testing on a physical device.

# 🗁 ADB Device Not Detected

**Possible causes**

* USB debugging is disabled.
* Faulty USB cable.
* Missing Windows USB driver.
* Linux USB permission issues.
* Device authorization is pending.

**Troubleshooting**

```bash
adb kill-server
adb start-server
adb devices
```

Then verify the device's USB debugging settings and authorization prompt.

# 🗁 Application Build Failed

**Possible causes**

* Kotlin compilation errors.
* Incorrect dependency versions.
* Invalid Gradle configuration.
* Missing SDK components.
* Resource or manifest errors.

**Troubleshooting**

1. Open the Build Output window.
2. Identify the first relevant compilation or configuration error.
3. Inspect the affected file.
4. Verify dependency and plugin compatibility.
5. Rebuild the project.

# 🗁 Android Studio Best Practices

Follow these practices for an efficient and maintainable development environment:

* Use the latest stable Android Studio release appropriate for your project.
* Keep SDK components updated.
* Use the Gradle wrapper included in the project.
* Prefer Kotlin for new Android applications.
* Use version control from the beginning.
* Keep project dependencies organized.
* Avoid unnecessary IDE plugins.
* Use the debugger instead of relying only on log messages.
* Use profiling tools to investigate performance issues.
* Test on both emulators and physical devices.
* Avoid committing machine-specific configuration files.
* Keep signing credentials and secrets outside source control.
* Follow official Gradle and Android development compatibility requirements.

# 🗁 Practical Exercises

Practice the following tasks to become comfortable with Android Studio.

**Exercise 1: Install Android Studio**

* Download Android Studio.
* Install it on your operating system.
* Complete the initial setup.
* Verify that the IDE launches successfully.

**Exercise 2: Configure Android SDK**

* Open SDK Manager.
* Install an Android SDK platform.
* Install Platform Tools.
* Install Build Tools.
* Verify the SDK directory.

**Exercise 3: Create Your First Project**

* Create a Kotlin Android project.
* Select an appropriate activity template.
* Configure the application name and package.
* Wait for Gradle synchronization.
* Explore the generated project structure.

**Exercise 4: Run an Application**

* Create an Android Virtual Device.
* Start the emulator.
* Run the application.
* Verify that the application launches.

**Exercise 5: Use ADB**

* Connect a physical Android device.
* Enable USB debugging.
* Run `adb devices`.
* Install a debug APK.
* Inspect device logs.

**Exercise 6: Debug an Application**

* Add a breakpoint.
* Start the debugger.
* Inspect variable values.
* Step through application execution.
* Review Logcat output.

**Exercise 7: Build an Application**

* Build the project.
* Generate a debug APK.
* Locate the generated artifact.
* Generate a release build.

# 🗁 Official Documentation

* [Android Studio](https://developer.android.com/studio)
* [Install Android Studio](https://developer.android.com/studio/install)
* [Android Studio User Guide](https://developer.android.com/studio/intro)
* [Android SDK Manager](https://developer.android.com/tools/sdkmanager)
* [Android Emulator](https://developer.android.com/studio/run/emulator)
* [Android Debug Bridge](https://developer.android.com/tools/adb)
* [Gradle Build System](https://developer.android.com/build)
* [Android Studio Debugger](https://developer.android.com/studio/debug)
* [Android Studio Profiler](https://developer.android.com/studio/profile)

# 🗁 Final Notes

Android Studio is the central development environment for modern Android application engineering.

Understanding project creation, SDK configuration, Gradle integration, emulator management, debugging, and profiling provides the practical foundation required for Android development.

After configuring Android Studio and successfully running your first application, the next step is to understand how Android projects are organized, including modules, source sets, resources, manifests, and build configuration.
