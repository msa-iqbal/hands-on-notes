# Wayland and X11 Issues

Linux desktop environments use display server technologies to manage graphical sessions, windows, input devices, and communication between applications and the display hardware.

The two major display server technologies traditionally used by Linux desktops are:

* **X11 (X Window System):** A mature display server architecture used by Linux and Unix-like systems for decades.
* **Wayland:** A modern display server protocol designed to simplify graphical display management, improve security boundaries, and reduce architectural complexity.

GNOME supports both Wayland and X11 sessions, although the availability of an X11 session depends on the GNOME version and Linux distribution.

Ubuntu has used Wayland as the default GNOME session on many recent releases. However, the available session types and behavior vary by release, hardware, drivers, and installed packages.

Common problems include:

* Black screen after login.
* Login loop or session failure.
* Applications opening with rendering problems.
* Screen sharing not working.
* Remote desktop compatibility problems.
* Screen recording failures.
* Fractional scaling issues.
* External monitors behaving incorrectly.
* Mouse and keyboard input problems.
* Graphics driver crashes.
* Applications behaving differently between Wayland and X11.
* Legacy applications failing to display correctly.

This document explains how to identify, troubleshoot, and compare Wayland and X11 sessions.

### 🖆 Understanding the Display Architecture

A graphical Linux session contains several cooperating components:

| Component | Responsibility |
|---|---|
| Kernel graphics subsystem | Provides hardware access and graphics interfaces |
| DRM/KMS | Manages graphics devices, display modes, and connectors |
| Display server or compositor | Manages graphical output and application surfaces |
| Window manager | Controls window placement, focus, and decorations |
| Desktop environment | Provides panels, settings, applications, and desktop integration |
| Display manager | Handles graphical login and session startup |
| Applications | Render and display their graphical interfaces |

In GNOME, Mutter acts as both the Wayland compositor and the X11 window manager.

### 🖆 Wayland Architecture

Wayland is a display protocol through which applications communicate with a compositor.

The compositor manages application surfaces, input routing, display output, and window composition.

```mermaid
flowchart TD
    A[Application] --> B[Wayland Protocol]
    B --> C[GNOME Mutter Compositor]
    C --> D[DRM and KMS]
    D --> E[Graphics Hardware]
    E --> F[Monitor]
```

Key characteristics:

* The compositor controls graphical output.
* Applications communicate through Wayland protocols.
* Input events are managed through the compositor.
* Applications generally have stronger isolation from other applications.
* Screen capture and remote input use controlled protocols.
* Modern graphics integration is a primary design goal.

### 🖆 X11 Architecture

X11 uses a client-server architecture.

Applications communicate with an X server, while a window manager and desktop environment provide window management and desktop behavior.

```mermaid
flowchart TD
    A[Application] --> B[X11 Protocol]
    B --> C[X Server]
    C --> D[Graphics Driver]
    D --> E[Graphics Hardware]
    E --> F[Monitor]
    G[Window Manager] --> C
    H[Desktop Environment] --> G
```

Key characteristics:

* Applications communicate with an X server.
* Window management is handled by a separate window manager.
* Mature support exists for many older applications.
* Remote display and forwarding have long-standing support.
* Applications can often interact more freely with other X11 clients than Wayland clients.

### 🖆 Wayland vs X11

| Feature | Wayland | X11 |
|---|---|---|
| Architecture | Compositor-based protocol | Client-server window system |
| Security isolation | Stronger application isolation | More permissive client interaction |
| Screen capture | Portal and compositor integration | Established capture interfaces |
| Fractional scaling | Depends on compositor and application support | Often uses toolkit-specific scaling |
| Remote display | Requires compatible remote desktop protocols | Mature X forwarding support |
| Legacy application support | May require XWayland | Native |
| Input management | Compositor-controlled | X server-based |
| Modern GNOME support | Primary development target | Availability depends on GNOME release |
| Application compatibility | Generally good, with some exceptions | Broad legacy compatibility |

Neither system guarantees better performance in every situation. Hardware drivers, compositor implementation, application toolkits, and workload all affect the result.

# 🗁 Identifying the Current Session

### 🖆 Check the Session Type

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

