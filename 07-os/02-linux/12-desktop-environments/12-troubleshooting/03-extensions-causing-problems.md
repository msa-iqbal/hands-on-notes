# GNOME Extensions Causing Problems

GNOME Shell extensions add functionality and customization options to the GNOME desktop environment.

They can modify:

* The top bar.
* The Ubuntu Dock.
* Application menus.
* Workspaces.
* Window management.
* Desktop indicators.
* System menus.
* Notifications.
* Desktop appearance.
* Keyboard shortcuts.

Extensions run as part of the GNOME Shell environment. Because they interact with desktop components, incompatible or malfunctioning extensions can affect the entire desktop session.

Common symptoms include:

* GNOME Shell crashes or freezes.
* The top bar disappears.
* The Activities Overview stops responding.
* The Dock does not appear.
* Desktop menus become unresponsive.
* Extensions fail to load.
* GNOME Shell displays compatibility errors.
* High CPU or memory usage.
* Desktop behavior changes after a GNOME update.

This guide explains how to identify, diagnose, disable, repair, and remove problematic GNOME extensions.

# 🗁 Understanding GNOME Extension Architecture

### 🖆 What Is a GNOME Extension?

A GNOME Shell extension is a JavaScript-based component that modifies or extends GNOME Shell functionality.

An extension typically contains:

* `metadata.json` — extension identification and compatibility metadata.
* `extension.js` — main extension implementation.
* `prefs.js` — optional preferences interface.
* `stylesheet.css` — optional visual styling.
* Additional JavaScript modules and resources.

Example structure:

```text
example-extension/
├── metadata.json
├── extension.js
├── prefs.js
├── stylesheet.css
└── schemas/
    └── org.gnome.shell.extensions.example.gschema.xml
```

Not every extension contains all these files.

### 🖆 How Extensions Interact with GNOME Shell

GNOME Shell loads enabled extensions into its desktop environment.

```mermaid
flowchart TD
    A[GNOME Session Starts] --> B[GNOME Shell Starts]
    B --> C[Extension Manager]
    C --> D[Read Installed Extensions]
    D --> E{Extension Enabled?}
    E -->|Yes| F[Load Extension]
    E -->|No| G[Keep Extension Disabled]
    F --> H[Extension Interacts with Shell]
    H --> I[Desktop Features Modified]
```

An extension can interact with GNOME Shell components and other desktop services.

A failure in an extension can therefore affect more than the extension's own interface.

### 🖆 Extension UUID

Every GNOME Shell extension has a unique identifier called its UUID.

For example:

```text
user-theme@gnome-shell-extensions.gcampax.github.com
```

The UUID identifies the extension when using GNOME extension management commands.

Inspect an extension's UUID:

```bash
gnome-extensions list
```

# 🗁 Common Causes of Extension Problems

### 🖆 GNOME Version Incompatibility

An extension may support only specific GNOME Shell versions.

After a GNOME upgrade, an extension may:

* Stop loading.
* Produce JavaScript errors.
* Lose access to previously available APIs.
* Display an incompatibility message.
* Cause unexpected desktop behavior.

### 🖆 Outdated Extension Code

Extensions depend on GNOME Shell interfaces that can change between releases.

An extension that worked with an older GNOME release may require an update.

### 🖆 Conflicting Extensions

Two extensions may modify the same desktop component.

For example:

* Two Dock extensions may compete for the same screen area.
* Multiple top-bar extensions may modify panel indicators.
* Window-management extensions may conflict over keyboard shortcuts.
* Theme extensions may interfere with desktop styling.

### 🖆 Incorrect Extension Configuration

An extension may have invalid or unsupported configuration values.

This can cause:

* Missing interface elements.
* Broken extension preferences.
* Runtime errors.
* Unexpected behavior.

### 🖆 Missing Dependencies

Some extensions require additional applications, libraries, commands, or GNOME components.

If a dependency is unavailable, the extension may not work correctly.

### 🖆 Interrupted Extension Installation

An extension installation may be incomplete because of:

* Network interruptions.
* Incorrect permissions.
* Corrupted files.
* Incomplete downloads.
* Failed updates.

### 🖆 Multiple Extensions Modifying the Same Component

