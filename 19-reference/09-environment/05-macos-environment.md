# macOS Environment

macOS provides a Unix-based environment with a graphical desktop, command-line tools, system frameworks, and application development capabilities. Understanding its environment variables, shell configuration, filesystem conventions, and system utilities is essential for software development and system administration.

This document covers macOS environment configuration, shell management, environment variables, PATH configuration, developer tools, and troubleshooting.

# 🗁 macOS Environment Overview

The macOS environment consists of several components:

| Component | Description |
|---|---|
| macOS | Apple's desktop operating system |
| Darwin | Unix-based operating system core |
| Terminal | Default graphical terminal application |
| Shell | Command interpreter such as Zsh or Bash |
| Environment Variables | Configuration values inherited by processes |
| PATH | Directories searched for executable commands |
| Homebrew | Popular package manager for macOS |
| Xcode Command Line Tools | Compiler, Git, and development utilities |
| launchd | System and service manager |

macOS uses Darwin, which combines the XNU kernel with other system components. Its command-line environment is Unix-like, but some utilities and filesystem behaviors differ from Linux.

# 🗁 Checking the macOS Version

Use the following commands to identify the installed macOS version.

```bash
sw_vers
```

Example output:

```text
ProductName:            macOS
ProductVersion:         15.0
BuildVersion:           24A335
```

Display the kernel version:

```bash
uname -a
```

Display the Darwin kernel version:

```bash
uname -r
```

Display the machine architecture:

```bash
uname -m
```

Common architecture values:

| Architecture | Description |
|---|---|
| `arm64` | Apple Silicon |
| `x86_64` | Intel-based Mac |

Check whether the current shell process is running under Rosetta 2 translation:

```bash
sysctl -in sysctl.proc_translated 2>/dev/null || echo "Not running under Rosetta 2"
```

# 🗁 Default Shell

Zsh is the default login shell for newly created user accounts on modern macOS installations.

Check the current shell:

```bash
echo "$SHELL"
```

Check the running shell process:

```bash
ps -p "$$" -o comm=
```

List available shells:

```bash
cat /etc/shells
```

Check the default shell configured for the current user:

```bash
dscl . -read "/Users/$USER" UserShell
```

Change the default shell to Zsh:

```bash
chsh -s /bin/zsh
```

Change the default shell to Bash:

```bash
chsh -s /bin/bash
```

Open a new terminal session after changing the login shell.

# 🗁 Shell Configuration Files

Zsh and Bash use different configuration files depending on whether a shell is interactive, a login shell, or both.

### 🖆 Zsh Configuration Files

| File | Purpose |
|---|---|
| `~/.zshenv` | Loaded by every Zsh invocation |
| `~/.zprofile` | Loaded by login shells |
| `~/.zshrc` | Loaded by interactive shells |
| `~/.zlogin` | Loaded after `.zshrc` in login shells |
| `~/.zlogout` | Loaded when a login shell exits |
| `/etc/zshenv` | System-wide Zsh environment configuration |
| `/etc/zprofile` | System-wide login-shell configuration |
| `/etc/zshrc` | System-wide interactive-shell configuration |

A typical interactive Zsh terminal session loads `.zshenv` and `.zshrc`. Login shells also load the login-specific configuration files.

### 🖆 Bash Configuration Files

| File | Purpose |
|---|---|
| `~/.bash_profile` | User login-shell configuration |
| `~/.bash_login` | Alternative login-shell configuration |
| `~/.profile` | General login-shell configuration |
| `~/.bashrc` | Common interactive Bash configuration |
| `~/.bash_logout` | Executed when a login shell exits |
| `/etc/profile` | System-wide login-shell configuration |
| `/etc/bashrc` | Common system-wide interactive Bash configuration on macOS |

The exact files loaded depend on how Bash is launched. macOS Terminal can be configured to start a login shell.

# 🗁 Configuring Zsh

Open the Zsh configuration file:

```bash
nano ~/.zshrc
```

Add common environment variables:

```bash
export EDITOR="nano"
export VISUAL="nano"
export LANG="en_US.UTF-8"
```

