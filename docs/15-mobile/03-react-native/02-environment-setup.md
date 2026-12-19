# React Native Environment Setup

Setting up a React Native development environment involves installing the required programming languages, development tools, platform SDKs, package managers, and build utilities.

A properly configured environment allows developers to create, run, debug, and build React Native applications for Android and iOS.

There are two primary development approaches:

* **Expo:** A framework that simplifies React Native development and provides managed tooling.
* **React Native Community CLI:** A development approach that provides direct control over native Android and iOS projects.

The appropriate setup depends on project requirements, native development needs, and the target platforms.

# 🗁 Development Environment Overview

A React Native development environment typically includes the following tools:

| Tool | Purpose |
|---|---|
| Node.js | JavaScript runtime for development tools |
| npm | JavaScript package manager |
| Yarn | Alternative JavaScript package manager |
| Git | Version control |
| Visual Studio Code | Source code editor |
| Android Studio | Android SDK and emulator management |
| Android SDK | Android development platform |
| JDK | Java development tools required by Android builds |
| Xcode | iOS development tools on macOS |
| CocoaPods | Dependency management for iOS native projects |
| Expo CLI / Expo tooling | Expo project development |
| React Native Community CLI | Native React Native project creation and commands |

**Environment architecture:**

```mermaid
flowchart TD
    A["Developer Workstation"] --> B["Node.js"]
    A --> C["Code Editor"]
    A --> D["Git"]
    B --> E["React Native Project"]
    E --> F["Expo Tooling"]
    E --> G["Community CLI"]
    G --> H["Android Studio / Android SDK"]
    G --> I["Xcode / iOS SDK"]
    H --> J["Android Emulator / Device"]
    I --> K["iOS Simulator / Device"]
    F --> J
    F --> K
```

# 🗁 System Requirements

The development environment depends on the operating system and the chosen workflow.

| Operating System | Android Development | iOS Development |
|---|---|---|
| Windows | Supported | Not supported locally with Xcode |
| Linux | Supported | Not supported locally with Xcode |
| macOS | Supported | Supported |

**Important considerations:**

* Android development is possible on Windows, Linux, and macOS.
* Local iOS development requires macOS and Xcode.
* An iOS Simulator requires Xcode.
* Physical Android devices can be used for testing.
* Expo development can simplify device testing, but native builds still require the appropriate platform tooling.
* A physical iPhone can be used with compatible Expo development workflows without installing Xcode locally, although local iOS native builds require macOS.

# 🗁 Installing Node.js

Node.js provides the JavaScript runtime required by React Native development tools and many project dependencies.

Download Node.js from:

<https://nodejs.org/>

Choose an appropriate supported LTS release.

**Verify installation:**

```bash
node --version
npm --version
```

Example output:

```text
v22.x.x
10.x.x
```

The exact versions depend on the installed release.

**Understanding the commands:**

| Command | Purpose |
|---|---|
| `node --version` | Displays Node.js version |
| `npm --version` | Displays npm version |
| `npm install` | Installs project dependencies |
| `npm update` | Updates dependencies within package constraints |
| `npm run` | Executes package scripts |
| `npx` | Executes locally or remotely available npm packages |

# 🗁 Installing Node.js on Ubuntu

Node.js can be installed through the official Ubuntu package repositories, NodeSource, or a version manager.

For development environments requiring multiple Node.js versions, a version manager is often useful.

**Install through Ubuntu repositories:**

```bash
sudo apt update
sudo apt install nodejs npm
```

Verify:

```bash
node --version
npm --version
```

**Using Node Version Manager (NVM):**

NVM allows developers to install and switch between Node.js versions.

Install NVM by following its official installation instructions:

<https://github.com/nvm-sh/nvm>

After installation, reload the shell configuration or open a new terminal.

Install the latest available LTS version:

```bash
nvm install --lts
```

Activate it:

```bash
nvm use --lts
```