An extension may conflict with another extension even when both are individually compatible with the installed GNOME version.

The interaction between extensions can be more important than their individual compatibility.

# 🗁 Identifying Installed GNOME Extensions

### 🖆 List All Installed Extensions

Run:

```bash
gnome-extensions list
```

Example output:

```text
ubuntu-dock@ubuntu.com
user-theme@gnome-shell-extensions.gcampax.github.com
appindicatorsupport@rgcjonas.gmail.com
```

The exact list depends on the installed Ubuntu release and extensions.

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

### 🖆 Inspect a Specific Extension

Use:

```bash
gnome-extensions info EXTENSION_UUID
```

Example:

```bash
gnome-extensions info user-theme@gnome-shell-extensions.gcampax.github.com
```

The command displays information such as:

* UUID.
* Name.
* Description.
* Version.
* Extension state.
* Installation path.
* Supported Shell versions, when available.

### 🖆 Inspect Extension Installation Directories

User-installed extensions are commonly stored in:

```text
~/.local/share/gnome-shell/extensions/
```

System-wide extensions are commonly stored in:

```text
/usr/share/gnome-shell/extensions/
```

List user-installed extensions:

```bash
ls ~/.local/share/gnome-shell/extensions/
```

List system-wide extensions:

```bash
ls /usr/share/gnome-shell/extensions/
```

Some directories may not exist if no extensions are installed in those locations.

# 🗁 Checking GNOME Shell Compatibility

### 🖆 Check the GNOME Shell Version

Run:

```bash
gnome-shell --version
```

Example:

```text
GNOME Shell 46.0
```

The installed version depends on the Ubuntu release and update level.

### 🖆 Inspect Extension Metadata

Each extension normally contains a `metadata.json` file.

Example:

```json
{
  "uuid": "example-extension@example.com",
  "name": "Example Extension",
  "description": "An example GNOME Shell extension",
  "shell-version": [
    "45",
    "46"
  ],
  "version": 1
}
```

Important fields:

* `uuid` identifies the extension.
* `name` provides its display name.
* `description` describes its functionality.
* `shell-version` lists supported GNOME Shell versions.
* `version` identifies the extension version.

Inspect an installed extension:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Replace `EXTENSION_UUID` with the actual directory name.

### 🖆 Compare Supported Versions

Compare the installed GNOME Shell version with the extension's declared supported versions.

For example:

```text
Installed GNOME Shell: 46
Extension supports: 45, 46
```

This indicates that GNOME 46 is listed as supported.

However, metadata compatibility alone does not guarantee that the extension works correctly. Runtime code may still contain errors.

### 🖆 Avoid Editing Compatibility Metadata as a Fix

Manually adding a GNOME version to `shell-version` does not make an extension compatible.

It only changes the declared compatibility information.

The extension's JavaScript code must actually support the installed GNOME Shell APIs.

# 🗁 Disabling Problematic Extensions

### 🖆 Disable One Extension

Use:

```bash
gnome-extensions disable EXTENSION_UUID
```

Example:

```bash
gnome-extensions disable user-theme@gnome-shell-extensions.gcampax.github.com
```

Replace the UUID with the extension causing the problem.

### 🖆 Disable All Extensions

For diagnostic purposes:

```bash
gnome-extensions disable --all
```

This disables all currently enabled GNOME Shell extensions.

The GNOME desktop should then run without their modifications.

### 🖆 Verify Extension Status

Run:

```bash
gnome-extensions list --enabled
```

Confirm that the problematic extension is no longer listed.

### 🖆 Re-enable an Extension

Use:

```bash
gnome-extensions enable EXTENSION_UUID
```

Example:

```bash
gnome-extensions enable user-theme@gnome-shell-extensions.gcampax.github.com
```

Re-enable extensions individually after testing.

# 🗁 Finding the Extension Causing the Problem

### 🖆 Method 1: Disable All Extensions

If GNOME Shell becomes unstable or behaves unexpectedly:

```bash
gnome-extensions disable --all
```

Check whether the desktop returns to normal behavior.

If the problem disappears, an extension or interaction between extensions is a likely cause.

### 🖆 Method 2: Enable Extensions One at a Time

