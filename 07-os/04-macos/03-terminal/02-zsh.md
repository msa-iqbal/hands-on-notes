# Zsh (Z Shell)

Zsh (Z Shell) is a Unix command-line shell designed for interactive use and scripting. It extends traditional shell functionality with advanced command-line editing, programmable completion, powerful globbing, configurable prompts, and extensive customization.

Zsh is the default login shell for newly created user accounts in modern macOS versions.

Zsh provides:

* Interactive command-line editing.
* Advanced tab completion.
* Command and directory history.
* Aliases and shell functions.
* Powerful filename expansion and globbing.
* Configurable prompts.
* Arrays and advanced parameter expansion.
* Shell scripting capabilities.
* Plugin and framework support.

# 🗁 Zsh Architecture

Zsh operates between the user and the operating system's command-execution environment.

Its basic execution model is:

```text
User
 |
 v
Terminal Emulator
 |
 v
Zsh Shell
 |
 +-- Parse command
 |
 +-- Expand variables and patterns
 |
 +-- Apply redirection and pipelines
 |
 +-- Execute built-in or external command
 |
 v
Operating System
 |
 v
Command Output
 |
 v
Terminal Emulator
 |
 v
User
```

Zsh can execute commands directly through built-ins or launch external programs available through the system's `PATH`.

# 🗁 Verify the Current Shell

Check the shell configured for the current account:

```zsh
dscl . -read /Users/$USER UserShell
```

Check the running shell process:

```zsh
echo $SHELL
ps -p $$
```

Check the installed Zsh version:

```zsh
zsh --version
```

Find the Zsh executable:

```zsh
which zsh
```

Common macOS Zsh locations include:

```text
/bin/zsh
/usr/bin/zsh
```

The actual executable location depends on the macOS installation and environment.

# 🗁 Zsh Startup Modes

Zsh has two important shell classifications:

* Login and non-login shells.
* Interactive and non-interactive shells.

These classifications determine which startup files Zsh reads.

A shell can be both interactive and a login shell.

**Login shell**

A login shell starts a login session and reads login-specific configuration files.

**Interactive shell**

An interactive shell provides a command prompt and accepts commands from the user.

**Non-interactive shell**

A non-interactive shell executes commands from scripts or supplied command strings without providing an interactive prompt.

Check whether the current shell is interactive:

```zsh
[[ -o interactive ]] && echo "Interactive shell" || echo "Non-interactive shell"
```

Check whether it is a login shell:

```zsh
[[ -o login ]] && echo "Login shell" || echo "Non-login shell"
```

Display the active shell options:

```zsh
setopt
```

# 🗁 Zsh Startup Files

Zsh uses several configuration files to initialize the shell.

| File | Purpose |
|---|---|
| `/etc/zshenv` | System-wide environment configuration |
| `~/.zshenv` | User environment configuration |
| `/etc/zprofile` | System-wide login-shell configuration |
| `~/.zprofile` | User login-shell configuration |
| `/etc/zshrc` | System-wide interactive-shell configuration |
| `~/.zshrc` | User interactive-shell configuration |
| `/etc/zlogin` | System-wide login initialization |
| `~/.zlogin` | User login initialization |
| `~/.zlogout` | User login-shell exit configuration |
| `/etc/zlogout` | System-wide login-shell exit configuration |

The `~` symbol represents the current user's home directory.

**Startup file execution order**

For a typical interactive login shell:

```text
/etc/zshenv
    |
~/.zshenv
    |
/etc/zprofile
    |
~/.zprofile
    |
/etc/zshrc
    |
~/.zshrc
    |
/etc/zlogin
    |
~/.zlogin
```

For an interactive non-login shell:

```text
/etc/zshenv
    |
~/.zshenv
    |
/etc/zshrc
    |
~/.zshrc
```

For a non-interactive shell, Zsh reads the environment files but does not normally read the interactive or login configuration files.

When a login shell exits, the logout files are processed.

Important distinctions:

* `~/.zshenv` is read by every Zsh invocation. Keep it lightweight and avoid commands that require an interactive terminal.
* `~/.zprofile` is appropriate for login-session environment initialization.
* `~/.zshrc` is the primary configuration file for interactive Zsh sessions.
* `~/.zlogin` runs after the interactive configuration files in a login shell.
* `~/.zlogout` is used when a login shell exits.

