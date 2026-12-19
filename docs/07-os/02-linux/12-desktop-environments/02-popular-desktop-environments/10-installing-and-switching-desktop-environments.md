# Installing and Switching Desktop Environments

Linux allows users to install and use different desktop environments on the same operating system. You can replace the default desktop, install an additional desktop environment, or switch between available desktop sessions from the login screen.

For example, an Ubuntu installation normally uses GNOME. You can also install KDE Plasma, Xfce, or another compatible desktop environment.

Understanding the installation process, display managers, desktop sessions, and package dependencies helps you manage desktop environments safely.

# 🗁 Understanding Desktop Environment Installation

A desktop environment consists of multiple software components that work together to provide a graphical user interface.

Installing a desktop environment may install:

* Desktop shell.
* Window manager or compositor.
* Panel and application launcher.
* File manager.
* Settings applications.
* Desktop utilities.
* Themes and icons.
* Session configuration files.
* Additional system services.

A package manager usually handles these dependencies automatically.

The exact packages depend on the Linux distribution and desktop environment.

# 🗁 Desktop Environment Installation Architecture

The following diagram illustrates how a desktop environment is installed and started.

```mermaid
flowchart TD
    A["Linux Distribution"]
    B["Package Manager"]
    C["Desktop Environment Packages"]
    D["Display Manager"]
    E["Login Screen"]
    F["Desktop Session"]
    G["Desktop Shell and Applications"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

The package manager installs the desktop software, while the display manager provides the graphical login screen and starts the selected desktop session.

# 🗁 Check the Current Desktop Environment

Before installing another desktop environment, identify the currently active session.

Run:

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_DESKTOP"
echo "$XDG_SESSION_TYPE"
```

These variables provide information about the current desktop session and display protocol.

You can also inspect the operating system:

```bash
cat /etc/os-release
```

Check the installed desktop-related packages:

```bash
dpkg -l | grep -Ei 'gnome|kde|plasma|xfce|cinnamon|mate|lxqt|budgie|cosmic'
```

Package names vary between distributions, so this command is useful for an initial overview rather than a complete inventory.

# 🗁 Check Available Desktop Environment Packages

On Debian-based distributions such as Ubuntu, use APT to search for desktop environment packages.

Update the package index:

```bash
sudo apt update
```

Search for desktop-related packages:

```bash
apt search desktop-environment
apt search xfce
apt search plasma
apt search cinnamon
```

Inspect a specific package before installing it:

```bash
apt show xfce4
```

Check package dependencies and recommended packages:

```bash
apt-cache depends xfce4
```

You can also inspect the package candidates:

```bash
apt policy xfce4
```

Package availability depends on the Ubuntu release and enabled repositories.

# 🗁 Installing KDE Plasma

KDE Plasma is a feature-rich desktop environment with extensive customization options.

On Ubuntu, the full Kubuntu desktop experience can be installed using:

```bash
sudo apt update
sudo apt install kubuntu-desktop
```

This package installs a broader desktop experience, including KDE applications and related components.

For a smaller Plasma installation, some Ubuntu releases provide:

```bash
sudo apt install kde-plasma-desktop
```

The exact package contents and availability depend on the release.

During installation, you may be asked to select a display manager.

Common choices include:

* GDM3.
* SDDM.

GDM3 is commonly associated with GNOME, while SDDM is commonly associated with KDE Plasma.

You can generally use either compatible display manager, but selecting the one best integrated with your intended desktop may simplify session management.

# 🗁 Installing Xfce

Xfce is a lightweight desktop environment suitable for systems where resource efficiency is important.

Install its core desktop components:

```bash
sudo apt update
sudo apt install xfce4
```

To install a broader collection of Xfce applications and utilities:

```bash
sudo apt install xfce4-goodies
```

Ubuntu also provides the `xubuntu-desktop` package for a more complete Xubuntu desktop experience:

```bash
sudo apt install xubuntu-desktop
```

The Xubuntu desktop package may install additional applications, themes, and distribution-specific integrations.

# 🗁 Installing Cinnamon

Cinnamon provides a traditional desktop interface with a panel, application menu, and familiar window management.

On Ubuntu releases that provide the package, you can install Cinnamon using:

```bash
sudo apt update
sudo apt install cinnamon-desktop-environment
```

You can inspect package availability first:

```bash
apt policy cinnamon-desktop-environment
```

Some distributions provide different package names or desktop-specific package collections.

Linux Mint is a distribution where Cinnamon is a primary desktop environment.

# 🗁 Installing MATE

MATE provides a traditional desktop experience based on the classic GNOME 2 workflow.

