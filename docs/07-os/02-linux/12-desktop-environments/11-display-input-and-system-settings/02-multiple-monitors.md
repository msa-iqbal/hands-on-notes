# Multiple Monitors in Linux

A multi-monitor setup allows you to connect two or more displays to a Linux computer and use them as one extended desktop or as mirrored displays.

Linux desktop environments such as GNOME, KDE Plasma, Xfce, and Cinnamon provide graphical tools for configuring multiple monitors. Display settings typically allow you to:

* Extend the desktop across multiple monitors.
* Duplicate or mirror the primary display.
* Choose the primary monitor.
* Change monitor resolution and refresh rate.
* Arrange monitors according to their physical positions.
* Rotate individual displays.
* Configure laptop screens and external monitors.
* Adjust scaling for displays with different pixel densities.

This guide focuses on configuring and troubleshooting multiple monitors in Linux, particularly Ubuntu with GNOME.

# 🗁 Understanding Multi-Monitor Configurations

### 🖆 Extended Display

An extended display configuration treats each monitor as part of one larger desktop.

For example, with two monitors:

* Monitor 1 displays your code editor.
* Monitor 2 displays a browser, terminal, or documentation.

The desktop environment creates a virtual desktop area spanning both screens.

### 🖆 Mirrored Display

A mirrored configuration displays the same content on multiple monitors.

This is useful for:

* Presentations.
* Projectors.
* Training sessions.
* Screen sharing.
* External displays used by multiple viewers.

### 🖆 Primary Display

The primary display is the monitor that receives certain desktop elements by default, such as:

* The login or desktop panel.
* Application launchers.
* New application windows in some desktop environments.
* Notifications and system indicators, depending on the environment.

The exact behavior varies between desktop environments.

# 🗁 Identifying Connected Monitors

### 🖆 Using GNOME Display Settings

On Ubuntu GNOME:

1. Open **Settings**.
2. Navigate to **Displays**.
3. Review the connected monitors.
4. Select a monitor to inspect its available configuration.
5. Identify the monitor names and their current positions.

GNOME may identify displays using names such as:

* `eDP-1` — commonly an internal laptop display.
* `HDMI-1` — an HDMI-connected display.
* `DP-1` — a DisplayPort-connected display.
* `DP-2` — another DisplayPort output.

Connector names depend on the graphics driver and hardware.

### 🖆 Using xrandr

The `xrandr` command can inspect display outputs in an X11 session.

```bash
xrandr
```

Example output:

```text
Screen 0: minimum 320 x 200, current 3840 x 1080, maximum 16384 x 16384

eDP-1 connected primary 1920x1080+0+0
   1920x1080     60.00*

HDMI-1 connected 1920x1080+1920+0
   1920x1080     60.00*
```

This example shows:

* `eDP-1` is the primary display.
* `HDMI-1` is the secondary display.
* Both monitors use a resolution of 1920 × 1080.
* The secondary monitor is positioned to the right of the primary monitor.

The `+1920+0` position means the second monitor starts 1920 pixels to the right and zero pixels below the virtual desktop origin.

**Important:** `xrandr` primarily applies to X11 sessions. In a Wayland session, it may show limited information or report that it cannot control the display configuration.

### 🖆 Using GNOME Display Information

You can inspect the current GNOME monitor configuration with:

```bash
gsettings get org.gnome.desktop.interface scaling-factor
```

This command displays the interface scaling factor, not a complete monitor inventory.

For more detailed information, use GNOME's graphical Displays panel or inspect the Mutter monitor configuration:

```bash
cat ~/.config/monitors.xml
```

The file may contain saved monitor layouts, resolutions, refresh rates, and scaling information. Its exact contents depend on the desktop environment and session.

# 🗁 Configuring Multiple Monitors with GNOME

### 🖆 Opening Display Settings

Open the display configuration panel:

```bash
gnome-control-center display
```

Alternatively:

1. Open **Settings**.
2. Select **Displays**.

The display panel provides a visual representation of connected monitors.

### 🖆 Arranging Monitor Positions

Monitor arrangement should reflect the physical placement of the displays.

For example, if your laptop is on the left and an external monitor is on the right:

1. Open **Settings → Displays**.
2. Locate the monitor arrangement diagram.
3. Drag the external monitor to the right of the laptop display.
4. Align the top or bottom edges according to your physical setup.
5. Select **Apply**.

Correct positioning ensures that the pointer moves naturally between screens.

For example:

```text
+----------------------+----------------------+
|                      |                      |
|      Monitor 1       |      Monitor 2       |
|                      |                      |
|      1920x1080       |      1920x1080       |
|                      |                      |
+----------------------+----------------------+
```

