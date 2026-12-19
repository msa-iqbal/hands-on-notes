# Display and Scaling Problems

Display and scaling problems in Linux desktop environments can affect screen resolution, monitor arrangement, text readability, application layout, and overall desktop usability.

GNOME relies on several components to manage display output:

* Display server: X11 or Wayland.
* Graphics driver: Intel, AMD, or NVIDIA.
* Display manager: GDM or another login manager.
* GNOME display configuration.
* Monitor hardware and connection interfaces.
* Application-specific scaling support.

Common display problems include:

* Incorrect screen resolution.
* Blurry text and application interfaces.
* Display scaling that is too large or too small.
* Fractional scaling problems.
* External monitors not detected.
* Incorrect monitor arrangement.
* Refresh-rate limitations.
* Screen flickering.
* Black screens after login.
* Display configuration not being preserved.
* Different scaling behavior between X11 and Wayland.

This document explains how to inspect display configuration, diagnose common problems, and configure monitors and scaling in GNOME.

### 🖆 Understanding Display Resolution

Display resolution describes the number of pixels displayed horizontally and vertically.

For example:

| Resolution | Total pixels | Common usage |
|---|---:|---|
| 1280 × 720 | 921,600 | HD |
| 1920 × 1080 | 2,073,600 | Full HD |
| 2560 × 1440 | 3,686,400 | QHD |
| 3840 × 2160 | 8,294,400 | 4K UHD |
| 5120 × 2880 | 14,745,600 | 5K |

A higher resolution provides more workspace but may make interface elements appear smaller.

Resolution is different from display scaling. Resolution determines the available physical pixels, while scaling determines how large interface elements appear.

### 🖆 Understanding Display Scaling

Display scaling adjusts the size of interface elements relative to the available display resolution.

Common scaling values include:

* 100%: Standard scaling.
* 125%: Slightly enlarged interface.
* 150%: Larger interface.
* 175%: Intermediate fractional scaling.
* 200%: Double scaling.

For example, a 3840 × 2160 display at 200% scaling provides an effective logical workspace similar to 1920 × 1080.

Fractional scaling uses intermediate values such as 125%, 150%, or 175%.

The exact available scaling options depend on the desktop environment, display server, graphics hardware, and GNOME version.

### 🖆 Understanding DPI and Pixel Density

DPI means dots per inch. In display discussions, PPI (pixels per inch) is generally the more precise term for physical screen pixel density.

A display with higher pixel density packs more pixels into the same physical area.

This can make text and interface elements appear smaller when scaling is not configured appropriately.

Inspecting the physical display dimensions and resolution can help explain why two monitors with the same resolution may have different perceived sizes.

### 🖆 Understanding Multiple Monitor Configurations

GNOME supports multiple monitors with independent display properties.

A multi-monitor setup can involve:

* Primary display selection.
* Extended desktop.
* Mirrored displays.
* Different resolutions.
* Different refresh rates.
* Different monitor orientations.
* Different physical sizes.
* Different scaling requirements.

A typical arrangement might look like this:

```text
+----------------------+     +----------------------+
|                      |     |                      |
|      Monitor 1       |     |      Monitor 2       |
|      Primary         |     |      Secondary       |
|                      |     |                      |
+----------------------+     +----------------------+
```

GNOME stores display configuration information and applies it when the graphical session starts.

### 🖆 X11 and Wayland Display Management

X11 and Wayland handle display configuration differently.

| Feature | X11 | Wayland |
|---|---|---|
| Display configuration | XRandR | Compositor-managed |
| Fractional scaling | Depends on desktop and applications | Better integrated in modern GNOME |
| Per-monitor scaling | Limited in many configurations | Supported by modern GNOME |
| Screen capture | Traditional X11 mechanisms | Portal-based mechanisms |
| Application scaling | Often X11 DPI-based | Depends on toolkit and scaling support |

On X11, `xrandr` is commonly used to inspect and configure display output.

