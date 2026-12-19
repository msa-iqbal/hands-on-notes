# Code Editors

Code editors are essential software development tools used to create, modify, organize, and maintain source code. They provide features such as syntax highlighting, code completion, diagnostics, navigation, formatting, debugging integrations, and extensions.

A suitable code editor improves development speed, reduces common mistakes, and makes large codebases easier to understand and maintain.

# 🗁 What Is a Code Editor?

A code editor is an application designed for writing and editing source code. Unlike basic text editors, modern code editors understand programming languages and provide development-oriented features.

Common capabilities include:

* Syntax highlighting
* Code completion and suggestions
* Automatic indentation
* Code formatting
* Syntax and error diagnostics
* File and project navigation
* Search and replace
* Integrated terminal
* Version control integration
* Extensions and plugins
* Debugging support

# 🗁 Code Editor vs IDE

A code editor focuses primarily on editing source code and can be extended with additional development tools. An Integrated Development Environment (IDE) combines code editing with a broader set of development capabilities.

| Feature | Code Editor | IDE |
|---|---|---|
| Source code editing | Yes | Yes |
| Syntax highlighting | Usually | Yes |
| Code completion | Usually | Yes |
| Debugging | Often through extensions | Usually integrated |
| Build tools | Often external or extension-based | Often integrated |
| Project management | Basic to advanced | Usually advanced |
| Resource usage | Often lower | Often higher |
| Customization | Usually extension-based | Varies |

The distinction is not absolute. Modern editors such as Visual Studio Code can provide many IDE-like capabilities through extensions.

# 🗁 Popular Code Editors

### 🖆 Visual Studio Code

Visual Studio Code (VS Code) is a free, open-source-based source code editor developed by Microsoft. It is available for Windows, Linux, and macOS.

Important features:

* IntelliSense for code completion
* Integrated terminal
* Built-in Git integration
* Debugging support
* Extension marketplace
* Multi-root workspaces
* Remote development
* Customizable themes and keybindings
* Integrated source control
* Language-specific tooling

Common use cases:

* Frontend development
* Backend development
* Python development
* Node.js development
* DevOps and infrastructure configuration
* Markdown documentation
* General-purpose programming

Official website: <https://code.visualstudio.com/>

### 🖆 VSCodium

VSCodium is a community-driven distribution of Visual Studio Code. It is built from Microsoft's VS Code source code but uses community build configurations and does not include Microsoft's branding or telemetry configuration.

Important characteristics:

* Open-source distribution
* Familiar VS Code interface
* Extension support
* Integrated terminal
* Git integration
* Customizable development environment

Some extensions available in Microsoft's Visual Studio Code marketplace may not be available through VSCodium's default extension sources.

Official website: <https://vscodium.com/>

### 🖆 Sublime Text

Sublime Text is a lightweight, fast, and highly customizable code editor.

Important features:

* Fast startup
* Multiple selections
* Command palette
* Powerful search and replace
* Split editing
* Syntax highlighting
* Plugin support
* Custom keybindings

Common use cases:

* Quick source code editing
* Large text files
* Configuration files
* Lightweight programming workflows

Official website: <https://www.sublimetext.com/>

### 🖆 Notepad++

Notepad++ is a lightweight source code and text editor for Windows.

Important features:

* Syntax highlighting
* Multiple document editing
* Search and replace
* Macro recording
* Plugin support
* File comparison through plugins
* Lightweight resource usage

Common use cases:

* Configuration file editing
* Log inspection
* Quick scripts
* Text processing
* Windows administration tasks

Official website: <https://notepad-plus-plus.org/>

### 🖆 Vim

Vim is a modal text editor designed for efficient keyboard-based editing. It is commonly used in Linux and Unix environments, remote servers, and terminal-based workflows.

Important concepts:

* Normal mode
* Insert mode
* Visual mode
* Command-line mode
* Registers
* Macros
* Buffers
* Windows and tabs
* Vimscript configuration

Common use cases:

* Editing files over SSH
* Linux administration
* Terminal-based development
* Efficient keyboard-driven editing

Official website: <https://www.vim.org/>

### 🖆 Neovim

Neovim is an extensible, modernized fork of Vim. It maintains Vim's modal editing model while improving extensibility and integration with modern development tooling.

Important features:

* Lua-based configuration
* Built-in Language Server Protocol client
* Tree-sitter integration
* Asynchronous job support
* Plugin ecosystem
* Terminal integration
* Advanced customization

Common use cases:

* Keyboard-driven development
* Terminal-based programming
* Highly customized development environments
* Remote server administration

Official website: <https://neovim.io/>

### 🖆 Emacs

GNU Emacs is an extensible text editor that can be customized into a complete development environment.

Important features:

* Emacs Lisp customization
* Major and minor modes
* Powerful keyboard commands
* Integrated terminal and shell tools
* Version control integration
* Package ecosystem
* Org mode for notes and documentation

Common use cases:

* Software development
* Technical writing
* Documentation management
* Research and note-taking
* Highly customized workflows

Official website: <https://www.gnu.org/software/emacs/>

### 🖆 JetBrains IDEs

JetBrains provides specialized development environments for different programming languages and platforms.

Popular products include:

* IntelliJ IDEA: Java and JVM development
* PyCharm: Python development
* WebStorm: JavaScript and TypeScript development
* PhpStorm: PHP development
* CLion: C and C++ development
* GoLand: Go development
* Rider: .NET development
* RubyMine: Ruby development

JetBrains products provide advanced code analysis, navigation, refactoring, debugging, testing, and framework integration.

Official website: <https://www.jetbrains.com/>

# 🗁 Understanding VS Code Architecture

VS Code is built around a modular architecture. Its functionality is extended through language services, extensions, integrated tools, and workspace configuration.

Important components include:

* Workbench: The main user interface.
* Editor: The source code editing area.
* Explorer: File and folder navigation.
* Extensions: Additional editor functionality.
* Language Server Protocol: Communication between the editor and language servers.
* Integrated Terminal: Shell access within the editor.
* Debug Adapter Protocol: Communication between the editor and debugging adapters.

# 🗁 Typical Code Editor Architecture

```mermaid
flowchart TD
    USER["Developer"]
    EDITOR["Code Editor"]
    WORKBENCH["Workbench and UI"]
    CORE["Editor Core"]
    EXT["Extension Host"]
    LSP["Language Server"]
    DEBUG["Debug Adapter"]
    TERMINAL["Integrated Terminal"]
    FILES["Project Files"]
    GIT["Version Control"]

    USER --> EDITOR
    EDITOR --> WORKBENCH
    WORKBENCH --> CORE
    WORKBENCH --> EXT
    CORE --> FILES
    EXT --> LSP
    EXT --> DEBUG
    WORKBENCH --> TERMINAL
    WORKBENCH --> GIT
```

# 🗁 Essential Code Editor Features

### 🖆 Syntax Highlighting

Syntax highlighting assigns different visual styles to programming language elements.

For example, an editor may distinguish:

* Keywords
* Variables
* Functions
* Strings
* Comments
* Operators
* Types
* Constants

Example:

```javascript
const greeting = "Hello, World!";

function sayHello(name) {
    return `${greeting} My name is ${name}.`;
}

console.log(sayHello("Developer"));
```

Syntax highlighting improves readability and helps developers recognize language structures.

### 🖆 IntelliSense and Code Completion

IntelliSense provides contextual suggestions while writing code.

It may suggest:

* Variable names
* Function names
* Method parameters
* Object properties
* Class members
* Imported modules
* Available APIs
* Type information

The quality of suggestions depends on the language server, project configuration, installed extensions, and available type information.

### 🖆 Code Navigation

Code navigation helps developers move through a project without manually searching every file.

Common capabilities include:

* Go to Definition
* Go to Declaration
* Find References
* Go to Symbol
* Workspace Symbol Search
* Peek Definition
* Navigate Back and Forward

These features become particularly useful in large applications and multi-module projects.

### 🖆 Code Formatting

Formatters automatically apply consistent formatting rules to source code.

Examples include:

* Prettier for JavaScript, TypeScript, CSS, HTML, JSON, and Markdown
* Black for Python
* gofmt for Go
* clang-format for C and C++
* rustfmt for Rust

Formatting helps maintain consistent code style across a development team.

### 🖆 Linting and Diagnostics

Linters analyze source code and identify potential problems.

They can detect:

* Syntax problems
* Unused variables
* Undefined identifiers
* Code style violations
* Suspicious expressions
* Potential programming errors
* Accessibility issues

Examples include ESLint, Pylint, Ruff, and Stylelint.

