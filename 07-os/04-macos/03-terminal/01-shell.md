# macOS Shell

A shell is a command-line interpreter that allows users to interact with the operating system by entering commands.

On macOS, the shell provides access to Unix utilities, filesystem operations, process management, scripting, development tools, and system administration capabilities.

The shell is commonly used through the Terminal application.

With a shell, you can:

* Navigate directories and manage files.
* Execute programs and system utilities.
* Manage processes and services.
* Configure the development environment.
* Automate repetitive tasks.
* Write scripts.
* Inspect system information.
* Connect to remote systems.

# 🗁 Shell Architecture

A shell acts as an interface between the user and the operating system.

When a command is entered, the shell interprets it and starts the requested program or performs a built-in operation.

A simplified execution flow:

```text
User
 |
 v
Terminal Application
 |
 v
Shell
 |
 +-- Parse Command
 |
 +-- Expand Variables and Patterns
 |
 +-- Resolve Command
 |
 +-- Execute Built-in or External Program
 |
 v
Operating System
 |
 v
Output
 |
 v
Terminal
```

The shell handles command interpretation, while the operating system manages processes, files, memory, devices, and other system resources.

# 🗁 Terminal and Shell

Terminal and shell are related but different concepts.

**Terminal**

A terminal is the application or interface through which users interact with a command-line environment.

On macOS, the built-in Terminal application is located at:

```text
/Applications/Utilities/Terminal.app
```

**Shell**

A shell is the program running inside the terminal that interprets commands.

Examples include:

* Zsh.
* Bash.
* Fish.
* Ksh.

A terminal can run different shells. Changing the shell does not require changing the terminal application.

# 🗁 Default macOS Shell

Zsh is the default login shell for newly created user accounts on modern macOS versions.

Its full name is Z Shell.

Zsh provides:

* Command history.
* Tab completion.
* Command-line editing.
* Globbing and pattern matching.
* Aliases and functions.
* Programmable completion.
* Shell scripting.
* Customization through configuration files.

Bash is also available on macOS and can be selected when needed.

# 🗁 Checking the Current Shell

Use the following commands to inspect the current shell.

Display the shell environment variable:

```bash
echo "$SHELL"
```

Display the current process:

```bash
ps -p $$
```

Display the shell version:

```bash
zsh --version
```

For Bash:

```bash
bash --version
```

The `SHELL` environment variable normally identifies the user's configured login shell. The current process information helps identify the shell currently executing the commands.

# 🗁 Opening Terminal

Terminal can be opened in several ways.

**Using Spotlight**

1. Press `Command + Space`.
2. Type `Terminal`.
3. Press Enter.

**Using Finder**

Navigate to:

```text
Applications
└── Utilities
    └── Terminal.app
```

**Using Launchpad**

1. Open Launchpad.
2. Find the Other or Utilities folder.
3. Select Terminal.

Once Terminal opens, a shell session starts.

# 🗁 Shell Prompt

The shell prompt indicates that the shell is ready to accept a command.

A typical prompt may look like:

```text
username@MacBook ~ %
```

Its components commonly represent:

| Component | Meaning |
|---|---|
| `username` | Current user |
| `MacBook` | Computer hostname |
| `~` | Current directory is the user's home directory |
| `%` | Common default Zsh prompt character |

Bash commonly uses `$` as its default user prompt.

The prompt can be customized through shell configuration.

# 🗁 Basic Shell Commands

Commands are entered at the shell prompt.

Display the current directory:

```bash
pwd
```

List directory contents:

```bash
ls
```

Display detailed directory information:

```bash
ls -lah
```

Display the current user:

```bash
whoami
```

Display the hostname:

```bash
hostname
```

Display the current date:

```bash
date
```

Display operating-system information:

```bash
uname -a
```

These commands provide basic information about the current shell environment and operating system.

# 🗁 Command Structure

A typical shell command consists of a command name, options, and arguments.

General structure:

```text
command [options] [arguments]
```

Example:

```bash
ls -lah ~/Documents
```

Components:

* `ls`: command.
* `-lah`: options.
* `~/Documents`: argument.

Options modify command behavior, while arguments identify the target or input.

Not every command requires options or arguments.

# 🗁 Command Options

Many Unix commands support short and long options.

For example:

```bash
ls -l
```

The `-l` option requests a detailed listing.

Another example:

```bash
ls --all
```

The `--all` option includes hidden directory entries.

Some commands support combining short options:

```bash
ls -lah
```

The available options depend on the individual command.

Consult its manual instead of assuming that every command supports the same option syntax.

# 🗁 Command Arguments

Arguments provide information to a command.

For example:

```bash
cd /Applications
```

Here, `/Applications` is the argument supplied to `cd`.

Another example:

```bash
mkdir Projects
```

The argument `Projects` specifies the directory to create.

Multiple arguments can be provided:

```bash
mkdir frontend backend database
```

This creates three directories in the current working directory.

# 🗁 Quoting and Spaces

Shells treat spaces as separators between command arguments.

When a path contains spaces, quote it to make it a single argument.

For example:

```bash
cd "/Applications/Utilities"
```

Single quotes preserve the literal content:

```bash
echo 'Hello from macOS'
```

Double quotes allow variable expansion:

```bash
echo "Home directory: $HOME"
```

Use a backslash to escape an individual space:

```bash
cd /Applications/Utilities
```

For a path containing a space:

```bash
cd /Applications/Some\ Application
```

Quoting is particularly important when working with filenames and directories containing spaces or special characters.

# 🗁 Command Execution

When a command is entered, the shell processes it and executes the requested operation.

For an external command, the shell generally:

1. Parses the command.
2. Performs expansions and word splitting.
3. Resolves the executable.
4. Starts the process.
5. Waits for it when appropriate.
6. Returns the command's exit status.

Shell built-ins are handled directly by the shell.

Examples of common built-ins include:

```bash
cd
echo
export
alias
type
```

The exact set of built-ins depends on the shell.

# 🗁 Built-in and External Commands

Shell commands can be built-ins or external programs.

**Built-in commands**

Built-ins are implemented inside the shell.

Examples:

```bash
cd
export
alias
pwd
```

**External commands**

External commands are executable programs available through the filesystem.

Examples:

```bash
ls
grep
find
curl
git
```

Some commands, such as `pwd`, may exist both as a shell built-in and as an external executable.

Identify how a command is resolved:

```bash
type cd
type ls
type git
```

For a more detailed command lookup:

```bash
command -v python3
```

# 🗁 Command Search Path

The `PATH` environment variable contains directories where the shell searches for executable commands.

Display the current path:

```bash
echo "$PATH"
```

A simplified example:

```text
/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
```

The shell searches these directories according to their configured order.

Display each directory separately:

```bash
printf '%s\n' "${PATH//:/\n}"
```

The syntax above is suitable for Zsh and Bash.

If two directories contain executables with the same name, the search order determines which one is normally selected.

# 🗁 Environment Variables

Environment variables provide configuration values to the shell and its child processes.

Common variables include:

| Variable | Purpose |
|---|---|
| `HOME` | User's home directory |
| `USER` | Current username |
| `SHELL` | Configured login shell |
| `PATH` | Executable search directories |
| `PWD` | Current working directory |
| `LANG` | Language and locale settings |
| `TERM` | Terminal type |
| `TMPDIR` | Temporary directory location |

Display an environment variable:

```bash
echo "$HOME"
```

List environment variables:

```bash
env
```

Set a variable for the current shell:

```bash
PROJECT_NAME="macOS-labs"
```

Export a variable to child processes:

```bash
export PROJECT_NAME
```

Or assign and export it together:

```bash
export PROJECT_NAME="macOS-labs"
```

Environment variables are inherited by child processes when exported.

# 🗁 Shell Variables

Shell variables store values within the current shell session.

Example:

```bash
project="hands-on-notes"
```

Display the variable:

```bash
echo "$project"
```

Shell variable names are case-sensitive.

For example:

```bash
name="Alice"
NAME="Bob"
```