This is the quickest way to identify the display session used by the current graphical login.

### 🖆 Check the Desktop Environment

Run:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Example:

```text
ubuntu:GNOME
```

The exact output depends on the distribution and desktop environment.

### 🖆 Inspect the Current Session with loginctl

Run:

```bash
loginctl list-sessions
```

Identify the graphical session ID and inspect it:

```bash
loginctl show-session SESSION_ID -p Name -p Type -p Class -p Desktop -p State
```

Replace `SESSION_ID` with the actual session identifier.

Example:

```bash
loginctl show-session "$XDG_SESSION_ID" -p Type -p Desktop -p State
```

### 🖆 Check the Wayland Display Environment

Run:

```bash
echo "$WAYLAND_DISPLAY"
```

A Wayland session commonly returns a display socket name such as:

```text
wayland-0
```

An empty result may indicate that the current shell does not have a Wayland display environment. It should not be used as the only test for identifying the session.

### 🖆 Check the X11 Display Environment

Run:

```bash
echo "$DISPLAY"
```

An X11 display commonly looks like:

```text
:0
```

A Wayland session running XWayland may also have a `DISPLAY` value because XWayland provides compatibility for X11 applications.

Therefore, use `XDG_SESSION_TYPE` or `loginctl` as the primary session identification method.

### 🖆 Inspect the Session Environment Together

Run:

```bash
printf "Desktop: %s\n" "$XDG_CURRENT_DESKTOP"
printf "Session type: %s\n" "$XDG_SESSION_TYPE"
printf "Wayland display: %s\n" "$WAYLAND_DISPLAY"
printf "X11 display: %s\n" "$DISPLAY"
```

This provides a useful overview of the current graphical session.

# 🗁 Switching Between Wayland and X11

### 🖆 Understand Session Availability

Not every GNOME installation provides both session types.

The available sessions depend on:

* GNOME version.
* Ubuntu release.
* Installed GNOME session packages.
* Display manager configuration.
* Graphics driver compatibility.
* Distribution-specific configuration.

Before switching, check which session packages and desktop session files are installed.

### 🖆 Inspect Available Session Files

Run:

```bash
ls /usr/share/wayland-sessions/
```

Inspect X11 sessions:

```bash
ls /usr/share/xsessions/
```

Typical entries may include:

```text
ubuntu.desktop
ubuntu-xorg.desktop
```

The actual filenames vary between distributions and releases.

### 🖆 Switch Session from the Login Screen

If both sessions are available:

1. Log out of the current desktop.
2. Select your user account on the login screen.
3. Locate the session selector, commonly represented by a gear icon.
4. Select the desired session.
5. Enter your password to log in.

Possible session names include:

* Ubuntu
* Ubuntu on Xorg
* GNOME
* GNOME on Xorg

The exact labels depend on the installed sessions and display manager.

### 🖆 Verify the New Session

After logging in, run:

```bash
echo "$XDG_SESSION_TYPE"
```

Confirm that the expected session is active.

### 🖆 Understand Session Persistence

The login screen may remember the last selected session.

If the expected session is not selected automatically, inspect the session selector again.

Do not assume that changing a configuration file or installing a package automatically changes the current graphical session. A new login is normally required.

# 🗁 Troubleshooting Wayland Problems

### 🖆 Problem: Black Screen After Login

A black screen may occur when the compositor, graphics driver, display manager, or session startup process fails.

Start with basic session inspection.

Check available virtual terminals:

```text
Ctrl + Alt + F3
```

Log in through the text console.

Inspect failed system services:

```bash
systemctl --failed
```

Inspect the current boot's errors:

```bash
journalctl -b -p err
```

Inspect GNOME Shell messages:

```bash
journalctl -b | grep -iE 'gnome-shell|mutter|wayland'
```

Inspect graphics-related kernel messages:

```bash
journalctl -b -k | grep -iE 'drm|gpu|amdgpu|i915|nvidia'
```

Potential causes include:

* Incompatible graphics drivers.
* GPU initialization failures.
* Mutter crashes.
* Unsupported display modes.
* Broken GNOME extensions.
* Incorrect session configuration.
* Problems with external monitors.

