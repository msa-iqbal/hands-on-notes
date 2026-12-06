# Linux Shortcuts

Linux keyboard shortcuts help users navigate desktop environments, manage windows, control applications, operate terminals, administer systems, and work efficiently without relying entirely on a mouse.

This reference covers common Linux keyboard shortcuts for GNOME, KDE Plasma, terminal emulators, Bash, Zsh, file managers, screenshots, accessibility, and system administration.

Linux shortcuts vary depending on the distribution, desktop environment, window manager, terminal emulator, shell, and customized keyboard settings.

# 🗁 Keyboard Shortcut Notation

| Notation | Description |
|---|---|
| `Super` | Windows or Command key, usually displaying the Windows logo |
| `Ctrl` | Control key |
| `Alt` | Alternate key |
| `Shift` | Shift key |
| `Tab` | Tab key |
| `Esc` | Escape key |
| `Enter` | Enter key |
| `Backspace` | Delete character before cursor |
| `Delete` | Delete character after cursor |
| `F1–F12` | Function keys |
| `Super + A` | Press Super and A together |
| `Ctrl + Shift + T` | Press all three keys together |

**Important terminology:**

* `Super` is commonly the Windows logo key on PC keyboards.
* `Meta` is sometimes used as another name for the Super key.
* `Mod4` is commonly used to represent Super in X11 window-manager configurations.
* `Mod1` commonly represents Alt.
* Terminal shortcuts may differ between GNOME Terminal, Konsole, Xfce Terminal, Tilix, Alacritty, and other terminal applications.

# 🗁 General Linux Desktop Shortcuts

These shortcuts are common in GNOME-based desktop environments, including Ubuntu's default GNOME session.

| Action | Shortcut |
|---|---|
| Open Activities Overview | `Super` |
| Open application grid | `Super + A` |
| Open application search | `Super` |
| Open application menu | `Super + A` |
| Open terminal | `Ctrl + Alt + T` |
| Lock screen | `Super + L` |
| Show desktop | `Super + D` |
| Open Settings | `Super`, then search Settings |
| Switch applications | `Alt + Tab` |
| Switch applications backward | `Alt + Shift + Tab` |
| Switch windows of current application | `Alt + \`` |
| Open Run Command dialog | `Alt + F2` in supported GNOME versions |
| Take screenshot | `PrtScn` |
| Capture selected area | `Shift + PrtScn` in supported versions |
| Capture active window | `Alt + PrtScn` in supported versions |
| Open screenshot interface | `PrtScn` in recent GNOME versions |

# 🗁 Window Management Shortcuts

Manage application windows using keyboard combinations.

| Action | Shortcut |
|---|---|
| Switch between applications | `Alt + Tab` |
| Switch applications backward | `Alt + Shift + Tab` |
| Switch windows of current application | `Alt + \`` |
| Close active window | `Alt + F4` |
| Maximize current window | `Super + Up` in supported GNOME configurations |
| Restore or unmaximize window | `Super + Down` in supported GNOME configurations |
| Tile window left | `Super + Left` |
| Tile window right | `Super + Right` |
| Minimize current window | `Super + H` in supported configurations |
| Move window | `Alt + F7` in supported GNOME configurations |
| Resize window | `Alt + F8` in supported GNOME configurations |
| Move window to another workspace | `Shift + Super + Page Up/Down` in supported configurations |

**Common window-management workflow:**

```text
Alt + Tab        Switch application
Alt + F4         Close active window
Super + Left     Tile window left
Super + Right    Tile window right
Super + Up       Maximize window
```

# 🗁 Workspace and Virtual Desktop Shortcuts

Linux desktop environments use workspaces to organize applications into separate virtual desktops.

| Action | GNOME | KDE Plasma |
|---|---|---|
| Open workspace overview | `Super` | `Ctrl + F8` in common configurations |
| Switch to next workspace | `Ctrl + Alt + Down` | `Ctrl + F2` in some configurations |
| Switch to previous workspace | `Ctrl + Alt + Up` | `Ctrl + F1` in some configurations |
| Move window to next workspace | `Shift + Ctrl + Alt + Down` | Configurable |
| Move window to previous workspace | `Shift + Ctrl + Alt + Up` | Configurable |
| Switch to workspace 1 | Configurable | Configurable |
| Switch to workspace 2 | Configurable | Configurable |

