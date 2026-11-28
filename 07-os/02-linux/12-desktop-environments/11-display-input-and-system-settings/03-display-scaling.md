# Display Scaling in Linux

Display scaling controls the size of interface elements displayed on a monitor. It determines how large text, icons, application windows, buttons, and other graphical elements appear relative to the display's physical pixel resolution.

Scaling is particularly important when using:

* High-resolution displays.
* 4K monitors.
* HiDPI laptop screens.
* External monitors with different pixel densities.
* Multiple monitors with different resolutions.
* Desktop environments with mixed-DPI configurations.

Linux desktop environments support different scaling mechanisms. GNOME, KDE Plasma, Xfce, and Cinnamon may provide different scaling options and behavior.

This guide focuses on display scaling in Linux, particularly Ubuntu with GNOME.

# 🗁 Understanding Display Scaling

### 🖆 What Is Display Scaling?

Display scaling increases or decreases the logical size of interface elements without necessarily changing the monitor's physical resolution.

For example, a monitor with a resolution of 3840 × 2160 contains four times as many pixels as a 1920 × 1080 display.

Without scaling, interface elements designed for a lower-resolution display may appear too small.

Scaling makes those elements more comfortable to read and interact with.

### 🖆 Resolution vs. Scaling

Resolution and scaling are related but different concepts.

| Property | Purpose |
|---|---|
| Resolution | Determines the number of physical pixels used by the display |
| Scaling | Determines the logical size of interface elements |
| Refresh rate | Determines how frequently the display updates |
| DPI | Describes pixel density relative to physical display dimensions |

For example:

* Resolution: 3840 × 2160.
* Scaling: 200%.
* Logical desktop resolution: approximately 1920 × 1080.

At 200% scaling, an interface element designed to occupy 100 logical pixels may occupy approximately 200 physical pixels in each dimension.

### 🖆 Understanding DPI and HiDPI

DPI means dots per inch. In display discussions, PPI (pixels per inch) is the more precise term for pixel density.

A HiDPI display has a relatively high pixel density.

Common examples include:

* 13-inch laptop with a 1920 × 1080 display.
* 14-inch laptop with a 2880 × 1800 display.
* 27-inch monitor with a 3840 × 2160 display.

Higher pixel density produces sharper images and text, but interface scaling may be necessary to maintain readable element sizes.

### 🖆 Logical Pixels and Physical Pixels

Modern desktop environments often distinguish between logical pixels and physical pixels.

A logical pixel represents a unit used by the graphical interface for layout and positioning.

A physical pixel represents an actual pixel on the monitor.

At 100% scaling:

```text
1 logical pixel ≈ 1 physical pixel
```

At 200% scaling:

```text
1 logical pixel ≈ 2 physical pixels
```

This relationship helps applications maintain consistent physical interface sizes across displays with different pixel densities.

# 🗁 Display Scaling in GNOME

### 🖆 Opening Display Settings

Open GNOME's display settings:

```bash
gnome-control-center display
```

Alternatively:

1. Open **Settings**.
2. Navigate to **Displays**.
3. Select the monitor you want to configure.
4. Locate the **Scale** option.

Available scaling factors depend on the monitor, graphics stack, GNOME version, and session type.

### 🖆 Understanding Common Scaling Factors

| Scaling | Typical behavior |
|---|---|
| 100% | Standard interface size |
| 125% | Slightly larger interface |
| 150% | Moderately larger interface |
| 175% | Larger interface |
| 200% | Twice the logical size in each dimension |

These values are examples. Not every desktop environment or configuration exposes all of them.

### 🖆 Changing Display Scaling

To change the scaling factor:

1. Open **Settings → Displays**.
2. Select the target monitor.
3. Choose a suitable scaling percentage.
4. Apply the configuration.
5. Confirm the display settings if prompted.

Check the resulting interface size and text readability.

Some applications may require restarting or logging out and back in before all scaling changes are reflected.

### 🖆 Choosing an Appropriate Scaling Factor