### 🖆 Integrated Terminal

An integrated terminal allows developers to execute shell commands without leaving the editor.

Typical commands include:

```bash
git status
npm install
npm run dev
python app.py
docker compose up -d
```

The terminal generally uses the system's installed shell, such as Bash, Zsh, PowerShell, or Command Prompt.

### 🖆 Search and Replace

Search functionality helps locate text across files and directories.

Useful capabilities include:

* Search in current file
* Search across the workspace
* Replace in current file
* Replace across multiple files
* Regular expression search
* Case-sensitive search
* Whole-word matching
* Include and exclude file patterns

Use workspace-wide replacements carefully, especially when modifying configuration files or application code.

### 🖆 Multi-Cursor Editing

Multi-cursor editing allows developers to edit several locations simultaneously.

Typical operations include:

* Add cursors above or below
* Select matching occurrences
* Select all matching occurrences
* Edit multiple lines
* Perform column-based selection

This is useful for repetitive changes involving variable names, configuration values, or structured text.

# 🗁 VS Code Installation

### 🖆 Install on Ubuntu and Debian

VS Code can be installed using Microsoft's official APT repository or a downloaded Debian package.

One approach is to download the official `.deb` package from:

<https://code.visualstudio.com/>

Install the downloaded package:

```bash
sudo apt install ./code_*.deb
```

Alternatively, configure Microsoft's official repository using the installation instructions provided on the VS Code website.

Launch VS Code:

```bash
code
```

Open the current directory:

```bash
code .
```

Open a specific project:

```bash
code /path/to/project
```

### 🖆 Install on Windows

Download the Windows installer from:

<https://code.visualstudio.com/>

Run the installer and follow the installation wizard.

After installation, open VS Code from the Start menu or launch it from a terminal if the command-line option is available:

```powershell
code .
```

### 🖆 Install on macOS

Download the macOS version from:

<https://code.visualstudio.com/>

Move Visual Studio Code into the Applications folder.

To enable the `code` command, use the Command Palette and select the option for installing the shell command in the PATH, when available.

# 🗁 VS Code User Interface

The main VS Code interface contains several areas.

| Area | Purpose |
|---|---|
| Activity Bar | Switch between major views |
| Side Bar | Display Explorer, Search, Source Control, and Extensions |
| Editor | Write and edit source code |
| Panel | Display terminal, problems, output, and debug console |
| Status Bar | Show file and workspace information |
| Command Palette | Search and execute editor commands |

# 🗁 VS Code Command Palette

The Command Palette provides quick access to editor commands.

Open it using:

* Linux and Windows: `Ctrl + Shift + P`
* macOS: `Cmd + Shift + P`

Examples of useful commands:

* Format Document
* Change Language Mode
* Configure User Snippets
* Preferences: Open Settings
* Extensions: Install Extensions
* Git: Commit
* Developer: Reload Window

The Command Palette is one of the most useful features for discovering and executing editor functionality.

# 🗁 VS Code Keyboard Shortcuts

The following shortcuts use the default Linux and Windows keybindings unless otherwise stated.