**Workspace organization example:**

```mermaid
flowchart TD
    A[Linux Desktop] --> B[Workspace 1: Development]
    A --> C[Workspace 2: Documentation]
    A --> D[Workspace 3: Communication]
    B --> E[IDE and Terminal]
    C --> F[Browser and Notes]
    D --> G[Email and Meetings]
```

# 🗁 GNOME Shortcuts

GNOME is the default desktop environment for several Linux distributions, including Ubuntu and Fedora Workstation.

| Action | Shortcut |
|---|---|
| Open Activities Overview | `Super` |
| Open application grid | `Super + A` |
| Open terminal | `Ctrl + Alt + T` |
| Lock screen | `Super + L` |
| Show desktop | `Super + D` |
| Switch applications | `Alt + Tab` |
| Switch windows of current application | `Alt + \`` |
| Open Run Command | `Alt + F2` |
| Open screenshot interface | `PrtScn` |
| Switch workspace | `Ctrl + Alt + Up/Down` in default-style configurations |
| Open accessibility options | Search Accessibility in Settings |
| Open GNOME Settings | Search Settings from Activities |

GNOME keyboard shortcuts can be customized through:

```text
Settings
   |
   v
Keyboard
   |
   v
View and Customize Shortcuts
```

# 🗁 KDE Plasma Shortcuts

KDE Plasma provides extensive keyboard customization and window-management features.

| Action | Shortcut |
|---|---|
| Open application launcher | `Alt + F1` in common configurations |
| Open KRunner | `Alt + Space` or `Alt + F2` |
| Switch applications | `Alt + Tab` |
| Switch applications backward | `Alt + Shift + Tab` |
| Close active window | `Alt + F4` |
| Open desktop overview | `Ctrl + F8` in common configurations |
| Lock screen | `Ctrl + Alt + L` |
| Open terminal | `Ctrl + Alt + T` when configured |
| Show desktop | Configurable |
| Tile window left or right | Configurable |
| Minimize active window | `Alt + F9` in common configurations |
| Maximize active window | `Alt + F10` in common configurations |

KDE shortcuts can be customized through:

```text
System Settings
   |
   v
Keyboard
   |
   v
Shortcuts
```

# 🗁 Xfce Desktop Shortcuts

Xfce is a lightweight desktop environment commonly used on Xubuntu and other Linux distributions.

| Action | Shortcut |
|---|---|
| Open application finder | `Alt + F3` |
| Open Run dialog | `Alt + F2` |
| Open terminal | `Ctrl + Alt + T` when configured |
| Close active window | `Alt + F4` |
| Switch applications | `Alt + Tab` |
| Lock screen | `Ctrl + Alt + L` when configured |
| Show desktop | `Ctrl + Alt + D` in common configurations |
| Switch workspace | `Ctrl + Alt + Left/Right` in common configurations |
| Move window to another workspace | Configurable |
| Maximize window | `Alt + F10` in common configurations |

Xfce shortcuts can be customized through:

```text
Settings Manager
   |
   v
Keyboard
   |
   v
Application Shortcuts
```

# 🗁 Terminal Emulator Shortcuts

Terminal emulators provide shortcuts for managing terminal windows, tabs, and text.

The following shortcuts are common in GNOME Terminal and several other terminal applications.

| Action | Shortcut |
|---|---|
| Open new terminal window | `Ctrl + Shift + N` |
| Open new terminal tab | `Ctrl + Shift + T` |
| Close current terminal tab | `Ctrl + Shift + W` |
| Close terminal window | `Ctrl + Shift + Q` in GNOME Terminal |
| Switch to next tab | `Ctrl + Page Down` |
| Switch to previous tab | `Ctrl + Page Up` |
| Switch to tab 1–9 | `Alt + 1` to `Alt + 9` in supported terminals |
| Copy selected text | `Ctrl + Shift + C` |
| Paste text | `Ctrl + Shift + V` |
| Find text | `Ctrl + Shift + F` in GNOME Terminal |
| Zoom in | `Ctrl + +` |
| Zoom out | `Ctrl + -` |
| Reset zoom | `Ctrl + 0` |
| Clear terminal screen | `Ctrl + L` |
| Interrupt running command | `Ctrl + C` |
| Suspend foreground process | `Ctrl + Z` |
| End terminal input | `Ctrl + D` |
| Scroll up | `Shift + Page Up` |
| Scroll down | `Shift + Page Down` |

