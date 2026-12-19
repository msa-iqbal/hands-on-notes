# Zsh Shortcuts

Zsh (Z Shell) is a powerful Unix shell that provides advanced command-line editing, history management, completion, globbing, and customization features.

Zsh supports Emacs-style and Vi-style command-line editing. It also provides additional widgets and key bindings through its built-in line editor, ZLE (Zsh Line Editor).

This reference covers commonly used Zsh shortcuts, default key bindings, history navigation, command completion, and customization.

# 🗁 Zsh Key Binding Fundamentals

Zsh uses ZLE to process keyboard input and edit command lines.

| Notation | Meaning |
|---|---|
| `Ctrl + A` | Hold Ctrl and press A |
| `Alt + B` | Hold Alt and press B |
| `Esc`, then `B` | Press Esc, release it, then press B |
| `Ctrl + X`, then `Ctrl + E` | Press the first combination, release, then press the second |
| `Meta` | Usually represented by Alt or Esc |
| `C-x` | Emacs notation for Ctrl + X |
| `M-x` | Emacs notation for Meta + X |

Zsh's default key bindings depend on the selected editing mode and configuration. Many installations use Emacs-style bindings by default.

# 🗁 Basic Cursor Movement

These shortcuts move the cursor within the current command line.

| Shortcut | ZLE Widget | Description |
|---|---|---|
| `Ctrl + A` | `beginning-of-line` | Move to the beginning of the line |
| `Ctrl + E` | `end-of-line` | Move to the end of the line |
| `Ctrl + B` | `backward-char` | Move one character backward |
| `Ctrl + F` | `forward-char` | Move one character forward |
| `Alt + B` | `backward-word` | Move one word backward |
| `Alt + F` | `forward-word` | Move one word forward |
| `Ctrl + XX` | `exchange-point-and-mark` | Exchange the cursor position with the mark |

**Example:**

```bash
# Current command
git commit -m "Initial commit"

# Ctrl + A
# Move to the beginning

# Ctrl + E
# Move to the end

# Alt + B
# Move backward one word
```

# 🗁 Text Deletion and Editing

Zsh provides line-editing widgets for deleting characters, words, and sections of a command.

| Shortcut | ZLE Widget | Description |
|---|---|---|
| `Backspace` | `backward-delete-char` | Delete the character before the cursor |
| `Ctrl + H` | `backward-delete-char` | Delete the character before the cursor |
| `Ctrl + D` | `delete-char` | Delete the character under the cursor |
| `Ctrl + W` | `backward-kill-word` | Delete the previous word |
| `Alt + D` | `kill-word` | Delete the next word |
| `Alt + Backspace` | `backward-kill-word` | Delete the previous word |
| `Ctrl + U` | `backward-kill-line` | Delete from the cursor to the beginning of the line |
| `Ctrl + K` | `kill-line` | Delete from the cursor to the end of the line |
| `Ctrl + Y` | `yank` | Insert the most recently killed text |
| `Ctrl + T` | `transpose-chars` | Swap adjacent characters |
| `Alt + T` | `transpose-words` | Swap adjacent words |
| `Alt + U` | `up-case-word` | Convert the current word to uppercase |
| `Alt + L` | `down-case-word` | Convert the current word to lowercase |
| `Alt + C` | `capitalize-word` | Capitalize the current word |

**Example:**

```bash
# Type a command
sudo apt install nginx

# Ctrl + A
# Move to the beginning

# Ctrl + K
# Delete the entire command

# Type another command
sudo apt install apache2
```

**Understanding kill and yank:**

ZLE uses kill and yank operations to manage deleted text.

* `Ctrl + K` removes text from the cursor to the end of the line.
* `Ctrl + U` removes text from the cursor to the beginning of the line.
* `Ctrl + W` removes the previous word.
* `Ctrl + Y` restores the most recently killed text.

The exact text boundaries depend on the widget and current editing configuration.

# 🗁 Command History Navigation

Zsh provides extensive command-history functionality.

| Shortcut | ZLE Widget | Description |
|---|---|---|
| `Ctrl + P` | `up-line-or-history` | Display the previous history entry |
| `Ctrl + N` | `down-line-or-history` | Display the next history entry |
| `Up Arrow` | `up-line-or-history` | Move backward through history |
| `Down Arrow` | `down-line-or-history` | Move forward through history |
| `Ctrl + R` | `history-incremental-search-backward` | Search backward through history |
| `Ctrl + S` | `history-incremental-search-forward` | Search forward through history |
| `Alt + P` | `history-beginning-search-backward` | Search backward using the current line prefix |
| `Alt + N` | `history-beginning-search-forward` | Search forward using the current line prefix |
| `Ctrl + G` | `send-break` | Cancel an active search or editing operation |

