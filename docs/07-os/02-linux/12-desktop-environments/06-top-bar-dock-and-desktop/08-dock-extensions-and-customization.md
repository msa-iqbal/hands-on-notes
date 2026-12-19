# Dock Extensions and Customization

Ubuntu Dock is based on GNOME Shell's Dash-to-Dock functionality. It provides application launchers, running application indicators, window management, and desktop navigation.

Although Ubuntu includes a preconfigured dock, you can customize its behavior using GNOME Settings, GNOME Tweaks, GSettings, Dconf, and GNOME Shell extensions.

This guide explains how to extend and customize Ubuntu Dock using supported configuration methods.

# 🗁 Understanding Ubuntu Dock Extensions

Ubuntu Dock is implemented as a GNOME Shell extension.

It provides functionality such as:

* Application launchers.
* Running application indicators.
* Dock positioning.
* Automatic hiding.
* Icon size customization.
* Multi-monitor behavior.
* Application window previews.
* Dock transparency and appearance.

The Ubuntu Dock extension commonly uses the following UUID:

```bash
ubuntu-dock@ubuntu.com
```

The upstream Dash-to-Dock project commonly uses:

```bash
dash-to-dock@micxgx.gmail.com
```

These are separate extension implementations. Their settings and available features may differ.

# 🗁 Identify the Installed Dock Extension

List installed GNOME Shell extensions:

```bash
gnome-extensions list
```

Filter the results:

```bash
gnome-extensions list | grep -i dock
```

Check whether Ubuntu Dock is enabled:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

Check the upstream Dash-to-Dock extension if installed:

```bash
gnome-extensions info dash-to-dock@micxgx.gmail.com
```

The extension information includes its UUID, version, installation state, and enabled state.

# 🗁 Open Dock Extension Preferences

GNOME provides a command for opening extension preferences.

For Ubuntu Dock:

```bash
gnome-extensions prefs ubuntu-dock@ubuntu.com
```

For Dash-to-Dock:

```bash
gnome-extensions prefs dash-to-dock@micxgx.gmail.com
```

The command opens the extension's configuration interface when the extension supports preferences and the required interface is available.

You can also open the Extensions application and locate the Dock extension in its installed extensions list.

# 🗁 Install Extension Manager

Extension Manager provides a graphical interface for discovering, installing, enabling, disabling, and configuring GNOME Shell extensions.

Install it through APT when the package is available:

```bash
sudo apt update
sudo apt install gnome-shell-extension-manager
```

Alternatively, install it through Flatpak if you have configured Flathub:

```bash
flatpak install flathub com.mattjakeman.ExtensionManager
```

Launch Extension Manager:

```bash
gnome-extensions-app
```

If that command is unavailable, launch it from the application grid or use:

```bash
flatpak run com.mattjakeman.ExtensionManager
```

The appropriate launch command depends on the installation method.

# 🗁 Configure Dock Settings with GSettings

GSettings provides command-line access to GNOME configuration schemas.

Ubuntu Dock commonly uses this schema:

```bash
org.gnome.shell.extensions.dash-to-dock
```

Inspect all available Dock settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Read a setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Change the dock position:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

Enable automatic hiding:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed false
```

Set the icon size:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 40
```

The available keys and accepted values depend on the installed extension version.

# 🗁 Customize Dock Position

Ubuntu Dock can be positioned along different screen edges.

Common positions include:

| Position | Description |
|---|---|
| `LEFT` | Displays the dock along the left edge |
| `RIGHT` | Displays the dock along the right edge |
| `BOTTOM` | Displays the dock along the bottom edge |

Set the dock to the left:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'LEFT'
```

Set the dock to the right:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'RIGHT'
```

Set the dock to the bottom:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

Inspect the current position:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

# 🗁 Customize Dock Icon Size

The `dash-max-icon-size` setting controls the maximum size of application icons.

Inspect the current size:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

Set the icon size to 32 pixels:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 32
```

Set the icon size to 48 pixels:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 48
```

Restore the default:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

The actual rendered size may vary depending on display scaling and the Dock implementation.

# 🗁 Customize Dock Visibility

The `dock-fixed` setting controls whether the dock remains fixed or can automatically hide.

Keep the dock fixed:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed true
```

Allow automatic hiding:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed false
```

Enable intelligent hiding:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide true
```

Disable intelligent hiding:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide false
```

These settings can be combined with other visibility options. Their exact behavior depends on the extension version.

# 🗁 Customize Dock Transparency

Ubuntu Dock supports different transparency modes in compatible versions.

Inspect the current mode:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock transparency-mode
```

Common modes include:

| Mode | Description |
|---|---|
| `DEFAULT` | Uses the default theme behavior |
| `FIXED` | Uses a fixed background appearance |
| `DYNAMIC` | Changes transparency according to the desktop or window state |

Set dynamic transparency:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock transparency-mode 'DYNAMIC'
```

Set fixed transparency:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock transparency-mode 'FIXED'
```

Restore the default:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock transparency-mode
```

Some versions also provide a background opacity setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock background-opacity
```

Set a background opacity value:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock background-opacity 0.5
```

The opacity value is generally between `0.0` and `1.0`, but the setting may only affect the dock in certain transparency modes.

# 🗁 Customize Running Application Indicators

Ubuntu Dock can display visual indicators for running applications.

Enable running application indicators:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running true
```

Disable running application indicators:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running false
```

Enable running application highlighting when supported:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock unity-backlit-items true
```

Disable running application highlighting:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock unity-backlit-items false
```

Additional indicator customization may be available through extension-specific settings.

# 🗁 Enable and Disable Dock Extensions

You can manage GNOME Shell extensions through the terminal.