Verify:

```bash
node --version
npm --version
```

List installed versions:

```bash
nvm ls
```

List available remote versions:

```bash
nvm ls-remote
```

# 🗁 Installing Git

Git is used to manage application source code and collaborate with other developers.

Download Git:

<https://git-scm.com/>

**Install on Ubuntu:**

```bash
sudo apt update
sudo apt install git
```

**Verify installation:**

```bash
git --version
```

Configure your Git identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Verify configuration:

```bash
git config --global --list
```

# 🗁 Installing a Code Editor

Visual Studio Code is a popular editor for React Native development.

Download:

<https://code.visualstudio.com/>

**Recommended extensions:**

| Extension | Purpose |
|---|---|
| ESLint | JavaScript and TypeScript linting |
| Prettier | Code formatting |
| React Native Tools | React Native debugging support |
| Expo Tools | Expo development support |
| Error Lens | Inline diagnostic information |
| GitLens | Git integration |
| TypeScript and JavaScript Language Features | TypeScript and JavaScript language support |

Extensions are optional tools. Install only those that improve the development workflow.

# 🗁 Choosing a React Native Development Workflow

React Native supports different development workflows.

**Expo:**

Expo provides a framework and development tooling built around React Native.

It simplifies application creation, development, testing, and native project configuration.

Common characteristics:

* Simplified project initialization.
* Development server and tooling.
* Expo Go for compatible development scenarios.
* Development builds for custom native dependencies.
* Expo Application Services (EAS) for cloud-based builds and submission workflows.
* Config plugins for native configuration.
* Support for native modules through compatible development builds.

**React Native Community CLI:**

The Community CLI provides direct access to native Android and iOS project files.

Common characteristics:

* Native project configuration.
* Direct Android Gradle configuration.
* Direct iOS Xcode configuration.
* Native module integration.
* Greater control over platform-specific implementation.
* Ability to modify native application code directly.

**Comparison:**

| Feature | Expo | Community CLI |
|---|---|---|
| Project Setup | Simplified | More manual configuration |
| Native Project Access | Available through prebuild or native projects | Direct |
| Expo Go | Supported for compatible projects | Not applicable |
| Native Modules | Supported | Supported |
| Android Development | Supported | Supported |
| iOS Development | Supported | Supported |
| Build Options | Local and EAS workflows | Native build tooling |
| Configuration | Expo configuration and config plugins | Native project files |
| Best Fit | Many cross-platform applications | Direct native customization |

Expo and Community CLI are not mutually exclusive technologies. Expo modules and tooling can also be used in projects with native Android and iOS directories.

# 🗁 Creating an Expo Project

Expo is a convenient starting point for most React Native applications.

**Create a project:**

```bash
npx create-expo-app@latest MyMobileApp
```

Navigate to the project:

```bash
cd MyMobileApp
```

Start the development server:

```bash
npx expo start
```

The development server displays a QR code and available development options.

**Run on Android:**

```bash
npx expo start --android
```

**Run on iOS:**

```bash
npx expo start --ios
```

The iOS Simulator requires macOS and Xcode.

**Run on the web, when supported:**

```bash
npx expo start --web
```

Web support depends on the project's dependencies and configuration.

# 🗁 Understanding Expo Go

Expo Go is a mobile application that allows developers to run compatible Expo projects on physical devices.

It connects to the local development server and loads the application.

**Basic workflow:**

```mermaid
flowchart TD
    A["Create Expo Project"] --> B["Start Development Server"]
    B --> C["Display QR Code"]
    C --> D["Install Expo Go"]
    D --> E["Scan QR Code"]
    E --> F["Load Application"]
    F --> G["Edit Source Code"]
    G --> H["Fast Refresh"]
    H --> F
```

**Expo Go characteristics:**

* Quick application testing.
* Physical-device development.
* Fast Refresh support.
* No need to create a custom native development build for supported functionality.
* Limited to native modules included in the Expo Go application.

