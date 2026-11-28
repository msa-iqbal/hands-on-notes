# GNOME Version and Session Information

Understanding the installed GNOME version and active desktop session is important for system administration, troubleshooting, desktop customization, and software compatibility.

GNOME consists of several interconnected components, including GNOME Shell, Mutter, GNOME Settings, GNOME applications, and supporting libraries. These components may have different version numbers.

Linux distributions can also customize GNOME and package different component versions.

This document explains how to identify GNOME versions, inspect desktop sessions, examine installed components, and collect useful diagnostic information.

# 🗁 Understanding GNOME Versions

GNOME is an open-source desktop environment with a regular release cycle.

A GNOME release can introduce changes to:

* GNOME Shell.
* Mutter window manager and compositor.
* GNOME Settings.
* Desktop applications.
* System libraries.
* User interface behavior.
* Wayland and X11 support.
* Extensions and developer APIs.

### 🖆 GNOME Version Numbering

GNOME uses a version-numbering scheme with major, minor, and micro components.

For example:

```text
GNOME 46.2
```

| Component | Value | Meaning |
|---|---|---|
| Major | 46 | GNOME release series |
| Minor | 2 | Point release within the series |
| Micro | Not shown | Additional maintenance revision where applicable |

GNOME release numbers are not necessarily the same as Ubuntu release numbers.

For example, an Ubuntu release may ship a GNOME version that differs from the newest upstream release.

### 🖆 GNOME Release Components

A GNOME desktop installation contains multiple versioned components.

| Component | Responsibility |
|---|---|
| GNOME Shell | Desktop interface and interaction |
| Mutter | Window management and display composition |
| GNOME Settings | System configuration interface |
| GNOME Control Center | Graphical settings application |
| GLib | Core application and system libraries |
| GTK | Graphical application toolkit |
| GDM | GNOME Display Manager |
| GNOME Session | Desktop session management |

These components are developed and released independently, so their version numbers do not always match.

# 🗁 Checking the GNOME Version

There are several ways to identify the installed GNOME version.

### 🖆 Using GNOME Shell

Run:

```bash
gnome-shell --version
```

Example output:

```text
GNOME Shell 46.0
```

This reports the installed GNOME Shell version.

It is one of the most useful commands when checking GNOME Shell extension compatibility.

### 🖆 Using GNOME Settings

The graphical settings application can display operating-system and desktop information.

Typical steps:

1. Open Settings.
2. Navigate to System or About, depending on the distribution and GNOME version.
3. Inspect the operating-system information.
4. Check the displayed software and desktop details.

The About page may show the distribution version rather than the exact GNOME Shell version.

### 🖆 Using the Command Line

Check the current desktop environment:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Check the desktop session:

```bash
echo "$DESKTOP_SESSION"
```

Check the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

These variables provide useful desktop-session information, but they do not independently identify the exact GNOME release.

### 🖆 Using Package Management

On Ubuntu and Debian-based distributions, installed package versions can provide additional information.

Check GNOME Shell:

```bash
apt policy gnome-shell
```

Check Mutter:

```bash
apt policy mutter
```

Check GNOME Control Center:

```bash
apt policy gnome-control-center
```

Check installed GNOME packages:

```bash
dpkg -l | grep -i gnome
```

Package versions may contain distribution-specific revisions in addition to upstream version information.

# 🗁 Checking the Linux Distribution

GNOME runs on multiple Linux distributions.

Knowing the distribution and release is important because package versions, desktop configuration, and default GNOME behavior can differ.

### 🖆 Using /etc/os-release

The standard way to inspect Linux distribution information is:

```bash
cat /etc/os-release
```

Example output:

```text
PRETTY_NAME="Ubuntu 24.04.3 LTS"
NAME="Ubuntu"
VERSION_ID="24.04"
VERSION="24.04.3 LTS"
ID=ubuntu
ID_LIKE=debian
```

The actual output depends on the installed distribution and release.

### 🖆 Using hostnamectl

Run:

```bash
hostnamectl
```

This command can display:

* Operating system.
* Kernel version.
* System architecture.
* Hostname.
* Machine information.
* Hardware virtualization information.

### 🖆 Using lsb_release

On distributions with the appropriate utility installed:

```bash
lsb_release -a
```

This provides distribution identification and release information.

# 🗁 Understanding GNOME Sessions

A desktop session is the collection of processes and services that provide the graphical user environment after login.

A GNOME session typically includes:

* GNOME Shell.
* Mutter.
* GNOME Session.
* Display and input integration.
* Desktop services.
* User applications.
* Background processes.

### 🖆 GNOME Session Architecture

```mermaid
flowchart TD
    A["User Login"] --> B["Display Manager"]
    B --> C["GNOME Session"]
    C --> D["GNOME Shell"]
    C --> E["Mutter"]
    C --> F["Desktop Services"]
    D --> G["Desktop Interface"]
    E --> H["Window Management"]
    E --> I["Compositing"]
    F --> J["Notifications and Settings"]
    G --> K["User Applications"]
    H --> K
```

The exact process arrangement depends on the GNOME release and system configuration.

# 🗁 Wayland and X11 Sessions

GNOME can run using different display-system architectures.

The two important session types are:

* Wayland.
* X11, also known as Xorg.

The available session types depend on the GNOME version, distribution, graphics hardware, and configuration.

### 🖆 Wayland Session

Wayland is a modern display protocol architecture.

In a GNOME Wayland session, Mutter acts as the compositor and manages the display environment.

Important characteristics include:

* Modern display architecture.
* Integrated window management and compositing.
* Per-monitor display scaling support.
* Application isolation through Wayland protocols.
* Native support for modern desktop interaction.

Check whether the current session uses Wayland:

```bash
echo "$XDG_SESSION_TYPE"
```

Expected output:

```text
wayland
```

### 🖆 X11 Session

X11 is an older window-system architecture.

GNOME can run through an Xorg-based session where the X server provides display services.

Important characteristics include:

* Established compatibility with traditional Linux graphical applications.
* Support for older X11-based desktop workflows.
* Different window-management and display-server architecture.
* Legacy tools and automation that may depend on X11 interfaces.

Check whether the current session uses X11:

```bash
echo "$XDG_SESSION_TYPE"
```

Expected output:

```text
x11
```

### 🖆 Wayland vs X11

| Feature | Wayland | X11 |
|---|---|---|
| Architecture | Modern display protocol | Traditional window-system architecture |
| GNOME compositor | Mutter | Mutter with Xorg |
| Display management | Compositor-managed | X server and window manager |
| Application isolation | More restrictive by design | More permissive traditional model |
| Legacy compatibility | Depends on XWayland and application support | Broad X11 compatibility |
| Session identifier | `wayland` | `x11` |

### 🖆 XWayland

XWayland provides compatibility for X11 applications running inside a Wayland session.

It allows many traditional X11 applications to work without requiring a complete X11 desktop session.

The general architecture is:

```mermaid
flowchart TD
    A["Wayland Session"] --> B["Mutter Compositor"]
    B --> C["Native Wayland Applications"]
    B --> D["XWayland"]
    D --> E["X11 Applications"]
    C --> F["Desktop Display"]
    E --> F
```

Check whether XWayland is running:

```bash
pgrep -a Xwayland
```

A running XWayland process indicates that X11 compatibility services are active, although its absence does not necessarily mean that no X11 application can be used.

# 🗁 Identifying the Active Display Manager

A display manager provides the graphical login interface and starts desktop sessions.

GNOME commonly uses GDM, the GNOME Display Manager.

### 🖆 Check the Display Manager Service

Run:

```bash
systemctl status display-manager
```

This displays the status of the active display-manager service.

### 🖆 Check the Display Manager Configuration

Inspect the configured display manager:

```bash
cat /etc/X11/default-display-manager
```

On Ubuntu systems using GDM, the output commonly points to:

```text
/usr/sbin/gdm3
```

### 🖆 Check GDM

Run:

```bash
systemctl status gdm3
```

This command applies to systems where GDM is installed under the `gdm3` service name.

