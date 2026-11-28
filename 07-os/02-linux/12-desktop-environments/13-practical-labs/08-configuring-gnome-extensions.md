# Configuring GNOME Extensions

GNOME Extensions are add-ons that modify or extend the functionality of the GNOME desktop environment.

They allow users to customize the desktop without replacing the entire desktop environment.

With GNOME Extensions, you can:

* Add application indicators to the top bar.
* Customize the Ubuntu Dock.
* Change workspace behavior.
* Display system information.
* Add desktop widgets.
* Modify window management.
* Improve productivity.
* Customize the appearance of GNOME Shell.

Extensions can be managed through graphical applications such as Extension Manager and through command-line tools such as `gnome-extensions`.

This practical lab explains how to inspect, configure, enable, disable, and troubleshoot GNOME Extensions.

### 🖆 Objectives

By completing this lab, you will be able to:

* Understand GNOME Extension architecture.
* Identify installed extensions.
* Inspect extension information.
* Enable and disable extensions.
* Open extension preferences.
* Configure extensions through graphical interfaces.
* Manage extensions through the terminal.
* Inspect extension configuration schemas.
* Reset extension preferences.
* Troubleshoot extension configuration problems.

# 🗁 Understanding GNOME Extensions

### 🖆 What Is a GNOME Extension?

A GNOME Extension is a JavaScript-based add-on that interacts with GNOME Shell.

Extensions use GNOME Shell APIs to customize desktop behavior and appearance.

Examples include:

* Dash to Dock.
* User Themes.
* AppIndicator and KStatusNotifierItem Support.
* Just Perfection.
* Blur my Shell.
* Clipboard Indicator.
* Vitals.

Extensions can modify different parts of the desktop, depending on their implementation and permissions.

### 🖆 How Extensions Work

GNOME Shell loads installed extensions and manages their lifecycle.

A simplified architecture looks like this:

```mermaid
flowchart TD
    A[GNOME Desktop] --> B[GNOME Shell]
    B --> C[Extension Manager]
    C --> D[Installed Extensions]
    D --> E[Extension JavaScript]
    E --> F[GNOME Shell APIs]
    F --> G[Modified Desktop Behavior]
```

An extension typically contains:

* `metadata.json`: Extension identification and compatibility information.
* JavaScript source files: Extension implementation.
* `stylesheet.css`: Optional visual styling.
* `prefs.js`: Optional preferences interface.
* `schemas/`: Optional GSettings schemas for extension preferences.

Not every extension contains all these files.

### 🖆 Understand Extension States

An extension can have different operational states.

| State | Meaning |
|---|---|
| Enabled | Extension is active |
| Disabled | Extension is installed but inactive |
| Error | Extension encountered a problem |
| Outdated | Extension may not support the current GNOME Shell version |
| Uninstalled | Extension is not present |

The exact state information available depends on the GNOME version and management tool.

### 🖆 Understand User and System Extensions

GNOME extensions can be installed for an individual user or system-wide.

User extensions are commonly stored in:

```text
~/.local/share/gnome-shell/extensions/
```

System extensions are commonly stored in:

```text
/usr/share/gnome-shell/extensions/
```

User-installed extensions normally affect only the current user.

System-wide extensions may be available to multiple users.

### 🖆 Understand Extension UUIDs

Every GNOME Extension has a unique identifier called a UUID.

For example:

```text
user-theme@gnome-shell-extensions.gcampax.github.com
```

The UUID is used by GNOME tools to identify an extension.

You will use UUIDs when enabling, disabling, inspecting, or configuring extensions through the command line.

# 🗁 Preparing the Environment

### 🖆 Check the GNOME Shell Version

Run:

```bash
gnome-shell --version
```

Example output:

```text
GNOME Shell 46.0
```

The actual version depends on your Ubuntu release.

### 🖆 Check the Current Desktop Session

Run:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Inspect the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

GNOME Extensions are designed for GNOME Shell. Their compatibility and behavior depend on the installed GNOME Shell version and session.

### 🖆 Check the GNOME Extensions Command

Run:

```bash
command -v gnome-extensions
```

Display available commands:

```bash
gnome-extensions help
```

If the command is unavailable, verify that GNOME Shell and its associated desktop packages are installed correctly.

