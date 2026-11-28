# Troubleshooting Broken GNOME Extensions in Ubuntu

GNOME Extensions add functionality to the GNOME desktop environment, but problems can occur when extensions become incompatible, encounter runtime errors, or conflict with other extensions.

A broken extension may cause missing interface elements, unexpected desktop behavior, GNOME Shell errors, or performance problems.

This document explains how to identify, diagnose, troubleshoot, disable, repair, and remove problematic GNOME Extensions in Ubuntu.

# 🗁 Common GNOME Extension Problems

Common extension problems include:

* Extension fails to enable.
* Extension is reported as incompatible.
* Extension disappears after a system update.
* Top bar elements stop working.
* Ubuntu Dock behaves unexpectedly.
* Application indicators disappear.
* Activities Overview becomes unresponsive.
* Extension preferences fail to open.
* GNOME Shell displays JavaScript errors.
* Desktop performance becomes slow.
* GNOME Shell restarts unexpectedly.
* Multiple extensions conflict with each other.

Identifying when the problem started is an important first step in troubleshooting.

# 🗁 Check the GNOME Shell Version

An extension may stop working after a GNOME Shell update.

Check the installed version:

```bash
gnome-shell --version
```

Example output:

```text
GNOME Shell 46.0
```

Check the installed Ubuntu release:

```bash
lsb_release -a
```

Check the GNOME Shell package version:

```bash
apt policy gnome-shell
```

Compare the installed version with the extension's supported versions.

# 🗁 List Installed Extensions

Display all installed extensions:

```bash
gnome-extensions list
```

Display enabled extensions:

```bash
gnome-extensions list --enabled
```

Display disabled extensions:

```bash
gnome-extensions list --disabled
```

These commands help identify which extensions are installed and currently active.

# 🗁 Inspect Extension Information

Use `gnome-extensions info` to inspect a specific extension.

```bash
gnome-extensions info EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual extension identifier.

The output can provide information about:

* Extension name.
* Extension UUID.
* Extension version.
* Installation path.
* Current activation state.
* Available configuration information.

Example:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

The extension UUID may differ depending on the installed extension package.

# 🗁 Disable a Problematic Extension

Disabling an extension is usually the first troubleshooting action.

```bash
gnome-extensions disable EXTENSION_UUID
```

For example:

```bash
gnome-extensions disable ubuntu-dock@ubuntu.com
```

Disabling an extension stops its functionality without removing its installed files or preferences.

If the desktop problem disappears after disabling the extension, the extension may be responsible.

# 🗁 Enable an Extension Again

After investigating or correcting the problem, enable the extension:

```bash
gnome-extensions enable EXTENSION_UUID
```

For example:

```bash
gnome-extensions enable ubuntu-dock@ubuntu.com
```

If the extension fails again, inspect its compatibility and logs before attempting further changes.

# 🗁 Disable All User Extensions

If you cannot identify the problematic extension, temporarily disable user-installed extensions.

```bash
gnome-extensions disable --all
```

This is useful for testing whether a user-installed extension is causing the problem.

The command does not uninstall extensions.

Ubuntu and system-installed extensions may be managed differently depending on their installation method and desktop configuration. Do not assume that disabling all user extensions disables every system extension.

Re-enable extensions individually after testing.

# 🗁 Re-enable Extensions Individually

After disabling extensions, enable them one at a time.

Example:

```bash
gnome-extensions enable clipboard-indicator@tudmotu.com
```

Test the desktop after each activation.

A systematic approach makes it easier to identify the extension responsible for the problem.

Recommended procedure:

* Enable one extension.
* Test its functionality.
* Check the desktop for errors.
* Review logs if necessary.
* Continue with the next extension.
* Stop when the problem reappears.

# 🗁 Check GNOME Shell Logs

GNOME Shell logs are essential for diagnosing extension failures.

Display GNOME Shell messages from the current boot:

```bash
journalctl -b /usr/bin/gnome-shell
```

Follow new messages:

```bash
journalctl -f /usr/bin/gnome-shell
```

Display user-session logs:

```bash
journalctl --user -b
```

Search for extension-related messages:

```bash
journalctl -b | grep -i extension
```

Search for JavaScript errors:

```bash
journalctl -b | grep -Ei 'javascript|exception|error'
```

These logs can reveal missing modules, undefined functions, failed extension activation, and runtime exceptions.

# 🗁 Identify JavaScript Errors

GNOME Extensions commonly use JavaScript through GJS.

An extension can fail when it references an unavailable API or encounters an unexpected runtime condition.

Typical errors include:

**TypeError**

An operation is performed on an unexpected or undefined value.

**ReferenceError**

The extension references a variable or identifier that does not exist.

**ImportError**

A required module cannot be imported.

**SyntaxError**

The JavaScript source contains invalid syntax.

**API-related errors**

An extension uses a GNOME Shell API that has changed or is unavailable.

Search the journal for these errors:

```bash
journalctl -b | grep -Ei 'TypeError|ReferenceError|ImportError|SyntaxError'
```

Use the surrounding log messages to identify the extension and source location involved.

# 🗁 Troubleshoot Extension Compatibility

An extension may become incompatible after a GNOME Shell upgrade.

Inspect the extension metadata:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Check the supported Shell versions:

```bash
jq -r '."shell-version"[]' \
  ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Check the installed GNOME Shell version:

```bash
gnome-shell --version
```

If the installed version is not supported:

* Check for an updated extension release.
* Review the extension's source repository.
* Check reported compatibility issues.
* Look for a maintained alternative.
* Disable the extension if it causes instability.

Do not blindly modify the `shell-version` property. Changing metadata does not repair incompatible JavaScript code or restore removed GNOME Shell APIs.

# 🗁 Troubleshoot Missing Extension Preferences

Some extensions provide configuration interfaces through GNOME's extension preferences system.

Open Extension Manager:

```bash
extension-manager
```

Select the extension and open its preferences.

You can also use the GNOME Extensions command:

```bash
gnome-extensions prefs EXTENSION_UUID
```

If preferences fail to open:

* Verify that the extension is installed.
* Check whether the extension is enabled.
* Confirm that the preferences interface is supported.
* Inspect GNOME Shell logs.
* Check for missing dependencies.
* Update the extension if a compatible release is available.

Some extensions do not provide configurable preferences.

# 🗁 Troubleshoot Extension Installation Problems

An extension may fail to install because of:

* Network problems.
* Unsupported GNOME Shell version.
* Incorrect extension package.
* Missing dependencies.
* Incomplete installation.
* Permission problems.
* Invalid extension metadata.

List user-installed extension directories:

```bash
ls ~/.local/share/gnome-shell/extensions/
```

List system-wide extension directories:

```bash
ls /usr/share/gnome-shell/extensions/
```

Check whether a specific extension directory exists:

```bash
test -d ~/.local/share/gnome-shell/extensions/EXTENSION_UUID \
  && echo "Extension directory exists" \
  || echo "Extension directory not found"
```

Inspect its metadata:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

If installation is incomplete, remove the broken installation and install a compatible release from a trusted source.

# 🗁 Remove a Broken Extension

If an extension is no longer required or cannot be repaired, remove it.

For user-installed extensions:

```bash
gnome-extensions uninstall EXTENSION_UUID
```

Example:

```bash
gnome-extensions uninstall clipboard-indicator@tudmotu.com
```

Alternatively, use Extension Manager:

1. Open Extension Manager.
2. Locate the problematic extension.
3. Open its management options.
4. Select the uninstall or remove option.
5. Confirm the removal.

Avoid manually deleting system-managed extension directories. Use the package manager for extensions installed through Ubuntu packages.

# 🗁 Reinstall an Extension

If an extension installation is corrupted, reinstalling it may resolve the problem.

First remove the user-installed extension:

```bash
gnome-extensions uninstall EXTENSION_UUID
```

Then install it again using Extension Manager or the official GNOME Extensions website:

<https://extensions.gnome.org/>

Verify that the new version supports the installed GNOME Shell release.

For Ubuntu package-managed extensions, reinstall the relevant package instead:

```bash
sudo apt install --reinstall PACKAGE_NAME
```

Replace `PACKAGE_NAME` with the actual package name.

# 🗁 Troubleshoot Dock Extension Problems

Ubuntu Dock is commonly provided by the GNOME Shell extension:

```text
ubuntu-dock@ubuntu.com
```

Inspect its status:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

Check whether the dock schema is available:

```bash
gsettings list-schemas | grep dash-to-dock
```

List available dock settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Inspect the dock visibility configuration:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-fixed
```

Inspect auto-hide:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock autohide
```

Inspect dock position:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

If the dock is not behaving correctly:

* Check whether the extension is enabled.
* Check for conflicts with other dock extensions.
* Inspect its configuration.
* Review GNOME Shell logs.
* Reset only the affected settings when necessary.

# 🗁 Troubleshoot Missing AppIndicator Icons

