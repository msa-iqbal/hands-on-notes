# Linux Shell

The Linux shell is a command-line interpreter that provides an interface between users and the operating system. It accepts commands, interprets them, launches programs, manages input and output, and supports automation through shell scripts.

The shell is an essential tool for Linux system administration, software development, server management, and DevOps workflows.

Understanding how shells work makes it easier to navigate Linux systems, automate repetitive tasks, troubleshoot problems, and manage remote servers.

# 🗁 What Is a Shell?

A shell is a program that interprets commands and provides an environment for interacting with an operating system.

When a user enters a command, the shell typically:

1. Reads the command.
2. Parses its syntax.
3. Expands variables and special expressions.
4. Determines which command or program to execute.
5. Starts the requested process.
6. Handles input, output, and exit status.

Example:

```bash
ls -la /home
```

The shell interprets this command and executes the `ls` program with the supplied arguments.

# 🗁 Shell and Terminal

A shell and a terminal are related but different concepts.

* **Terminal:** Provides the interface through which users enter text and receive output.
* **Shell:** Interprets commands entered through the terminal.
* **Operating system kernel:** Performs privileged operations requested by programs.

A terminal emulator can run different shells, and a shell can operate without a graphical terminal.

Example:

```text
+-----------------------------------+
|          Terminal Emulator        |
|                                   |
|  user@linux:~$ ls -la             |
|                                   |
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
|              Shell                |
|        Parses and executes        |
|             commands              |
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
|             Programs              |
|          ls, grep, cat            |
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
|              Kernel               |
|       Processes and resources     |
+-----------------------------------+
```

# 🗁 Common Linux Shells

Linux supports several command interpreters. They differ in syntax, interactive features, scripting capabilities, and configuration.

| Shell | Description | Common Use |
|---|---|---|
| Bash | Bourne Again Shell | General Linux administration and scripting |
| Zsh | Z Shell | Interactive command-line productivity |
| Fish | Friendly Interactive Shell | User-friendly interactive environment |
| Dash | Debian Almquist Shell | Lightweight POSIX-oriented scripting |
| Ksh | KornShell | Unix scripting and administration |
| Tcsh | Enhanced C shell | C-shell-compatible interactive environments |

# 🗁 Bash

Bash is one of the most widely used shells in Linux environments.

It provides:

* Command execution.
* Variables.
* Functions.
* Conditional statements.
* Loops.
* Command substitution.
* Pipelines.
* Input and output redirection.
* Job control.
* Shell scripting.

Check whether Bash is installed:

```bash
bash --version
```

Start a Bash session:

```bash
bash
```

Exit the current Bash session:

```bash
exit
```

Display the current shell process:

```bash
ps -p $$
```

# 🗁 Zsh

Zsh is an advanced shell with extensive interactive customization.

Common features include:

* Advanced command completion.
* Powerful globbing.
* Configurable prompts.
* Command history improvements.
* Plugin support.
* Extensive customization.

Check its version:

```bash
zsh --version
```

Start Zsh:

```bash
zsh
```

Its primary configuration file is:

```text
~/.zshrc
```

# 🗁 Fish

Fish is designed to provide a user-friendly interactive command-line experience.

Common features include:

* Autosuggestions.
* Syntax highlighting.
* Interactive completion.
* User-friendly defaults.
* Simple configuration.

Check its version:

```bash
fish --version
```

Start Fish:

```bash
fish
```

Its main configuration directory is:

```text
~/.config/fish/
```

Fish has its own scripting syntax, so Bash scripts are not necessarily compatible with Fish.

# 🗁 Identify the Current Shell

Several commands can help identify the shell environment.

**Display the configured login shell**

```bash
echo "$SHELL"
```

This typically reports the user's configured login shell, not necessarily the shell currently executing.

**Display the current shell process**

```bash
ps -p $$ -o pid,comm,args
```

**Display the current process name**

```bash
echo "$0"
```

The value of `$0` depends on how the shell was started and whether it is running interactively or as a script.

**Inspect the account's configured login shell**

```bash
getent passwd "$USER"
```

The final field of the returned account entry identifies the configured login shell.

# 🗁 Shell Variables

Shell variables store values that can be used in commands and scripts.

Create a variable:

```bash
username="developer"
```

Display its value:

```bash
echo "$username"
```

Variables are referenced using `$`.

```bash
project="hands-on-notes"

echo "Current project: $project"
```