### 🖆 Open Extension Manager

Launch Extension Manager:

```bash
extension-manager
```

If it is not installed, Ubuntu users can install it through a supported package source.

For example, if the package is available in the configured repositories:

```bash
sudo apt update
sudo apt install gnome-shell-extension-manager
```

If the package is unavailable for your Ubuntu release, use the GNOME Extensions application or another supported installation method.

# 🗁 Inspecting Installed GNOME Extensions

### 🖆 List Installed Extensions

Run:

```bash
gnome-extensions list
```

This displays installed extensions known to the current GNOME user.

Example output:

```text
user-theme@gnome-shell-extensions.gcampax.github.com
ubuntu-dock@ubuntu.com
ubuntu-appindicators@ubuntu.com
```

The actual list depends on your installation.

### 🖆 List Enabled Extensions

Run:

```bash
gnome-extensions list --enabled
```

This displays extensions that are currently enabled.

### 🖆 List Disabled Extensions

Run:

```bash
gnome-extensions list --disabled
```

This displays installed extensions that are currently disabled.

### 🖆 Inspect an Extension's Information

Use:

```bash
gnome-extensions info EXTENSION_UUID
```

For example:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

The output may include:

* Extension name.
* UUID.
* Description.
* Version.
* Installation path.
* State.
* Whether the extension supports the current Shell version.

### 🖆 Identify Extension Directories

List user-installed extensions:

```bash
ls -lah ~/.local/share/gnome-shell/extensions/
```

List system-wide extensions:

```bash
ls -lah /usr/share/gnome-shell/extensions/
```

Some directories may not exist if no extensions have been installed in that location.

### 🖆 Find an Extension by Name

Search installed extension directories:

```bash
find ~/.local/share/gnome-shell/extensions/ -maxdepth 2 -name metadata.json
```

Search system-wide extension directories:

```bash
find /usr/share/gnome-shell/extensions/ -maxdepth 2 -name metadata.json
```

These commands help locate extension metadata files.

# 🗁 Enabling and Disabling Extensions

### 🖆 Understand the Extension UUID

Before changing an extension's state, identify its UUID.

Run:

```bash
gnome-extensions list
```

Copy the exact UUID from the output.

### 🖆 Enable an Extension

General syntax:

```bash
gnome-extensions enable EXTENSION_UUID
```

Example:

```bash
gnome-extensions enable ubuntu-dock@ubuntu.com
```

Check its state:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

### 🖆 Disable an Extension

General syntax:

```bash
gnome-extensions disable EXTENSION_UUID
```

Example:

```bash
gnome-extensions disable ubuntu-dock@ubuntu.com
```

Verify:

```bash
gnome-extensions list --disabled
```

### 🖆 Enable Multiple Extensions

You can enable multiple extensions with separate commands:

```bash
gnome-extensions enable EXTENSION_UUID_1
gnome-extensions enable EXTENSION_UUID_2
gnome-extensions enable EXTENSION_UUID_3
```

Replace the example identifiers with actual installed extension UUIDs.

### 🖆 Disable Multiple Extensions

Disable extensions individually:

```bash
gnome-extensions disable EXTENSION_UUID_1
gnome-extensions disable EXTENSION_UUID_2
gnome-extensions disable EXTENSION_UUID_3
```

### 🖆 Enable an Extension Graphically

Using Extension Manager:

1. Open Extension Manager.
2. Select the Installed section.
3. Locate the desired extension.
4. Find its activation switch.
5. Turn the switch on.
6. Verify that the extension becomes active.

### 🖆 Disable an Extension Graphically

1. Open Extension Manager.
2. Select the Installed section.
3. Locate the extension.
4. Turn its activation switch off.
5. Confirm that its functionality is no longer active.

### 🖆 Understand the Difference Between Disabling and Uninstalling

Disabling an extension does not remove its files.

Uninstalling an extension removes the installed extension from its installation location.

Use disabling when you want to temporarily stop an extension.

Use uninstalling when you no longer need the extension.

# 🗁 Opening Extension Preferences

### 🖆 Understand Extension Preferences

Some extensions provide configuration options.

These options allow users to customize extension behavior without modifying source code.

For example, a Dock extension may provide options for:

* Dock position.
* Icon size.
* Auto-hide behavior.
* Background opacity.
* Running application indicators.
* Multi-monitor behavior.

The available preferences depend on the extension.

### 🖆 List Available Extension Commands

Run:

```bash
gnome-extensions help
```

Inspect the help for the preference command:

```bash
gnome-extensions help prefs
```

### 🖆 Open Extension Preferences

General syntax:

```bash
gnome-extensions prefs EXTENSION_UUID
```

Example:

```bash
gnome-extensions prefs ubuntu-dock@ubuntu.com
```

If the extension provides a preferences interface, GNOME opens it.

Not all extensions provide configurable preferences.

### 🖆 Open Preferences Through Extension Manager

1. Open Extension Manager.
2. Select Installed.
3. Locate the extension.
4. Select its settings or preferences control.
5. Modify the available options.
6. Close the preferences window.
7. Verify the extension's behavior.

### 🖆 Understand Preferences Availability

An extension may not expose a graphical preferences interface.

Possible reasons include:

* The extension has no configurable options.
* The installed version does not provide a preferences application.
* Required preferences dependencies are unavailable.
* The extension's preferences interface is incompatible with the current environment.

You can inspect the extension's files to determine whether a preferences implementation exists.

# 🗁 Configuring Extensions Through GSettings

### 🖆 Understand Extension Configuration Schemas

Some extensions define their own GSettings schemas.

These schemas describe extension-specific configuration properties.

For example, an extension may define settings for:

* Dock icon size.
* Panel position.
* Animation behavior.
* Indicator visibility.
* Workspace behavior.

Extension schemas are normally associated with the extension's UUID.

### 🖆 Locate an Extension's Schema Files

Inspect an extension directory:

```bash
ls -lah ~/.local/share/gnome-shell/extensions/
```

Navigate to the relevant extension directory:

```bash
cd ~/.local/share/gnome-shell/extensions/EXTENSION_UUID
```

Look for a schema directory:

```bash
ls -lah schemas/
```

A schema directory may contain files such as:

```text
gschemas.compiled
org.gnome.shell.extensions.example.gschema.xml
```

The filenames depend on the extension.

### 🖆 List Extension Schema Keys

After identifying the schema ID, run:

```bash
gsettings list-keys SCHEMA_ID
```

For example:

```bash
gsettings list-keys org.gnome.shell.extensions.example
```

Replace the example schema ID with the actual one.

### 🖆 Read an Extension Setting

General syntax:

```bash
gsettings get SCHEMA_ID KEY
```

Example:

```bash
gsettings get org.gnome.shell.extensions.example position
```

The schema and key must exist in your installed extension.

### 🖆 Inspect a Setting's Description

Run:

```bash
gsettings describe SCHEMA_ID KEY
```

This displays the description defined by the schema.

### 🖆 Change an Extension Setting

General syntax:

```bash
gsettings set SCHEMA_ID KEY VALUE
```

For example, a Boolean preference might be changed with:

```bash
gsettings set org.gnome.shell.extensions.example show-indicator false
```

This is an illustrative example. Use the actual schema, key, and supported value from your installed extension.

### 🖆 Inspect Available Values

Run:

```bash
gsettings range SCHEMA_ID KEY
```

This identifies the key's accepted data type or range.

Always inspect the schema before modifying extension settings.

### 🖆 Understand Schema Compilation

Extensions that provide GSettings schemas generally include compiled schema data.

The compiled file is commonly named:

```text
gschemas.compiled
```

When developing or manually installing an extension, schema compilation may be necessary.

For example:

```bash
glib-compile-schemas ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/schemas/
```

Run this only when the extension provides schema source files and its installation instructions require compilation.

Package-managed extensions normally handle schema installation and compilation automatically.

# 🗁 Configuring Extensions with Dconf Editor

### 🖆 Open Dconf Editor

Run:

```bash
dconf-editor
```

Navigate to the extension configuration area:

```text
/org/gnome/shell/extensions/
```

The available paths depend on installed extensions.

### 🖆 Inspect Extension Preferences

Select an extension's configuration path.

Inspect:

* Available keys.
* Current values.
* Data types.
* Default values.
* Descriptions.

### 🖆 Modify an Extension Setting

If the extension exposes its settings through Dconf, you can modify supported values using Dconf Editor.

