# VS Code Integrated Terminal

The **Visual Studio Code Integrated Terminal** provides direct access to command-line tools inside the editor. It allows developers to execute commands, run development servers, manage packages, interact with Git, execute scripts, and automate development workflows without switching between applications.

VS Code integrates terminal functionality through its terminal panel while preserving the capabilities of the underlying shell, such as Bash, Zsh, PowerShell, Command Prompt, and other supported terminal environments.

### 🖆 Learning Objectives

By the end of this document, you will understand how to:

* Open, configure, and manage integrated terminals.
* Work with multiple terminal instances and terminal tabs.
* Select and configure different shells.
* Customize terminal appearance and behavior.
* Execute development commands efficiently.
* Configure terminal profiles and environment variables.
* Use tasks and terminal automation.
* Troubleshoot common terminal problems.
* Improve terminal productivity through keyboard shortcuts.

# 🗁 Understanding the Integrated Terminal

The integrated terminal is an embedded terminal interface inside VS Code. It runs a shell process and provides an interactive command-line environment.

Instead of opening an external terminal application, developers can execute commands directly within their current workspace.

### 🖆 How It Works

The integrated terminal consists of three primary components:

| Component | Responsibility |
|---|---|
| VS Code Terminal UI | Displays terminal output and accepts user input |
| Shell | Interprets and executes commands |
| Operating System | Provides processes, filesystem access, and system resources |

### 🖆 Architecture

```mermaid
flowchart TD
    A[VS Code Editor] --> B[Integrated Terminal UI]
    B --> C[Terminal Process]
    C --> D[Shell]
    D --> E[Operating System]
    E --> F[Filesystem]
    E --> G[Processes]
    E --> H[Network]
    D --> I[Command Output]
    I --> B
```

The terminal UI does not independently interpret commands. It communicates with a shell process, which handles command execution through the operating system.

### 🖆 Common Shells

| Shell | Platform | Typical Use |
|---|---|---|
| Bash | Linux, macOS, Windows through WSL | General development and scripting |
| Zsh | Linux, macOS | Interactive development workflows |
| PowerShell | Windows, Linux, macOS | System administration and automation |
| Command Prompt | Windows | Traditional Windows commands |
| Fish | Linux, macOS | Interactive shell experience |
| Git Bash | Windows | Unix-like command-line environment |
| WSL Bash | Windows | Linux development environment |

The available shells depend on the operating system and installed software.

# 🗁 Opening the Integrated Terminal

VS Code provides several ways to open the integrated terminal.

### 🖆 Keyboard Shortcut

| Platform | Shortcut |
|---|---|
| Windows | `Ctrl + `` |
| Linux | `Ctrl + `` |
| macOS | `Control + `` |

The backtick key is generally located below the `Esc` key.

Pressing the shortcut toggles the terminal panel.

### 🖆 Using the Menu

Navigate to:

`Terminal → New Terminal`

This opens a new terminal instance.

### 🖆 Using the Command Palette

1. Press `Ctrl + Shift + P`.
2. Search for `Terminal: Create New Terminal`.
3. Select the command.

### 🖆 Opening the Terminal at a Specific Location

You can open a terminal from a folder in the Explorer:

1. Open the Explorer panel.
2. Right-click a folder.
3. Select `Open in Integrated Terminal`.

The terminal starts with that folder as its working directory.

# 🗁 Terminal Panel Interface

The terminal panel is located in the lower section of the VS Code interface by default.

### 🖆 Main Interface Elements

| Element | Description |
|---|---|
| Terminal panel | Displays terminal sessions |
| Terminal tabs | Switches between terminal instances |
| New Terminal | Creates a new terminal |
| Split Terminal | Divides the terminal area |
| Kill Terminal | Terminates the selected terminal |
| Terminal profile selector | Selects an available shell profile |
| Maximize Panel | Expands the terminal panel |
| Close Panel | Hides the terminal panel |

### 🖆 Moving the Terminal Panel

VS Code allows you to change the terminal panel position.

Available positions may include:

* Panel at the bottom.
* Panel on the left.
* Panel on the right.

Use the Command Palette and search for:

* `View: Move Panel Left`
* `View: Move Panel Right`
* `View: Move Panel To Bottom`

You can also configure the panel location through settings.

```json
{
  "workbench.panel.defaultLocation": "bottom"
}
```

# 🗁 Managing Multiple Terminals

A single VS Code workspace can contain multiple terminal instances.

This is useful when working with frontend applications, backend services, databases, build processes, and other development tools simultaneously.

### 🖆 Creating Multiple Terminals

Use the New Terminal button in the terminal panel.

Alternatively:

1. Open the Command Palette.
2. Search for `Terminal: Create New Terminal`.
3. Execute the command again to create additional terminals.

Each terminal has its own shell process and working directory.

### 🖆 Example Development Workflow

A full-stack application might use separate terminals for different responsibilities.

| Terminal | Responsibility | Example Command |
|---|---|---|
| Terminal 1 | Frontend development server | `npm run dev` |
| Terminal 2 | Backend development server | `npm run server` |
| Terminal 3 | Database management | `psql` |
| Terminal 4 | Git operations | `git status` |
| Terminal 5 | Build and testing | `npm test` |

### 🖆 Splitting Terminals

Terminal splitting allows multiple terminal sessions to appear within the same panel.

To split a terminal:

* Select the Split Terminal button.
* Use the terminal context menu.
* Search for `Terminal: Split Terminal` in the Command Palette.

Each split terminal operates independently.

### 🖆 Terminal Layout

```mermaid
flowchart TD
    A[VS Code Terminal Panel]
    A --> B[Terminal 1]
    A --> C[Terminal 2]
    A --> D[Terminal 3]
    B --> E[Frontend Server]
    C --> F[Backend Server]
    D --> G[Database CLI]
