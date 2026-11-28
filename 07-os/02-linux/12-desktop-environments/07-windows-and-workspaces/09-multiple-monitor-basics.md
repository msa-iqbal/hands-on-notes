# Multiple Monitor Basics

Multiple monitors allow you to connect two or more displays to a single computer and use them as one extended desktop environment.

Ubuntu GNOME supports multiple monitors through its display management system, allowing users to configure display arrangement, resolution, orientation, scaling, refresh rate, and primary display selection.

Multiple monitors are useful for software development, system administration, content creation, research, and multitasking.

# 🗁 Understanding Multiple Monitor Setups

A multiple monitor setup connects several physical displays to one computer.

For example, a dual-monitor setup might use:

* Monitor 1 for the primary workspace.
* Monitor 2 for documentation, communication, or monitoring tools.

A typical arrangement looks like this:

```text
┌──────────────────────────┐  ┌──────────────────────────┐
│                          │  │                          │
│       Monitor 1          │  │       Monitor 2          │
│       Primary            │  │       Secondary          │
│                          │  │                          │
│   Code Editor            │  │   Browser                │
│   Terminal               │  │   Documentation          │
│                          │  │                          │
└──────────────────────────┘  └──────────────────────────┘
```

The extended desktop allows the mouse pointer and application windows to move between displays.

# 🗁 Understand Display Modes

Ubuntu GNOME generally supports several display modes.

**1. Join Displays**

Join Displays extends the desktop across multiple monitors.

Each monitor provides additional desktop space.

Example:

```text
Monitor 1: Code Editor
Monitor 2: Browser
```

This is the most common configuration for productivity.

**2. Mirror Displays**

Mirror Displays duplicates the same desktop content on multiple monitors.

Example:

```text
Monitor 1: Presentation
Monitor 2: Same Presentation
```

This is useful for presentations, demonstrations, and screen sharing.

**3. Single Display**

A single display configuration uses only one active monitor.

You can disable an external monitor while continuing to use the built-in laptop display, or configure the external display as the only active display when supported.

# 🗁 Connect an External Monitor

Ubuntu can detect supported external displays automatically.

Common connection types include:

* HDMI
* DisplayPort
* USB-C with DisplayPort Alternate Mode
* Thunderbolt
* VGA through compatible hardware or adapters
* DVI through compatible hardware or adapters

Follow these steps:

1. Connect the external monitor to the computer.
2. Turn on the monitor.
3. Select the correct input source on the monitor.
4. Open Ubuntu Settings.
5. Navigate to Displays.
6. Check whether the external display appears.

The available connection types depend on the computer's graphics hardware and ports.

# 🗁 Configure Multiple Displays Using Settings

Ubuntu GNOME provides a graphical interface for managing displays.

Follow these steps:

1. Open Settings.
2. Select Displays.
3. Review the detected monitors.
4. Choose the desired display arrangement.
5. Adjust resolution and orientation if necessary.
6. Configure the primary display.
7. Apply the changes.
8. Confirm the configuration when prompted.

The interface may vary slightly between Ubuntu and GNOME versions.

# 🗁 Arrange Monitor Positions

Monitor arrangement determines how displays are positioned relative to one another.

For example:

```text
┌──────────────────────┐
│                      │
│     Monitor 2        │
│                      │
└──────────────────────┘
             ┌──────────────────────┐
             │                      │
             │     Monitor 1        │
             │                      │
             └──────────────────────┘
```

If Monitor 2 is physically above Monitor 1, arrange them similarly in the Displays interface.

This ensures that the pointer moves naturally between displays.

You can configure displays as:

* Left and right.
* Above and below.
* Diagonal or offset.
* Other arrangements supported by the display manager.

To arrange displays:

1. Open Settings → Displays.
2. Locate the monitor arrangement diagram.
3. Drag the monitor representations.
4. Position them according to their physical placement.
5. Apply the changes.

Correct positioning is important when monitors have different resolutions or dimensions.

# 🗁 Identify Connected Displays

Ubuntu provides command-line tools for inspecting connected display outputs.

The `xrandr` command is commonly used to inspect display outputs under X11.

Run:

```bash
xrandr
```

Example output:

```text
Screen 0: minimum 320 x 200, current 3840 x 1080, maximum 16384 x 16384

HDMI-1 connected primary 1920x1080+0+0
   1920x1080     60.00*+

DP-1 connected 1920x1080+1920+0
   1920x1080     60.00*+
```

This example indicates:

* `HDMI-1` is connected and primary.
* `DP-1` is another connected display.
* Both displays use a resolution of 1920 × 1080.
* The combined desktop is 3840 × 1080.

Display output names vary depending on the graphics hardware and driver.

**Important:** `xrandr` is primarily an X11 tool. Under Wayland, it may show limited information or fail to control the actual desktop display configuration.

For Wayland sessions, use GNOME Settings or the supported Mutter and compositor interfaces.