If the login screen offers X11, try an X11 session to determine whether the issue is specific to the Wayland session.

### 🖆 Problem: Login Loop

A login loop occurs when authentication succeeds but the graphical session immediately exits or returns to the login screen.

Inspect the user session:

```bash
journalctl --user -b -p err
```

Inspect GNOME Shell messages:

```bash
journalctl -b | grep -iE 'gnome-shell|mutter|session'
```

Check available disk space:

```bash
df -h
```

Check the user's home directory:

```bash
ls -ld "$HOME"
```

Inspect ownership of the home directory:

```bash
stat "$HOME"
```

Possible causes include:

* Insufficient disk space.
* Incorrect ownership or permissions.
* Broken user configuration.
* Failed desktop extensions.
* Graphics driver problems.
* Incompatible session components.

Do not delete the entire home directory or GNOME configuration as an initial troubleshooting step.

### 🖆 Problem: Screen Sharing Does Not Work

Wayland uses controlled screen-capture mechanisms.

Applications commonly access screen-sharing functionality through the XDG Desktop Portal and a compatible portal backend.

Inspect installed portal packages:

```bash
dpkg -l | grep -E 'xdg-desktop-portal|gnome-remote-desktop'
```

Inspect user services:

```bash
systemctl --user status xdg-desktop-portal.service
```

Inspect portal-related logs:

```bash
journalctl --user -b | grep -i portal
```

Check whether the relevant portal backend is installed.

On GNOME, the GNOME portal backend is commonly provided by:

```text
xdg-desktop-portal-gnome
```

On Ubuntu, package availability can be checked with:

```bash
apt policy xdg-desktop-portal xdg-desktop-portal-gnome
```

If a required package is missing, install the appropriate package for the current Ubuntu release.

Restarting the affected application or starting a new desktop session may be necessary after repairing portal components.

### 🖆 Problem: Screen Recording Fails

Screen recording applications may need access to the desktop through a portal.

Check whether the recording application supports Wayland.

Inspect portal packages:

```bash
dpkg -l | grep xdg-desktop-portal
```

Inspect relevant messages:

```bash
journalctl --user -b | grep -iE 'portal|screencast|pipewire'
```

Check PipeWire services:

```bash
systemctl --user status pipewire.service
```

Check the session manager if installed:

```bash
systemctl --user status wireplumber.service
```

The exact audio and video service arrangement depends on the Ubuntu release.

Possible causes include:

* Missing portal backend.
* PipeWire service failure.
* Unsupported recording application.
* Missing screen-capture permission.
* Outdated application integration.

Test with another Wayland-compatible recording application to isolate whether the issue is application-specific.

### 🖆 Problem: Remote Desktop Does Not Work

Remote desktop on Wayland generally requires compositor-supported remote desktop functionality.

GNOME provides remote desktop integration through GNOME Remote Desktop.

Inspect the package:

```bash
dpkg -l | grep gnome-remote-desktop
```

Inspect the user service:

```bash
systemctl --user status gnome-remote-desktop.service
```

Inspect its logs:

```bash
journalctl --user -b | grep -i gnome-remote-desktop
```

Check GNOME Settings for available Remote Desktop options.

Possible causes include:

* Remote desktop service not running.
* Remote access not enabled.
* Firewall restrictions.
* Unsupported remote desktop client.
* Session not configured for remote access.
* Authentication or certificate problems.

### 🖆 Problem: Mouse or Keyboard Input Is Unresponsive

Input problems may originate from the kernel, device drivers, compositor, or input configuration.

Inspect input devices:

```bash
libinput list-devices
```

If the command is unavailable, check whether `libinput-tools` is installed.

Inspect kernel input messages:

```bash
journalctl -b -k | grep -iE 'input|hid|keyboard|mouse'
```

Inspect available devices:

```bash
ls /dev/input/
```

Check whether the issue affects:

* All applications.
* Only one application.
* The entire desktop.
* External input devices.
* A particular keyboard layout or shortcut.

If only one application is affected, investigate its input handling before changing system-wide configuration.

### 🖆 Problem: Fractional Scaling Looks Blurry

Fractional scaling allows interface elements to use scaling values such as 125%, 150%, and 175%.