**Reverse history search:**

```text
Press Ctrl + R

bck-i-search: docker

Type additional characters to refine the search.
Press Ctrl + R again to find another matching entry.
Press Enter to accept the displayed command.
Press Ctrl + G to cancel.
```

**Search history using the current command prefix:**

```bash
# Type a partial command
git

# Press Alt + P
# Search backward for a history entry beginning with git

# Press Alt + N
# Search forward for a matching entry
```

History search behavior can be customized through ZLE widgets and key bindings.

# 🗁 Zsh History Expansion

Zsh supports history expansion similar to Bash, with additional history modifiers and options.

| Syntax | Description |
|---|---|
| `!!` | Refer to the previous command |
| `!n` | Refer to history entry number `n` |
| `!-n` | Refer to the command from `n` entries ago |
| `!string` | Refer to the most recent command beginning with `string` |
| `!?string?` | Refer to the most recent command containing `string` |
| `!$` | Refer to the last argument of the previous command |
| `!^` | Refer to the first argument of the previous command |
| `!*` | Refer to all arguments of the previous command |
| `!:0` | Refer to the command name |
| `!:1` | Refer to the first argument |
| `!:2` | Refer to the second argument |
| `!:1-2` | Refer to the first and second arguments |

**Examples:**

```bash
# Execute the previous command
!!

# Execute history entry number 20
!20

# Reuse the previous command's last argument
cd !$

# Reuse the first argument
echo !^

# Reuse all arguments
echo !*

# Execute the most recent command beginning with git
!git
```

Zsh history expansion can be affected by options such as `HIST_VERIFY` and `BANG_HIST`. Review expanded commands before executing operations that modify important files or system configuration.

# 🗁 Reusing Previous Command Arguments

Zsh provides shortcuts and history modifiers for reusing arguments.

| Shortcut or Syntax | Description |
|---|---|
| `Alt + .` | Insert the last argument of the previous history entry |
| `Alt + _` | Insert the last argument of the previous history entry |
| `!$` | Refer to the last argument of the previous command |
| `!^` | Refer to the first argument of the previous command |
| `!*` | Refer to all arguments of the previous command |
| `!:n` | Refer to argument number `n` |
| `!:n-m` | Refer to a range of arguments |

**Example:**

```bash
# Create a directory
mkdir /var/www/my-project

# Reuse the last argument
cd !$

# Result
cd /var/www/my-project
```

In interactive editing, `Alt + .` can insert the previous command's last argument without requiring history expansion.

# 🗁 Command Completion Shortcuts

Zsh provides powerful programmable completion through its completion system.

| Shortcut | ZLE Widget | Description |
|---|---|---|
| `Tab` | `expand-or-complete` | Complete a command, filename, or argument |
| `Shift + Tab` | `reverse-menu-complete` when configured | Cycle backward through completion options |
| `Ctrl + I` | `expand-or-complete` | Usually equivalent to Tab |
| `Ctrl + D` | `list-choices` in configured completion contexts | Display possible completions |
| `Ctrl + X`, then `H` | `complete-help` | Display help for completion |
| `Ctrl + X`, then `?` | `list-expand` | List possible expansions |

**Example:**

```bash
# Complete a directory
cd Doc<Tab>

# Display possible completions
cd D<Tab>

# Complete a command
dock<Tab>
```

Completion behavior depends on the active Zsh completion system, installed completion definitions, and key bindings.

# 🗁 Zsh Menu Completion

Zsh supports interactive menu-based completion.

Enable menu completion:

```bash
# ~/.zshrc

autoload -Uz compinit
compinit

# Enable menu selection during completion
zstyle ':completion:*' menu select
```

Reload the configuration:

```bash
source ~/.zshrc
```

When multiple completion candidates exist, pressing `Tab` can display a selectable list.

Common menu-navigation keys include:

| Shortcut | Action |
|---|---|
| `Tab` | Move to the next completion candidate |
| `Shift + Tab` | Move to the previous candidate when configured |
| `Arrow Keys` | Navigate completion candidates in supported menu interfaces |
| `Enter` | Accept the selected candidate |
| `Esc` | Cancel menu selection |