Other distributions may use a different service name.

# 🗁 Inspecting the Current Desktop Session

Linux provides environment variables and system utilities that expose information about the active graphical session.

### 🖆 Important Environment Variables

| Variable | Purpose |
|---|---|
| `XDG_CURRENT_DESKTOP` | Identifies the current desktop environment |
| `XDG_SESSION_TYPE` | Identifies the display session type |
| `XDG_SESSION_DESKTOP` | Identifies the desktop session |
| `DESKTOP_SESSION` | Desktop session identifier |
| `DISPLAY` | X11 display connection |
| `WAYLAND_DISPLAY` | Wayland display socket |
| `XDG_RUNTIME_DIR` | User runtime directory |
| `DBUS_SESSION_BUS_ADDRESS` | D-Bus session connection address |

Inspect several variables:

```bash
echo "Desktop: $XDG_CURRENT_DESKTOP"
echo "Session: $XDG_SESSION_DESKTOP"
echo "Session Type: $XDG_SESSION_TYPE"
echo "Display: $DISPLAY"
echo "Wayland Display: $WAYLAND_DISPLAY"
echo "Runtime Directory: $XDG_RUNTIME_DIR"
```

Some variables may be empty depending on the active session.

### 🖆 Using loginctl

The `loginctl` command provides information about login sessions managed by systemd-logind.

List sessions:

```bash
loginctl list-sessions
```

Inspect a session:

```bash
loginctl show-session "$XDG_SESSION_ID"
```

Display selected session properties:

```bash
loginctl show-session "$XDG_SESSION_ID" \
  -p Name \
  -p Type \
  -p Class \
  -p Desktop \
  -p State \
  -p Remote
```

These properties can help identify the active graphical session.

# 🗁 Inspecting GNOME Components

GNOME is a collection of projects rather than one single executable.

Inspecting individual components helps diagnose compatibility problems and understand the installed desktop stack.

### 🖆 GNOME Shell

```bash
gnome-shell --version
```

GNOME Shell manages the desktop interface, overview, application launcher, and user interaction.

### 🖆 Mutter

Mutter is GNOME's window manager and compositor.

Inspect its installed package:

```bash
apt policy mutter
```

On systems where the executable is available:

```bash
mutter --version
```

The exact executable options can vary by release.

### 🖆 GTK

GTK is a graphical user-interface toolkit used by many GNOME applications.

Check GTK 4:

```bash
pkg-config --modversion gtk4
```

Check GTK 3:

```bash
pkg-config --modversion gtk+-3.0
```

These commands require the relevant development metadata packages to be installed.

### 🖆 GLib

GLib provides core programming infrastructure used by GNOME applications and libraries.

Check its version:

```bash
pkg-config --modversion glib-2.0
```

### 🖆 GNOME Control Center

Inspect its installed package:

```bash
apt policy gnome-control-center
```

Check whether its executable is available:

```bash
gnome-control-center --version
```

The exact version option depends on the installed release.

### 🖆 GNOME Session

Inspect installed GNOME Session packages:

```bash
dpkg -l | grep gnome-session
```

The session manager is responsible for coordinating components of the desktop session.

# 🗁 Collecting GNOME Diagnostic Information

When reporting a desktop problem, collecting system information makes troubleshooting more efficient.

### 🖆 Basic System Information

Run:

```bash
hostnamectl
```

### 🖆 Distribution Information

```bash
cat /etc/os-release
```

### 🖆 Kernel Information

```bash
uname -a
```

### 🖆 GNOME Shell Version

```bash
gnome-shell --version
```