# 🗁 macOS Terminal and Login Shells

macOS Terminal commonly starts a login shell by default.

This means opening a new Terminal window or tab can execute both login and interactive startup configuration.

Inspect Terminal's shell startup behavior:

1. Open Terminal.
2. Open Terminal settings.
3. Select the Profiles section.
4. Select the active profile.
5. Open the Shell settings.
6. Review the startup command configuration.

You can also start specific shell modes manually:

```zsh
zsh
```

Starts a new interactive shell according to the invocation context.

```zsh
zsh -l
```

Starts a login shell.

```zsh
zsh -i
```

Starts an interactive shell.

```zsh
zsh -c 'echo "Hello from Zsh"'
```

Executes a command string.

# 🗁 Zsh Configuration Directory

Zsh configuration files are usually stored directly in the user's home directory.

```text
~
|
+-- .zshenv
|
+-- .zprofile
|
+-- .zshrc
|
+-- .zlogin
|
+-- .zlogout
|
+-- .zsh_history
|
+-- .config/
```

Some users organize additional configuration files under `~/.config/zsh/`.

For example:

```text
~/.config/zsh/
|
+-- aliases.zsh
|
+-- functions.zsh
|
+-- environment.zsh
|
+-- completion.zsh
|
+-- prompt.zsh
```

Load separate configuration files from `~/.zshrc`:

```zsh
source "$HOME/.config/zsh/aliases.zsh"
source "$HOME/.config/zsh/functions.zsh"
source "$HOME/.config/zsh/completion.zsh"
```

The `source` command executes the contents of another shell file in the current shell context.

# 🗁 Variables and Environment Variables

Zsh supports shell variables and exported environment variables.

Create a variable:

```zsh
name="Muhammad"
```

Read a variable:

```zsh
echo "$name"
```

Export a variable:

```zsh
export EDITOR="vim"
```

Environment variables are inherited by child processes.

Display an environment variable:

```zsh
echo "$EDITOR"
```

List environment variables:

```zsh
env
```

Display the current `PATH`:

```zsh
echo "$PATH"
```

Add a directory to the beginning of `PATH`:

```zsh
export PATH="$HOME/bin:$PATH"
```

In Zsh, the `path` array is tied to the `PATH` environment variable.

You can use array syntax to manage it:

```zsh
path=("$HOME/bin" $path)
```

This adds the directory without manually concatenating the string.

# 🗁 Arrays

Zsh supports indexed arrays.

Create an array:

```zsh
languages=(JavaScript TypeScript Python Go)
```

Access an element:

```zsh
echo $languages[1]
```

Zsh arrays use one-based indexing by default.

Display all elements:

```zsh
echo $languages
```

Display the number of elements:

```zsh
echo ${#languages}
```

Add an element:

```zsh
languages+=(Rust)
```

Iterate through an array:

```zsh
for language in $languages; do
    echo "$language"
done
```

Use quoted array expansion when preserving individual elements is important:

```zsh
for language in "${languages[@]}"; do
    print -r -- "$language"
done
```

# 🗁 Parameter Expansion

Parameter expansion retrieves or transforms variable values.

Basic expansion:

```zsh
name="Muhammad Iqbal"

echo "$name"
```

Get the length of a string:

```zsh
echo ${#name}
```

Provide a default value when a variable is unset or empty:

```zsh
echo ${username:-guest}
```

Provide a default value only when a variable is unset:

```zsh
echo ${username-guest}
```

Assign a default value when a variable is unset or empty:

```zsh
echo ${username:=guest}
```

Extract part of a string:

```zsh
filename="application.log"

echo ${filename%.log}
```

Replace part of a string:

```zsh
filename="application.log"

echo ${filename/log/txt}
```

These operations are useful for scripting, filename processing, and configuration management.

# 🗁 Aliases

Aliases provide shortcuts for frequently used commands.

Define an alias:

```zsh
alias ll="ls -lah"
```

Create a directory-listing shortcut:

```zsh
alias la="ls -A"
```

Create a Git shortcut:

```zsh
alias gs="git status"
```

Display a defined alias:

```zsh
alias ll
```

List all aliases:

```zsh
alias
```

Remove an alias:

```zsh
unalias ll
```

Aliases created interactively are temporary. To make them persistent, add them to `~/.zshrc`.

Example:

```zsh
# Directory shortcuts
alias ll="ls -lah"
alias la="ls -A"

# Git shortcuts
alias gs="git status"
alias ga="git add"
alias gc="git commit"
alias gp="git push"
```

# 🗁 Shell Functions

Functions group commands into reusable operations.

Define a function:

```zsh
function greet() {
    echo "Hello, $1"
}
```

Call the function:

```zsh
greet Muhammad
```

Create a directory and enter it:

```zsh
function mkcd() {
    mkdir -p "$1" && cd "$1"
}
```

Use it:

```zsh
mkcd projects
```

Create a function that displays the current directory:

```zsh
function croot() {
    cd "$(git rev-parse --show-toplevel 2>/dev/null)" || return
}
```

Functions can accept positional arguments:

* `$1` represents the first argument.
* `$2` represents the second argument.
* `$@` represents all arguments.
* `$#` represents the number of arguments.

Use `"$@"` when forwarding arguments while preserving their individual boundaries.

# 🗁 Zsh Options

Zsh provides shell options that change interactive behavior.

Enable an option:

```zsh
setopt AUTO_CD
```

Disable an option:

```zsh
unsetopt AUTO_CD
```

Display enabled options:

```zsh
setopt
```

Common options include:

| Option | Description |
|---|---|
| `AUTO_CD` | Enter a directory by typing its path |
| `AUTO_PUSHD` | Automatically push directories onto the directory stack |
| `APPEND_HISTORY` | Append history entries to the history file |
| `SHARE_HISTORY` | Share command history between shell sessions |
| `HIST_IGNORE_DUPS` | Ignore consecutive duplicate commands |
| `HIST_IGNORE_SPACE` | Ignore commands beginning with a space |
| `INTERACTIVE_COMMENTS` | Allow comments in interactive commands |
| `NO_BEEP` | Disable terminal bell behavior |

Example configuration:

```zsh
setopt AUTO_CD
setopt AUTO_PUSHD
setopt APPEND_HISTORY
setopt HIST_IGNORE_DUPS
setopt HIST_IGNORE_SPACE
setopt INTERACTIVE_COMMENTS
unsetopt BEEP
```

Add persistent options to `~/.zshrc`.

# 🗁 Command History

Zsh maintains a history of previously executed commands.

Display command history:

```zsh
history
```

Display recent commands:

```zsh
history 20
```

Search previous commands:

```zsh
fc -l
```

Search interactively with the usual terminal history shortcuts:

* `Up Arrow` — previous command.
* `Down Arrow` — next command.
* `Ctrl + R` — reverse history search in common Zsh configurations.

Configure history in `~/.zshrc`:

```zsh
HISTFILE="$HOME/.zsh_history"
HISTSIZE=10000
SAVEHIST=10000

setopt APPEND_HISTORY
setopt SHARE_HISTORY
setopt HIST_IGNORE_DUPS
setopt HIST_IGNORE_SPACE
setopt HIST_REDUCE_BLANKS
```

The variables have different roles:

* `HISTFILE` specifies the history file.
* `HISTSIZE` controls the number of history entries retained in memory.
* `SAVEHIST` controls how many entries are saved to the history file.

# 🗁 History Expansion

Zsh supports history expansion using the `!` character.

Execute the previous command:

```zsh
!!
```

Execute the previous command with `sudo`:

```zsh
sudo !!
```

Reference a command by its history number:

```zsh
!42
```

Use the previous command's final argument:

```zsh
!$
```

Display the previous command without executing it:

```zsh
print -r -- "Previous command: !!"
```

History expansion can be disabled or behave differently depending on shell configuration and quoting.

# 🗁 Tab Completion

Zsh provides programmable command completion.

Completion can suggest:

* Commands.
* Files and directories.
* Command options.
* Process names.
* Users and groups.
* Git branches and other repository information.
* Arguments supported by configured completion definitions.

Press `Tab` to request completion.

For example:

```zsh
cd Doc<Tab>
```

Zsh may complete the directory name when the match is unambiguous.

Enable the completion system in `~/.zshrc`:

```zsh
autoload -Uz compinit
compinit
```

Explanation:

* `autoload` marks a function for automatic loading.
* `-U` prevents alias expansion while loading the function.
* `-z` selects Zsh-style autoloading.
* `compinit` initializes the completion system.

Completion initialization should normally be performed once in the interactive shell configuration.

# 🗁 Globbing and Filename Expansion

