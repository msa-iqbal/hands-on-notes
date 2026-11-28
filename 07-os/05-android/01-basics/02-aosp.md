# Android Open Source Project (AOSP)

The Android Open Source Project (AOSP) is the publicly available source code and development platform for Android.

It provides the foundational software components required to build an Android operating system, including the Linux kernel integration, Android framework, Android Runtime, native libraries, system services, and core applications.

Device manufacturers, developers, and organizations can use AOSP to build customized Android operating systems for smartphones, tablets, embedded devices, and other hardware platforms.

# 🗁 What Is AOSP?

AOSP is the open-source foundation of Android.

It contains the core Android platform implementation and development infrastructure.

Major components include:

* Android framework.
* Android Runtime (ART).
* Native system libraries.
* System services.
* Hardware abstraction interfaces.
* Build system.
* Core Android applications.
* Security and permission mechanisms.
* System utilities and command-line tools.

AOSP provides the source code, but a complete commercial Android device may include additional proprietary software.

# 🗁 AOSP Architecture

AOSP follows the layered architecture of the Android platform.

```mermaid
flowchart TB
    A["Android Applications"]
    A1["System Apps"]
    A2["Third-Party Apps"]

    B["Android Framework"]
    B1["System Services"]
    B2["Java APIs"]

    C["Android Runtime and Libraries"]
    C1["ART"]
    C2["Native Libraries"]

    D["Hardware Abstraction Layer"]
    D1["Camera"]
    D2["Audio"]
    D3["Graphics"]
    D4["Sensors"]

    E["Linux Kernel"]
    E1["Drivers"]
    E2["Memory"]
    E3["Process"]
    E4["Security"]

    F["Hardware"]

    A --> A1
    A --> A2
    A --> B

    B --> B1
    B --> B2
    B --> C

    C --> C1
    C --> C2
    C --> D

    D --> D1
    D --> D2
    D --> D3
    D --> D4
    D --> E

    E --> E1
    E --> E2
    E --> E3
    E --> E4
    E --> F
```

Each layer provides functionality to the components above it.

# 🗁 AOSP and Commercial Android

AOSP and commercial Android distributions are related but are not identical.

AOSP provides the open-source Android platform. Device manufacturers and software vendors can extend it with additional applications, drivers, services, and proprietary components.

| Component | AOSP | Commercial Android Device |
|---|---|---|
| Android framework | Included | Included |
| Android Runtime | Included | Included |
| Core system services | Included | Included |
| Linux kernel integration | Included | Included |
| Device-specific drivers | Hardware-dependent | Hardware-dependent |
| Google Mobile Services | Not included | May be included |
| Google Play Store | Not included | May be included |
| Manufacturer applications | Not generally included | May be included |
| Proprietary firmware | Not generally included | May be included |

Google Mobile Services (GMS) is a proprietary collection of Google applications and services.

It is separate from AOSP and is available to device manufacturers under Google's licensing and compatibility requirements.

# 🗁 AOSP Source Code

AOSP source code is organized into multiple repositories.

The source tree contains platform components, build tools, applications, libraries, and device-specific configurations.

A simplified directory structure:

```text
android/
|
+-- art/
|   |
|   +-- runtime/
|   +-- compiler/
|   +-- libdexfile/
|
+-- bionic/
|
+-- bootable/
|
+-- build/
|
+-- frameworks/
|   |
|   +-- base/
|   +-- native/
|   +-- av/
|
+-- hardware/
|
+-- packages/
|   |
|   +-- apps/
|   +-- modules/
|
+-- system/
|   |
|   +-- core/
|   +-- security/
|   +-- netd/
|
+-- external/
|
+-- device/
|
+-- vendor/
|
+-- kernel/
|
+-- tools/
|
+-- prebuilts/
```

This is an illustrative structure. Actual repositories and directories vary across Android releases and source manifests.

# 🗁 Important AOSP Directories