On Ubuntu, install the MATE desktop package:

```bash
sudo apt update
sudo apt install ubuntu-mate-desktop
```

This installs a broader MATE desktop experience with additional applications and integration.

Package availability depends on the configured repositories and Ubuntu release.

# 🗁 Installing LXQt

LXQt is a lightweight desktop environment built around Qt technologies.

On Ubuntu releases that provide the package, install it with:

```bash
sudo apt update
sudo apt install lxqt
```

For a broader Lubuntu desktop experience, the following package may be available:

```bash
sudo apt install lubuntu-desktop
```

The Lubuntu desktop package includes additional distribution-specific applications and configuration.

# 🗁 Installing Budgie

Budgie provides a modern desktop experience with a traditional panel and integrated desktop features.

On compatible Ubuntu releases, the following package may be available:

```bash
sudo apt update
sudo apt install ubuntu-budgie-desktop
```

Check availability before installation:

```bash
apt policy ubuntu-budgie-desktop
```

The package provides the Ubuntu Budgie desktop experience rather than only the minimal Budgie components.

# 🗁 Installing COSMIC

COSMIC is a modern desktop environment developed by System76.

It is designed around Wayland and uses Rust for much of its implementation.

COSMIC installation procedures vary considerably between Linux distributions and releases.

Before installing it:

1. Identify your Linux distribution and release.
2. Check the official COSMIC installation documentation.
3. Verify that packages are available for your release.
4. Follow the distribution-specific installation instructions.
5. Check which display manager and session files are provided.

For Ubuntu, do not assume that a package or installation command intended for Pop!_OS or another distribution is compatible with your system.

Official resources:

* [COSMIC Desktop](https://system76.com/cosmic/)
* [COSMIC Source Code](https://github.com/pop-os/cosmic-epoch)

# 🗁 Understanding Display Managers

A display manager provides the graphical login screen and manages graphical user sessions.

Its responsibilities include:

* Displaying the login interface.
* Authenticating users.
* Listing available desktop sessions.
* Starting the selected session.
* Managing graphical login processes.

Common Linux display managers include:

| Display Manager | Common Association |
|---|---|
| GDM3 | GNOME |
| SDDM | KDE Plasma |
| LightDM | Xfce and other desktop environments |
| LXDM | LXDE and lightweight desktop setups |

These are common associations, not strict compatibility restrictions.

A display manager can often start multiple desktop environments if their session definitions and required components are installed correctly.

# 🗁 Check the Active Display Manager

On systemd-based distributions, inspect the display manager service:

```bash
systemctl status display-manager
```

Check which display manager service is enabled:

```bash
systemctl list-unit-files | grep -Ei 'gdm|sddm|lightdm'
```

You can also inspect the display manager configuration:

```bash
cat /etc/X11/default-display-manager
```

This file is commonly used by Debian-based systems to identify the default display manager.

# 🗁 Switching Display Managers

On Ubuntu and other Debian-based systems that support the configuration tool, you can select the default display manager using:

```bash
sudo dpkg-reconfigure gdm3
```

Replace `gdm3` with the installed display manager package when appropriate.

For example:

```bash
sudo dpkg-reconfigure sddm
```

The configuration interface may allow you to choose between installed display managers.

After changing the configuration, restart the display manager or reboot the computer.

Switching display managers is different from switching desktop environments. The display manager controls the login process; the desktop session determines the graphical environment started after authentication.

# 🗁 Switching Desktop Environments from the Login Screen

After installing another desktop environment, you can usually select it from the login screen.

Follow these steps:

1. Save your work.
2. Log out of the current desktop session.
3. Wait for the graphical login screen.
4. Select your user account.
5. Locate the session selector or gear icon.
6. Choose the desired desktop environment.
7. Enter your password.
8. Log in.

The session selector's position and appearance depend on the display manager.

```mermaid
flowchart TD
    A["Current Desktop Session"]
    B["Log Out"]
    C["Login Screen"]
    D["Select User"]
    E["Open Session Selector"]
    F["Choose Desktop Environment"]
    G["Authenticate"]
    H["New Desktop Session"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

The selected session may remain the default for future logins, depending on the display manager and its configuration.

# 🗁 Understanding Desktop Session Files

Desktop session definitions tell the display manager which graphical environment to start.

On many Linux systems, session definitions are stored in:

```text
/usr/share/xsessions/
```

Wayland session definitions are commonly stored in:

```text
/usr/share/wayland-sessions/
```

Inspect available X11 sessions:

```bash
ls -l /usr/share/xsessions/
```

Inspect available Wayland sessions:

```bash
ls -l /usr/share/wayland-sessions/
```

The files commonly use the `.desktop` extension.

A session definition may contain information such as:

```ini
[Desktop Entry]
Name=Example Desktop
Exec=example-session
Type=Application
```

The actual `Exec` command depends on the desktop environment.

Do not create or modify session definitions unless you understand the session startup requirements.

# 🗁 Switching Between X11 and Wayland Sessions

Some desktop environments provide separate X11 and Wayland sessions.

For example, GNOME and KDE Plasma can provide different session options depending on the installed version and distribution configuration.

To identify the active display protocol:

```bash
echo "$XDG_SESSION_TYPE"
```

Possible output:

```text
wayland
```

Or:

```text
x11
```

The session selector may offer entries such as:

* GNOME.
* GNOME on Xorg.
* Plasma (Wayland).
* Plasma (X11).

The available options depend on installed packages, distribution configuration, and desktop version.

# 🗁 Logging Out and Restarting Desktop Sessions

You can log out through the desktop environment's graphical menu.

Some desktop environments also provide session-management commands, but these are not universal.

A system reboot can be performed with:

```bash
sudo reboot
```

To shut down the system:

```bash
sudo poweroff
```

A reboot is often the simplest way to ensure that display manager and system-level configuration changes are applied.

# 🗁 Installing Multiple Desktop Environments

Linux supports installing multiple desktop environments on one operating system.

For example, a system may contain:

* GNOME.
* KDE Plasma.
* Xfce.
* Cinnamon.

The user can select an available session at login.

However, installing multiple environments may introduce additional packages and configuration files.

Potential consequences include:

* Duplicate applications.
* Multiple file managers.
* Different default themes.
* Different settings applications.
* Additional background services.
* Larger disk usage.
* More complicated application associations.

These issues are usually manageable, but they can make a system less consistent.

For experimentation, separate virtual machines are often easier to maintain.

# 🗁 Check Installed Desktop Packages

On Debian-based systems, you can inspect installed desktop-related packages.

For example:

```bash
dpkg -l | grep -Ei 'gnome|plasma|xfce|cinnamon|mate|lxqt|budgie|cosmic'
```

List installed desktop session definitions:

```bash
find /usr/share/xsessions /usr/share/wayland-sessions \
  -maxdepth 1 -type f -name '*.desktop' 2>/dev/null
```

Check installed package sizes:

```bash
dpkg-query -W -f='${Installed-Size}\t${Package}\n' \
  | sort -n \
  | tail -20
```

These commands help identify installed components and packages, but package names alone do not always reveal whether a complete desktop environment is installed.

# 🗁 Removing a Desktop Environment

Removing a desktop environment requires care because its packages may be shared with other desktop environments or applications.

For example, KDE applications can be used under GNOME, and GTK applications can be used under KDE Plasma.

Removing an entire desktop package collection may unintentionally remove applications you still need.

Before removing anything, inspect the package collection and its dependencies.

For example:

```bash
apt show xfce4
apt-cache depends xfce4
```

Simulate a removal before applying it:

```bash
sudo apt -s remove xfce4
```

The `-s` option simulates the operation without changing the installed packages.

Review the proposed changes carefully.

If the simulation is appropriate, perform the removal:

```bash
sudo apt remove xfce4
```

This removes the specified package but does not necessarily remove every related component.

# 🗁 Understanding Remove, Purge, and Autoremove

APT provides several package removal operations.

**Remove**

```bash
sudo apt remove package-name
```

Removes the package while generally retaining its system-wide configuration files.

**Purge**

```bash
sudo apt purge package-name
```

Removes the package and its package-managed configuration files.

**Autoremove**

```bash
sudo apt autoremove
```

Removes packages that APT considers automatically installed and no longer required.

Before running `autoremove`, review the proposed package list.

Do not assume every package marked as unnecessary is something you no longer need. Package dependency changes and manually installed applications may affect APT's decisions.

# 🗁 Restoring the Previous Desktop Environment

If you install another desktop environment and want to return to your previous one:

1. Log out.
2. Open the session selector.
3. Select the previous desktop environment.
4. Log in again.

If the previous session is missing, inspect its session definition files and installed packages.

On Ubuntu, you can inspect the GNOME session package:

```bash
apt policy gnome-session
```

If necessary, reinstall the appropriate package:

```bash
sudo apt install --reinstall gnome-session
```

The exact recovery package depends on the Ubuntu release and the desktop components originally installed.

# 🗁 Troubleshooting Desktop Environment Problems

Desktop installation and session switching can sometimes introduce configuration or compatibility problems.

**Desktop environment does not appear on the login screen**

Check the session definition directories:

```bash
ls /usr/share/xsessions/
ls /usr/share/wayland-sessions/
```

Verify that the required desktop session packages are installed.

**Graphical login returns to the login screen**

Possible causes include:

* Missing desktop session components.
* Incorrect session startup configuration.
* Permission problems.
* Graphics driver issues.
* Broken user configuration.

Inspect system logs:

```bash
journalctl -b -p warning
```

Inspect the display manager service:

```bash
systemctl status display-manager
```

**Display manager does not start**

Check its service logs:

```bash
journalctl -u display-manager -b
```

The service may have a more specific name, such as `gdm3`, `sddm`, or `lightdm`.

**Desktop session starts with missing panels or applications**

Check whether the required desktop components are installed and whether the session is starting correctly.

Inspect user-session logs:

```bash
journalctl --user -b
```

**Incorrect desktop session is selected by default**

Log out and select the desired session from the login screen.

The method used to save the default session depends on the display manager.

# 🗁 Best Practices

Follow these practices when installing and switching desktop environments:

1. Identify your Linux distribution and release before installation.
2. Use official distribution repositories whenever possible.
3. Check package availability before installing.
4. Review recommended packages and dependencies.
5. Understand the role of the display manager.
6. Avoid installing several complete desktop environments without a clear reason.
7. Test unfamiliar desktop environments in virtual machines.
8. Keep a record of package installation and removal operations.
9. Simulate package removals before applying them.
10. Avoid deleting shared desktop libraries and configuration files manually.
11. Keep graphics drivers and desktop packages compatible.
12. Verify the selected session after logging in.

# 🗁 Practical Lab

Use an Ubuntu test installation or virtual machine to practice desktop environment management.

**Lab: Install Xfce alongside GNOME**

Update APT:

```bash
sudo apt update
```

Install Xfce:

```bash
sudo apt install xfce4
```

Log out and select the Xfce session from the login screen.

After logging in, identify the active session:

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
```

**Lab: Compare GNOME and Xfce**

Perform the same tasks in both environments:

1. Open a terminal.
2. Open a browser.
3. Open the file manager.
4. Switch between applications.
5. Test workspace behavior.
6. Compare panel customization.
7. Observe memory and CPU usage.

Record the differences.

**Lab: Inspect session definitions**

```bash
ls -l /usr/share/xsessions/
ls -l /usr/share/wayland-sessions/
```

Identify which desktop sessions are available.

**Lab: Simulate desktop removal**

Before removing Xfce, simulate the package operation:

```bash
sudo apt -s remove xfce4
```

Inspect the proposed changes and identify any packages that might affect other applications.

# 🗁 Knowledge Check

1. What is the purpose of a display manager?
2. What is the difference between a display manager and a desktop environment?
3. Which command updates the APT package index?
4. How can you inspect available desktop environment packages?
5. What is the purpose of `/usr/share/xsessions/`?
6. Where are Wayland session definitions commonly stored?
7. How do you select another desktop environment from the login screen?
8. What is the difference between `apt remove` and `apt purge`?
9. Why should you simulate package removal before applying it?
10. Why can installing multiple desktop environments create duplicate applications and settings?
11. How can you identify whether the current session uses X11 or Wayland?
12. Why are virtual machines useful for testing desktop environments?

# 🗁 Key Takeaways

* Linux allows multiple desktop environments to coexist.
* APT can install desktop environment packages on Debian-based distributions.
* Package names and installation procedures vary by distribution and release.
* Display managers provide graphical login and session management.
* Desktop sessions are commonly defined in X11 or Wayland session directories.
* Users can switch desktop environments from the login screen.
* Installing multiple desktop environments may introduce duplicate applications and configuration differences.
* Package removal should be reviewed carefully to avoid removing shared dependencies.
* Virtual machines provide a convenient environment for desktop testing.
* Always use distribution-specific installation documentation.

# 🗁 Further Reading

* [Ubuntu Documentation](https://help.ubuntu.com/)
* [Ubuntu Packages](https://packages.ubuntu.com/)
* [APT Documentation](https://manpages.ubuntu.com/manpages/man8/apt.8.html)
* [Debian Administrator's Handbook](https://www.debian.org/doc/manuals/debian-handbook/)
* [GNOME Documentation](https://help.gnome.org/)
* [KDE Documentation](https://docs.kde.org/)
* [Xfce Documentation](https://docs.xfce.org/)
* [COSMIC Desktop](https://system76.com/cosmic/)