The exact menu controls depend on the completion widget and terminal configuration.

# 🗁 Process and Terminal Control

These shortcuts control running commands and terminal interaction.

| Shortcut | Description |
|---|---|
| `Ctrl + C` | Send SIGINT to the foreground process |
| `Ctrl + Z` | Suspend the foreground process using SIGTSTP |
| `Ctrl + D` | Send EOF to the current input |
| `Ctrl + \` | Send SIGQUIT to the foreground process |
| `Ctrl + L` | Clear the visible terminal screen |
| `Ctrl + S` | Pause terminal output when software flow control is enabled |
| `Ctrl + Q` | Resume terminal output paused by software flow control |

**Example:**

```bash
# Start a long-running process
ping google.com

# Suspend the process
Ctrl + Z

# List jobs
jobs

# Resume the process in the background
bg

# Bring it back to the foreground
fg

# Interrupt the foreground process
Ctrl + C
```

# 🗁 Zsh Job Control Commands

Zsh supports job control for managing foreground and background processes.

| Command | Description |
|---|---|
| `jobs` | List active jobs in the current shell |
| `jobs -l` | Display job IDs and process IDs |
| `fg` | Bring the current or most recent job to the foreground |
| `fg %1` | Bring job number 1 to the foreground |
| `bg` | Resume the current or most recent suspended job in the background |
| `bg %1` | Resume job number 1 in the background |
| `kill %1` | Send a signal to job number 1 |
| `wait` | Wait for background jobs to finish |
| `disown` | Remove a job from the shell's job table |
| `disown -h %1` | Prevent the shell from sending SIGHUP to job number 1 |

**Example:**

```bash
# Start a background process
sleep 300 &

# Display active jobs
jobs

# Bring job 1 to the foreground
fg %1

# Suspend the process
Ctrl + Z

# Resume it in the background
bg %1

# Terminate the job
kill %1
```

Job numbers are local to the current shell session.

# 🗁 ZLE: Zsh Line Editor

ZLE is the built-in line editor responsible for interactive command-line editing in Zsh.

It provides:

* Cursor movement.
* Text insertion and deletion.
* Command-line history navigation.
* Completion and menu selection.
* Custom editing widgets.
* Emacs-style and Vi-style key maps.
* User-defined keyboard shortcuts.

ZLE widgets are functions that perform editing operations or other interactive actions.

**Display available ZLE widgets:**

```bash
# List available widgets
zle -la

# List widget names
zle -la | sort
```

**Inspect key bindings:**

```bash
# Display active key bindings
bindkey

# Display Emacs key bindings
bindkey -e

# Display Vi command-mode key bindings
bindkey -M vicmd
```

# 🗁 Zsh Editing Modes

Zsh supports Emacs-style and Vi-style command-line editing.

**Emacs mode**

Emacs mode is commonly used as the default editing mode.

```bash
# Enable Emacs key bindings
bindkey -e
```

Common shortcuts:

| Shortcut | Description |
|---|---|
| `Ctrl + A` | Beginning of line |
| `Ctrl + E` | End of line |
| `Ctrl + B` | Move backward |
| `Ctrl + F` | Move forward |
| `Ctrl + R` | Search command history backward |
| `Ctrl + K` | Delete to the end of the line |
| `Ctrl + U` | Delete to the beginning of the line |
| `Ctrl + W` | Delete the previous word |
| `Ctrl + Y` | Restore killed text |

**Vi mode**

Vi mode provides command-line editing based on Vim-style navigation and editing.

```bash
# Enable Vi key bindings
bindkey -v

# Return to Emacs mode
bindkey -e
```

Common Vi-mode keys:

| Key | Mode | Description |
|---|---|---|
| `Esc` | Insert | Enter command mode |
| `i` | Command | Enter insert mode before the cursor |
| `a` | Command | Enter insert mode after the cursor |
| `A` | Command | Enter insert mode at the end of the line |
| `0` | Command | Move to the beginning of the line |
| `$` | Command | Move to the end of the line |
| `w` | Command | Move forward one word |
| `b` | Command | Move backward one word |
| `x` | Command | Delete the character under the cursor |
| `dw` | Command | Delete a word |
| `dd` | Command | Delete the current command line |
| `u` | Command | Undo the previous editing operation |
| `k` | Command | Navigate to the previous history entry |
| `j` | Command | Navigate to the next history entry |

The precise behavior of Vi-mode commands depends on the active key map and ZLE configuration.

# 🗁 Customizing Zsh Key Bindings

Zsh uses the `bindkey` builtin to configure keyboard shortcuts.

**Basic syntax:**

```bash
bindkey "key-sequence" widget-name
```

**Examples:**

```bash
# Bind Ctrl + Left Arrow to move backward one word
bindkey '^[[1;5D' backward-word

