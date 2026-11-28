# GNOME Troubleshooting Checklist

GNOME troubleshooting is most effective when problems are investigated systematically rather than by changing several settings at once.

This checklist provides a practical workflow for diagnosing desktop problems involving GNOME Shell, extensions, themes, display configuration, applications, settings, and system services.

# 🗁 Identify the Problem

Before changing anything, identify the exact symptom.

Common GNOME problems include:

* Desktop freezes or becomes unresponsive.
* Top bar or Activities Overview stops working.
* Dock disappears or behaves unexpectedly.
* Theme or icon changes are not applied.
* GNOME extensions fail to load.
* Display resolution or scaling is incorrect.
* Settings revert after logging out.
* Applications fail to launch.
* Desktop notifications stop working.
* Wayland or X11 session problems occur.

Record the following information:

| Information | Example |
|---|---|
| Ubuntu version | Ubuntu 24.04 LTS |
| GNOME version | GNOME Shell 46 |
| Session type | Wayland |
| Graphics hardware | Intel integrated graphics |
| Problem area | GNOME Shell extensions |
| Recent changes | Installed a new extension |

# 🗁 Collect System Information

Start by identifying the operating system and desktop environment.

Check Ubuntu release information:

```bash
cat /etc/os-release
```

Check the kernel version:

```bash
uname -r
```

Check GNOME Shell version:

```bash
gnome-shell --version
```

Check the desktop environment:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Check the current session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Check the session identifier:

```bash
echo "$XDG_SESSION_ID"
```

Check the display server:

```bash
loginctl show-session "$XDG_SESSION_ID" -p Type -p Desktop -p Name
```

# 🗁 Check GNOME Shell Health

GNOME Shell manages the desktop interface, including the top bar, Activities Overview, workspaces, and application launcher.

Inspect the running process:

```bash
pgrep -a gnome-shell
```

Check its resource consumption:

```bash
top -p "$(pgrep -n gnome-shell)"
```

Check GNOME Shell-related logs:

```bash
journalctl -b /usr/bin/gnome-shell --no-pager
```

Search the current boot journal for GNOME Shell errors:

```bash
journalctl -b --no-pager | grep -iE 'gnome-shell|mutter|gnome-session'
```

If the desktop is unresponsive, determine whether the entire session is frozen or only one application has stopped responding.

# 🗁 Check GNOME Extensions

Extensions are a frequent source of desktop instability and compatibility problems.

List installed extensions:

```bash
gnome-extensions list
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

Inspect extension information:

```bash
gnome-extensions info EXTENSION_UUID
```

Check whether an extension is enabled:

```bash
gnome-extensions info EXTENSION_UUID | grep -i state
```

Disable a suspected extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

Enable it again after testing:

```bash
gnome-extensions enable EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual extension identifier.

If the problem started immediately after installing an extension:

1. Disable the recently installed extension.
2. Log out and sign in again if necessary.
3. Check whether the problem disappears.
4. Verify the extension's compatibility with your GNOME Shell version.
5. Re-enable extensions individually to identify the problematic one.

For extension-related errors, inspect the journal:

```bash
journalctl -b --no-pager | grep -i extension
```

# 🗁 Check GNOME Themes and Appearance

Theme problems can result from incompatible GTK versions, missing theme files, incorrect installation locations, or unsupported GNOME Shell theme components.

Check installed GTK themes:

```bash
ls ~/.themes /usr/share/themes 2>/dev/null
```

Check installed icon themes:

```bash
ls ~/.icons /usr/share/icons 2>/dev/null
```

Check the current GTK theme setting:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Check the current icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Check the color scheme:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Check the GNOME Shell theme setting:

```bash
gsettings get org.gnome.shell.extensions.user-theme name
```

The last command requires the User Themes extension schema to be available.

To reset the GTK theme:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

To reset the icon theme:

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

To reset the color scheme:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

Resetting a setting restores its configured default; it does not necessarily restore every aspect of the original Ubuntu appearance.

# 🗁 Check Display and Scaling

Display problems may involve monitor configuration, graphics drivers, fractional scaling, or the display server.

List connected displays:

```bash
xrandr --query
```

`xrandr` is primarily useful in X11 sessions. Under Wayland, the compositor controls display configuration, so use GNOME Settings or compositor-specific tools.

Check monitor configuration files:

```bash
ls ~/.config/monitors.xml
```

Inspect the configuration:

```bash
cat ~/.config/monitors.xml
```

Check graphics hardware:

```bash
lspci -nnk | grep -A3 -E 'VGA|3D|Display'
```

Check graphics-related kernel messages:

```bash
journalctl -b -k --no-pager | grep -iE 'drm|gpu|i915|amdgpu|nouveau|nvidia'
```

For display problems:

1. Confirm the monitor is detected.
2. Check the selected resolution.
3. Verify the refresh rate.
4. Check fractional scaling settings.
5. Inspect graphics driver information.
6. Test whether the problem occurs in another session type, when available.

# 🗁 Check GNOME Settings

