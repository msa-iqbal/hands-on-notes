# Display Resolution and Refresh Rate

Display resolution and refresh rate are two important properties that determine how visual content appears on a monitor.

Resolution controls the number of pixels used to display an image, while refresh rate determines how frequently the display updates its image.

Linux desktop environments provide graphical tools and command-line utilities for inspecting and configuring display settings.

Understanding these concepts helps configure monitors correctly, improve visual clarity, troubleshoot display problems, and optimize desktop performance.

# 🗁 What Is Display Resolution?

Display resolution describes the number of pixels displayed horizontally and vertically.

It is usually written in this format:

```text
WIDTH × HEIGHT
```

For example:

```text
1920 × 1080
```

This means the display contains:

* 1920 horizontal pixels.
* 1080 vertical pixels.

The total number of pixels is:

\[
1920 \times 1080 = 2,073,600
\]

A display resolution determines how much visual information can fit on the screen.

# 🗁 Common Display Resolutions

| Resolution | Common name | Total pixels |
|---|---|---:|
| 1280 × 720 | HD / 720p | 921,600 |
| 1366 × 768 | WXGA | 1,049,088 |
| 1600 × 900 | HD+ | 1,440,000 |
| 1920 × 1080 | Full HD / 1080p | 2,073,600 |
| 2560 × 1440 | QHD / 1440p | 3,686,400 |
| 2560 × 1600 | WQXGA | 4,096,000 |
| 3840 × 2160 | 4K UHD | 8,294,400 |
| 5120 × 2880 | 5K | 14,745,600 |
| 7680 × 4320 | 8K UHD | 33,177,600 |

Higher resolutions provide more pixels, but they also require more graphics processing and may require display scaling to keep interface elements readable.

# 🗁 Understanding Native Resolution

Native resolution is the physical pixel resolution of a display panel.

For example, a monitor with a native resolution of 1920 × 1080 contains a physical grid of 1920 columns and 1080 rows of pixels.

Using the native resolution generally provides the sharpest image because each output pixel can correspond directly to a physical display pixel.

When a different resolution is selected, the display or graphics system may scale the image.

This can cause:

* Blurred text.
* Less sharp interface elements.
* Distorted image proportions if aspect ratios differ.
* Reduced usable desktop space.

For the clearest image, use the monitor's native resolution whenever practical.

# 🗁 Understanding Aspect Ratio

Aspect ratio describes the proportional relationship between a display's width and height.

It is commonly expressed as:

```text
WIDTH : HEIGHT
```

Examples:

| Resolution | Aspect ratio |
|---|---|
| 1280 × 720 | 16:9 |
| 1366 × 768 | Approximately 16:9 |
| 1920 × 1080 | 16:9 |
| 2560 × 1440 | 16:9 |
| 2560 × 1600 | 16:10 |
| 3440 × 1440 | 21:9 |
| 3840 × 2160 | 16:9 |

Aspect ratio affects how images and videos fit on the display.

Using a resolution with an incompatible aspect ratio can result in stretching, black bars, or cropping.

# 🗁 What Is Display Refresh Rate?

Refresh rate describes how many times per second a display updates its image.

It is measured in Hertz (Hz).

For example:

```text
60 Hz
```

means the display can refresh its image up to 60 times per second.

Common refresh rates include:

| Refresh rate | Typical use |
|---|---|
| 50 Hz | Some television and display systems |
| 60 Hz | Standard desktop displays |
| 75 Hz | Entry-level high-refresh displays |
| 90 Hz | Some monitors and laptop displays |
| 120 Hz | High-refresh monitors and displays |
| 144 Hz | Gaming and high-refresh desktop displays |
| 165 Hz | Gaming monitors |
| 240 Hz | High-refresh gaming displays |
| 360 Hz | Specialized competitive gaming displays |

A higher refresh rate can make scrolling, pointer movement, animations, and supported games appear smoother.

The actual experience also depends on frame rate, graphics performance, display response time, and application behavior.

# 🗁 Refresh Rate vs Frame Rate

Refresh rate and frame rate are related, but they are not the same.

**Refresh rate** describes how frequently the monitor updates its image.

**Frame rate** describes how many frames a graphics application or game renders per second.

Frame rate is measured in frames per second (FPS).

For example:

* A monitor running at 60 Hz can refresh 60 times per second.
* A game rendering at 120 FPS produces 120 frames per second.
* A monitor running at 144 Hz can refresh up to 144 times per second.

If a game renders at 40 FPS on a 144 Hz monitor, the display does not receive 144 unique game frames every second.

