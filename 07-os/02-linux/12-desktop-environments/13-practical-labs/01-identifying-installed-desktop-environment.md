# Identifying the Installed Desktop Environment

Linux supports multiple desktop environments, including GNOME, KDE Plasma, Xfce, Cinnamon, MATE, LXQt, and Budgie.

A desktop environment provides the graphical interface through which users interact with the operating system. It typically includes a window manager, panel, application launcher, settings applications, file manager, desktop utilities, and other components.

Before customizing, troubleshooting, or managing a Linux desktop, it is important to identify which desktop environment is currently installed and which one is running in the active session.

This practical lab covers several methods for identifying desktop environments on Ubuntu and other Linux distributions.

### 🖆 Objectives

By completing this lab, you will be able to:

* Identify the active desktop environment.
* Determine the current desktop session type.
* Identify the display server in use.
* Inspect desktop-related environment variables.
* Identify the display manager.
* List installed desktop environments and sessions.
* Identify the running window manager or compositor.
* Distinguish between installed desktop environments and the active desktop session.
* Collect desktop information for troubleshooting.

### 🖆 Understanding Installed vs Active Desktop Environments

A Linux system can have multiple desktop environments installed simultaneously.

For example, an Ubuntu installation may contain:

* GNOME.
* KDE Plasma.
* Xfce.

However, only one desktop session is normally active for a particular graphical login session.

It is important to distinguish these concepts:

| Term | Meaning |
|---|---|
| Installed desktop environment | A desktop environment whose packages and components are installed |
| Active desktop environment | The desktop environment currently running |
| Desktop session | The graphical session selected at login |
| Display server | The technology responsible for displaying graphical applications |
| Window manager | The component responsible for window placement, movement, and decoration |
| Display manager | The login service that presents the graphical login screen |

Installing a desktop environment does not automatically make it the active desktop.

# 🗁 Lab Environment

### 🖆 Requirements

You need:

* A Linux installation with a graphical desktop.
* A terminal application.
* A user account with access to the graphical session.
* Basic familiarity with Linux commands.

Ubuntu is used in the examples, but most commands also work on other Linux distributions.

### 🖆 Open a Terminal

You can open the terminal using:

* The application grid.
* The desktop search interface.
* The keyboard shortcut `Ctrl + Alt + T` on Ubuntu.
* The application launcher.

Check that the terminal is running:

```bash
echo "Desktop environment inspection started"
```

# 🗁 Identifying the Active Desktop Environment

### 🖆 Inspect XDG_CURRENT_DESKTOP

The `XDG_CURRENT_DESKTOP` environment variable identifies the desktop environment associated with the current graphical session.

Run:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Possible results include:

```text
ubuntu:GNOME
```

```text
GNOME
```

```text
KDE
```

```text
XFCE
```

```text
X-Cinnamon
```

```text
MATE
```

The exact value depends on the desktop environment and distribution.

Ubuntu commonly reports `ubuntu:GNOME` because it uses GNOME with Ubuntu-specific desktop integration.

### 🖆 Inspect DESKTOP_SESSION

Run:

```bash
echo "$DESKTOP_SESSION"
```

Possible results include:

```text
ubuntu
```

```text
gnome
```

```text
plasma
```

```text
xfce
```

This variable provides additional information about the current session.

Its value is not guaranteed to use the same naming convention as `XDG_CURRENT_DESKTOP`.

### 🖆 Inspect Both Variables Together

Run:

```bash
printf "Desktop: %s\n" "$XDG_CURRENT_DESKTOP"
printf "Session: %s\n" "$DESKTOP_SESSION"
```

Example output:

```text
Desktop: ubuntu:GNOME
Session: ubuntu
```

This is a quick way to identify the desktop environment and session identifier.

### 🖆 Inspect All Desktop-Related Environment Variables

Run:

```bash
env | grep -E '^(XDG|DESKTOP|GNOME|KDE|MATE|XFCE|CINNAMON)'
```