Start with all extensions disabled.

List installed extensions:

```bash
gnome-extensions list --disabled
```

Enable one extension:

```bash
gnome-extensions enable EXTENSION_UUID
```

Observe the desktop.

Repeat the process for each extension.

When the problem returns, investigate the most recently enabled extension.

### 🖆 Method 3: Use a Binary Isolation Strategy

When many extensions are installed, testing them individually can take time.

A binary isolation approach can reduce the number of tests.

For example, if 16 extensions are enabled:

1. Disable all extensions.
2. Enable half of them.
3. Check whether the problem returns.
4. If it returns, investigate that group.
5. If it does not, investigate the other group.
6. Repeat until the problematic extension or combination is identified.

This approach works best when the problem is reproducible and caused by one extension.

If multiple extensions interact, additional combination testing may be necessary.

### 🖆 Method 4: Inspect GNOME Shell Logs

Search current boot logs:

```bash
journalctl -b | grep -iE 'extension|gnome-shell|javascript'
```

Follow GNOME Shell logs:

```bash
journalctl -f /usr/bin/gnome-shell
```

Search for a specific extension UUID:

```bash
journalctl -b | grep 'EXTENSION_UUID'
```

Look for:

* JavaScript exceptions.
* Missing modules.
* Undefined functions.
* Unsupported methods.
* Extension loading failures.
* Permission errors.

# 🗁 Troubleshooting Common Extension Problems

### 🖆 Problem: Extension Is Installed but Not Enabled

Check its status:

```bash
gnome-extensions info EXTENSION_UUID
```

Enable it:

```bash
gnome-extensions enable EXTENSION_UUID
```

If it fails to enable, inspect the GNOME Shell logs.

### 🖆 Problem: Extension Is Incompatible with the GNOME Version

Check the installed GNOME Shell version:

```bash
gnome-shell --version
```

Inspect the extension metadata:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Resolution:

* Check for an updated extension release.
* Review the extension's official documentation.
* Verify supported GNOME versions.
* Use an alternative extension if the original is no longer maintained.

### 🖆 Problem: Extension Settings Are Not Working

Inspect the extension's information:

```bash
gnome-extensions info EXTENSION_UUID
```

Open its preferences:

```bash
gnome-extensions prefs EXTENSION_UUID
```

If the preferences interface fails:

* Check whether the extension provides a preferences application.
* Inspect GNOME Shell logs.
* Check whether required schemas are installed.
* Verify the extension's configuration files.

### 🖆 Problem: Extension Causes High CPU Usage

Inspect GNOME Shell resource usage:

```bash
top
```

Alternatively:

```bash
htop
```

Find the GNOME Shell process:

```bash
pgrep -a gnome-shell
```

Inspect the process:

```bash
ps -p "$(pgrep -n gnome-shell)" -o pid,pcpu,pmem,comm
```

Disable suspicious extensions individually.

If resource usage decreases after disabling one extension, investigate its implementation and configuration.

### 🖆 Problem: Top Bar Disappears

Possible causes include:

* A top-bar customization extension.
* A panel modification extension.
* A GNOME Shell JavaScript error.
* An incompatible theme extension.

Disable all extensions:

```bash
gnome-extensions disable --all
```

If the top bar returns, enable extensions individually to identify the conflict.

### 🖆 Problem: Dock Disappears

Possible causes include:

* Ubuntu Dock extension failure.
* A third-party Dock conflict.
* An incompatible extension update.
* Incorrect Dock configuration.

Inspect installed extensions:

```bash
gnome-extensions list
```

Check the Ubuntu Dock extension:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

If the extension is available but disabled:

```bash
gnome-extensions enable ubuntu-dock@ubuntu.com
```

The UUID may differ in other GNOME distributions.

### 🖆 Problem: Activities Overview Stops Responding

Possible causes include:

* An extension modifying the overview.
* A window-management extension conflict.
* A JavaScript exception.
* GNOME Shell resource exhaustion.

Disable all extensions:

```bash
gnome-extensions disable --all
```

Then inspect the logs:

```bash
journalctl -b | grep -iE 'overview|extension|gnome-shell'
```

### 🖆 Problem: GNOME Shell Crashes After Enabling an Extension

