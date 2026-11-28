# Running Application Indicators

Ubuntu Dock displays visual indicators that help users identify applications currently running on the system.

These indicators appear around or beneath application icons in the dock. They provide a quick way to distinguish running applications from applications that are installed or pinned but not currently open.

Ubuntu Dock supports several indicator-related behaviors, including:

* Displaying indicators for running applications.
* Showing the number of running application windows.
* Highlighting running application icons.
* Customizing running indicator dots.
* Changing indicator colors and border appearance.

Understanding these options helps you customize the dock without losing useful information about running applications.

# 🗁 Understanding Running Application Indicators

A running application indicator is a small visual marker associated with an application icon.

For example:

* A browser icon may display an indicator when the browser is open.
* A terminal icon may display an indicator while a terminal session is running.
* A file manager icon may display an indicator when its window is open.

The exact indicator appearance depends on the Ubuntu Dock version and active theme.

# 🗁 Understanding Running Indicator Styles

Ubuntu Dock can display different visual styles for running applications.

Common styles include:

| Indicator style | Description |
|---|---|
| Small dot | Displays a small marker beside or beneath an application icon |
| Multiple dots | Represents multiple open windows |
| Running highlight | Changes the appearance of an icon to indicate that it is active |
| Window count | Displays or represents the number of open windows |

The available styles and their appearance depend on the installed Dock implementation and theme.

# 🗁 Show or Hide Running Applications

The `show-running` setting controls whether running applications are represented in the dock.

Check the current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock show-running
```

Enable running application indicators:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running true
```

Disable running application indicators:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running false
```

Restore the default value:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock show-running
```

When this setting is disabled, the dock may no longer display its normal running-application indicators. Exact behavior can vary by Dock version.

# 🗁 Customize Running Indicator Dots

Ubuntu Dock and compatible Dash-to-Dock versions provide settings for customizing running indicator dots.

The following settings may be available:

| Setting | Purpose |
|---|---|
| `custom-theme-customize-running-dots` | Enables custom running indicator dot styling |
| `custom-theme-running-dots-color` | Defines the running indicator dot color |
| `custom-theme-running-dots-border-width` | Controls the indicator dot border width |

First, check whether these keys exist:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep custom-theme
```

Enable custom running dot styling:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-customize-running-dots true
```

Disable custom running dot styling:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-customize-running-dots false
```

Restore the default:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock custom-theme-customize-running-dots
```

These keys are not available in every Ubuntu Dock or Dash-to-Dock release.

# 🗁 Change Running Indicator Dot Color

Some Dock versions allow you to customize the color of running application indicators.

Check whether the color setting exists:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep custom-theme-running-dots-color
```

Inspect the current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-color
```

Set a custom color:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-color '#00ff00'
```

Restore the default color:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-color
```

The custom color may only become visible when custom running dot styling is enabled.

# 🗁 Customize Running Indicator Border Width

Some Dock versions support changing the border width around running indicator dots.

Check the current setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-border-width
```

Set the border width:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-border-width 1
```

Restore the default:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-border-width
```

The accepted value and visual effect depend on the installed schema and theme.

# 🗁 Show or Hide Running Application Highlights

Ubuntu Dock may highlight running application icons to make them easier to identify.

The `unity-backlit-items` setting controls this behavior in compatible Ubuntu Dock and Dash-to-Dock versions.

Check the current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock unity-backlit-items
```

Enable running application highlights:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock unity-backlit-items true
```

Disable running application highlights:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock unity-backlit-items false
```

Restore the default:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock unity-backlit-items
```

This setting may be unavailable or behave differently in other Dock versions and themes.

# 🗁 Understand Running Indicators and Window Management

Running indicators help distinguish between application launchers and active application windows.

Consider the following example:

| Application state | Possible dock appearance |
|---|---|
| Installed but not running | No running indicator |
| Running with one window | One indicator |
| Running with multiple windows | Multiple indicators or a grouped indicator |
| Currently focused | Additional highlight or active-state styling |

The exact appearance depends on the Dock configuration.

Running indicators do not necessarily represent the number of processes. They generally reflect application windows or the Dock's application-tracking behavior.

# 🗁 Inspect Available Indicator Settings

Before changing indicator settings, inspect the available configuration keys.

List all Dock settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Filter running-application settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep -E 'running|backlit|dots'
```

