# Terminal Shortcuts

Terminal keyboard shortcuts help developers interact with command-line interfaces efficiently. They reduce repetitive typing, simplify command editing, improve navigation, and make terminal workflows faster.

This reference covers common terminal shortcuts, primarily for Bash-compatible command-line environments and widely used terminal emulators on Linux, macOS, and Windows.

# 🗁 Command-Line Editing Shortcuts

Most Bash shells use GNU Readline for command-line editing. These shortcuts also work in many other shells and terminal environments.

| Shortcut | Action |
|---|---|
| `Ctrl + A` | Move cursor to the beginning of the command line |
| `Ctrl + E` | Move cursor to the end of the command line |
| `Ctrl + B` | Move cursor one character backward |
| `Ctrl + F` | Move cursor one character forward |
| `Alt + B` | Move cursor one word backward |
| `Alt + F` | Move cursor one word forward |
| `Ctrl + U` | Delete from the cursor to the beginning of the line |
| `Ctrl + K` | Delete from the cursor to the end of the line |
| `Ctrl + W` | Delete the word before the cursor |
| `Alt + D` | Delete the word after the cursor |
| `Ctrl + D` | Delete the character under the cursor; at an empty prompt, exit the shell |
| `Ctrl + H` | Delete the character before the cursor |
| `Ctrl + T` | Swap the character before the cursor with the character under the cursor |
| `Alt + T` | Swap the two words before and around the cursor |
| `Ctrl + Y` | Paste the most recently deleted text |
| `Alt + U` | Convert the word from the cursor to its end to uppercase |
| `Alt + L` | Convert the word from the cursor to its end to lowercase |
| `Alt + C` | Capitalize the word from the cursor |

# 🗁 Command History Shortcuts

Command history allows you to retrieve and reuse previously executed commands.

| Shortcut | Action |
|---|---|
| `Ctrl + P` | Display the previous command |
| `Ctrl + N` | Display the next command |
| `Up Arrow` | Move backward through command history |
| `Down Arrow` | Move forward through command history |
| `Ctrl + R` | Search backward through command history |
| `Ctrl + S` | Search forward through command history |
| `Ctrl + G` | Cancel the current history search |
| `Alt + .` | Insert the last argument of the previous command |
| `Alt + _` | Insert the last argument of the previous command |
| `!!` | Execute the previous command |
| `!n` | Execute command number `n` from history |
| `!-n` | Execute the command from `n` commands ago |
| `!string` | Execute the most recent command beginning with `string` |
| `!?string?` | Execute the most recent command containing `string` |

**Example:**

```bash
# Display command history
history

# Execute the previous command
!!

# Execute command number 25 from history
!25

# Execute the most recent command beginning with git
!git

# Search command history interactively
Ctrl + R
```

History expansion syntax such as `!!` and `!string` is supported by Bash but may be disabled or behave differently in other shells.

# 🗁 Process Control Shortcuts

These shortcuts control running commands and terminal input.

| Shortcut | Action |
|---|---|
| `Ctrl + C` | Send an interrupt signal (SIGINT) to the foreground process |
| `Ctrl + Z` | Suspend the foreground process by sending SIGTSTP |
| `Ctrl + D` | Send end-of-file (EOF) to the current input |
| `Ctrl + \` | Send a quit signal (SIGQUIT) to the foreground process |
| `Ctrl + S` | Pause terminal output through software flow control |
| `Ctrl + Q` | Resume terminal output paused by software flow control |
| `Ctrl + L` | Clear the visible terminal screen |
| `Ctrl + M` | Send carriage return, usually equivalent to Enter |

**Important distinctions:**

* `Ctrl + C` interrupts a foreground command. It does not necessarily terminate every process.
* `Ctrl + Z` suspends a job rather than terminating it.
* `Ctrl + D` sends EOF. At an empty interactive shell prompt, this commonly exits the shell.
* `Ctrl + S` may freeze terminal output when software flow control is enabled. Press `Ctrl + Q` to resume it.
* `Ctrl + L` clears the screen but does not delete command history.

# 🗁 Job Control Shortcuts

Job control allows you to suspend, resume, and manage processes from a shell.

| Command | Action |
|---|---|
| `Ctrl + Z` | Suspend the foreground job |
| `jobs` | List jobs started by the current shell |
| `fg` | Resume the most recently suspended job in the foreground |
| `fg %1` | Resume job number 1 in the foreground |
| `bg` | Resume the most recently suspended job in the background |
| `bg %1` | Resume job number 1 in the background |
| `kill %1` | Send a termination signal to job number 1 |
| `disown` | Remove a job from the shell's job table |

**Example:**

```bash
# Start a long-running process
ping google.com

