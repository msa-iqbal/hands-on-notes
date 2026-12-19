# GNOME Extensions

GNOME Extensions are small software components that customize or extend the functionality of the GNOME desktop environment.

They allow users to modify the desktop experience without replacing GNOME Shell or installing an entirely different desktop environment.

Extensions can introduce new desktop features, change existing behavior, improve productivity, and customize the user interface.

Examples include:

* Adding a clipboard manager.
* Displaying system resource information in the top bar.
* Customizing the application dock.
* Adding window tiling functionality.
* Changing the appearance of GNOME Shell.
* Managing workspace behavior.
* Adding additional system indicators.

GNOME Extensions are one of the most important customization mechanisms in the GNOME ecosystem.

# 🗁 Learning Objectives

By the end of this document, you will understand:

* What GNOME Extensions are.
* How GNOME Extensions work.
* The architecture of a GNOME Shell extension.
* How to discover and install extensions.
* How to enable, disable, and remove extensions.
* How to manage extensions using graphical and command-line tools.
* How to troubleshoot extension compatibility problems.
* How to develop a basic GNOME Shell extension.

# 🗁 What Are GNOME Extensions?

A GNOME Extension is a package of JavaScript code and supporting resources that modifies or adds functionality to GNOME Shell.

GNOME Shell provides an extension system that allows compatible extensions to interact with the desktop environment.

An extension can modify selected desktop components or introduce new functionality.

For example, an extension can:

* Add a new indicator to the top panel.
* Introduce custom keyboard shortcuts.
* Modify workspace behavior.
* Add a system-monitoring display.
* Customize the Activities Overview.
* Change desktop interaction behavior.

Extensions run as part of the GNOME Shell environment. Consequently, an extension can affect desktop stability and performance if it contains errors or incompatible code.

# 🗁 How GNOME Extensions Work

GNOME Shell provides an extension framework that loads and manages installed extensions.

Extensions interact with GNOME Shell through its extension APIs and supported JavaScript interfaces.

A simplified execution model:

```mermaid
flowchart TD
    A["User Installs Extension"] --> B["Extension Files"]
    B --> C["GNOME Extension Manager"]
    C --> D["GNOME Shell Extension System"]
    D --> E["Load Extension"]
    E --> F["Extension JavaScript"]
    F --> G["GNOME Shell APIs"]
    G --> H["Desktop Customization"]
```

The extension framework manages the extension lifecycle, including enabling, disabling, and unloading extensions.

Extensions generally execute within the GNOME Shell process rather than as completely independent desktop applications.

# 🗁 GNOME Extension Architecture

A GNOME Shell extension typically contains a directory with metadata and JavaScript source files.

A basic extension structure:

```text
example-extension/
├── metadata.json
├── extension.js
├── stylesheet.css
└── README.md
```

The files have different responsibilities.

| File | Purpose |
|---|---|
| `metadata.json` | Defines extension metadata and compatibility information |
| `extension.js` | Contains extension JavaScript implementation |
| `stylesheet.css` | Provides optional styling |
| `README.md` | Documents the extension |

Not every extension requires a stylesheet or README file.

# 🗁 Extension Metadata

The `metadata.json` file describes the extension.

It commonly contains:

* Extension UUID.
* Extension name.
* Description.
* Version information.
* Compatible GNOME Shell versions.

Example:

```json
{
  "uuid": "example-extension@example.com",
  "name": "Example Extension",
  "description": "A simple GNOME Shell extension",
  "shell-version": [
    "45",
    "46"
  ],
  "version": 1
}
```

The UUID uniquely identifies the extension within the GNOME extension system.

The `shell-version` field identifies the GNOME Shell versions declared as compatible by the extension author.

Compatibility declarations should be accurate. Simply adding a GNOME version to this field does not guarantee that an extension works correctly with that version.

# 🗁 Extension JavaScript

The `extension.js` file contains the extension's implementation.

Modern GNOME Shell extensions use JavaScript modules and the GNOME Shell extension API.

A simplified example for a modern extension:

```javascript
import { Extension } from 'resource:///org/gnome/shell/extensions/extension.js';

export default class ExampleExtension extends Extension {
    enable() {
        console.log('Example extension enabled');
    }

    disable() {
        console.log('Example extension disabled');
    }
}
```

The `enable()` method runs when the extension is enabled.

The `disable()` method runs when the extension is disabled or unloaded.

The example demonstrates the extension lifecycle but does not add a visible desktop component.

# 🗁 Extension Lifecycle

GNOME Shell manages the lifecycle of an extension.

The main lifecycle operations are:

**Installation**

The extension files are placed in a recognized extension directory.

**Loading**

GNOME Shell discovers the extension and reads its metadata.

**Enabling**

The extension's `enable()` method is executed.

**Disabling**

The extension's `disable()` method is executed to remove its changes and release resources.

**Uninstallation**

The extension files are removed from the extension directory.

```mermaid
stateDiagram-v2
    [*] --> Installed
    Installed --> Loaded
    Loaded --> Enabled
    Enabled --> Disabled
    Disabled --> Enabled
    Disabled --> Uninstalled
    Uninstalled --> [*]
```

An extension should properly clean up the resources it creates when disabled.

Failure to remove event handlers, timers, signals, or interface elements can cause unexpected behavior.

# 🗁 Extension Installation Locations

GNOME Shell supports user-specific and system-wide extension directories.

**User-specific extensions**

```text
~/.local/share/gnome-shell/extensions/
```

These extensions are installed for the current user.

**System-wide extensions**

```text
/usr/share/gnome-shell/extensions/
```

These extensions may be installed through distribution packages or system administration.

User-specific extensions are generally preferable for personal customization because they do not require administrative privileges.

# 🗁 Discovering GNOME Extensions

The official GNOME Extensions website provides a directory of extensions.

Official website:

[https://extensions.gnome.org/](https://extensions.gnome.org/)

Users can browse extensions by:

* Name.
* Description.
* Popularity.
* Recent updates.
* Compatibility.
* Functionality.

Each extension has a dedicated page containing information about its features, versions, and available configuration options.

Before installing an extension, review:

* Its compatibility with the installed GNOME Shell version.
* Its maintenance activity.
* Its documentation.
* Its source code when available.
* Its permissions and behavior.
* User reports about reliability.

# 🗁 Install GNOME Extension Manager

Open Terminal (`Ctrl` + `Alt` + `T`) and run:

```bash
sudo apt update
sudo apt install gnome-shell-extension-manager
```

Or, Gnome [extension manager](https://flathub.org/en/apps/com.mattjakeman.ExtensionManager) install by [flatpak](https://flathub.org/en) package manager.

After installation, open **Activities** and search for **Extension Manager**. Otherwise, run this command:

```bash
extension-manager
```

# 🗁 Installing GNOME Extensions Through the Website

The traditional GNOME Extensions website integration uses a browser extension and a native messaging component.

The general installation process is:

1. Open the GNOME Extensions website.
2. Install the browser integration if required.
3. Install the corresponding native host package for the distribution.
4. Restart the browser if necessary.
5. Open the page of a compatible extension.
6. Use its installation control.
7. Confirm the installation.
8. Enable the extension.

The exact requirements depend on the browser, distribution, and GNOME version.

On some modern distributions, extension installation through the website may require additional setup or may not be the preferred workflow.

# 🗁 Installing the Native Browser Integration on Ubuntu

The native messaging host package is commonly available through Ubuntu's package repositories.

Update the package index:

```bash
sudo apt update
```

Install the integration package if available:

```bash
sudo apt install gnome-browser-connector
```

The package name and availability depend on the Ubuntu release.

The browser may also require a compatible browser extension to communicate with the native host.

# 🗁 Managing Extensions with GNOME Extensions App

GNOME provides a dedicated Extensions application for managing installed extensions.

Depending on the distribution and GNOME release, the application may be installed separately.

On Ubuntu, check package availability:

```bash
apt search gnome-extensions-app
```

Install it if available:

```bash
sudo apt install gnome-extensions-app
```

Launch the application:

```bash
gnome-extensions-app
```

The Extensions application can provide controls for:

* Viewing installed extensions.
* Enabling extensions.
* Disabling extensions.
* Opening extension preferences.
* Removing user-installed extensions.
* Managing extension-related settings.

The available functionality depends on the application version.

# 🗁 Managing Extensions Through the Command Line

GNOME provides the `gnome-extensions` command-line utility for managing extensions.

Check whether the command is available:

```bash
command -v gnome-extensions
```

Display command help:

```bash
gnome-extensions --help
```

List installed extensions:

```bash
gnome-extensions list
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

List disabled extensions:

```bash
gnome-extensions list --disabled
```

Inspect extension information:

```bash
gnome-extensions info example-extension@example.com
```

Enable an extension:

```bash
gnome-extensions enable example-extension@example.com
```

Disable an extension:

```bash
gnome-extensions disable example-extension@example.com
```

Open extension preferences:

```bash
gnome-extensions prefs example-extension@example.com
```

Replace the example UUID with the actual UUID of an installed extension.

# 🗁 Enabling and Disabling Extensions

An installed extension does not necessarily have to be enabled.

Enabling an extension activates its functionality in the current GNOME Shell session.

Disabling an extension unloads its functionality without necessarily removing its files.

For example, an extension that adds a system-monitoring indicator can be disabled when its information is no longer needed.

This distinction is important:

| Operation | Result |
|---|---|
| Install | Adds extension files |
| Enable | Activates the extension |
| Disable | Deactivates the extension |
| Uninstall | Removes extension files |

# 🗁 Extension Preferences

Some extensions provide configuration interfaces.

For example, a dock extension may provide options for:

* Dock position.
* Icon size.
* Auto-hide behavior.
* Background transparency.
* Running application indicators.

A workspace extension may provide options for:

* Workspace switching.
* Workspace labels.
* Workspace navigation.
* Workspace indicators.

Open an extension's preferences using:

```bash
gnome-extensions prefs example-extension@example.com
```

An extension without a preferences interface may not support this operation.

# 🗁 GNOME Extension Types and Use Cases

GNOME Extensions can modify different aspects of the desktop.

# 🗁 Appearance Extensions

Appearance extensions customize the visual interface.

Examples include:

* Panel customization.
* Dock customization.
* Shell theme integration.
* Clock formatting.
* System indicator appearance.

# 🗁 Productivity Extensions

Productivity extensions improve everyday desktop workflows.

Examples include:

* Clipboard history.
* Window tiling.
* Workspace navigation.
* Application launchers.
* Custom keyboard shortcuts.

# 🗁 System Monitoring Extensions

System monitoring extensions display information about system activity.

Common metrics include:

* CPU utilization.
* Memory usage.
* Network activity.
* Temperature.
* Storage activity.

The displayed metrics depend on the extension and available system monitoring interfaces.

# 🗁 Window Management Extensions

Window management extensions modify how application windows behave.

Examples include:

* Automatic window tiling.
* Window arrangement controls.
* Additional workspace navigation.
* Window movement shortcuts.
* Custom window rules.

These extensions can be especially useful for users who work with several applications simultaneously.

# 🗁 GNOME Extension Compatibility

GNOME Shell extensions are closely coupled to the GNOME Shell API.

When GNOME Shell changes between releases, extension APIs and internal implementation details may also change.

As a result, an extension that works on one GNOME version may fail on another.

Before installing an extension, identify the current GNOME Shell version:

```bash
gnome-shell --version
```

Then check the extension's declared compatibility and maintenance status.

Compatibility metadata is useful, but actual testing is still important.

# 🗁 Checking Installed Extension Versions

List installed extensions:

```bash
gnome-extensions list
```

Inspect an extension:

```bash
gnome-extensions info example-extension@example.com
```

Inspect its installation directory:

```bash
ls ~/.local/share/gnome-shell/extensions/
```

Read its metadata:

```bash
cat ~/.local/share/gnome-shell/extensions/example-extension@example.com/metadata.json
```

For system-wide extensions:

```bash
ls /usr/share/gnome-shell/extensions/
```

# 🗁 Removing GNOME Extensions

Extensions can be removed through the Extensions application or the command line.

For a user-installed extension, disable it first:

```bash
gnome-extensions disable example-extension@example.com
```

Then uninstall it:

```bash
gnome-extensions uninstall example-extension@example.com
```

Verify that it is no longer listed:

```bash
gnome-extensions list
```

Removing an extension through the command-line utility is preferable to manually deleting files because it uses the extension management interface.

System-wide extensions installed through APT should generally be removed through the package manager rather than deleting their directories manually.

# 🗁 GNOME Extensions and Desktop Stability

Extensions modify the desktop environment and can introduce problems.

Possible issues include:

* GNOME Shell crashes.
* Missing top-bar indicators.
* Broken desktop menus.
* Increased memory consumption.
* Unexpected window behavior.
* Conflicts between extensions.
* Compatibility failures after system upgrades.

When troubleshooting, disable recently installed or updated extensions first.

A useful approach is to disable extensions individually and test the desktop after each change.

# 🗁 Inspecting Extension Logs

GNOME Shell messages can help identify extension-related errors.

Display relevant messages from the current boot:

```bash
journalctl -b | grep -i 'gnome-shell'
```

Filter for extension-related messages:

```bash
journalctl -b | grep -i 'extension'
```

Follow GNOME Shell journal messages:

```bash
journalctl -f /usr/bin/gnome-shell
```

The exact journal fields and process filtering behavior can vary by distribution and session configuration.

# 🗁 Troubleshooting Common Problems

# 🗁 Extension Does Not Enable

Possible causes include:

* Incompatible GNOME Shell version.
* Invalid extension metadata.
* JavaScript errors.
* Missing dependencies.
* Conflicting extensions.

Inspect extension information:

```bash
gnome-extensions info example-extension@example.com
```

Check the system journal:

```bash
journalctl -b | grep -i 'gnome-shell'
```

Verify that the extension declares compatibility with the installed GNOME Shell version.

# 🗁 Extension Is Installed but Not Visible

An extension may be enabled but have no visible interface.

Possible explanations include:

* It works in the background.
* Its feature appears only under certain conditions.
* It requires additional configuration.
* Its interface element is hidden.
* It is incompatible with the current desktop session.

Open its preferences if available:

```bash
gnome-extensions prefs example-extension@example.com
```

# 🗁 Extension Breaks the Desktop

If an extension causes desktop problems, disable it.

```bash
gnome-extensions disable example-extension@example.com
```

If the desktop is still usable, disable extensions one at a time until the problem disappears.

For a broader diagnostic test, disable all enabled user extensions:

```bash
gnome-extensions disable --all
```

If the desktop becomes stable, re-enable extensions individually to identify the problematic extension.

The command's availability depends on the installed GNOME version.

# 🗁 Extension Does Not Work After a GNOME Upgrade

A GNOME upgrade may introduce API changes that break extensions.

Recommended troubleshooting steps:

1. Check the installed GNOME Shell version.
2. Check for an updated extension release.
3. Review the extension's compatibility information.
4. Disable incompatible extensions.
5. Wait for the extension maintainer to publish a compatible version if necessary.
6. Remove extensions that are no longer maintained.

Do not force compatibility by modifying metadata unless the extension has actually been tested against the target GNOME version.

# 🗁 Developing a Basic GNOME Shell Extension

GNOME Extensions can also be developed using JavaScript.

A basic development workflow involves:

1. Creating an extension directory.
2. Writing `metadata.json`.
3. Implementing `extension.js`.
4. Installing the extension in the user extension directory.
5. Enabling it.
6. Inspecting logs.
7. Testing the extension.
8. Improving the implementation.

Example directory:

```text
~/.local/share/gnome-shell/extensions/example-extension@example.com/
├── metadata.json
└── extension.js
```

Create the directory:

```bash
mkdir -p ~/.local/share/gnome-shell/extensions/example-extension@example.com
```

Create `metadata.json`:

```json
{
  "uuid": "example-extension@example.com",
  "name": "Example Extension",
  "description": "A basic GNOME Shell extension",
  "shell-version": [
    "45",
    "46"
  ],
  "version": 1
}
```

Create `extension.js`:

```javascript
import { Extension } from 'resource:///org/gnome/shell/extensions/extension.js';

export default class ExampleExtension extends Extension {
    enable() {
        console.log('Example Extension enabled');
    }

    disable() {
        console.log('Example Extension disabled');
    }
}
```

Enable the extension:

```bash
gnome-extensions enable example-extension@example.com
```

Inspect the extension:

```bash
gnome-extensions info example-extension@example.com
```

This example demonstrates the basic extension structure and lifecycle. A production extension should also handle resources, errors, compatibility, and cleanup correctly.

# 🗁 Extension Development Best Practices

When developing GNOME Extensions:

* Follow the extension API for the target GNOME release.
* Use a unique extension UUID.
* Keep extension metadata accurate.
* Avoid relying unnecessarily on private GNOME Shell internals.
* Release event handlers and signal connections when disabling.
* Remove timers and other scheduled resources.
* Restore modified desktop state when appropriate.
* Test against every GNOME version declared as compatible.
* Keep JavaScript implementation modular.
* Document installation and configuration requirements.

An extension should be designed so that enabling and disabling it repeatedly does not accumulate duplicate interface elements or event handlers.

# 🗁 Practical Exercises

# 🗁 Exercise: Explore the GNOME Extensions Website

1. Open the official GNOME Extensions website.
2. Browse available extensions.
3. Select an extension that interests you.
4. Review its description and compatibility information.
5. Inspect its source repository if available.
6. Identify its major features.

# 🗁 Exercise: Manage Extensions

1. Install a compatible extension.
2. Enable it.
3. Verify that its functionality is available.
4. Open its preferences if supported.
5. Change one configuration option.
6. Disable the extension.
7. Enable it again.
8. Uninstall it.

# 🗁 Exercise: Use the Command Line

List installed extensions:

```bash
gnome-extensions list
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

Inspect GNOME Shell:

```bash
gnome-shell --version
```

Inspect a particular extension:

```bash
gnome-extensions info example-extension@example.com
```

Disable the example extension:

```bash
gnome-extensions disable example-extension@example.com
```

# 🗁 Exercise: Build a Basic Extension

1. Create a new extension directory.
2. Create its `metadata.json` file.
3. Create its `extension.js` file.
4. Install the extension under the user extension directory.
5. Enable it.
6. Inspect the system journal.
7. Disable and re-enable it.
8. Confirm that its lifecycle methods execute correctly.

# 🗁 Knowledge Check

1. What is a GNOME Extension?
2. Which component manages GNOME Shell extensions?
3. What is the purpose of `metadata.json`?
4. What is the purpose of `extension.js`?
5. What does the `enable()` method do?
6. What does the `disable()` method do?
7. Where are user-specific extensions installed?
8. Which command lists installed extensions?
9. How can an extension be enabled from the terminal?
10. Why can GNOME Shell upgrades break extensions?
11. What is the difference between disabling and uninstalling an extension?
12. Why should extension compatibility be tested rather than assumed?
13. What is the purpose of the extension UUID?
14. How can extension-related errors be investigated?

# 🗁 Key Takeaways

* GNOME Extensions add functionality and customization to GNOME Shell.
* Extensions are commonly implemented using JavaScript and supporting resources.
* `metadata.json` describes extension identity and compatibility.
* `extension.js` contains the extension implementation.
* The extension lifecycle includes loading, enabling, disabling, and unloading.
* User-specific extensions are stored in `~/.local/share/gnome-shell/extensions/`.
* The `gnome-extensions` command manages installed extensions from the terminal.
* GNOME Shell API changes can break extension compatibility.
* Extensions should be installed from trusted sources and maintained regularly.
* Proper cleanup during the `disable()` lifecycle is essential for desktop stability.

# 🗁 Further Reading

* [Official GNOME Extensions Website](https://extensions.gnome.org/)
* [GNOME Shell Source Code](https://gitlab.gnome.org/GNOME/gnome-shell)
* [GNOME Shell Extensions Documentation](https://gjs.guide/extensions/)
* [GNOME JavaScript Documentation](https://gjs.guide/)
* [GNOME Developer Documentation](https://developer.gnome.org/)