Display synchronization technologies such as V-Sync, Adaptive Sync, and VRR can help manage differences between rendering and display refresh cycles.

# 🗁 Understanding Variable Refresh Rate

Variable Refresh Rate (VRR) allows a compatible display to adjust its refresh rate dynamically according to the frame rate produced by the graphics system.

This can reduce:

* Screen tearing.
* Stuttering.
* Uneven frame presentation.

Common technologies include:

* AMD FreeSync.
* NVIDIA G-SYNC.
* VESA Adaptive-Sync.

Linux support depends on the graphics driver, display connection, compositor, desktop environment, and session type.

VRR availability should be checked for the specific hardware and software configuration.

# 🗁 Display Resolution and Physical Screen Size

Resolution and physical screen size are different properties.

A 27-inch monitor and a 32-inch monitor can both have a resolution of 2560 × 1440.

However, the pixels are distributed across different physical dimensions.

Pixel density is measured in pixels per inch (PPI).

A higher pixel density generally produces sharper text and images, assuming appropriate scaling.

The approximate pixel density can be calculated using:

\[
PPI = \frac{\sqrt{W^2 + H^2}}{D}
\]

Where:

* \(W\) is horizontal resolution.
* \(H\) is vertical resolution.
* \(D\) is diagonal screen size in inches.

For a 27-inch monitor with a 2560 × 1440 resolution:

\[
PPI = \frac{\sqrt{2560^2 + 1440^2}}{27}
\]

The result is approximately 109 PPI.

# 🗁 Understanding Display Scaling

Display scaling controls the apparent size of interface elements.

It is especially useful for:

* High-resolution monitors.
* Small laptop screens.
* High-density displays.
* Large monitors viewed from a distance.

For example, a 3840 × 2160 display at 200% scaling can provide an interface size similar to a 1920 × 1080 logical desktop while retaining high-resolution rendering.

Scaling is different from changing the monitor's physical resolution.

Common scaling values include:

* 100%.
* 125%.
* 150%.
* 175%.
* 200%.

Fractional scaling support and behavior depend on the desktop environment and display session.

Fractional scaling is covered in the dedicated display scaling document.

# 🗁 Display Resolution in GNOME

GNOME provides a graphical interface for managing display resolution and refresh rate.

Open Settings:

```bash
gnome-control-center display
```

Alternatively:

1. Open the Activities Overview.
2. Search for Settings.
3. Open Settings.
4. Select Displays.

The Displays panel commonly provides:

* Display selection.
* Resolution.
* Refresh rate.
* Orientation.
* Display arrangement.
* Scaling.
* Primary display selection.

Available options depend on the monitor, graphics hardware, driver, and session.

# 🗁 Changing Resolution in GNOME

To change the display resolution:

1. Open Settings.
2. Select Displays.
3. Select the monitor to configure.
4. Open the Resolution selector.
5. Choose the desired resolution.
6. Review the preview.
7. Apply the change.
8. Confirm the new configuration when prompted.

If the display does not work correctly, the confirmation dialog may revert the change after its timeout.

Prefer the monitor's native resolution for normal desktop use.

# 🗁 Changing Refresh Rate in GNOME

To change the refresh rate:

1. Open Settings.
2. Select Displays.
3. Select the target monitor.
4. Open the Refresh Rate selector.
5. Choose a supported refresh rate.
6. Apply the configuration.
7. Confirm the result.

For example, a monitor may offer:

```text
60 Hz
75 Hz
120 Hz
144 Hz
```

The available choices depend on the display's supported modes and the current resolution.

Some displays support higher refresh rates only at particular resolutions or through specific connection standards.

# 🗁 Identifying the Current Display Session

Linux display configuration tools behave differently depending on whether the desktop is running under X11 or Wayland.

Inspect the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Possible results:

```text
x11
```

or:

```text
wayland
```

Inspect the current desktop environment:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

The session type is important when selecting command-line tools.

For example:

* `xrandr` is primarily an X11 display configuration utility.
* GNOME Settings uses the desktop's display management interfaces.
* Wayland compositors generally manage display configuration through compositor-specific mechanisms or desktop settings.

# 🗁 Inspecting Displays with xrandr

`xrandr` is a command-line utility for inspecting and configuring display outputs in X11 sessions.

Check whether it is installed:

```bash
command -v xrandr
```

Display connected monitors and available modes:

```bash
xrandr
```

Example output:

```text
Screen 0: minimum 320 x 200, current 1920 x 1080, maximum 16384 x 16384

HDMI-1 connected primary 1920x1080+0+0
   1920x1080     60.00*+  59.94
   1680x1050     59.95
   1600x900      60.00
   1280x720      60.00
```

Important output information:

| Field | Meaning |
|---|---|
| `HDMI-1` | Display output name |
| `connected` | A monitor is connected |
| `primary` | Primary display |
| `1920x1080` | Current or available resolution |
| `60.00` | Refresh rate in Hz |
| `*` | Current active mode |
| `+` | Preferred mode when indicated |

Output names vary by graphics hardware and connection type.

Examples include:

```text
HDMI-1
DP-1
DP-2
eDP-1
HDMI-A-1
```

# 🗁 Listing Connected Displays

List connected display outputs:

```bash
xrandr --query
```

Display only connected outputs:

```bash
xrandr --query | grep ' connected'
```

Inspect a specific output:

```bash
xrandr --query | grep -A 15 'HDMI-1 connected'
```

Replace `HDMI-1` with the actual output name.

These commands are useful when configuring multiple monitors or troubleshooting an X11 display setup.

# 🗁 Changing Resolution with xrandr

First, inspect the available modes:

```bash
xrandr
```

Then select a supported resolution:

```bash
xrandr --output HDMI-1 --mode 1920x1080
```

Change another output:

```bash
xrandr --output DP-1 --mode 2560x1440
```

The output name and resolution must match the values reported by `xrandr`.

Changing resolution through `xrandr` is primarily applicable to X11 sessions.

# 🗁 Changing Refresh Rate with xrandr

If multiple refresh rates are available for a resolution, select one explicitly.

Example:

```bash
xrandr --output HDMI-1 --mode 1920x1080 --rate 75
```

Another example:

```bash
xrandr --output DP-1 --mode 2560x1440 --rate 144
```

The selected refresh rate must be supported by the output mode.

Inspect the available modes before changing the configuration.

# 🗁 Resetting an X11 Display Configuration

To select a preferred mode:

```bash
xrandr --output HDMI-1 --auto
```

The `--auto` option enables the output using its preferred available mode.

To disable an output:

```bash
xrandr --output HDMI-1 --off
```

To re-enable it:

```bash
xrandr --output HDMI-1 --auto
```

These commands modify the current X11 session configuration and may not persist after logging out.

# 🗁 Understanding Wayland Display Configuration

Wayland does not provide a universal replacement for all `xrandr` functionality.

Under Wayland, the compositor controls display outputs and modes.

For GNOME, use the Displays panel:

```bash
gnome-control-center display
```

For KDE Plasma, use:

```text
System Settings → Display & Monitor
```

Other Wayland compositors may provide their own configuration commands or configuration files.

Examples include:

* `swaymsg` for Sway.
* `hyprctl` for Hyprland.
* Desktop-specific settings interfaces for GNOME and KDE Plasma.

Do not assume that running `xrandr` under Wayland changes the physical monitor configuration. In many Wayland sessions, it only reports the Xwayland compatibility environment.

# 🗁 Inspecting Display Information with GNOME

GNOME's display configuration can be inspected through its graphical settings interface.

Open:

```bash
gnome-control-center display
```

For additional system information, inspect the graphics hardware:

```bash
lspci | grep -Ei 'vga|3d|display'
```

Inspect the active graphics driver:

```bash
lspci -k | grep -A 3 -Ei 'vga|3d|display'
```

These commands help identify the graphics device and kernel driver involved in display output.

# 🗁 Understanding Display Connection Types

The physical connection affects which resolutions and refresh rates are available.

Common display connection types include:

| Connection | Description |
|---|---|
| HDMI | Digital video and audio connection |
| DisplayPort | Digital display interface commonly used for high-resolution monitors |
| USB-C DisplayPort Alt Mode | Carries DisplayPort signals over supported USB-C connections |
| Thunderbolt | Supports display and other high-bandwidth connections |
| VGA | Analog video connection |
| DVI | Digital or analog video, depending on connector type |

The supported resolution and refresh rate depend on:

* Graphics hardware.
* Monitor capabilities.
* Cable specification.
* Port version.
* Display bandwidth.
* Color depth.
* Chroma subsampling.
* Adapter capabilities.

A monitor may support 144 Hz but fail to offer that refresh rate when connected through an insufficient cable or adapter.

# 🗁 Understanding Display Bandwidth

Higher resolutions and refresh rates require more display bandwidth.

For example, transmitting 3840 × 2160 at 144 Hz requires substantially more bandwidth than transmitting 1920 × 1080 at 60 Hz.