```

### 🖆 Switching Between Terminals

You can switch terminals using:

* Terminal tabs.
* Terminal dropdown selector.
* Command Palette terminal commands.
* Terminal focus shortcuts.

Useful commands include:

* `Terminal: Focus Next Terminal`
* `Terminal: Focus Previous Terminal`
* `Terminal: Switch Active Terminal`

### 🖆 Renaming Terminals

Descriptive terminal names make complex workflows easier to manage.

For example:

* `Frontend`
* `Backend API`
* `PostgreSQL`
* `Git Operations`
* `Test Runner`

To rename a terminal:

1. Open the terminal context menu.
2. Select `Rename`.
3. Enter the new terminal name.

You can also configure terminal profiles with default names.

# 🗁 Configuring the Default Shell

VS Code supports multiple terminal profiles. You can choose which shell opens when creating a new terminal.

### 🖆 Selecting the Default Profile

1. Open the Command Palette.
2. Search for `Terminal: Select Default Profile`.
3. Select the preferred shell.
4. Create a new terminal.

Available profiles depend on your system configuration.

### 🖆 Windows Profiles

Common Windows terminal profiles include:

* PowerShell
* Command Prompt
* Git Bash
* Windows Subsystem for Linux
* Developer Command Prompt

Example profile configuration:

```json
{
  "terminal.integrated.profiles.windows": {
    "PowerShell": {
      "source": "PowerShell",
      "icon": "terminal-powershell"
    },
    "Command Prompt": {
      "path": [
        "${env:windir}\\Sysnative\\cmd.exe",
        "${env:windir}\\System32\\cmd.exe"
      ],
      "icon": "terminal-cmd"
    },
    "Git Bash": {
      "path": "C:\\Program Files\\Git\\bin\\bash.exe",
      "icon": "terminal-bash"
    }
  },
  "terminal.integrated.defaultProfile.windows": "PowerShell"
}
```

Adjust executable paths according to your installation.

### 🖆 Linux Profiles

Common Linux profiles include:

* Bash
* Zsh
* Fish

Example:

```json
{
  "terminal.integrated.profiles.linux": {
    "Bash": {
      "path": "/bin/bash",
      "icon": "terminal-bash"
    },
    "Zsh": {
      "path": "/usr/bin/zsh",
      "icon": "terminal"
    },
    "Fish": {
      "path": "/usr/bin/fish",
      "icon": "terminal"
    }
  },
  "terminal.integrated.defaultProfile.linux": "Bash"
}
```

Verify shell executable paths on your Linux distribution.

### 🖆 macOS Profiles

Common macOS shells include:

* Zsh
* Bash

Example:

```json
{
  "terminal.integrated.profiles.osx": {
    "Zsh": {
      "path": "/bin/zsh",
      "icon": "terminal"
    },
    "Bash": {
      "path": "/bin/bash",
      "icon": "terminal-bash"
    }
  },
  "terminal.integrated.defaultProfile.osx": "Zsh"
}
```

### 🖆 Understanding Shell Profile Settings

| Setting | Purpose |
|---|---|
| `terminal.integrated.profiles.windows` | Defines Windows terminal profiles |
| `terminal.integrated.profiles.linux` | Defines Linux terminal profiles |
| `terminal.integrated.profiles.osx` | Defines macOS terminal profiles |
| `terminal.integrated.defaultProfile.windows` | Selects the default Windows shell |
| `terminal.integrated.defaultProfile.linux` | Selects the default Linux shell |
| `terminal.integrated.defaultProfile.osx` | Selects the default macOS shell |

# 🗁 Terminal Settings

The integrated terminal provides several settings for controlling its behavior, appearance, and interaction.

### 🖆 Important Settings

| Setting | Description |
|---|---|
| `terminal.integrated.fontSize` | Terminal font size |
| `terminal.integrated.fontFamily` | Terminal font family |
| `terminal.integrated.fontWeight` | Normal font weight |
| `terminal.integrated.fontWeightBold` | Bold font weight |
| `terminal.integrated.lineHeight` | Terminal line height |
| `terminal.integrated.cursorStyle` | Cursor appearance |
| `terminal.integrated.cursorBlinking` | Enables cursor blinking |
| `terminal.integrated.scrollback` | Number of retained terminal lines |
| `terminal.integrated.copyOnSelection` | Copies selected text automatically |
| `terminal.integrated.rightClickBehavior` | Controls right-click behavior |
| `terminal.integrated.confirmOnKill` | Controls terminal termination confirmation |
| `terminal.integrated.defaultLocation` | Controls where new terminals open |

### 🖆 Example Terminal Configuration

```json
{
  "terminal.integrated.fontSize": 14,
  "terminal.integrated.fontFamily": "JetBrains Mono",
  "terminal.integrated.fontWeight": "normal",
  "terminal.integrated.fontWeightBold": "bold",
  "terminal.integrated.lineHeight": 1.2,
  "terminal.integrated.cursorStyle": "line",
  "terminal.integrated.cursorBlinking": true,
  "terminal.integrated.scrollback": 10000,
  "terminal.integrated.copyOnSelection": false,
  "terminal.integrated.confirmOnKill": "always",
  "terminal.integrated.defaultLocation": "view"
}
```

The configuration can be added to your user or workspace `settings.json`.

### 🖆 Terminal Font Configuration

A programming-oriented monospace font improves terminal readability.

Common choices include:

* JetBrains Mono
* Fira Code
* Cascadia Code
* Hack
* Ubuntu Mono

For example:

```json
{
  "terminal.integrated.fontFamily": "'JetBrains Mono', monospace",
  "terminal.integrated.fontSize": 14,
  "terminal.integrated.fontLigatures.enabled": true
}
```

Font ligatures require a font that supports them.

### 🖆 Terminal Cursor Styles

Supported cursor styles include:

| Value | Appearance |
|---|---|
| `block` | Block cursor |
| `line` | Vertical line cursor |
| `underline` | Horizontal underline cursor |

Example:

```json
{
  "terminal.integrated.cursorStyle": "line",
  "terminal.integrated.cursorBlinking": true
}
```

### 🖆 Terminal Scrollback

Scrollback determines how many previous terminal lines VS Code retains.

```json
{
  "terminal.integrated.scrollback": 20000
}
```

A larger scrollback value is useful when inspecting long build logs or application output. However, retaining excessive output can increase memory usage.

# 🗁 Working with Environment Variables

Environment variables provide configuration values to shell processes and applications.

They are commonly used for:

* Application configuration.
* Development environment selection.
* Executable paths.
* API endpoints.
* Build configuration.
* Runtime behavior.

### 🖆 Setting Variables in Bash

```bash
export NODE_ENV=development
export API_URL=http://localhost:3000

