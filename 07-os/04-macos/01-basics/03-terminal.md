# macOS Terminal

Terminal is the command-line application in macOS that provides access to the Unix shell environment.

It allows users, developers, and system administrators to interact with the operating system through text-based commands rather than relying exclusively on graphical interfaces.

macOS includes many Unix command-line utilities and supports scripting, automation, software development, networking, and system administration.

### 🖆 What Terminal Is Used For

* Navigating the filesystem.
* Managing files and directories.
* Inspecting processes.
* Managing permissions.
* Configuring network settings.
* Installing development tools.
* Running scripts.
* Automating repetitive tasks.
* Troubleshooting operating-system problems.
* Managing supported system services.

# 🗁 Opening Terminal

There are several ways to open Terminal.

### 🖆 Using Spotlight

1. Press `Command + Space`.
2. Type `Terminal`.
3. Press `Enter`.

### 🖆 Using Finder

Navigate to:

```text
Applications/
└── Utilities/
    └── Terminal.app
```

### 🖆 Using Launchpad

1. Open Launchpad.
2. Find the Other or Utilities folder.
3. Select Terminal.

### 🖆 Using the Open Command

From another terminal or compatible command interface, run:

```bash
open -a Terminal
```

# 🗁 Terminal Interface

The Terminal window provides a text-based interface to a shell process.

A typical prompt may look like:

```text
user@MacBook ~ %
```

The exact prompt depends on the shell configuration.

### 🖆 Prompt Components

| Component | Description |
|---|---|
| `user` | Current username |
| `MacBook` | Computer hostname |
| `~` | Current user's home directory |
| `%` | Default Zsh prompt character |

The default macOS shell is Zsh on modern installations.

### 🖆 Command Structure

A typical shell command has the following structure:

```text
command [options] [arguments]
```

Example:

```bash
ls -la ~/Documents
```

* `ls` is the command.
* `-la` specifies options.
* `~/Documents` is the target directory.

# 🗁 Shell Environment

A shell is a command interpreter that accepts commands and executes programs.

macOS supports several Unix shells.

### 🖆 Common Shells

| Shell | Description |
|---|---|
| Zsh | Default shell on modern macOS |
| Bash | Bourne Again Shell |
| Sh | POSIX-compatible shell interface |
| Fish | Friendly Interactive Shell, available separately |

### 🖆 Check the Current Shell

```bash
echo "$SHELL"
```

This displays the configured login shell.

### 🖆 Check the Running Shell Process

```bash
ps -p $$ -o comm=
```

This displays the command name of the current shell process.

### 🖆 List Available Shells

```bash
cat /etc/shells
```

### 🖆 Change the Login Shell

Use `chsh` to change the login shell:

```bash
chsh -s /bin/zsh
```

The requested shell must be available and permitted by the system.

### 🖆 Display Shell Version

For Zsh:

```bash
zsh --version
```

For Bash:

```bash
bash --version
```

# 🗁 Command-Line Basics

Terminal commands provide direct access to common filesystem and system operations.

### 🖆 Display Current Directory

```bash
pwd
```

Prints the current working directory.

### 🖆 List Directory Contents

```bash
ls
```

Displays files and directories.

Show hidden entries:

```bash
ls -a
```

Display detailed information:

```bash
ls -l
```

Combine options:

```bash
ls -lah
```

### 🖆 Change Directory

```bash
cd Documents
```

Move into the Documents directory.

Return to the home directory:

```bash
cd ~
```

Move to the parent directory:

```bash
cd ..
```

Return to the previous directory:

```bash
cd -
```

### 🖆 Clear Terminal

```bash
clear
```

Clears the visible terminal screen.

### 🖆 Display Username

```bash
whoami
```

### 🖆 Display Hostname

```bash
hostname
```

### 🖆 Display Operating-System Information

```bash
uname -a
```

# 🗁 Filesystem Navigation

macOS uses a Unix-style filesystem hierarchy.

The filesystem begins at the root directory `/`.

### 🖆 Important Directories