# Suspend the foreground process
Ctrl + Z

# List suspended jobs
jobs

# Resume the process in the background
bg

# Bring the process back to the foreground
fg

# Terminate a job
kill %1
```

Job numbers are specific to the current shell session. The `%1` notation refers to job number 1, not a system process ID.

# 🗁 Terminal Emulator Shortcuts

Terminal emulator shortcuts depend on the application and its configuration. The following are common defaults or widely used conventions.

| Shortcut | Common Action |
|---|---|
| `Ctrl + Shift + T` | Open a new terminal tab |
| `Ctrl + Shift + N` | Open a new terminal window |
| `Ctrl + Shift + W` | Close the current terminal tab |
| `Ctrl + Shift + Q` | Quit the terminal application in some terminals |
| `Ctrl + Shift + C` | Copy selected terminal text |
| `Ctrl + Shift + V` | Paste text into the terminal |
| `Ctrl + +` | Increase terminal font size |
| `Ctrl + -` | Decrease terminal font size |
| `Ctrl + 0` | Reset terminal font size |
| `Ctrl + Shift + F` | Find text in terminal output in supported terminals |
| `F11` | Toggle fullscreen in many terminal applications |
| `Ctrl + Page Up` | Switch to the previous tab in supported terminals |
| `Ctrl + Page Down` | Switch to the next tab in supported terminals |

**Notes:**

* Linux terminal applications such as GNOME Terminal commonly use `Ctrl + Shift + C` and `Ctrl + Shift + V` for copy and paste.
* `Ctrl + C` is normally reserved for interrupting a foreground process, so terminal emulators commonly use `Ctrl + Shift + C` for copying.
* macOS terminal applications commonly use `Command` instead of `Ctrl` for application-level shortcuts.
* Windows Terminal has its own configurable shortcuts and may use different defaults.

# 🗁 Terminal Screen and Display Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + L` | Clear the visible terminal screen |
| `clear` | Clear the terminal display |
| `reset` | Reset terminal display and terminal state |
| `Ctrl + Shift + +` | Increase font size in some terminal applications |
| `Ctrl + Shift + -` | Decrease font size in some terminal applications |
| `F11` | Toggle fullscreen in supported terminal applications |

**Difference between `clear` and `reset`:**

* `clear` removes visible terminal content from the current display.
* `reset` reinitializes terminal settings and can recover a terminal whose display has become corrupted.

Neither command necessarily deletes shell history.

# 🗁 Tab Completion and Command Assistance

Tab completion reduces typing and helps discover commands, files, and directories.

| Shortcut | Action |
|---|---|
| `Tab` | Complete a command, filename, directory, or argument |
| `Tab` twice | Display available completions when multiple matches exist |
| `Alt + ?` | Display possible completions in supported Readline configurations |
| `Alt + *` | Insert all possible completions |
| `Shift + Tab` | Reverse through suggestions in some interactive command environments |

**Example:**

```bash
# Type part of a directory name
cd Doc

# Press Tab to complete the directory name
cd Documents/

# Press Tab twice to display possible completions
cd D<Tab><Tab>
```

Completion behavior depends on the shell, installed completion scripts, and current command context.

# 🗁 Useful Terminal Workflow Shortcuts

These commands and combinations are useful during everyday development and system administration.

| Shortcut or Command | Action |
|---|---|
| `Ctrl + R` | Find a previously executed command |
| `Ctrl + A`, then `Ctrl + K` | Remove the entire command line |
| `Ctrl + E`, then `Ctrl + U` | Remove the entire command line |
| `Ctrl + U` | Remove text before the cursor |
| `Ctrl + K` | Remove text after the cursor |
| `Ctrl + W` | Remove the previous word |
| `Ctrl + Y` | Restore recently deleted text |
| `Alt + .` | Reuse the last argument from a previous command |
| `Ctrl + L` | Clear the screen |
| `Ctrl + C` | Interrupt a running command |

**Example: Quickly reuse a previous command argument**

```bash
# First command
mkdir /var/www/my-project

# Reuse the previous command's last argument
cd Alt + .
```

In an actual terminal, press `Alt + .` after typing `cd` to insert the previous command's final argument.

# 🗁 Common Shell Shortcut Differences

Not every shortcut behaves identically across shells.

| Feature | Bash | Zsh | Fish |
|---|---|---|---|
| Command history navigation | Supported | Supported | Supported |
| Reverse history search with `Ctrl + R` | Supported | Supported | Supported |
| Beginning of line with `Ctrl + A` | Supported | Supported | Supported |
| End of line with `Ctrl + E` | Supported | Supported | Supported |
| Delete previous word with `Ctrl + W` | Supported | Supported | Supported |
| Tab completion | Supported | Supported | Supported |
| Custom key bindings | Supported | Supported | Supported |