When a project requires native modules not included in Expo Go, use a development build instead.

# 🗁 Creating an Expo Development Build

A development build is a customized native application containing the native dependencies required by a project.

It provides more flexibility than Expo Go.

Install the development client:

```bash
npx expo install expo-dev-client
```

Create a development build using the appropriate platform tooling.

For Android:

```bash
npx expo run:android
```

For iOS on macOS:

```bash
npx expo run:ios
```

These commands build and install the native application locally.

For cloud-based builds, Expo Application Services can be used.

Official documentation:

<https://docs.expo.dev/develop/development-builds/introduction/>

# 🗁 Creating a React Native Community CLI Project

The Community CLI is suitable when direct access to native projects is required.

Create a project:

```bash
npx @react-native-community/cli@latest init MyMobileApp
```

Navigate to the project:

```bash
cd MyMobileApp
```

Start Metro:

```bash
npm start
```

Open another terminal and run Android:

```bash
npm run android
```

For iOS on macOS:

```bash
npm run ios
```

**Important:**

* Community CLI project creation requires the relevant Node.js environment.
* Android builds require a configured Android development environment.
* iOS builds require macOS and Xcode.
* Follow the React Native documentation for version-specific dependencies and supported tool versions.

Official documentation:

<https://reactnative.dev/docs/getting-started-without-a-framework>

# 🗁 Android Studio Installation

Android Studio provides the Android development environment required to build and test React Native applications locally.

Download:

<https://developer.android.com/studio>

**Installation steps:**

1. Download Android Studio.
2. Install the application.
3. Launch Android Studio.
4. Complete the setup wizard.
5. Install the recommended Android SDK components.
6. Configure Android SDK paths.
7. Create an Android Virtual Device.
8. Verify the SDK installation.

**Important Android SDK components:**

| Component | Purpose |
|---|---|
| Android SDK Platform | Provides APIs for a selected Android version |
| Android SDK Build-Tools | Provides tools for compiling Android applications |
| Android SDK Platform-Tools | Provides tools such as ADB |
| Android Emulator | Runs virtual Android devices |
| Android SDK Command-line Tools | Provides SDK management commands |
| Android Emulator Hypervisor Driver or platform virtualization support | Improves emulator execution where supported |

Install the SDK versions required by the React Native project and its Gradle configuration.

# 🗁 Configuring Android SDK Environment Variables

React Native Android builds require access to the Android SDK.

The SDK is commonly installed in the following locations:

**Windows:**

```text
%LOCALAPPDATA%\Android\Sdk
```

**Linux:**

```text
$HOME/Android/Sdk
```

**macOS:**

```text
$HOME/Library/Android/sdk
```

The actual location may differ depending on the installation.

**Linux environment configuration:**

Add the following lines to `~/.bashrc` or the configuration file used by your shell.

```bash
export ANDROID_HOME="$HOME/Android/Sdk"

export PATH="$PATH:$ANDROID_HOME/emulator"
export PATH="$PATH:$ANDROID_HOME/platform-tools"
export PATH="$PATH:$ANDROID_HOME/cmdline-tools/latest/bin"
```

Reload the shell configuration:

```bash
source ~/.bashrc
```

Verify:

```bash
echo "$ANDROID_HOME"
adb version
```

Check available SDK packages:

```bash
sdkmanager --list
```

If `sdkmanager` is not found, verify that Android SDK Command-line Tools are installed and that the configured path matches their actual installation directory.

# 🗁 Installing Java Development Kit

Android builds use Java-based tooling, including Gradle and the Android Gradle Plugin.

A compatible JDK is required.

The required JDK version depends on the React Native version, Android Gradle Plugin, and project configuration.

For many current React Native Android projects, JDK 17 is commonly used.

**Install OpenJDK 17 on Ubuntu:**