If the monitors are physically arranged vertically, configure them in the same way in the display settings.

### 🖆 Selecting the Primary Monitor

To select the primary display:

1. Open **Settings → Displays**.
2. Select the monitor you want to use as the primary display.
3. Enable the **Primary Display** option if available.
4. Apply the configuration.

The primary display may control where the top bar, dock, login interface, or new windows appear.

### 🖆 Extending the Desktop

To extend your desktop:

1. Open **Settings → Displays**.
2. Select the connected monitors.
3. Ensure they are configured as separate displays rather than mirrored.
4. Arrange their positions.
5. Apply the configuration.

Each monitor will provide its own area of the desktop.

### 🖆 Mirroring Displays

To mirror your displays:

1. Open **Settings → Displays**.
2. Enable the **Mirror** option if available.
3. Select a compatible resolution.
4. Apply the configuration.

Mirroring may restrict the available resolution or refresh rate because both displays need to support a compatible display mode.

### 🖆 Disabling an External Monitor

To disable a connected display:

1. Open **Settings → Displays**.
2. Select the external monitor.
3. Choose the option to disable or turn off the display.
4. Apply the configuration.

You can enable it again when needed.

# 🗁 Configuring Multiple Monitors with xrandr

### 🖆 Listing Available Outputs

Run:

```bash
xrandr --query
```

Identify the connected output names.

Example:

```text
eDP-1 connected primary 1920x1080+0+0
HDMI-1 connected 1920x1080+1920+0
```

### 🖆 Extending the Desktop to the Right

Place the external monitor to the right of the laptop display:

```bash
xrandr --output HDMI-1 --auto --right-of eDP-1
```

### 🖆 Extending the Desktop to the Left

Place the external monitor to the left:

```bash
xrandr --output HDMI-1 --auto --left-of eDP-1
```

### 🖆 Placing a Monitor Above Another

```bash
xrandr --output HDMI-1 --auto --above eDP-1
```

### 🖆 Placing a Monitor Below Another

```bash
xrandr --output HDMI-1 --auto --below eDP-1
```

### 🖆 Enabling a Specific Resolution

First inspect the available modes:

```bash
xrandr
```

Then configure a supported resolution:

```bash
xrandr --output HDMI-1 --mode 1920x1080
```

### 🖆 Disabling a Monitor

```bash
xrandr --output HDMI-1 --off
```

### 🖆 Re-enabling a Monitor

```bash
xrandr --output HDMI-1 --auto
```

### 🖆 Setting the Primary Monitor

```bash
xrandr --output HDMI-1 --primary
```

### 🖆 Mirroring Two Displays

To display the same content on both monitors:

```bash
xrandr --output HDMI-1 --same-as eDP-1
```

The displays must support a compatible mode.

### 🖆 Important xrandr Considerations

* These commands are intended for X11 sessions.
* Display output names vary by hardware and graphics driver.
* `--auto` selects a suitable available mode.
* A configuration applied through `xrandr` may not persist after logging out or rebooting.
* GNOME and other desktop environments may overwrite manual display configurations.
* Use the graphical display settings for Wayland sessions.

# 🗁 Working with Different Monitor Resolutions

### 🖆 Different Resolutions

Multiple monitors do not need to use identical resolutions.

For example:

| Monitor | Resolution | Typical use |
|---|---|---|
| Monitor 1 | 1920 × 1080 | Main workstation |
| Monitor 2 | 2560 × 1440 | External monitor |
| Monitor 3 | 3840 × 2160 | 4K display |

The desktop environment combines these displays into a virtual desktop.

### 🖆 Different Refresh Rates

Monitors can also use different refresh rates when supported by the hardware and graphics stack.

For example:

* Laptop display: 60 Hz.
* External monitor: 144 Hz.

Select each monitor independently in **Settings → Displays**.

The available refresh rates depend on:

* Monitor capabilities.
* Graphics hardware.
* Display connection.
* Cable bandwidth.
* Graphics driver.
* Resolution and color-depth settings.

### 🖆 Aligning Monitors with Different Resolutions

When monitors have different resolutions, their logical display areas may have different heights or widths.

For example:

```text
+-----------------------------+
|                             |
|       2560 x 1440           |
|                             |
|                 +-----------+
|                 |           |
|                 | 1920x1080 |
|                 |           |
+-----------------+-----------+
```

The pointer may move between monitors only through their overlapping logical edges.

Adjust the monitor arrangement to make pointer movement comfortable.

# 🗁 Configuring Multiple Monitors on Wayland

### 🖆 Understanding Wayland Display Management

Wayland does not use the traditional X11 display-control model.