| Directory | Purpose |
|---|---|
| `art/` | Android Runtime implementation |
| `bionic/` | Android C library and dynamic linker |
| `bootable/` | Boot-related components |
| `build/` | Build system and configuration |
| `frameworks/` | Android framework and native framework code |
| `hardware/` | Hardware-related interfaces and components |
| `packages/` | Applications and platform packages |
| `system/` | Core system components and utilities |
| `external/` | Imported open-source projects |
| `device/` | Device-specific configuration |
| `vendor/` | Vendor-specific components |
| `kernel/` | Kernel source or related integration, depending on the checkout |
| `prebuilts/` | Prebuilt development tools and artifacts |
| `tools/` | Development and build utilities |

# 🗁 Android Source Repository

AOSP source code is hosted through Google's Android source infrastructure.

Official resources:

* Android Open Source Project: <https://source.android.com/>
* AOSP source repositories: <https://android.googlesource.com/>
* Android platform source code: <https://android.googlesource.com/platform/manifest>

The source repositories use Git and are organized around a manifest describing the projects and their revisions.

# 🗁 Repo Tool

AOSP uses the `repo` tool to manage its large collection of Git repositories.

Repo is a Python-based tool developed to simplify multi-repository source management.

Git manages individual repositories, while Repo coordinates the complete Android source tree.

Common Repo operations:

| Command | Purpose |
|---|---|
| `repo init` | Initialize a source checkout |
| `repo sync` | Synchronize source repositories |
| `repo start` | Create a development branch |
| `repo status` | Show repository status |
| `repo upload` | Upload changes for code review |
| `repo forall` | Execute a command across projects |
| `repo manifest` | Display the current manifest |

# 🗁 Preparing an AOSP Build Environment

Building Android requires a Linux development environment with suitable hardware resources and development packages.

AOSP builds are generally performed on supported 64-bit Linux distributions.

Typical requirements include:

* A supported Linux host.
* A large amount of available disk space.
* Sufficient RAM.
* A multi-core processor.
* Git.
* Python.
* Java Development Kit appropriate for the selected Android release.
* Required build utilities and libraries.

The exact requirements depend on the Android release and build target.

For current requirements, consult the official build documentation:

<https://source.android.com/docs/setup/start/requirements>

# 🗁 Installing Repo

Install the Repo launcher according to the official AOSP instructions.

A common installation approach on Linux:

```bash
mkdir -p ~/bin

curl -o ~/bin/repo \
  https://storage.googleapis.com/git-repo-downloads/repo

chmod a+x ~/bin/repo

export PATH="$HOME/bin:$PATH"
```

Verify the installation:

```bash
repo version
```

For persistent PATH configuration, add the following to the shell configuration file:

```bash
export PATH="$HOME/bin:$PATH"
```

# 🗁 Downloading AOSP Source Code

Create a working directory:

```bash
mkdir -p ~/android/aosp
cd ~/android/aosp
```

Initialize the source checkout using a release branch or manifest tag supported by the selected build instructions.

Example:

```bash
repo init \
  -u https://android.googlesource.com/platform/manifest \
  -b android-latest-release
```

Synchronize the source:

```bash
repo sync -c -j8
```

Explanation:

* `-c` fetches the current branch where supported by the manifest.
* `-j8` enables parallel synchronization using eight jobs.

The required synchronization time and disk usage depend on the selected Android version and network connection.

# 🗁 Understanding AOSP Build Targets

AOSP supports different build targets for different device configurations.

A build target commonly combines:

* Product name.
* Release configuration.
* Build variant.

Common build variants:

| Variant | Purpose |
|---|---|
| `user` | Production-oriented build |
| `userdebug` | Debug-capable build with additional development functionality |
| `eng` | Engineering build for development and testing |

Select a build target:

```bash
source build/envsetup.sh
lunch
```

Choose an available target from the displayed list.

The exact target names depend on the checked-out source release and available device configurations.

# 🗁 Building AOSP

After selecting a valid build target, compile the source:

```bash
m
```

The `m` command invokes the Android build system.

Useful build commands:

```bash
# Build the complete selected target
m

# Build a specific module
m framework

# Build using parallel jobs
m -j8

# Display build help
m --help
```

Build output is generally generated under:

```text
out/
```

The exact output artifacts depend on the product and build configuration.