```bash
sudo apt update
sudo apt install openjdk-17-jdk
```

Verify:

```bash
java --version
javac --version
```

Check the Java installation path:

```bash
readlink -f "$(which java)"
```

Set `JAVA_HOME` if necessary.

Example for a typical Ubuntu installation:

```bash
export JAVA_HOME="/usr/lib/jvm/java-17-openjdk-amd64"
export PATH="$JAVA_HOME/bin:$PATH"
```

Add these settings to the shell configuration file when permanent configuration is required.

**Important:** Do not assume every React Native project requires the same JDK version. Follow the requirements of the project's Android Gradle Plugin and Gradle wrapper.

# 🗁 Android Debug Bridge (ADB)

ADB is a command-line utility that communicates with Android devices and emulators.

It is included in Android SDK Platform-Tools.

**Check ADB version:**

```bash
adb version
```

List connected devices:

```bash
adb devices
```

Start the ADB server:

```bash
adb start-server
```

Stop the ADB server:

```bash
adb kill-server
```

Restart the ADB server:

```bash
adb kill-server
adb start-server
```

**Common ADB commands:**

| Command | Purpose |
|---|---|
| `adb devices` | Lists connected devices |
| `adb shell` | Opens a device shell |
| `adb install app.apk` | Installs an APK |
| `adb uninstall package.name` | Uninstalls an application |
| `adb logcat` | Displays Android system and application logs |
| `adb reboot` | Reboots the connected device |
| `adb forward` | Forwards a local port to a device port |
| `adb reverse` | Forwards a device port to a local port |

# 🗁 Creating an Android Virtual Device

An Android Virtual Device (AVD) is a configurable Android emulator profile.

It allows developers to test applications without using a physical device.

**Creation steps:**

1. Open Android Studio.
2. Open Device Manager.
3. Select Create Virtual Device.
4. Choose a hardware profile.
5. Select a compatible Android system image.
6. Configure device settings.
7. Finish the setup.
8. Start the emulator.

**Emulator workflow:**

```mermaid
flowchart TD
    A["Android Studio"] --> B["Device Manager"]
    B --> C["Create Virtual Device"]
    C --> D["Choose Hardware Profile"]
    D --> E["Select Android System Image"]
    E --> F["Configure AVD"]
    F --> G["Start Emulator"]
    G --> H["Install React Native Application"]
```

**Start the emulator from the terminal:**

List available virtual devices:

```bash
emulator -list-avds
```

Start a device:

```bash
emulator -avd Pixel_8_API_35
```

Replace the example AVD name with the actual device name.

# 🗁 Running an Application on a Physical Android Device

A physical Android device can be used for development and testing.

**Enable developer options:**

1. Open Android Settings.
2. Open About Phone.
3. Locate Build Number.
4. Tap Build Number repeatedly until developer options are enabled.
5. Return to Settings.
6. Open Developer Options.
7. Enable USB Debugging.

The exact menu names can vary by Android manufacturer.

**Connect the device:**

Connect the device through USB and authorize the debugging prompt.

Check the connection:

```bash
adb devices
```

Expected device status:

```text
List of devices attached
XXXXXXXX    device
```

If the device shows `unauthorized`, unlock the phone and approve the debugging authorization request.

**Run the application:**

```bash
npm run android
```

For an Expo project:

```bash
npx expo run:android
```

Alternatively, use the development server workflow appropriate to the project.

# 🗁 Installing Xcode

Xcode is Apple's development environment for building and testing iOS applications.

It is available only on macOS.

Download Xcode through the Mac App Store or Apple's developer resources.

<https://developer.apple.com/xcode/>

**Installation steps:**

1. Open the Mac App Store.
2. Search for Xcode.
3. Download and install it.
4. Launch Xcode.
5. Complete additional component installation.
6. Accept the license agreement.
7. Verify the command-line tools configuration.

**Verify Xcode:**