# Bind Ctrl + Right Arrow to move forward one word
bindkey '^[[1;5C' forward-word

# Bind Ctrl + K to kill the line
bindkey '^K' kill-line

# Bind Ctrl + R to search history backward
bindkey '^R' history-incremental-search-backward
```

Escape sequences vary between terminal emulators. Test the key sequence in the actual terminal before adding a custom binding.

# 🗁 Creating Custom ZLE Widgets

Zsh allows users to create custom widgets using shell functions.

**Example: Create a widget to insert the current date**

```bash
# Define a custom ZLE widget
insert-current-date() {
    LBUFFER+=$(date +%Y-%m-%d)
}

# Register the widget
zle -N insert-current-date

# Bind it to Ctrl + G, then D
bindkey '^Gd' insert-current-date
```

After loading the configuration, press `Ctrl + G`, then `D` to insert the current date at the cursor position.

**Example: Create a widget to insert the current directory**

```bash
# Define a custom widget
insert-current-directory() {
    LBUFFER+="$PWD"
}

# Register the widget
zle -N insert-current-directory

# Bind it to Ctrl + G, then P
bindkey '^Gp' insert-current-directory
```

`LBUFFER` represents text to the left of the cursor, while `RBUFFER` represents text to the right.

# 🗁 Zsh Configuration Files

Zsh uses several configuration files to manage shell behavior and interactive features.

| File | Purpose |
|---|---|
| `~/.zshenv` | Environment configuration loaded by every Zsh invocation |
| `~/.zprofile` | Login-shell configuration |
| `~/.zshrc` | Interactive-shell configuration |
| `~/.zlogin` | Login-shell configuration executed after `.zprofile` |
| `~/.zlogout` | Login-shell logout configuration |

For interactive keyboard shortcuts and ZLE customization, `~/.zshrc` is generally the appropriate file.

**Example:**

```bash
# ~/.zshrc

# Enable Emacs key bindings
bindkey -e

# Configure history search
bindkey '^R' history-incremental-search-backward
bindkey '^S' history-incremental-search-forward

# Configure command-line navigation
bindkey '^[[1;5D' backward-word
bindkey '^[[1;5C' forward-word

# Enable completion
autoload -Uz compinit
compinit

# Enable menu completion
zstyle ':completion:*' menu select
```

Reload the configuration:

```bash
source ~/.zshrc
```

# 🗁 Zsh History Configuration

Zsh supports persistent command history and several configuration options.

**Example:**

```bash
# ~/.zshrc

# History file location
HISTFILE="$HOME/.zsh_history"

# Maximum commands stored in memory
HISTSIZE=10000

# Maximum commands stored in the history file
SAVEHIST=10000

# Append commands instead of replacing the history file
setopt APPEND_HISTORY

# Share history between active Zsh sessions
setopt SHARE_HISTORY

# Remove duplicate commands when adding history entries
setopt HIST_IGNORE_DUPS

# Ignore commands beginning with a space
setopt HIST_IGNORE_SPACE

# Remove unnecessary duplicate entries
setopt HIST_SAVE_NO_DUPS
```

Reload the configuration:

```bash
source ~/.zshrc
```

**Important history options:**

| Option | Description |
|---|---|
| `APPEND_HISTORY` | Append commands to the history file |
| `SHARE_HISTORY` | Share history across active shell sessions |
| `HIST_IGNORE_DUPS` | Avoid consecutive duplicate entries |
| `HIST_IGNORE_SPACE` | Ignore commands beginning with a space |
| `HIST_SAVE_NO_DUPS` | Avoid saving duplicate history entries |
| `INC_APPEND_HISTORY` | Append commands to the history file as they are entered |
| `EXTENDED_HISTORY` | Save timestamps and command durations in history entries |

Choose history options carefully. Some options overlap in behavior, and `SHARE_HISTORY` changes how history is synchronized between sessions.

# 🗁 Inspecting Zsh Key Bindings

The `bindkey` builtin provides tools for inspecting and managing ZLE key maps.

| Command | Description |
|---|---|
| `bindkey` | Display active key bindings |
| `bindkey -L` | Display key bindings as reusable configuration commands |
| `bindkey -M emacs` | Display bindings in the Emacs key map |
| `bindkey -M vicmd` | Display Vi command-mode bindings |
| `bindkey -M viins` | Display Vi insert-mode bindings |
| `bindkey -e` | Select Emacs key bindings |
| `bindkey -v` | Select Vi key bindings |
| `bindkey -r '^K'` | Remove a key binding |
| `bindkey '^K' kill-line` | Bind Ctrl + K to the kill-line widget |

**Examples:**

```bash
# Display current bindings
bindkey