The best scaling factor depends on:

* Monitor size.
* Resolution.
* Viewing distance.
* User preference.
* Application compatibility.
* Available display modes.

For example:

| Display | Possible starting point |
|---|---|
| 24-inch 1080p monitor | 100% |
| 27-inch 1440p monitor | 100% or 125% |
| 27-inch 4K monitor | 150% or 200% |
| 13-inch 4K laptop | 200% or higher |

These are starting points rather than fixed recommendations. Adjust them according to readability and available workspace.

# 🗁 Fractional Scaling

### 🖆 What Is Fractional Scaling?

Fractional scaling uses scaling factors that are not whole multiples of 100%.

Examples include:

* 125%.
* 150%.
* 175%.

Fractional scaling is useful when 100% is too small but 200% is too large.

It provides more flexibility for displays with high pixel density.

### 🖆 Fractional Scaling in GNOME

Fractional scaling availability depends on the GNOME version and display session.

On supported GNOME installations, fractional scaling can be exposed through the experimental Mutter setting:

```bash
gsettings set org.gnome.mutter experimental-features "['scale-monitor-framebuffer']"
```

After enabling it:

1. Open **Settings → Displays**.
2. Inspect the available scaling factors.
3. Select a fractional scaling value.
4. Apply the configuration.

To inspect the current setting:

```bash
gsettings get org.gnome.mutter experimental-features
```

To disable this feature by clearing the experimental feature list:

```bash
gsettings reset org.gnome.mutter experimental-features
```

**Important:** The experimental feature mechanism is version-dependent. The setting may be deprecated, ignored, or unavailable in newer GNOME releases. Check the GNOME version and supported display configuration options before relying on it.

### 🖆 Fractional Scaling and Rendering

Fractional scaling can introduce additional rendering work.

Depending on the compositor and rendering implementation, applications may be rendered at a different resolution and then rescaled.

Potential effects include:

* Increased GPU workload.
* Higher memory usage.
* Slightly blurred applications using incompatible scaling paths.
* Different rendering behavior between native Wayland and XWayland applications.

Modern GNOME and Wayland applications generally provide better scaling behavior than older applications that rely on XWayland.

### 🖆 Fractional Scaling vs. Integer Scaling

| Feature | Integer scaling | Fractional scaling |
|---|---|---|
| Example | 100%, 200% | 125%, 150%, 175% |
| Interface size | Larger increments | Smaller increments |
| Flexibility | More limited | More flexible |
| Rendering overhead | Often lower | May be higher |
| Compatibility | Generally predictable | Depends more on application and compositor |

# 🗁 Per-Monitor Scaling

### 🖆 Understanding Per-Monitor Scaling

Per-monitor scaling allows different scaling factors for different displays.

This is useful when connecting monitors with different pixel densities.

For example:

| Monitor | Resolution | Scaling |
|---|---|---|
| Laptop display | 2880 × 1800 | 200% |
| External monitor | 1920 × 1080 | 100% |
| 4K monitor | 3840 × 2160 | 150% |

The desktop environment can maintain more consistent interface sizes across the displays.

### 🖆 Configuring Different Scaling Factors

In GNOME:

1. Open **Settings → Displays**.
2. Select the first monitor.
3. Configure its scaling factor.
4. Select the second monitor.
5. Configure its scaling factor independently, if supported.
6. Apply the configuration.

The exact behavior depends on GNOME version, Wayland or X11 session, and graphics hardware.

### 🖆 Mixed-DPI Environments

A mixed-DPI environment contains displays with significantly different pixel densities.

For example:

```text
+----------------------+----------------------+
|                      |                      |
|   Laptop Display     |    External 4K       |
|                      |                      |
|   2880 x 1800        |    3840 x 2160       |
|   200% scaling       |    150% scaling      |
|                      |                      |
+----------------------+----------------------+
```

Applications may behave differently when moved between displays.

Potential issues include:

* Text changing size.
* Window dimensions changing.
* Blurry application interfaces.
* Inconsistent font rendering.
* Different behavior between Wayland and XWayland applications.