On Wayland, GNOME manages display configuration through its compositor. `xrandr` may show limited or virtualized information and should not be treated as the authoritative configuration tool.

# 🗁 Identifying Display Hardware and Session Configuration

### 🖆 Identify the Current Session Type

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

This distinction is important because display troubleshooting commands differ between the two session types.

### 🖆 Identify the Graphics Hardware

Run:

```bash
lspci | grep -Ei 'vga|3d|display'
```

Example output:

```text
00:02.0 VGA compatible controller: Intel Corporation ...
01:00.0 3D controller: NVIDIA Corporation ...
```

This identifies the graphics hardware detected by the operating system.

### 🖆 Identify the Active Graphics Driver

Run:

```bash
lspci -k | grep -EA3 'VGA|3D|Display'
```

Look for:

```text
Kernel driver in use:
Kernel modules:
```

The active driver helps determine whether the graphics device is using the expected kernel module.

### 🖆 Identify Connected Displays on X11

Run:

```bash
xrandr --query
```

Example output:

```text
Screen 0: minimum 320 x 200, current 1920 x 1080, maximum 16384 x 16384

HDMI-1 connected primary 1920x1080+0+0
   1920x1080     60.00*
   1680x1050     59.95
   1280x720      60.00

DP-1 disconnected
```

Important information includes:

* Output name.
* Connection status.
* Current resolution.
* Available resolutions.
* Refresh rates.
* Primary display.
* Display position.

### 🖆 Identify Connected Displays on Wayland

On GNOME Wayland, use the display settings interface as the primary configuration method.

You can also inspect GNOME's monitor configuration:

```bash
dconf dump /org/gnome/mutter/
```

The monitor configuration is commonly stored in:

```text
~/.config/monitors.xml
```

Inspect it:

```bash
cat ~/.config/monitors.xml
```

The file may contain monitor identification, resolution, refresh rate, scaling, and arrangement information.

GNOME's configuration format can change between versions, so avoid manually editing this file unless you understand the format.

### 🖆 Inspect Display Information with `inxi`

If `inxi` is installed, it can provide a convenient hardware summary.

Install it on Ubuntu:

```bash
sudo apt update
sudo apt install inxi
```

Inspect graphics and display information:

```bash
inxi -G
```

Display additional details:

```bash
inxi -Gxxx
```

# 🗁 Troubleshooting Incorrect Screen Resolution

### 🖆 Problem: The Display Uses a Lower Resolution

Possible causes include:

* Graphics driver problems.
* Incorrect monitor detection.
* Unsupported display mode.
* Faulty HDMI or DisplayPort cable.
* Adapter limitations.
* Docking station limitations.
* Monitor EDID detection problems.

EDID (Extended Display Identification Data) provides information about a monitor's supported resolutions, refresh rates, and capabilities.

**Step 1: Check the available display modes on X11.**

```bash
xrandr --query
```

**Step 2: Inspect the connected display.**

Identify the output name, such as:

```text
HDMI-1
DP-1
eDP-1
```

**Step 3: Check available resolutions.**

Look for the desired resolution in the output's mode list.

**Step 4: Test another cable or port if the expected resolution is missing.**

Some adapters and cables cannot reliably support the required resolution and refresh rate.

**Step 5: Inspect the graphics driver.**

```bash
lspci -k | grep -EA3 'VGA|3D|Display'
```

### 🖆 Problem: Desired Resolution Is Missing on X11

First, inspect the monitor's advertised modes:

```bash
xrandr --query
```

If the desired mode is not listed, investigate the cable, adapter, monitor, and driver before attempting to create a custom mode.

A custom modeline can be generated with `cvt`.

For example:

```bash
cvt 1920 1080 60
```

Example output:

```text
# 1920x1080 59.96 Hz (CVT 2.07M9) hsync: 67.16 kHz
Modeline "1920x1080_60.00" 173.00 1920 2048 2248 2576 1080 1083 1088 1120 -hsync +vsync
```