**Important:** `Ctrl + C` copies selected text in many graphical applications, but in a terminal it normally sends an interrupt signal to the foreground process. Use `Ctrl + Shift + C` to copy selected text in terminals that follow the common GNOME Terminal convention.

# 🗁 Bash and Zsh Keyboard Shortcuts

Bash and Zsh provide line-editing shortcuts through their Readline-compatible or ZLE editing interfaces.

These shortcuts work in many Linux terminal environments.

| Action | Shortcut |
|---|---|
| Move cursor to beginning of line | `Ctrl + A` |
| Move cursor to end of line | `Ctrl + E` |
| Move cursor one character left | `Ctrl + B` |
| Move cursor one character right | `Ctrl + F` |
| Move cursor one word left | `Alt + B` |
| Move cursor one word right | `Alt + F` |
| Delete previous character | `Backspace` |
| Delete next character | `Ctrl + D` |
| Delete previous word | `Ctrl + W` |
| Delete from cursor to line beginning | `Ctrl + U` |
| Delete from cursor to line end | `Ctrl + K` |
| Clear screen | `Ctrl + L` |
| Search command history | `Ctrl + R` |
| Navigate command history backward | `Ctrl + P` or `Up` |
| Navigate command history forward | `Ctrl + N` or `Down` |
| Execute current command | `Enter` |
| Suspend foreground process | `Ctrl + Z` |
| Interrupt current command | `Ctrl + C` |
| Complete command or filename | `Tab` |
| Undo previous line-editing action | `Ctrl + _` in Readline-compatible editing |
| Transpose characters | `Ctrl + T` |
| Transpose words | `Alt + T` |

**Command editing example:**

```bash
# Type a long command
sudo apt install nginx

# Move to the beginning of the line
# Press Ctrl + A

# Move forward one word
# Press Alt + F

# Delete text to the end
# Press Ctrl + K
```

# 🗁 Command History Shortcuts

Command history allows users to reuse previously executed commands.

| Action | Shortcut or Command |
|---|---|
| Previous command | `Up` or `Ctrl + P` |
| Next command | `Down` or `Ctrl + N` |
| Search history backward | `Ctrl + R` |
| Search history forward | `Ctrl + S` in supported terminal configurations |
| Execute previous command | `!!` |
| Execute command by history number | `!number` |
| Execute previous command beginning with text | `!text` |
| Display command history | `history` |
| Display last 20 commands | `history 20` |
| Repeat previous command with sudo | `sudo !!` |

**Example:**

```bash
# Display command history
history

# Execute the previous command
!!

# Execute a command from history
!125

# Repeat the previous command with sudo
sudo !!
```

# 🗁 File Manager Shortcuts

File managers such as Nautilus, Dolphin, and Thunar provide shortcuts for file and folder management.

| Action | GNOME Files (Nautilus) | KDE Dolphin |
|---|---|---|
| Open new window | `Ctrl + N` | `Ctrl + N` |
| Open new tab | `Ctrl + T` | `Ctrl + T` |
| Close tab | `Ctrl + W` | `Ctrl + W` |
| Copy | `Ctrl + C` | `Ctrl + C` |
| Cut | `Ctrl + X` | `Ctrl + X` |
| Paste | `Ctrl + V` | `Ctrl + V` |
| Select all | `Ctrl + A` | `Ctrl + A` |
| Rename selected item | `F2` | `F2` |
| Delete selected item | `Delete` | `Delete` |
| Permanently delete | `Shift + Delete` | `Shift + Delete` |
| Create new folder | `Ctrl + Shift + N` | `F10` in common configurations |
| Search files | `Ctrl + F` | `Ctrl + F` |
| Show hidden files | `Ctrl + H` | `Alt + .` |
| Go to Home folder | `Alt + Home` | `Alt + Home` |
| Go to parent folder | `Alt + Up` | `Alt + Up` |
| Open selected item | `Enter` | `Enter` |
| Open terminal in current folder | Extension or context menu | `F4` in supported configurations |