Add aliases:

```bash
alias ll="ls -lah"
alias la="ls -A"
alias cls="clear"
alias c="clear"
```

Add a custom function:

```bash
mkcd() {
    mkdir -p "$1" && cd "$1"
}
```

Apply changes without opening a new terminal:

```bash
source ~/.zshrc
```

# 🗁 Environment Variables

Environment variables store configuration values that processes can inherit from their parent processes.

Display all environment variables:

```bash
env
```

Display variables in the current shell:

```bash
printenv
```

Display a specific variable:

```bash
echo "$HOME"
```

Set a variable for the current shell:

```bash
PROJECT_NAME="hands-on-notes"
```

Export a variable so child processes can inherit it:

```bash
export PROJECT_NAME="hands-on-notes"
```

Remove an exported variable:

```bash
unset PROJECT_NAME
```

Display exported variables:

```bash
export -p
```

### 🖆 Common macOS Environment Variables

| Variable | Description |
|---|---|
| `HOME` | Current user's home directory |
| `USER` | Current username |
| `SHELL` | User's configured login shell |
| `PATH` | Executable search directories |
| `PWD` | Current working directory |
| `OLDPWD` | Previous working directory |
| `TMPDIR` | Temporary directory location |
| `LANG` | Default locale |
| `LC_ALL` | Overrides locale categories |
| `TERM` | Terminal type |
| `EDITOR` | Preferred command-line editor |
| `VISUAL` | Preferred visual editor |
| `SSH_AUTH_SOCK` | SSH agent communication socket, when configured |

Inspect selected variables:

```bash
echo "$HOME"
echo "$USER"
echo "$SHELL"
echo "$PATH"
echo "$TMPDIR"
echo "$LANG"
```

# 🗁 PATH Configuration

`PATH` contains directories that the shell searches when executing commands without specifying their full paths.

Display the current PATH:

```bash
echo "$PATH"
```

Display each directory separately:

```bash
printf '%s\n' "${PATH//:/\\n}"
```

Add a directory to PATH for the current Zsh session:

```bash
export PATH="$HOME/bin:$PATH"
```

Add a directory permanently through `~/.zshrc`:

```bash
export PATH="$HOME/bin:$PATH"
```

Create a personal executable directory:

```bash
mkdir -p "$HOME/bin"
```

Check the location of a command:

```bash
command -v git
command -v node
command -v python3
```

Find every matching executable in PATH:

```bash
type -a python3
```

Check whether a command is available:

```bash
if command -v node >/dev/null 2>&1; then
    echo "Node.js is installed"
else
    echo "Node.js is not installed"
fi
```

**Important:** Avoid replacing PATH entirely. Preserve existing entries when adding new directories.

# 🗁 macOS Directory Structure

macOS follows a Unix filesystem hierarchy with additional directories used by Apple applications and system services.

| Directory | Purpose |
|---|---|
| `/` | Filesystem root |
| `/Applications` | Applications available to users |
| `/System` | Protected operating system components |
| `/Library` | System-wide application support and configuration |
| `/Users` | User home directories |
| `/Users/username` | Current user's home directory |
| `/Volumes` | Mounted volumes and external drives |
| `/tmp` | Temporary files |
| `/private/tmp` | Underlying temporary directory |
| `/private/var` | Variable system data |
| `/usr` | Unix utilities and development-related files |
| `/opt` | Optional third-party software installations |
| `/dev` | Device interfaces |
| `/etc` | Configuration directory, commonly linked to `/private/etc` |

Inspect the filesystem root:

```bash
ls -lah /
```

Display the current user's home directory:

```bash
echo "$HOME"
```

Inspect mounted filesystems:

```bash
df -h
```

List mounted volumes:

```bash
ls -lah /Volumes
```

# 🗁 Homebrew Package Manager

<Homebrew> is a widely used package manager for installing command-line tools and applications on macOS.

Official website: <https://brew.sh/>

Check whether Homebrew is installed:

```bash
brew --version
```

Check its installation prefix:

```bash
brew --prefix
```

Typical installation prefixes:

| Architecture | Default Prefix |
|---|---|
| Apple Silicon | `/opt/homebrew` |
| Intel | `/usr/local` |

Install a package:

```bash
brew install git
```

Install multiple packages:

```bash
brew install git node python
```

Install a graphical application:

```bash
brew install --cask visual-studio-code
```

Search for a package:

```bash
brew search nginx
```

Display installed packages:

```bash
brew list
```

Display package information:

```bash
brew info node
```

Update Homebrew metadata:

```bash
brew update
```

Upgrade installed packages:

```bash
brew upgrade
```

Remove a package:

```bash
brew uninstall node
```

Check for configuration problems:

```bash
brew doctor
```

### 🖆 Configure Homebrew PATH

For Apple Silicon:

```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```

For Intel:

```bash
eval "$(/usr/local/bin/brew shellenv)"
```

To configure the appropriate prefix automatically:

```bash
if [[ -x /opt/homebrew/bin/brew ]]; then
    eval "$(/opt/homebrew/bin/brew shellenv)"
elif [[ -x /usr/local/bin/brew ]]; then
    eval "$(/usr/local/bin/brew shellenv)"
fi
```

Place this configuration in `~/.zprofile` so it is applied to login shells.

# 🗁 Xcode Command Line Tools

Xcode Command Line Tools provide essential development utilities, including:

* Clang compiler
* Git
* Make
* Linker utilities
* macOS SDK components
* Other developer command-line tools

Check whether the tools are installed:

```bash
xcode-select -p
```

Install them:

```bash
xcode-select --install
```

Check the active developer directory:

```bash
xcode-select -p
```

Display the installed Clang version:

```bash
clang --version
```

Display the Git version:

```bash
git --version
```

List available SDKs when the necessary developer tools are installed:

```bash
xcodebuild -showsdks
```

Reset the active developer directory to the default selection:

```bash
sudo xcode-select --reset
```

# 🗁 Locale and Language Configuration

Locale settings control language, character encoding, date formats, number formats, and other regional behavior.

Display the current locale:

```bash
locale
```

Set the locale for the current shell session:

```bash
export LANG="en_US.UTF-8"
```

Set a different language and regional format:

```bash
export LANG="en_GB.UTF-8"
```

Inspect available locales:

```bash
locale -a
```

macOS also provides the `defaults` command for reading and changing many application and user preferences. Locale behavior may be influenced by macOS regional settings and application-specific configuration, not only shell variables.

# 🗁 Temporary Directories

Use `TMPDIR` to identify the temporary directory assigned to the current process environment.

```bash
echo "$TMPDIR"
```

Create a temporary directory:

```bash
TEMP_DIR="$(mktemp -d)"
```

Create a temporary file:

```bash
TEMP_FILE="$(mktemp)"
```

Use the temporary directory:

```bash
mkdir -p "$TEMP_DIR/work"
```

Remove the temporary directory when finished:

```bash
rm -rf "$TEMP_DIR"
```

Only remove paths that you created and have verified.

# 🗁 Application Environment Configuration

macOS applications launched from Terminal inherit the shell's exported environment variables.

For example:

```bash
export API_BASE_URL="https://api.example.com"
export NODE_ENV="development"

open -a "Visual Studio Code"
```

However, applications launched through Finder, Dock, or other graphical interfaces do not necessarily inherit the environment configured in an interactive shell.

For persistent application configuration, prefer application-specific settings, configuration files, or supported launch mechanisms rather than relying on shell startup files.

# 🗁 Managing Environment Variables with launchd

`launchd` manages system and user services on macOS.

Inspect the current launchd environment:

```bash
launchctl getenv PATH
```

Set an environment variable in the current user's launchd context:

```bash
launchctl setenv APP_ENV development
```

Read it:

```bash
launchctl getenv APP_ENV
```

Remove it:

```bash
launchctl unsetenv APP_ENV
```

These commands affect the relevant launchd environment, not every already-running process. Existing applications generally need to be restarted to receive changed environment values.

For persistent service configuration, use appropriate launch agents or daemons and their property-list configuration rather than assuming an interactive shell configuration will be loaded.