For example, a Boolean setting might control whether an indicator is displayed.

Change only settings whose purpose and accepted values you understand.

### 🖆 Compare Dconf and GSettings

GSettings is generally preferable when working with schema-backed extension preferences because it validates values against the schema.

Dconf Editor is useful for visually exploring stored configuration.

An extension's settings may not appear in Dconf if they are not backed by the Dconf GSettings backend or have no stored user values.

# 🗁 Managing Extensions Through the Terminal

### 🖆 Inspect Extension Help

Run:

```bash
gnome-extensions help
```

This displays available command-line operations.

### 🖆 Inspect Extension Status

Run:

```bash
gnome-extensions list --enabled
```

Check an individual extension:

```bash
gnome-extensions info EXTENSION_UUID
```

### 🖆 Open Preferences

Run:

```bash
gnome-extensions prefs EXTENSION_UUID
```

### 🖆 Enable an Extension

Run:

```bash
gnome-extensions enable EXTENSION_UUID
```

### 🖆 Disable an Extension

Run:

```bash
gnome-extensions disable EXTENSION_UUID
```

### 🖆 Uninstall an Extension

Inspect the available uninstall options:

```bash
gnome-extensions help uninstall
```

Use the supported syntax shown by your installed GNOME version.

For versions that support the standard UUID-based command:

```bash
gnome-extensions uninstall EXTENSION_UUID
```

Verify that the extension is no longer listed:

```bash
gnome-extensions list
```

System-wide extensions installed by Ubuntu packages should normally be removed through APT rather than manually deleting files.

# 🗁 Managing Extension Configuration Backups

### 🖆 Create a Backup Directory

Run:

```bash
mkdir -p ~/gnome-extension-backup
```

### 🖆 Back Up Extension Preferences

Export the relevant GNOME Shell extension configuration:

```bash
dconf dump /org/gnome/shell/extensions/ > ~/gnome-extension-backup/extensions.ini
```

This exports settings stored under that Dconf path.

It does not back up extension source code or guarantee that every extension stores its settings there.

### 🖆 Back Up User-Installed Extension Files

Create an archive:

```bash
tar -czf ~/gnome-extension-backup/user-extensions.tar.gz \
    -C ~/.local/share/gnome-shell extensions
```

This saves the user extension directory when it exists.

### 🖆 Inspect the Backup

List the archive contents:

```bash
tar -tzf ~/gnome-extension-backup/user-extensions.tar.gz
```

Inspect the configuration backup:

```bash
cat ~/gnome-extension-backup/extensions.ini
```

### 🖆 Restore Extension Preferences

Restore the Dconf configuration:

```bash
dconf load /org/gnome/shell/extensions/ < ~/gnome-extension-backup/extensions.ini
```

The corresponding extension versions should be installed before restoring their preferences.

### 🖆 Restore User Extension Files

Restore the archive:

```bash
mkdir -p ~/.local/share/gnome-shell
tar -xzf ~/gnome-extension-backup/user-extensions.tar.gz \
    -C ~/.local/share/gnome-shell
```

Verify the installed extensions:

```bash
gnome-extensions list
```

Extension preferences and extension source files are separate parts of a complete backup.

# 🗁 Understanding Extension Compatibility

### 🖆 GNOME Shell Version Compatibility

GNOME Shell changes its internal APIs over time.

An extension developed for an older GNOME version may not work correctly with a newer release.

Before installing an extension, check:

* Supported GNOME Shell versions.
* Latest release information.
* Known compatibility issues.
* Required dependencies.
* Maintenance status.

### 🖆 Inspect Extension Metadata

Locate the extension's `metadata.json` file.

For a user-installed extension:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

A metadata file may contain:

```json
{
  "uuid": "example@example.com",
  "name": "Example Extension",
  "description": "An example GNOME extension",
  "shell-version": [
    "45",
    "46"
  ]
}
```

This is an illustrative example.

The `shell-version` property identifies GNOME Shell versions declared as compatible by the extension.

### 🖆 Understand Extension API Changes

Compatibility problems may occur because:

* GNOME Shell APIs have changed.
* JavaScript modules have been reorganized.
* Deprecated functions have been removed.
* Extension lifecycle behavior has changed.
* Preferences interfaces use incompatible libraries.