Some actions and key bindings vary by application version and installed extensions.

# 🗁 Screenshot and Screen Recording Shortcuts

Screenshot shortcuts depend on the desktop environment and installed screenshot utility.

| Action | GNOME | KDE Plasma |
|---|---|---|
| Capture entire screen | `PrtScn` | `PrtScn` |
| Capture active window | Screenshot interface | Screenshot interface |
| Capture selected area | Screenshot interface | Screenshot interface |
| Open screenshot tool | `PrtScn` | `PrtScn` |
| Capture screenshot to clipboard | Interface option | Interface option |
| Record screen | Built-in screen recording where supported | Spectacle features depend on version |

**GNOME screenshot workflow:**

```text
PrtScn
   |
   v
Screenshot interface
   |
   +---- Entire screen
   |
   +---- Current window
   |
   +---- Selected area
   |
   v
Capture screenshot
```

**KDE Spectacle:**

Spectacle provides screenshot capture, annotation, and save-location options. Its available shortcuts depend on the installed Plasma version and global shortcut configuration.

# 🗁 Linux System and Administrative Shortcuts

These shortcuts and commands are useful for system administration and troubleshooting.

| Action | Shortcut or Command |
|---|---|
| Open terminal | `Ctrl + Alt + T` when configured |
| Open application finder | Desktop-specific |
| Open system monitor | Search System Monitor |
| Open file manager | `Super + E` when configured |
| Lock screen | `Super + L` when configured |
| Open run dialog | `Alt + F2` in GNOME |
| Switch user | Desktop-specific |
| Open system settings | Search Settings |
| Restart desktop shell | Version and desktop-specific |
| Switch to virtual console | `Ctrl + Alt + F3` or another available TTY |
| Return to graphical session | Often `Ctrl + Alt + F2` or `Ctrl + Alt + F1`, depending on distribution and session |

**Virtual console example:**

```text
Ctrl + Alt + F3
       |
       v
Text-based login screen
       |
       v
Enter username and password
       |
       v
Run administrative commands
       |
       v
Return to graphical session
```

TTY numbering varies by distribution, display manager, and graphical session.

# 🗁 Linux Terminal Command Shortcuts

The following commands provide quick access to common system utilities.

| Command | Purpose |
|---|---|
| `clear` | Clear terminal display |
| `history` | Show command history |
| `pwd` | Display current directory |
| `ls -la` | List all files and details |
| `cd ..` | Move to parent directory |
| `cd ~` | Move to home directory |
| `whoami` | Display current username |
| `uname -a` | Display kernel and system information |
| `hostnamectl` | Display or manage hostname information |
| `ip addr` | Display network interfaces and addresses |
| `ip route` | Display routing table |
| `df -h` | Display filesystem disk usage |
| `du -sh .` | Display current directory size |
| `free -h` | Display memory usage |
| `uptime` | Display system uptime |
| `top` | Monitor processes |
| `htop` | Interactive process monitor, if installed |
| `ps aux` | List running processes |
| `systemctl status` | Display system manager status |
| `journalctl -xe` | Inspect recent system journal entries |
| `sudo !!` | Repeat previous command with elevated privileges |

# 🗁 Linux Application Launcher Shortcuts

Application launchers provide fast access to installed software.

| Desktop Environment | Shortcut | Action |
|---|---|---|
| GNOME | `Super` | Open Activities Overview |
| GNOME | `Super + A` | Open application grid |
| GNOME | `Alt + F2` | Open Run Command |
| KDE Plasma | `Alt + Space` | Open KRunner |
| KDE Plasma | `Alt + F2` | Open KRunner in common configurations |
| Xfce | `Alt + F3` | Open Application Finder |
| Cinnamon | `Super` | Open main menu in common configurations |
| MATE | `Alt + F2` | Open Run Application |