```bash
xcodebuild -version
```

Check the selected developer directory:

```bash
xcode-select -p
```

Set the active Xcode installation when necessary:

```bash
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
```

Accept the license:

```bash
sudo xcodebuild -license accept
```

# 🗁 Installing CocoaPods

CocoaPods is a dependency manager used by many iOS projects.

It manages native iOS libraries and dependencies.

Official website:

<https://cocoapods.org/>

Install using the recommended method for the development environment.

A common RubyGems installation command is:

```bash
sudo gem install cocoapods
```

Verify:

```bash
pod --version
```

Navigate to the iOS project directory:

```bash
cd ios
```

Install dependencies:

```bash
pod install
```

Return to the project root:

```bash
cd ..
```

**Important:**

* CocoaPods is relevant to iOS native projects.
* Expo projects may use CocoaPods during native project generation or local iOS builds.
* Native dependencies and Ruby environment configuration can affect installation.
* Follow the project's instructions when using Bundler or a project-specific Ruby setup.

# 🗁 Starting Metro Bundler

Metro is the JavaScript bundler used by React Native.

It serves application JavaScript during development and supports features such as Fast Refresh.

**Start Metro in a Community CLI project:**

```bash
npm start
```

**Start Metro through Expo:**

```bash
npx expo start
```

Metro typically runs on port `8081` in a standard React Native Community CLI development environment.

**Metro workflow:**

```mermaid
flowchart TD
    A["React Native Source Code"] --> B["Metro"]
    B --> C["Resolve Dependencies"]
    C --> D["Transform JavaScript / TypeScript"]
    D --> E["Create Development Bundle"]
    E --> F["Serve Bundle"]
    F --> G["Android / iOS Application"]
    G --> H["Fast Refresh"]
```

# 🗁 Running the First React Native Application

After configuring the required tools, create and run a basic application.

**Using Expo:**

```bash
npx create-expo-app@latest MyMobileApp
cd MyMobileApp
npx expo start
```

**Using Community CLI:**

```bash
npx @react-native-community/cli@latest init MyMobileApp
cd MyMobileApp
```

Open one terminal for Metro:

```bash
npm start
```

Open another terminal for Android:

```bash
npm run android
```

**Expected result:**

The application should launch on the selected Android emulator or connected physical device.

# 🗁 Verifying the Development Environment

Use the following commands to check the installed tools.

| Tool | Verification Command |
|---|---|
| Node.js | `node --version` |
| npm | `npm --version` |
| Git | `git --version` |
| Java | `java --version` |
| Java Compiler | `javac --version` |
| Android Debug Bridge | `adb version` |
| Android Emulator | `emulator -version` |
| Android SDK Manager | `sdkmanager --version` |
| Gradle Wrapper | `./gradlew --version` |
| Xcode | `xcodebuild -version` |
| CocoaPods | `pod --version` |
| Expo | `npx expo --version` |

The commands for Android and iOS tools must be run on a machine where the corresponding platform tools are installed.

# 🗁 Common Environment Setup Problems

**Node.js command not found**

Possible causes:

* Node.js is not installed.
* The executable directory is missing from `PATH`.
* The shell configuration has not been reloaded.

Check:

```bash
which node
echo "$PATH"
```

**Android SDK not found**

Possible causes:

* Incorrect `ANDROID_HOME`.
* Android SDK is installed in another directory.
* SDK components are missing.
* Environment variables have not been reloaded.

Check:

```bash
echo "$ANDROID_HOME"
ls "$ANDROID_HOME"
```

**ADB command not found**

Check whether Platform-Tools are installed:

```bash
ls "$ANDROID_HOME/platform-tools"
```

Add the directory to `PATH` if necessary.

**Java version mismatch**

Check:

```bash
java --version
echo "$JAVA_HOME"
```

Use the JDK version compatible with the project's Gradle and Android Gradle Plugin versions.

**Android emulator does not start**