### 🖆 Session Information

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
echo "$XDG_SESSION_DESKTOP"
```

### 🖆 Graphics Information

Inspect the detected graphics hardware:

```bash
lspci | grep -Ei 'vga|3d|display'
```

Inspect the loaded graphics drivers:

```bash
lspci -k | grep -EA3 'VGA|3D|Display'
```

These commands help identify the graphics device and its kernel driver.

### 🖆 GNOME Shell Logs

Inspect GNOME Shell logs from the current boot:

```bash
journalctl -b /usr/bin/gnome-shell
```

Display recent messages:

```bash
journalctl -b /usr/bin/gnome-shell -n 100
```

Follow new log messages:

```bash
journalctl -f /usr/bin/gnome-shell
```

These logs can reveal extension errors, compositor problems, and other desktop-related issues.

# 🗁 GNOME Version Compatibility

GNOME extensions and applications can depend on specific GNOME APIs and component versions.

A compatibility problem can occur when an extension or application expects a different version of GNOME Shell or its libraries.

### 🖆 Extension Compatibility

Inspect the GNOME Shell version:

```bash
gnome-shell --version
```

List installed extensions:

```bash
gnome-extensions list
```

Inspect an extension:

```bash
gnome-extensions info extension-name@example.com
```

The extension's supported Shell versions can usually be found in its metadata and distribution information.

### 🖆 Application Compatibility

GNOME applications may use different versions of GTK and other libraries.

Inspect installed GTK versions:

```bash
pkg-config --modversion gtk4
pkg-config --modversion gtk+-3.0
```

An application using GTK 3 does not necessarily require an older GNOME desktop. GTK versions can coexist on the same system.

### 🖆 Distribution-Specific Modifications

Linux distributions can customize GNOME through:

* Additional Shell extensions.
* Modified default settings.
* Custom themes.
* Distribution-specific applications.
* Patched packages.
* Different release schedules.

As a result, two distributions using the same upstream GNOME version may provide different desktop experiences.

# 🗁 Creating a GNOME System Information Report

The following Bash script collects useful information about a GNOME installation.

### 🖆 Create the Script

Create a file:

```bash
nano gnome-system-info.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

echo "======================================"
echo "GNOME SYSTEM INFORMATION"
echo "======================================"

echo
echo "DISTRIBUTION"
cat /etc/os-release | grep -E '^(PRETTY_NAME|VERSION_ID)='

echo
echo "KERNEL"
uname -r

echo
echo "ARCHITECTURE"
uname -m

echo
echo "GNOME SHELL"
if command -v gnome-shell >/dev/null 2>&1; then
    gnome-shell --version
else
    echo "GNOME Shell command not found"
fi

echo
echo "DESKTOP SESSION"
echo "Desktop: ${XDG_CURRENT_DESKTOP:-Unknown}"
echo "Session: ${XDG_SESSION_DESKTOP:-Unknown}"
echo "Type: ${XDG_SESSION_TYPE:-Unknown}"

echo
echo "DISPLAY MANAGER"
systemctl show display-manager \
    -p Id \
    -p ActiveState \
    --no-pager 2>/dev/null || true

echo
echo "GRAPHICS HARDWARE"
if command -v lspci >/dev/null 2>&1; then
    lspci | grep -Ei 'vga|3d|display' || true
else
    echo "lspci is not installed"
fi

echo
echo "ENABLED GNOME EXTENSIONS"
if command -v gnome-extensions >/dev/null 2>&1; then
    gnome-extensions list --enabled
else
    echo "GNOME Extensions command not found"
fi