Use the generated modeline to create a mode:

```bash
xrandr --newmode "1920x1080_60.00" 173.00 1920 2048 2248 2576 1080 1083 1088 1120 -hsync +vsync
```

Add the mode to the connected output:

```bash
xrandr --addmode HDMI-1 "1920x1080_60.00"
```

Apply the mode:

```bash
xrandr --output HDMI-1 --mode "1920x1080_60.00"
```

Replace `HDMI-1` with the actual output name.

A custom modeline does not guarantee that the monitor or connection supports the mode. Do not force unsupported timings.

Remove the custom mode when it is no longer needed:

```bash
xrandr --delmode HDMI-1 "1920x1080_60.00"
xrandr --rmmode "1920x1080_60.00"
```

These commands apply to X11, not normal GNOME Wayland display management.

### 🖆 Problem: Resolution Resets After Restart

Possible causes include:

* Display configuration was not saved.
* Monitor identification changed.
* Docking station detection changed.
* A custom X11 configuration was temporary.
* GNOME monitor configuration became invalid.

On GNOME, configure the display through:

**Settings → Displays**

Apply the desired settings and save the configuration.

Inspect the monitor configuration file:

```bash
ls -l ~/.config/monitors.xml
```

If the configuration appears corrupted, back it up before allowing GNOME to regenerate it:

```bash
cp ~/.config/monitors.xml ~/.config/monitors.xml.backup
```

Log out and log back in after moving the original configuration file out of the way:

```bash
mv ~/.config/monitors.xml ~/.config/monitors.xml.old
```

GNOME can recreate the file using the currently detected monitors.

# 🗁 Troubleshooting Display Scaling Problems

### 🖆 Problem: Text and Icons Are Too Small

Possible causes include:

* High-resolution display.
* Scaling configured at 100%.
* Incorrect font scaling.
* Application toolkit limitations.

Open:

**Settings → Displays**

Select an appropriate scaling value.

For example, a high-density 4K display may require 150% or 200% scaling depending on its physical size and viewing distance.

### 🖆 Problem: Text and Icons Are Too Large

Open:

**Settings → Displays**

Reduce the scaling factor.

You can also inspect the GNOME text scaling factor:

```bash
gsettings get org.gnome.desktop.interface text-scaling-factor
```

Restore the default text scaling factor:

```bash
gsettings reset org.gnome.desktop.interface text-scaling-factor
```

A text scaling factor of `1.0` represents the normal text size.

This setting affects text scaling and is separate from the overall monitor scaling factor.

### 🖆 Problem: Fractional Scaling Is Not Available

Fractional scaling availability depends on the GNOME version, display server, and graphics configuration.

On modern GNOME Wayland sessions, fractional scaling is supported through the compositor.

On older GNOME installations, an experimental Mutter setting may be available.

Inspect the current experimental features:

```bash
gsettings get org.gnome.mutter experimental-features
```

On versions that support the fractional-scaling experimental feature, it can be enabled with:

```bash
gsettings set org.gnome.mutter experimental-features "['scale-monitor-framebuffer']"
```

This replaces the existing experimental-features list. If other experimental features are already configured, preserve them when changing the list.

To restore the default configuration:

```bash
gsettings reset org.gnome.mutter experimental-features
```

Newer GNOME releases may provide fractional scaling without requiring this experimental setting.

### 🖆 Problem: Applications Look Blurry After Fractional Scaling

Fractional scaling can cause different rendering behavior across applications.

Possible causes include:

* XWayland applications using integer scaling.
* Applications that do not support fractional scaling properly.
* Toolkit-specific rendering limitations.
* Bitmap-based interface assets.
* GPU scaling or compositor behavior.

Check whether the application is running through XWayland or using native Wayland support.

Inspect application processes:

```bash
ps -ef | grep -i APPLICATION_NAME
```

Replace `APPLICATION_NAME` with the actual process name.