Zsh supports powerful filename pattern matching.

Match all `.txt` files:

```zsh
print -l -- *.txt
```

Match files beginning with `app`:

```zsh
print -l -- app*
```

Match files with one-character extensions:

```zsh
print -l -- *.?
```

Match files ending in `.log` or `.txt`:

```zsh
print -l -- *.(log|txt)
```

Enable recursive globbing:

```zsh
setopt GLOBSTARSHORT
```

A recursive glob can also be written using `**`:

```zsh
print -l -- **/*.md
```

Zsh supports glob qualifiers that filter matches.

List regular files:

```zsh
print -l -- *(.)
```

List directories:

```zsh
print -l -- *(/)
```

List executable files:

```zsh
print -l -- *(*)
```

List symbolic links:

```zsh
print -l -- *(@)
```

Globbing is useful for file selection, automation, and command-line workflows.

# 🗁 Brace Expansion

Brace expansion generates multiple strings from a single expression.

Generate a list of names:

```zsh
echo {development,staging,production}
```

Generate numbered values:

```zsh
echo {1..10}
```

Generate padded numbers:

```zsh
echo {01..10}
```

Create multiple directories:

```zsh
mkdir -p project/{src,tests,docs,config}
```

Generate combinations:

```zsh
echo {frontend,backend}-{development,production}
```

Brace expansion occurs before normal command execution and is useful for repetitive operations.

# 🗁 Prompt Customization

The Zsh prompt is controlled through the `PROMPT` variable.

Set a basic prompt:

```zsh
PROMPT="%n@%m %1~ %# "
```

Common prompt escape sequences include:

| Escape | Meaning |
|---|---|
| `%n` | Current username |
| `%m` | Hostname |
| `%M` | Full hostname |
| `%1~` | Current directory |
| `%~` | Current directory relative to home |
| `%#` | `#` for privileged shells, otherwise `%` |
| `%?` | Previous command's exit status |
| `%T` | Current time |

Add colors:

```zsh
PROMPT="%F{green}%n%f %F{blue}%1~%f %# "
```

Configure the prompt in `~/.zshrc` to make it persistent.

# 🗁 Directory Navigation

Zsh provides directory-navigation features beyond basic `cd`.

Change directory:

```zsh
cd ~/Documents
```

Return to the previous directory:

```zsh
cd -
```

Display the directory stack:

```zsh
dirs -v
```

Push a directory onto the stack:

```zsh
pushd ~/Projects
```

Return to the previous directory:

```zsh
popd
```

Enable automatic directory changes:

```zsh
setopt AUTO_CD
```

With `AUTO_CD` enabled, typing a directory name can change into it without explicitly using `cd`.

# 🗁 Zsh Frameworks and Plugins

Zsh can be extended through third-party frameworks and plugin managers.

Frameworks simplify configuration by providing reusable plugins, themes, and completion features.

Common choices include:

| Framework or Manager | Description |
|---|---|
| Oh My Zsh | Popular community-driven Zsh configuration framework |
| Prezto | Modular configuration framework for Zsh |
| Zinit | Zsh plugin manager with advanced loading capabilities |
| Antidote | Plugin manager focused on efficient plugin loading |
| Zplug | Plugin manager for managing Zsh extensions |

These tools are optional. Zsh works without any framework.

# 🗁 Oh My Zsh

Oh My Zsh is a community-driven framework for managing Zsh configuration.

It provides:

* Themes.
* Plugins.
* Aliases.
* Completion enhancements.
* Configuration conventions.

Its main configuration file is:

```text
~/.zshrc
```

A typical configuration includes:

```zsh
export ZSH="$HOME/.oh-my-zsh"

ZSH_THEME="robbyrussell"

plugins=(
    git
    macos
    z
)

source "$ZSH/oh-my-zsh.sh"
```

The `plugins` array enables selected plugins.

The `ZSH_THEME` variable selects the prompt theme.

Oh My Zsh is an optional framework, not part of the macOS operating system itself.

# 🗁 Syntax Checking and Troubleshooting

Zsh provides several ways to diagnose configuration and script problems.

Check the syntax of a script without executing it:

```zsh
zsh -n script.zsh
```

Execute a script with command tracing:

```zsh
zsh -x script.zsh
```

Display the current shell options:

```zsh
setopt
```

Display the command resolution path:

```zsh
whence -v git
```

