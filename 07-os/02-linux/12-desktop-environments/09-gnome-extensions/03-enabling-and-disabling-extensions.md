# Enabling and Disabling GNOME Extensions

GNOME extensions can be enabled or disabled independently without uninstalling them. This allows you to control which extensions are active in your desktop session while keeping their installation files and configuration available.

Disabling an extension is useful when troubleshooting desktop problems, reducing unnecessary functionality, testing compatibility, or temporarily removing a customization.

This document explains how to manage extension activation through graphical tools and the command line.

# 🗁 Understanding extension states

A GNOME extension generally has one of these states:

* **Enabled:** The extension is active in the current GNOME Shell session.
* **Disabled:** The extension is installed but inactive.
* **Not installed:** The extension is not available in the installed extension directories.
* **Error:** The extension failed to load or encountered a runtime problem.
* **Out of date:** The extension's compatibility metadata does not include the current GNOME Shell version.

An installed extension does not necessarily have to be enabled.

Disabling an extension does not normally delete its files or remove its saved preferences.

# 🗁 Viewing installed extensions

Use the GNOME Extensions command-line utility to list installed extensions:

```bash
gnome-extensions list
```

Example output:

```text
ubuntu-dock@ubuntu.com
ubuntu-appindicators@ubuntu.com
user-theme@gnome-shell-extensions.gcampax.github.com
```

List only enabled extensions:

```bash
gnome-extensions list --enabled
```

List only disabled extensions:

```bash
gnome-extensions list --disabled
```

These commands help identify which extensions are currently active.

# 🗁 Method 1: Enabling and disabling extensions using Extension Manager

Extension Manager provides a graphical interface for managing installed extensions.

# 🗁 Opening Extension Manager

Launch Extension Manager from the application launcher.

If it is installed as a Flatpak application, use:

```bash
flatpak run com.mattjakeman.ExtensionManager
```

# 🗁 Enabling an extension

1. Open Extension Manager.
2. Navigate to the Installed section.
3. Find the extension you want to activate.
4. Locate its activation switch.
5. Turn the switch on.

The extension should become active in the current GNOME Shell session.

# 🗁 Disabling an extension

1. Open Extension Manager.
2. Navigate to the Installed section.
3. Find the extension you want to deactivate.
4. Locate its activation switch.
5. Turn the switch off.

The extension will stop providing its functionality.

Its installation files and saved settings normally remain available.

# 🗁 Method 2: Enabling and disabling extensions using GNOME Extensions

Ubuntu and other GNOME-based distributions may provide a dedicated Extensions application.

Launch it using:

```bash
gnome-extensions-app
```

If the command is unavailable, search for **Extensions** in the application launcher.

The application displays installed extensions and provides controls for enabling and disabling them.

Select an extension and use its activation switch to change its state.

# 🗁 Method 3: Enabling an extension using the terminal

The `gnome-extensions enable` command activates an installed extension.

Syntax:

```bash
gnome-extensions enable EXTENSION_UUID
```

For example:

```bash
gnome-extensions enable ubuntu-dock@ubuntu.com
```

Replace the example UUID with the actual extension identifier.

Verify that the extension is enabled:

```bash
gnome-extensions list --enabled
```

Inspect its current information:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

# 🗁 Method 4: Disabling an extension using the terminal

Use `gnome-extensions disable` to deactivate an extension.

Syntax:

```bash
gnome-extensions disable EXTENSION_UUID
```

For example:

```bash
gnome-extensions disable ubuntu-dock@ubuntu.com
```

Verify that it is disabled:

```bash
gnome-extensions list --disabled
```

Inspect its status:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

Disabling an extension does not uninstall it.

You can enable it again whenever needed.

# 🗁 Method 5: Disabling all user extensions

GNOME provides a global setting that controls whether user-installed extensions are enabled.

Check the current setting:

```bash
gsettings get org.gnome.shell disable-user-extensions
```

A result of:

```text
false
```

means user extensions are not globally disabled.

A result of:

```text
true
```

means user extensions are globally disabled.

Disable all user extensions:

```bash
gsettings set org.gnome.shell disable-user-extensions true
```

Re-enable user extensions:

```bash
gsettings set org.gnome.shell disable-user-extensions false
```

This setting is different from disabling individual extensions.

When the global setting is enabled, individually enabled user extensions remain installed and retain their individual activation settings, but GNOME Shell does not load them.

This setting does not necessarily disable distribution-provided system extensions.

# 🗁 Enabling or disabling multiple extensions

You can execute multiple commands in sequence.

Enable several extensions:

```bash
gnome-extensions enable extension-one@example.com
gnome-extensions enable extension-two@example.com
gnome-extensions enable extension-three@example.com
```

Disable several extensions:

```bash
gnome-extensions disable extension-one@example.com
gnome-extensions disable extension-two@example.com
gnome-extensions disable extension-three@example.com
```

You can also use a shell loop.

Disable every currently enabled extension:

```bash
while IFS= read -r uuid; do
    gnome-extensions disable "$uuid"
done < <(gnome-extensions list --enabled)
```

Enable every installed extension:

```bash
while IFS= read -r uuid; do
    gnome-extensions enable "$uuid"
done < <(gnome-extensions list)
```

Use these bulk operations carefully. They can change the behavior of distribution-provided extensions and desktop components.