This displays environment variables related to the graphical session.

Useful variables include:

| Variable | Purpose |
|---|---|
| `XDG_CURRENT_DESKTOP` | Identifies the current desktop environment |
| `DESKTOP_SESSION` | Identifies the selected session |
| `XDG_SESSION_TYPE` | Indicates Wayland or X11 |
| `XDG_SESSION_DESKTOP` | Identifies the desktop associated with the session |
| `XDG_SESSION_ID` | Identifies the current login session |
| `XDG_RUNTIME_DIR` | Runtime directory for the user session |
| `DISPLAY` | X11 display connection |
| `WAYLAND_DISPLAY` | Wayland display socket |

Not every desktop environment sets every variable.

# 🗁 Identifying the Session Type

### 🖆 Check Wayland or X11

The `XDG_SESSION_TYPE` variable identifies the graphical session type.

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

Wayland and X11 are display-system technologies, not desktop environments.

GNOME, KDE Plasma, and other desktop environments can support different session types depending on their versions and configurations.

### 🖆 Inspect the Display Environment

Run:

```bash
echo "DISPLAY=$DISPLAY"
echo "WAYLAND_DISPLAY=$WAYLAND_DISPLAY"
```

A Wayland session commonly has a `WAYLAND_DISPLAY` value such as:

```text
wayland-0
```

An X11 session commonly has a `DISPLAY` value such as:

```text
:0
```

These variables are useful supporting evidence, but `XDG_SESSION_TYPE` is generally the clearest first check.

### 🖆 Use loginctl to Inspect the Current Session

The `loginctl` command communicates with systemd-logind.

Identify the current session ID:

```bash
echo "$XDG_SESSION_ID"
```

Inspect the session:

```bash
loginctl show-session "$XDG_SESSION_ID"
```

Display selected properties:

```bash
loginctl show-session "$XDG_SESSION_ID" \
    -p Name \
    -p Type \
    -p Class \
    -p Desktop \
    -p Display \
    -p Remote
```

Example output may look like:

```text
Name=username
Type=wayland
Class=user
Desktop=ubuntu
Display=
Remote=no
```

The exact fields and values depend on the session and distribution.

### 🖆 List All Login Sessions

Run:

```bash
loginctl list-sessions
```

This lists active login sessions.

To inspect a particular session:

```bash
loginctl show-session SESSION_ID
```

Replace `SESSION_ID` with an actual session identifier.

This is useful on systems with multiple users or graphical and remote sessions.

# 🗁 Identifying the Running Desktop Processes

### 🖆 Inspect GNOME Shell

For GNOME, run:

```bash
pgrep -a gnome-shell
```

If GNOME Shell is running, the command displays its process information.

You can also inspect it with:

```bash
ps aux | grep '[g]nome-shell'
```

### 🖆 Inspect KDE Plasma

For KDE Plasma, inspect common desktop processes:

```bash
pgrep -a 'plasmashell|kwin_wayland|kwin_x11'
```

Typical components include:

* `plasmashell` for the Plasma desktop shell.
* `kwin_wayland` for the Wayland window manager.
* `kwin_x11` for the X11 window manager.

### 🖆 Inspect Xfce

Run:

```bash
pgrep -a 'xfce4-session|xfce4-panel|xfwm4'
```

Common Xfce components include:

* `xfce4-session`.
* `xfce4-panel`.
* `xfwm4`.

### 🖆 Inspect Cinnamon

Run:

```bash
pgrep -a 'cinnamon|muffin'
```

Common components include:

* `cinnamon` for the desktop shell.
* `muffin` for the window manager and compositor.

### 🖆 Inspect MATE

Run:

```bash
pgrep -a 'mate-session|mate-panel|marco'
```

Common components include:

* `mate-session`.
* `mate-panel`.
* `marco`.

### 🖆 Inspect LXQt

Run:

```bash
pgrep -a 'lxqt-session|lxqt-panel|openbox'
```

