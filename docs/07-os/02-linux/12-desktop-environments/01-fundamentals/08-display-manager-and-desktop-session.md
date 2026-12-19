# Display Manager and Desktop Session

A Linux graphical environment requires more than a display server or compositor. It also needs a mechanism to authenticate users, start graphical sessions, initialize desktop components, and manage login and logout operations.

Two important concepts in this process are the **display manager** and the **desktop session**.

A display manager provides the graphical login interface and starts the selected desktop session. A desktop session is the collection of processes and services that create the user's graphical working environment.

# 🗁 What Is a Display Manager?

A **display manager** is a system service responsible for managing graphical user logins.

It normally starts during the system boot process and provides a graphical login screen.

Its responsibilities include:

* Displaying the login screen.
* Authenticating users through the system authentication stack.
* Listing available desktop sessions.
* Starting the selected graphical session.
* Managing graphical login and logout.
* Supporting multiple user sessions, depending on the implementation.

A display manager is also known as a login manager or graphical login manager.

# 🗁 How a Display Manager Works

A typical graphical login process follows this sequence:

```mermaid
flowchart TD
    A["Computer Starts"] --> B["Linux Kernel"]
    B --> C["systemd Initialization"]
    C --> D["Display Manager Starts"]
    D --> E["Graphical Login Screen"]
    E --> F["User Authentication"]
    F --> G["Select Desktop Session"]
    G --> H["Start Desktop Session"]
    H --> I["Desktop Environment Ready"]
```

The display manager coordinates the login process and launches the selected graphical session.

The exact startup sequence varies depending on the distribution, display manager, and desktop environment.

# 🗁 Popular Linux Display Managers

Several display managers are commonly used across Linux distributions.

| Display Manager | Common Association | Description |
|---|---|---|
| GDM | GNOME | GNOME's display manager |
| SDDM | KDE Plasma | Qt-based display manager |
| LightDM | Xfce, Ubuntu flavors | Lightweight and configurable |
| LXDM | LXDE | Lightweight display manager |
| greetd | Various compositors | Flexible login manager with configurable greeters |

# 🗁 GDM — GNOME Display Manager

**GDM (GNOME Display Manager)** is the graphical login manager used by GNOME. It provides the graphical login screen, authenticates users, and starts their selected desktop session.

### 🖆 GDM Architecture

```mermaid
flowchart TD
    A["Computer Starts"] --> B["Linux Kernel"]
    B --> C["systemd"]
    C --> D["GDM Service"]
    D --> E["Graphical Login Screen"]

    E --> F["User Enters Credentials"]
    F --> G["Authentication via PAM"]

    G -->|Successful| H["Start User Session"]
    G -->|Failed| I["Show Login Error"]

    I --> E

    H --> J["GNOME Session"]
    J --> K["GNOME Shell"]
    K --> L["Desktop Environment"]

    style D fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style E fill:#dcfce7,stroke:#16a34a,color:#14532d
    style H fill:#fef3c7,stroke:#d97706,color:#78350f
```

### 🖆 GDM Login Workflow

```mermaid
sequenceDiagram
    participant OS as Linux OS
    participant GDM as GDM
    participant PAM as PAM Authentication
    participant User as User
    participant GNOME as GNOME Session

    OS->>GDM: Start GDM service
    GDM->>User: Display graphical login screen
    User->>GDM: Enter username and password
    GDM->>PAM: Authenticate credentials

    alt Authentication successful
        PAM-->>GDM: Authentication accepted
        GDM->>GNOME: Start user session
        GNOME-->>User: Display GNOME desktop
    else Authentication failed
        PAM-->>GDM: Authentication rejected
        GDM-->>User: Display login error
    end
```

### 🖆 Main Components

| Component      | Responsibility                                         |
| -------------- | ------------------------------------------------------ |
| GDM            | Manages the graphical login screen                     |
| PAM            | Handles authentication                                 |
| systemd        | Starts and manages the GDM service                     |
| GNOME Session  | Starts the user's desktop session                      |
| GNOME Shell    | Provides the desktop interface                         |
| Wayland / Xorg | Display server protocols used by the graphical session |

### 🖆 Useful GDM Commands