Disable Ubuntu Dock:

```bash
gnome-extensions disable ubuntu-dock@ubuntu.com
```

Enable Ubuntu Dock:

```bash
gnome-extensions enable ubuntu-dock@ubuntu.com
```

Disable upstream Dash-to-Dock:

```bash
gnome-extensions disable dash-to-dock@micxgx.gmail.com
```

Enable upstream Dash-to-Dock:

```bash
gnome-extensions enable dash-to-dock@micxgx.gmail.com
```

Only enable an extension that is installed and compatible with your GNOME Shell version.

Ubuntu's desktop layout and dock integration may depend on Ubuntu Dock. Disabling it can change the desktop experience.

# 🗁 Understand Extension Compatibility

GNOME Shell extensions interact directly with the desktop shell. An extension designed for one GNOME Shell release may not work correctly with another.

Before installing an extension, check:

* Supported GNOME Shell versions.
* Extension maintenance status.
* Required dependencies.
* Compatibility with Ubuntu's desktop modifications.
* Whether another extension provides overlapping functionality.

Check your GNOME Shell version:

```bash
gnome-shell --version
```

Check the current desktop session:

```bash
echo "$XDG_SESSION_TYPE"
```

Possible session values include:

* `wayland`
* `x11`

Extension compatibility can also differ between Wayland and X11.

# 🗁 Avoid Conflicting Dock Extensions

Running multiple dock extensions simultaneously can produce unexpected behavior.

For example:

* Ubuntu Dock and Dash-to-Dock may compete for dock placement.
* Multiple dock extensions may display duplicate application launchers.
* Appearance extensions may override dock styling.
* Shell extensions may conflict when modifying the same desktop components.

Inspect enabled extensions:

```bash
gnome-extensions list --enabled
```

Disable an extension that conflicts with your preferred Dock implementation:

```bash
gnome-extensions disable EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual UUID displayed by the extension list.

# 🗁 Reset Dock Configuration

You can reset individual Dock settings without affecting the rest of the desktop.

Reset dock position:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dock-position
```

Reset icon size:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

Reset dock visibility:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dock-fixed
```

To reset all settings belonging to the Dash-to-Dock configuration:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

This resets the complete configuration stored under that path. It does not uninstall the extension.

# 🗁 Troubleshooting Dock Extensions

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Dock extension is missing | Extension is not installed | Inspect installed extensions |
| Dock does not appear | Extension is disabled or incompatible | Check extension status |
| Preferences do not open | Extension has no available preferences or its interface is unavailable | Inspect extension documentation |
| GSettings reports an unknown key | The installed version does not provide that setting | List available schema keys |
| Dock appearance is inconsistent | Conflicting extensions or theme overrides | Disable conflicting extensions |
| Dock disappears after an update | Extension compatibility issue | Check GNOME Shell and extension versions |
| Dock settings do not apply | Extension or desktop shell issue | Inspect GNOME Shell logs |

Check extension information:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

Inspect GNOME Shell logs:

```bash
journalctl --user -b | grep -i gnome-shell
```

If the extension is unavailable after an update, check whether a compatible version has been released before reinstalling or changing desktop configuration.

# 🗁 Practical Lab

**Objective:** Customize Ubuntu Dock using GNOME Shell extensions and GSettings.

**STEP 1: IDENTIFY THE DOCK EXTENSION**

Run:

```bash
gnome-extensions list | grep -i dock
```

Identify the installed Dock extension.

**STEP 2: INSPECT ITS STATUS**

For Ubuntu Dock, run:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

**STEP 3: OPEN EXTENSION PREFERENCES**

Run:

```bash
gnome-extensions prefs ubuntu-dock@ubuntu.com
```

Explore the available configuration options.

**STEP 4: CHANGE THE DOCK POSITION**

Run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'LEFT'
```

Observe the dock position.

**STEP 5: CHANGE THE ICON SIZE**

Run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 40
```

Compare the icon sizes.

**STEP 6: ENABLE AUTOMATIC HIDING**

Run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed false
```

Test the dock's visibility behavior.

**STEP 7: INSPECT AVAILABLE SETTINGS**

Run:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Identify additional customization options supported by your installation.

**STEP 8: RESTORE YOUR SETTINGS**

Restore the position:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dock-position
```

Restore the icon size:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

Restore dock visibility:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dock-fixed
```

# 🗁 Knowledge Check

1. What is the relationship between Ubuntu Dock and Dash-to-Dock?
2. How can you identify installed GNOME Shell extensions?
3. What command opens an extension's preferences?
4. Which GSettings schema is commonly used by Ubuntu Dock?
5. How can you change the dock position?
6. What does `dash-max-icon-size` control?
7. What is the difference between fixed visibility and intelligent hiding?
8. Why can multiple dock extensions cause conflicts?
9. How can you check GNOME Shell version compatibility?
10. What is the difference between resetting individual settings and resetting the complete Dock configuration?

# 🗁 Key Takeaways

* Ubuntu Dock is implemented as a GNOME Shell extension.
* GNOME Extension Manager provides a graphical interface for managing extensions.
* GSettings allows you to customize Dock behavior from the terminal.
* Dock configuration options depend on the installed extension version.
* Ubuntu Dock and upstream Dash-to-Dock are separate implementations.
* Running conflicting dock extensions can cause unexpected desktop behavior.
* Always inspect available settings before executing version-dependent commands.
* Resetting the Dock configuration does not uninstall the extension.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [GNOME Extensions Documentation](https://gjs.guide/extensions/)
* [Dash to Dock Repository](https://github.com/micheleg/dash-to-dock)
* [GNOME GSettings Documentation](https://developer.gnome.org/gio/stable/GSettings.html)