echo
echo "======================================"
echo "REPORT COMPLETE"
echo "======================================"
```

### 🖆 Make the Script Executable

```bash
chmod +x gnome-system-info.sh
```

### 🖆 Run the Script

```bash
./gnome-system-info.sh
```

The script provides a basic diagnostic summary without modifying system configuration.

# 🗁 Troubleshooting GNOME Session Problems

### 🖆 GNOME Version Cannot Be Identified

Check whether GNOME Shell is installed:

```bash
command -v gnome-shell
```

Check its package information:

```bash
apt policy gnome-shell
```

If GNOME Shell is not installed, the system may be using another desktop environment.

### 🖆 Unexpected Session Type

Inspect the current session:

```bash
echo "$XDG_SESSION_TYPE"
```

Check available login sessions:

```bash
ls /usr/share/wayland-sessions/
ls /usr/share/xsessions/
```

These directories commonly contain session desktop files for Wayland and X11 sessions respectively.

Their contents depend on installed desktop packages.

### 🖆 GNOME Shell Crashes or Becomes Unresponsive

Inspect current-boot logs:

```bash
journalctl -b /usr/bin/gnome-shell -p warning
```

Check enabled extensions:

```bash
gnome-extensions list --enabled
```

If the problem started after installing an extension, disable it and test the desktop again.

### 🖆 Display Manager Does Not Start

Inspect the display-manager service:

```bash
systemctl status display-manager
```

Check relevant logs:

```bash
journalctl -b -u display-manager
```

Also inspect available disk space:

```bash
df -h
```

Insufficient disk space, graphics-driver problems, and configuration errors can prevent a graphical session from starting.

# 🗁 Best Practices

* Record the GNOME Shell version when troubleshooting desktop problems.
* Identify the Linux distribution and release before installing desktop components.
* Check whether the session uses Wayland or X11.
* Inspect individual GNOME component versions when investigating compatibility.
* Verify extension compatibility before installing or upgrading extensions.
* Collect GNOME Shell logs when diagnosing desktop instability.
* Distinguish upstream GNOME versions from distribution package versions.
* Use `loginctl` to inspect active graphical sessions.
* Keep a basic system information report for troubleshooting and documentation.
* Avoid assuming that all GNOME installations provide identical features.

# 🗁 Knowledge Check

1. What does the GNOME Shell version command display?
2. Why can GNOME component versions differ from one another?
3. Which file provides standard Linux distribution information?
4. What is the purpose of `XDG_CURRENT_DESKTOP`?
5. Which environment variable identifies the display session type?
6. What is the difference between Wayland and X11?
7. What is XWayland?
8. What is the role of GDM?
9. Which command lists active login sessions?
10. How can users inspect the installed Mutter package version?
11. Why can GNOME extensions become incompatible after an upgrade?
12. Which command displays GNOME Shell logs from the current boot?

### 🖆 Practical Exercises

**Exercise 1: Identify GNOME Version**

Run:

```bash
gnome-shell --version
```

Record the installed GNOME Shell version.

**Exercise 2: Identify the Linux Distribution**

Run:

```bash
cat /etc/os-release
```

Record the distribution name and release.

**Exercise 3: Identify the Session Type**

Run:

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
echo "$XDG_SESSION_DESKTOP"
```

Identify the desktop environment and display session type.

**Exercise 4: Inspect GNOME Components**

Run:

```bash
apt policy gnome-shell
apt policy mutter
apt policy gnome-control-center
```

Compare their installed package versions.

**Exercise 5: Inspect the Active Session**

Run:

```bash
loginctl list-sessions
```

Inspect the current session using:

```bash
loginctl show-session "$XDG_SESSION_ID"
```

**Exercise 6: Generate a System Information Report**

Create and execute the `gnome-system-info.sh` script.

Review its output and identify any missing diagnostic information.

# 🗁 Key Takeaways

* GNOME is a collection of independently versioned desktop components.
* `gnome-shell --version` identifies the installed GNOME Shell version.
* `/etc/os-release` identifies the Linux distribution and release.
* `XDG_SESSION_TYPE` identifies whether the current session uses Wayland or X11.
* Mutter manages windows and compositing in GNOME.
* XWayland provides compatibility for X11 applications in Wayland sessions.
* GDM commonly provides the GNOME graphical login interface.
* `loginctl` provides information about active login sessions.
* Package-management tools help identify installed GNOME component versions.
* GNOME Shell logs and system information reports are useful for troubleshooting.

# 🗁 Further Reading

* [GNOME Project](https://www.gnome.org/)
* [GNOME Shell Source Code](https://gitlab.gnome.org/GNOME/gnome-shell)
* [Mutter Source Code](https://gitlab.gnome.org/GNOME/mutter)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [Wayland Documentation](https://wayland.freedesktop.org/)
* [X.Org Documentation](https://www.x.org/wiki/)
* [systemd loginctl Documentation](https://www.freedesktop.org/software/systemd/man/latest/loginctl.html)
* [Ubuntu Documentation](https://documentation.ubuntu.com/)