In a Wayland session:

* The compositor manages display outputs.
* GNOME uses Mutter for display management.
* KDE Plasma uses KWin.
* `xrandr` generally cannot configure the physical display layout.
* Display settings are normally managed through the desktop environment.

For GNOME, use:

**Settings → Displays**

For KDE Plasma, use:

**System Settings → Display & Monitor**

### 🖆 Checking the Current Session Type

Run:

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

You can also inspect the session type with:

```bash
loginctl show-session "$XDG_SESSION_ID" -p Type
```

### 🖆 Managing Displays with GNOME on Wayland

Use the graphical display panel:

```bash
gnome-control-center display
```

Configure:

* Display arrangement.
* Primary display.
* Resolution.
* Refresh rate.
* Scaling.
* Mirroring.

Avoid relying on `xrandr` to change physical monitor configuration in a Wayland session.

# 🗁 Laptop and External Monitor Setups

### 🖆 Using a Laptop with an External Monitor

A typical laptop workstation can use:

* Internal laptop display.
* External HDMI monitor.
* USB-C or DisplayPort monitor.
* Docking station with multiple display outputs.

A common arrangement is:

```text
+----------------------+----------------------+
|                      |                      |
|    Laptop Display    |   External Monitor   |
|                      |                      |
+----------------------+----------------------+
```

Configure the external monitor through the desktop environment's display settings.

### 🖆 Closing the Laptop Lid

When using an external monitor, you may want to close the laptop lid while keeping the external display active.

GNOME and Ubuntu power-management behavior may depend on the system's power configuration.

Inspect the logind configuration:

```bash
grep -E '^[# ]*HandleLidSwitch' /etc/systemd/logind.conf
```

The configuration file is:

```text
/etc/systemd/logind.conf
```

Relevant settings include:

```ini
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
```

These settings change how the system responds to lid closure.

After changing systemd-logind configuration, apply it by restarting the service or rebooting:

```bash
sudo systemctl restart systemd-logind
```

Restarting logind may interrupt active sessions or desktop behavior. A reboot is often the simpler way to apply this configuration.

Also consider ventilation, sleep behavior, and the laptop manufacturer's power-management implementation.

### 🖆 Using a Docking Station

A docking station may provide multiple video outputs through:

* USB-C DisplayPort Alt Mode.
* Thunderbolt.
* DisplayLink technology.

DisplayLink-based docks may require additional drivers or software.

Not every USB-C port supports video output. Check the laptop specifications and docking-station compatibility before troubleshooting the Linux display configuration.

# 🗁 Troubleshooting Multiple Monitor Problems

### 🖆 External Monitor Not Detected

Check the following:

1. Confirm that the monitor is powered on.
2. Verify the selected input source on the monitor.
3. Check the HDMI, DisplayPort, or USB-C cable.
4. Try another cable or port.
5. Reconnect the display.
6. Open **Settings → Displays**.
7. Inspect connected outputs.

For X11:

```bash
xrandr --query
```

Inspect kernel messages:

```bash
sudo dmesg | grep -iE 'drm|hdmi|displayport|edid'
```

Inspect graphics hardware:

```bash
lspci -nnk | grep -A3 -E 'VGA|3D|Display'
```

### 🖆 Monitor Detected but Showing No Signal

Possible causes include:

* Incorrect monitor input selection.
* Unsupported resolution.
* Unsupported refresh rate.
* Faulty cable.
* Docking-station compatibility problems.
* Graphics-driver problems.

Try selecting a conservative supported resolution and refresh rate through the display settings.

For X11, inspect available modes:

```bash
xrandr
```

### 🖆 Incorrect Monitor Arrangement

If the pointer moves in an unexpected direction:

1. Open **Settings → Displays**.
2. Drag the monitor representations into the correct physical arrangement.
3. Align the monitor edges.
4. Apply the configuration.

For X11, use the appropriate `xrandr` positioning option.

### 🖆 Different Monitor Scaling

When monitors have different pixel densities, text and interface elements may appear too large or too small on one display.

Open **Settings → Displays** and inspect the scaling options for each monitor.

Fractional scaling support and behavior vary by desktop environment, session type, and graphics stack.

### 🖆 Display Configuration Not Persisting

If monitor settings reset after reboot:

* Confirm that the configuration was applied successfully.
* Check whether the desktop environment saves the monitor layout.
* Inspect `~/.config/monitors.xml` on GNOME.
* Check whether graphics-driver or docking-station changes affect display detection.
* Avoid running conflicting startup scripts that repeatedly execute `xrandr`.

### 🖆 Black Screen After Changing Display Settings

