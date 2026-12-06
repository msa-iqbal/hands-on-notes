# Visual Studio Code

Visual Studio Code (VS Code) is a lightweight, extensible source-code editor developed by Microsoft. It provides tools for writing, navigating, debugging, and managing code across multiple programming languages and development environments.

VS Code combines a powerful editor with an integrated terminal, source control, debugging tools, extensions, workspace management, and customizable code snippets.

# 🗁 Installation

Download VS Code from the official website:

* [Visual Studio Code](https://code.visualstudio.com/)

Choose the installer for your operating system.

**Ubuntu / Debian**

Download the `.deb` package from the official website and install it:

```bash
sudo apt install ./code_*.deb
```

Alternatively, install it using Microsoft's official repository or Snap package:

```bash
sudo snap install code --classic
```

**Windows**

1. Download the Windows installer.
2. Run the installer.
3. Accept the license agreement.
4. Select the installation options.
5. Complete the installation.
6. Launch Visual Studio Code.

**macOS**

1. Download the macOS archive.
2. Extract the application.
3. Move Visual Studio Code to the Applications folder.
4. Launch the application.

# 🗁 Launching VS Code

Launch VS Code from the graphical application menu or terminal.

```bash
code
```

Open the current directory as a workspace:

```bash
code .
```

Open a specific project:

```bash
code /path/to/project
```

Open a particular file:

```bash
code app.js
```

Open a file at a specific line and column:

```bash
code -g app.js:25:10
```

Open a new window:

```bash
code -n
```

Reuse the existing window:

```bash
code -r
```

Check the installed version:

```bash
code --version
```

# 🗁 User Interface

The VS Code interface consists of several major areas.

| Area | Purpose |
|---|---|
| Activity Bar | Switch between Explorer, Search, Source Control, Run and Debug, and Extensions |
| Side Bar | Display the selected activity's content |
| Editor | Create and edit source-code files |
| Editor Groups | Work with multiple files side by side |
| Panel | Display Terminal, Problems, Output, and Debug Console |
| Status Bar | Show information about the current file and editor state |
| Menu Bar | Access commands and application settings |
| Command Center | Search for commands and navigate the workspace |

# 🗁 Opening a Project

A VS Code workspace represents the folders and files you work with.

Open a project from the terminal:

```bash
cd ~/projects/my-app
code .
```

Or use the graphical interface:

1. Open VS Code.
2. Select **File → Open Folder**.
3. Choose the project directory.
4. Confirm the folder selection.

The Explorer displays the project's directory structure.

Example:

```text
my-app/
├── src/
│   ├── index.js
│   └── app.js
├── public/
│   └── index.html
├── package.json
└── README.md
```

# 🗁 Essential Keyboard Shortcuts

Keyboard shortcuts improve navigation and editing speed.

**General**

| Action | Windows / Linux | macOS |
|---|---|---|
| Command Palette | `Ctrl + Shift + P` | `Cmd + Shift + P` |
| Quick Open | `Ctrl + P` | `Cmd + P` |
| Settings | `Ctrl + ,` | `Cmd + ,` |
| Toggle Terminal | `` Ctrl + ` `` | `` Ctrl + ` `` |
| New File | `Ctrl + N` | `Cmd + N` |
| Open File | `Ctrl + O` | `Cmd + O` |
| Save | `Ctrl + S` | `Cmd + S` |
| Save All | `Ctrl + K`, then `S` | `Cmd + Option + S` |
| Close Editor | `Ctrl + W` | `Cmd + W` |

**Editing**

| Action | Windows / Linux | macOS |
|---|---|---|
| Copy Line Down | `Shift + Alt + Down` | `Shift + Option + Down` |
| Move Line Up | `Alt + Up` | `Option + Up` |
| Move Line Down | `Alt + Down` | `Option + Down` |
| Delete Line | `Ctrl + Shift + K` | `Cmd + Shift + K` |
| Toggle Comment | `Ctrl + /` | `Cmd + /` |
| Format Document | `Shift + Alt + F` | `Shift + Option + F` |
| Rename Symbol | `F2` | `F2` |

**Navigation**

| Action | Windows / Linux | macOS |
|---|---|---|
| Go to Line | `Ctrl + G` | `Ctrl + G` |
| Go to Definition | `F12` | `F12` |
| Peek Definition | `Alt + F12` | `Option + F12` |
| Find | `Ctrl + F` | `Cmd + F` |
| Replace | `Ctrl + H` | `Option + Cmd + F` |
| Find in Files | `Ctrl + Shift + F` | `Cmd + Shift + F` |
| Go to Symbol | `Ctrl + Shift + O` | `Cmd + Shift + O` |

Shortcut assignments can vary by operating system, keyboard layout, and customized keybindings. Use the Keyboard Shortcuts editor to inspect or change them.

# 🗁 Command Palette

The Command Palette provides access to almost every VS Code command.

Open it with:

```text
Ctrl + Shift + P
```

Examples of commands:

```text
Format Document
Change Language Mode
Preferences: Open Settings
Developer: Reload Window
Git: Commit
Terminal: Create New Terminal
Preferences: Configure User Snippets
```

You can search for commands instead of navigating through menus.

# 🗁 Quick Open

Quick Open helps locate files and navigate between recently opened files.

Shortcut:

```text
Ctrl + P
```

Examples:

```text
app.js
src/components/Header.jsx
README.md
```

You can also use special prefixes:

| Prefix | Purpose | Example |
|---|---|---|
| `#` | Search symbols in the workspace | `#initialize` |
| `@` | Search symbols in the current file | `@render` |
| `:` | Navigate to a line number | `:45` |
| `>` | Execute a command | `>Format Document` |
| `?` | Show Quick Open help | `?` |

# 🗁 Integrated Terminal

The integrated terminal allows you to execute commands without leaving VS Code.

Open it using:

```text
Ctrl + `
```

Create a new terminal:

```text
Terminal → New Terminal
```

Example commands:

```bash
pwd
ls -la
git status
npm install
npm run dev
```

You can create multiple terminal instances and switch between them.

Configure the default terminal through:

**Terminal → Select Default Profile**

Available profiles depend on the installed shells, such as:

* Bash
* Zsh
* PowerShell
* Command Prompt
* Git Bash

# 🗁 Settings

VS Code provides graphical settings and a JSON-based configuration system.

Open Settings:

```text
Ctrl + ,
```

Open the JSON settings file through the Command Palette:

```text
Preferences: Open User Settings (JSON)
```

Example configuration:

```json
{
  "editor.fontSize": 14,
  "editor.fontFamily": "Consolas, 'Courier New', monospace",
  "editor.tabSize": 2,
  "editor.insertSpaces": true,
  "editor.wordWrap": "on",
  "editor.minimap.enabled": false,
  "editor.formatOnSave": true,
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  "workbench.startupEditor": "none",
  "explorer.confirmDelete": false
}
```

Important settings:

| Setting | Description |
|---|---|
| `editor.fontSize` | Controls editor font size |
| `editor.fontFamily` | Sets the editor font family |
| `editor.tabSize` | Defines indentation width |
| `editor.insertSpaces` | Uses spaces instead of tab characters |
| `editor.wordWrap` | Controls line wrapping |
| `editor.minimap.enabled` | Enables or disables the minimap |
| `editor.formatOnSave` | Formats files when saving |
| `files.autoSave` | Controls automatic saving |
| `explorer.confirmDelete` | Controls delete confirmation |

# 🗁 User and Workspace Settings

VS Code supports settings at different scopes.

| Scope | Description |
|---|---|
| Default Settings | Built-in editor defaults |
| User Settings | Apply across the user's VS Code environment |
| Workspace Settings | Apply to the current workspace |
| Folder Settings | Apply to a specific folder in a multi-root workspace |

Workspace settings are commonly stored in:

```text
.vscode/settings.json
```

Example:

```json
{
  "editor.tabSize": 4,
  "editor.formatOnSave": true,
  "files.trimTrailingWhitespace": true
}
```

Use workspace settings when a project requires consistent editor behavior across team members.

Avoid committing personal paths, machine-specific settings, or sensitive information into shared workspace configuration.

# 🗁 Extensions

Extensions add functionality to VS Code.

Open the Extensions view:

```text
Ctrl + Shift + X
```

Search for an extension by name or identifier.

Install an extension from the Marketplace or command line:

```bash
code --install-extension publisher.extension
```

List installed extensions:

```bash
code --list-extensions
```

Uninstall an extension:

```bash
code --uninstall-extension publisher.extension
```

Useful extension categories:

| Category | Purpose |
|---|---|
| Language Support | Syntax highlighting, IntelliSense, and language features |
| Formatting | Consistent code formatting |
| Linting | Detect code-quality issues |
| Git | Enhanced version-control workflows |
| Themes | Customize editor appearance |
| Remote Development | Work with remote environments |
| Testing | Run and manage automated tests |

Popular extensions include:

* Prettier - Code formatter
* ESLint
* EditorConfig for VS Code
* GitLens
* Python
* Docker
* YAML

Extension availability and compatibility depend on the VS Code version and development environment.

# 🗁 Code Formatting

Formatting makes source code consistent and readable.

Format the current document:

```text
Shift + Alt + F
```

Format a selected section:

1. Select the required code.
2. Open the Command Palette.
3. Run **Format Selection**.

Enable formatting when saving:

```json
{
  "editor.formatOnSave": true
}
```

For JavaScript and TypeScript projects, Prettier can be configured as the default formatter:

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true
}
```

Project-level formatting rules can be defined in files such as:

```text
.prettierrc
.prettierignore
.editorconfig
```

# 🗁 Search and Replace

Find text in the current file:

```text
Ctrl + F
```

Replace text in the current file:

```text
Ctrl + H
```

Search across the workspace:

```text
Ctrl + Shift + F
```

Replace across the workspace:

```text
Ctrl + Shift + H
```

Search supports:

* Case-sensitive matching.
* Whole-word matching.
* Regular expressions.
* Include and exclude file patterns.

Example include pattern:

```text
src/**/*.js
```

Example exclude pattern:

```text
node_modules/**
```

# 🗁 Multi-Cursor Editing

Multi-cursor editing allows multiple locations to be edited simultaneously.

Useful shortcuts:

| Action | Windows / Linux | macOS |
|---|---|---|
| Add Cursor Above | `Ctrl + Alt + Up` | `Cmd + Option + Up` |
| Add Cursor Below | `Ctrl + Alt + Down` | `Cmd + Option + Down` |
| Add Selection to Next Match | `Ctrl + D` | `Cmd + D` |
| Select All Matching Occurrences | `Ctrl + Shift + L` | `Cmd + Shift + L` |
| Insert Cursor at Click Position | `Alt + Click` | `Option + Click` |

Example:

```javascript
const firstName = "John";
const lastName = "Smith";
const city = "London";
```

You can select multiple occurrences of a variable or repeated text and modify them together.

# 🗁 Code Navigation

VS Code provides navigation features that help developers understand large codebases.

| Feature | Shortcut |
|---|---|
| Go to Definition | `F12` |
| Peek Definition | `Alt + F12` |
| Go to References | `Shift + F12` |
| Rename Symbol | `F2` |
| Go to Symbol in File | `Ctrl + Shift + O` |
| Go to Symbol in Workspace | `Ctrl + T` |
| Navigate Back | `Alt + Left` |
| Navigate Forward | `Alt + Right` |

These features depend on the language support extension or language server providing the required information.

# 🗁 Git Integration

VS Code includes built-in Git support.

Open the Source Control view:

```text
Ctrl + Shift + G
```

Check repository status:

```bash
git status
```

Common operations from the Source Control interface:

1. View modified files.
2. Inspect file differences.
3. Stage changes.
4. Enter a commit message.
5. Commit changes.
6. Push or synchronize with the remote repository.

Example terminal workflow:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/username/project.git
git push -u origin main
```

VS Code detects Git repositories in opened folders and provides graphical source-control operations.

# 🗁 Debugging

VS Code includes an integrated debugging environment.

Open the Run and Debug view:

```text
Ctrl + Shift + D
```

Common debugging features:

* Breakpoints
* Step Over
* Step Into
* Step Out
* Continue
* Variable inspection
* Watch expressions
* Call Stack
* Debug Console

A typical debugging workflow:

```mermaid
flowchart TD
    A["Open Source File"] --> B["Set Breakpoint"]
    B --> C["Configure Debugger"]
    C --> D["Start Debugging"]
    D --> E["Execution Pauses"]
    E --> F["Inspect Variables"]
    F --> G{"Continue or Step?"}
    G -->|Step| H["Execute Next Statement"]
    H --> F
    G -->|Continue| I["Resume Execution"]
    I --> J["Debugging Complete"]
```

Debugging configuration is commonly stored in:

```text
.vscode/launch.json
```

Example configuration:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Launch Current File",
      "program": "${file}",
      "console": "integratedTerminal"
    }
  ]
}
```

The debugger type and supported configuration properties depend on the installed language debugger extension.

# 🗁 Code Snippets

Code snippets are reusable templates that insert frequently used code patterns into the editor.

They help developers avoid repeatedly writing common structures such as:

* Variables and functions.
* Loops and conditions.
* Error-handling blocks.
* API requests.
* React components.
* TypeScript interfaces.
* Markdown headings and code blocks.

VS Code supports built-in language snippets, extension-provided snippets, and custom user-defined snippets.

# 🗁 Opening User Snippet Configuration

Open the Command Palette:

```text
Ctrl + Shift + P
```

Search for:

```text
Preferences: Configure User Snippets
```

Choose one of the available options:

| Option | Purpose |
|---|---|
| Language-specific snippet | Snippets available for a particular language |
| Global snippet file | Snippets available across supported languages |
| Project snippet file | Project-specific snippets shared through the workspace |

Common snippet configuration files:

```text
markdown.json
javascript.json
javascriptreact.json
typescript.json
typescriptreact.json
```

For example, selecting `markdown.json` creates or opens Markdown snippets.

The user snippet files are stored in the VS Code user configuration directory. Their exact location depends on the operating system and VS Code installation.

# 🗁 Understanding Snippet Structure

A VS Code snippet generally contains four important properties.

```json
{
  "Snippet Name": {
    "prefix": "shortcut",
    "body": [
      "Generated code goes here"
    ],
    "description": "Description of the snippet"
  }
}
```

| Property | Description |
|---|---|
| `Snippet Name` | Identifies the snippet in its configuration file |
| `prefix` | Text typed in the editor to trigger the snippet |
| `body` | Code or text inserted into the editor |
| `description` | Explains the purpose of the snippet |

**Tab Stops**

Tab stops determine where the cursor moves after a snippet is inserted.

| Syntax | Purpose |
|---|---|
| `$1` | First cursor position |
| `$2` | Second cursor position |
| `$3` | Third cursor position |
| `$0` | Final cursor position |
| `${1:default}` | First position with default text |
| `${2:value}` | Second position with default text |

Example:

```json
{
  "Arrow Function": {
    "prefix": "af",
    "body": [
      "const ${1:functionName} = (${2:parameters}) => {",
      "  $0",
      "};"
    ],
    "description": "Create an arrow function"
  }
}
```

After inserting the snippet, use Tab to move through the function name, parameters, and function body.

**Variables**

Snippet variables insert contextual information.

| Variable | Purpose |
|---|---|
| `$TM_SELECTED_TEXT` | Selected text in the editor |
| `$TM_CURRENT_LINE` | Current line content |
| `$TM_FILENAME` | Current file name |
| `$TM_FILENAME_BASE` | File name without extension |
| `$TM_DIRECTORY` | Current file directory |
| `$CURRENT_YEAR` | Current year |
| `$CURRENT_MONTH` | Current month |
| `$CURRENT_DATE` | Current day of the month |
| `$CURRENT_HOUR` | Current hour |
| `$CURRENT_MINUTE` | Current minute |

Example using selected text:

```json
{
  "Print Selected Text": {
    "prefix": "log",
    "body": [
      "console.log($TM_SELECTED_TEXT);",
      "$0"
    ],
    "description": "Print selected text to console"
  }
}
```

# 🗁 Markdown User Snippets

Markdown snippets make documentation writing faster and more consistent.

Open the Markdown snippet file:

1. Open VS Code.
2. Press `Ctrl + Shift + P`.
3. Type `Configure User Snippets`.
4. Select `markdown.json`.

Add the following configuration:

```json
{
  "Heading 1": {
    "prefix": "h",
    "body": [
      "# 🗁 ${1:Heading}",
      "$0"
    ],
    "description": "Insert a main heading"
  },

  "Heading 2": {
    "prefix": "hh",
    "body": [
      "## 🗁 ${1:Heading}",
      "$0"
    ],
    "description": "Insert a second-level heading"
  },

  "Heading 3": {
    "prefix": "hhh",
    "body": [
      "# 🗁 ${1:Heading}",
      "$0"
    ],
    "description": "Insert a third-level heading"
  },

  "Heading 4": {
    "prefix": "hhhh",
    "body": [
      "#### ${1:Heading}",
      "$0"
    ],
    "description": "Insert a fourth-level heading"
  },

  "Conclusion": {
    "prefix": "conclusion",
    "body": [
      "## ☰ ${1:Conclusion}",
      "",
      "$0"
    ],
    "description": "Insert a conclusion section"
  },

  "Bold Title": {
    "prefix": "b",
    "body": [
      "**❏❏❏ ${1:Title}**",
      "$0"
    ],
    "description": "Insert a bold title"
  },

  "Example": {
    "prefix": "e",
    "body": [
      "🕮 Example: ${1:Description}",
      "$0"
    ],
    "description": "Insert an example label"
  },

  "Syntax Plaintext Block": {
    "prefix": "s",
    "body": [
      "Syntax:",
      "",
      "```plaintext",
      "${1:Syntax}",
      "```",
      "$0"
    ],
    "description": "Insert a syntax block"
  },

  "Plaintext Block": {
    "prefix": "pt",
    "body": [
      "```plaintext",
      "${1:Content}",
      "```",
      "$0"
    ],
    "description": "Insert a plaintext code block"
  },

  "Markdown Block": {
    "prefix": "ma",
    "body": [
      "```markdown",
      "${1:Content}",
      "```",
      "$0"
    ],
    "description": "Insert a Markdown code block"
  },

  "HTML Block": {
    "prefix": "ht",
    "body": [
      "```html",
      "${1:HTML}",
      "```",
      "$0"
    ],
    "description": "Insert an HTML code block"
  },

  "CSS Block": {
    "prefix": "cs",
    "body": [
      "```css",
      "${1:CSS}",
      "```",
      "$0"
    ],
    "description": "Insert a CSS code block"
  },

  "JavaScript Block": {
    "prefix": "js",
    "body": [
      "```javascript",
      "${1:JavaScript}",
      "```",
      "$0"
    ],
    "description": "Insert a JavaScript code block"
  },

  "TypeScript Block": {
    "prefix": "ts",
    "body": [
      "```typescript",
      "${1:TypeScript}",
      "```",
      "$0"
    ],
    "description": "Insert a TypeScript code block"
  },

  "Bash Block": {
    "prefix": "li",
    "body": [
      "```bash",
      "${1:Command}",
      "```",
      "$0"
    ],
    "description": "Insert a Bash code block"
  },

  "PowerShell Block": {
    "prefix": "ps",
    "body": [
      "```powershell",
      "${1:Command}",
      "```",
      "$0"
    ],
    "description": "Insert a PowerShell code block"
  },

  "Mermaid Diagram": {
    "prefix": "mer",
    "body": [
      "```mermaid",
      "${1:flowchart TD}",
      "    A[Start] --> B[End]",
      "```",
      "$0"
    ],
    "description": "Insert a Mermaid diagram"
  },

  "NOTE Callout": {
    "prefix": "n",
    "body": [
      "> [!NOTE]",
      "> ${1:Note content}",
      "$0"
    ],
    "description": "Insert a note callout"
  },

  "TIP Callout": {
    "prefix": "t",
    "body": [
      "> [!TIP]",
      "> ${1:Tip content}",
      "$0"
    ],
    "description": "Insert a tip callout"
  },

  "IMPORTANT Callout": {
    "prefix": "i",
    "body": [
      "> [!IMPORTANT]",
      "> ${1:Important content}",
      "$0"
    ],
    "description": "Insert an important callout"
  },

  "WARNING Callout": {
    "prefix": "w",
    "body": [
      "> [!WARNING]",
      "> ${1:Warning content}",
      "$0"
    ],
    "description": "Insert a warning callout"
  },

  "CAUTION Callout": {
    "prefix": "ca",
    "body": [
      "> [!CAUTION]",
      "> ${1:Caution content}",
      "$0"
    ],
    "description": "Insert a caution callout"
  }
}
```

**Usage examples**

| Prefix | Generated content |
|---|---|
| `h` | Main heading |
| `hhh` | Third-level heading |
| `b` | Bold title |
| `js` | JavaScript code block |
| `ts` | TypeScript code block |
| `mer` | Mermaid diagram |
| `n` | Note callout |
| `t` | Tip callout |
| `w` | Warning callout |

The heading levels and callout syntax can be customized to match the documentation conventions of your project.

# 🗁 JavaScript User Snippets

Open the JavaScript snippet file:

1. Press `Ctrl + Shift + P`.
2. Select `Configure User Snippets`.
3. Choose `javascript.json`.

Add the following snippets:

```json
{
  "Console Log": {
    "prefix": "log",
    "body": [
      "console.log('${1:label}:', ${2:value});",
      "$0"
    ],
    "description": "Log a variable with a label"
  },

  "Arrow Function": {
    "prefix": "af",
    "body": [
      "const ${1:functionName} = (${2:parameters}) => {",
      "  ${3:// logic here}",
      "  $0",
      "};"
    ],
    "description": "Create an arrow function"
  },

  "Async Function": {
    "prefix": "asyncf",
    "body": [
      "const ${1:functionName} = async (${2:parameters}) => {",
      "  try {",
      "    ${3:// asynchronous operation}",
      "  } catch (error) {",
      "    console.error(error);",
      "  }",
      "};",
      "$0"
    ],
    "description": "Create an async function with error handling"
  },

  "Fetch API": {
    "prefix": "fetch",
    "body": [
      "const fetchData = async () => {",
      "  try {",
      "    const response = await fetch('${1:API_URL}');",
      "    if (!response.ok) {",
      "      throw new Error(`HTTP error: ${response.status}`);",
      "    }",
      "    const data = await response.json();",
      "    console.log(data);",
      "    return data;",
      "  } catch (error) {",
      "    console.error('Request failed:', error);",
      "    throw error;",
      "  }",
      "};",
      "$0"
    ],
    "description": "Fetch JSON data from an API"
  },

  "If Condition": {
    "prefix": "if",
    "body": [
      "if (${1:condition}) {",
      "  $0",
      "}"
    ],
    "description": "Insert an if statement"
  },

  "If Else": {
    "prefix": "ife",
    "body": [
      "if (${1:condition}) {",
      "  ${2:// true case}",
      "} else {",
      "  ${3:// false case}",
      "}",
      "$0"
    ],
    "description": "Insert an if-else statement"
  },

  "For Loop": {
    "prefix": "for",
    "body": [
      "for (let ${1:i} = 0; ${1:i} < ${2:length}; ${1:i}++) {",
      "  $0",
      "}"
    ],
    "description": "Insert a classic for loop"
  },

  "ForEach Loop": {
    "prefix": "foreach",
    "body": [
      "${1:array}.forEach((${2:item}) => {",
      "  $0",
      "});"
    ],
    "description": "Iterate over an array with forEach"
  },

  "Map Function": {
    "prefix": "map",
    "body": [
      "const ${1:result} = ${2:array}.map((${3:item}) => {",
      "  return ${4:item};",
      "});",
      "$0"
    ],
    "description": "Transform an array using map"
  },

  "Object Destructuring": {
    "prefix": "dob",
    "body": [
      "const { ${1:property} } = ${2:object};",
      "$0"
    ],
    "description": "Extract properties using destructuring"
  },

  "Set Timeout": {
    "prefix": "timeout",
    "body": [
      "setTimeout(() => {",
      "  $1",
      "}, ${2:1000});",
      "$0"
    ],
    "description": "Execute code after a delay"
  },

  "Try Catch": {
    "prefix": "try",
    "body": [
      "try {",
      "  $1",
      "} catch (error) {",
      "  console.error(error);",
      "}",
      "$0"
    ],
    "description": "Insert a try-catch block"
  }
}
```

**Usage examples**

| Prefix | Purpose |
|---|---|
| `log` | Console logging |
| `af` | Arrow function |
| `asyncf` | Async function with error handling |
| `fetch` | Fetch API request |
| `if` | If condition |
| `ife` | If-else condition |
| `for` | Classic for loop |
| `foreach` | Array iteration |
| `map` | Array transformation |
| `dob` | Object destructuring |
| `timeout` | setTimeout |
| `try` | Try-catch block |

# 🗁 TypeScript User Snippets

Open the TypeScript snippet file:

1. Press `Ctrl + Shift + P`.
2. Select `Configure User Snippets`.
3. Choose `typescript.json`.

Add the following snippets:

```json
{
  "Interface": {
    "prefix": "int",
    "body": [
      "interface ${1:InterfaceName} {",
      "  ${2:property}: ${3:string};",
      "}"
    ],
    "description": "Create a TypeScript interface"
  },

  "Type Alias": {
    "prefix": "type",
    "body": [
      "type ${1:TypeName} = {",
      "  ${2:property}: ${3:string};",
      "};"
    ],
    "description": "Create a reusable type alias"
  },

  "Typed Function": {
    "prefix": "tf",
    "body": [
      "const ${1:functionName} = (${2:value}: ${3:string}): ${4:void} => {",
      "  $0",
      "};"
    ],
    "description": "Create a typed function"
  },

  "Async Function TS": {
    "prefix": "asyncf",
    "body": [
      "const ${1:functionName} = async (${2:value}: ${3:string}): Promise<${4:void}> => {",
      "  try {",
      "    $5",
      "  } catch (error) {",
      "    console.error(error);",
      "  }",
      "};",
      "$0"
    ],
    "description": "Create an asynchronous typed function"
  },

  "Typed Variable": {
    "prefix": "tv",
    "body": [
      "const ${1:variableName}: ${2:string} = ${3:value};",
      "$0"
    ],
    "description": "Create a typed variable"
  },

  "Generic Function": {
    "prefix": "gen",
    "body": [
      "function ${1:functionName}<T>(${2:value}: T): T {",
      "  return ${2:value};",
      "}",
      "$0"
    ],
    "description": "Create a generic function"
  },

  "Typed Array": {
    "prefix": "arr",
    "body": [
      "const ${1:items}: ${2:string}[] = [${3}];",
      "$0"
    ],
    "description": "Create a typed array"
  },

  "Readonly Object": {
    "prefix": "ro",
    "body": [
      "const ${1:config}: Readonly<${2:Config}> = {",
      "  ${3:property}: ${4:value}",
      "};",
      "$0"
    ],
    "description": "Create an object with readonly properties"
  },

  "Partial Type": {
    "prefix": "partial",
    "body": [
      "type ${1:UpdateType} = Partial<${2:OriginalType}>;",
      "$0"
    ],
    "description": "Make all properties optional"
  },

  "Pick Type": {
    "prefix": "pick",
    "body": [
      "type ${1:SelectedType} = Pick<${2:OriginalType}, '${3:property}'>;",
      "$0"
    ],
    "description": "Select specific properties from a type"
  },

  "Omit Type": {
    "prefix": "omit",
    "body": [
      "type ${1:FilteredType} = Omit<${2:OriginalType}, '${3:property}'>;",
      "$0"
    ],
    "description": "Remove selected properties from a type"
  },

  "Enum": {
    "prefix": "enum",
    "body": [
      "enum ${1:Status} {",
      "  ${2:Active},",
      "  ${3:Inactive}",
      "}",
      "$0"
    ],
    "description": "Create a TypeScript enum"
  },

  "Class": {
    "prefix": "class",
    "body": [
      "class ${1:ClassName} {",
      "  constructor(${2:property}: ${3:string}) {",
      "    $0",
      "  }",
      "}"
    ],
    "description": "Create a TypeScript class"
  },

  "Try Catch TS": {
    "prefix": "try",
    "body": [
      "try {",
      "  $1",
      "} catch (error: unknown) {",
      "  console.error(error);",
      "}",
      "$0"
    ],
    "description": "Insert a TypeScript try-catch block"
  }
}
```

**Usage examples**

| Prefix | Purpose |
|---|---|
| `int` | Interface |
| `type` | Type alias |
| `tf` | Typed function |
| `asyncf` | Async typed function |
| `tv` | Typed variable |
| `gen` | Generic function |
| `arr` | Typed array |
| `ro` | Readonly object |
| `partial` | Partial utility type |
| `pick` | Pick utility type |
| `omit` | Omit utility type |
| `enum` | Enum |
| `class` | Class |
| `try` | Try-catch block |

# 🗁 React with JavaScript User Snippets

React JavaScript snippets are configured in:

```text
javascriptreact.json
```

Open the Command Palette and select `Configure User Snippets`, then choose `javascriptreact.json`.

Add the following snippets:

```json
{
  "React Functional Component": {
    "prefix": "rfc",
    "body": [
      "const ${1:ComponentName} = () => (",
      "  <div>",
      "    ${2:Content}",
      "  </div>",
      ");",
      "",
      "export default ${1:ComponentName};",
      "$0"
    ],
    "description": "Create a React functional component"
  },

  "React Arrow Component": {
    "prefix": "rac",
    "body": [
      "const ${1:ComponentName} = (${2:props}) => {",
      "  return (",
      "    <div>${3:Content}</div>",
      "  );",
      "};",
      "",
      "export default ${1:ComponentName};",
      "$0"
    ],
    "description": "Create a React arrow component"
  },

  "useState Hook": {
    "prefix": "us",
    "body": [
      "const [${1:state}, set${2:State}] = useState(${3:initialValue});",
      "$0"
    ],
    "description": "Insert the React useState hook"
  },

  "useEffect Hook": {
    "prefix": "ue",
    "body": [
      "useEffect(() => {",
      "  ${1:// side effect}",
      "",
      "  return () => {",
      "    ${2:// cleanup}",
      "  };",
      "}, [${3:dependencies}]);",
      "$0"
    ],
    "description": "Insert the React useEffect hook"
  },

  "useRef Hook": {
    "prefix": "ur",
    "body": [
      "const ${1:refName} = useRef(${2:initialValue});",
      "$0"
    ],
    "description": "Insert the React useRef hook"
  },

  "useContext Hook": {
    "prefix": "uc",
    "body": [
      "const ${1:contextValue} = useContext(${2:ContextName});",
      "$0"
    ],
    "description": "Insert the React useContext hook"
  },

  "onClick Handler": {
    "prefix": "oc",
    "body": [
      "const handleClick = () => {",
      "  $0",
      "};"
    ],
    "description": "Create an onClick event handler"
  },

  "onChange Handler": {
    "prefix": "och",
    "body": [
      "const handleChange = (event) => {",
      "  const { value } = event.target;",
      "  $0",
      "};"
    ],
    "description": "Create an onChange event handler"
  },

  "JSX Fragment": {
    "prefix": "frag",
    "body": [
      "<>",
      "  $1",
      "</>",
      "$0"
    ],
    "description": "Insert a JSX fragment"
  },

  "Conditional Rendering": {
    "prefix": "cond",
    "body": [
      "{${1:condition} ? (",
      "  ${2:<div>True</div>}",
      ") : (",
      "  ${3:<div>False</div>}",
      ")}",
      "$0"
    ],
    "description": "Insert conditional JSX rendering"
  },

  "Map JSX": {
    "prefix": "mapjsx",
    "body": [
      "{${1:items}.map((${2:item}) => (",
      "  <div key={${3:item.id}}>",
      "    ${4:item.name}",
      "  </div>",
      "))}",
      "$0"
    ],
    "description": "Render an array of items in JSX"
  }
}
```

**Usage examples**

| Prefix | Purpose |
|---|---|
| `rfc` | React functional component |
| `rac` | React arrow component |
| `us` | useState hook |
| `ue` | useEffect hook |
| `ur` | useRef hook |
| `uc` | useContext hook |
| `oc` | Click handler |
| `och` | Change handler |
| `frag` | JSX fragment |
| `cond` | Conditional rendering |
| `mapjsx` | Render an array in JSX |

# 🗁 React with TypeScript User Snippets

React TypeScript snippets are configured in:

```text
typescriptreact.json
```

Open the Command Palette and select `Configure User Snippets`, then choose `typescriptreact.json`.

Add the following snippets:

```json
{
  "React Functional Component TS": {
    "prefix": "rfc",
    "body": [
      "interface ${1:ComponentName}Props {",
      "  ${2:title}: ${3:string};",
      "}",
      "",
      "const ${1:ComponentName} = ({ ${2:title} }: ${1:ComponentName}Props) => {",
      "  return (",
      "    <div>${2:title}</div>",
      "  );",
      "};",
      "",
      "export default ${1:ComponentName};",
      "$0"
    ],
    "description": "Create a typed React functional component"
  },

  "Arrow Component TS": {
    "prefix": "rac",
    "body": [
      "interface ${1:ComponentName}Props {",
      "  ${2:title}: ${3:string};",
      "}",
      "",
      "const ${1:ComponentName} = ({ ${2:title} }: ${1:ComponentName}Props) => {",
      "  return (",
      "    <div>${2:title}</div>",
      "  );",
      "};",
      "",
      "export default ${1:ComponentName};",
      "$0"
    ],
    "description": "Create a typed React arrow component"
  },

  "useState TS": {
    "prefix": "us",
    "body": [
      "const [${1:state}, set${2:State}] = React.useState<${3:string}>(${4:initialValue});",
      "$0"
    ],
    "description": "Insert a typed useState hook"
  },

  "useEffect TS": {
    "prefix": "ue",
    "body": [
      "React.useEffect(() => {",
      "  ${1:// side effect}",
      "",
      "  return () => {",
      "    ${2:// cleanup}",
      "  };",
      "}, [${3:dependencies}]);",
      "$0"
    ],
    "description": "Insert a typed useEffect hook"
  },

  "useRef TS": {
    "prefix": "ur",
    "body": [
      "const ${1:refName} = React.useRef<${2:HTMLDivElement | null}>(${3:null});",
      "$0"
    ],
    "description": "Insert a typed useRef hook"
  },

  "useContext TS": {
    "prefix": "uc",
    "body": [
      "const ${1:contextValue} = React.useContext<${2:ContextType}>(${3:ContextName});",
      "$0"
    ],
    "description": "Insert a typed useContext hook"
  },

  "onClick TS": {
    "prefix": "oc",
    "body": [
      "const handleClick = (event: React.MouseEvent<HTMLButtonElement>) => {",
      "  $0",
      "};"
    ],
    "description": "Create a typed onClick handler"
  },

  "onChange TS": {
    "prefix": "och",
    "body": [
      "const handleChange = (event: React.ChangeEvent<HTMLInputElement>) => {",
      "  const { value } = event.target;",
      "  $0",
      "};"
    ],
    "description": "Create a typed onChange handler"
  },

  "JSX Fragment TS": {
    "prefix": "frag",
    "body": [
      "<>",
      "  $1",
      "</>",
      "$0"
    ],
    "description": "Insert a JSX fragment"
  },

  "Conditional Rendering TS": {
    "prefix": "cond",
    "body": [
      "{${1:condition} ? (",
      "  ${2:<div>True</div>}",
      ") : (",
      "  ${3:<div>False</div>}",
      ")}",
      "$0"
    ],
    "description": "Insert conditional JSX rendering"
  },

  "Map JSX TS": {
    "prefix": "mapjsx",
    "body": [
      "{${1:items}.map((${2:item}: ${3:ItemType}) => (",
      "  <div key={${4:item.id}}>",
      "    ${5:item.name}",
      "  </div>",
      "))}",
      "$0"
    ],
    "description": "Render a typed array in JSX"
  }
}
```

**Usage examples**

| Prefix | Purpose |
|---|---|
| `rfc` | Typed React functional component |
| `rac` | Typed React arrow component |
| `us` | Typed useState hook |
| `ue` | Typed useEffect hook |
| `ur` | Typed useRef hook |
| `uc` | Typed useContext hook |
| `oc` | Typed click handler |
| `och` | Typed change handler |
| `frag` | JSX fragment |
| `cond` | Conditional rendering |
| `mapjsx` | Typed array rendering |

# 🗁 Snippet Best Practices

* Use short, memorable prefixes.
* Give every snippet a descriptive name.
* Use tab stops to make generated code easy to customize.
* Use meaningful default values in placeholders.
* Keep snippets organized by programming language.
* Avoid creating multiple snippets with confusingly similar prefixes.
* Use global snippets for reusable cross-language templates.
* Use language-specific snippets for language-dependent syntax.
* Use project-specific snippets when a team shares common conventions.
* Test snippets after editing their configuration files.
* Keep snippet configuration files backed up or version-controlled when appropriate.

**Important:** Snippet configuration files use JSON with comments (JSONC). Comments are supported in VS Code snippet files, but strict JSON parsers may reject them.

# 🗁 Workspace Files

Workspace configuration can be saved in a `.code-workspace` file.

Example:

```json
{
  "folders": [
    {
      "path": "."
    },
    {
      "path": "../shared-library"
    }
  ],
  "settings": {
    "editor.tabSize": 2,
    "editor.formatOnSave": true
  }
}
```

Open a workspace file:

```bash
code my-project.code-workspace
```

Multi-root workspaces allow multiple project folders to be managed in one VS Code window.

# 🗁 Profiles

Profiles allow you to maintain different editor configurations for different development environments.

For example:

* Web Development
* Python Development
* DevOps
* Documentation
* Minimal Editor

Open the Profiles menu from the Manage gear menu or Command Palette.

Profiles can contain their own:

* Settings
* Keyboard shortcuts
* Extensions
* User snippets
* UI customizations

This helps keep unrelated development environments separate.

# 🗁 Settings Sync

Settings Sync synchronizes supported VS Code configuration across devices using a connected account.

Depending on synchronization options, it can include:

* Settings
* Keyboard shortcuts
* Extensions
* User snippets
* User interface state
* Profiles

Enable synchronization from the Accounts menu or Command Palette:

```text
Settings Sync: Turn On
```

You can select which configuration categories should be synchronized.

# 🗁 Useful Command-Line Options

The `code` command provides useful options for managing editor sessions.

| Command | Description |
|---|---|
| `code .` | Open the current directory |
| `code file.js` | Open a specific file |
| `code -n` | Open a new window |
| `code -r` | Reuse an existing window |
| `code -g file.js:10` | Open a file at line 10 |
| `code --wait file.js` | Wait until the opened file is closed |
| `code --diff file1.js file2.js` | Compare two files |
| `code --disable-extensions` | Start without extensions |
| `code --list-extensions` | List installed extensions |

Compare two files:

```bash
code --diff original.js updated.js
```

Start VS Code without extensions:

```bash
code --disable-extensions
```

This is useful when troubleshooting extension-related problems.

# 🗁 Troubleshooting

**`code: command not found`**

The VS Code command-line launcher may not be available in the system PATH.

* Verify that VS Code is installed.
* Reopen the terminal after installation.
* Check the installation directory and PATH configuration.
* On macOS, use the Command Palette command **Shell Command: Install 'code' command in PATH**.

**VS Code is running slowly**

Possible causes include:

* Too many active extensions.
* Large workspace directories.
* Expensive file watchers.
* High memory usage.
* Resource-intensive language servers.

Useful diagnostic commands:

```text
Developer: Show Running Extensions
Developer: Open Process Explorer
Developer: Startup Performance
```

Exclude unnecessary directories from file watching and search:

```json
{
  "files.watcherExclude": {
    "**/node_modules/**": true,
    "**/.git/objects/**": true,
    "**/dist/**": true
  },
  "search.exclude": {
    "**/node_modules": true,
    "**/dist": true
  }
}
```

**Extension conflicts**

1. Disable recently installed extensions.
2. Reload the VS Code window.
3. Enable extensions one at a time.
4. Check the Output panel for extension errors.

**Formatting does not work**

* Confirm that a formatter extension is installed.
* Select the correct default formatter.
* Check project-level formatter configuration.
* Inspect the Output panel for formatter errors.

**Git repository is not detected**

Check Git installation:

```bash
git --version
```

Check repository status:

```bash
git status
```

Ensure the project directory contains a valid `.git` directory and that Git is accessible through the system PATH.

**Snippets are not appearing**

* Verify that the snippet file matches the correct language.
* Check that the snippet configuration uses valid JSONC syntax.
* Confirm that the `prefix` is spelled correctly.
* Check the current file's language mode.
* Reload the VS Code window after configuration changes.
* Check whether the snippet is restricted by its scope or available language.

**Snippet placeholders are not working correctly**

* Check the tab-stop numbering.
* Use `$0` for the final cursor position.
* Escape special characters when necessary.
* Check whether repeated tab-stop numbers are intended to mirror the same placeholder.

# 🗁 Productivity Best Practices

* Learn the Command Palette and Quick Open shortcuts.
* Use keyboard navigation instead of repeatedly switching to the mouse.
* Configure formatting and linting consistently.
* Use workspace settings for project-specific conventions.
* Install only extensions that provide useful functionality.
* Keep extensions updated.
* Use profiles to separate development environments.
* Use Git integration to review changes before committing.
* Configure debugging instead of relying exclusively on console output.
* Create snippets for repetitive code and documentation.
* Exclude generated directories from unnecessary searches.
* Avoid storing credentials or secrets in workspace settings.
* Keep project-specific configuration under version control when appropriate.
* Share useful snippet configurations with your development team.

# 🗁 Quick Reference

| Task | Shortcut / Command |
|---|---|
| Open Command Palette | `Ctrl + Shift + P` |
| Open Quick Open | `Ctrl + P` |
| Open Settings | `Ctrl + ,` |
| Open Extensions | `Ctrl + Shift + X` |
| Open Explorer | `Ctrl + Shift + E` |
| Open Search | `Ctrl + Shift + F` |
| Open Source Control | `Ctrl + Shift + G` |
| Open Run and Debug | `Ctrl + Shift + D` |
| Toggle Terminal | `` Ctrl + ` `` |
| Format Document | `Shift + Alt + F` |
| Rename Symbol | `F2` |
| Go to Definition | `F12` |
| Configure User Snippets | `Preferences: Configure User Snippets` |
| Install Extension | `code --install-extension publisher.extension` |
| List Extensions | `code --list-extensions` |
| Open Current Directory | `code .` |

# 🗁 Official Documentation

* [Visual Studio Code Documentation](https://code.visualstudio.com/docs)
* [Getting Started](https://code.visualstudio.com/docs/getstarted/getting-started)
* [User and Workspace Settings](https://code.visualstudio.com/docs/configure/settings)
* [Keyboard Shortcuts](https://code.visualstudio.com/docs/configure/keybindings)
* [Extensions](https://code.visualstudio.com/docs/configure/extensions)
* [Integrated Terminal](https://code.visualstudio.com/docs/terminal/basics)
* [Source Control](https://code.visualstudio.com/docs/sourcecontrol/overview)
* [Debugging](https://code.visualstudio.com/docs/debugtest/debugging)
* [User-defined Snippets](https://code.visualstudio.com/docs/editing/userdefinedsnippets)
* [Profiles](https://code.visualstudio.com/docs/configure/profiles)
* [Settings Sync](https://code.visualstudio.com/docs/configure/settings-sync)