| Directory | Purpose |
|---|---|
| `/` | Filesystem root |
| `/Applications` | Installed graphical applications |
| `/System` | Operating-system components |
| `/Library` | System-wide application support and resources |
| `/Users` | User home directories |
| `/Volumes` | Mounted volumes |
| `/private` | Private system data and configuration |
| `/usr` | Unix utilities, libraries, and resources |
| `/bin` | Essential command-line utilities |
| `/sbin` | System administration utilities |
| `/tmp` | Temporary files, commonly linked to private temporary storage |
| `/var` | Variable system data, commonly linked to private data |

The exact directory layout can vary between macOS versions and system configurations.

### 🖆 Inspect the Root Directory

```bash
ls -lah /
```

### 🖆 Inspect the Home Directory

```bash
ls -lah ~
```

### 🖆 Display Directory Structure

macOS may not include the `tree` utility by default.

If installed, use:

```bash
tree -L 2 ~
```

Alternatively, use `find`:

```bash
find ~/Documents -maxdepth 2 -print
```

# 🗁 File and Directory Management

Terminal provides commands for creating, copying, moving, renaming, and deleting files.

### 🖆 Create a Directory

```bash
mkdir projects
```

Create nested directories:

```bash
mkdir -p projects/web/frontend
```

### 🖆 Create an Empty File

```bash
touch notes.txt
```

### 🖆 Copy a File

```bash
cp notes.txt backup.txt
```

### 🖆 Copy a Directory

```bash
cp -R projects projects-backup
```

### 🖆 Move a File

```bash
mv notes.txt ~/Documents/
```

### 🖆 Rename a File

```bash
mv old-name.txt new-name.txt
```

### 🖆 Delete a File

```bash
rm notes.txt
```

### 🖆 Delete a Directory

```bash
rm -r projects
```

### 🖆 Display File Contents

```bash
cat notes.txt
```

### 🖆 Display Large Files Page by Page

```bash
less notes.txt
```

### 🖆 Display the Beginning of a File

```bash
head notes.txt
```

### 🖆 Display the End of a File

```bash
tail notes.txt
```

Follow a file as it changes:

```bash
tail -f application.log
```

# 🗁 File Permissions

macOS supports Unix-style ownership and permission management.

Each filesystem object has an owner, a group, and permission settings.

### 🖆 Display Permissions

```bash
ls -l
```

Example:

```text
-rw-r--r--  1 user  staff  1200 Nov 28 10:00 notes.txt
```

### 🖆 Permission Categories

| Permission | Symbol | Numeric Value |
|---|---|---|
| Read | `r` | 4 |
| Write | `w` | 2 |
| Execute | `x` | 1 |

### 🖆 Change Permissions

```bash
chmod 644 notes.txt
```

Allow the owner to execute a script:

```bash
chmod u+x script.sh
```

### 🖆 Change Ownership

```bash
sudo chown user:staff notes.txt
```

Changing ownership may require administrator privileges.

### 🖆 Display Current User and Groups

```bash
id
```

# 🗁 Command History

Shell history stores previously entered commands.

### 🖆 Display Command History

```bash
history
```

### 🖆 Search Command History

Press:

```text
Control + R
```

Then enter part of a previous command.

### 🖆 Execute the Previous Command

```bash
!!
```

### 🖆 Execute a Command by History Number

```bash
!123
```

Replace `123` with the desired history entry number.

### 🖆 Clear the Current Shell History

For Zsh:

```bash
fc -p
```

This creates a new history context; it does not necessarily erase every existing history file or previous session record.

History storage and behavior depend on shell configuration.

# 🗁 Environment Variables

Environment variables store configuration values that processes can access.

They are commonly used for executable paths, development tools, credentials, and application configuration.

### 🖆 Display an Environment Variable

```bash
echo "$HOME"
```

### 🖆 Display All Environment Variables

```bash
env
```

### 🖆 Display the PATH Variable

```bash
echo "$PATH"
```