Sometimes a configuration change is not applied because the wrong schema or key was modified, the setting is overridden, or the application does not support the selected value.

List available schemas:

```bash
gsettings list-schemas
```

List keys in a schema:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Read a setting:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
```

Check the writable status of a key:

```bash
gsettings writable org.gnome.desktop.interface clock-show-date
```

Inspect the setting's description and range:

```bash
gsettings describe org.gnome.desktop.interface clock-show-date
```

Reset an individual key:

```bash
gsettings reset org.gnome.desktop.interface clock-show-date
```

If a setting does not persist, inspect the relevant Dconf database, schema defaults, and system-level configuration overrides.

# 🗁 Check GNOME Services and User Processes

GNOME depends on several user-session services and background processes.

List user services:

```bash
systemctl --user list-units --type=service
```

Show failed user services:

```bash
systemctl --user --failed
```

List running user processes:

```bash
ps -u "$USER" -o pid,ppid,stat,comm --sort=comm
```

Check whether D-Bus is available:

```bash
busctl --user list
```

Check user-session errors:

```bash
journalctl --user -b -p err --no-pager
```

Do not restart or disable services indiscriminately. First identify which service is failing and which desktop component depends on it.

# 🗁 Check Desktop Applications

If an application does not launch or behaves incorrectly, run it from a terminal to capture error messages.

For example:

```bash
nautilus
```

Check the installed package:

```bash
apt policy nautilus
```

Check whether the executable exists:

```bash
command -v nautilus
```

Inspect application-related logs:

```bash
journalctl --user -b --no-pager | grep -i nautilus
```

For Flatpak applications, inspect installed applications:

```bash
flatpak list --app
```

Inspect application permissions:

```bash
flatpak info --show-permissions APPLICATION_ID
```

For Snap applications, inspect installed packages:

```bash
snap list
```

Different packaging systems have different permission and configuration mechanisms. Diagnose the application using the package format through which it was installed.

# 🗁 Check Disk Space and Memory

Insufficient disk space or memory can cause desktop instability and application failures.

Check filesystem usage:

```bash
df -h
```

Check inode usage:

```bash
df -i
```

Check memory:

```bash
free -h
```

Inspect memory-consuming processes:

```bash
ps aux --sort=-%mem | head -15
```

Check system load:

```bash
uptime
```

Check swap usage:

```bash
swapon --show
```

If the root filesystem is full, identify the source before deleting files.

# 🗁 Inspect GNOME and System Logs

System logs provide evidence about crashes, failed services, graphics errors, and session problems.

Show errors from the current boot:

```bash
journalctl -b -p err --no-pager
```

Show warnings and errors:

```bash
journalctl -b -p warning --no-pager
```

Show the current user session:

```bash
journalctl --user -b --no-pager
```

Inspect kernel messages:

```bash
journalctl -b -k --no-pager
```

Search for common desktop components:

```bash
journalctl -b --no-pager | grep -iE 'gnome|mutter|wayland|xorg|gdm'
```

Inspect previous boot logs:

```bash
journalctl -b -1 -p err --no-pager
```

Previous boot logs are available only when the journal contains persistent records for that boot.

# 🗁 Check Wayland and X11

Wayland and X11 have different display architectures. Some applications, extensions, and utilities behave differently depending on the session type.

Check the current session:

```bash
echo "$XDG_SESSION_TYPE"
```

Check available session entries:

```bash
ls /usr/share/wayland-sessions/
ls /usr/share/xsessions/
```

The availability of these directories and session entries depends on the installed desktop packages.

If a graphical problem appears only in one session type:

1. Record the current session type.
2. Log out.
3. Select another available session from the login screen.
4. Sign in and reproduce the same operation.
5. Compare behavior and logs.

Do not assume that a problem is caused by Wayland or X11 without reproducing it under controlled conditions.

# 🗁 Recover from a Frozen Desktop

When GNOME becomes unresponsive, first determine whether the keyboard, terminal, and other system functions still respond.

Try these approaches in order:

**Approach A: Switch to a virtual terminal**

Press:

```text
Ctrl + Alt + F3
```

Log in through the text console.

Inspect the desktop processes:

```bash
pgrep -a gnome-shell
```

Inspect recent errors:

```bash
journalctl -b -p err --no-pager
```

Return to the graphical session using its virtual terminal key, which varies by system.

**Approach B: Restart GNOME Shell where supported**

In an X11 session, the GNOME Shell restart command can be invoked using:

```text
Alt + F2
r
Enter
```

This restart mechanism is not supported in Wayland sessions.

**Approach C: Log out or reboot**

If the desktop session cannot be recovered, log out through the available interface or reboot from a virtual terminal:

```bash
sudo systemctl reboot
```

A reboot should be a recovery step after collecting useful diagnostic information when possible.

# 🗁 Reset Only the Affected Setting

Avoid resetting the entire desktop configuration when only one preference is broken.

For example, reset the clock date display:

```bash
gsettings reset org.gnome.desktop.interface clock-show-date
```

Reset the icon theme:

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

Reset the cursor theme:

```bash
gsettings reset org.gnome.desktop.interface cursor-theme
```

Reset the text scaling factor:

```bash
gsettings reset org.gnome.desktop.interface text-scaling-factor
```

Always identify the correct schema and key before resetting a setting.

# 🗁 Create a Configuration Backup Before Recovery

Before making significant configuration changes, back up the relevant settings.

Export GNOME Shell settings:

```bash
dconf dump /org/gnome/shell/ > ~/gnome-shell-backup.ini
```

Export GNOME interface settings:

```bash
dconf dump /org/gnome/desktop/interface/ > ~/gnome-interface-backup.ini
```

Export the broader GNOME configuration:

```bash
dconf dump /org/gnome/ > ~/gnome-backup.ini
```

Restore a backup:

```bash
dconf load /org/gnome/ < ~/gnome-backup.ini
```

Restore only interface settings:

```bash
dconf load /org/gnome/desktop/interface/ < ~/gnome-interface-backup.ini
```

A Dconf backup is a configuration snapshot, not a complete desktop backup. It does not include installed extensions, themes, application files, or all system-level settings.

# 🗁 General Troubleshooting Checklist

Use this checklist before making major changes.

* [ ] Identify the Ubuntu version.
* [ ] Identify the GNOME Shell version.
* [ ] Identify whether the session uses Wayland or X11.
* [ ] Record the exact problem and reproduction steps.
* [ ] Identify recently installed extensions or themes.
* [ ] Check GNOME Shell and session processes.
* [ ] Inspect GNOME Shell and system logs.
* [ ] Check extension compatibility.
* [ ] Verify theme and icon configuration.
* [ ] Check display resolution and scaling.
* [ ] Verify relevant GSettings keys.
* [ ] Inspect failed user services.
* [ ] Check application-specific errors.
* [ ] Check disk space and memory usage.
* [ ] Back up configuration before major recovery operations.
* [ ] Change one variable at a time.
* [ ] Verify that the issue is resolved.
* [ ] Record the final solution.

# 🗁 Troubleshooting Decision Flow

```mermaid
flowchart TD
    A["GNOME problem detected"] --> B["Identify Ubuntu and GNOME versions"]
    B --> C["Record the exact symptom"]
    C --> D["Inspect system and user logs"]
    D --> E{"Problem category?"}
    E -->|Extensions| F["Disable suspected extension"]
    E -->|Appearance| G["Inspect theme and icon settings"]
    E -->|Display| H["Inspect monitors and graphics"]
    E -->|Settings| I["Inspect GSettings and Dconf"]
    E -->|Applications| J["Run application from terminal"]
    E -->|System| K["Inspect services and resources"]
    F --> L["Test the desktop again"]
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L
    L --> M{"Problem resolved?"}
    M -->|Yes| N["Document the solution"]
    M -->|No| O["Collect more diagnostic evidence"]
    O --> D