These are two different variables.

A variable created without `export` is generally available only within the current shell and its execution context.

# 🗁 Command History

Shell history stores previously executed commands.

Display recent commands:

```bash
history
```

Search through history:

```bash
history | grep diskutil
```

Execute a previous command using its history number:

```bash
!123
```

Replace `123` with an actual history entry number.

Useful keyboard shortcuts include:

| Shortcut | Action |
|---|---|
| Up Arrow | Previous command |
| Down Arrow | Next command |
| `Control + R` | Search command history |
| `Control + A` | Move to beginning of line |
| `Control + E` | Move to end of line |
| `Control + U` | Clear text before cursor |
| `Control + K` | Clear text after cursor |
| `Control + W` | Delete previous word |

History behavior depends on shell configuration.

# 🗁 Tab Completion

Tab completion reduces typing and helps locate commands, files, and directories.

For example:

```bash
cd /Applications/Util
```

Press Tab to complete the directory name when the match is unambiguous.

In Zsh, Tab completion can provide suggestions and interactive selection depending on configuration.

Completion can work with:

* Commands.
* File paths.
* Directory names.
* Shell options.
* Git commands.
* Other configured completion definitions.

# 🗁 Command Chaining

Shell operators allow multiple commands to be executed in a sequence.

**Semicolon**

Runs commands sequentially regardless of the previous command's exit status.

```bash
pwd; ls; date
```

**AND operator**

Runs the next command only if the previous command succeeds.

```bash
mkdir project && cd project
```

**OR operator**

Runs the next command only if the previous command fails.

```bash
cd project || echo "Directory not found"
```

**Command grouping**

Commands can be grouped using parentheses:

```bash
(pwd; ls)
```

Commands inside parentheses execute in a subshell.

# 🗁 Input and Output

Shell commands use standard input and output streams.

| Stream | File Descriptor | Purpose |
|---|---:|---|
| Standard input | 0 | Input data |
| Standard output | 1 | Normal command output |
| Standard error | 2 | Error messages |

Display command output:

```bash
ls
```

Redirect standard output to a file:

```bash
ls > files.txt
```

Append output to a file:

```bash
date >> files.txt
```

Redirect standard error:

```bash
command-that-fails 2> errors.txt
```

Redirect both standard output and standard error:

```bash
command-that-fails > output.txt 2>&1
```

Understanding these streams is essential for shell scripting and automation.

# 🗁 Pipes

A pipe sends the standard output of one command to the standard input of another.

Example:

```bash
ls -la | grep Documents
```

Another example:

```bash
ps aux | grep Safari
```

A pipeline allows simple commands to be combined into more powerful operations.

# 🗁 Exit Status

Every completed command returns an exit status.

Conventionally:

* `0` indicates success.
* A nonzero value indicates failure or another condition.

Display the previous command's exit status:

```bash
echo $?
```

Example:

```bash
mkdir test-directory
echo $?
```

The result is normally `0` if the directory was created successfully.

Exit statuses are important in conditional execution and shell scripts.

# 🗁 Shell Configuration Files

Shell configuration files control startup behavior, environment variables, aliases, functions, and prompt appearance.

Common Zsh files include:

| File | Purpose |
|---|---|
| `~/.zshenv` | Environment configuration loaded by Zsh |
| `~/.zprofile` | Login-shell configuration |
| `~/.zshrc` | Interactive-shell configuration |
| `~/.zlogin` | Login-shell commands executed after `~/.zprofile` |

Bash uses different startup files, including:

* `~/.bash_profile`
* `~/.bashrc`
* `~/.profile`

Which files are loaded depends on whether the shell is a login shell, interactive shell, or both.

The next curriculum document covers Zsh configuration in greater detail.

# 🗁 Getting Help

macOS includes documentation tools for command-line utilities.

Display a manual page:

```bash
man ls
```

Search manual page descriptions:

```bash
man -k network
```

Display command help when supported:

```bash
diskutil help
```

Display documentation for a shell built-in:

```bash
help
```

