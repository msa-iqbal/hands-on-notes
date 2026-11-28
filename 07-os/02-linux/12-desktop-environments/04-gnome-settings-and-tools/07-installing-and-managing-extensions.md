# Installing and Managing GNOME Extensions

GNOME Extensions are small software components that modify or extend the functionality of the GNOME desktop environment.

They allow users to customize the desktop beyond the options available in GNOME Settings and GNOME Tweaks.

Extensions can add new desktop features, modify existing interface components, improve productivity, and change how GNOME Shell behaves.

Common examples include:

* Application docks and panels.
* System resource monitors.
* Clipboard managers.
* Window management enhancements.
* Workspace indicators.
* Desktop appearance customization.
* Application launchers.
* System status indicators.

This document explains how GNOME Extensions work, how to install and manage them, how to configure extension preferences, and how to troubleshoot extension-related problems.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand GNOME Extensions and their architecture.
* Identify GNOME Shell and extension compatibility requirements.
* Discover and install extensions.
* Enable, disable, and remove extensions.
* Manage extensions using GNOME Extensions and the command line.
* Configure extension preferences.
* Understand extension identifiers and installation locations.
* Diagnose common extension problems.
* Back up and restore extension configurations.
* Follow extension security and maintenance practices.

# 🗁 What Are GNOME Extensions?

GNOME Extensions are modular components that extend the functionality of GNOME Shell.

GNOME Shell provides the desktop interface, including:

* Top bar.
* Activities overview.
* Application grid.
* Notifications.
* Quick Settings.
* Window management integration.
* Workspace interface.

Extensions interact with GNOME Shell to introduce additional behavior or customize existing features.

For example, an extension can add a system monitor to the top bar or provide an alternative application dock.

### 🖆 Extension Architecture

A GNOME Shell extension typically contains JavaScript code and metadata.

Its JavaScript code interacts with GNOME Shell and related libraries.

A simplified architecture looks like this:

```mermaid
flowchart TD
    A[GNOME Desktop] --> B[GNOME Shell]
    B --> C[Extension System]
    C --> D[Installed Extensions]
    D --> E[Extension JavaScript]
    E --> F[GNOME Shell Components]
    E --> G[Extension Preferences]
    G --> H[GSettings or dconf]
```

An extension can modify desktop behavior while keeping its functionality separate from the main GNOME Shell source code.

### 🖆 Common Extension Categories

| Category | Purpose | Example functionality |
|---|---|---|
| Dock | Application access | Persistent application launcher |
| Panel | Desktop indicators | Additional top-bar controls |
| Productivity | Workflow improvements | Clipboard history |
| Window management | Window behavior | Tiling and snapping |
| Appearance | Visual customization | Shell themes and interface changes |
| Monitoring | System information | CPU and memory indicators |
| Workspace management | Multitasking | Workspace navigation controls |
| Application launchers | Faster application access | Custom launch menus |

# 🗁 GNOME Extensions Compatibility

GNOME Extensions are closely integrated with GNOME Shell.

An extension developed for one GNOME Shell version may not work correctly on another version.

Compatibility is therefore one of the most important considerations when installing extensions.

### 🖆 GNOME Shell Version

Check the installed GNOME Shell version:

```bash
gnome-shell --version
```

Example output:

```text
GNOME Shell 46.0
```

The actual version depends on the Ubuntu release and installed packages.

### 🖆 Check the Ubuntu Version

```bash
lsb_release -a
```

Or:

```bash
cat /etc/os-release
```

Ubuntu releases may include different GNOME Shell versions.

### 🖆 Extension Compatibility

An extension's metadata normally includes supported GNOME Shell versions.

For example:

```json
{
  "uuid": "example-extension@example.com",
  "name": "Example Extension",
  "description": "An example GNOME Shell extension.",
  "shell-version": [
    "45",
    "46",
    "47"
  ]
}
```

The `shell-version` field identifies the GNOME Shell versions declared as supported by the extension.

However, a declared compatible version does not guarantee that every feature works correctly in every distribution.

### 🖆 Check Compatibility Before Installation

Before installing an extension:

1. Identify your GNOME Shell version.
2. Open the extension's information page.
3. Check its supported GNOME Shell versions.
4. Review its maintenance status.
5. Read recent user feedback.
6. Check whether it has known compatibility issues.

Avoid forcing incompatible extensions unless you understand the consequences and have a recovery method.

# 🗁 Discovering GNOME Extensions