# 🗁 Checking extension status

The `gnome-extensions info` command displays detailed information about an extension.

Example:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

The output may include:

* Extension name
* UUID
* Description
* Version
* Installation path
* Current state
* Whether the extension supports the current GNOME Shell version

You can also inspect all enabled extensions:

```bash
gnome-extensions list --enabled
```

And all disabled extensions:

```bash
gnome-extensions list --disabled
```

# 🗁 Enabling extensions automatically

GNOME normally remembers the activation state of extensions across desktop sessions.

If an extension is enabled, it should generally load again when you log in.

The global setting can override this behavior:

```bash
gsettings get org.gnome.shell disable-user-extensions
```

Ensure that user extensions are not globally disabled:

```bash
gsettings set org.gnome.shell disable-user-extensions false
```

If an extension still does not load, inspect its compatibility and error information.

# 🗁 Understanding extension errors

An extension may fail to activate because of:

* GNOME Shell version incompatibility.
* Missing dependencies.
* JavaScript errors.
* Conflicts with another extension.
* Incorrect extension metadata.
* Problems in the extension's installation directory.

Inspect the extension:

```bash
gnome-extensions info EXTENSION_UUID
```

Check GNOME Shell logs:

```bash
journalctl -b /usr/bin/gnome-shell
```

You can also inspect recent user-session logs:

```bash
journalctl --user -b
```

Search the logs for extension-related errors:

```bash
journalctl -b | grep -i extension
```

If the extension is causing desktop problems, disable it and test the session again.

# 🗁 Troubleshooting activation problems

**Extension does not enable**

Check whether it is installed:

```bash
gnome-extensions list
```

Check its information:

```bash
gnome-extensions info EXTENSION_UUID
```

Verify the GNOME Shell version:

```bash
gnome-shell --version
```

Inspect the extension's `metadata.json` file and confirm that its declared supported versions include your installed GNOME Shell version.

**Extension is enabled but its functionality is missing**

Check whether it appears in the enabled list:

```bash
gnome-extensions list --enabled
```

Inspect its logs:

```bash
journalctl -b | grep -i EXTENSION_UUID
```

Some extensions require a new login session before their functionality becomes available.

**Extensions are installed but none are active**

Check the global user-extension setting:

```bash
gsettings get org.gnome.shell disable-user-extensions
```

If the result is `true`, restore the normal setting:

```bash
gsettings set org.gnome.shell disable-user-extensions false
```

**Extension becomes disabled after logging in**

Possible causes include:

* Extension compatibility problems.
* A runtime error during startup.
* GNOME Shell disabling a failing extension.
* A global extension setting preventing activation.

Inspect the extension status and system logs before reinstalling it.

# 🗁 Practical lab: Managing extension states

Complete the following exercise to practice extension management.

**Step 1: List installed extensions**

```bash
gnome-extensions list
```

**Step 2: Identify enabled extensions**

```bash
gnome-extensions list --enabled
```

**Step 3: Select an extension**

Choose an installed extension that you can safely deactivate.

For example:

```text
ubuntu-dock@ubuntu.com
```

**Step 4: Disable the selected extension**

```bash
gnome-extensions disable ubuntu-dock@ubuntu.com
```

**Step 5: Verify the disabled state**

```bash
gnome-extensions list --disabled
```

**Step 6: Enable the extension again**

```bash
gnome-extensions enable ubuntu-dock@ubuntu.com
```

**Step 7: Verify the enabled state**

```bash
gnome-extensions list --enabled
```

**Step 8: Inspect the extension**

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

**Step 9: Check the global setting**

```bash
gsettings get org.gnome.shell disable-user-extensions
```

**Step 10: Restore the normal global setting**

```bash
gsettings set org.gnome.shell disable-user-extensions false
```

# 🗁 Best practices

* Disable extensions instead of uninstalling them when temporarily troubleshooting.
* Keep track of extension UUIDs.
* Avoid enabling several extensions that modify the same desktop component.
* Test extensions individually when investigating conflicts.
* Check compatibility before enabling an extension after a GNOME Shell upgrade.
* Use Extension Manager for convenient graphical management.
* Use the terminal when scripting or automating extension management.
* Avoid bulk-disabling system extensions without understanding their purpose.
* Keep a record of the original activation state before performing bulk changes.

# 🗁 Knowledge check

1. What is the difference between disabling and uninstalling an extension?
2. Which command enables an extension?
3. Which command disables an extension?
4. How can you list only enabled extensions?
5. How can you list only disabled extensions?
6. What does `disable-user-extensions` control?
7. Does globally disabling user extensions delete their installation files?
8. How can you inspect an extension's current status?
9. What are common reasons an extension fails to activate?
10. Which command can help you investigate GNOME Shell extension errors?

# 🗁 Key takeaways

* GNOME extensions can be enabled or disabled independently.
* Extension Manager and the GNOME Extensions application provide graphical controls.
* The `gnome-extensions` command provides terminal-based management.
* Disabling an extension preserves its installation files and normally preserves its preferences.
* The `disable-user-extensions` setting globally controls user-installed extensions.
* Extension status and GNOME Shell logs are useful when troubleshooting activation problems.
* Bulk operations should be performed carefully because system extensions may provide important desktop functionality.