`PATH` contains directories searched by the shell when resolving executable commands.

### 🖆 Define a Variable

```bash
PROJECT_NAME="hands-on-notes"
```

### 🖆 Export a Variable

```bash
export PROJECT_NAME="hands-on-notes"
```

Exported variables are inherited by child processes.

### 🖆 Remove a Variable

```bash
unset PROJECT_NAME
```

### 🖆 Inspect a Command Location

```bash
which python3
```

Alternatively:

```bash
command -v python3
```

# 🗁 Shell Configuration Files

Shell configuration files customize the command-line environment.

Modern macOS installations commonly use Zsh.

### 🖆 Important Zsh Files

| File | Purpose |
|---|---|
| `~/.zshenv` | Environment configuration loaded by Zsh |
| `~/.zprofile` | Login-shell configuration |
| `~/.zshrc` | Interactive-shell configuration |
| `~/.zlogin` | Login-shell configuration loaded later |
| `~/.zlogout` | Login-shell logout configuration |

The order and conditions under which these files load depend on the shell's invocation mode.

### 🖆 Inspect Zsh Configuration

```bash
ls -la ~ | grep zsh
```

### 🖆 Edit Zsh Configuration

Using Nano:

```bash
nano ~/.zshrc
```

Using a graphical editor:

```bash
open -e ~/.zshrc
```

### 🖆 Reload Configuration

```bash
source ~/.zshrc
```

### 🖆 Add a PATH Entry

For example, add a local executable directory:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Place the appropriate configuration in `~/.zshrc` or another suitable shell startup file.

# 🗁 Command-Line Text Editors

Terminal supports command-line text editors for editing configuration files and scripts.

### 🖆 Nano

Nano is a simple terminal-based editor.

Open a file:

```bash
nano notes.txt
```

Common shortcuts:

| Shortcut | Action |
|---|---|
| `Control + O` | Save |
| `Control + X` | Exit |
| `Control + W` | Search |
| `Control + K` | Cut line |
| `Control + U` | Paste |

### 🖆 Vim

Vim is a modal text editor.

Open a file:

```bash
vim notes.txt
```

Common commands:

| Command | Action |
|---|---|
| `i` | Enter insert mode |
| `Esc` | Return to normal mode |
| `:w` | Save |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |

### 🖆 Visual Studio Code

If the `code` command is installed:

```bash
code .
```

Opens the current directory in Visual Studio Code.

# 🗁 Package and Development Tools

macOS provides command-line tools for software development.

### 🖆 Xcode Command Line Tools

Xcode Command Line Tools include essential development utilities.

Common components include:

* Clang compiler.
* Git.
* Make.
* Linker tools.
* SDK headers and supporting tools.

Install them using:

```bash
xcode-select --install
```

Check the selected developer directory:

```bash
xcode-select -p
```

Check the compiler version:

```bash
clang --version
```

### 🖆 Homebrew

Homebrew is a third-party package manager for macOS.

It simplifies the installation and management of command-line tools and applications.

Install instructions are maintained at:

[Homebrew Official Website](https://brew.sh/)

Common commands:

```bash
brew --version
brew update
brew upgrade
brew install wget
brew uninstall wget
brew list
brew search nginx
```

### 🖆 Git

Git is commonly used for version control.

Check its version:

```bash
git --version
```

Configure a username:

```bash
git config --global user.name "Your Name"
```

Configure an email:

```bash
git config --global user.email "you@example.com"
```

# 🗁 Process Management

Terminal provides tools for inspecting and managing running processes.

### 🖆 Display Running Processes

```bash
ps aux
```

### 🖆 Search for a Process

```bash
pgrep -fl Safari
```

### 🖆 Display Process Tree

```bash
ps -axo pid,ppid,comm
```

### 🖆 Monitor System Activity

```bash
top
```

### 🖆 Terminate a Process

```bash
kill PID
```

Replace `PID` with the actual process identifier.

Request forceful termination only when necessary:

```bash
kill -9 PID
```

### 🖆 Inspect Open Files

```bash
lsof -p PID
```

This displays files and resources opened by the specified process.

# 🗁 Networking Commands

macOS includes Unix networking utilities for diagnosing connectivity and inspecting network configuration.

### 🖆 Display Network Interfaces

```bash
ifconfig
```

### 🖆 Display IP Configuration

```bash
ipconfig getifaddr en0
```

The interface name depends on the actual hardware configuration.

### 🖆 Test Network Connectivity

```bash
ping -c 4 example.com
```

### 🖆 Inspect DNS Resolution

```bash
nslookup example.com
```

### 🖆 Display Routing Information

```bash
netstat -rn
```

### 🖆 Inspect Listening Ports

```bash
lsof -i -P -n
```

Display TCP listening sockets:

```bash
lsof -iTCP -sTCP:LISTEN -P -n
```

### 🖆 Inspect Network Connections

```bash
netstat -an
```

# 🗁 Administrative Commands

Some system operations require elevated privileges.

macOS provides `sudo` to execute commands with administrator privileges when the user is authorized.

### 🖆 Execute a Command as Administrator

```bash
sudo command
```

Example:

```bash
sudo ls /var/root
```

### 🖆 Open an Administrative Shell

```bash
sudo -s
```

Exit the administrative shell:

```bash
exit
```

### 🖆 Inspect Administrative Groups

```bash
id
```

Check whether the current user belongs to the `admin` group:

```bash
id -Gn
```

### 🖆 Inspect System Information

```bash
system_profiler SPHardwareDataType
```

### 🖆 Inspect Disk Information

```bash
diskutil list
```

# 🗁 Input and Output Redirection

Shell redirection controls how commands receive input and produce output.

### 🖆 Standard Streams

| Stream | File Descriptor | Purpose |
|---|---:|---|
| Standard Input | 0 | Input data |
| Standard Output | 1 | Normal output |
| Standard Error | 2 | Error output |

### 🖆 Redirect Output to a File

```bash
ls -la > files.txt
```

Overwrites the destination file.

### 🖆 Append Output

```bash
date >> files.txt
```

Adds output to the end of the file.

### 🖆 Redirect Errors

```bash
command 2> errors.log
```

### 🖆 Redirect Both Output Streams

```bash
command > output.log 2>&1
```

### 🖆 Discard Output

```bash
command > /dev/null 2>&1
```

# 🗁 Command Pipelines

A pipeline sends the output of one command to another command as input.

### 🖆 Basic Pipeline

```bash
ls -la | less
```

### 🖆 Search Output

```bash
ps aux | grep Safari
```

### 🖆 Count Files

```bash
ls -1 | wc -l
```

### 🖆 Sort Output

```bash
ls -1 | sort
```

### 🖆 Filter Unique Values

```bash
printf "apple\nbanana\napple\n" | sort | uniq
```

Pipelines are useful for combining small Unix utilities into more complex operations.

# 🗁 Terminal Customization

Terminal can be customized to improve readability and productivity.

### 🖆 Appearance Profiles

Terminal supports profiles that control:

* Background color.
* Text color.
* Font.
* Cursor appearance.
* Window transparency.
* Selection colors.

### 🖆 Font Configuration

A monospace font is commonly used for command-line work.

Examples include:

* Menlo.
* Monaco.
* SF Mono.
* JetBrains Mono, when installed.
* Fira Code, when installed.

### 🖆 Keyboard Shortcuts

Common shortcuts include:

| Shortcut | Action |
|---|---|
| `Command + T` | Open a new tab |
| `Command + N` | Open a new window |
| `Command + K` | Clear scrollback |
| `Command + W` | Close the current tab or window |
| `Control + C` | Interrupt the foreground process |
| `Control + D` | Send end-of-file input |
| `Control + L` | Clear the visible terminal |

### 🖆 Useful Shell Aliases

Aliases provide shortcuts for frequently used commands.

Add these examples to `~/.zshrc`:

```bash
alias ll="ls -lah"
alias cls="clear"
alias gs="git status"
alias gp="git pull"
alias ..="cd .."
```

Reload the configuration:

```bash
source ~/.zshrc
```

# 🗁 Terminal Security

Terminal provides powerful access to the operating system. Commands can modify files, change configuration, and affect system availability.

### 🖆 Use sudo Carefully

Only use administrator privileges when required.

### 🖆 Understand Commands Before Execution

Inspect unfamiliar commands before running them, particularly commands involving deletion, permissions, disk operations, or system configuration.

### 🖆 Avoid Untrusted Scripts

Do not execute downloaded scripts without reviewing their contents and understanding their effects.

### 🖆 Protect Credentials

Avoid storing passwords, access tokens, and private keys directly in shell history or shared scripts.

### 🖆 Use Appropriate File Permissions

Restrict access to sensitive files.

For example:

```bash
chmod 600 ~/.ssh/id_ed25519
```

# 🗁 Practical Exercises

### 🖆 Exercise: Explore the Terminal Environment

Run:

```bash
whoami
hostname
pwd
echo "$SHELL"
uname -a
```

Record the output and identify the current user, hostname, directory, shell, and operating-system information.

### 🖆 Exercise: Practice Filesystem Operations

Create a practice directory:

```bash
mkdir -p ~/terminal-lab/files
cd ~/terminal-lab
```

Create files:

```bash
touch files/notes.txt
touch files/todo.txt
```

List the contents:

```bash
ls -lah files
```

Copy a file:

```bash
cp files/notes.txt files/notes-backup.txt
```

Rename a file:

```bash
mv files/todo.txt files/tasks.txt
```

### 🖆 Exercise: Practice Permissions

Create a script:

```bash
cat > hello.sh <<'EOF'
#!/bin/zsh

echo "Hello from macOS Terminal"
EOF
```

Make it executable:

```bash
chmod +x hello.sh
```

Execute it:

```bash
./hello.sh
```

Inspect its permissions:

```bash
ls -l hello.sh
```

### 🖆 Exercise: Inspect Processes

Run:

```bash
ps aux
top
```

Identify the process ID, user, CPU usage, and memory usage of selected processes.

### 🖆 Exercise: Inspect Networking

Run:

```bash
ifconfig
scutil --dns
netstat -rn
```

Identify active interfaces, DNS configuration, and routing information.

### 🖆 Exercise: Customize Zsh

Open the shell configuration:

```bash
nano ~/.zshrc
```

Add:

```bash
alias ll="ls -lah"
alias gs="git status"
```

Reload the configuration:

```bash
source ~/.zshrc
```

Test both aliases.

### 🖆 Exercise: Install Development Tools

Check whether Xcode Command Line Tools are installed:

```bash
xcode-select -p
```

If they are not installed, start the installation:

```bash
xcode-select --install
```

Verify Git availability:

```bash
git --version
```

# 🗁 Key Takeaways

* Terminal provides command-line access to macOS.
* Zsh is the default shell on modern macOS installations.
* macOS includes many Unix command-line utilities.
* Shell commands follow a command, options, and arguments structure.
* Filesystem commands support navigation and file management.
* Unix permissions control access to files and directories.
* Environment variables provide process-level configuration.
* Zsh configuration files customize the interactive shell.
* Xcode Command Line Tools provide essential development utilities.
* Homebrew simplifies third-party package management.
* Process and networking utilities help diagnose system behavior.
* Pipelines and redirection allow commands to be combined into efficient workflows.
* Terminal should be used with appropriate permissions and an understanding of command effects.

# 🗁 Further Reading

* [Apple Terminal User Guide](https://support.apple.com/guide/terminal/welcome/mac)
* [Apple Developer Documentation](https://developer.apple.com/documentation/)
* [Zsh Documentation](https://zsh.sourceforge.io/Doc/)
* [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
* [Homebrew Documentation](https://docs.brew.sh/)
* [The Open Group POSIX Specifications](https://pubs.opengroup.org/onlinepubs/9799919799/)