The `help` command is available in Bash. Zsh provides its own built-in help facilities.

To leave a manual page, press `q`.

# 🗁 Running Commands with Elevated Privileges

Some administrative operations require elevated privileges.

The `sudo` command runs a command with the privileges permitted by the system's sudo configuration.

Example:

```bash
sudo systemsetup -getcomputername
```

The command may request the user's password.

Use elevated privileges only when required.

Avoid running ordinary development commands with `sudo` because doing so can create files owned by root and cause permission problems later.

# 🗁 Interrupting and Terminating Commands

A running foreground command can be interrupted using:

```text
Control + C
```

This sends an interrupt signal to the foreground process group.

Other useful terminal controls include:

| Shortcut | Purpose |
|---|---|
| `Control + C` | Interrupt foreground operation |
| `Control + D` | Send end-of-file input |
| `Control + Z` | Suspend foreground process |
| `Control + L` | Clear terminal display |

These controls affect terminal and process behavior differently.

For example, `Control + Z` suspends a process rather than terminating it.

# 🗁 Shell Scripting Introduction

A shell script is a text file containing commands that a shell can execute.

Example:

```bash
#!/bin/zsh

echo "macOS shell script"
echo "Current user: $(whoami)"
echo "Home directory: $HOME"
```

Save the script as:

```text
system-info.zsh
```

Run it using the shell:

```bash
zsh system-info.zsh
```

Alternatively, make it executable:

```bash
chmod +x system-info.zsh
```

Then execute it:

```bash
./system-info.zsh
```

The shebang identifies the interpreter used when the script is executed directly.

# 🗁 Practical Exercises

**Exercise 1: Identify Your Shell**

Run:

```bash
echo "$SHELL"
ps -p $$
zsh --version
```

Identify the configured login shell and the currently running shell process.

**Exercise 2: Explore Command Resolution**

Run:

```bash
type cd
type ls
type git
command -v python3
```

Identify which commands are built-ins and which are external programs.

**Exercise 3: Inspect Environment Variables**

Run:

```bash
echo "$HOME"
echo "$USER"
echo "$PATH"
env
```

Explain the purpose of each variable.

**Exercise 4: Practice Command Chaining**

Run:

```bash
mkdir shell-practice && cd shell-practice
pwd; date; ls
```

Observe how the commands execute.

**Exercise 5: Practice Redirection**

Run:

```bash
pwd > current-directory.txt
date >> current-directory.txt
cat current-directory.txt
```

Explain the difference between `>` and `>>`.

**Exercise 6: Practice Pipes**

Run:

```bash
ls -la /Applications | grep Utilities
```

Explain how output from the first command becomes input to the second.

**Exercise 7: Practice History and Completion**

Use the Up Arrow, Down Arrow, `Control + R`, and Tab while entering commands.

Observe how these features improve command-line productivity.

**Exercise 8: Create a Shell Script**

Create a file named `hello.zsh` containing:

```bash
#!/bin/zsh

echo "Welcome to macOS"
echo "User: $(whoami)"
echo "Home: $HOME"
echo "Date: $(date)"
```

Run it using:

```bash
zsh hello.zsh
```

# 🗁 Key Takeaways

* A shell is a command interpreter, while a terminal provides the interface.
* Zsh is the default login shell for newly created user accounts on modern macOS.
* Shell commands consist of command names, options, and arguments.
* Built-in commands are implemented by the shell; external commands are executable programs.
* `PATH` determines where the shell searches for executable commands.
* Environment variables configure the shell and its child processes.
* Command history and tab completion improve productivity.
* Pipes and redirection connect commands and manage input and output.
* Exit statuses indicate command success or failure.
* Shell configuration files control startup behavior.
* Shell scripts automate command-line tasks.

# 🗁 Further Reading

* [Zsh Documentation](https://zsh.sourceforge.io/Doc/)
* [Apple Terminal User Guide](https://support.apple.com/guide/terminal/welcome/mac)
* [Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
* [POSIX Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html)
* [macOS Command-Line Manual Pages](https://manp.gs/mac/)