```

# 🗁 Practical Exercises

**Exercise: Diagnose an extension problem**

1. List enabled extensions.
2. Identify an extension you recently installed.
3. Disable it.
4. Check whether the desktop behavior changes.
5. Inspect the journal for extension errors.
6. Re-enable it after testing if appropriate.

**Exercise: Diagnose an appearance problem**

1. Read the active GTK theme.
2. Read the active icon theme.
3. Inspect the installed theme directories.
4. Reset one affected setting.
5. Verify whether the default appearance returns.

**Exercise: Investigate a desktop freeze**

1. Open a terminal before reproducing the problem.
2. Record GNOME Shell's process ID.
3. Reproduce the problem.
4. Switch to a virtual terminal if necessary.
5. Inspect system and GNOME logs.
6. Identify the likely failing component.

**Exercise: Build a recovery backup**

1. Export the GNOME configuration using Dconf.
2. Save the backup in a separate directory.
3. Inspect the generated INI file.
4. Change one non-critical setting.
5. Restore the saved configuration.
6. Verify the restored value.

# 🗁 Knowledge Check

1. Which command displays the GNOME Shell version?
2. How can you list enabled GNOME extensions?
3. Which command displays errors from the current boot?
4. How can you identify whether your session uses Wayland or X11?
5. Why should you disable extensions individually when troubleshooting?
6. Why is resetting all Dconf settings usually a poor first step?
7. Which command checks available disk space?
8. What is the difference between a Dconf backup and a complete desktop backup?
9. Why should you inspect logs before restarting or disabling services?
10. Which GNOME Shell restart method is limited to X11 sessions?

# 🗁 Key Takeaways

* Identify the exact symptom and software versions before troubleshooting.
* GNOME Shell, extensions, themes, graphics drivers, and user services are common sources of desktop problems.
* System and user journals provide valuable diagnostic evidence.
* Change one setting at a time to isolate the cause.
* Prefer targeted configuration resets over broad configuration deletion.
* Back up important settings before major recovery operations.
* Verify the result and document the solution for future reference.
