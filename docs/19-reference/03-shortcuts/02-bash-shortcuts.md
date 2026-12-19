# Bash Shortcuts

Bash (Bourne Again SHell) provides keyboard shortcuts for editing command lines, navigating command history, managing processes, and controlling shell behavior.

Most interactive Bash shortcuts are based on GNU Readline, which provides Emacs-style and Vi-style command-line editing modes.

This reference focuses on Bash's default Emacs-style key bindings.

# 🗁 Bash Key Binding Fundamentals

Bash uses key combinations to execute editing and navigation operations.

| Notation | Meaning |
|---|---|
| `Ctrl + A` | Hold Ctrl and press A |
| `Alt + B` | Hold Alt and press B |
| `Esc`, then `B` | Press Esc, release it, then press B |
| `Ctrl + X`, then `Ctrl + E` | Press the first combination, release, then press the second |
| `Meta` | Usually represented by Alt or Esc |
| `C-x` | Emacs notation for Ctrl + X |
| `M-x` | Emacs notation for Meta + X |

**Important:** Some terminal emulators do not send Alt combinations directly. In those environments, pressing `Esc` followed by the corresponding key often provides the same Meta-key operation.

# 🗁 Basic Cursor Movement

These shortcuts move the cursor within the current command line.

| Shortcut | Readline Function | Description |
|---|---|---|
| `Ctrl + A` | `beginning-of-line` | Move to the beginning of the line |
| `Ctrl + E` | `end-of-line` | Move to the end of the line |
| `Ctrl + B` | `backward-char` | Move one character backward |
| `Ctrl + F` | `forward-char` | Move one character forward |
| `Alt + B` | `backward-word` | Move one word backward |
| `Alt + F` | `forward-word` | Move one word forward |
| `Ctrl + XX` | `point-and-mark` | Toggle between the beginning of the line and the previous cursor position |

**Example:**

```bash
# Current command
git commit -m "Initial commit"

# Press Ctrl + A
# Cursor moves to the beginning

# Press Ctrl + E
# Cursor moves to the end

# Press Alt + B
# Cursor moves backward one word
```

# 🗁 Text Deletion and Editing

Bash provides shortcuts for deleting characters, words, and portions of a command.

| Shortcut | Readline Function | Description |
|---|---|---|
| `Ctrl + H` | `backward-delete-char` | Delete the character before the cursor |
| `Backspace` | `backward-delete-char` | Delete the character before the cursor |
| `Ctrl + D` | `delete-char` | Delete the character under the cursor |
| `Ctrl + W` | `unix-word-rubout` | Delete the previous word |
| `Alt + D` | `kill-word` | Delete the word after the cursor |
| `Alt + Backspace` | `backward-kill-word` | Delete the previous word |
| `Ctrl + U` | `unix-line-discard` | Delete from the cursor to the beginning of the line |
| `Ctrl + K` | `kill-line` | Delete from the cursor to the end of the line |
| `Ctrl + Y` | `yank` | Insert the most recently killed text |
| `Alt + Y` | `yank-pop` | Cycle through previously killed text after a yank |
| `Ctrl + T` | `transpose-chars` | Swap the character before the cursor with the character at the cursor |
| `Alt + T` | `transpose-words` | Swap the two words around the cursor |
| `Alt + U` | `upcase-word` | Convert the current word to uppercase |
| `Alt + L` | `downcase-word` | Convert the current word to lowercase |
| `Alt + C` | `capitalize-word` | Capitalize the current word |

**Example:**

```bash
# Original command
sudo apt install nginx

# Press Ctrl + A, then Ctrl + K
# Deletes the entire command

# Type a new command
sudo apt install apache2

# Press Ctrl + W
# Deletes the previous word before the cursor

# Press Ctrl + Y
# Restores the most recently killed text
```

**Understanding kill and yank:**

Readline uses the term *kill* for deleting text into a temporary buffer and *yank* for inserting that text again.

* `Ctrl + K` kills text from the cursor to the end of the line.
* `Ctrl + U` kills text from the cursor to the beginning of the line.
* `Ctrl + W` kills the previous word.
* `Ctrl + Y` inserts the most recently killed text.
* `Alt + Y` cycles through earlier entries in the kill ring when used immediately after a yank.

# 🗁 Command History Navigation