Native Wayland applications generally handle per-monitor scaling more consistently because they can receive information about the display they occupy.

# 🗁 Scaling on Wayland and X11

### 🖆 Wayland Scaling

Wayland delegates display scaling and output management to the compositor.

In GNOME:

* Mutter manages the display configuration.
* Scaling can be configured through GNOME Settings.
* Per-monitor scaling is supported in appropriate configurations.
* Native Wayland applications can receive output-specific scaling information.

Wayland generally provides a better foundation for mixed-DPI desktop environments.

### 🖆 X11 Scaling

X11 commonly uses a global DPI configuration and desktop-environment-specific scaling mechanisms.

A traditional X11 scaling workflow may involve:

* Changing desktop interface scaling.
* Configuring font DPI.
* Adjusting toolkit-specific settings.
* Using application-specific scaling options.

Different applications may interpret scaling settings differently.

### 🖆 Checking the Session Type

Run:

```bash
echo "$XDG_SESSION_TYPE"
```

Possible output:

```text
wayland
```

or:

```text
x11
```

### 🖆 Comparing Wayland and X11 Scaling

| Feature | Wayland | X11 |
|---|---|---|
| Per-monitor scaling | Supported by capable compositors | More limited and inconsistent |
| Fractional scaling | Supported by modern desktop environments | Often requires additional configuration |
| Native application scaling | Compositor-aware | Depends on toolkit and DPI configuration |
| Legacy application behavior | May use XWayland | Native X11 behavior |
| Configuration | Usually through desktop settings | Desktop settings and additional configuration |

# 🗁 Font and Interface Scaling

### 🖆 Font Scaling in GNOME

Font scaling changes text size independently of the overall display scaling.

GNOME provides a text scaling factor through the interface schema.

Inspect the current value:

```bash
gsettings get org.gnome.desktop.interface text-scaling-factor
```

Change it:

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.25
```

Reset it:

```bash
gsettings reset org.gnome.desktop.interface text-scaling-factor
```

A value of `1.25` increases the configured text size by approximately 25%.

This setting does not replace monitor scaling. It adjusts text independently.

### 🖆 Interface Scaling vs. Font Scaling

| Configuration | Effect |
|---|---|
| Display scaling | Changes the logical size of interface elements |
| Text scaling | Changes text size |
| Font size | Changes the configured size of a particular font |
| DPI configuration | Influences how applications interpret physical display density |

Use display scaling when the entire interface is too small or too large.

Use text scaling when interface controls are comfortable but text needs adjustment.

### 🖆 Checking GNOME Interface Settings

Inspect the interface schema:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

Inspect the text scaling factor:

```bash
gsettings get org.gnome.desktop.interface text-scaling-factor
```

# 🗁 Troubleshooting Display Scaling

### 🖆 Text Appears Blurry

Possible causes include:

* Fractional scaling rendering behavior.
* XWayland application scaling.
* Incorrect resolution.
* Application-specific DPI configuration.
* Bitmap-based application interfaces.

Try:

1. Confirm that the monitor uses its native resolution.
2. Test a different scaling factor.
3. Restart the affected application.
4. Check whether the application supports native Wayland.
5. Compare the application in Wayland and X11 sessions, where available.

### 🖆 Applications Appear Too Small

Possible solutions include:

* Increase display scaling.
* Increase the GNOME text scaling factor.
* Adjust application-specific font settings.
* Check whether the application is using XWayland.
* Inspect toolkit-specific scaling settings.

### 🖆 Applications Appear Too Large

Try:

1. Reduce the display scaling factor.
2. Reset unnecessary text scaling.
3. Check application-specific zoom settings.
4. Restart applications after changing scaling.

Inspect the GNOME text scaling factor:

```bash
gsettings get org.gnome.desktop.interface text-scaling-factor
```

Reset it if necessary:

```bash
gsettings reset org.gnome.desktop.interface text-scaling-factor
```

### 🖆 Scaling Changes Are Not Applied

Try the following:

1. Confirm that the new display configuration was applied.
2. Reopen **Settings → Displays**.
3. Restart the affected application.
4. Log out and back in if necessary.
5. Check the current desktop session type.
6. Inspect whether the graphics driver supports the selected display mode.

### 🖆 Different Scaling Between Applications

Applications may use different graphical toolkits and display protocols.

Common technologies include:

* GTK 3.
* GTK 4.
* Qt.
* Electron.
* XWayland.
* Native Wayland.

A native Wayland application and an older XWayland application may render at different apparent sizes.

Inspect application documentation for toolkit-specific scaling support.

# 🗁 Practical Exercises

### 🖆 Exercise: Configure Display Scaling

1. Open **Settings → Displays**.
2. Select your primary monitor.
3. Inspect the available scaling factors.
4. Apply a suitable scaling factor.
5. Compare text and interface sizes.
6. Restore the preferred setting.

### 🖆 Exercise: Configure Font Scaling

Inspect the current value:

```bash
gsettings get org.gnome.desktop.interface text-scaling-factor
```

Increase the text scaling factor:

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.25
```