# 🗁 Accessibility Shortcuts

Linux desktop environments provide keyboard shortcuts for accessibility features.

| Action | Shortcut or Method |
|---|---|
| Open accessibility settings | Search Accessibility in desktop settings |
| Enable GNOME Screen Reader | `Super + Alt + S` in supported GNOME configurations |
| Toggle zoom | Configure through desktop accessibility settings |
| Open On-Screen Keyboard | Enable through accessibility settings |
| Enable Sticky Keys | Configure through accessibility settings |
| Enable Slow Keys | Configure through accessibility settings |
| Enable High Contrast | Configure through accessibility settings |
| Navigate interactive controls | `Tab` |
| Navigate backward | `Shift + Tab` |
| Activate focused control | `Enter` or `Space` |
| Open application menu | `Alt + F10` in some applications |

Accessibility shortcut behavior varies by desktop environment and version.

# 🗁 Network and Connectivity Shortcuts

These shortcuts and commands help access network configuration and troubleshoot connectivity.

| Action | Shortcut or Command |
|---|---|
| Open network settings | Search Network in Settings |
| Open Wi-Fi menu | Desktop-specific |
| Open Bluetooth settings | Search Bluetooth in Settings |
| Open terminal | `Ctrl + Alt + T` when configured |
| Display network interfaces | `ip addr` |
| Display routes | `ip route` |
| Test network connectivity | `ping example.com` |
| Display DNS configuration | `resolvectl status` where available |
| Inspect listening ports | `ss -tuln` |
| Display active network connections | `nmcli connection show` when NetworkManager is installed |
| Display Wi-Fi networks | `nmcli device wifi list` when NetworkManager is installed |
| Restart NetworkManager | `sudo systemctl restart NetworkManager` on systems using NetworkManager |

# 🗁 Developer and IT Support Shortcuts

These shortcuts are useful for software developers, system administrators, and IT support technicians.

| Action | Shortcut or Command |
|---|---|
| Open terminal | `Ctrl + Alt + T` when configured |
| Open application launcher | `Super` |
| Open file manager | `Super + E` when configured |
| Open system monitor | Search System Monitor |
| Open terminal with elevated privileges | `sudo -i` or `sudo command` |
| Open command history | `history` |
| Search command history | `Ctrl + R` |
| Inspect running processes | `ps aux` |
| Monitor processes | `top` or `htop` |
| Inspect disk space | `df -h` |
| Inspect memory | `free -h` |
| Inspect system services | `systemctl list-units --type=service` |
| Inspect system logs | `journalctl -xe` |
| Inspect network interfaces | `ip addr` |
| Inspect listening ports | `ss -tuln` |
| Inspect kernel information | `uname -r` |
| Inspect operating system information | `cat /etc/os-release` |
| Open VS Code Command Palette | `Ctrl + Shift + P` |
| Open VS Code integrated terminal | `Ctrl + backtick` |

# 🗁 Switching Between Linux Virtual Consoles

Linux provides virtual terminals (TTYs) that allow users to access text-based sessions independently of the graphical desktop.

| Action | Shortcut |
|---|---|
| Switch to TTY 1 | `Ctrl + Alt + F1` |
| Switch to TTY 2 | `Ctrl + Alt + F2` |
| Switch to TTY 3 | `Ctrl + Alt + F3` |
| Switch to TTY 4 | `Ctrl + Alt + F4` |
| Switch to TTY 5 | `Ctrl + Alt + F5` |
| Switch to TTY 6 | `Ctrl + Alt + F6` |
| Return to graphical session | Depends on distribution and active display manager |

**Example:**

```text
Ctrl + Alt + F3
       |
       v
TTY login prompt
       |
       v
Authenticate
       |
       v
Run Linux commands
       |
       v
Return to graphical session
```

On many current Linux systems, the graphical session runs on a different TTY than older distributions. Identify the active session before assuming a particular function key returns to the desktop.

# 🗁 Customizing Linux Keyboard Shortcuts