Bash stores previously executed commands in an interactive history list.

| Shortcut | Readline Function | Description |
|---|---|---|
| `Ctrl + P` | `previous-history` | Display the previous history entry |
| `Ctrl + N` | `next-history` | Display the next history entry |
| `Up Arrow` | `previous-history` | Move backward through command history |
| `Down Arrow` | `next-history` | Move forward through command history |
| `Alt + <` | `beginning-of-history` | Move to the oldest history entry |
| `Alt + >` | `end-of-history` | Move to the newest history entry |
| `Ctrl + R` | `reverse-search-history` | Search backward through command history |
| `Ctrl + S` | `forward-search-history` | Search forward through command history |
| `Ctrl + G` | `abort` | Cancel an active history search |

**Reverse history search example:**

```text
Press Ctrl + R

(reverse-i-search)`docker': docker compose up -d

Press Enter to execute the displayed command.
Press Ctrl + G to cancel the search.
```

To search for another occurrence of the same text, press `Ctrl + R` again while the reverse search is active.

**Forward history search:**

1. Press `Ctrl + S` to search forward.
2. Enter the search text.
3. Press `Ctrl + S` again to find another matching entry.
4. Press `Ctrl + G` to cancel.

If `Ctrl + S` freezes terminal output, software flow control may be intercepting the shortcut. Disable it with:

```bash
stty -ixon
```

# 🗁 History Expansion Shortcuts

Bash supports history expansion, allowing previous commands to be reused without navigating the entire history list.

| Syntax | Description |
|---|---|
| `!!` | Execute the previous command |
| `!n` | Execute history entry number `n` |
| `!-n` | Execute the command from `n` entries ago |
| `!string` | Execute the most recent command beginning with `string` |
| `!?string?` | Execute the most recent command containing `string` |
| `!$` | Insert the last argument of the previous command |
| `!*` | Insert all arguments of the previous command |
| `!:0` | Insert the command name from the previous command |
| `!:1` | Insert the first argument of the previous command |
| `!:2` | Insert the second argument of the previous command |
| `!^` | Insert the first argument of the previous command |
| `!:` | Refer to the previous command's arguments using history modifiers |

**Examples:**

```bash
# Execute the previous command
!!

# Execute history entry number 20
!20

# Execute the most recent command beginning with git
!git

# Execute the most recent command containing docker
!?docker?

# Reuse the previous command's last argument
cd !$

# Reuse all arguments from the previous command
echo !*
```

History expansion can execute commands immediately. Review the expanded command before executing it when working with destructive or privileged operations.

# 🗁 Reusing Previous Command Arguments

Readline provides shortcuts for inserting arguments from previous commands.

| Shortcut | Description |
|---|---|
| `Alt + .` | Insert the last argument of the previous history entry |
| `Alt + _` | Insert the last argument of the previous history entry |
| `Alt + 0`, then `Alt + .` | Insert the command name or argument at position zero |
| `Alt + 1`, then `Alt + .` | Insert the first argument |
| `Alt + 2`, then `Alt + .` | Insert the second argument |
| `Alt + 3`, then `Alt + .` | Insert the third argument |

**Example:**

```bash
# Previous command
mkdir /var/www/my-project

# Start typing another command
cd

# Press Alt + .
# Inserts /var/www/my-project