Important syntax rules:

* Do not put spaces around `=` when assigning a shell variable.
* Use quotes when values contain spaces or special characters.
* Prefer `"$variable"` when expanding variables to preserve whitespace safely.

Example:

```bash
directory="/home/developer/my project"

mkdir -p "$directory"
```

# 🗁 Environment Variables

Environment variables are values made available to processes launched by the current environment.

Common environment variables include:

| Variable | Purpose |
|---|---|
| `HOME` | User's home directory |
| `USER` | Current username in common environments |
| `SHELL` | Configured login shell |
| `PATH` | Directories searched for executables |
| `PWD` | Current working directory |
| `OLDPWD` | Previous working directory |
| `LANG` | Locale setting |
| `TERM` | Terminal type |
| `EDITOR` | Preferred text editor in many applications |

Display an environment variable:

```bash
echo "$HOME"
```

Display all exported environment variables:

```bash
printenv
```

Create a shell variable:

```bash
APP_NAME="inventory-api"
```

Export it so child processes inherit it:

```bash
export APP_NAME
```

Or assign and export it in one operation:

```bash
export APP_ENV="development"
```

Remove an exported variable:

```bash
unset APP_ENV
```

# 🗁 PATH Variable

The `PATH` variable contains a colon-separated list of directories that the shell searches when resolving executable command names.

Display it:

```bash
echo "$PATH"
```

Example:

```text
/usr/local/bin:/usr/bin:/bin:/usr/local/sbin:/usr/sbin
```

Add a directory for the current shell session:

```bash
export PATH="$HOME/bin:$PATH"
```

This places the user's `bin` directory before the existing search directories.

Find a command's location:

```bash
command -v python3
command -v git
command -v bash
```

A command may also be resolved through a shell function or alias, so `command -v` is useful when inspecting command resolution.

# 🗁 Shell Command Execution

A shell command generally contains a command name and optional arguments.

General structure:

```text
command [options] [arguments]
```

Example:

```bash
ls -lah /var/log
```

Components:

* `ls`: Command name.
* `-l`: Long listing format.
* `-a`: Include hidden entries.
* `-h`: Human-readable sizes.
* `/var/log`: Target directory.

Commands can be built into the shell or provided by external programs.

**Shell built-ins**

Examples:

```bash
cd
echo
export
read
alias
type
```

**External commands**

Examples:

```bash
ls
grep
find
curl
ps
```

Identify how a command is resolved:

```bash
type cd
type ls
```

# 🗁 Aliases

Aliases provide shortcuts for frequently used commands.

Create an alias:

```bash
alias ll='ls -lah'
```

Use it:

```bash
ll
```

Display defined aliases:

```bash
alias
```

Remove an alias:

```bash
unalias ll
```

To make an alias persistent in Bash, add it to:

```text
~/.bashrc
```

Example:

```bash
alias ll='ls -lah'
alias gs='git status'
alias ..='cd ..'
```

Reload the configuration:

```bash
source ~/.bashrc
```

# 🗁 Command History

Shell history stores previously executed commands.

Display history:

```bash
history
```

Search history interactively in Bash:

```text
Ctrl + R
```

Execute a previous command by its history number:

```bash
!125
```

Execute the most recent command again:

```bash
!!
```

Search history entries:

```bash
history | grep docker
```

Bash commonly stores persistent history in:

```text
~/.bash_history
```

History behavior depends on shell configuration and session settings.

# 🗁 Command Substitution

Command substitution captures the output of a command and uses it as part of another command.

Modern syntax:

```bash
current_date=$(date)
echo "$current_date"
```

Traditional syntax:

```bash
current_date=`date`
echo "$current_date"
```

The `$(...)` form is preferred because it is easier to read and supports nesting more clearly.

Example:

```bash
kernel_version=$(uname -r)

echo "Running kernel: $kernel_version"
```

# 🗁 Quoting and Escaping

Quoting controls how the shell interprets spaces, variables, wildcard characters, and special symbols.

**Single quotes**

Single quotes preserve the literal contents of a string.

```bash
echo '$HOME'
```

Output:

```text
$HOME
```

**Double quotes**

Double quotes allow variable and command substitution while protecting most whitespace and wildcard characters.

```bash
echo "Home directory: $HOME"
```

**Backslash escaping**

A backslash can prevent special interpretation of the following character.

```bash
echo "Price: \$50"
```