The primary online directory for GNOME Shell Extensions is GNOME Extensions.

Website:

[https://extensions.gnome.org/](https://extensions.gnome.org/)

It provides a catalog of extensions maintained by different developers.

### 🖆 Browse Extensions

You can search for extensions based on their functionality.

Common search terms include:

* Dash to Dock.
* AppIndicator.
* Clipboard.
* System Monitor.
* Tiling Assistant.
* Workspace Indicator.
* Just Perfection.

<text></text>

### 🖆 Evaluate an Extension

Before installing an extension, inspect:

| Item | Why it matters |
|---|---|
| Name | Identifies the extension |
| Description | Explains its functionality |
| Developer | Identifies its maintainer |
| Shell compatibility | Indicates supported GNOME versions |
| Last updated | Helps assess maintenance |
| User feedback | Provides practical usage information |
| Source code | Helps evaluate implementation and security |
| Permissions and behavior | Helps identify potentially risky functionality |

### 🖆 Extension UUID

Every GNOME Shell extension has a unique identifier called a UUID.

For example:

```text
dash-to-dock@micxgx.gmail.com
```

The UUID is used to identify the extension in:

* Extension management commands.
* Installation directories.
* Configuration settings.
* Extension metadata.
* GNOME Shell's extension registry.

It is not necessarily the same as the extension's display name.

# 🗁 Installing GNOME Extensions

There are several ways to install GNOME Extensions.

The appropriate method depends on your Ubuntu release, desktop environment, and extension distribution method.

### 🖆 Install Using the Extensions Website

The GNOME Extensions website provides a convenient installation workflow.

Typical steps:

1. Open [GNOME Extensions](https://extensions.gnome.org/).
2. Find the desired extension.
3. Open its information page.
4. Verify GNOME Shell compatibility.
5. Use the installation control if the required browser integration is available.
6. Confirm the installation.
7. Open the Extensions application to manage it.

The website may require browser integration to communicate with GNOME Shell.

The browser integration mechanism and installation workflow can vary across GNOME and distribution versions.

### 🖆 Install Browser Integration

On Ubuntu releases that package the GNOME Shell browser connector, install it using:

```bash
sudo apt update
sudo apt install gnome-browser-connector
```

The package provides browser integration for the GNOME Extensions website.

The browser may also require a compatible extension or integration component.

Follow the installation instructions displayed by the website for your browser and Ubuntu release.

### 🖆 Install Using the Extensions Application

The GNOME Extensions application provides a graphical interface for managing installed extensions.

Install it if necessary:

```bash
sudo apt install gnome-shell-extension-prefs
```

Launch it:

```bash
gnome-extensions-app
```

Depending on the Ubuntu release, the application may be available through the application grid under the name **Extensions**.

### 🖆 Install an Extension from a ZIP Archive

Some extensions are distributed as ZIP archives.

The GNOME Shell extension command-line utility can install compatible archives.

General syntax:

```bash
gnome-extensions install extension.zip
```

For example:

```bash
gnome-extensions install example-extension.zip
```

The archive should contain a valid extension package, including its metadata and required source files.

The installation command may require a compatible GNOME Shell session or a subsequent session restart before the extension becomes available.

### 🖆 Install from Ubuntu Packages

Ubuntu repositories also provide some GNOME Extensions as Debian packages.

Search for available packages:

```bash
apt search gnome-shell-extension
```

Install an available extension package:

```bash
sudo apt install PACKAGE_NAME
```

For example, if the package exists in the configured repositories:

```bash
sudo apt install gnome-shell-extension-appindicator
```

Distribution packages are useful because Ubuntu manages their installation and updates through APT.

However, repository availability and package names vary by Ubuntu release.

# 🗁 Managing Installed Extensions

The GNOME Extensions application allows users to control installed extensions.

It provides a graphical interface for enabling, disabling, configuring, and removing extensions.

### 🖆 Open the Extensions Application

Run:

```bash
gnome-extensions-app
```

Alternatively, open the application grid and search for:

```text
Extensions
```

### 🖆 View Installed Extensions

The application displays extensions installed for the current user and extensions installed system-wide.

Depending on the application version, available information can include:

* Extension name.
* Enabled status.
* Description.
* Configuration controls.
* Removal controls.

### 🖆 Enable an Extension

An installed extension may be disabled by default.

To enable it:

1. Open Extensions.
2. Find the extension.
3. Locate its activation switch.
4. Turn it on.
5. Verify that the extension's functionality appears.

### 🖆 Disable an Extension

To disable an extension:

1. Open Extensions.
2. Find the extension.
3. Turn off its activation switch.

Disabling an extension stops it from being loaded as an active GNOME Shell extension.

It does not uninstall the extension or remove its configuration.

### 🖆 Configure Extension Preferences

Some extensions provide additional preferences.

For example, a dock extension may provide options for:

* Dock position.
* Icon size.
* Autohide behavior.
* Panel transparency.
* Monitor selection.
* Application indicators.

Open the extension's preferences through the settings control in the Extensions application.

Not every extension provides a preferences interface.

### 🖆 Remove an Extension

To remove an extension:

1. Open Extensions.
2. Find the extension.
3. Open its additional options.
4. Select the removal option, if available.
5. Confirm the action.

System-wide extensions installed through APT should normally be removed using the package manager rather than deleting their files manually.

# 🗁 Managing Extensions from the Terminal

GNOME provides the `gnome-extensions` command-line utility.

It is useful for automation, troubleshooting, and managing extensions without opening the graphical application.

### 🖆 Check Command Availability

```bash
gnome-extensions --help
```

If the command is unavailable, verify that GNOME Shell and its associated utilities are installed.

### 🖆 List Installed Extensions

```bash
gnome-extensions list
```

This displays extension UUIDs.

Example:

```text
user-theme@gnome-shell-extensions.gcampax.github.com
dash-to-dock@micxgx.gmail.com
```

The actual list depends on the installed extensions.

### 🖆 List Enabled Extensions

```bash
gnome-extensions list --enabled
```

This displays extensions that are currently enabled.

### 🖆 List Disabled Extensions

```bash
gnome-extensions list --disabled
```

This displays extensions that are installed but currently disabled.

### 🖆 Show Extension Information

```bash
gnome-extensions info EXTENSION_UUID
```

Example:

```bash
gnome-extensions info dash-to-dock@micxgx.gmail.com
```

The command displays information such as the extension's state, location, and metadata.

### 🖆 Enable an Extension

```bash
gnome-extensions enable EXTENSION_UUID
```

Example:

```bash
gnome-extensions enable dash-to-dock@micxgx.gmail.com
```

### 🖆 Disable an Extension

```bash
gnome-extensions disable EXTENSION_UUID
```

Example:

```bash
gnome-extensions disable dash-to-dock@micxgx.gmail.com
```

### 🖆 Install an Extension Archive

```bash
gnome-extensions install extension.zip
```

### 🖆 Uninstall an Extension

```bash
gnome-extensions uninstall EXTENSION_UUID
```

Example:

```bash
gnome-extensions uninstall example-extension@example.com
```

The extension must be identified by its exact UUID.

# 🗁 Understanding Extension Installation Locations

GNOME Extensions can be installed for an individual user or system-wide.

### 🖆 User-Level Extensions

User-installed extensions are commonly stored in:

```text
~/.local/share/gnome-shell/extensions/
```

Each extension normally has its own directory named after its UUID.

Example:

```text
~/.local/share/gnome-shell/extensions/
└── example-extension@example.com/
    ├── metadata.json
    ├── extension.js
    └── prefs.js
```

This directory is specific to the current user.

### 🖆 System-Wide Extensions

System-wide extensions are commonly installed in:

```text
/usr/share/gnome-shell/extensions/
```

They may be installed by:

* Ubuntu packages.
* System administrators.
* Distribution-provided desktop components.

System-wide installation makes an extension available to multiple user accounts, although each user's enabled state and configuration can differ.

### 🖆 Compare Installation Locations

| Location | Scope | Typical installation method |
|---|---|---|
| `~/.local/share/gnome-shell/extensions/` | Current user | User-level installation |
| `/usr/share/gnome-shell/extensions/` | System-wide | APT or administrative installation |

Do not assume that every extension is installed in these locations. Packaging methods and custom installations may use different locations.

# 🗁 Understanding Extension Files

A GNOME Shell extension usually contains several files.

### 🖆 metadata.json

The `metadata.json` file provides extension information.

Example:

```json
{
  "uuid": "example-extension@example.com",
  "name": "Example Extension",
  "description": "An example GNOME Shell extension.",
  "shell-version": [
    "45",
    "46",
    "47"
  ]
}
```

Common metadata fields include:

| Field | Purpose |
|---|---|
| `uuid` | Unique extension identifier |
| `name` | Human-readable name |
| `description` | Extension description |
| `shell-version` | Declared supported GNOME Shell versions |
| `url` | Project or source repository URL |

Additional metadata fields may be used by particular GNOME versions and extension tooling.

### 🖆 extension.js

The `extension.js` file contains the extension's primary implementation.

It typically defines how the extension integrates with GNOME Shell.

Example structure:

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

The exact API depends on the GNOME Shell version.

### 🖆 prefs.js

The `prefs.js` file provides the extension's preferences interface when one is implemented.

It allows developers to expose user-configurable options through a graphical settings window.

An extension does not necessarily need a `prefs.js` file.

### 🖆 schemas Directory

Some extensions include a `schemas` directory.

Example:

```text
example-extension@example.com/
├── metadata.json
├── extension.js
├── prefs.js
└── schemas/
    ├── org.gnome.shell.extensions.example.gschema.xml
    └── gschemas.compiled
```

These schemas define settings managed through GSettings.

They allow extensions to store preferences using the same configuration framework used by GNOME applications.

# 🗁 Extension Configuration with GSettings

Extensions can use GSettings to store their preferences.

Each extension that uses a GSettings schema generally defines its own schema identifier.

### 🖆 Find Extension Settings

List available schemas:

```bash
gsettings list-schemas
```

Search for extension-related schemas:

```bash
gsettings list-schemas | grep 'org.gnome.shell.extensions'
```

### 🖆 Inspect Extension Keys

After identifying a schema:

```bash
gsettings list-keys SCHEMA
```

For example, if an extension provides the schema:

```text
org.gnome.shell.extensions.example
```

Inspect its keys:

```bash
gsettings list-keys org.gnome.shell.extensions.example
```

### 🖆 Read an Extension Preference

```bash
gsettings get SCHEMA KEY
```

### 🖆 Modify an Extension Preference

```bash
gsettings set SCHEMA KEY VALUE
```

The schema and key must exist, and the value must match the expected data type.

### 🖆 Reset an Extension Preference

```bash
gsettings reset SCHEMA KEY
```

This restores the schema's default value for the selected preference.

# 🗁 Managing Extensions with dconf

Some extension preferences are stored through the dconf backend.

You can inspect configuration using the `dconf` command.

### 🖆 Find Extension Configuration Paths

Extension settings commonly appear beneath:

```text
/org/gnome/shell/extensions/
```

List entries:

```bash
dconf list /org/gnome/shell/extensions/
```

### 🖆 Read Extension Configuration

For a known key:

```bash
dconf read /org/gnome/shell/extensions/example/setting
```

### 🖆 Export Extension Configuration

```bash
dconf dump /org/gnome/shell/extensions/ > extensions-backup.dconf
```

### 🖆 Restore Extension Configuration

```bash
dconf load /org/gnome/shell/extensions/ < extensions-backup.dconf
```

The backup only covers the selected configuration subtree. It does not contain the extension's JavaScript files or installation packages.

# 🗁 Backing Up and Restoring Extensions

Extension backup involves two separate concerns:

1. Extension software.
2. Extension configuration.

A complete backup should account for both.

### 🖆 Back Up User-Level Extension Files

Create a backup directory:

```bash
mkdir -p ~/gnome-backups
```

Copy the user extension directory if it exists:

```bash
if [ -d ~/.local/share/gnome-shell/extensions ]; then
    cp -a ~/.local/share/gnome-shell/extensions \
        ~/gnome-backups/
fi
```

### 🖆 Back Up Extension Configuration

```bash
dconf dump /org/gnome/shell/extensions/ \
    > ~/gnome-backups/extensions.dconf
```

### 🖆 Save the Installed Extension List

```bash
gnome-extensions list \
    > ~/gnome-backups/extension-list.txt
```

This records installed extension UUIDs.

### 🖆 Restore Extension Files

Restore the backed-up directory:

```bash
mkdir -p ~/.local/share/gnome-shell

cp -a ~/gnome-backups/extensions \
    ~/.local/share/gnome-shell/
```

This restores user-level extension files. Ensure that the restored files are compatible with the current GNOME Shell version.

### 🖆 Restore Extension Configuration

```bash
dconf load /org/gnome/shell/extensions/ \
    < ~/gnome-backups/extensions.dconf
```

After restoring files and configuration, verify the extensions and enable only those that are compatible.

# 🗁 Updating GNOME Extensions

Extensions require maintenance because GNOME Shell APIs can change between releases.

An extension update may include:

* Compatibility fixes.
* Bug fixes.
* Security improvements.
* New features.
* Updated preferences.
* Performance improvements.

### 🖆 Update Extensions from the Extensions Website

When using the GNOME Extensions website, check the extension's page for available updates and installation instructions.

### 🖆 Update Package-Managed Extensions

For extensions installed through APT:

```bash
sudo apt update
sudo apt upgrade
```

APT updates the extension package according to the configured Ubuntu repositories.

### 🖆 Check Extension Metadata

Inspect the extension's metadata:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

For system-wide extensions:

```bash
cat /usr/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Replace `EXTENSION_UUID` with the actual identifier and use the location where the extension is installed.

### 🖆 Remove Abandoned Extensions

An extension that is no longer maintained may stop working after a GNOME Shell upgrade.

Review installed extensions periodically.

Consider disabling or removing extensions that:

* Are no longer maintained.
* Have unresolved compatibility issues.
* Cause repeated desktop crashes.
* Duplicate built-in GNOME functionality.
* Are no longer needed.

# 🗁 Troubleshooting GNOME Extensions

Extension problems can affect the desktop interface, application launchers, panels, and other GNOME Shell components.

A systematic troubleshooting process helps identify the cause.

### 🖆 Extension Is Not Listed

Check the installed extensions:

```bash
gnome-extensions list
```

Inspect the installation directory:

```bash
ls ~/.local/share/gnome-shell/extensions/
```

Also inspect system-wide extensions:

```bash
ls /usr/share/gnome-shell/extensions/
```

Possible causes:

* Installation failed.
* The extension archive has an incorrect structure.
* The extension is installed in an unexpected location.
* Its metadata is invalid.
* GNOME Shell has not refreshed its extension state.

### 🖆 Extension Is Not Enabled

Check its status:

```bash
gnome-extensions info EXTENSION_UUID
```

Enable it:

```bash
gnome-extensions enable EXTENSION_UUID
```

If enabling fails, inspect the compatibility and error information.

### 🖆 Extension Is Incompatible

Check the installed GNOME Shell version:

```bash
gnome-shell --version
```

Inspect the extension metadata:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Compare the declared supported versions with the installed GNOME Shell version.

Install a compatible release of the extension or use an alternative that supports your environment.

### 🖆 Extension Causes Desktop Problems

Disable the affected extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

If the extension prevents normal desktop interaction, use a terminal or a TTY session to disable it.

A TTY can usually be accessed using:

```text
Ctrl + Alt + F3
```

Log in and run the appropriate extension command.

Return to the graphical session using the relevant function key, commonly `Ctrl + Alt + F2` or `Ctrl + Alt + F1`, depending on the Ubuntu configuration.

### 🖆 Inspect GNOME Shell Logs

Use the system journal:

```bash
journalctl -b /usr/bin/gnome-shell
```

To follow new log messages:

```bash
journalctl -f /usr/bin/gnome-shell
```

You can also inspect general user-session logs:

```bash
journalctl --user -b
```

Look for:

* JavaScript exceptions.
* Missing modules.
* API compatibility errors.
* Extension initialization failures.
* Repeated extension crashes.

### 🖆 Disable All User Extensions

For troubleshooting, you can temporarily disable user extensions:

```bash
gnome-extensions disable --all
```

Afterward, re-enable extensions individually to identify the problematic extension.

Use the Extensions application or the command-line utility to restore the extensions you still want to use.

# 🗁 Extension Security and Best Practices

GNOME Shell extensions execute code inside the desktop environment.

They can interact with desktop components and may have access to information available to the user's session.

Therefore, extension selection should be treated as a software trust decision.

### 🖆 Install Extensions from Trusted Sources

Prefer:

* The official GNOME Extensions website.
* Ubuntu package repositories.
* Verified project repositories.
* Developers with an established maintenance history.

Avoid installing unknown archives from untrusted websites.

### 🖆 Review Extension Source Code

If you are comfortable with JavaScript, inspect the extension implementation.

Look for:

* Unexpected network requests.
* Unnecessary filesystem access.
* Suspicious command execution.
* Unexplained background activity.
* Unmaintained dependencies.
* Obfuscated code.

### 🖆 Minimize the Number of Extensions

Install only extensions that provide useful functionality.

A large number of extensions can increase:

* Maintenance requirements.
* Compatibility problems.
* Resource consumption.
* Debugging complexity.
* Potential security exposure.

### 🖆 Keep Extensions Updated

Use compatible, maintained versions.

Check extension compatibility before upgrading GNOME Shell or Ubuntu.

### 🖆 Test New Extensions Individually

After installing an extension:

1. Enable it.
2. Verify its functionality.
3. Check the GNOME Shell logs.
4. Observe desktop stability.
5. Test its preferences.
6. Keep it only if it works as expected.

# 🗁 Practical Exercises

### 🖆 Exercise: Install and Enable an Extension

1. Visit [GNOME Extensions](https://extensions.gnome.org/).
2. Find an extension that supports your GNOME Shell version.
3. Install it using an available supported installation method.
4. Open the Extensions application.
5. Enable the extension.
6. Verify that its functionality appears.
7. Disable it and verify that the functionality disappears.

### 🖆 Exercise: Manage Extensions from the Terminal

Run:

```bash
gnome-extensions list
```

Then:

1. Identify an installed extension UUID.
2. Inspect its information.
3. Check whether it is enabled.
4. Disable it.
5. Enable it again.
6. Verify its final status.

Useful commands:

```bash
gnome-extensions info EXTENSION_UUID

gnome-extensions disable EXTENSION_UUID

gnome-extensions enable EXTENSION_UUID
```

### 🖆 Exercise: Explore Extension Files

Inspect the user extension directory:

```bash
ls -la ~/.local/share/gnome-shell/extensions/
```

Choose one extension and inspect:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Identify:

* UUID.
* Name.
* Description.
* Supported GNOME Shell versions.

### 🖆 Exercise: Back Up Extension Configuration

Create a backup:

```bash
mkdir -p ~/gnome-backups

dconf dump /org/gnome/shell/extensions/ \
    > ~/gnome-backups/extensions.dconf
```

Inspect the backup:

```bash
cat ~/gnome-backups/extensions.dconf
```

Restore it:

```bash
dconf load /org/gnome/shell/extensions/ \
    < ~/gnome-backups/extensions.dconf
```

### 🖆 Exercise: Troubleshoot an Extension

Choose an extension and investigate:

1. Its installation directory.
2. Its metadata.
3. Its enabled status.
4. Its GNOME Shell compatibility.
5. Its recent log messages.
6. Its configuration schema, if available.

Write a short troubleshooting report explaining how you verified that the extension was functioning correctly.

# 🗁 Knowledge Check

1. What are GNOME Extensions?
2. How do extensions interact with GNOME Shell?
3. Why is GNOME Shell version compatibility important?
4. What is an extension UUID?
5. What is the purpose of `metadata.json`?
6. What is the purpose of `extension.js`?
7. Where are user-level extensions commonly installed?
8. Where are system-wide extensions commonly installed?
9. Which command lists installed extensions?
10. How do you enable or disable an extension from the terminal?
11. What is the difference between disabling and uninstalling an extension?
12. How can you inspect extension preferences?
13. How do you back up extension configuration?
14. Which command can help identify extension-related errors?
15. Why should extensions be installed from trusted sources?

# 🗁 Key Takeaways

* GNOME Extensions add functionality and customization options to GNOME Shell.
* Extensions are commonly implemented using JavaScript.
* Each extension has a unique UUID.
* `metadata.json` defines important extension information.
* GNOME Shell version compatibility is essential.
* Extensions can be installed through the official website, packages, or ZIP archives.
* The Extensions application provides graphical management.
* The `gnome-extensions` command provides terminal-based management.
* User extensions are commonly stored under `~/.local/share/gnome-shell/extensions/`.
* System-wide extensions are commonly stored under `/usr/share/gnome-shell/extensions/`.
* GSettings and dconf can manage extension preferences.
* Extension files and configuration should be backed up separately.
* Extension logs are useful for diagnosing failures.
* Trusted sources and regular maintenance improve desktop stability and security.

# 🗁 Further Reading

* [GNOME Extensions Website](https://extensions.gnome.org/)
* [GNOME Shell Extensions Documentation](https://gjs.guide/extensions/)
* [GNOME Shell Source Code](https://gitlab.gnome.org/GNOME/gnome-shell)
* [GNOME Shell Extensions GitLab](https://gitlab.gnome.org/GNOME/gnome-shell-extensions)
* [GJS Documentation](https://gjs.guide/)
* [GNOME Developer Documentation](https://developer.gnome.org/)
