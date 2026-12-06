# Vim Fundamentals

Vim is a modal text editor designed for efficient text manipulation through keyboard commands.

Unlike conventional text editors, Vim separates navigation, editing, selection, and command execution into different modes. This design allows developers to perform complex editing operations with minimal keyboard movement.

Vim is especially useful for:

* Editing source code.
* Managing Linux configuration files.
* Writing shell scripts.
* Editing files on remote servers.
* Modifying application configuration.
* Performing repetitive text transformations.

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What Vim is and how it works.
* The difference between Vim and conventional text editors.
* How to install and launch Vim.
* How to open, create, and save files.
* How to exit Vim safely.
* How to use the built-in tutorial.
* How to inspect Vim information.
* How to use basic editing commands.
* How to work with Vim's command-line interface.

# 🗁 Understanding Vim

Vim stands for Vi Improved. It extends the traditional Vi editor with additional functionality and customization options.

Vim is designed around the idea that editing text consists of different types of operations:

* Moving through text.
* Inserting new content.
* Selecting text.
* Changing existing content.
* Deleting content.
* Repeating operations.
* Executing editor commands.

Instead of using separate keyboard shortcuts for every operation, Vim combines commands and motions.

### 🖆 Modal Editing Concept

A modal editor changes the meaning of keyboard input depending on the active mode.

For example:

* In Normal mode, `j` moves the cursor down.
* In Insert mode, `j` inserts the character `j`.
* In Command-line mode, `:` starts an editor command.

This approach makes Vim highly efficient once its command model becomes familiar.

### 🖆 Conventional Editor vs Vim

| Feature | Conventional Editor | Vim |
|---|---|---|
| Editing | Direct text insertion | Mode-based editing |
| Navigation | Arrow keys and mouse | Motions and commands |
| Selection | Mouse or keyboard shortcuts | Visual mode |
| Commands | Menus and shortcuts | Command language |
| Repeated operations | Manual or shortcuts | Repeatable operations |
| Automation | Macros or external tools | Built-in macros |
| Customization | Application settings | Vim configuration and scripting |

# 🗁 Installing Vim

Vim is available on most operating systems.

### 🖆 Ubuntu and Debian

Update package information:

```bash
sudo apt update
```

Install Vim:

```bash
sudo apt install vim
```

Verify installation:

```bash
vim --version
```

### 🖆 Fedora

```bash
sudo dnf install vim-enhanced
```

### 🖆 Arch Linux

```bash
sudo pacman -S vim
```

### 🖆 macOS

Install through Homebrew:

```bash
brew install vim
```

### 🖆 Windows

Install through Winget:

```powershell
winget install vim.vim
```

Verify:

```powershell
vim --version
```

### 🖆 Check Vim Executable

Display the executable path:

Linux and macOS:

```bash
which vim
```

A more portable alternative:

```bash
command -v vim
```

Windows PowerShell:

```powershell
Get-Command vim
```

# 🗁 Launching Vim

Vim can open files directly from the terminal.

### 🖆 Open Vim Without a File

```bash
vim
```

This starts Vim with an empty editing buffer.

### 🖆 Open an Existing File

```bash
vim README.md
```

If the file exists, Vim opens it.

If it does not exist, Vim creates a new buffer that can later be saved as that filename.

### 🖆 Create a New File

```bash
vim example.txt
```

Enter text and save it using:

```vim
:w
```

### 🖆 Open Multiple Files

```bash
vim file1.txt file2.txt file3.txt
```

Vim opens the first file and keeps the others in its argument list.

Inspect the argument list:

```vim
:args
```

Move to the next file:

```vim
:next
```

Move to the previous file:

```vim
:previous
```

### 🖆 Open a File at a Specific Line

```bash
vim +25 example.txt
```

This opens the file with the cursor positioned at line 25.

Open at the last line:

```bash
vim + example.txt
```

Open at a matching pattern:

```bash
vim +/function example.js
```

# 🗁 Vim Interface

Vim has a compact terminal interface consisting of several functional areas.

### 🖆 Interface Components

```text
┌──────────────────────────────────────────┐
│                File Content              │
│                                          │
│  1  function greet() {                   │
│  2      console.log("Hello");             │
│  3  }                                    │
│                                          │
│                                          │
├──────────────────────────────────────────┤
│                 Status Line              │
├──────────────────────────────────────────┤
│                 Command Line             │
└──────────────────────────────────────────┘
```

| Component | Purpose |
|---|---|
| File content area | Displays and edits text |
| Line numbers | Shows file line positions when enabled |
| Cursor | Indicates the current editing position |
| Status line | Displays file and editor information |
| Command line | Accepts Ex commands and search patterns |
| Message area | Displays status messages and errors |

### 🖆 Inspect the Current File

Display the current filename:

```vim
:file
```

Display the current file path:

```vim
:echo expand('%:p')
```

Display the current line number:

```vim
:echo line('.')
```

Display the current column:

```vim
:echo col('.')
```

# 🗁 Opening and Reading Files

Vim provides commands for opening files and navigating between them.

### 🖆 Open Another File

```vim
:e config.json
```

The `:e` command means edit.

It opens another file in the current window.

If the current buffer contains unsaved changes, Vim may prevent switching until those changes are saved or discarded.

### 🖆 Open a File in Read-Only Mode

```bash
vim -R config.json
```

This opens the file in read-only mode.

Alternatively:

```vim
:view config.json
```

### 🖆 Reload a File

```vim
:e!
```

This reloads the current file from disk and discards unsaved changes in the current buffer.

Use it only when those changes are no longer needed.

### 🖆 Display File Information

```vim
:file
```

Inspect the file encoding:

```vim
:set fileencoding?
```

Inspect the file format:

```vim
:set fileformat?
```

Common file formats include:

* `unix` for LF line endings.
* `dos` for CRLF line endings.
* `mac` for legacy CR line endings.

# 🗁 Saving Files

Vim uses Ex commands to save files.

### 🖆 Save the Current File

```vim
:w
```

The `:w` command writes the current buffer to disk.

### 🖆 Save and Continue Editing

```vim
:w
```

The editor remains open after saving.

### 🖆 Save As

```vim
:w new-file.txt
```

This writes the current buffer to another filename.

### 🖆 Save and Exit

```vim
:wq
```

This writes changes and exits Vim.

Another command:

```vim
:x
```

`:x` writes and exits only when the buffer has changed.

### 🖆 Force Save

```vim
:w!
```

This requests a forced write when Vim's normal write checks prevent saving.

A forced write does not automatically bypass operating-system permissions.

### 🖆 Write All Open Buffers

```vim
:wall
```

This attempts to write all modified buffers.

# 🗁 Exiting Vim

Exiting Vim is one of the first operations every new user should learn.

### 🖆 Exit Without Saving

```vim
:q!
```

This closes the current window without saving changes in its buffer.

### 🖆 Exit After Saving

```vim
:wq
```

### 🖆 Exit Without Changes

```vim
:q
```

This works when there are no unsaved changes.

### 🖆 Exit All Windows

```vim
:qa
```

This exits all windows when there are no unsaved changes.

Force exit all windows:

```vim
:qa!
```

Save all changes and exit:

```vim
:wqa
```

### 🖆 Common Exit Commands

| Command | Description |
|---|---|
| `:q` | Quit current window |
| `:q!` | Quit without saving |
| `:w` | Save current buffer |
| `:wq` | Save and quit |
| `:x` | Save if modified and quit |
| `:qa` | Quit all windows |
| `:qa!` | Force quit all windows |
| `:wqa` | Save all and quit |

# 🗁 Basic Vim Commands

Vim commands often combine an operation with a motion.

For now, learn a few basic Normal mode commands.