Display the location of a command:

```zsh
command -v git
```

Reload the current interactive configuration:

```zsh
source ~/.zshrc
```

Common problems include:

| Problem | Possible Cause | Investigation |
|---|---|---|
| Command not found | Incorrect `PATH` | Inspect `$PATH` |
| Alias not working | Alias not loaded | Run `alias` |
| Completion unavailable | Completion system not initialized | Check `compinit` |
| Prompt not updating | Incorrect prompt configuration | Inspect `PROMPT` |
| Slow shell startup | Expensive initialization or plugins | Trace startup commands |
| Configuration syntax error | Invalid Zsh syntax | Run `zsh -n ~/.zshrc` |

# 🗁 Startup Performance

A heavily customized Zsh environment can increase terminal startup time.

Common causes include:

* Loading too many plugins.
* Repeatedly initializing completion.
* Running expensive external commands.
* Performing network operations during startup.
* Loading large configuration files.
* Running unnecessary initialization scripts.

Trace startup behavior:

```zsh
zsh -xlic exit
```

This starts an interactive login shell, enables tracing, and exits.

For more detailed startup profiling, use Zsh's profiling support:

```zsh
zmodload zsh/zprof
```

Place this near the beginning of `~/.zshrc`, then add:

```zsh
zprof
```

at the end of the configuration file.

Open a new interactive shell to inspect the profiling output.

Remove the profiling statements after diagnosing the startup bottlenecks.

# 🗁 Practical Configuration Example

The following is a simple baseline configuration for `~/.zshrc`.

```zsh
# History
HISTFILE="$HOME/.zsh_history"
HISTSIZE=10000
SAVEHIST=10000

setopt APPEND_HISTORY
setopt SHARE_HISTORY
setopt HIST_IGNORE_DUPS
setopt HIST_IGNORE_SPACE

# Shell behavior
setopt AUTO_CD
setopt AUTO_PUSHD
setopt INTERACTIVE_COMMENTS
unsetopt BEEP

# PATH
path=("$HOME/bin" $path)

# Editor
export EDITOR="vim"
export VISUAL="vim"

# Aliases
alias ll="ls -lah"
alias la="ls -A"
alias gs="git status"
alias ..="cd .."

# Functions
function mkcd() {
    mkdir -p "$1" && cd "$1"
}

# Completion
autoload -Uz compinit
compinit

# Prompt
PROMPT="%F{green}%n%f %F{blue}%1~%f %# "
```

This configuration provides a practical starting point. Add more options, aliases, functions, and plugins as needed.

# 🗁 Best Practices

* Keep `~/.zshenv` minimal because it is loaded by every Zsh invocation.
* Put interactive configuration in `~/.zshrc`.
* Use `~/.zprofile` for login-session initialization.
* Avoid duplicating configuration across startup files.
* Quote variables when expanding values that may contain spaces.
* Use `"$@"` when forwarding function arguments.
* Avoid repeatedly modifying `PATH` with duplicate entries.
* Load only the plugins you actually need.
* Keep custom functions in separate files when configuration becomes large.
* Use version control to manage and back up shell configuration.
* Test configuration changes in a new terminal session.
* Use `zsh -n` to check script syntax before execution.

# 🗁 Practical Exercises

1. Check the installed Zsh version and executable location.
2. Identify whether the current shell is interactive and a login shell.
3. Inspect the Zsh startup files in your home directory.
4. Create a custom alias for listing files.
5. Write a function that creates a directory and enters it.
6. Configure command history with a persistent history file.
7. Initialize Zsh's completion system.
8. Customize the prompt to display the username and current directory.
9. Use arrays to manage a list of development tools.
10. Write a script that uses parameter expansion and command-line arguments.
11. Experiment with recursive globbing and filename qualifiers.
12. Measure shell startup performance and identify unnecessary initialization.

# 🗁 Summary

Zsh is a powerful command-line shell that provides advanced interactive features and scripting capabilities.

Its most important concepts include:

* Startup modes and configuration files.
* Environment variables and arrays.
* Parameter expansion.
* Aliases and functions.
* Shell options.
* Command history.
* Programmable completion.
* Globbing and brace expansion.
* Prompt customization.
* Frameworks and plugins.
* Troubleshooting and startup optimization.

Understanding Zsh makes macOS terminal usage more productive and provides a flexible foundation for command-line development and automation.