# Result
cd /var/www/my-project
```

Pressing `Alt + .` repeatedly cycles through arguments from earlier history entries.

# 🗁 Command Completion Shortcuts

Bash uses Readline completion to complete commands, filenames, directories, and arguments.

| Shortcut | Description |
|---|---|
| `Tab` | Complete a command, filename, directory, or argument |
| `Tab`, `Tab` | Display possible completions when multiple matches exist |
| `Alt + ?` | Display possible completions |
| `Alt + *` | Insert all possible completions |
| `Alt + /` | Attempt filename completion |
| `Alt + ~` | Attempt username completion |
| `Alt + @` | Attempt hostname completion |
| `Alt + $` | Attempt variable completion |
| `Alt + !` | Attempt command completion |
| `Alt + {` | Insert possible filename completions as a brace expansion |

**Example:**

```bash
# Complete a directory name
cd Doc<Tab>

# Display possible completions
cd D<Tab><Tab>

# Complete a command
dock<Tab>
```

The available completions depend on the installed completion configuration and the command being entered.

# 🗁 Process and Terminal Control

These shortcuts control foreground processes and terminal interaction.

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
# Start a foreground process
ping google.com

# Suspend the process
Ctrl + Z

# List shell jobs
jobs

# Resume the process in the background
bg

# Bring it back to the foreground
fg

# Interrupt the foreground process
Ctrl + C
```

# 🗁 Bash Job Control Commands

Bash supports job control for managing foreground and background processes.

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

**Background execution example:**

```bash
# Start a process in the background
sleep 300 &

# Display background jobs
jobs

# Bring the job to the foreground
fg %1

# Suspend it
Ctrl + Z

# Resume it in the background
bg %1

# Terminate the job
kill %1
```

Job control applies to processes started or managed by the current shell. A job specification such as `%1` is not the same as a system process ID.

# 🗁 Bash Line Editing and External Editor

Bash can open the current command line in an external text editor.

| Shortcut | Description |
|---|---|
| `Ctrl + X`, then `Ctrl + E` | Open the current command line in the configured editor |
| `Ctrl + X`, then `Ctrl + R` | Re-read the Readline initialization file |
| `Ctrl + X`, then `Ctrl + U` | Undo the most recent line-editing operation |
| `Alt + R` | Undo changes made to the current history line |
| `Ctrl + _` | Undo the previous editing operation |

**Example:**

```bash
# Set the editor used by Bash
export EDITOR=nano

# Type a long command
find /var/log -type f -name "*.log" -mtime +30 -exec gzip {} \;

# Press Ctrl + X, then Ctrl + E
# The command opens in the configured editor
```

The external-editor shortcut is useful for editing long or complex commands before executing them.

# 🗁 Bash Editing Modes

Bash supports two primary Readline editing modes.

**Emacs mode**

Emacs mode is the default editing mode in most Bash installations.

```bash
# Enable Emacs editing mode
set -o emacs

# Check current shell options
set -o
```

Common Emacs-mode shortcuts include:

* `Ctrl + A`: Beginning of line.
* `Ctrl + E`: End of line.
* `Ctrl + B`: Move backward.
* `Ctrl + F`: Move forward.
* `Ctrl + R`: Reverse history search.
* `Ctrl + K`: Delete to the end of the line.

**Vi mode**

Vi mode provides command-line editing behavior inspired by the Vim editor.

```bash
# Enable Vi editing mode
set -o vi

# Return to Emacs editing mode
set -o emacs
```

In Vi mode:

| Key | Mode | Description |
|---|---|---|
| `Esc` | Insert to Command | Switch to command mode |
| `i` | Command | Enter insert mode before the cursor |
| `a` | Command | Enter insert mode after the cursor |
| `A` | Command | Enter insert mode at the end of the line |
| `0` | Command | Move to the beginning of the line |
| `$` | Command | Move to the end of the line |
| `w` | Command | Move forward one word |
| `b` | Command | Move backward one word |
| `x` | Command | Delete the character under the cursor |
| `dw` | Command | Delete a word |
| `dd` | Command | Delete the entire command line |
| `u` | Command | Undo the previous editing operation |
| `k` | Command | Previous history entry |
| `j` | Command | Next history entry |

The exact Vi-mode behavior depends on the Readline configuration and key sequence being used.

# 🗁 Configuring Bash Key Bindings

Bash uses Readline configuration to define interactive editing behavior.

The main configuration files are:

| File | Purpose |
|---|---|
| `~/.inputrc` | User-specific Readline configuration |
| `/etc/inputrc` | System-wide Readline configuration |
| `~/.bashrc` | User-specific interactive Bash configuration |
| `/etc/bash.bashrc` | System-wide interactive Bash configuration on many Linux distributions |

**Example:**

```bash
# ~/.inputrc

# Enable case-insensitive completion
set completion-ignore-case on

# Display possible completions immediately when ambiguous
set show-all-if-ambiguous on

# Show all completions on the first Tab press
set show-all-if-unmodified on

# Append a slash to completed directory names
set mark-directories on

# Enable colored completion when supported
set colored-stats on
```

Reload the Readline configuration:

```bash
bind -f ~/.inputrc
```

# 🗁 Inspecting and Managing Key Bindings

Bash provides the `bind` builtin to inspect and modify Readline key bindings.

| Command | Description |
|---|---|
| `bind -P` | Display all Readline function bindings |
| `bind -p` | Display key bindings in reusable configuration format |
| `bind -l` | List available Readline functions |
| `bind -q function_name` | Display the keys bound to a function |
| `bind -v` | Display Readline configuration variables |
| `bind -f ~/.inputrc` | Load bindings from a configuration file |
| `bind '"key": function'` | Assign a key sequence to a Readline function |

**Examples:**

```bash
# List all configured key bindings
bind -P

# List available Readline functions
bind -l

# Check the binding for backward-word
bind -q backward-word

# Display Readline variables
bind -v
```

**Create a custom binding:**

```bash
# Bind Ctrl + Left Arrow to move backward one word
bind '"\e[1;5D": backward-word'

# Bind Ctrl + Right Arrow to move forward one word
bind '"\e[1;5C": forward-word'
```

Terminal emulators may use different escape sequences for modified arrow keys. Verify the sequence supported by your terminal before defining custom bindings.

# 🗁 Making Key Bindings Persistent

To preserve custom key bindings across Bash sessions, add them to `~/.inputrc` or `~/.bashrc`.

**Using `~/.inputrc`:**

```bash
# ~/.inputrc

"\e[1;5D": backward-word
"\e[1;5C": forward-word

set completion-ignore-case on
set show-all-if-ambiguous on
```

**Using `~/.bashrc`:**

```bash
# ~/.bashrc

# Enable Emacs editing mode
set -o emacs

# Configure custom Readline bindings
bind '"\e[1;5D": backward-word'
bind '"\e[1;5C": forward-word'
```

Reload Bash configuration:

```bash
source ~/.bashrc
```

Readline settings in `~/.inputrc` and Bash-specific commands in `~/.bashrc` serve different purposes. Use the appropriate file for each configuration.

# 🗁 Bash Shortcut Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| `Ctrl + R` does not search history | Readline binding has been changed | Check `bind -q reverse-search-history` |
| `Ctrl + S` freezes terminal output | XON/XOFF flow control is enabled | Press `Ctrl + Q` or run `stty -ixon` |
| `Alt + B` does not move backward | Terminal does not send the expected Meta sequence | Use `Esc`, then `B` |
| `Ctrl + E` does not move to the end | Custom key binding overrides the default | Check `bind -q end-of-line` |
| `Tab` does not complete commands | Completion configuration is missing | Inspect Bash completion configuration |
| Custom bindings disappear after restarting | Bindings were configured only for the current session | Add them to `~/.inputrc` or `~/.bashrc` |
| `Ctrl + C` does not stop a command | Process handles or ignores SIGINT | Inspect the process and use appropriate process-management commands |
| Vi-mode keys do not work | Bash is using Emacs editing mode | Run `set -o vi` |

# 🗁 Best Practices

* Learn the most frequently used editing shortcuts first: `Ctrl + A`, `Ctrl + E`, `Ctrl + U`, `Ctrl + K`, and `Ctrl + W`.
* Use `Ctrl + R` to retrieve previously executed commands efficiently.
* Understand the difference between `Ctrl + C`, `Ctrl + Z`, and `Ctrl + D`.
* Use `jobs`, `fg`, and `bg` to manage suspended processes.
* Prefer `~/.inputrc` for persistent Readline settings and key bindings.
* Use `bind -P` and `bind -q` to troubleshoot unexpected shortcut behavior.
* Keep custom key bindings consistent across development environments.
* Be cautious when using history expansion with commands that modify files, permissions, or system configuration.
* Choose Emacs or Vi editing mode based on your workflow and existing editor familiarity.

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
| `Alt + Y` | Cycle through killed text |
| `Ctrl + T` | Swap adjacent characters |
| `Alt + T` | Swap adjacent words |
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
| `Ctrl + X`, then `Ctrl + E` | Edit command in external editor |

# 🗁 Related Topics

* [Terminal Shortcuts](01-terminal-shortcuts.md)
* [Zsh Shortcuts](03-zsh-shortcuts.md)
* [Vim Shortcuts](04-vim-shortcuts.md)
* [Linux Commands](../01-commands/01-linux-commands.md)
* [Environment Variables](../09-environment/01-environment-variables.md)