An extension that installs successfully may still fail at runtime.

### 🖆 Avoid Blind Compatibility Overrides

Do not assume that adding a GNOME version to `metadata.json` makes an extension compatible.

A compatibility declaration does not update the extension's source code.

Use a release that explicitly supports your GNOME Shell version whenever possible.

# 🗁 Troubleshooting Extension Configuration Problems

### 🖆 Extension Does Not Enable

Inspect its information:

```bash
gnome-extensions info EXTENSION_UUID
```

Check the GNOME Shell version:

```bash
gnome-shell --version
```

Verify the extension's metadata and compatibility declarations.

Also inspect the extension's logs for JavaScript errors.

### 🖆 Extension Preferences Do Not Open

Try opening preferences from the terminal:

```bash
gnome-extensions prefs EXTENSION_UUID
```

If the command fails:

1. Verify the extension UUID.
2. Check whether the extension provides a preferences interface.
3. Inspect the extension's installation directory.
4. Check for missing dependencies.
5. Review GNOME Shell logs.

### 🖆 Extension Settings Are Missing

Inspect the extension directory:

```bash
find ~/.local/share/gnome-shell/extensions/EXTENSION_UUID -maxdepth 3 -type f
```

Look for:

* `metadata.json`
* `prefs.js`
* `schemas/`
* `gschemas.compiled`

An extension without a GSettings schema may manage its preferences through another mechanism or may have no configurable settings.

### 🖆 Extension Configuration Does Not Apply

Check the current value:

```bash
gsettings get SCHEMA_ID KEY
```

Inspect the setting description:

```bash
gsettings describe SCHEMA_ID KEY
```

Verify that the extension reads the setting and supports the selected value.

Some settings take effect immediately, while others may require the extension to reload or a new desktop session.

### 🖆 Extension Causes Desktop Problems

Disable the extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

If the desktop becomes stable, inspect the extension's version and recent changes.

You can also temporarily disable all user extensions using:

```bash
gnome-extensions disable --all
```

Check the command's supported options with:

```bash
gnome-extensions help disable
```

Use this operation carefully because it affects all enabled extensions for the current user.

### 🖆 Inspect GNOME Shell Logs

For the current boot:

```bash
journalctl -b /usr/bin/gnome-shell
```

For recent messages:

```bash
journalctl -b --no-pager | grep -iE 'gnome-shell|extension|javascript'
```

These logs may reveal extension errors and compatibility problems.

### 🖆 Restore an Extension's Default Preferences

If the extension uses a dedicated GSettings schema, inspect its keys first:

```bash
gsettings list-keys SCHEMA_ID
```

Reset an individual key:

```bash
gsettings reset SCHEMA_ID KEY
```

Reset all keys in a schema:

```bash
gsettings reset-recursively SCHEMA_ID
```

This resets the schema's user overrides to their defaults.

Use the correct schema for the extension. Resetting a schema can remove multiple custom preferences.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Installed Extensions

Run:

```bash
gnome-extensions list
```

Then run:

```bash
gnome-extensions list --enabled
```

Identify:

* Total installed extensions.
* Enabled extensions.
* Disabled extensions.

### 🖆 Exercise: Inspect Extension Metadata

Choose an installed user extension.

Locate its directory:

```bash
ls ~/.local/share/gnome-shell/extensions/
```

Read its metadata:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Record:

* Extension name.
* UUID.
* Description.
* Declared GNOME Shell versions.

### 🖆 Exercise: Enable and Disable an Extension

Choose a nonessential installed extension.

Disable it:

```bash
gnome-extensions disable EXTENSION_UUID
```

Verify:

```bash
gnome-extensions list --disabled
```

Enable it again:

```bash
gnome-extensions enable EXTENSION_UUID
```

Verify:

```bash
gnome-extensions list --enabled
```

### 🖆 Exercise: Open Extension Preferences

Run:

```bash
gnome-extensions prefs EXTENSION_UUID
```

Alternatively, use Extension Manager.

Inspect the available preferences and identify at least three configurable options if the extension provides them.

### 🖆 Exercise: Inspect Extension Settings

Identify an extension that provides a GSettings schema.

List available schemas:

```bash
gsettings list-schemas | grep '^org.gnome.shell.extensions'
```