Ubuntu commonly uses the AppIndicator extension:

```text
ubuntu-appindicators@ubuntu.com
```

Check whether an indicator extension is installed:

```bash
gnome-extensions list | grep -i indicator
```

Inspect its status:

```bash
gnome-extensions info ubuntu-appindicators@ubuntu.com
```

Enable it:

```bash
gnome-extensions enable ubuntu-appindicators@ubuntu.com
```

Disable it:

```bash
gnome-extensions disable ubuntu-appindicators@ubuntu.com
```

If application icons are still missing:

* Verify that the background application is running.
* Check the application's tray icon preferences.
* Confirm that AppIndicator support is installed.
* Check extension compatibility.
* Review GNOME Shell logs.

Disabling AppIndicator support hides the extension-provided tray integration. It does not terminate background applications.

# 🗁 Troubleshoot Top Bar Problems

Top bar problems may be caused by extensions that modify GNOME Shell interface components.

Common symptoms include:

* Clock disappearing.
* Activities button missing.
* System indicators not appearing.
* Top bar becoming unresponsive.
* Custom panel elements displaying incorrectly.

Troubleshooting procedure:

1. List enabled extensions.
2. Identify extensions that modify the top bar.
3. Disable recently installed or updated extensions.
4. Test the top bar.
5. Re-enable extensions individually.
6. Inspect GNOME Shell logs.

List enabled extensions:

```bash
gnome-extensions list --enabled
```

# 🗁 Troubleshoot Wayland and X11 Issues

Some extensions behave differently depending on the session type.

Check the current session:

```bash
echo "$XDG_SESSION_TYPE"
```

Possible results:

```text
wayland
```

or:

```text
x11
```

Window management, keyboard shortcuts, screen capture, and input handling may differ between these environments.

If an extension works in one session but fails in another:

* Check the extension's documented session support.
* Review its issue tracker.
* Inspect GNOME Shell logs.
* Check whether the extension depends on X11-specific behavior.
* Test a compatible release.

Do not assume that every GNOME Extension supports both session types equally.

# 🗁 Restarting GNOME Shell

A GNOME Shell restart can sometimes apply changes or recover from minor interface problems.

**On X11:**

1. Press `Alt + F2`.
2. Enter `r`.
3. Press Enter.

This restarts GNOME Shell without a full logout when supported.

**On Wayland:**

Log out and log back in.

GNOME Shell cannot generally be restarted independently in the same way under Wayland because it is part of the graphical session.

# 🗁 Reset Extension Settings

An extension may behave incorrectly because of invalid or unexpected configuration values.

GNOME extension preferences are often stored in dconf.

Before resetting settings, inspect the extension's documentation and identify its configuration path.

List available schemas:

```bash
gsettings list-schemas | grep -i EXTENSION_NAME
```

Inspect a schema's keys:

```bash
gsettings list-keys SCHEMA_NAME
```

Read a setting:

```bash
gsettings get SCHEMA_NAME SETTING_KEY
```

Reset an individual setting:

```bash
gsettings reset SCHEMA_NAME SETTING_KEY
```

Reset all settings in a specific schema:

```bash
gsettings reset-recursively SCHEMA_NAME
```

Only reset the relevant extension schema. Avoid resetting unrelated GNOME settings.

# 🗁 Reset Ubuntu Dock Settings

If Ubuntu Dock settings are corrupted or unexpected, reset the Dash to Dock configuration.

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

This resets settings under the Dash to Dock dconf path.

It does not uninstall the extension.

Back up the configuration first if you want to preserve the current settings:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ \
  > ubuntu-dock-backup.ini
```

Restore the backup:

```bash
dconf load /org/gnome/shell/extensions/dash-to-dock/ \
  < ubuntu-dock-backup.ini