Check GDM service status:

```bash
systemctl status gdm3
```

Restart GDM:

```bash
sudo systemctl restart gdm3
```

Enable GDM at startup:

```bash
sudo systemctl enable gdm3
```

Check the default graphical target:

```bash
systemctl get-default
```

View GDM logs:

```bash
journalctl -u gdm3
```

### 🖆 GDM vs GNOME Shell

| GDM                             | GNOME Shell                           |
| ------------------------------- | ------------------------------------- |
| Handles graphical login         | Provides the desktop interface        |
| Authenticates users through PAM | Manages windows, panels and overview  |
| Starts desktop sessions         | Runs inside an active desktop session |
| Runs before user login          | Runs after the session starts         |

**GDM is the login manager, not the desktop environment.** It gets the user into a graphical session; GNOME Shell provides the desktop experience after login.

# 🗁 SDDM — Simple Desktop Display Manager

**SDDM (Simple Desktop Display Manager)** is a modern graphical display manager commonly associated with KDE Plasma.

**SDDM** is a modern display manager commonly associated with KDE Plasma.

### 🖆 SDDM Architecture

```mermaid
flowchart TD
    A["Linux System Startup"] --> B["systemd"]
    B --> C["SDDM Service"]
    C --> D["Graphical Login Screen"]
    D --> E["User Authentication"]
    E --> F["Desktop Session Selection"]
    F --> G["Start Selected Session"]
    G --> H["KDE Plasma or Another Desktop"]

    style C fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style D fill:#dcfce7,stroke:#16a34a,color:#14532d
    style H fill:#fef3c7,stroke:#d97706,color:#78350f
```

Features include:

* Qt-based architecture.
* Customizable login themes.
* Desktop session selection.
* Support for Wayland and X11 sessions, depending on configuration.
* Integration with KDE Plasma.

Check its service status:

```bash
systemctl status sddm
```

# 🗁 LightDM — Light Display Manager

**LightDM (Light Display Manager)** is a lightweight and flexible graphical display manager used by several desktop environments and Linux distributions.

It is used by several desktop environments and Linux distributions.

```mermaid
flowchart TD
    A["Linux System Startup"] --> B["systemd"]
    B --> C["LightDM Service"]
    C --> D["Greeter Interface"]
    D --> E["User Authentication"]
    E --> F["Desktop Session Selection"]
    F --> G["Start Selected Session"]
    G --> H["Desktop Environment"]

    C --> I["Greeter Implementation"]
    I --> D

    style C fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style D fill:#dcfce7,stroke:#16a34a,color:#14532d
    style H fill:#fef3c7,stroke:#d97706,color:#78350f
```

Features include:

* Lightweight design.
* Multiple greeter implementations.
* Session selection.
* Customizable login interface.
* Support for different graphical display technologies through appropriate integration.

Check its service status:

```bash
systemctl status lightdm
```

# 🗁 Display Manager vs Display Server

These components have different responsibilities.

| Component | Responsibility |
|---|---|
| Display Manager | Provides graphical login and starts user sessions |
| Display Server | Provides graphical display services and input handling |
| Wayland Compositor | Manages Wayland graphical sessions, windows, and display output |
| Window Manager | Controls window placement, focus, and behavior |
| Desktop Environment | Provides the complete graphical desktop experience |

For example, a GNOME system can use:

* GDM as its display manager.
* Mutter as its Wayland compositor.
* GNOME Shell as its desktop shell.

These components cooperate but are not interchangeable.

# 🗁 What Is a Desktop Session?

A **desktop session** is the collection of graphical processes and supporting services started after a user successfully logs in.

It provides the environment in which the user interacts with graphical applications.

A desktop session may include:

* Desktop shell.
* Window manager or compositor.
* Panel and dock.
* File manager integration.
* Desktop settings services.
* Notification service.
* Clipboard management.
* Background services.
* Session-specific environment variables.

For example, a GNOME desktop session typically starts GNOME Shell and its supporting services.

# 🗁 Desktop Session Components

A simplified desktop session can be represented as:

```mermaid
flowchart TD
    A["Display Manager"] --> B["User Authentication"]
    B --> C["Session Startup"]
    C --> D["Desktop Environment"]
    D --> E["Desktop Shell"]
    D --> F["Window Manager / Compositor"]
    D --> G["Desktop Services"]
    E --> H["Panels and Application Launcher"]
    F --> I["Window Management and Rendering"]
    G --> J["Notifications and Settings"]
    H --> K["Graphical Applications"]
    I --> K
    J --> K
```

The exact architecture differs between desktop environments.

# 🗁 X11 and Wayland Desktop Sessions

A desktop environment may provide different session types.

For example:

| Session | Display Technology |
|---|---|
| GNOME on Wayland | Wayland |
| GNOME on Xorg | X11 |
| KDE Plasma (Wayland) | Wayland |
| KDE Plasma (X11) | X11 |

The availability of these sessions depends on installed packages and desktop environment versions.

You can identify your active session using:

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

# 🗁 Session Startup Process

After successful authentication, the display manager starts the selected desktop session.

A simplified startup sequence is:

1. The display manager authenticates the user.
2. It identifies the selected desktop session.
3. It initializes the user's graphical session.
4. It starts the desktop environment.
5. The desktop shell and compositor become available.
6. Supporting services start.
7. The desktop becomes ready for interaction.

The session may also initialize environment variables, user services, and desktop-specific startup applications.

# 🗁 Session Definition Files

Linux desktop sessions are commonly described using `.desktop` files.

These files are usually stored in:

```text
/usr/share/xsessions/
/usr/share/wayland-sessions/
```

The first directory commonly contains X11 session definitions.

The second commonly contains Wayland session definitions.

Inspect available X11 sessions:

```bash
ls -l /usr/share/xsessions/
```

Inspect available Wayland sessions:

```bash
ls -l /usr/share/wayland-sessions/
```

Example session files might include:

```text
gnome.desktop
ubuntu.desktop
plasma.desktop
```

The exact filenames depend on the installed desktop environments.

A session definition may contain entries such as:

```ini
[Desktop Entry]
Name=Example Desktop
Comment=Example graphical session
Exec=example-session
Type=Application
```

The `Exec` entry identifies the command used to start the session.

Session files can contain additional metadata and environment settings.

# 🗁 Identify the Current Desktop Environment

Use the following commands to inspect the active desktop environment.

Check the desktop environment identifier:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Check the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Check the session name:

```bash
echo "$DESKTOP_SESSION"
```

Inspect all related environment variables:

```bash
env | grep -E '^(XDG|DESKTOP|GNOME|KDE|WAYLAND|DISPLAY)'
```

These variables provide useful diagnostic information, although their exact values depend on the desktop environment.

# 🗁 Identify the Display Manager

Check the configured display manager:

```bash
cat /etc/X11/default-display-manager
```

Example output:

```text
/usr/sbin/gdm3
```

You can also inspect the display manager service:

```bash
systemctl status display-manager
```

The `display-manager` unit is commonly an alias pointing to the configured display manager service.

Inspect the service link:

```bash
readlink -f /etc/systemd/system/display-manager.service
```

# 🗁 Manage the Display Manager with systemd

Display managers are generally managed as system services.

Check the active display manager:

```bash
systemctl status display-manager
```

Start it:

```bash
sudo systemctl start display-manager
```

Stop it:

```bash
sudo systemctl stop display-manager
```

Restart it:

```bash
sudo systemctl restart display-manager
```

Enable it during system startup:

```bash
sudo systemctl enable display-manager
```

Disable automatic startup:

```bash
sudo systemctl disable display-manager
```

Stopping or restarting a display manager normally terminates graphical sessions managed by it. Save your work before performing these operations.

# 🗁 Change the Default Display Manager on Ubuntu

Ubuntu may have multiple display managers installed.

You can select the default display manager using:

```bash
sudo dpkg-reconfigure gdm3
```

If the selection interface appears, choose the desired installed display manager.

Alternatively, select another installed display manager:

```bash
sudo dpkg-reconfigure lightdm
```

The selected display manager must be installed and properly configured.

After changing the selection, reboot or restart the relevant service when appropriate.

# 🗁 Install a Display Manager

On Ubuntu-based distributions, available packages can be installed using APT.