# 🗁 Check the Current Display Session

Determine whether Ubuntu is running an X11 or Wayland session:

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

This distinction matters because display-management tools do not work identically across both session types.

# 🗁 Configure Display Resolution

Resolution determines the number of pixels displayed on a monitor.

For example:

| Resolution | Description |
|---|---|
| 1280 × 720 | HD |
| 1920 × 1080 | Full HD |
| 2560 × 1440 | QHD |
| 3840 × 2160 | 4K UHD |

A higher resolution provides more desktop space and sharper content when the monitor supports it.

To change resolution:

1. Open Settings.
2. Select Displays.
3. Select the target monitor.
4. Choose a supported resolution.
5. Apply the changes.

Under X11, `xrandr` can also display available resolutions:

```bash
xrandr --query
```

For example, to configure an X11 output:

```bash
xrandr --output HDMI-1 --mode 1920x1080
```

Replace `HDMI-1` with the actual output name.

Do not assume that every monitor supports every resolution.

# 🗁 Configure Display Orientation

Display orientation determines how the desktop is rotated.

Common orientations include:

* Landscape
* Portrait
* Landscape flipped
* Portrait flipped

Portrait orientation can be useful for reading documentation, viewing long source files, and working with vertically oriented content.

Under X11, an example command is:

```bash
xrandr --output HDMI-1 --rotate left
```

Other supported rotation values include:

```bash
normal
left
right
inverted
```

For example, restore normal orientation:

```bash
xrandr --output HDMI-1 --rotate normal
```

Use Ubuntu Settings → Displays for a graphical configuration that works with the active desktop session.

# 🗁 Configure the Primary Monitor

The primary monitor is the main display used by the desktop environment.

Depending on the GNOME configuration, it can influence:

* Where the top bar appears.
* Where the Ubuntu Dock is displayed.
* Where new windows initially appear.
* Which display is treated as the primary workspace display.

To change the primary monitor:

1. Open Settings.
2. Select Displays.
3. Select the monitor you want to use as primary.
4. Enable the primary display option if available.
5. Apply the configuration.

Under X11, use `xrandr`:

```bash
xrandr --output HDMI-1 --primary
```

Replace `HDMI-1` with the correct output name.

The command-line method is intended for X11 sessions.

# 🗁 Enable and Disable Displays

You can disable an external display when it is not needed.

Under X11, inspect connected outputs:

```bash
xrandr --query
```

Disable an output:

```bash
xrandr --output DP-1 --off
```

Enable it again:

```bash
xrandr --output DP-1 --auto
```

The `--auto` option asks the X server to activate the output using a suitable available mode.

For Wayland sessions, use Settings → Displays to enable or disable displays.

# 🗁 Understand Independent and Shared Workspaces

GNOME supports different workspace behavior when multiple monitors are connected.

The setting `workspaces-only-on-primary` controls whether workspaces are restricted to the primary display.

Inspect its value:

```bash
gsettings get org.gnome.mutter workspaces-only-on-primary
```

Enable workspaces only on the primary display:

```bash
gsettings set org.gnome.mutter workspaces-only-on-primary true
```

Disable the restriction:

```bash
gsettings set org.gnome.mutter workspaces-only-on-primary false
```

Restore the default:

```bash
gsettings reset org.gnome.mutter workspaces-only-on-primary
```

The behavior depends on the GNOME version and display configuration.

# 🗁 Understand Different Monitor Refresh Rates

Refresh rate determines how many times per second a monitor updates its image.

It is measured in hertz (Hz).

Common refresh rates include:

* 60 Hz
* 75 Hz
* 120 Hz
* 144 Hz
* 165 Hz
* 240 Hz

A higher refresh rate can provide smoother motion, particularly during scrolling, animation, and gaming.

When using multiple monitors, each display may support a different refresh rate.

For example:

```text
Monitor 1: 1920 × 1080 at 144 Hz
Monitor 2: 1920 × 1080 at 60 Hz
```

Select a supported refresh rate for each display through Settings → Displays.

Under X11, inspect available modes:

```bash
xrandr --query
```

The output may include refresh rates for each available resolution.

# 🗁 Troubleshoot Monitor Detection Problems

If Ubuntu does not detect an external monitor, investigate the connection and graphics stack.

Start with these checks:

1. Verify that the monitor is powered on.
2. Check the selected monitor input source.
3. Reconnect the cable.
4. Try another compatible cable or port.
5. Check whether the graphics driver supports the connected display.
6. Open Settings → Displays and check for detected monitors.
7. Restart the graphical session if necessary.

Inspect PCI graphics hardware:

```bash
lspci | grep -Ei 'vga|3d|display'
```

Inspect connected display outputs under X11:

```bash
xrandr --query
```

Inspect graphics-related kernel messages:

```bash
journalctl -k -b | grep -Ei 'drm|display|hdmi|displayport'
```