Possible causes:

* Hardware virtualization is disabled or unavailable.
* The emulator system image is missing.
* Insufficient system resources.
* Emulator configuration problems.

Check available virtual devices:

```bash
emulator -list-avds
```

**Android device is not detected**

Check:

```bash
adb devices
```

Possible causes:

* USB debugging is disabled.
* Device authorization has not been approved.
* USB cable does not support data transfer.
* Linux USB permissions or device rules are missing.

**Metro connection problems**

Try restarting Metro with a clean cache:

```bash
npx react-native start --reset-cache
```

For Expo:

```bash
npx expo start --clear
```

If a physical device cannot reach the development server, verify that both devices are connected to a reachable network and that firewall settings allow the connection.

**CocoaPods installation problems**

Check:

```bash
pod --version
```

Then inspect the project's Ruby and CocoaPods configuration. Follow the dependency installation instructions for that project.

# 🗁 Environment Setup Best Practices

* Use a supported Node.js LTS release.
* Use a Node.js version manager when maintaining multiple projects.
* Install Android SDK components through Android Studio or the official SDK tools.
* Keep `ANDROID_HOME` and `PATH` correctly configured.
* Use a JDK compatible with the project's Gradle configuration.
* Use Xcode versions compatible with the selected React Native version.
* Keep CocoaPods dependencies consistent.
* Use Git from the beginning of a project.
* Keep development tools and dependencies documented.
* Avoid unnecessary global npm package installations.
* Prefer project-local CLI tools through `npx` or package scripts.
* Test on both emulators and physical devices.
* Follow official version-specific setup instructions.

# 🗁 Practical Exercises

**Exercise 1: Install the Development Tools**

Install and verify:

* Node.js.
* npm.
* Git.
* Visual Studio Code.

**Exercise 2: Configure Android Development**

Install:

* Android Studio.
* Android SDK.
* Android SDK Platform-Tools.
* Android Emulator.
* A compatible JDK.

Verify the configuration using command-line tools.

**Exercise 3: Create an Android Virtual Device**

Create an emulator and verify that it appears in:

```bash
adb devices
```

**Exercise 4: Create an Expo Application**

Create a new Expo project and run it on a physical Android device using Expo Go.

**Exercise 5: Create a Community CLI Application**

Create a React Native project and run it on an Android emulator.

**Exercise 6: Configure iOS Development**

On macOS, install Xcode and CocoaPods, then prepare an iOS simulator and build environment.

# 🗁 Official Documentation and Resources

* [React Native Environment Setup](https://reactnative.dev/docs/set-up-your-environment)
* [React Native Community CLI](https://reactnative.dev/docs/getting-started-without-a-framework)
* [Expo Documentation](https://docs.expo.dev/)
* [Expo Development Builds](https://docs.expo.dev/develop/development-builds/introduction/)
* [Node.js](https://nodejs.org/)
* [Git Documentation](https://git-scm.com/doc)
* [Visual Studio Code](https://code.visualstudio.com/)
* [Android Studio](https://developer.android.com/studio)
* [Android SDK](https://developer.android.com/tools)
* [Android Debug Bridge](https://developer.android.com/tools/adb)
* [Java Development Kit](https://openjdk.org/)
* [Xcode](https://developer.apple.com/xcode/)
* [CocoaPods](https://cocoapods.org/)

# 🗁 Key Takeaways

* React Native development requires a correctly configured JavaScript environment.
* Node.js and npm are essential development tools.
* Expo and Community CLI provide different development workflows.
* Android development requires Android SDK tools and a compatible JDK.
* Local iOS development requires macOS, Xcode, and the appropriate native dependencies.
* ADB manages communication with Android devices and emulators.
* Metro bundles JavaScript application code.
* Expo Go is suitable for projects using its supported native capabilities.
* Development builds support custom native dependencies.
* A verified environment reduces configuration problems during application development.