The exact window manager can differ because LXQt supports different window-manager configurations.

### 🖆 Understand Process-Based Identification

Process inspection is useful when environment variables are missing or ambiguous.

However, a single process does not always prove which desktop environment is active.

Some applications and components can run independently of the current desktop environment.

Use process information together with session variables and login-session details.

# 🗁 Identifying the Display Manager

### 🖆 What Is a Display Manager?

A display manager provides the graphical login screen and starts graphical user sessions.

Common Linux display managers include:

| Display manager | Common desktop environments |
|---|---|
| GDM | GNOME |
| SDDM | KDE Plasma |
| LightDM | Xfce, MATE, Cinnamon, and others |

These are common combinations, not strict requirements. A display manager can support multiple desktop environments.

### 🖆 Identify the Active Display Manager

On systems using systemd, run:

```bash
systemctl status display-manager
```

You can also inspect the service target:

```bash
readlink -f /etc/systemd/system/display-manager.service
```

Possible service targets include:

```text
/usr/lib/systemd/system/gdm3.service
```

```text
/usr/lib/systemd/system/sddm.service
```

```text
/usr/lib/systemd/system/lightdm.service
```

The exact paths vary between distributions.

### 🖆 Inspect Installed Display Managers

On Ubuntu and other Debian-based distributions, run:

```bash
dpkg -l | grep -E 'gdm3|sddm|lightdm'
```

This lists matching installed packages.

Remember that an installed display manager is not necessarily the active one.

### 🖆 Inspect the Default Display Manager

On Debian-based systems, inspect:

```bash
cat /etc/X11/default-display-manager
```

This file commonly identifies the configured display manager executable.

It does not independently prove which service is currently running.

# 🗁 Listing Installed Desktop Environments

### 🖆 Inspect Available Graphical Sessions

Desktop session definitions are commonly stored in:

```text
/usr/share/xsessions/
/usr/share/wayland-sessions/
```

List X11 sessions:

```bash
ls -1 /usr/share/xsessions/
```

List Wayland sessions:

```bash
ls -1 /usr/share/wayland-sessions/
```

Possible entries include:

```text
ubuntu.desktop
gnome.desktop
plasma.desktop
xfce.desktop
```

The available entries depend on installed desktop packages.

### 🖆 Understand Session Desktop Files

Session desktop files describe available graphical sessions for the display manager.

Inspect a session file:

```bash
cat /usr/share/xsessions/ubuntu.desktop
```

For a Wayland session:

```bash
cat /usr/share/wayland-sessions/gnome.desktop
```

These files may contain information such as:

* Session name.
* Session description.
* Session startup command.
* Session type.
* Desktop environment metadata.

Not every session file contains all these fields.

### 🖆 Search for Desktop Session Files

Use:

```bash
find /usr/share/xsessions /usr/share/wayland-sessions \
    -maxdepth 1 \
    -type f \
    -name '*.desktop' \
    2>/dev/null
```

This searches both standard session directories.

### 🖆 Understand the Difference Between Sessions and Packages

Session files indicate available login sessions, but they are not a complete inventory of installed desktop software.

A desktop-related package may be installed without providing a separate login session.

Likewise, an old session file may remain after incomplete package removal.

Use package-management tools to inspect installed software.

# 🗁 Identifying Desktop Packages on Ubuntu

### 🖆 Search Installed Desktop Packages

On Ubuntu, use:

```bash
dpkg -l | grep -Ei \
'ubuntu-desktop|gnome-shell|kde-plasma|xfce4|cinnamon|mate-desktop|lxqt'
```

This searches for common desktop-related package names.

### 🖆 Inspect the Ubuntu Desktop Package

Run:

```bash
apt policy ubuntu-desktop
```

This displays package information, including its installation status and available versions.

Ubuntu's desktop package is a metapackage that depends on a collection of desktop components.

### 🖆 Inspect GNOME Shell Package Information