However, visual quality depends on:

* GNOME and Mutter versions.
* Graphics hardware.
* Application toolkit.
* Native Wayland or XWayland rendering.
* Application-specific scaling behavior.

Inspect the current scaling factor:

```bash
gsettings get org.gnome.desktop.interface text-scaling-factor
```

Inspect Mutter's experimental features:

```bash
gsettings get org.gnome.mutter experimental-features
```

On some GNOME releases, fractional scaling behavior is controlled through Mutter features. Availability and configuration have changed over time.

Do not blindly copy experimental feature settings from a different GNOME release.

If one application looks blurry while others are sharp, check whether that application is running through XWayland.

### 🖆 Problem: X11 Applications Behave Incorrectly on Wayland

Wayland supports many legacy X11 applications through XWayland.

XWayland provides an X server implementation that runs as a compatibility layer inside a Wayland session.

Inspect whether XWayland is running:

```bash
pgrep -a Xwayland
```

Check an application's environment:

```bash
echo "$DISPLAY"
echo "$WAYLAND_DISPLAY"
```

An application using XWayland may have access to `DISPLAY`, while a native Wayland application uses the Wayland display socket.

Some legacy applications may have limitations involving:

* Global keyboard shortcuts.
* Screen capture.
* Window positioning.
* Clipboard integration.
* Input simulation.
* Window decorations.

Check whether the application provides native Wayland support.

# 🗁 Troubleshooting X11 Problems

### 🖆 Problem: X11 Session Is Missing

If an X11 session does not appear in the login screen, check installed session files:

```bash
ls /usr/share/xsessions/
```

Inspect installed GNOME session packages:

```bash
dpkg -l | grep -E 'gnome-session|ubuntu-session'
```

Check package availability:

```bash
apt policy gnome-session gnome-session-xsession
```

Package names and availability vary by Ubuntu release.

Do not assume that installing an older X11 session package is supported by every current GNOME release.

### 🖆 Problem: X11 Session Starts with a Black Screen

Inspect Xorg and GNOME logs:

```bash
journalctl -b | grep -iE 'xorg|xserver|gnome-shell|mutter'
```

Inspect graphics kernel messages:

```bash
journalctl -b -k | grep -iE 'drm|gpu|nvidia|amdgpu|i915'
```

Inspect the X11 display:

```bash
echo "$DISPLAY"
```

Check the session:

```bash
echo "$XDG_SESSION_TYPE"
```

Possible causes include:

* Xorg configuration problems.
* Graphics driver failures.
* Incorrect display modes.
* Unsupported GPU configuration.
* Broken GNOME Shell extensions.
* Session package incompatibility.

### 🖆 Problem: X11 Applications Cannot Connect to the Display

An error may look like:

```text
Error: Can't open display
```

Check the display variable:

```bash
echo "$DISPLAY"
```

Check the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Check whether the X server is available:

```bash
xdpyinfo
```

If `xdpyinfo` is missing, install the package:

```bash
sudo apt install x11-utils
```

A process launched from SSH, a root shell, or another user account may not have permission to access the graphical display.

Avoid solving display-access problems by granting broad access to the X server.

Use the appropriate user session and authentication mechanism.

### 🖆 Problem: X11 Applications Have Rendering Problems

Inspect graphics-related messages:

```bash
journalctl -b | grep -iE 'xorg|glx|mesa|gpu'
```

Inspect OpenGL information:

```bash
glxinfo -B
```

If `glxinfo` is unavailable:

```bash
sudo apt install mesa-utils
```

Check:

* Graphics driver installation.
* Mesa compatibility.
* OpenGL renderer.
* Hardware acceleration.
* Application-specific rendering configuration.

If only one application is affected, compare its behavior with another application using the same graphics stack.

### 🖆 Problem: Screen Tearing

Screen tearing occurs when different portions of a displayed frame appear to come from different refresh cycles.

Potential causes include:

* Graphics driver configuration.
* Compositor behavior.
* Vertical synchronization settings.
* Multi-monitor refresh-rate differences.
* Application-specific rendering.

Inspect the graphics driver:

```bash
lspci -k | grep -A 3 -E 'VGA|3D|Display'
```

Inspect the current display mode:

```bash
xrandr
```

Check compositor and driver configuration before changing synchronization settings.

Do not apply generic Xorg configuration snippets without verifying that they are compatible with the installed driver.

### 🖆 Problem: X11 Input or Shortcut Conflicts

Inspect keyboard information:

```bash
setxkbmap -query
```

Inspect available input devices:

```bash
xinput list
```

Inspect desktop shortcut configuration through GNOME Settings or GSettings.

A shortcut may be intercepted by:

* GNOME Shell.
* A window manager.
* An application.
* A keyboard utility.
* A custom X11 configuration.

Identify which component owns the shortcut before modifying it.

# 🗁 Troubleshooting Graphics Drivers

### 🖆 Identify the Graphics Hardware

Run:

```bash
lspci -nnk | grep -A 3 -E 'VGA|3D|Display'
```

This displays graphics devices and associated kernel drivers.

### 🖆 Identify the Active Kernel Driver

Run:

```bash
sudo lshw -C display
```

Inspect loaded graphics modules:

```bash
lsmod | grep -E 'nvidia|amdgpu|i915'
```

Common drivers include:

| Hardware | Common Linux driver |
|---|---|
| Intel integrated graphics | `i915` or newer Intel graphics drivers |
| AMD graphics | `amdgpu` |
| NVIDIA proprietary driver | `nvidia` |
| NVIDIA open-source driver | `nouveau` |

The appropriate driver depends on the GPU generation and Ubuntu release.

### 🖆 Inspect NVIDIA Driver Information

If the proprietary NVIDIA driver is installed:

```bash
nvidia-smi
```

Inspect available driver recommendations:

```bash
ubuntu-drivers devices
```

Check installed NVIDIA packages:

```bash
dpkg -l | grep -i nvidia
```

Use Ubuntu's supported driver-management approach rather than manually replacing driver files.

### 🖆 Inspect AMD Graphics Information

Check the active driver:

```bash
lspci -k | grep -A 3 -i amd
```

Inspect kernel messages:

```bash
journalctl -b -k | grep -i amdgpu
```

Check the renderer:

```bash
glxinfo -B
```

AMD graphics generally use the kernel's `amdgpu` driver together with Mesa userspace components.

### 🖆 Inspect Intel Graphics Information

Check the active driver:

```bash
lspci -k | grep -A 3 -i intel
```

Inspect kernel messages:

```bash
journalctl -b -k | grep -iE 'i915|xe'
```

The driver used depends on the Intel GPU generation and kernel version.

### 🖆 Check for Graphics Driver Errors

Run:

```bash
journalctl -b -k -p err
```

Search for common GPU errors:

```bash
journalctl -b -k | grep -iE 'gpu hang|drm error|firmware|failed to load'
```

A driver error may affect both Wayland and X11. Switching display protocols does not automatically fix a broken kernel driver.

# 🗁 Understanding XWayland

### 🖆 What Is XWayland?

XWayland is an X server implementation that allows traditional X11 applications to run within a Wayland session.

It provides compatibility without requiring the entire desktop session to use X11.

Architecture:

```mermaid
flowchart TD
    A[Native Wayland Application] --> B[Wayland Protocol]
    C[X11 Application] --> D[XWayland]
    D --> B
    B --> E[GNOME Mutter]
    E --> F[Display Hardware]
```

### 🖆 Identify XWayland Processes

Run:

```bash
pgrep -a Xwayland
```

A running XWayland process indicates that X11 compatibility support is active.

### 🖆 Check Whether an Application Uses Wayland or XWayland

Inspect the application's environment where possible:

```bash
echo "$WAYLAND_DISPLAY"
echo "$DISPLAY"
```

For a more detailed inspection, identify the process:

```bash
pgrep -a APPLICATION_NAME
```

Replace `APPLICATION_NAME` with the process name.

Some applications expose their display backend in diagnostic output or application-specific settings.

### 🖆 Force an Application to Use Wayland

Some GTK applications support:

```bash
GDK_BACKEND=wayland APPLICATION_NAME
```

Some Qt applications support:

```bash
QT_QPA_PLATFORM=wayland APPLICATION_NAME
```

The application must have compatible Wayland support.

These environment variables are application-toolkit-specific and are not universal commands for switching the entire desktop session.

### 🖆 Force an Application to Use X11

For GTK applications:

```bash
GDK_BACKEND=x11 APPLICATION_NAME
```

For Qt applications:

```bash
QT_QPA_PLATFORM=xcb APPLICATION_NAME
```

This can help isolate application-specific compatibility problems.

A forced backend may introduce other limitations, so use it as a diagnostic or targeted workaround rather than a universal configuration.

# 🗁 Troubleshooting Multi-Monitor Problems

### 🖆 Inspect Connected Displays

For X11 sessions, run:

```bash
xrandr --query
```

This displays connected outputs, resolutions, and refresh rates.

For Wayland sessions, `xrandr` generally reports the XWayland view and does not provide authoritative control over the physical displays.

Use GNOME Settings for Wayland display configuration.

### 🖆 Check Monitor Configuration

Inspect GNOME display configuration:

```bash
gsettings get org.gnome.desktop.interface scaling-factor
```

The availability and usefulness of individual scaling keys depend on the GNOME version.

Open:

```text
Settings → Displays
```

Review:

* Monitor arrangement.
* Resolution.
* Refresh rate.
* Scaling.
* Primary display.
* Orientation.

### 🖆 Problem: External Monitor Is Not Detected

Inspect connector information:

```bash
ls /sys/class/drm/
```

Check connection status for available connectors:

```bash
for connector in /sys/class/drm/card*-*/status; do
    printf "%s: " "$connector"
    cat "$connector"
done
```

Inspect kernel display messages:

```bash
journalctl -b -k | grep -iE 'drm|hdmi|displayport'
```

Possible causes include:

* Loose or faulty cable.
* Unsupported adapter.
* GPU driver problem.
* Docking station compatibility.
* Monitor firmware issue.
* Unsupported resolution or refresh rate.

Test another cable or connector when possible.

### 🖆 Problem: Monitor Configuration Resets

GNOME stores monitor configuration in its user configuration database.

Inspect the configuration:

```bash
dconf read /org/gnome/mutter/monitors-config
```

The value may be complex and should not be edited manually without understanding its structure.

Try configuring monitors through GNOME Settings and check whether the changes persist after logging out.

If configuration repeatedly resets, inspect GNOME Shell and Mutter logs.

# 🗁 Inspecting Display and Session Logs

### 🖆 Inspect GNOME Shell Logs

Run:

```bash
journalctl -b | grep -i gnome-shell
```

### 🖆 Inspect Mutter Logs

Run:

```bash
journalctl -b | grep -i mutter
```

### 🖆 Inspect Wayland and X11 Messages

Run:

```bash
journalctl -b | grep -iE 'wayland|xwayland|xorg|xserver'
```

### 🖆 Inspect Kernel Graphics Messages

Run:

```bash
journalctl -b -k | grep -iE 'drm|gpu|graphics|amdgpu|i915|nvidia'
```

### 🖆 Inspect User Session Errors

Run:

```bash
journalctl --user -b -p err
```

### 🖆 Inspect Failed Services

Run:

```bash
systemctl --user --failed
```

Also inspect system-level failed services:

```bash
systemctl --failed
```

### 🖆 Save Diagnostic Information

Create a diagnostic directory:

```bash
mkdir -p ~/display-diagnostics
```

Save session information:

```bash
{
    echo "Desktop: $XDG_CURRENT_DESKTOP"
    echo "Session: $XDG_SESSION_TYPE"
    echo "Wayland display: $WAYLAND_DISPLAY"
    echo "X11 display: $DISPLAY"
} > ~/display-diagnostics/session.txt
```

Save graphics information:

```bash
lspci -nnk | grep -A 3 -E 'VGA|3D|Display' \
    > ~/display-diagnostics/graphics.txt
```

Save relevant boot logs:

```bash
journalctl -b | grep -iE 'gnome-shell|mutter|wayland|xwayland|xorg|drm|gpu' \
    > ~/display-diagnostics/display.log
```

These files can help compare a working session with a failing session.