| Shortcut | Action |
|---|---|
| `Ctrl + Shift + P` | Open Command Palette |
| `Ctrl + P` | Quick Open |
| `Ctrl + Shift + N` | Open New Window |
| `Ctrl + N` | New File |
| `Ctrl + S` | Save File |
| `Ctrl + Shift + S` | Save As |
| `Ctrl + F` | Find |
| `Ctrl + H` | Replace |
| `Ctrl + Shift + F` | Search Across Files |
| `Ctrl + Shift + H` | Replace Across Files |
| `Ctrl + /` | Toggle Line Comment |
| `Shift + Alt + F` | Format Document |
| `F12` | Go to Definition |
| `Shift + F12` | Find All References |
| `Ctrl + Shift + E` | Explorer |
| `Ctrl + Shift + G` | Source Control |
| `Ctrl + Shift + X` | Extensions |
| `` Ctrl + ` `` | Toggle Integrated Terminal |
| `Ctrl + B` | Toggle Side Bar |
| `Ctrl + Shift + M` | Problems Panel |

Shortcuts may vary by operating system, keyboard layout, and user configuration.

# 🗁 VS Code Extensions

Extensions add functionality to VS Code without requiring changes to its core application.

They can provide:

* Language support
* Framework tooling
* Code formatting
* Linting
* Debugging
* Testing
* Database integration
* Remote development
* Container management
* Documentation support

### 🖆 Recommended Extensions

| Extension | Purpose |
|---|---|
| Prettier | Code formatting |
| ESLint | JavaScript and TypeScript linting |
| Python | Python language support |
| Pylance | Python language intelligence |
| C/C++ | C and C++ development |
| CMake Tools | CMake project integration |
| Extension Pack for Java | Java development tools |
| PHP Intelephense | PHP language intelligence |
| Go | Go development tools |
| rust-analyzer | Rust language support |
| Docker | Container development |
| Remote - SSH | Remote development over SSH |
| GitLens | Enhanced Git information |
| Markdown All in One | Markdown productivity |
| YAML | YAML language support |
| EditorConfig | Consistent editor configuration |

Install extensions from the Extensions view or the Command Palette.

Always review an extension's publisher, permissions, maintenance activity, and reputation before installing it.

# 🗁 VS Code Settings

VS Code provides user-level and workspace-level settings.

* User settings apply across projects.
* Workspace settings apply to the current project.
* Folder-specific settings can be used in multi-root workspaces.

Open Settings using:

```text
Ctrl + ,
```

Settings can be modified through the graphical interface or `settings.json`.

Example configuration:

```json
{
    "editor.fontSize": 14,
    "editor.fontFamily": "JetBrains Mono, Consolas, monospace",
    "editor.tabSize": 4,
    "editor.insertSpaces": true,
    "editor.wordWrap": "on",
    "editor.minimap.enabled": false,
    "editor.formatOnSave": true,
    "files.autoSave": "afterDelay",
    "files.autoSaveDelay": 1000,
    "terminal.integrated.defaultProfile.linux": "bash",
    "workbench.startupEditor": "none"
}
```

Use valid setting names for the installed VS Code version and operating system. Some settings are platform-specific.

# 🗁 EditorConfig

EditorConfig helps maintain consistent basic formatting rules across different editors and IDEs.

Create an `.editorconfig` file in the project root:

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
indent_style = space
indent_size = 4
trim_trailing_whitespace = true

[*.md]
trim_trailing_whitespace = false

[*.{json,yml,yaml}]
indent_size = 2

[Makefile]
indent_style = tab
```

The EditorConfig extension or native editor support applies these settings where supported.

# 🗁 Project-Level VS Code Configuration

A project can store shared editor configuration inside a `.vscode` directory.

Example structure:

```text
project/
├── .vscode/
│   ├── settings.json
│   ├── extensions.json
│   ├── launch.json
│   └── tasks.json
├── src/
├── tests/
├── package.json
└── README.md
```

Common files:

* `settings.json`: Workspace-specific editor settings.
* `extensions.json`: Recommended extensions.
* `launch.json`: Debugging configurations.
* `tasks.json`: Build and automation tasks.

Example extension recommendations:

```json
{
    "recommendations": [
        "esbenp.prettier-vscode",
        "dbaeumer.vscode-eslint",
        "editorconfig.editorconfig"
    ]
}
```

Recommendations help team members install commonly used extensions. They do not automatically install or enforce those extensions.

# 🗁 Code Editor and Language Server Protocol

The Language Server Protocol (LSP) defines a standard communication method between code editors and language servers.

A language server analyzes source code and provides language-aware capabilities.

Common LSP features include:

* Completion
* Hover information
* Diagnostics
* Go to Definition
* Find References
* Rename Symbol
* Document Symbols
* Code Actions

Instead of implementing complete language intelligence independently, multiple editors can communicate with compatible language servers.

### 🖆 LSP Architecture

```mermaid
flowchart LR
    EDITOR["Code Editor"]
    CLIENT["LSP Client"]
    SERVER["Language Server"]
    PROJECT["Source Code and Project Files"]

    EDITOR --> CLIENT
    CLIENT <-->|"LSP Messages"| SERVER
    SERVER --> PROJECT
    SERVER -->|"Diagnostics and Symbols"| CLIENT
    CLIENT --> EDITOR
```

Examples of language servers:

| Language | Language Server |
|---|---|
| Python | Pyright or basedpyright |
| TypeScript and JavaScript | TypeScript Language Server |
| PHP | Intelephense |
| Go | gopls |
| Rust | rust-analyzer |
| C and C++ | clangd |
| HTML and CSS | vscode language services or compatible servers |
| YAML | YAML Language Server |