### 🖆 Enter Insert Mode

Press:

```text
i
```

This starts inserting text before the cursor.

Other insertion commands include:

| Command | Description |
|---|---|
| `i` | Insert before cursor |
| `I` | Insert at beginning of line |
| `a` | Append after cursor |
| `A` | Append at end of line |
| `o` | Open a new line below |
| `O` | Open a new line above |

### 🖆 Return to Normal Mode

Press:

```text
Esc
```

Normal mode is the primary mode for navigation and editing commands.

### 🖆 Delete Text

Delete the character under the cursor:

```text
x
```

Delete the current line:

```text
dd
```

### 🖆 Copy and Paste

Copy the current line:

```text
yy
```

Paste after the cursor:

```text
p
```

Paste before the cursor:

```text
P
```

### 🖆 Undo and Redo

Undo:

```text
u
```

Redo:

```text
Ctrl + r
```

### 🖆 Basic Navigation

| Key | Action |
|---|---|
| `h` | Move left |
| `j` | Move down |
| `k` | Move up |
| `l` | Move right |
| `0` | Move to first column |
| `^` | Move to first non-blank character |
| `$` | Move to end of line |
| `gg` | Move to first line |
| `G` | Move to last line |

These commands are executed in Normal mode.

# 🗁 Vim Built-in Tutorial

Vim includes an interactive tutorial for beginners.

### 🖆 Start the Tutorial

Run:

```bash
vimtutor
```

On systems with a language-specific tutorial:

```bash
vimtutor en
```

The tutorial provides guided exercises for:

* Navigation.
* Insertion.
* Deletion.
* Saving.
* Searching.
* Replacing.
* Editing commands.

### 🖆 Why Use Vim Tutor?

Vim is based on muscle memory.

The tutorial provides practical exercises that help develop familiarity with the editor's command model.

# 🗁 Vim Help System

Vim includes extensive built-in documentation.

### 🖆 Open General Help

```vim
:help
```

### 🖆 Search for a Topic

```vim
:help navigation
```

### 🖆 Find a Specific Command

```vim
:help :w
```

### 🖆 Find a Keyboard Command

```vim
:help dd
```

### 🖆 Help Navigation

| Command | Description |
|---|---|
| `:help` | Open general help |
| `:help topic` | Open documentation for a topic |
| `Ctrl + ]` | Follow a help link |
| `Ctrl + o` | Return to the previous help location |
| `Ctrl + i` | Move forward in help navigation history |
| `:q` | Close the help window |

# 🗁 Vim Command-Line Interface

Vim accepts Ex commands through its command line.

Press:

```text
:
```

This opens the command-line area at the bottom of the editor.

### 🖆 Common Ex Commands

| Command | Description |
|---|---|
| `:w` | Write current buffer |
| `:q` | Quit current window |
| `:e file` | Edit a file |
| `:files` | List buffers |
| `:pwd` | Display current working directory |
| `:cd path` | Change working directory |
| `:set number` | Enable line numbers |
| `:set nonumber` | Disable line numbers |
| `:help` | Open help documentation |

### 🖆 Execute an External Command

Vim can execute operating-system commands without exiting the editor.

Example:

```vim
:!ls -la
```

On Windows:

```vim
:!dir
```

The `:!` command executes an external shell command.

### 🖆 Change Working Directory

Display the current directory:

```vim
:pwd
```

Change the working directory:

```vim
:cd ~/projects
```

Change the directory to the current file's directory:

```vim
:cd %:p:h
```

This is useful when working with project files and relative paths.

# 🗁 Vim Version and Features

Vim's available functionality depends on the installed version and build configuration.

### 🖆 Display Version Information

```bash
vim --version
```

The output includes:

* Vim version.
* Build information.
* Compilation options.
* Supported features.
* Enabled and disabled capabilities.

### 🖆 Check Specific Features

Inside Vim:

```vim
:version
```