Run:

```bash
apt policy gnome-shell
```

This helps determine whether GNOME Shell is installed and which package version is available.

### 🖆 Search for KDE Plasma Packages

Run:

```bash
dpkg -l | grep -Ei 'plasma-desktop|plasma-workspace|kwin'
```

### 🖆 Search for Xfce Packages

Run:

```bash
dpkg -l | grep -Ei 'xfce4|xfwm4'
```

### 🖆 Search for Cinnamon Packages

Run:

```bash
dpkg -l | grep -Ei 'cinnamon|muffin'
```

### 🖆 Search for MATE Packages

Run:

```bash
dpkg -l | grep -Ei 'mate-desktop|mate-session|mate-panel'
```

### 🖆 Search for LXQt Packages

Run:

```bash
dpkg -l | grep -Ei 'lxqt|openbox'
```

Package names vary across Ubuntu releases and distributions.

# 🗁 Identifying the Window Manager

### 🖆 Understand the Window Manager

The window manager controls how application windows are displayed and managed.

Its responsibilities commonly include:

* Window positioning.
* Moving and resizing windows.
* Maximizing and minimizing windows.
* Window decorations.
* Focus behavior.
* Workspace management.
* Compositing and visual effects.

Some desktop environments integrate the window manager closely with their desktop shell.

### 🖆 Inspect the Window Manager with wmctrl

If `wmctrl` is installed, run:

```bash
wmctrl -m
```

It may display:

```text
Name: Mutter
Class: N/A
PID: N/A
Window manager's "showing the desktop" mode: OFF
```

The output depends on the window manager and session.

Install `wmctrl` on Ubuntu if necessary:

```bash
sudo apt update
sudo apt install wmctrl
```

`wmctrl` primarily interacts with X11 window-management interfaces. Its information may be limited or unavailable in a pure Wayland session.

### 🖆 Inspect Running Window Manager Processes

Run:

```bash
ps -e -o comm= | grep -Ei \
'mutter|kwin|xfwm4|muffin|marco|openbox'
```

Common window managers include:

| Window manager | Associated desktop |
|---|---|
| Mutter | GNOME |
| KWin | KDE Plasma |
| Xfwm4 | Xfce |
| Muffin | Cinnamon |
| Marco | MATE |
| Openbox | LXDE and configurable desktop setups |

A desktop environment may use different components depending on its version and configuration.

# 🗁 Identifying the Desktop Environment Version

### 🖆 Inspect GNOME Version

Run:

```bash
gnome-shell --version
```

Example output:

```text
GNOME Shell 46.0
```

The version depends on the installed Ubuntu release and package updates.

### 🖆 Inspect KDE Plasma Version

If KDE Plasma is installed, run:

```bash
plasmashell --version
```

### 🖆 Inspect Xfce Version

Run:

```bash
xfce4-session --version
```

### 🖆 Inspect Cinnamon Version

Run:

```bash
cinnamon --version
```

### 🖆 Inspect MATE Version

Run:

```bash
mate-session --version
```

### 🖆 Inspect LXQt Version

Run:

```bash
lxqt-session --version
```

A version command may not exist on every distribution or package version. Use the corresponding package manager when necessary.

# 🗁 Collecting Desktop Information with One Command

### 🖆 Create a Desktop Inspection Script

The following Bash script collects common information about the current graphical session.

