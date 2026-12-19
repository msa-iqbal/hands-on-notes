# macOS Resources

A curated collection of official documentation, applications, developer tools, command-line utilities, and troubleshooting resources for macOS.

# 🗁 Apple Official Resources

### 🖆 macOS Documentation

* [Apple Support](https://support.apple.com/mac) — Official Mac support and troubleshooting.
* [macOS User Guide](https://support.apple.com/guide/mac-help/welcome/mac) — Learn macOS features and system settings.
* [macOS What's New](https://www.apple.com/macos/) — Explore macOS features and releases.
* [Apple Platform Deployment](https://support.apple.com/guide/deployment/welcome/web) — Enterprise deployment and device management.
* [Apple Security Releases](https://support.apple.com/en-us/100100) — Security updates and release information.
* [Apple Support Downloads](https://support.apple.com/downloads) — Official software and support downloads.

### 🖆 System Administration

* [Apple Platform Deployment](https://support.apple.com/guide/deployment/welcome/web) — Manage Macs in organizational environments.
* [Apple Configurator](https://support.apple.com/apple-configurator) — Configure and manage Apple devices.
* [Apple Business Manager](https://business.apple.com/) — Manage organizational Apple devices and services.
* [Apple School Manager](https://school.apple.com/) — Manage Apple devices and services in education.
* [Apple Remote Desktop](https://www.apple.com/remotedesktop/) — Remotely manage Mac computers.

### 🖆 Backup and Recovery

* [Time Machine Guide](https://support.apple.com/guide/mac-help/back-up-files-mh35860/mac) — Back up and restore Mac files.
* [macOS Recovery](https://support.apple.com/en-us/102518) — Start macOS Recovery and reinstall macOS.
* [Disk Utility Guide](https://support.apple.com/guide/disk-utility/welcome/mac) — Manage disks, partitions, and volumes.
* [Apple Diagnostics](https://support.apple.com/en-us/102550) — Diagnose hardware-related problems.

# 🗁 Package Managers

### 🖆 Homebrew

* [Homebrew](https://brew.sh/) — The most widely used package manager for macOS.
* [Homebrew Documentation](https://docs.brew.sh/) — Installation, configuration, and usage.
* [Homebrew Formulae](https://formulae.brew.sh/) — Search command-line packages and applications.
* [Homebrew Cask](https://formulae.brew.sh/cask/) — Browse GUI applications available through Homebrew.

Install Homebrew:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Useful commands:

```bash
brew update
brew upgrade
brew install PACKAGE_NAME
brew install --cask APPLICATION_NAME
brew uninstall PACKAGE_NAME
brew list
brew search PACKAGE_NAME
brew doctor
brew cleanup
```

### 🖆 Alternative Package Managers

* [MacPorts](https://www.macports.org/) — Alternative package management system for macOS.
* [Nix](https://nixos.org/) — Reproducible package management and development environments.
* [Mas](https://github.com/mas-cli/mas) — Manage Mac App Store applications from Terminal.

# 🗁 Terminal and Shell Tools

### 🖆 Terminal Applications

* [iTerm2](https://iterm2.com/) — Advanced terminal emulator with split panes and profiles.
* [Warp](https://www.warp.dev/) — Modern terminal with developer-focused features.
* [Ghostty](https://ghostty.org/) — Fast, cross-platform terminal emulator.
* [Apple Terminal Guide](https://support.apple.com/guide/terminal/welcome/mac) — Official Terminal documentation.

### 🖆 Shells and Configuration

* [Zsh](https://www.zsh.org/) — Powerful interactive shell used by default on modern macOS.
* [Oh My Zsh](https://ohmyz.sh/) — Zsh configuration framework.
* [Starship](https://starship.rs/) — Cross-shell customizable prompt.
* [Powerlevel10k](https://github.com/romkatv/powerlevel10k) — Fast and customizable Zsh theme.
* [zoxide](https://github.com/ajeetdsouza/zoxide) — Smarter directory navigation.
* [fzf](https://github.com/junegunn/fzf) — Command-line fuzzy finder.
* [eza](https://github.com/eza-community/eza) — Modern alternative to `ls`.
* [bat](https://github.com/sharkdp/bat) — Enhanced file viewer.
* [ripgrep](https://github.com/BurntSushi/ripgrep) — Fast text search utility.
* [fd](https://github.com/sharkdp/fd) — User-friendly alternative to `find`.

### 🖆 Essential CLI Utilities

Install common tools:

```bash
brew install git curl wget tree jq yq
brew install htop btop ncdu
brew install ffmpeg imagemagick
brew install ripgrep fd fzf bat eza
```

Useful commands:

```bash
# System information
sw_vers
uname -a
system_profiler SPHardwareDataType

# Disk and storage
df -h
du -sh *
diskutil list

# Network information
ifconfig
networksetup -listallnetworkservices
scutil --dns

# Process management
top
ps aux
kill -9 PID

# Package information
brew list
brew info PACKAGE_NAME
brew outdated
```

# 🗁 Developer Tools

### 🖆 Code Editors and IDEs

* [Visual Studio Code](https://code.visualstudio.com/) — Popular code editor for web and software development.
* [VSCodium](https://vscodium.com/) — Community-built distribution of VS Code.
* [Cursor](https://cursor.com/) — AI-powered code editor.
* [Zed](https://zed.dev/) — High-performance code editor.
* [Sublime Text](https://www.sublimetext.com/) — Lightweight and powerful text editor.
* [JetBrains](https://www.jetbrains.com/) — Professional IDEs for multiple programming languages.

### 🖆 Apple Development

* [Apple Developer](https://developer.apple.com/) — Official Apple developer portal.
* [Xcode](https://developer.apple.com/xcode/) — Apple's integrated development environment.
* [Swift](https://www.swift.org/) — Programming language for Apple platforms and beyond.
* [Swift Documentation](https://www.swift.org/documentation/) — Official Swift language documentation.
* [SwiftUI](https://developer.apple.com/xcode/swiftui/) — Framework for building Apple platform interfaces.
* [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) — Apple's interface design guidance.
* [Apple Developer Documentation](https://developer.apple.com/documentation/) — APIs, frameworks, and technical references.
* [Apple Developer Downloads](https://developer.apple.com/download/) — Xcode, command-line tools, and developer resources.

### 🖆 Programming Languages and Runtimes

* [Node.js](https://nodejs.org/) — JavaScript runtime.
* [Bun](https://bun.sh/) — JavaScript runtime and toolkit.
* [Deno](https://deno.com/) — JavaScript and TypeScript runtime.
* [Python](https://www.python.org/) — Python programming language.
* [uv](https://docs.astral.sh/uv/) — Fast Python package and project manager.
* [Rust](https://www.rust-lang.org/) — Systems programming language.
* [Go](https://go.dev/) — Programming language for scalable software.
* [PHP](https://www.php.net/) — Server-side scripting language.
* [Ruby](https://www.ruby-lang.org/) — Dynamic programming language.
* [Java](https://www.java.com/) — Java platform and runtime.

### 🖆 API and Database Tools

* [Postman](https://www.postman.com/) — API development and testing.
* [Bruno](https://www.usebruno.com/) — Open-source API client.
* [Insomnia](https://insomnia.rest/) — API design and testing.
* [DBeaver](https://dbeaver.io/) — Universal database management tool.
* [TablePlus](https://tableplus.com/) — Modern database management client.
* [pgAdmin](https://www.pgadmin.org/) — PostgreSQL administration.
* [Redis Insight](https://redis.io/insight/) — Redis database GUI.
* [MongoDB Compass](https://www.mongodb.com/products/tools/compass) — MongoDB GUI.

### 🖆 Git and Version Control

* [Git](https://git-scm.com/) — Distributed version control system.
* [GitHub Desktop](https://desktop.github.com/) — GitHub desktop application.
* [Fork](https://git-fork.com/) — Git client for macOS.
* [Sourcetree](https://www.sourcetreeapp.com/) — Visual Git client.
* [GitHub CLI](https://cli.github.com/) — Manage GitHub from Terminal.
* [Git Credential Manager](https://github.com/git-ecosystem/git-credential-manager) — Secure Git authentication.

# 🗁 Containers and Virtualization

### 🖆 Container Tools

* [Docker Desktop](https://www.docker.com/products/docker-desktop/) — Build and run containers on macOS.
* [OrbStack](https://orbstack.dev/) — Lightweight Docker and Linux machine environment.
* [Podman Desktop](https://podman-desktop.io/) — Container management interface.
* [Colima](https://github.com/abiosoft/colima) — Container runtime for macOS.
* [Kubernetes](https://kubernetes.io/) — Container orchestration platform.
* [Lens](https://k8slens.dev/) — Kubernetes IDE.

### 🖆 Virtual Machines

* [UTM](https://mac.getutm.app/) — Run virtual machines on Mac.
* [VMware Fusion](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) — Desktop virtualization.
* [Parallels Desktop](https://www.parallels.com/products/desktop/) — Run Windows and other operating systems on Mac.
* [VirtualBox](https://www.virtualbox.org/) — Cross-platform virtualization software.

# 🗁 Productivity and System Utilities

### 🖆 Launchers and Productivity

* [Raycast](https://www.raycast.com/) — Application launcher and productivity toolkit.
* [Alfred](https://www.alfredapp.com/) — Productivity launcher and workflow automation.
* [Rectangle](https://rectangleapp.com/) — Window management and snapping.
* [Maccy](https://maccy.app/) — Lightweight clipboard manager.
* [BetterTouchTool](https://folivora.ai/) — Customize gestures, shortcuts, and input devices.
* [Keyboard Maestro](https://www.keyboardmaestro.com/) — Advanced Mac automation.
* [Notion](https://www.notion.com/) — Workspace for notes, tasks, and documentation.
* [Obsidian](https://obsidian.md/) — Markdown-based knowledge management.
* [Todoist](https://todoist.com/) — Task and project management.

### 🖆 System Monitoring and Maintenance

* [Stats](https://github.com/exelban/stats) — Open-source system monitoring menu bar application.
* [iStat Menus](https://bjango.com/mac/istatmenus/) — Advanced system monitoring.
* [AppCleaner](https://freemacsoft.net/appcleaner/) — Remove applications and associated files.
* [Pearcleaner](https://github.com/alienator88/Pearcleaner) — Open-source application uninstaller.
* [OnyX](https://www.titanium-software.fr/en/onyx.html) — macOS maintenance and system utility.
* [GrandPerspective](http://grandperspectiv.sourceforge.net/) — Visualize disk space usage.
* [DaisyDisk](https://daisydiskapp.com/) — Analyze and manage disk storage.
* [Malwarebytes for Mac](https://www.malwarebytes.com/mac) — Malware detection and removal.

### 🖆 Screenshots and Screen Recording

* [Shottr](https://shottr.cc/) — Screenshot and annotation utility.
* [CleanShot X](https://cleanshot.com/) — Screenshot and screen recording toolkit.
* [OBS Studio](https://obsproject.com/) — Open-source screen recording and streaming.
* [Kap](https://getkap.co/) — Open-source screen recorder.
* [ShareX Alternative for Mac](https://shottr.cc/) — Shottr provides screenshot and annotation features.

### 🖆 File Management and Compression

* [The Unarchiver](https://theunarchiver.com/) — Extract archive formats.
* [Keka](https://www.keka.io/) — File compression and extraction.
* [BetterZip](https://macitbetter.com/) — Advanced archive management.
* [ForkLift](https://binarynights.com/) — Dual-pane file manager and file transfer client.
* [Cyberduck](https://cyberduck.io/) — FTP, SFTP, cloud storage, and file transfer.
* [Mountain Duck](https://mountainduck.io/) — Mount cloud storage as a disk.

# 🗁 Media and Creative Applications

### 🖆 Video and Audio

* [IINA](https://iina.io/) — Modern media player for macOS.
* [VLC](https://www.videolan.org/vlc/) — Multimedia player.
* [HandBrake](https://handbrake.fr/) — Video transcoding and compression.
* [Shutter Encoder](https://www.shutterencoder.com/) — Video and audio conversion.
* [FFmpeg](https://ffmpeg.org/) — Multimedia processing framework.
* [Audacity](https://www.audacityteam.org/) — Audio recording and editing.
* [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve) — Professional video editing and color grading.
* [Kdenlive](https://kdenlive.org/) — Open-source video editor.
* [Shotcut](https://shotcut.org/) — Free video editor.

### 🖆 Image and Design

* [GIMP](https://www.gimp.org/) — Image editing.
* [Krita](https://krita.org/) — Digital painting and illustration.
* [Inkscape](https://inkscape.org/) — Vector graphics editor.
* [Blender](https://www.blender.org/) — 3D modeling and animation.
* [Darktable](https://www.darktable.org/) — Photography workflow and RAW image processing.
* [RawTherapee](https://www.rawtherapee.com/) — RAW photo processing.
* [ImageMagick](https://imagemagick.org/) — Command-line image processing.
* [Figma](https://www.figma.com/) — Interface and product design.

# 🗁 Networking and Remote Access

### 🖆 Network Utilities

* [Wireshark](https://www.wireshark.org/) — Network protocol analyzer.
* [Proxyman](https://proxyman.com/) — HTTP debugging proxy.
* [Charles Proxy](https://www.charlesproxy.com/) — Web debugging proxy.
* [Little Snitch](https://www.obdev.at/products/littlesnitch/index.html) — Network traffic monitoring and control.
* [Cloudflare WARP](https://one.one.one.one/) — DNS and network privacy application.
* [Tailscale](https://tailscale.com/) — Secure private networking.
* [ZeroTier](https://www.zerotier.com/) — Virtual networking platform.

### 🖆 Remote Desktop

* [RustDesk](https://rustdesk.com/) — Open-source remote desktop.
* [AnyDesk](https://anydesk.com/) — Remote desktop access.
* [TeamViewer](https://www.teamviewer.com/) — Remote support and access.
* [Chrome Remote Desktop](https://remotedesktop.google.com/) — Browser-based remote access.
* [Microsoft Remote Desktop](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-mac) — Connect to Windows remote desktops.

# 🗁 macOS Troubleshooting and Diagnostics

### 🖆 Official Troubleshooting

* [Apple Support](https://support.apple.com/mac) — Official troubleshooting guides.
* [Apple Diagnostics](https://support.apple.com/en-us/102550) — Hardware diagnostics.
* [Safe Mode on Mac](https://support.apple.com/guide/mac-help/start-up-your-mac-in-safe-mode-mh21245/mac) — Troubleshoot startup and software issues.
* [macOS Recovery](https://support.apple.com/en-us/102518) — Recovery and macOS reinstallation.
* [Disk Utility](https://support.apple.com/guide/disk-utility/welcome/mac) — Disk repair and management.
* [Activity Monitor](https://support.apple.com/guide/activity-monitor/welcome/mac) — Monitor CPU, memory, energy, disk, and network usage.
* [Console User Guide](https://support.apple.com/guide/console/welcome/mac) — Inspect system logs and diagnostic messages.

### 🖆 Technical References

* [Apple Developer Forums](https://developer.apple.com/forums/) — Technical discussions and developer support.
* [MacAdmins](https://www.macadmins.org/) — macOS administration community.
* [MacAdmins Slack](https://www.macadmins.org/) — Community discussions and support.
* [MacRumors Forums](https://forums.macrumors.com/) — Apple hardware and software discussions.
* [Ask Different](https://apple.stackexchange.com/) — Community Q&A for Apple users.

# 🗁 Useful macOS Commands

### 🖆 System Information

```bash
# macOS version
sw_vers

# Kernel and architecture
uname -a
uname -m

# Hardware information
system_profiler SPHardwareDataType

# Current user
whoami

# Current directory
pwd
```

### 🖆 Package Management

```bash
# Update Homebrew
brew update

# Upgrade installed packages
brew upgrade

# Search packages
brew search PACKAGE_NAME

# Install a command-line package
brew install PACKAGE_NAME

# Install a GUI application
brew install --cask APPLICATION_NAME

# List installed packages
brew list

# Check Homebrew configuration
brew doctor
```

### 🖆 Network Troubleshooting

```bash
# Display network interfaces
ifconfig

# Display network services
networksetup -listallnetworkservices

# Display DNS configuration
scutil --dns

# Test connectivity
ping -c 4 google.com

# DNS lookup
nslookup example.com

# Display listening ports
lsof -i -P -n
```

### 🖆 Disk and Process Management

```bash
# Display disk usage
df -h

# Display directory sizes
du -sh *

# List disks
diskutil list

# Display running processes
ps aux

# Monitor processes
top

# Find a process using a port
lsof -i :3000
```

# 🗁 Additional Learning Resources

* [Apple Developer Videos](https://developer.apple.com/videos/) — Technical sessions from Apple engineers.
* [WWDC](https://developer.apple.com/wwdc/) — Apple's Worldwide Developers Conference.
* [MacAdmins Conference](https://macadmins.psu.edu/) — macOS and Apple platform administration.
* [Homebrew Blog](https://brew.sh/blog/) — Homebrew news and updates.
* [Swift Forums](https://forums.swift.org/) — Swift language discussions.
* [MacRumors](https://www.macrumors.com/) — Apple product and software news.
* [9to5Mac](https://9to5mac.com/) — Apple ecosystem news and tutorials.
* [AppleInsider](https://appleinsider.com/) — Apple technology news and analysis.