# 🗁 Practical Troubleshooting Workflow

### 🖆 Step 1: Identify the Current Session

Run:

```bash
echo "$XDG_SESSION_TYPE"
```

Record whether the session uses Wayland or X11.

### 🖆 Step 2: Identify the Graphics Hardware

Run:

```bash
lspci -nnk | grep -A 3 -E 'VGA|3D|Display'
```

Record the GPU model and active kernel driver.

### 🖆 Step 3: Reproduce the Problem

Determine:

* Does the problem occur immediately after login?
* Does it affect one application or the entire desktop?
* Does it happen with external monitors?
* Does it occur after waking from suspend?
* Does it happen only in Wayland?
* Does it happen only in X11?

### 🖆 Step 4: Inspect Relevant Logs

Run:

```bash
journalctl -b -p err
```

Then inspect GNOME and graphics messages:

```bash
journalctl -b | grep -iE 'gnome-shell|mutter|drm|gpu|wayland|xorg'
```

### 🖆 Step 5: Test the Alternative Session

If both sessions are installed, log out and try the other session.

Repeat the same operation that previously failed.

Compare the results.

### 🖆 Step 6: Isolate Application Compatibility

Test whether the issue affects:

* Native Wayland applications.
* XWayland applications.
* GTK applications.
* Qt applications.
* Browser-based applications.

If only one application is affected, investigate its display backend and toolkit.

### 🖆 Step 7: Check Graphics Driver Compatibility

Inspect:

```bash
ubuntu-drivers devices
```

Check the kernel driver:

```bash
lspci -k
```

Review Ubuntu's supported graphics driver configuration.

### 🖆 Step 8: Apply a Targeted Fix

Examples include:

* Updating a supported graphics driver.
* Repairing a missing portal backend.
* Updating an incompatible application.
* Disabling a problematic extension.
* Correcting a monitor configuration.
* Selecting a compatible session.

Avoid making several unrelated changes simultaneously.

### 🖆 Step 9: Verify the Result

Repeat the original test.

Confirm that:

* The session starts correctly.
* Applications render properly.
* Screen capture works when required.
* External monitors behave correctly.
* Settings persist after a new login.
* No new graphics errors appear.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify the Display Session

Run:

```bash
echo "$XDG_SESSION_TYPE"
```

Then run:

```bash
loginctl show-session "$XDG_SESSION_ID" -p Type -p Desktop
```

Record the results.

### 🖆 Exercise: Inspect Graphics Hardware

Run:

```bash
lspci -nnk | grep -A 3 -E 'VGA|3D|Display'
```

Identify:

* GPU manufacturer.
* GPU model.
* Kernel driver.
* Whether the driver is in use.

### 🖆 Exercise: Compare Wayland and X11

If both sessions are available:

1. Log in using Wayland.
2. Record the session type.
3. Test normal application rendering.
4. Test screen sharing.
5. Test external monitors.
6. Log out.
7. Select X11.
8. Repeat the same tests.
9. Compare the results.

### 🖆 Exercise: Inspect XWayland

Run:

```bash
pgrep -a Xwayland
```

Determine whether XWayland is active in the current session.

Open an older X11 application and observe whether it behaves differently from a native Wayland application.

### 🖆 Exercise: Investigate a Screen-Sharing Problem

Inspect portal packages:

```bash
dpkg -l | grep xdg-desktop-portal
```

Inspect portal logs:

```bash
journalctl --user -b | grep -i portal
```

Check whether the screen-sharing application supports Wayland.

Document the likely cause and the corrective action.

### 🖆 Exercise: Inspect Multi-Monitor Configuration

Open:

```text
Settings → Displays
```

Record:

* Number of connected monitors.
* Resolution of each monitor.
* Refresh rate.
* Scaling factor.
* Primary monitor.

If using X11, compare the information with:

```bash
xrandr --query
```

### 🖆 Exercise: Collect Display Diagnostics

Create a directory:

```bash
mkdir -p ~/display-diagnostics
```

Collect:

```bash
{
    echo "Session: $XDG_SESSION_TYPE"
    echo "Desktop: $XDG_CURRENT_DESKTOP"
    lspci -nnk | grep -A 3 -E 'VGA|3D|Display'
    journalctl -b -p err
} > ~/display-diagnostics/report.txt
```