Feature flags can be inspected using:

```vim
:echo has('clipboard')
```

Example:

```vim
:echo has('persistent_undo')
```

A result of `1` means the feature is available; `0` means it is unavailable.

### 🖆 Clipboard Support

Clipboard integration depends on the Vim build and operating system.

Inspect support:

```vim
:echo has('clipboard')
```

When available, Vim can use the system clipboard through the `+` register.

For example:

```vim
"+y
```

This copies selected text to the system clipboard.

# 🗁 Working with Vim in Remote Environments

Vim is especially valuable when managing remote Linux machines.

### 🖆 Edit Remote Configuration Files

Connect to a remote server:

```bash
ssh developer@192.168.1.100
```

Open a configuration file:

```bash
sudo vim /etc/nginx/nginx.conf
```

Edit the required configuration and save it.

### 🖆 Edit System Files Safely

Before modifying important configuration files:

1. Inspect the existing configuration.
2. Create a backup when appropriate.
3. Make a focused change.
4. Validate the configuration.
5. Reload or restart the relevant service.

For example, after modifying an Nginx configuration:

```bash
sudo nginx -t
```

If the configuration is valid, reload Nginx using the appropriate service management command.

### 🖆 Vim and SSH Workflow

```mermaid id="9x9e3k"
flowchart TD
    A[Local Terminal] --> B[SSH Connection]
    B --> C[Remote Linux Server]
    C --> D[Launch Vim]
    D --> E[Edit Configuration]
    E --> F[Save Changes]
    F --> G[Validate Configuration]
    G --> H[Reload Service]
```

# 🗁 Practical Exercises

### 🖆 Exercise: Install and Launch Vim

Requirements:

1. Install Vim on your operating system.
2. Verify the installation.
3. Create a directory named `vim-practice`.
4. Open Vim.
5. Create a file named `hello.txt`.

### 🖆 Exercise: Create and Save a File

Create the following content:

```text
Hello, Vim!

Vim is a modal text editor.
I am learning keyboard-driven editing.
```

Requirements:

1. Enter Insert mode.
2. Write the content.
3. Return to Normal mode.
4. Save the file.
5. Exit Vim.
6. Reopen the file and verify the content.

### 🖆 Exercise: Practice Basic Commands

Create a file with at least ten lines.

Practice:

* Moving through lines.
* Inserting text.
* Deleting characters.
* Deleting lines.
* Copying lines.
* Pasting lines.
* Undoing changes.
* Redoing changes.

### 🖆 Exercise: Work with Multiple Files

Open three files:

```bash
vim index.js README.md config.json
```

Requirements:

1. Inspect the argument list.
2. Move to the next file.
3. Move to the previous file.
4. Edit one file.
5. Save the changes.
6. Exit Vim.

### 🖆 Exercise: Explore Vim Help

Requirements:

1. Open Vim help.
2. Find documentation for the `dd` command.
3. Find documentation for `:w`.
4. Follow a help link.
5. Return to the previous help location.
6. Close the help window.

# 🗁 Summary

Vim is a powerful modal text editor designed for keyboard-driven text manipulation.

The essential fundamentals include:

* Installing and launching Vim.
* Opening and creating files.
* Understanding the editor interface.
* Saving and exiting safely.
* Using basic navigation and editing commands.
* Executing Ex commands.
* Accessing built-in documentation.
* Inspecting Vim features.
* Editing files on remote Linux systems.

Understanding these fundamentals provides the foundation for learning Vim modes, navigation, editing operations, search, buffers, windows, macros, and customization.

# 🗁 Further Learning

* [Vim Official Website](https://www.vim.org/)
* [Vim User Manual](https://vimhelp.org/usr_toc.txt.html)
* [Vim Reference Manual](https://vimhelp.org/)
* [Vim Tutorial](https://vimhelp.org/usr_01.txt.html)
* [Neovim Documentation](https://neovim.io/doc/)