Bash and Zsh commonly use Readline-compatible or similar editing behavior. Fish provides its own command-line editing and completion implementation.

# 🗁 Troubleshooting Shortcut Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| `Ctrl + S` freezes terminal output | XON/XOFF flow control is enabled | Press `Ctrl + Q` |
| `Ctrl + C` copies nothing | Terminal uses it to interrupt processes | Use `Ctrl + Shift + C` |
| `Ctrl + V` does not paste | Shell or terminal reserves the shortcut | Use `Ctrl + Shift + V` or the terminal's paste command |
| `Alt + B` does not move backward | Terminal does not send the expected Meta key sequence | Use `Esc`, then `B` |
| `Ctrl + R` behaves unexpectedly | Shell or terminal has custom key bindings | Inspect shell key bindings |
| `Tab` does not complete commands | Completion configuration is missing or inactive | Check shell completion settings |
| `Ctrl + D` exits the shell | EOF was sent at an empty prompt | Avoid pressing it at an empty prompt when you intend to continue working |

**Disable terminal software flow control:**

```bash
# Disable XON/XOFF flow control for the current terminal session
stty -ixon

# Re-enable XON/XOFF flow control
stty ixon

# Display current terminal settings
stty -a
```

Disabling software flow control prevents `Ctrl + S` from pausing terminal output, allowing the key to be used for other configured actions.

# 🗁 Customizing Readline Key Bindings

Bash users can customize command-line shortcuts through the `~/.inputrc` configuration file.

**Example:**

```bash
# ~/.inputrc

# Use Ctrl + Left Arrow to move backward one word
"\e[1;5D": backward-word

# Use Ctrl + Right Arrow to move forward one word
"\e[1;5C": forward-word

# Use Ctrl + Delete to delete the next word
"\e[3;5~": kill-word

# Show all possible completions with one Tab press
set show-all-if-ambiguous on

# Ignore case during completion
set completion-ignore-case on
```

Reload the configuration in a new shell session or run:

```bash
bind -f ~/.inputrc
```

Key sequences can differ between terminal emulators. Test custom bindings before relying on them in daily workflows.

# 🗁 Best Practices

* Learn `Ctrl + A`, `Ctrl + E`, `Ctrl + U`, and `Ctrl + K` first because they make command editing significantly faster.
* Use `Ctrl + R` to retrieve long or frequently used commands instead of retyping them.
* Understand the difference between interrupting a process with `Ctrl + C` and suspending it with `Ctrl + Z`.
* Use `jobs`, `fg`, and `bg` to manage suspended and background jobs.
* Use `Ctrl + Shift + C` and `Ctrl + Shift + V` for copy and paste in terminals that reserve `Ctrl + C` for process interruption.
* Learn the shortcuts supported by your specific terminal emulator.
* Customize key bindings only when the changes improve your workflow and remain consistent across environments.
* Be careful with history expansion commands such as `!!` and `!string`, especially when reusing commands that contain privileged operations or destructive arguments.

# 🗁 Quick Reference

| Shortcut | Purpose |
|---|---|
| `Ctrl + A` | Beginning of line |
| `Ctrl + E` | End of line |
| `Ctrl + B` | Move backward |
| `Ctrl + F` | Move forward |
| `Alt + B` | Previous word |
| `Alt + F` | Next word |
| `Ctrl + U` | Delete before cursor |
| `Ctrl + K` | Delete after cursor |
| `Ctrl + W` | Delete previous word |
| `Ctrl + Y` | Paste deleted text |
| `Ctrl + P` | Previous command |
| `Ctrl + N` | Next command |
| `Ctrl + R` | Reverse history search |
| `Ctrl + C` | Interrupt foreground process |
| `Ctrl + Z` | Suspend foreground process |
| `Ctrl + D` | Send EOF |
| `Ctrl + L` | Clear terminal screen |
| `Ctrl + Q` | Resume paused terminal output |
| `Tab` | Complete command or filename |
| `Alt + .` | Insert previous command's last argument |

# 🗁 Related Topics

* [Bash Shortcuts](02-bash-shortcuts.md)
* [Zsh Shortcuts](03-zsh-shortcuts.md)
* [Vim Shortcuts](04-vim-shortcuts.md)
* [VS Code Shortcuts](05-vscode-shortcuts.md)
* [Linux Commands](../01-commands/01-linux-commands.md)
* [Environment Variables](../09-environment/01-environment-variables.md)