Linux desktop environments allow users to create, modify, and remove keyboard shortcuts.

**GNOME:**

```text
Settings
   |
   v
Keyboard
   |
   v
View and Customize Shortcuts
   |
   v
Custom Shortcuts
```

**KDE Plasma:**

```text
System Settings
   |
   v
Keyboard
   |
   v
Shortcuts
```

**Xfce:**

```text
Settings Manager
   |
   v
Keyboard
   |
   v
Application Shortcuts
```

**Example custom shortcut:**

| Property | Value |
|---|---|
| Name | Open Terminal |
| Command | `gnome-terminal` |
| Shortcut | `Ctrl + Alt + T` |

The terminal command should match the terminal application installed on the system.

# 🗁 Linux Productivity Tips

* Use `Super` to open the desktop's application search.
* Use `Ctrl + Alt + T` to launch a terminal when supported by the desktop configuration.
* Use `Alt + Tab` to switch between applications.
* Use `Ctrl + R` to search shell command history.
* Use `Ctrl + L` to clear the terminal display.
* Use `Ctrl + A` and `Ctrl + E` to navigate command lines.
* Use `Alt + Backspace` or `Ctrl + W` to remove previous words, depending on shell configuration.
* Use multiple workspaces to separate development, documentation, and communication.
* Use `Tab` completion to reduce typing errors.
* Configure frequently used administrative commands as shell aliases.
* Learn the shortcuts of your desktop environment rather than assuming every Linux distribution uses identical bindings.
* Use `man command` to inspect command documentation.
* Use `Ctrl + C` to interrupt a foreground command when appropriate.
* Use `Ctrl + Shift + C` and `Ctrl + Shift + V` for copy and paste in terminal emulators that use these conventions.

# 🗁 Quick Reference

| Shortcut | Action |
|---|---|
| `Super` | Activities Overview in GNOME |
| `Super + A` | Application grid |
| `Ctrl + Alt + T` | Open terminal when configured |
| `Super + L` | Lock screen in common GNOME configurations |
| `Super + D` | Show desktop in supported configurations |
| `Alt + Tab` | Switch applications |
| `Alt + F4` | Close active window |
| `Alt + F2` | Run command in GNOME |
| `Ctrl + Alt + Up/Down` | Switch workspaces in supported configurations |
| `Ctrl + Shift + T` | New terminal tab in supported terminals |
| `Ctrl + Shift + N` | New terminal window in GNOME Terminal |
| `Ctrl + Shift + C` | Copy terminal selection |
| `Ctrl + Shift + V` | Paste into terminal |
| `Ctrl + C` | Interrupt foreground command |
| `Ctrl + Z` | Suspend foreground process |
| `Ctrl + D` | End terminal input |
| `Ctrl + L` | Clear terminal screen |
| `Ctrl + A` | Move cursor to line beginning |
| `Ctrl + E` | Move cursor to line end |
| `Ctrl + R` | Search command history |
| `Ctrl + W` | Delete previous word in common shells |
| `Alt + B` | Move cursor one word backward |
| `Alt + F` | Move cursor one word forward |
| `Tab` | Complete command or filename |
| `PrtScn` | Screenshot interface or capture screen, depending on desktop |
| `Shift + PrtScn` | Selected-area screenshot in supported configurations |
| `Ctrl + Alt + F3` | Switch to TTY 3 |
| `Shift + Cmd + .` | Not a Linux shortcut; this is a macOS Finder shortcut |

# 🗁 Related Topics

* [Terminal Shortcuts](01-terminal-shortcuts.md)
* [Bash Shortcuts](02-bash-shortcuts.md)
* [Zsh Shortcuts](03-zsh-shortcuts.md)
* [Vim Shortcuts](04-vim-shortcuts.md)
* [VS Code Shortcuts](05-vscode-shortcuts.md)
* [Git Shortcuts](06-git-shortcuts.md)
* [Browser Shortcuts](07-browser-shortcuts.md)
* [Windows Shortcuts](08-windows-shortcuts.md)
* [macOS Shortcuts](09-macos-shortcuts.md)
* [Linux Commands](../01-commands/01-linux-commands.md)