Observe the change in text size.

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface text-scaling-factor
```

### 🖆 Exercise: Inspect Fractional Scaling Support

Check the GNOME version:

```bash
gnome-shell --version
```

Inspect the Mutter experimental features:

```bash
gsettings get org.gnome.mutter experimental-features
```

Open **Settings → Displays** and determine whether fractional scaling options are available.

### 🖆 Exercise: Compare Mixed-DPI Displays

If two displays with different pixel densities are available:

1. Connect both displays.
2. Configure each monitor independently.
3. Compare interface sizes.
4. Move applications between displays.
5. Observe whether text and window dimensions change.
6. Compare native Wayland and XWayland application behavior.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between resolution and display scaling?
2. What does HiDPI mean?
3. What is fractional scaling?
4. Why is fractional scaling useful?
5. What is a mixed-DPI environment?
6. How does Wayland handle display scaling?
7. What does the GNOME `text-scaling-factor` setting control?
8. Why can an XWayland application appear blurry under fractional scaling?
9. Which command displays the current session type?
10. Why should native monitor resolution generally be preferred?

### 🖆 Answers

1. Resolution determines the number of physical pixels; scaling determines the logical size of interface elements.
2. HiDPI describes a display with relatively high pixel density.
3. Fractional scaling uses non-integer scaling factors such as 125% or 150%.
4. It provides more flexibility between standard integer scaling values.
5. It is a desktop environment containing displays with different pixel densities.
6. The Wayland compositor manages scaling and communicates display information to applications.
7. It changes text size independently of overall display scaling.
8. The application may be rendered using a different scaling path and then resampled.
9. `echo "$XDG_SESSION_TYPE"`.
10. Native resolution generally provides the sharpest image and avoids unnecessary display resampling.

# 🗁 Key Takeaways

* Display scaling controls the logical size of graphical interface elements.
* Resolution and scaling are separate display properties.
* HiDPI displays often require scaling for comfortable use.
* Fractional scaling provides intermediate values such as 125% and 150%.
* Per-monitor scaling is useful for mixed-DPI environments.
* Wayland provides a more modern foundation for per-monitor scaling.
* GNOME text scaling can be adjusted independently of display scaling.
* Application toolkit and display-protocol compatibility affect rendering quality.
* The best scaling factor depends on the monitor, viewing distance, and personal preference.

# 🗁 Further Reading

* [GNOME Help — Displays](https://help.gnome.org/users/gnome-help/stable/display.html.en)
* [GNOME Mutter Documentation](https://gnome.pages.gitlab.gnome.org/mutter/)
* [Wayland Documentation](https://wayland.freedesktop.org/)
* [Arch Linux Wiki — HiDPI](https://wiki.archlinux.org/title/HiDPI)
* [Arch Linux Wiki — Wayland](https://wiki.archlinux.org/title/Wayland)