Available bandwidth is affected by:

* Resolution.
* Refresh rate.
* Color depth.
* Chroma format.
* Display interface version.
* Compression support.

Display Stream Compression (DSC) can allow compatible hardware to transmit high-resolution, high-refresh-rate signals within available link bandwidth.

When a desired mode is missing, check the monitor, GPU, cable, and port specifications.

# 🗁 Understanding EDID

Extended Display Identification Data (EDID) is information provided by a monitor to describe its capabilities.

It can contain:

* Supported resolutions.
* Supported refresh rates.
* Preferred display mode.
* Manufacturer information.
* Display identification.
* Supported color characteristics.

The graphics system uses EDID information to determine which display modes are available.

Incorrect or incomplete EDID information can cause:

* Missing resolutions.
* Incorrect refresh rates.
* Incorrect monitor identification.
* Unexpected display behavior.

On Linux, EDID information is exposed through kernel interfaces and can be inspected using diagnostic utilities.

# 🗁 Inspecting EDID Information

Display connector information is commonly available under:

```text
/sys/class/drm/
```

List DRM connectors:

```bash
ls /sys/class/drm/
```

Find connected outputs:

```bash
for connector in /sys/class/drm/card*-*; do
    if [ -f "$connector/status" ]; then
        printf '%s: ' "$connector"
        cat "$connector/status"
    fi
done
```

Inspect the EDID file for a connected connector:

```bash
ls -l /sys/class/drm/card*-*/edid
```

Read the raw EDID data:

```bash
sudo cat /sys/class/drm/card0-HDMI-A-1/edid | hexdump -C
```

Replace the connector path with the actual path available on the system.

Raw EDID data is binary. A dedicated EDID parser can convert it into readable display information.

# 🗁 Troubleshooting Missing Resolutions

If the expected resolution is missing, investigate the display connection and driver.

Check the monitor's supported modes:

```bash
xrandr --query
```

For Wayland, inspect the display options in the desktop environment's settings panel.

Check graphics hardware:

```bash
lspci | grep -Ei 'vga|3d|display'
```

Check kernel driver information:

```bash
lspci -k
```

Possible causes include:

* Incorrect graphics driver.
* Unsupported cable or adapter.
* Display connection bandwidth limitations.
* Incorrect EDID information.
* Monitor firmware limitations.
* Docking station restrictions.
* Unsupported display mode.

Start by checking the monitor's native resolution and the cable or adapter specification.

# 🗁 Troubleshooting an Unexpected Refresh Rate

If a monitor is limited to 60 Hz despite supporting a higher refresh rate, inspect the available modes.

Under X11:

```bash
xrandr --query
```

Under GNOME Wayland, open:

```bash
gnome-control-center display
```

Check whether the desired refresh rate is available at the selected resolution.

Possible causes include:

* An insufficient HDMI or DisplayPort cable.
* A port with limited bandwidth.
* A docking station limitation.
* An adapter that does not support the required mode.
* An incorrect graphics driver.
* Monitor configuration settings.
* A resolution and refresh-rate combination that exceeds available bandwidth.

Test another supported cable or port when possible.

# 🗁 Troubleshooting Screen Flickering

Screen flickering can be caused by hardware, drivers, refresh-rate configuration, or display synchronization.

Investigate:

* Whether the flickering occurs at every resolution.
* Whether changing refresh rate affects the problem.
* Whether the monitor reports an unstable signal.
* Whether the graphics driver is functioning correctly.
* Whether a cable or adapter is defective.
* Whether VRR or other display features are involved.

Inspect recent kernel messages:

```bash
journalctl -k -b | grep -Ei 'drm|gpu|display|hdmi|dp'
```

Check the active session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Testing another supported refresh rate can help determine whether the problem is mode-specific.

# 🗁 Troubleshooting Black Screens After Changing Resolution

A display may become unusable if an unsupported mode is selected.

If the desktop provides a confirmation dialog, allow the configuration to revert when the display is not usable.

If the display remains black:

1. Wait for any automatic configuration timeout.
2. Try switching to another virtual terminal with `Ctrl + Alt + F3`.
3. Log in through the terminal if available.
4. Restore a supported configuration.
5. Restart the graphical session if necessary.

Under X11, a supported mode can be selected using `xrandr`.

Under Wayland, use the desktop environment's display configuration mechanism or reset the relevant compositor settings.

Avoid repeatedly applying unsupported modes.

# 🗁 Troubleshooting Incorrect Monitor Detection

If a monitor is not detected, inspect physical and software connections.

Check:

* Whether the monitor is powered on.
* Whether the correct input source is selected.
* Whether the cable is connected securely.
* Whether the graphics output supports the connection.
* Whether the docking station is functioning.
* Whether the graphics driver detects the output.

Under X11:

```bash
xrandr --query
```

Inspect DRM connector status:

```bash
for connector in /sys/class/drm/card*-*; do
    if [ -f "$connector/status" ]; then
        printf '%s: ' "$connector"
        cat "$connector/status"
    fi
done
```

A connector reporting `disconnected` indicates that the kernel does not currently detect an active display connection on that connector.

# 🗁 Understanding Screen Rotation

Display rotation changes the orientation of the desktop output.

Common orientations include:

* Normal.
* Left.
* Right.
* Inverted.

For an X11 session, inspect supported orientations:

```bash
xrandr --query
```

Rotate an output:

```bash
xrandr --output HDMI-1 --rotate left
```

Restore normal orientation:

```bash
xrandr --output HDMI-1 --rotate normal
```

GNOME and other desktop environments also provide orientation controls through their display settings.

Rotation support and behavior depend on the graphics driver and display session.

# 🗁 Understanding Multiple Display Modes

A monitor can advertise several display modes.

For example:

```text
1920x1080 60 Hz
1920x1080 75 Hz
1920x1080 120 Hz
2560x1440 60 Hz
2560x1440 75 Hz
```

Not every resolution necessarily supports every refresh rate.

The display system selects a valid combination based on the monitor's reported capabilities and the available graphics connection.

When configuring a display, select the desired resolution and refresh rate together rather than assuming they are independent.

# 🗁 Best Practices

* Use the monitor's native resolution whenever practical.
* Select a refresh rate supported by the monitor and connection.
* Understand the difference between refresh rate and frame rate.
* Use a suitable HDMI or DisplayPort cable.
* Check graphics driver compatibility.
* Use GNOME or the desktop environment's display settings for Wayland sessions.
* Use `xrandr` primarily for X11 display configuration.
* Inspect connected outputs before changing display modes.
* Avoid applying unsupported resolutions or refresh rates.
* Check EDID information when expected modes are missing.
* Consider display scaling separately from physical resolution.
* Test another cable or port when troubleshooting unstable display signals.

# 🗁 Knowledge Check

1. What is display resolution?
2. What does 1920 × 1080 represent?
3. What is native resolution?
4. What is aspect ratio?
5. What is refresh rate?
6. What is the difference between refresh rate and frame rate?
7. What does Variable Refresh Rate do?
8. What is pixel density?
9. How does display scaling differ from resolution?
10. How can you open GNOME display settings from the terminal?
11. What does `xrandr` do?
12. Which display session is `xrandr` primarily designed for?
13. What does EDID describe?
14. Why might a 144 Hz monitor only offer 60 Hz?
15. How can you inspect connected DRM display connectors?
16. What can cause missing display resolutions?
17. Why is cable bandwidth important?
18. How can you troubleshoot a monitor that is not detected?
19. What is the difference between HDMI and DisplayPort?
20. Why should display configuration tools be selected according to the session type?

# 🗁 Key Takeaways

* Resolution determines the number of pixels used to display an image.
* Native resolution generally provides the sharpest image.
* Refresh rate determines how frequently a display updates.
* Frame rate describes how many frames an application renders per second.
* Variable Refresh Rate can synchronize display refresh behavior with rendering.
* Aspect ratio and pixel density affect visual proportions and clarity.
* GNOME provides graphical display configuration through Settings.
* `xrandr` is primarily an X11 display configuration utility.
* Wayland compositors manage display configuration through their own interfaces.
* EDID communicates monitor capabilities to the graphics system.
* Display cables, adapters, graphics drivers, and connection bandwidth affect available modes.
* Correct troubleshooting begins by inspecting the session type, monitor capabilities, and connected display outputs.

# 🗁 Further Reading

* GNOME Help — Displays: <https://help.gnome.org/>
* X.Org xrandr Manual: <https://www.x.org/releases/current/doc/man/man1/xrandr.1.xhtml>
* Linux Kernel DRM Documentation: <https://docs.kernel.org/gpu/>
* Linux Kernel DRM/KMS Documentation: <https://docs.kernel.org/gpu/drm-kms.html>
* VESA DisplayPort: <https://www.vesa.org/>
* HDMI Licensing Administrator: <https://www.hdmi.org/>
* Wayland Documentation: <https://wayland.freedesktop.org/>
* freedesktop.org: <https://www.freedesktop.org/>