For additional graphics-driver information, inspect:

```bash
sudo lshw -C display
```

# 🗁 Troubleshoot Incorrect Monitor Arrangement

If the mouse pointer moves in an unexpected direction between monitors, the virtual display arrangement may not match the physical layout.

For example, if the second monitor is physically on the left but configured on the right, pointer movement will feel incorrect.

Fix it through:

1. Open Settings → Displays.
2. Drag the monitor representations.
3. Match their positions to the physical setup.
4. Apply the changes.
5. Test pointer movement across the displays.

Pay attention to vertical alignment when monitors have different resolutions.

# 🗁 Troubleshoot Resolution and Scaling Problems

Common symptoms include:

* Text appears too small.
* Applications look blurry.
* Display content is cropped.
* One monitor has an unexpectedly low resolution.
* Interface elements have inconsistent sizes.

Check the following:

* Monitor native resolution.
* Graphics driver support.
* Display scaling configuration.
* Fractional scaling availability.
* Application toolkit compatibility.

Use Settings → Displays to select a suitable resolution and scaling value.

Fractional scaling support and behavior depend on the GNOME version and active display session.

# 🗁 Save and Restore Display Configuration

GNOME normally manages display configuration through its display-management system.

The configuration is commonly stored in:

```text
~/.config/monitors.xml
```

Inspect the file:

```bash
cat ~/.config/monitors.xml
```

Back it up:

```bash
cp ~/.config/monitors.xml ~/.config/monitors.xml.backup
```

Restore a previous backup:

```bash
cp ~/.config/monitors.xml.backup ~/.config/monitors.xml
```

The restored configuration may require a logout and login or a graphical session restart before it takes effect.

Do not edit this file manually unless you understand its configuration format and the display settings being changed.

# 🗁 Practical Lab

**Objective:** Configure and manage a dual-monitor Ubuntu desktop.

**STEP 1: CONNECT TWO MONITORS**

Connect an external display to your computer.

Verify that both monitors are powered on and using the correct input sources.

**STEP 2: OPEN DISPLAY SETTINGS**

Navigate to:

```text
Settings → Displays
```

Inspect the detected monitors.

**STEP 3: CONFIGURE JOIN DISPLAYS**

Select the extended desktop option if the interface provides a display mode selector.

Apply the configuration.

**STEP 4: ARRANGE THE MONITORS**

Position the monitor representations to match the physical setup.

Apply the changes and test mouse movement.

**STEP 5: CONFIGURE THE PRIMARY DISPLAY**

Choose the monitor you want to use as the primary display.

**STEP 6: CONFIGURE RESOLUTION AND REFRESH RATE**

Select supported resolution and refresh-rate combinations for each monitor.

**STEP 7: INSPECT DISPLAY OUTPUTS**

Check the current session:

```bash
echo "$XDG_SESSION_TYPE"
```

If using X11, inspect the outputs:

```bash
xrandr --query
```

**STEP 8: TEST DISPLAY ORIENTATION**

If your monitor supports portrait orientation, test it through Settings → Displays.

Restore landscape orientation afterward.

**STEP 9: BACK UP DISPLAY CONFIGURATION**

Run:

```bash
cp ~/.config/monitors.xml ~/.config/monitors.xml.backup
```

**STEP 10: TEST WORKSPACE BEHAVIOR**

Switch between workspaces and observe how the displays behave.

# 🗁 Knowledge Check

1. What is a multiple-monitor setup?
2. What is the difference between Join Displays and Mirror Displays?
3. How can you connect and configure an external monitor?
4. How do you arrange monitor positions?
5. What does the primary monitor control?
6. What is the purpose of display resolution?
7. What is the difference between resolution and refresh rate?
8. What does `xrandr` do?
9. Why is `xrandr` limited under Wayland?
10. How can you disable an external monitor under X11?
11. What does `workspaces-only-on-primary` control?
12. Where is GNOME's monitor configuration commonly stored?
13. How can you troubleshoot a monitor that Ubuntu does not detect?

# 🗁 Key Takeaways

* Multiple monitors expand the available desktop workspace.
* Join Displays extends the desktop across physical monitors.
* Mirror Displays duplicates the same content across displays.
* GNOME provides graphical display configuration through Settings.
* Monitor arrangement controls pointer movement between displays.
* Resolution, orientation, scaling, and refresh rate can be configured independently where supported.
* The primary monitor influences the desktop's main display behavior.
* `xrandr` is primarily intended for X11 display management.
* GNOME commonly stores monitor configuration in `~/.config/monitors.xml`.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [GNOME Help](https://help.gnome.org/)
* [GNOME Mutter](https://gitlab.gnome.org/GNOME/mutter)
* [X.Org Xrandr Documentation](https://www.x.org/releases/current/doc/man/man1/xrandr.1.xhtml)
* [Linux Kernel DRM Documentation](https://docs.kernel.org/gpu/)