Install GDM:

```bash
sudo apt update
sudo apt install gdm3
```

Install SDDM:

```bash
sudo apt install sddm
```

Install LightDM:

```bash
sudo apt install lightdm
```

During installation, the package configuration may ask which display manager should be the default.

Installing another display manager does not necessarily mean that you should switch immediately. Confirm desktop compatibility and session availability first.

# 🗁 Troubleshooting Display Manager Problems

**Graphical login screen does not appear**

Check the display manager:

```bash
systemctl status display-manager
```

Inspect recent service logs:

```bash
journalctl -u display-manager -b
```

**Display manager fails to start**

Inspect the service logs:

```bash
journalctl -u gdm3 -b --no-pager
```

Replace `gdm3` with the actual service name when using another display manager.

Check available disk space:

```bash
df -h
```

Check system errors:

```bash
systemctl --failed
```

**Desktop session returns to the login screen**

Possible causes include:

* Desktop session startup failure.
* Incorrect session configuration.
* Graphics driver problems.
* Missing desktop packages.
* User configuration errors.
* Insufficient disk space.

Inspect the current boot logs:

```bash
journalctl -b -p err
```

Inspect the user's session logs:

```bash
journalctl --user -b
```

**Expected session is missing from the login screen**

Inspect the session directories:

```bash
ls -la /usr/share/xsessions/
ls -la /usr/share/wayland-sessions/
```

Check whether the required desktop session packages are installed.

**Display manager works but the desktop is broken**

The display manager and desktop session are separate components. A successful login screen does not guarantee that the selected desktop environment can start correctly.

Inspect the session logs and relevant desktop services.

# 🗁 Practical Exercises

**Exercise: Identify your display manager**

Run:

```bash
cat /etc/X11/default-display-manager
systemctl status display-manager
```

Record the display manager name and its current status.

**Exercise: Inspect available desktop sessions**

Run:

```bash
ls -l /usr/share/xsessions/
ls -l /usr/share/wayland-sessions/
```

Identify the available X11 and Wayland session definitions.

**Exercise: Inspect your active desktop session**

Run:

```bash
printf "Desktop: %s\n" "$XDG_CURRENT_DESKTOP"
printf "Session: %s\n" "$XDG_SESSION_TYPE"
printf "Session Name: %s\n" "$DESKTOP_SESSION"
```

Record the results.

**Exercise: Inspect display manager logs**

Run:

```bash
journalctl -u display-manager -b --no-pager
```

Identify when the display manager started and check for errors.

**Exercise: Explore desktop session definitions**

Inspect a session file:

```bash
cat /usr/share/wayland-sessions/gnome.desktop
```

The filename may differ depending on your installed desktop environment.

Identify its name, description, and startup command.

# 🗁 Knowledge Check

1. What is a display manager?
2. What responsibilities does GDM perform?
3. What is a desktop session?
4. How does a display manager start a desktop session?
5. What is the difference between a display manager and a display server?
6. Where are X11 session definition files stored?
7. Where are Wayland session definition files stored?
8. Which environment variable identifies the current session type?
9. How can you inspect the configured display manager?
10. Which command displays the display manager's logs?

# 🗁 Key Takeaways

* A display manager provides the graphical login interface.
* GDM, SDDM, and LightDM are popular Linux display managers.
* A desktop session is the graphical environment started after user authentication.
* A desktop session includes the shell, compositor or window manager, and supporting services.
* X11 and Wayland sessions can be provided by the same desktop environment.
* Session definitions are commonly stored in `/usr/share/xsessions/` and `/usr/share/wayland-sessions/`.
* systemd manages display manager services on many modern Linux distributions.
* Display manager problems and desktop session problems should be diagnosed separately.

# 🗁 Further Reading

* [GNOME Display Manager](https://help.gnome.org/admin/gdm/)
* [systemd Documentation](https://systemd.io/)
* [Freedesktop.org Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry-spec/latest/)
* [LightDM Documentation](https://github.com/canonical/lightdm)
* [SDDM Documentation](https://github.com/sddm/sddm)
* [Arch Linux Display Manager Documentation](https://wiki.archlinux.org/title/Display_manager)