```

# 🗁 Troubleshoot Slow GNOME Shell Performance

Some extensions can increase desktop resource consumption.

Potential causes include:

* Frequent system monitoring updates.
* Excessive blur and animation effects.
* Poorly optimized JavaScript.
* Repeated background operations.
* Conflicting extensions.
* Memory leaks.
* Excessive event handlers.

Inspect system resource usage:

```bash
top
```

Check memory usage:

```bash
free -h
```

Inspect GNOME Shell process information:

```bash
ps -C gnome-shell -o pid,%cpu,%mem,etime,cmd
```

To identify an extension-related performance problem:

1. Disable nonessential extensions.
2. Observe CPU and memory usage.
3. Enable extensions individually.
4. Compare resource usage after each activation.
5. Investigate extensions associated with significant changes.

# 🗁 Troubleshoot Extensions After Ubuntu Updates

Ubuntu updates can change GNOME Shell, GJS, or related desktop libraries.

After an update:

1. Check the GNOME Shell version.
2. Check installed extension versions.
3. Review compatibility information.
4. Inspect disabled or failed extensions.
5. Update extensions where compatible releases are available.
6. Disable extensions that are no longer supported.
7. Reboot or log out and back in if required.

Check package updates:

```bash
apt list --upgradable
```

Check GNOME Shell version:

```bash
gnome-shell --version
```

Avoid assuming that every extension failure after an update is caused by GNOME Shell. Dependencies, configuration changes, and extension bugs can also be responsible.

# 🗁 Practical Lab: Identify a Broken Extension

**Objective:** Identify which extension is responsible for unexpected desktop behavior.

Perform these steps:

1. List all enabled extensions.
2. Record their UUIDs.
3. Disable user-installed extensions.
4. Test the desktop.
5. Enable extensions one at a time.
6. Test the desktop after each activation.
7. Identify the extension that reproduces the problem.
8. Inspect its logs and metadata.
9. Search for a compatible update.

Useful commands:

```bash
gnome-extensions list --enabled
```

```bash
gnome-extensions disable --all
```

```bash
gnome-extensions enable EXTENSION_UUID
```

# 🗁 Practical Lab: Repair an Extension

**Objective:** Diagnose and repair an extension that fails to activate.

1. Identify the extension UUID.
2. Inspect extension information.
3. Check the GNOME Shell version.
4. Read the extension metadata.
5. Review GNOME Shell logs.
6. Check the extension's repository for updates.
7. Install a compatible release if available.
8. Enable the extension.
9. Test its functionality.
10. Confirm that the desktop remains stable.

Useful commands:

```bash
gnome-shell --version
```

```bash
gnome-extensions info EXTENSION_UUID
```

```bash
journalctl -b /usr/bin/gnome-shell
```

# 🗁 Practical Lab: Reset a Broken Dock Configuration

**Objective:** Restore Ubuntu Dock settings to their defaults.

Back up the current configuration:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ \
  > ubuntu-dock-backup.ini
```

Reset the configuration:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

Inspect the resulting settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Test the dock and verify that the problem has been resolved.

# 🗁 Best Practices

* Install extensions from trusted sources.
* Check GNOME Shell compatibility before installation.
* Install and test extensions individually.
* Disable problematic extensions before attempting repairs.
* Use GNOME Shell logs to identify runtime errors.
* Avoid modifying extension metadata to force compatibility.
* Back up extension configuration before resetting settings.
* Prefer package-manager operations for system-installed extensions.
* Avoid deleting system extension files manually.
* Keep a record of stable extensions and their versions.
* Test extensions after major Ubuntu upgrades.

# 🗁 Knowledge Check

1. Which command lists enabled GNOME Extensions?
2. How can you inspect an extension's information?
3. What is the purpose of `gnome-extensions disable`?
4. How can you temporarily disable all user extensions?
5. Which command displays GNOME Shell logs?
6. Why can GNOME Extensions stop working after a system update?
7. How can you identify JavaScript errors in GNOME Shell logs?
8. What is the difference between disabling and uninstalling an extension?
9. How can you reset an individual extension setting?
10. Why should system-managed extension files not be deleted manually?

# 🗁 Key Takeaways

* GNOME Extension problems can result from compatibility issues, dependencies, configuration errors, or extension conflicts.
* Disabling extensions is a useful first troubleshooting step.
* Testing extensions individually helps identify the source of problems.
* GNOME Shell logs provide important diagnostic information.
* Extension metadata and GNOME Shell versions should be checked together.
* dconf and gsettings provide tools for inspecting and resetting configuration.
* Ubuntu Dock and AppIndicator problems can often be isolated by checking their extension status.
* Proper backups make configuration recovery easier.

# 🗁 Further Reading

* GNOME Extensions: <https://extensions.gnome.org/>
* GNOME Shell Source Code: <https://gitlab.gnome.org/GNOME/gnome-shell>
* GNOME Shell Extensions Development: <https://gjs.guide/extensions/>
* GJS Documentation: <https://gjs.guide/>
* Ubuntu Desktop Documentation: <https://documentation.ubuntu.com/desktop/>
* GNOME System Administration Guide: <https://help.gnome.org/admin/system-admin-guide/>