Possible causes include:

* Unsupported Shell APIs.
* Invalid JavaScript.
* Missing dependencies.
* Extension conflicts.
* Corrupted extension files.

Try disabling the extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

If the desktop is difficult to operate, switch to a TTY with:

```text
Ctrl + Alt + F3
```

Log in and disable the extension from the terminal.

Return to the graphical session using the appropriate function key for the system, commonly `Ctrl + Alt + F2` or `Ctrl + Alt + F1`.

The graphical session's TTY assignment varies by distribution and configuration.

### 🖆 Problem: Extension Does Not Appear in Extension Manager

Check whether it is installed:

```bash
gnome-extensions list
```

Inspect common extension directories:

```bash
ls ~/.local/share/gnome-shell/extensions/
ls /usr/share/gnome-shell/extensions/
```

Verify that:

* The extension directory exists.
* `metadata.json` exists.
* The UUID matches the directory name.
* The extension is installed in a recognized location.
* The extension installation is complete.

# 🗁 Managing Extension Configuration

### 🖆 Inspect Extension Settings Schema

Extensions may provide GSettings schemas for their preferences.

List available schemas:

```bash
gsettings list-schemas | grep gnome.shell.extensions
```

Inspect the keys of a specific schema:

```bash
gsettings list-keys SCHEMA_ID
```

Replace `SCHEMA_ID` with the actual schema identifier.

### 🖆 Read Extension Configuration

Read all settings from a schema:

```bash
gsettings list-recursively SCHEMA_ID
```

Read one setting:

```bash
gsettings get SCHEMA_ID KEY_NAME
```

### 🖆 Reset One Extension Setting

Reset an individual key:

```bash
gsettings reset SCHEMA_ID KEY_NAME
```

This restores the default value defined by the schema.

### 🖆 Reset All Settings in an Extension Schema

Reset all keys in a schema:

```bash
gsettings reset-recursively SCHEMA_ID
```

This resets the schema's settings, not the extension's installed files.

Use the exact schema ID provided by the extension.

### 🖆 Inspect Extension Configuration Files

User-specific extension settings and files may exist under:

```text
~/.config/
~/.local/share/gnome-shell/
```

The exact location depends on the extension.

Avoid deleting configuration files without first identifying their purpose.

# 🗁 Reinstalling a Broken Extension

### 🖆 Identify the Extension Location

Inspect the extension:

```bash
gnome-extensions info EXTENSION_UUID
```

Find the installation directory.

### 🖆 Remove a User-Installed Extension

If the extension is installed under the user directory:

```bash
rm -rf ~/.local/share/gnome-shell/extensions/EXTENSION_UUID
```

This removes the extension's files.

Check the directory carefully before running the command.

### 🖆 Reinstall an Extension from a Trusted Source

Use the official GNOME Extensions website:

[https://extensions.gnome.org/](https://extensions.gnome.org/)

Verify that the extension supports the installed GNOME Shell version.

Alternatively, install distribution-packaged extensions through APT when available.

### 🖆 Reinstall Ubuntu-Packaged Extensions

For an extension supplied by an Ubuntu package, identify its package:

```bash
dpkg -S /usr/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

If the package is known, reinstall it:

```bash
sudo apt install --reinstall PACKAGE_NAME
```

Replace `PACKAGE_NAME` with the actual package name.

### 🖆 Verify the Reinstallation

Run:

```bash
gnome-extensions list
```

Inspect the extension:

```bash
gnome-extensions info EXTENSION_UUID
```

Enable it:

```bash
gnome-extensions enable EXTENSION_UUID
```

Check the desktop and review logs for errors.

# 🗁 Recovering GNOME When Extensions Break the Desktop

### 🖆 Access a TTY

When the graphical session is unusable:

```text
Ctrl + Alt + F3
```

Log in using the account credentials.

### 🖆 Disable All Extensions

Run:

```bash
gnome-extensions disable --all
```

### 🖆 Inspect the Enabled Extension List

Run:

```bash
gnome-extensions list --enabled
```

The list should be empty if all extensions were successfully disabled.

### 🖆 Inspect GNOME Shell Logs

Run:

```bash
journalctl -b | grep -iE 'gnome-shell|extension|javascript'
```

Identify the extension associated with the errors.

### 🖆 Return to the Graphical Session

Switch back using the appropriate graphical-session TTY.

If necessary, log out and start a fresh GNOME session.

### 🖆 Re-enable Stable Extensions

After recovery, enable extensions one at a time:

```bash
gnome-extensions enable EXTENSION_UUID
```

Verify that the desktop remains stable before enabling another extension.

# 🗁 Preventing Future Extension Problems

### 🖆 Check Compatibility Before Installation

Before installing an extension:

* Check supported GNOME Shell versions.
* Review recent maintenance activity.
* Read issue reports.
* Check extension permissions and dependencies.
* Prefer official or trusted sources.

### 🖆 Avoid Installing Duplicate Functionality

Avoid enabling multiple extensions that perform the same task.

Examples include:

* Multiple Dock replacements.
* Multiple top-bar modification extensions.
* Multiple workspace managers.
* Multiple application-menu extensions.

### 🖆 Maintain an Extension Inventory

List installed extensions:

```bash
gnome-extensions list
```

Save the list:

```bash
gnome-extensions list > ~/gnome-extensions.txt
```

Save enabled extensions separately:

```bash
gnome-extensions list --enabled > ~/enabled-gnome-extensions.txt
```

This provides a simple record for troubleshooting or rebuilding a desktop configuration.

### 🖆 Back Up Extension Configuration

Back up user-installed extension files:

```bash
mkdir -p ~/gnome-backup
cp -a ~/.local/share/gnome-shell/extensions ~/gnome-backup/
```

Back up extension-related GSettings configuration:

```bash
dconf dump /org/gnome/shell/extensions/ > ~/gnome-backup/extensions.dconf
```

This command exports settings stored under that dconf path.

Not every extension stores its configuration there, so this backup may not include every extension preference.

### 🖆 Review Extensions After GNOME Updates

After upgrading GNOME:

1. Check the installed GNOME Shell version.
2. Review extension compatibility.
3. Inspect enabled extensions.
4. Update supported extensions.
5. Disable incompatible extensions.
6. Verify desktop stability.

# 🗁 Practical Troubleshooting Workflow

### 🖆 Step 1: Identify the Symptoms

Determine what is malfunctioning:

* Top bar.
* Dock.
* Activities Overview.
* Application menus.
* Window management.
* Notifications.
* Desktop performance.

### 🖆 Step 2: Inspect Enabled Extensions

Run:

```bash
gnome-extensions list --enabled
```

Record the enabled extensions.

### 🖆 Step 3: Disable All Extensions

Run:

```bash
gnome-extensions disable --all
```

Check whether the problem disappears.

### 🖆 Step 4: Inspect GNOME Shell Logs

Run:

```bash
journalctl -b | grep -iE 'extension|gnome-shell|javascript'
```

Identify errors associated with extension UUIDs.

### 🖆 Step 5: Test Extensions Individually

Enable extensions one at a time.

Observe the desktop after each activation.

### 🖆 Step 6: Check Compatibility

Inspect:

```bash
gnome-shell --version
```

Then compare the installed version with the extension's metadata.

### 🖆 Step 7: Repair or Remove the Extension

Depending on the cause:

* Update the extension.
* Reset its settings.
* Reinstall its package.
* Remove corrupted files.
* Replace an unsupported extension.

### 🖆 Step 8: Verify Desktop Stability

Check:

* GNOME Shell responsiveness.
* Top bar behavior.
* Dock behavior.
* Activities Overview.
* CPU and memory usage.
* Extension logs.

# 🗁 Practical Exercises

### 🖆 Exercise: Inventory Installed Extensions

Run:

```bash
gnome-extensions list
```

Save the output:

```bash
gnome-extensions list > ~/all-extensions.txt
```

Identify which extensions are installed.

### 🖆 Exercise: Inspect Enabled Extensions

Run:

```bash
gnome-extensions list --enabled
```

Record the enabled extensions.

### 🖆 Exercise: Inspect Extension Metadata

Choose an installed extension and inspect its metadata:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Identify its UUID, version, and supported GNOME Shell versions.

Use the actual extension path if it is installed system-wide.

### 🖆 Exercise: Disable and Re-enable an Extension

Choose a nonessential extension.

Disable it:

```bash
gnome-extensions disable EXTENSION_UUID
```

Verify:

```bash
gnome-extensions list --enabled
```

Re-enable it:

```bash
gnome-extensions enable EXTENSION_UUID
```

Observe the desktop behavior.

### 🖆 Exercise: Diagnose an Extension Conflict

Perform the following:

1. Record enabled extensions.
2. Disable all extensions.
3. Verify whether the desktop problem disappears.
4. Enable half of the extensions.
5. Test the desktop.
6. Narrow down the problematic group.
7. Identify the extension or extension combination.
8. Document the result.

### 🖆 Exercise: Inspect Extension Logs

Run:

```bash
journalctl -b | grep -iE 'extension|gnome-shell|javascript'
```

Identify any extension-related errors.

Record the relevant extension UUID and error message.

### 🖆 Exercise: Back Up Extension Configuration

Run:

```bash
mkdir -p ~/gnome-backup
```

Save the extension list:

```bash
gnome-extensions list > ~/gnome-backup/all-extensions.txt
```

Export extension settings:

```bash
dconf dump /org/gnome/shell/extensions/ > ~/gnome-backup/extensions.dconf
```

Verify the backup files:

```bash
ls -lh ~/gnome-backup/
```

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a GNOME Shell extension?
2. What is an extension UUID?
3. Where are user-installed GNOME extensions commonly stored?
4. How can you list installed extensions?
5. How can you list enabled extensions?
6. How can you inspect an extension's metadata?
7. Why can a GNOME update break an extension?
8. Why is manually editing `shell-version` not a reliable compatibility fix?
9. How can you disable all extensions?
10. How can you identify a problematic extension?
11. What is a binary isolation strategy?
12. How can you inspect GNOME Shell logs?
13. How can you inspect an extension's settings?
14. How can you recover GNOME when the graphical desktop is unusable?
15. Why should duplicate extension functionality be avoided?
16. What is the purpose of backing up extension configuration?

### 🖆 Answers

1. A JavaScript-based component that adds or modifies GNOME Shell functionality.
2. A unique identifier used to identify and manage an extension.
3. `~/.local/share/gnome-shell/extensions/`.
4. `gnome-extensions list`.
5. `gnome-extensions list --enabled`.
6. Inspect its `metadata.json` file.
7. GNOME Shell APIs and internal behavior can change between releases.
8. It changes declared metadata without making incompatible JavaScript code compatible.
9. `gnome-extensions disable --all`.
10. Disable all extensions and enable them individually while testing.
11. A method that repeatedly divides a group of extensions to narrow down the source of a problem.
12. `journalctl -b | grep -iE 'extension|gnome-shell|javascript'`.
13. Use the extension's GSettings schema or `gnome-extensions prefs`.
14. Switch to a TTY and disable problematic extensions from the terminal.
15. Extensions modifying the same desktop component may conflict.
16. It helps restore or reproduce a working desktop configuration.

# 🗁 Key Takeaways

* GNOME extensions modify the desktop shell and can affect overall session stability.
* Every extension has a unique UUID.
* User-installed extensions commonly reside in `~/.local/share/gnome-shell/extensions/`.
* GNOME Shell version compatibility should be checked before installing or updating extensions.
* Disabling all extensions is a useful diagnostic step.
* Enabling extensions individually helps isolate conflicts.
* GNOME Shell logs provide information about extension failures.
* Extension settings can be inspected and reset through GSettings.
* TTY access provides a recovery path when the graphical session becomes unusable.
* Extension inventories and configuration backups simplify troubleshooting.
* Avoid unnecessary extensions and duplicate functionality.

# 🗁 Further Reading

* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [GNOME Shell Documentation](https://gnome.pages.gitlab.gnome.org/gnome-shell/)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [GNOME Shell Extensions Documentation](https://gjs.guide/extensions/)
* [GJS Documentation](https://gjs.guide/)
* [GNOME GitLab](https://gitlab.gnome.org/GNOME)
* [Ubuntu Documentation](https://help.ubuntu.com/)