# 🗁 Android Build System

Modern Android builds use Soong as the primary build system, with Ninja executing build actions.

Important components include:

| Component | Purpose |
|---|---|
| Soong | Android build system |
| Blueprint | Build configuration language |
| `Android.bp` | Module and build definitions |
| Ninja | Build execution engine |
| Kati | Makefile compatibility and conversion |
| Make | Legacy and compatibility build interfaces |

AOSP projects commonly contain `Android.bp` files describing build modules.

Example:

```text
my-module/
|
+-- Android.bp
|
+-- src/
|   |
|   +-- Main.java
|
+-- include/
```

A simplified Blueprint example:

```bp
cc_library_shared {
    name: "libexample",
    srcs: [
        "example.cpp",
    ],
    shared_libs: [
        "liblog",
    ],
}
```

Actual module properties depend on the module type and Android build-system version.

# 🗁 AOSP Device Configuration

AOSP needs device-specific configuration to build software for particular hardware.

Device configuration can include:

* Board configuration.
* Product definitions.
* Kernel configuration.
* Device-specific packages.
* Hardware interface implementations.
* Partition definitions.
* Security policies.
* Init configuration.
* Proprietary vendor components.

Important source directories include:

```text
device/
vendor/
kernel/
hardware/
```

A generic AOSP checkout does not automatically provide all the proprietary components required by every commercial device.

# 🗁 AOSP and Device Compatibility

Android devices need to satisfy platform compatibility requirements to participate in the Android ecosystem.

Important concepts include:

**Compatibility Definition Document (CDD)**

Defines requirements that devices must satisfy to be considered compatible with a particular Android version.

**Compatibility Test Suite (CTS)**

Tests compatibility between device implementations and Android platform requirements.

**Vendor Test Suite (VTS)**

Tests vendor implementations and interactions with Android's vendor interfaces.

**Google Mobile Services licensing**

Devices seeking access to Google's proprietary mobile services must meet applicable requirements and licensing conditions.

These mechanisms help maintain consistency across devices from different manufacturers.

# 🗁 AOSP Development Workflow

A typical AOSP development workflow:

```mermaid
flowchart TB
    A[Initialize Repository] --> B[Synchronize Source Code]
    B --> C[Inspect Source Modules]
    C --> D[Configure Build Environment]
    D --> E[Select Build Target]
    E --> F[Modify Source Code]
    F --> G[Build Android]
    G --> H[Test on Emulator or Device]
    H --> I[Analyze Logs and Failures]
    I --> J[Commit Changes]
```

Developers can work on individual modules instead of rebuilding the entire platform for every change.

# 🗁 AOSP Use Cases

AOSP is used in many different environments.

**Custom Android distributions**

Organizations can create customized Android operating systems with their own system applications, interface, and configuration.

**Embedded systems**

AOSP can be adapted for dedicated devices such as kiosks, industrial terminals, and specialized hardware.

**Automotive systems**

Android Automotive OS provides an Android-based platform designed for in-vehicle infotainment systems.

**Research and development**

Developers can inspect platform internals, modify system services, and experiment with operating system behavior.

**Device manufacturing**

Manufacturers can integrate Android with their hardware and create product-specific system images.

# 🗁 AOSP vs Android SDK vs Android NDK

These technologies serve different purposes.

| Technology | Main Purpose |
|---|---|
| AOSP | Build and modify the Android operating system |
| Android SDK | Develop Android applications using supported platform APIs |
| Android NDK | Develop native Android application components using C and C++ |
| Android Studio | Integrated development environment for Android applications |
| Repo | Manage the multi-repository AOSP source checkout |

Application developers generally use the Android SDK and Android Studio.

Platform developers use AOSP and its build infrastructure.

# 🗁 Summary

AOSP is the open-source foundation of the Android operating system.

It contains the platform source code, framework, runtime, native libraries, system services, and build infrastructure.

Repo coordinates the many Git repositories, Soong and Ninja provide the build infrastructure, and device-specific configurations allow Android to be adapted to different hardware.

Understanding AOSP provides the foundation for studying Android platform development, system customization, device integration, and operating system internals.