# Display Emacs bindings
bindkey -M emacs

# Display Vi command-mode bindings
bindkey -M vicmd

# Display Vi insert-mode bindings
bindkey -M viins

# Remove a binding
bindkey -r '^K'
```

# 🗁 Troubleshooting Zsh Shortcut Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| `Ctrl + R` does not search history | Custom key map or widget binding | Check `bindkey '^R'` |
| `Ctrl + S` freezes terminal output | XON/XOFF flow control is enabled | Press `Ctrl + Q` or run `stty -ixon` |
| `Alt + B` does not move backward | Terminal does not send the expected Meta sequence | Use `Esc`, then `B` |
| `Tab` does not complete commands | Completion system is not initialized | Run `autoload -Uz compinit && compinit` |
| Custom bindings disappear after restarting | Bindings exist only in the current session | Add them to `~/.zshrc` |
| Vi-mode shortcuts do not work | Emacs mode is active | Run `bindkey -v` |
| Emacs shortcuts do not work | Vi mode is active | Run `bindkey -e` |
| Arrow keys produce unexpected characters | Terminal escape sequences differ | Inspect and configure the appropriate key sequences |
| Completion menu does not appear | Menu completion is not configured | Configure the completion menu style |

**Inspect a key binding:**

```bash
# Inspect Ctrl + R
bindkey '^R'

# Inspect Tab
bindkey '^I'

# Inspect the active key map
bindkey -lL
```

**Disable software flow control:**

```bash
# Disable XON/XOFF
stty -ixon

# Re-enable XON/XOFF
stty ixon

# Display terminal settings
stty -a
```

# 🗁 Best Practices

* Learn the basic cursor movement and text-editing shortcuts first.
* Use `Ctrl + R` to retrieve previous commands efficiently.
* Use `Alt + .` to reuse the last argument from a previous command.
* Choose Emacs or Vi mode based on your preferred editing workflow.
* Use `bindkey` to inspect and troubleshoot key bindings.
* Store persistent shortcuts and ZLE widgets in `~/.zshrc`.
* Keep history settings consistent across development environments.
* Configure `compinit` when using Zsh's programmable completion system.
* Test custom escape sequences in the terminal emulator where they will be used.
* Avoid unnecessary custom bindings that conflict with common terminal shortcuts.

# 🗁 Quick Reference

| Shortcut | Action |
|---|---|
| `Ctrl + A` | Move to beginning of line |
| `Ctrl + E` | Move to end of line |
| `Ctrl + B` | Move backward one character |
| `Ctrl + F` | Move forward one character |
| `Alt + B` | Move backward one word |
| `Alt + F` | Move forward one word |
| `Ctrl + U` | Delete to beginning of line |
| `Ctrl + K` | Delete to end of line |
| `Ctrl + W` | Delete previous word |
| `Alt + D` | Delete next word |
| `Ctrl + Y` | Restore killed text |
| `Ctrl + P` | Previous history entry |
| `Ctrl + N` | Next history entry |
| `Ctrl + R` | Reverse history search |
| `Ctrl + S` | Forward history search |
| `Alt + .` | Insert previous command's last argument |
| `Tab` | Complete command or filename |
| `Ctrl + C` | Interrupt foreground process |
| `Ctrl + Z` | Suspend foreground process |
| `Ctrl + D` | Send EOF |
| `Ctrl + L` | Clear terminal screen |
| `Esc` | Enter Vi command mode when using Vi bindings |

# 🗁 Related Topics

* [Terminal Shortcuts](01-terminal-shortcuts.md)
* [Bash Shortcuts](02-bash-shortcuts.md)
* [Vim Shortcuts](04-vim-shortcuts.md)
* [Linux Commands](../01-commands/01-linux-commands.md)
* [Environment Variables](../09-environment/01-environment-variables.md)