# 🗁 Debugging Support

A code editor can integrate debugging tools to execute applications step by step.

Common debugging capabilities:

* Breakpoints
* Conditional breakpoints
* Step Into
* Step Over
* Step Out
* Variable inspection
* Call stack inspection
* Watch expressions
* Debug console

The Debug Adapter Protocol (DAP) standardizes communication between editors and debugging adapters.

```mermaid
flowchart TD
    DEV["Developer"]
    EDITOR["Code Editor"]
    ADAPTER["Debug Adapter"]
    RUNTIME["Program Runtime"]
    APP["Application"]

    DEV --> EDITOR
    EDITOR --> ADAPTER
    ADAPTER --> RUNTIME
    RUNTIME --> APP
    APP --> RUNTIME
    RUNTIME --> ADAPTER
    ADAPTER --> EDITOR
```

A debugger requires suitable runtime or language-specific debugging support. Installing an editor alone does not guarantee that every programming language can be debugged.

# 🗁 Code Editor and Version Control

Modern code editors integrate with Git and other version control systems.

Common operations include:

* View changed files
* Inspect differences
* Stage changes
* Commit changes
* Create branches
* Switch branches
* Resolve merge conflicts
* View commit history
* Push and pull changes

Example Git commands available through the integrated terminal:

```bash
git status
git add .
git commit -m "Add user authentication"
git push
```

The editor provides a graphical interface, but understanding Git commands remains important.

# 🗁 Code Editor and Build Tools

Editors can integrate with external build tools to compile, bundle, or package applications.

Examples include:

| Tool | Common Purpose |
|---|---|
| Make | Build automation |
| CMake | Cross-platform build configuration |
| npm scripts | JavaScript project tasks |
| Vite | Frontend development and bundling |
| Webpack | JavaScript module bundling |
| Maven | Java project builds |
| Gradle | JVM and Android builds |
| MSBuild | Microsoft development builds |

A code editor generally invokes these tools rather than replacing them.

# 🗁 Code Editor and Testing Tools

Testing tools can be integrated into the editor to execute tests and display results.

Examples:

* Jest and Vitest for JavaScript and TypeScript
* Pytest and unittest for Python
* PHPUnit for PHP
* JUnit for Java
* Go's built-in testing package
* CTest for CMake projects

A productive workflow combines test execution, failure navigation, debugging, and code editing.

# 🗁 Choosing a Code Editor

Choose an editor based on the development environment, project requirements, and personal workflow.

| Requirement | Suitable Options |
|---|---|
| General-purpose development | VS Code |
| VS Code-based open-source distribution | VSCodium |
| Lightweight editing | Sublime Text |
| Windows text and code editing | Notepad++ |
| Terminal-based editing | Vim or Neovim |
| Extensible text environment | Emacs |
| Specialized Java development | IntelliJ IDEA |
| Specialized Python development | PyCharm |
| Specialized web development | WebStorm |
| Specialized C and C++ development | CLion |

# 🗁 Organizing a Development Workspace

A consistent project structure makes source code easier to navigate.

Example:

```text
my-application/
├── .vscode/
│   ├── extensions.json
│   └── settings.json
├── src/
│   ├── components/
│   ├── services/
│   └── utils/
├── tests/
├── docs/
├── scripts/
├── .editorconfig
├── .gitignore
├── package.json
└── README.md
```

Keep project configuration files under version control when they represent shared team conventions. Avoid committing personal workspace settings, secrets, or machine-specific paths.

# 🗁 Development Workflow Using a Code Editor

A typical development workflow follows these steps:

```mermaid
flowchart TD
    A["Open Project"]
    B["Review Project Structure"]
    C["Configure Editor and Extensions"]
    D["Write or Modify Code"]
    E["Format and Lint"]
    F["Run Tests"]
    G{"Tests Successful?"}
    H["Debug and Fix Problems"]
    I["Review Changes"]
    J["Commit Changes"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G -->|"No"| H
    H --> D
    G -->|"Yes"| I
    I --> J
```

# 🗁 Productivity Best Practices