# 🗁 Useful macOS Environment Commands

| Command | Description |
|---|---|
| `sw_vers` | Display macOS version information |
| `uname -a` | Display system and kernel information |
| `arch` | Display machine architecture |
| `echo "$SHELL"` | Display configured login shell |
| `env` | Display environment variables |
| `printenv` | Print environment variables |
| `export` | Set exported variables |
| `unset` | Remove shell variables |
| `which command` | Locate a command using PATH |
| `command -v command` | Identify how a command is resolved |
| `type command` | Display command type and resolution |
| `dscl` | Access Directory Service information |
| `defaults` | Read and modify application preferences |
| `launchctl` | Manage launchd services and environment |
| `xcode-select` | Manage active developer directory |
| `brew` | Manage Homebrew packages |
| `open` | Open files, directories, and applications |
| `diskutil` | Manage disks and volumes |
| `system_profiler` | Display hardware and software information |

# 🗁 Troubleshooting

### 🖆 Command Not Found

**Problem:** A command is installed but the shell cannot locate it.

Check the command:

```bash
command -v node
```

Inspect PATH:

```bash
echo "$PATH"
```

Check the Homebrew installation:

```bash
brew --prefix
```

Reload the shell configuration:

```bash
source ~/.zshrc
```

For Homebrew installed on Apple Silicon, verify that `/opt/homebrew/bin` is available in PATH.

### 🖆 Environment Variable Not Available in a New Terminal

**Problem:** A variable disappears after opening another terminal session.

Add it to the appropriate shell configuration file:

```bash
echo 'export APP_ENV="development"' >> ~/.zshrc
```

Reload the configuration:

```bash
source ~/.zshrc
```

### 🖆 GUI Application Cannot Access Shell Variables

**Problem:** A variable works in Terminal but is unavailable when launching an application through Finder or Dock.

**Cause:** GUI applications may not inherit the environment of an interactive shell.

**Solution:** Configure the variable through the application's supported settings or a suitable launchd configuration. Restart the application after changing its environment.

### 🖆 Incorrect Homebrew Architecture

**Problem:** Homebrew commands use an unexpected installation prefix.

Check the current architecture:

```bash
uname -m
```

Check the Homebrew executable:

```bash
command -v brew
brew --prefix
```

On Apple Silicon, verify whether the terminal is running natively or through Rosetta 2.

### 🖆 Changes to `.zshrc` Are Not Applied

**Problem:** Shell aliases or variables do not work after editing the configuration file.

Check for syntax errors:

```bash
zsh -n ~/.zshrc
```

Reload the configuration:

```bash
source ~/.zshrc
```

Start a new Zsh session:

```bash
exec zsh
```

# 🗁 Best Practices

* Use Zsh as the default shell unless a project requires another shell.
* Keep personal shell configuration in your home directory.
* Use `.zprofile` for login-shell environment initialization and `.zshrc` for interactive shell configuration.
* Avoid putting expensive operations in `.zshenv`, because it runs for every Zsh invocation.
* Add directories to PATH without overwriting existing entries.
* Use Homebrew to manage common command-line development tools.
* Prefer native Apple Silicon installations when working on Apple Silicon hardware.
* Keep Intel and Apple Silicon Homebrew installations separate when using both native and translated environments.
* Avoid modifying protected macOS system directories unnecessarily.
* Use application-specific configuration for GUI applications.
* Do not store passwords, API secrets, or private tokens directly in shell configuration files.
* Use `command -v` and `type` to diagnose command resolution.
* Keep shell configuration files under version control when appropriate.

# 🗁 References

* macOS User Guide: <https://support.apple.com/guide/mac-help/welcome/mac>
* Apple Developer Documentation: <https://developer.apple.com/documentation/>
* Apple Xcode Documentation: <https://developer.apple.com/documentation/xcode>
* Homebrew Documentation: <https://docs.brew.sh/>
* Zsh Documentation: <https://zsh.sourceforge.io/Doc/>
* Bash Reference Manual: <https://www.gnu.org/software/bash/manual/>
* macOS Manual Pages: <https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/>