Review the report and identify any relevant errors.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is Wayland?
2. What is X11?
3. What is the role of a Wayland compositor?
4. What role does Mutter play in GNOME?
5. Which environment variable identifies the current session type?
6. Why is `DISPLAY` not sufficient to identify an X11 session?
7. What is XWayland?
8. Why do some X11 applications run through XWayland?
9. Why can screen sharing behave differently under Wayland?
10. What is the purpose of XDG Desktop Portal?
11. Which GNOME component provides remote desktop integration?
12. How can you inspect graphics hardware?
13. How can you identify the active kernel graphics driver?
14. Why can switching from Wayland to X11 help diagnose a problem?
15. Why does switching display protocols not necessarily fix a graphics driver failure?
16. Why might fractional scaling appear blurry in some applications?
17. How can you inspect GNOME Shell errors?
18. Why does `xrandr` provide limited information about physical displays in a Wayland session?
19. What is the difference between native Wayland and XWayland applications?
20. What information should be collected before reporting a display problem?

### 🖆 Answers

1. Wayland is a display protocol used for communication between graphical applications and a compositor.
2. X11 is a mature window system with a client-server architecture.
3. The compositor manages application surfaces, input, window composition, and display output.
4. Mutter acts as the Wayland compositor and X11 window manager in GNOME.
5. `XDG_SESSION_TYPE`.
6. Wayland sessions running XWayland may also have a `DISPLAY` variable.
7. XWayland is an X server implementation that provides X11 application compatibility inside Wayland sessions.
8. It allows legacy applications to run without requiring the entire desktop to use X11.
9. Wayland uses controlled screen-capture mechanisms and portal integration.
10. XDG Desktop Portal provides controlled interfaces for desktop features such as screen capture and file selection.
11. GNOME Remote Desktop.
12. `lspci -nnk`.
13. Inspect the `Kernel driver in use` field in `lspci -k` output.
14. It helps determine whether the issue is specific to one display protocol or session implementation.
15. Both sessions may use the same underlying kernel driver and graphics hardware.
16. Scaling behavior depends on the compositor, application toolkit, and rendering backend.
17. `journalctl -b | grep -i gnome-shell`.
18. Wayland's compositor controls physical display configuration, while `xrandr` generally sees the XWayland compatibility layer.
19. Native Wayland applications communicate directly through Wayland protocols; XWayland applications communicate through an X server compatibility layer.
20. Session type, GPU model, active driver, relevant logs, application details, monitor configuration, and steps to reproduce the problem.

# 🗁 Key Takeaways

* Wayland and X11 are different display technologies with different architectures.
* GNOME uses Mutter as its compositor and window manager.
* `XDG_SESSION_TYPE` is a reliable way to identify the current graphical session.
* XWayland provides compatibility for traditional X11 applications inside Wayland sessions.
* Wayland uses controlled portal mechanisms for screen sharing and capture.
* Graphics driver failures can affect both Wayland and X11.
* Fractional scaling and multi-monitor behavior depend on compositor and application support.
* `xrandr` is primarily useful for X11 display configuration.
* GNOME Remote Desktop provides remote desktop integration.
* Session comparison is an effective diagnostic technique.
* Inspect GNOME Shell, Mutter, kernel, and user-session logs before applying broad changes.
* Prefer targeted troubleshooting over replacing the entire graphical stack.

# 🗁 Further Reading

* [Wayland Documentation](https://wayland.freedesktop.org/)
* [X.Org Foundation](https://www.x.org/)
* [GNOME Mutter](https://gitlab.gnome.org/GNOME/mutter)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [XDG Desktop Portal](https://flatpak.github.io/xdg-desktop-portal/)
* [XWayland Documentation](https://wayland.freedesktop.org/xserver.html)
* [Ubuntu Documentation](https://help.ubuntu.com/)
* [Arch Linux Wiki: Wayland](https://wiki.archlinux.org/title/Wayland)
* [Arch Linux Wiki: Xorg](https://wiki.archlinux.org/title/Xorg)