```bash
#!/usr/bin/env bash

echo "=================================="
echo " Linux Desktop Environment Report"
echo "=================================="

echo
echo "Desktop Environment:"
echo "${XDG_CURRENT_DESKTOP:-Not detected}"

echo
echo "Desktop Session:"
echo "${DESKTOP_SESSION:-Not detected}"

echo
echo "Session Desktop:"
echo "${XDG_SESSION_DESKTOP:-Not detected}"

echo
echo "Session Type:"
echo "${XDG_SESSION_TYPE:-Not detected}"

echo
echo "Display:"
echo "${DISPLAY:-Not set}"

echo
echo "Wayland Display:"
echo "${WAYLAND_DISPLAY:-Not set}"

echo
echo "Session ID:"
echo "${XDG_SESSION_ID:-Not available}"

echo
echo "User:"
whoami

echo
echo "Kernel:"
uname -r

echo
echo "Display Manager:"
systemctl status display-manager --no-pager 2>/dev/null \
    | head -8

echo
echo "Desktop Processes:"
ps -e -o comm= | grep -Ei \
    'gnome-shell|plasmashell|xfce4-session|cinnamon|mate-session|lxqt-session' \
    || true

echo
echo "=================================="
echo " Inspection Complete"
echo "=================================="
```

Save the script:

```bash
nano desktop-info.sh
```

Paste the script and save the file.

Make it executable:

```bash
chmod +x desktop-info.sh
```

Run it:

```bash
./desktop-info.sh
```

### 🖆 Save the Report to a File

To save the inspection output:

```bash
./desktop-info.sh > desktop-report.txt
```

Inspect the report:

```bash
cat desktop-report.txt
```

This report is useful when documenting a system or preparing information for troubleshooting.

# 🗁 Troubleshooting Identification Problems

### 🖆 Desktop Environment Variable Is Empty

If this command returns no output:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Possible explanations include:

* The command is running outside a graphical desktop session.
* The application was started through a different session mechanism.
* The desktop environment does not set the variable.
* The command is running through SSH or a separate terminal session.
* The graphical session environment was not inherited correctly.

Inspect the session using:

```bash
loginctl list-sessions
```

Then inspect the relevant session:

```bash
loginctl show-session SESSION_ID
```

### 🖆 Multiple Desktop Environments Are Installed

If several desktop environments are installed, do not assume the first matching package is the active one.

Use:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

and:

```bash
echo "$DESKTOP_SESSION"
```

Then compare the results with the running desktop processes.

### 🖆 Display Manager Does Not Match the Desktop Environment

A display manager can start multiple desktop environments.

For example, GDM can provide access to more than one compatible session.

Therefore, the display manager alone does not identify the active desktop environment.

Inspect the session variables and active processes.

### 🖆 Commands Are Not Available

If a command such as `gnome-shell` or `plasmashell` is unavailable, the relevant component may not be installed or may not be in the executable search path.

Check package information:

```bash
command -v gnome-shell
```

On Ubuntu, inspect the package:

```bash
dpkg -l | grep gnome-shell
```

### 🖆 Identification Through SSH

When connected through SSH, environment variables may describe a remote or forwarded graphical environment rather than a local desktop session.

Inspect available sessions:

```bash
loginctl list-sessions
```

For a particular session:

```bash
loginctl show-session SESSION_ID \
    -p Name \
    -p Type \
    -p Desktop
```

Do not assume that the SSH shell has inherited the graphical environment of the logged-in desktop user.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify the Active Desktop