**Quoting comparison**

| Syntax | Variable Expansion | Special Character Handling |
|---|---|---|
| `'text'` | No | Mostly literal |
| `"text"` | Yes | Most shell metacharacters protected |
| `\character` | Depends on context | Escapes the next character |

Quoting is particularly important when working with filenames containing spaces or user-supplied input.

# 🗁 Input and Output Streams

Linux programs commonly use three standard streams.

| Stream | File Descriptor | Purpose |
|---|---:|---|
| Standard input (`stdin`) | 0 | Input to a program |
| Standard output (`stdout`) | 1 | Normal program output |
| Standard error (`stderr`) | 2 | Error messages |

These streams allow programs to work together through pipes and redirection.

# 🗁 Output Redirection

Redirect standard output into a file:

```bash
ls -la > files.txt
```

Append output to a file:

```bash
date >> activity.log
```

Redirect standard error:

```bash
ls /missing-directory 2> errors.log
```

Redirect both standard output and standard error:

```bash
command > output.log 2>&1
```

Discard standard output:

```bash
command > /dev/null
```

Discard both output streams:

```bash
command > /dev/null 2>&1
```

# 🗁 Input Redirection

Read input from a file:

```bash
sort < names.txt
```

Send file contents to a command:

```bash
wc -l < access.log
```

Input redirection allows a program to receive data without requiring interactive keyboard input.

# 🗁 Pipes

A pipe passes the standard output of one command to the standard input of another.

Example:

```bash
ps aux | grep nginx
```

This sends the process listing into `grep`, which filters matching lines.

Other examples:

```bash
# Count files in the current directory
ls | wc -l

# Find a specific process
ps aux | grep postgres

# Search log entries
cat application.log | grep ERROR

# Display the largest disk usage entries
du -ah /var | sort -h | tail -n 10
```

For simple file searches, `grep` can read files directly without using `cat`:

```bash
grep ERROR application.log
```

# 🗁 Command Chaining

The shell supports operators for combining commands.

**Semicolon (`;`)**

Executes commands sequentially regardless of earlier command success.

```bash
mkdir project; cd project; pwd
```

**AND (`&&`)**

Executes the next command only when the previous command succeeds.

```bash
mkdir project && cd project
```

**OR (`||`)**

Executes the next command only when the previous command fails.

```bash
cd /missing-directory || echo "Directory not found"
```

**Background execution (`&`)**

Starts a command asynchronously relative to the current shell.

```bash
sleep 60 &
```

# 🗁 Exit Status

Commands return an exit status indicating their result.

Conventionally:

* `0`: Success.
* Nonzero: Failure or another condition.

Inspect the most recent command's exit status:

```bash
echo "$?"
```

Example:

```bash
mkdir project
echo "$?"
```

Use exit status in conditional execution:

```bash
mkdir project && echo "Directory created successfully"
```

# 🗁 Shell Functions

Functions group commands under a reusable name.

Define a function:

```bash
greet() {
    echo "Hello, developer!"
}
```

Execute it:

```bash
greet
```

Functions can accept arguments:

```bash
create_project() {
    mkdir -p "$1"
    cd "$1" || return
    touch README.md
}
```

Use it:

```bash
create_project my-project
```

In Bash, positional parameters such as `$1`, `$2`, and `$@` provide access to function arguments.

# 🗁 Shell Configuration Files

Shell configuration files define environment variables, aliases, functions, prompts, and other preferences.

Common Bash files include:

| File | Purpose |
|---|---|
| `/etc/profile` | System-wide login-shell configuration |
| `/etc/bash.bashrc` | System-wide interactive Bash configuration on some distributions |
| `~/.profile` | User login environment configuration |
| `~/.bash_profile` | User Bash login configuration, if present |
| `~/.bash_login` | Alternative Bash login configuration |
| `~/.bashrc` | User interactive Bash configuration |
| `~/.bash_logout` | Commands executed when a login Bash shell exits |

Bash login shells read the first available user login configuration file among `.bash_profile`, `.bash_login`, and `.profile`, according to Bash's startup rules.

Interactive non-login Bash shells typically read `~/.bashrc`.

The exact configuration setup may differ between distributions.

# 🗁 Interactive and Non-Interactive Shells

**Interactive shell**

An interactive shell allows users to enter commands and receive immediate output.

Example:

```bash
bash
```

**Non-interactive shell**

A non-interactive shell executes commands from a script or command argument.