Locate the relevant schema and list its keys:

```bash
gsettings list-keys SCHEMA_ID
```

Inspect one setting:

```bash
gsettings get SCHEMA_ID KEY
```

Record its type and description.

### 🖆 Exercise: Back Up Extension Preferences

Create a backup directory:

```bash
mkdir -p ~/gnome-extension-backup
```

Export the extension configuration:

```bash
dconf dump /org/gnome/shell/extensions/ > ~/gnome-extension-backup/extensions.ini
```

Inspect the generated file:

```bash
less ~/gnome-extension-backup/extensions.ini
```

### 🖆 Exercise: Troubleshoot an Extension

Choose an extension that is disabled or not functioning correctly.

Perform the following steps:

1. Inspect its information.
2. Check the GNOME Shell version.
3. Read its metadata file.
4. Verify its compatibility declaration.
5. Inspect its preferences.
6. Review relevant GNOME Shell logs.
7. Enable or disable the extension as appropriate.
8. Record the result.

Do not modify extension source files during this exercise.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a GNOME Extension?
2. Which programming language is commonly used to implement GNOME Extensions?
3. What is the purpose of `metadata.json`?
4. What is an extension UUID?
5. Where are user-installed extensions commonly stored?
6. Where are system-wide extensions commonly stored?
7. Which command lists installed extensions?
8. Which command lists enabled extensions?
9. Which command displays extension information?
10. How do you enable an extension?
11. How do you disable an extension?
12. Which command opens extension preferences?
13. What is the purpose of an extension GSettings schema?
14. How can you list extension schema keys?
15. How can you inspect an extension setting's data type?
16. What is the purpose of Dconf Editor?
17. What does the `shell-version` property describe?
18. Why does changing `metadata.json` not guarantee compatibility?
19. How can you inspect GNOME Shell logs?
20. How can you reset an extension's GSettings preferences?
21. What is the difference between disabling and uninstalling an extension?
22. Why should extension preferences and source files be backed up separately?

### 🖆 Answers

1. An add-on that modifies or extends GNOME Shell functionality.
2. JavaScript.
3. It describes the extension's identity, version, compatibility, and other metadata.
4. A unique identifier used to identify the extension.
5. `~/.local/share/gnome-shell/extensions/`.
6. `/usr/share/gnome-shell/extensions/`.
7. `gnome-extensions list`.
8. `gnome-extensions list --enabled`.
9. `gnome-extensions info EXTENSION_UUID`.
10. `gnome-extensions enable EXTENSION_UUID`.
11. `gnome-extensions disable EXTENSION_UUID`.
12. `gnome-extensions prefs EXTENSION_UUID`.
13. It defines configurable settings and their accepted values.
14. `gsettings list-keys SCHEMA_ID`.
15. `gsettings range SCHEMA_ID KEY`.
16. It provides a graphical interface for browsing and modifying Dconf settings.
17. It identifies GNOME Shell versions declared compatible by the extension.
18. Compatibility depends on the extension's implementation and the APIs it uses.
19. Use `journalctl` to inspect GNOME Shell logs.
20. Use `gsettings reset` or `gsettings reset-recursively` with the appropriate schema.
21. Disabling stops an extension from running; uninstalling removes its installed files.
22. Configuration values and extension source files are separate data that must be restored independently.

# 🗁 Key Takeaways

* GNOME Extensions customize the behavior and appearance of GNOME Shell.
* Every extension has a unique UUID.
* The `gnome-extensions` command manages installed extensions.
* Extension Manager provides a graphical management interface.
* Some extensions expose preferences through GSettings schemas.
* Dconf Editor can help inspect extension configuration.
* Extension compatibility depends on the GNOME Shell version and APIs.
* Extension metadata helps identify declared compatibility.
* GNOME Shell logs are useful for troubleshooting.
* Back up extension preferences and extension source files separately.

# 🗁 Further Reading

* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [GNOME Shell Source Code](https://gitlab.gnome.org/GNOME/gnome-shell)
* [GNOME Shell Extensions Documentation](https://gjs.guide/extensions/)
* [Extension Manager](https://github.com/mjakeman/extension-manager)
* [GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [Dconf Documentation](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html)
* [Ubuntu Desktop Documentation](https://help.ubuntu.com/)