If a display becomes unusable after changing its resolution or arrangement:

1. Wait briefly to see whether the desktop environment restores the previous configuration.
2. Reconnect the monitor if necessary.
3. Use another working display if available.
4. Reopen display settings and select a supported mode.
5. If necessary, log out and back in.

On X11, you can inspect and change display modes through `xrandr`.

On Wayland, use the desktop environment's display settings or recovery options.

# 🗁 Practical Multi-Monitor Workflows

### 🖆 Software Development Workstation

A two-monitor development environment could use:

| Monitor | Recommended workload |
|---|---|
| Primary | Code editor or IDE |
| Secondary | Browser, terminal, documentation |

This arrangement reduces window switching and provides more workspace.

### 🖆 Productivity and Office Workstation

| Monitor | Recommended workload |
|---|---|
| Primary | Documents and spreadsheets |
| Secondary | Email, calendar, and communication tools |

### 🖆 Presentation Setup

For a presentation:

1. Connect the projector or external display.
2. Open **Settings → Displays**.
3. Enable mirroring if the audience should see the same content.
4. Select a compatible resolution.
5. Verify the presentation before starting.

For presenter notes or private controls, use an extended desktop instead of mirroring when the presentation software supports it.

# 🗁 Practical Exercises

### 🖆 Exercise: Configure a Two-Monitor Desktop

1. Connect an external monitor.
2. Open **Settings → Displays**.
3. Identify both displays.
4. Arrange the external monitor to the right of the laptop display.
5. Set the external monitor as the primary display.
6. Apply the configuration.
7. Move the pointer between the displays.

### 🖆 Exercise: Configure Different Resolutions

1. Connect two monitors with different supported resolutions.
2. Open display settings.
3. Select the first monitor and configure its resolution.
4. Select the second monitor and configure its resolution.
5. Verify that the desktop layout remains usable.

### 🖆 Exercise: Inspect Displays with xrandr

On an X11 session:

```bash
xrandr --query
```

Identify the connected outputs and available modes.

Then experiment with:

```bash
xrandr --output HDMI-1 --auto --right-of eDP-1
```

Replace the output names with those detected on your system.

### 🖆 Exercise: Compare X11 and Wayland Display Management

1. Check the current session type:

   ```bash
   echo "$XDG_SESSION_TYPE"
   ```

2. If both session types are available, log into the other session.
3. Open the display settings.
4. Compare the available configuration options.
5. Run `xrandr --query` in each session.
6. Observe how display management differs.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between extended and mirrored displays?
2. What does a primary monitor control?
3. Which command lists display outputs in an X11 session?
4. What does the `--right-of` option do in `xrandr`?
5. Why might an external monitor show no signal?
6. Why is `xrandr` generally unsuitable for configuring physical displays on Wayland?
7. Where does GNOME store saved monitor configuration information?
8. What should you check when a monitor is detected but its resolution is unavailable?

### 🖆 Answers

1. Extended displays create a larger desktop across multiple screens, while mirrored displays show the same content on multiple screens.
2. It determines the main display for certain desktop elements and default application behavior.
3. `xrandr --query`.
4. It positions one display to the right of another.
5. Possible causes include an incorrect input source, unsupported display mode, cable problems, or graphics-driver issues.
6. Wayland delegates physical display management to the compositor rather than the traditional X11 display-control interface.
7. GNOME commonly stores saved monitor configuration in `~/.config/monitors.xml`.
8. Check supported modes, cable capabilities, graphics drivers, and display connection limitations.

# 🗁 Key Takeaways

* Linux supports extended and mirrored multi-monitor configurations.
* GNOME and other desktop environments provide graphical display-management tools.
* `xrandr` is useful for inspecting and configuring displays in X11 sessions.
* Wayland display configuration should normally be handled through the desktop environment.
* Monitor arrangement affects pointer movement and window placement.
* Different monitors can use different resolutions and refresh rates when supported.
* Laptop docks and USB-C adapters introduce additional hardware and driver considerations.
* Correct cable selection, supported display modes, and graphics-driver configuration are important for reliable multi-monitor operation.

# 🗁 Further Reading

* [GNOME Help — Displays](https://help.gnome.org/users/gnome-help/stable/display.html.en)
* [xrandr Manual](https://www.x.org/releases/current/doc/man/man1/xrandr.1.xhtml)
* [Arch Linux Wiki — Multihead](https://wiki.archlinux.org/title/Multihead)
* [Arch Linux Wiki — Wayland](https://wiki.archlinux.org/title/Wayland)
* [systemd-logind Configuration](https://www.freedesktop.org/software/systemd/man/latest/logind.conf.html)