Run:

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$DESKTOP_SESSION"
```

Record both values.

Identify the desktop environment and session name.

### 🖆 Exercise: Identify the Session Type

Run:

```bash
echo "$XDG_SESSION_TYPE"
```

Determine whether the current session uses Wayland or X11.

Then inspect:

```bash
echo "$DISPLAY"
echo "$WAYLAND_DISPLAY"
```

Compare the results.

### 🖆 Exercise: Inspect the Login Session

Run:

```bash
loginctl list-sessions
```

Identify the current session ID and inspect it:

```bash
loginctl show-session "$XDG_SESSION_ID"
```

Record its desktop and session type.

### 🖆 Exercise: Identify the Display Manager

Run:

```bash
systemctl status display-manager
```

Then inspect:

```bash
readlink -f /etc/systemd/system/display-manager.service
```

Record the active display manager.

### 🖆 Exercise: List Available Desktop Sessions

Run:

```bash
ls -1 /usr/share/xsessions/
```

Then:

```bash
ls -1 /usr/share/wayland-sessions/
```

Identify which graphical sessions are available on your system.

### 🖆 Exercise: Identify the Window Manager

If `wmctrl` is installed, run:

```bash
wmctrl -m
```

Then inspect related processes:

```bash
ps -e -o comm= | grep -Ei \
'mutter|kwin|xfwm4|muffin|marco|openbox'
```

Compare the results.

### 🖆 Exercise: Generate a Desktop Report

Create the inspection script from this lab.

Run it and save the output:

```bash
./desktop-info.sh > desktop-report.txt
```

Review the report and identify:

* Desktop environment.
* Session name.
* Session type.
* Display manager.
* Running desktop components.
* Kernel version.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a desktop environment?
2. What is the difference between an installed and active desktop environment?
3. Which environment variable commonly identifies the current desktop environment?
4. What does `DESKTOP_SESSION` identify?
5. Which variable identifies Wayland or X11?
6. What is the purpose of `loginctl`?
7. How can you inspect the current login session?
8. What is a display manager?
9. Name three common Linux display managers.
10. Does GDM always mean that GNOME is the active desktop?
11. Where are X11 session desktop files commonly stored?
12. Where are Wayland session desktop files commonly stored?
13. How can you identify the running GNOME Shell process?
14. Which process is commonly associated with KDE Plasma's desktop shell?
15. Which window manager is commonly used by Xfce?
16. What is the role of a window manager?
17. How can you inspect the GNOME Shell version?
18. Why is package inspection different from session inspection?
19. Why can process-based desktop identification be incomplete?
20. How can you collect desktop information into a text file?

### 🖆 Answers

1. A desktop environment is a collection of graphical components and applications that provide a complete desktop experience.
2. An installed desktop is available on the system; an active desktop is currently running in the user's session.
3. `XDG_CURRENT_DESKTOP`.
4. It identifies the selected desktop session.
5. `XDG_SESSION_TYPE`.
6. It communicates with systemd-logind to inspect and manage login sessions.
7. Use `loginctl show-session "$XDG_SESSION_ID"`.
8. A display manager provides the graphical login screen and starts desktop sessions.
9. GDM, SDDM, and LightDM.
10. No. GDM can launch other compatible desktop sessions.
11. `/usr/share/xsessions/`.
12. `/usr/share/wayland-sessions/`.
13. Use `pgrep -a gnome-shell`.
14. `plasmashell`.
15. `xfwm4`.
16. It manages application windows, including their position, size, focus, and decorations.
17. Use `gnome-shell --version`.
18. Package inspection identifies installed software, while session inspection identifies what is currently running.
19. Components can run independently, and process names alone do not always establish the active desktop environment.
20. Redirect the output of an inspection script using `> desktop-report.txt`.

# 🗁 Key Takeaways

* Linux can have multiple desktop environments installed simultaneously.
* The active desktop environment is determined by the current graphical session.
* `XDG_CURRENT_DESKTOP` and `DESKTOP_SESSION` are useful starting points.
* `XDG_SESSION_TYPE` identifies Wayland or X11.
* `loginctl` provides detailed information about graphical login sessions.
* Display managers handle graphical login and session startup.
* Session files reveal which desktop sessions are available.
* Package inspection helps identify installed desktop components.
* Process inspection provides supporting evidence about running desktop components.
* The display manager, desktop environment, window manager, and display server are different concepts.
* A combined inspection report makes system troubleshooting and documentation easier.

# 🗁 Further Reading

* [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir/latest/)
* [XDG Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry-spec/latest/)
* [systemd loginctl Manual](https://www.freedesktop.org/software/systemd/man/latest/loginctl.html)
* [GNOME Documentation](https://help.gnome.org/)
* [KDE Documentation](https://docs.kde.org/)
* [Xfce Documentation](https://docs.xfce.org/)
* [Ubuntu Documentation](https://help.ubuntu.com/)