Example:

```bash
bash -c 'echo "Running a command"'
```

Check whether the current Bash shell is interactive:

```bash
case $- in
    *i*) echo "Interactive shell" ;;
    *)   echo "Non-interactive shell" ;;
esac
```

# 🗁 Job Control

Job control allows interactive shells to manage foreground and background processes.

Run a command in the background:

```bash
sleep 300 &
```

Display shell jobs:

```bash
jobs
```

Bring a job to the foreground:

```bash
fg %1
```

Suspend a foreground process:

```text
Ctrl + Z
```

Resume a suspended job in the background:

```bash
bg %1
```

Terminate a job:

```bash
kill %1
```

Job identifiers are local to the shell session. They are different from operating system process IDs.

# 🗁 Shell Scripting Introduction

A shell script is a file containing commands that a shell executes.

Create a file named `hello.sh`:

```bash
#!/usr/bin/env bash

echo "Hello from Linux shell scripting!"
```

Make it executable:

```bash
chmod +x hello.sh
```

Execute it:

```bash
./hello.sh
```

Alternatively:

```bash
bash hello.sh
```

The first line is called a shebang. It identifies the interpreter used when the script is executed directly.

# 🗁 Practical Exercises

**Exercise 1: Identify your shell**

```bash
echo "$SHELL"
ps -p $$ -o pid,comm,args
```

Compare the configured login shell with the currently executing shell.

**Exercise 2: Create shell variables**

```bash
username="developer"
project="hands-on-notes"

echo "User: $username"
echo "Project: $project"
```

Create additional variables and experiment with quoting.

**Exercise 3: Configure environment variables**

```bash
export APP_ENV="development"
export APP_NAME="inventory-api"

printenv APP_ENV
printenv APP_NAME
```

Launch another process and inspect whether it inherits the exported variables.

**Exercise 4: Create command aliases**

```bash
alias ll='ls -lah'
alias gs='git status'
alias ..='cd ..'

alias
```

Add useful aliases to your Bash configuration file.

**Exercise 5: Practice pipes and redirection**

```bash
ls -la > directory.txt
grep ERROR application.log > errors.txt
ps aux | grep nginx
df -h | sort
```

Observe how output flows between commands and files.

**Exercise 6: Create a shell function**

```bash
project_info() {
    echo "Project: $1"
    echo "Current directory: $PWD"
    echo "Kernel: $(uname -r)"
}

project_info hands-on-notes
```

Modify the function to accept additional arguments.

**Exercise 7: Create a Bash script**

```bash
#!/usr/bin/env bash

echo "System Information"
echo "------------------"

echo "User: $(whoami)"
echo "Hostname: $(hostname)"
echo "Kernel: $(uname -r)"
echo "Date: $(date)"
echo "Uptime: $(uptime -p)"
```

Save it as `system-info.sh`, make it executable, and run it.

# 🗁 Knowledge Check

1. What is a Linux shell?
2. What is the difference between a shell and a terminal?
3. What are the main differences between Bash, Zsh, and Fish?
4. What is the difference between a shell variable and an environment variable?
5. What is the purpose of the `PATH` variable?
6. What is command substitution?
7. What is the difference between single quotes and double quotes?
8. What are standard input, standard output, and standard error?
9. What is the difference between `>`, `>>`, and `2>`?
10. What does the `&&` operator do?
11. What does an exit status of `0` indicate?
12. What is the purpose of a shell function?
13. What is the difference between an interactive and non-interactive shell?
14. What is the purpose of a shebang?
15. How does shell job control work?

# 🗁 Key Takeaways

* A shell interprets commands and provides an interface for interacting with Linux.
* Bash, Zsh, and Fish are common shells with different capabilities and scripting syntax.
* Shell variables and environment variables help configure commands and applications.
* `PATH` controls executable lookup through configured directories.
* Pipes and redirection connect programs and control data flow.
* Aliases and functions improve command-line productivity.
* Exit statuses support conditional command execution and error handling.
* Shell scripting enables automation of repetitive administrative and development tasks.

# 🗁 Further Reading

* [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
* [Bash Startup Files](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html)
* [Zsh Documentation](https://zsh.sourceforge.io/Doc/)
* [Fish Shell Documentation](https://fishshell.com/docs/current/)
* [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/)
* [Advanced Bash-Scripting Guide](https://tldp.org/LDP/abs/html/)