Inspect the complete Dock configuration:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/
```

Check the installed GNOME Shell extensions:

```bash
gnome-extensions list
```

These commands help identify which settings are supported by the installed environment.

# 🗁 Troubleshooting Running Application Indicators

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Running applications have no indicators | `show-running` is disabled | Enable `show-running` |
| Indicator color does not change | Custom dot styling is disabled | Enable custom running dot styling |
| Custom color setting is unavailable | Dock version does not support the key | Inspect available schema keys |
| Running application highlight is missing | Backlit items are disabled | Check `unity-backlit-items` |
| Multiple windows do not show separate indicators | Indicator behavior or grouping configuration | Check the Dock version and supported settings |
| Indicator appearance differs from examples | Active theme or extension version | Test with the default theme |
| Settings do not appear to apply | Dock extension issue | Inspect GNOME Shell logs and reload the session if necessary |

Inspect recent GNOME Shell messages:

```bash
journalctl --user -b | grep -i gnome-shell
```

If a setting reports that the key does not exist, do not assume that the command is supported by your Ubuntu release. Inspect the available keys first.

# 🗁 Reset Running Indicator Settings

You can restore individual indicator settings to their defaults.

Reset running application visibility:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock show-running
```

Reset custom dot styling:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock custom-theme-customize-running-dots
```

Reset indicator color:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-color
```

Reset indicator border width:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-border-width
```

Reset running application highlights:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock unity-backlit-items
```

Only run commands for keys supported by your installed Dock schema.

To reset all Dash-to-Dock settings, use:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

This resets the entire Dash-to-Dock configuration, not just running indicators. It can also remove your custom dock position, size, visibility, and transparency preferences.

# 🗁 Practical Lab

**Objective:** Customize running application indicators in Ubuntu Dock.

**STEP 1: INSPECT THE CURRENT CONFIGURATION**

Run:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock show-running
```

Inspect the available indicator settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep -E 'running|backlit|dots'
```

**STEP 2: ENABLE RUNNING APPLICATION INDICATORS**

Run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running true
```

Open a few applications and observe their dock indicators.

**STEP 3: ENABLE CUSTOM DOT STYLING**

If supported, run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-customize-running-dots true
```

**STEP 4: CHANGE THE INDICATOR COLOR**

If the color key exists, run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-color '#00ff00'
```

Observe the indicator appearance.

**STEP 5: ENABLE RUNNING APPLICATION HIGHLIGHTS**

If supported, run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock unity-backlit-items true
```

Compare the appearance of running and inactive application icons.

**STEP 6: RESTORE THE DEFAULT SETTINGS**

Restore the running application visibility:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock show-running
```

Restore custom dot styling:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock custom-theme-customize-running-dots
```

Restore the indicator color:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-color
```

Restore the indicator border width:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-border-width
```

Restore running application highlights:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock unity-backlit-items
```

# 🗁 Knowledge Check

1. What is a running application indicator?
2. How can you identify an application that is currently running?
3. Which setting controls the display of running application indicators?
4. What is the purpose of custom running dot styling?
5. Which setting controls the running indicator dot color?
6. Which setting controls the running indicator border width?
7. What does `unity-backlit-items` control?
8. Why might a running indicator setting be unavailable on a particular Ubuntu release?
9. How can you inspect all available Dock settings?
10. What is the difference between resetting an individual setting and resetting the entire Dock configuration?

# 🗁 Key Takeaways

* Running application indicators show which applications are active.
* Ubuntu Dock provides several options for customizing indicator appearance.
* The `show-running` setting controls running application visibility.
* Custom running dot settings can control indicator styling, color, and border width when supported.
* The `unity-backlit-items` setting controls running application highlighting in compatible versions.
* Available settings depend on the Ubuntu Dock version, extension implementation, and active theme.
* Inspect the GSettings schema before using version-dependent commands.
* Reset individual settings when possible instead of resetting the entire Dock configuration.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [Dash to Dock](https://github.com/micheleg/dash-to-dock)
* [GNOME GSettings](https://developer.gnome.org/gio/stable/GSettings.html)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