For GTK applications, inspect available toolkit support and application launch options.

For Qt applications, inspect their platform integration and scaling configuration.

If one application is blurry while others look correct, investigate that application's toolkit and display backend before changing the entire desktop scaling configuration.

### 🖆 Problem: Different Monitors Have Different Scaling Requirements

Modern GNOME Wayland sessions support per-monitor scaling on supported configurations.

Open:

**Settings → Displays**

Select each monitor and configure its scaling independently.

For X11, per-monitor scaling can be more complicated because traditional X11 applications commonly share a global DPI configuration.

When using mixed-DPI monitors, Wayland generally provides a more consistent experience with modern applications.

# 🗁 Troubleshooting Refresh Rate Problems

### 🖆 Understanding Refresh Rate

Refresh rate describes how many times a display updates its image each second.

It is measured in hertz (Hz).

Common refresh rates include:

* 60 Hz.
* 75 Hz.
* 120 Hz.
* 144 Hz.
* 165 Hz.
* 240 Hz.

Higher refresh rates can provide smoother motion, especially during scrolling, gaming, and window movement.

### 🖆 Problem: High Refresh Rate Is Missing

Possible causes include:

* Display cable limitations.
* Adapter limitations.
* Monitor configuration.
* Graphics driver limitations.
* Incorrect display mode.
* Unsupported resolution and refresh-rate combination.

On X11, inspect available refresh rates:

```bash
xrandr --query
```

Example:

```text
1920x1080     60.00*  144.00
```

The asterisk indicates the active refresh rate.

In GNOME, open:

**Settings → Displays**

Select the monitor and inspect the available refresh rates.

### 🖆 Problem: Display Uses an Incorrect Refresh Rate

On X11, use `xrandr` to select a supported mode and refresh rate:

```bash
xrandr --output HDMI-1 --mode 1920x1080 --rate 144
```

Replace the output name, resolution, and refresh rate with values supported by the monitor.

On Wayland, configure the refresh rate through GNOME Display Settings.

### 🖆 Problem: Screen Flickers at a High Refresh Rate

Possible causes include:

* Unstable cable connection.
* Unsupported refresh rate.
* Graphics driver problems.
* Monitor firmware issues.
* Variable refresh-rate compatibility problems.
* DisplayPort or HDMI bandwidth limitations.

Test a lower supported refresh rate.

For example, change from 144 Hz to 120 Hz or 60 Hz and compare behavior.

If flickering disappears at a lower refresh rate, investigate the connection and hardware capabilities.

# 🗁 Troubleshooting Multiple Monitor Problems

### 🖆 Problem: External Monitor Is Not Detected

Possible causes include:

* Loose cable.
* Incorrect monitor input source.
* Faulty adapter.
* Graphics driver issue.
* Docking station problem.
* Display power-management behavior.

Check the physical connection first.

On X11, run:

```bash
xrandr --query
```

On GNOME Wayland, open:

**Settings → Displays**

Use the display configuration interface to check whether the external monitor appears.

Inspect graphics hardware:

```bash
lspci -k | grep -EA3 'VGA|3D|Display'
```

Inspect kernel messages:

```bash
journalctl -k -b | grep -iE 'drm|hdmi|displayport|edid|gpu'
```

### 🖆 Problem: External Monitor Is Detected but Shows No Image

Possible causes include:

* Monitor input source mismatch.
* Unsupported resolution.
* Unsupported refresh rate.
* Display output disabled.
* Cable or adapter failure.

Verify the monitor's selected input source.

On X11, inspect output status:

```bash
xrandr --query
```

If the output is connected but disabled, test a supported mode:

```bash
xrandr --output HDMI-1 --auto
```

On Wayland, enable the monitor through GNOME Display Settings.

### 🖆 Problem: Monitors Are Arranged Incorrectly

Open:

**Settings → Displays**

Drag the monitor representations to match their physical positions.

For example:

```text
+----------------------+ 
|                      |
|     Monitor 2        |
|                      |
+----------------------+
          +----------------------+
          |                      |
          |     Monitor 1        |
          |                      |
          +----------------------+
```

Apply the configuration and verify that the pointer moves naturally between displays.

### 🖆 Problem: Primary Monitor Is Incorrect

Open:

**Settings → Displays**

Select the intended primary monitor.

The primary display commonly determines where the following appear:

* Activities Overview.
* Login-related desktop elements.
* New application windows.
* Panel and workspace behavior.

The exact behavior can vary by GNOME version and desktop configuration.

### 🖆 Problem: External Monitor Configuration Is Not Preserved

Possible causes include:

* Monitor identification changes.
* Different docking configurations.
* Invalid monitor configuration.
* Display connection timing.
* Hardware or driver initialization problems.

Inspect:

```bash
cat ~/.config/monitors.xml
```

Compare the saved monitor configuration with the currently connected hardware.

If the file is invalid, back it up and allow GNOME to recreate the configuration.

# 🗁 Troubleshooting Screen Orientation

### 🖆 Problem: Screen Is Rotated Incorrectly

On X11, inspect the connected output:

```bash
xrandr --query
```

Rotate the display to the normal orientation:

```bash
xrandr --output HDMI-1 --rotate normal
```

Other supported rotation values may include:

```bash
xrandr --output HDMI-1 --rotate left
xrandr --output HDMI-1 --rotate right
xrandr --output HDMI-1 --rotate inverted
```

On Wayland, use:

**Settings → Displays → Orientation**

Select the required orientation.

### 🖆 Problem: Laptop Screen Rotates Unexpectedly

Some laptops and convertible devices include orientation sensors.

Automatic rotation may be controlled by GNOME and the sensor-management service.

Inspect sensor devices:

```bash
monitor-sensor
```

The command is provided by the `iio-sensor-proxy` package on supported Ubuntu systems.

Install it if needed:

```bash
sudo apt install iio-sensor-proxy
```

Inspect its service:

```bash
systemctl status iio-sensor-proxy
```

The availability and behavior of automatic rotation depend on the device's sensor hardware and driver support.

# 🗁 Troubleshooting Screen Flickering and Black Screens

### 🖆 Problem: Screen Flickers Randomly

Possible causes include:

* Graphics driver problems.
* Unsupported refresh rate.
* Faulty display cable.
* GPU instability.
* Compositor problems.
* Variable refresh-rate behavior.
* Hardware acceleration issues.

Inspect kernel graphics messages:

```bash
journalctl -k -b | grep -iE 'drm|gpu|i915|amdgpu|nvidia'
```

Inspect GNOME Shell logs:

```bash
journalctl -b | grep -iE 'gnome-shell|mutter|graphics'
```

Test a lower refresh rate and another cable or display connection.

### 🖆 Problem: Black Screen After Login

Possible causes include:

* GNOME Shell crash.
* Graphics driver initialization failure.
* Incompatible extension.
* Incorrect monitor configuration.
* Display server problems.

Switch to a virtual terminal:

```text
Ctrl + Alt + F3
```

Log in using your username and password.

Inspect the graphical session:

```bash
systemctl status display-manager
```

Inspect GNOME Shell logs:

```bash
journalctl -b | grep -iE 'gnome-shell|mutter|gdm|gpu'
```

Check enabled extensions:

```bash
gnome-extensions list --enabled
```

If the desktop is affected by an incompatible extension, disable the suspected extension from a terminal session where the user configuration is accessible:

```bash
gnome-extensions disable EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual extension identifier.

Return to the graphical session using the appropriate virtual-terminal shortcut for the system.

### 🖆 Problem: Black Screen After Changing Resolution

A selected display mode may not be supported by the monitor or connection.

On X11, return to a supported resolution using a terminal:

```bash
xrandr --output HDMI-1 --auto
```

On Wayland, use a text console to inspect and recover the GNOME monitor configuration.

Back up the existing monitor configuration:

```bash
cp ~/.config/monitors.xml ~/.config/monitors.xml.backup
```

Move the existing file so GNOME can regenerate it:

```bash
mv ~/.config/monitors.xml ~/.config/monitors.xml.old
```

Log out and back in or restart the graphical session.

### 🖆 Problem: Display Becomes Black After Suspend

Possible causes include:

* GPU resume failure.
* Graphics driver problem.
* Monitor power-management issue.
* Docking station behavior.
* Kernel or firmware incompatibility.

Inspect previous boot and current boot logs:

```bash
journalctl -b -k | grep -iE 'drm|gpu|suspend|resume'
```

Inspect the current boot's system messages:

```bash
journalctl -b | grep -iE 'suspend|resume|gnome-shell|mutter'
```

Test with the external monitor disconnected and compare behavior.

# 🗁 Graphics Driver and Display Problems

### 🖆 Identify the Active Graphics Driver

Run:

```bash
lspci -k | grep -EA3 'VGA|3D|Display'
```

Check the active kernel driver.

Common Linux graphics drivers include:

| Graphics hardware | Common kernel driver |
|---|---|
| Intel integrated graphics | `i915` |
| Newer Intel graphics | `xe` on supported hardware and kernels |
| AMD graphics | `amdgpu` |
| NVIDIA proprietary driver | `nvidia` |
| NVIDIA open-source driver | `nouveau` |

The exact driver depends on hardware generation, kernel version, and installed driver packages.

### 🖆 Inspect NVIDIA Driver Status

If the system uses NVIDIA hardware, run:

```bash
nvidia-smi
```

This displays GPU and driver information when the proprietary NVIDIA driver is installed and functioning.

Inspect installed NVIDIA packages:

```bash
ubuntu-drivers devices
```

Check installed driver packages:

```bash
dpkg -l | grep -i nvidia
```

### 🖆 Check Recommended Ubuntu Drivers

Run:

```bash
ubuntu-drivers devices
```

Ubuntu can identify available driver options for supported hardware.

Install recommended drivers through the supported Ubuntu driver-management workflow rather than installing random driver packages.

### 🖆 Inspect Kernel Graphics Messages

Run:

```bash
journalctl -k -b | grep -iE 'drm|gpu|i915|xe|amdgpu|nvidia|nouveau'
```

Look for:

* Driver initialization errors.
* GPU hangs.
* Firmware loading failures.
* Display connector errors.
* EDID errors.
* Modesetting problems.

### 🖆 Check Firmware Messages

Run:

```bash
journalctl -k -b | grep -i firmware
```

Missing or incompatible firmware can prevent graphics hardware from working correctly.

# 🗁 Display Configuration Tools

### 🖆 GNOME Settings

GNOME Display Settings is the preferred graphical configuration interface for GNOME.

Open:

**Settings → Displays**

It supports common operations such as:

* Resolution selection.
* Scaling.
* Refresh rate selection.
* Monitor arrangement.
* Primary display selection.
* Display orientation.
* Mirroring.

### 🖆 XRandR

`xrandr` is a command-line utility for configuring RandR-supported X11 displays.

Inspect outputs:

```bash
xrandr --query
```

List available modes:

```bash
xrandr --verbose
```

Set a resolution:

```bash
xrandr --output HDMI-1 --mode 1920x1080
```

Set a refresh rate:

```bash
xrandr --output HDMI-1 --rate 60
```

Enable an output:

```bash
xrandr --output HDMI-1 --auto
```

Disable an output:

```bash
xrandr --output HDMI-1 --off
```

These commands are intended for X11 sessions.

### 🖆 GNOME Mutter

Mutter is the window manager and compositor used by GNOME Shell.

It manages:

* Window composition.
* Display outputs.
* Monitor layouts.
* Scaling.
* Rendering.
* Window placement.
* Display-server integration.

Inspect experimental features:

```bash
gsettings get org.gnome.mutter experimental-features
```

Inspect GNOME Mutter settings:

```bash
gsettings list-recursively org.gnome.mutter
```

### 🖆 Dconf Monitor Configuration

GNOME monitor configuration is commonly saved in:

```text
~/.config/monitors.xml
```

Inspect the file:

```bash
cat ~/.config/monitors.xml
```

Check its modification time:

```bash
stat ~/.config/monitors.xml
```

Use GNOME Display Settings to make normal changes instead of manually editing this file.

# 🗁 Display Troubleshooting Checklist

### 🖆 Hardware Checklist

* [ ] Confirm that the monitor is powered on.
* [ ] Confirm the correct monitor input source.
* [ ] Check HDMI, DisplayPort, USB-C, or adapter connections.
* [ ] Test another cable if possible.
* [ ] Test another display port.
* [ ] Verify monitor-supported resolutions.
* [ ] Verify refresh-rate capabilities.
* [ ] Check docking station compatibility.

### 🖆 Software Checklist

* [ ] Identify the current session type.
* [ ] Identify the graphics hardware.
* [ ] Check the active graphics driver.
* [ ] Inspect available resolutions.
* [ ] Inspect refresh rates.
* [ ] Check GNOME Display Settings.
* [ ] Check monitor scaling.
* [ ] Inspect `monitors.xml`.
* [ ] Review kernel graphics logs.
* [ ] Review GNOME Shell logs.
* [ ] Check for graphics driver updates.

### 🖆 Recovery Checklist

* [ ] Reconnect the monitor.
* [ ] Test a supported resolution.
* [ ] Test a lower refresh rate.
* [ ] Disable suspected conflicting extensions.
* [ ] Restore a valid monitor configuration.
* [ ] Re-login to the graphical session.
* [ ] Test another display cable or adapter.
* [ ] Verify that the configuration persists after reboot.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Display Hardware

Run:

```bash
lspci | grep -Ei 'vga|3d|display'
```

Then run:

```bash
lspci -k | grep -EA3 'VGA|3D|Display'
```

Record:

* Graphics manufacturer.
* Graphics model.
* Active kernel driver.
* Available kernel modules.

### 🖆 Exercise: Identify the Display Session

Run:

```bash
echo "$XDG_SESSION_TYPE"
```

Record whether the session uses X11 or Wayland.

Explain why this distinction matters when choosing display troubleshooting tools.

### 🖆 Exercise: Inspect Display Resolution

On X11, run:

```bash
xrandr --query
```

Record:

* Connected outputs.
* Current resolution.
* Available resolutions.
* Current refresh rate.
* Primary display.

On Wayland, collect the same information through GNOME Display Settings.

### 🖆 Exercise: Change Display Resolution

On X11, select a supported resolution:

```bash
xrandr --output HDMI-1 --mode 1920x1080
```

Replace the output and resolution with values supported by your monitor.

On Wayland, use GNOME Display Settings.

Observe how the desktop layout changes.

### 🖆 Exercise: Configure Display Scaling

Open:

**Settings → Displays**

Test available scaling options.

Compare:

* Text readability.
* Icon size.
* Application layout.
* Available workspace.
* External monitor behavior.

Restore the preferred scaling value afterward.

### 🖆 Exercise: Configure Multiple Monitors

Connect a second display.

Configure:

1. Extended desktop mode.
2. Primary display.
3. Monitor arrangement.
4. Resolution.
5. Refresh rate.
6. Scaling.

Move the pointer between displays and verify that the arrangement matches the physical setup.

### 🖆 Exercise: Inspect Monitor Configuration

Run:

```bash
cat ~/.config/monitors.xml
```

Identify the configured monitors and inspect their saved properties.

Do not manually change the file during this exercise.

### 🖆 Exercise: Investigate a Display Error

Inspect kernel messages:

```bash
journalctl -k -b | grep -iE 'drm|gpu|edid|display'
```

Inspect GNOME Shell messages:

```bash
journalctl -b | grep -iE 'gnome-shell|mutter|display'
```

Identify any errors related to graphics hardware or display configuration.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between resolution and display scaling?
2. What does DPI represent?
3. Why can a high-resolution display make interface elements appear small?
4. What is fractional scaling?
5. What is the difference between X11 and Wayland display management?
6. Which command identifies the current session type?
7. Which command displays graphics hardware?
8. How can you inspect the active graphics driver?
9. Which command displays connected X11 monitors?
10. Why should `xrandr` not be treated as the authoritative display configuration tool on Wayland?
11. Where does GNOME commonly store monitor configuration?
12. What is EDID?
13. Which command displays available X11 display modes?
14. How can you change the resolution on X11?
15. How can you change display scaling in GNOME?
16. Why might a monitor fail to appear after connecting it?
17. What can cause flickering at a high refresh rate?
18. Why might applications look blurry with fractional scaling?
19. How can you inspect kernel graphics errors?
20. What is the role of Mutter in GNOME?

### 🖆 Answers

1. Resolution describes the number of physical pixels; scaling controls the apparent size of interface elements.
2. DPI means dots per inch; PPI is the more precise measure of physical pixel density for displays.
3. More pixels are packed into the same physical area, making unscaled interface elements smaller.
4. Fractional scaling uses intermediate scaling factors such as 125%, 150%, or 175%.
5. X11 commonly uses XRandR, while Wayland display configuration is managed by the compositor.
6. `echo "$XDG_SESSION_TYPE"`.
7. `lspci | grep -Ei 'vga|3d|display'`.
8. `lspci -k`.
9. `xrandr --query`.
10. Wayland does not expose the same display-control interface as X11.
11. `~/.config/monitors.xml`.
12. EDID is monitor-provided information describing display capabilities and supported modes.
13. `xrandr --query` or `xrandr --verbose`.
14. `xrandr --output OUTPUT --mode RESOLUTION`.
15. Open Settings → Displays and select a scaling value.
16. Cable, adapter, input-source, driver, or hardware detection problems.
17. Cable limitations, unsupported modes, driver problems, or monitor compatibility issues.
18. Some applications and toolkits do not render fractional scaling consistently.
19. `journalctl -k -b`.
20. Mutter manages GNOME window composition, display outputs, rendering, and related desktop behavior.

# 🗁 Key Takeaways

* Resolution and scaling are separate display properties.
* Physical pixel density affects perceived interface size.
* X11 and Wayland use different display-management mechanisms.
* `xrandr` is primarily an X11 display configuration tool.
* GNOME Display Settings is the preferred interface for configuring GNOME monitors.
* `lspci` helps identify graphics hardware and active drivers.
* `~/.config/monitors.xml` stores GNOME monitor configuration.
* EDID provides information about monitor capabilities.
* Fractional scaling behavior depends on GNOME, the display server, and application toolkit support.
* Refresh-rate problems may originate from cables, adapters, drivers, or monitor limitations.
* Kernel and GNOME Shell logs are useful for diagnosing graphics problems.
* Always test supported display modes before attempting custom configurations.

# 🗁 Further Reading

* [GNOME Documentation](https://help.gnome.org/)
* [GNOME Mutter](https://gitlab.gnome.org/GNOME/mutter)
* [XRandR Manual](https://www.x.org/releases/current/doc/man/man1/xrandr.1.xhtml)
* [Linux Kernel DRM Documentation](https://docs.kernel.org/gpu/)
* [Ubuntu Documentation](https://help.ubuntu.com/)
* [Arch Linux Wiki: XRandR](https://wiki.archlinux.org/title/Xrandr)
* [Arch Linux Wiki: Wayland](https://wiki.archlinux.org/title/Wayland)
* [Arch Linux Wiki: HiDPI](https://wiki.archlinux.org/title/HiDPI)