* Learn the editor's keyboard shortcuts.
* Use the Command Palette instead of navigating menus repeatedly.
* Keep extensions limited to those that provide real value.
* Enable formatting on save when it fits the project's conventions.
* Use EditorConfig for shared formatting rules.
* Configure workspace-specific settings carefully.
* Use integrated Git tools while maintaining command-line Git knowledge.
* Learn debugging and test integration.
* Keep project configuration in version control when appropriate.
* Use consistent naming and directory structures.
* Avoid installing untrusted extensions.
* Review extension permissions and update history.
* Back up important editor configuration.
* Use a consistent font and readable theme.
* Keep the editor and extensions updated.

# 🗁 Common Problems and Solutions

| Problem | Possible Cause | Solution |
|---|---|---|
| Code completion is unavailable | Missing language server or extension | Install and configure language support |
| Formatting does not work | Formatter not installed or configured | Install the formatter and select it as the default |
| Incorrect syntax highlighting | Wrong language mode | Select the correct language mode |
| Terminal command is not found | Executable is missing from PATH | Install the tool or correct PATH |
| Extension fails to activate | Compatibility issue or configuration error | Inspect extension logs and update it |
| Debugging does not start | Missing debugger or incorrect launch configuration | Install the required debugger and review `launch.json` |
| Git changes are not visible | Git repository not detected | Open the repository root and verify Git installation |
| Editor becomes slow | Heavy extensions or large workspace | Disable unnecessary extensions and exclude generated directories |
| Settings are inconsistent | User and workspace settings conflict | Review the effective configuration |
| Remote development fails | SSH or remote environment configuration issue | Verify connectivity, credentials, and remote dependencies |

# 🗁 Security and Maintenance

Code editors are part of the software supply chain. Their extensions, plugins, language servers, and integrated terminals can execute code on the development machine.

Follow these practices:

* Download editors from official websites or trusted package repositories.
* Install extensions from trusted publishers.
* Review extension permissions and maintenance history.
* Keep editors, extensions, and language servers updated.
* Avoid opening untrusted projects without understanding their configuration.
* Review workspace trust settings.
* Do not store passwords, API keys, or tokens in editor settings.
* Exclude secrets and local configuration from Git.
* Review tasks and debugging configurations before executing them.
* Use separate development environments for untrusted code when appropriate.
* Back up important settings and keybindings.

# 🗁 Useful Official Resources

| Resource | Website |
|---|---|
| Visual Studio Code | <https://code.visualstudio.com/> |
| VS Code Documentation | <https://code.visualstudio.com/docs> |
| VS Code Keyboard Shortcuts | <https://code.visualstudio.com/shortcuts/keyboard-shortcuts-linux.pdf> |
| VSCodium | <https://vscodium.com/> |
| Sublime Text | <https://www.sublimetext.com/> |
| Notepad++ | <https://notepad-plus-plus.org/> |
| Vim | <https://www.vim.org/> |
| Neovim | <https://neovim.io/> |
| GNU Emacs | <https://www.gnu.org/software/emacs/> |
| JetBrains | <https://www.jetbrains.com/> |
| Language Server Protocol | <https://microsoft.github.io/language-server-protocol/> |
| Debug Adapter Protocol | <https://microsoft.github.io/debug-adapter-protocol/> |
| EditorConfig | <https://editorconfig.org/> |

# 🗁 Practical Checklist

* [ ] Install a code editor suitable for the development environment.
* [ ] Learn its interface and navigation features.
* [ ] Configure the editor font, theme, and indentation.
* [ ] Learn essential keyboard shortcuts.
* [ ] Install required language extensions.
* [ ] Configure language servers and code completion.
* [ ] Set up a formatter and linter.
* [ ] Configure Git integration.
* [ ] Learn how to use the integrated terminal.
* [ ] Configure debugging support.
* [ ] Integrate project testing tools.
* [ ] Create shared workspace settings where appropriate.
* [ ] Review extension security and maintenance.
* [ ] Back up important editor configurations.

# 🗁 Summary

Code editors are fundamental tools in modern software development. They provide an environment for writing, navigating, formatting, debugging, and maintaining source code.

VS Code is a versatile general-purpose choice, while Vim, Neovim, Emacs, Sublime Text, and specialized JetBrains IDEs support different development preferences and workflows.

A productive editor setup combines language support, formatting, linting, debugging, testing, version control, and consistent project configuration. The goal is not to install the largest number of extensions, but to build a reliable development environment that supports the project's actual requirements.