echo "$NODE_ENV"
echo "$API_URL"
```

These variables are available to child processes started from the shell.

### 🖆 Setting Variables in PowerShell

```powershell
$env:NODE_ENV = "development"
$env:API_URL = "http://localhost:3000"

Write-Output $env:NODE_ENV
Write-Output $env:API_URL
```

### 🖆 Setting Variables in Command Prompt

```cmd
set NODE_ENV=development
set API_URL=http://localhost:3000

echo %NODE_ENV%
echo %API_URL%
```

### 🖆 Configuring Environment Variables in VS Code

You can define environment variables for newly created terminal sessions.

Example:

```json
{
  "terminal.integrated.env.linux": {
    "NODE_ENV": "development",
    "APP_ENV": "local"
  },
  "terminal.integrated.env.windows": {
    "NODE_ENV": "development",
    "APP_ENV": "local"
  },
  "terminal.integrated.env.osx": {
    "NODE_ENV": "development",
    "APP_ENV": "local"
  }
}
```

These settings affect terminals created after the configuration is applied. Existing terminal sessions may need to be restarted.

### 🖆 Important Considerations

* Environment variable names are case-sensitive on many Unix-like systems.
* Windows environment variables are generally case-insensitive.
* Shell-specific variable syntax differs between Bash, PowerShell, and Command Prompt.
* Avoid placing passwords, API secrets, or private credentials in shared workspace settings.
* Use an appropriate secrets-management mechanism for sensitive configuration.

# 🗁 Terminal Environment and Working Directory

Every terminal process operates with a current working directory.

The working directory determines how relative file paths are resolved.

### 🖆 Checking the Current Directory

Bash and Zsh:

```bash
pwd
```

PowerShell:

```powershell
Get-Location
```

Command Prompt:

```cmd
cd
```

### 🖆 Changing Directories

```bash
cd frontend
cd ../backend
cd ..
cd ~
```

### 🖆 Workspace Root

VS Code commonly opens a new terminal at the workspace root.

For a project structured as:

```text
my-project/
├── frontend/
├── backend/
├── database/
├── package.json
└── README.md
```

The terminal can execute commands relative to the workspace root:

```bash
npm install
npm run build
```

To open a terminal in the frontend directory:

```bash
cd frontend
```

### 🖆 Configuring the Default Terminal Directory

You can customize the initial terminal working directory.

```json
{
  "terminal.integrated.cwd": "${workspaceFolder}"
}
```

For a specific project subdirectory:

```json
{
  "terminal.integrated.cwd": "${workspaceFolder}/backend"
}
```

On Windows, use paths appropriate for the selected shell and filesystem.

# 🗁 Terminal Commands for Developers

The integrated terminal supports commands from the configured shell.

### 🖆 Filesystem Operations

```bash
pwd
ls
ls -la
cd src
mkdir components
touch index.js
cp source.txt backup.txt
mv old-name.txt new-name.txt
rm temporary.txt
```

These examples use Unix-like commands. PowerShell and Command Prompt provide their own command syntax.

### 🖆 Git Operations

```bash
git status
git branch
git switch main
git pull
git add .
git commit -m "Add new feature"
git push
```

### 🖆 Node.js and npm

```bash
node --version
npm --version
npm install
npm run dev
npm run build
npm test
```

### 🖆 Python

```bash
python --version
python -m venv .venv
python -m pip install requests
python app.py
```

### 🖆 Docker

```bash
docker --version
docker ps
docker images
docker compose up -d
docker compose logs -f
docker compose down
```

The commands available depend on the tools installed and the environment configured on your machine.

# 🗁 Terminal Shell Integration

VS Code provides shell integration to improve the interaction between the editor and terminal.

Shell integration can help VS Code recognize:

* Command boundaries.
* Command execution status.
* Current working directory.
* Command decorations.
* Navigation between command output.
* Links to files and directories.

### 🖆 Shell Integration Features

When supported by the shell and its configuration, shell integration provides enhanced terminal navigation and command awareness.

For example, the terminal can distinguish individual commands and their output, making it easier to inspect command history.

### 🖆 Command Decorations

Terminal decorations can visually indicate command execution status.

Typical indicators include:

* Successful command execution.
* Failed command execution.
* Current command position.

### 🖆 Shell Integration Setting

```json
{
  "terminal.integrated.shellIntegration.enabled": true
}
```

Shell integration is supported for several common shells, including Bash, Zsh, PowerShell, and Fish. Availability and behavior depend on the shell version and configuration.

### 🖆 Navigating Command History

Most shells provide command history navigation through:

| Shortcut | Action |
|---|---|
| `Arrow Up` | Previous command |
| `Arrow Down` | Next command |
| `Ctrl + R` | Search command history in many Bash-compatible shells |
| `Ctrl + C` | Interrupt the current command |
| `Ctrl + L` | Clear the visible terminal screen in many shells |

These shortcuts may vary depending on the selected shell and its key bindings.

# 🗁 Terminal Profiles and Automation

Terminal profiles allow developers to define reusable shell configurations.

They can specify:

* Executable paths.
* Shell arguments.
* Environment variables.
* Profile icons.
* Initial working directories.
* Profile-specific settings.

### 🖆 Profile Configuration Example

```json
{
  "terminal.integrated.profiles.linux": {
    "Development Bash": {
      "path": "/bin/bash",
      "args": ["-l"],
      "icon": "terminal-bash",
      "overrideName": true
    }
  },
  "terminal.integrated.defaultProfile.linux": "Development Bash"
}
```

The `-l` argument starts Bash as a login shell.

### 🖆 Reusable Development Terminals

A typical development environment may use:

```text
Frontend Terminal
Backend Terminal
Database Terminal
Infrastructure Terminal
```

This separation makes it easier to monitor multiple processes without repeatedly changing the working directory or interrupting running applications.

# 🗁 Terminal Keyboard Shortcuts

The following shortcuts are useful for daily development.

| Action | Windows / Linux | macOS |
|---|---|---|
| Toggle Terminal | `Ctrl + `` | `Control + `` |
| Create New Terminal | `Ctrl + Shift + `` | `Control + Shift + `` |
| Split Terminal | `Ctrl + Shift + 5` | `Cmd + \` |
| Focus Terminal | `Ctrl + `` | `Control + `` |
| Clear Terminal | `Ctrl + L` | `Cmd + K` |
| Kill Terminal | Use terminal toolbar or Command Palette | Use terminal toolbar or Command Palette |
| Open Command Palette | `Ctrl + Shift + P` | `Cmd + Shift + P` |

Some shortcuts depend on the active terminal, keymap, and operating system. You can inspect or customize them through:

`File → Preferences → Keyboard Shortcuts`

On macOS:

`Code → Settings → Keyboard Shortcuts`

Search for the relevant terminal command to see its currently assigned shortcut.

# 🗁 Troubleshooting Integrated Terminal

Terminal issues can originate from shell configuration, executable paths, environment variables, permissions, or extension conflicts.

### 🖆 Terminal Does Not Open

Possible causes:

* Invalid shell executable path.
* Missing shell installation.
* Incorrect terminal profile configuration.
* Corrupted shell startup configuration.

Troubleshooting steps:

1. Open the Command Palette.
2. Run `Terminal: Select Default Profile`.
3. Select an available shell.
4. Create a new terminal.
5. Inspect the terminal error output.

### 🖆 Shell Executable Not Found

An executable path may be incorrect.

For Linux:

```bash
which bash
which zsh
which fish
```

For PowerShell:

```powershell
Get-Command pwsh
Get-Command powershell
```

Use the actual executable path in the terminal profile configuration.

### 🖆 Command Not Found

This commonly occurs when an application is not installed or its executable directory is missing from `PATH`.

Linux:

```bash
echo "$PATH"
which node
```

PowerShell:

```powershell
$env:PATH
Get-Command node
```

Windows Command Prompt:

```cmd
echo %PATH%
where node
```

### 🖆 Terminal Uses the Wrong Working Directory

Check the configured setting:

```json
{
  "terminal.integrated.cwd": "${workspaceFolder}"
}
```

Also verify whether the terminal was opened from a specific folder in the Explorer.

### 🖆 Terminal Output Is Not Displaying Correctly

Possible solutions:

* Check the selected terminal font.
* Verify the font supports the displayed characters.
* Reduce terminal font size.
* Restart the terminal.
* Check shell-specific color and formatting configuration.

### 🖆 Terminal Process Becomes Unresponsive

Try:

1. Press `Ctrl + C` to interrupt the running command.
2. Check whether a child process is still running.
3. Use the Kill Terminal command if necessary.
4. Create a new terminal session.
5. Inspect system resource usage if the problem persists.

### 🖆 Resetting Terminal Configuration

If a custom profile causes problems:

1. Open User Settings.
2. Search for `terminal.integrated`.
3. Review customized settings.
4. Remove invalid profile definitions.
5. Select a known working default shell.
6. Restart the terminal.

# 🗁 Productivity Best Practices

### 🖆 Organize Terminals by Responsibility

Use descriptive names instead of relying on terminal numbers.

For example:

```text
Frontend
Backend API
PostgreSQL
Docker
Git
```

### 🖆 Keep Long-Running Processes Separate

Do not run multiple unrelated development servers in one terminal session.

Separate terminals make it easier to monitor output, identify errors, and restart individual processes.

### 🖆 Use Workspace-Specific Configuration Carefully

Workspace settings are useful for project-specific terminal behavior.

However, avoid committing machine-specific executable paths or sensitive environment variables into shared project configuration.

### 🖆 Use the Appropriate Shell

Choose a shell based on your workflow:

* Bash or Zsh for Linux-oriented development.
* PowerShell for Windows administration and scripting.
* WSL for Linux-based development on Windows.
* Git Bash for Unix-like Git workflows on Windows.

### 🖆 Avoid Unnecessary Terminal Processes

Terminate unused sessions to reduce resource consumption and prevent background processes from remaining active unintentionally.

### 🖆 Use Tasks for Repeatable Commands

For frequently executed project commands, consider VS Code Tasks instead of manually entering the same command repeatedly.

Tasks can automate builds, tests, scripts, and other development operations.

# 🗁 Practical Exercises

### 🖆 Exercise: Configure a Default Shell

1. Open VS Code.
2. Open the integrated terminal.
3. Select your preferred shell.
4. Set it as the default profile.
5. Create a new terminal.
6. Verify the selected shell.

### 🖆 Exercise: Manage Multiple Terminals

Create three terminal sessions:

```text
Terminal 1: Frontend
Terminal 2: Backend
Terminal 3: Database
```

Rename each terminal and practice switching between them.

### 🖆 Exercise: Configure Terminal Appearance

Add the following settings:

```json
{
  "terminal.integrated.fontSize": 14,
  "terminal.integrated.fontFamily": "JetBrains Mono",
  "terminal.integrated.cursorStyle": "line",
  "terminal.integrated.cursorBlinking": true,
  "terminal.integrated.scrollback": 10000
}
```

Observe how these settings affect the terminal interface.

### 🖆 Exercise: Run a Full-Stack Application

Create separate terminals for frontend and backend development.

Frontend:

```bash
cd frontend
npm install
npm run dev
```

Backend:

```bash
cd backend
npm install
npm run dev
```

Verify that both services are running independently.

### 🖆 Exercise: Configure Environment Variables

Bash:

```bash
export APP_ENV=development
echo "$APP_ENV"
```

PowerShell:

```powershell
$env:APP_ENV = "development"
Write-Output $env:APP_ENV
```

Compare how different shells handle environment variables.

# 🗁 Quick Reference

| Task | Command or Setting |
|---|---|
| Open terminal | `Ctrl + `` |
| Create terminal | `Terminal: Create New Terminal` |
| Select default shell | `Terminal: Select Default Profile` |
| Split terminal | `Terminal: Split Terminal` |
| Rename terminal | Terminal context menu → Rename |
| Check current directory | `pwd` |
| Change directory | `cd directory-name` |
| List files | `ls` |
| Clear terminal | `clear` |
| Interrupt command | `Ctrl + C` |
| Configure font | `terminal.integrated.fontFamily` |
| Configure font size | `terminal.integrated.fontSize` |
| Configure scrollback | `terminal.integrated.scrollback` |
| Configure working directory | `terminal.integrated.cwd` |
| Configure environment | `terminal.integrated.env.*` |

# 🗁 Summary

The VS Code Integrated Terminal provides a unified command-line environment directly inside the editor.

Its major capabilities include:

* Running multiple independent shell sessions.
* Configuring Bash, Zsh, PowerShell, and other shells.
* Managing terminal profiles and environment variables.
* Customizing terminal appearance and behavior.
* Executing development, build, testing, and deployment commands.
* Integrating shell functionality with the VS Code interface.
* Improving productivity through terminal management and automation.

A well-configured integrated terminal reduces context switching and provides an efficient environment for modern software development.

# 🗁 Further Learning

* [VS Code Integrated Terminal Documentation](https://code.visualstudio.com/docs/terminal/basics)
* [VS Code Terminal Profiles](https://code.visualstudio.com/docs/terminal/profiles)
* [VS Code Terminal Advanced Topics](https://code.visualstudio.com/docs/terminal/advanced)
* [VS Code Terminal Shell Integration](https://code.visualstudio.com/docs/terminal/shell-integration)
* [VS Code User and Workspace Settings](https://code.visualstudio.com/docs/configure/settings)
