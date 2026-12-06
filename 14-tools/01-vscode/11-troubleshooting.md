# VS Code Troubleshooting

Troubleshooting is the systematic process of identifying, diagnosing, and resolving problems that affect Visual Studio Code.

VS Code issues can originate from several areas:

* Application installation.
* User and workspace settings.
* Extensions.
* Language servers.
* Integrated terminals.
* Debugging configurations.
* Source control integration.
* Remote development.
* System resources.
* Operating system compatibility.

A structured troubleshooting process helps identify the root cause instead of relying on random configuration changes.

### 🖆 Learning Objectives

By the end of this document, you will understand how to:

* Diagnose common VS Code problems.
* Inspect application logs.
* Troubleshoot extension conflicts.
* Resolve performance problems.
* Fix terminal and shell issues.
* Diagnose language server problems.
* Troubleshoot debugging configurations.
* Resolve Git integration issues.
* Diagnose remote development failures.
* Reset problematic settings.
* Apply systematic debugging techniques.

# 🗁 Troubleshooting Methodology

A reliable troubleshooting process begins by reproducing the problem and collecting evidence.

### 🖆 General Troubleshooting Workflow

```mermaid
flowchart TD
    A[Problem Detected] --> B[Reproduce the Problem]
    B --> C[Collect Error Information]
    C --> D[Identify the Affected Component]
    D --> E[Check Logs and Configuration]
    E --> F[Apply a Controlled Fix]
    F --> G[Test the Result]
    G --> H{Problem Resolved?}
    H -->|Yes| I[Document the Resolution]
    H -->|No| J[Investigate the Next Possible Cause]
    J --> D
```

### 🖆 Recommended Diagnostic Sequence

Follow this order:

1. Identify the exact error or unexpected behavior.
2. Determine when the problem started.
3. Check whether the problem affects one project or all projects.
4. Check whether the problem affects one extension or multiple extensions.
5. Inspect relevant logs.
6. Reproduce the issue with a minimal configuration.
7. Apply one change at a time.
8. Verify the result.
9. Document the root cause and resolution.

### 🖆 Isolate the Problem

Determine the scope before changing anything.

| Scope | Possible Cause |
|---|---|
| One file | File-specific configuration or syntax |
| One project | Workspace settings or project dependencies |
| All projects | User settings or application installation |
| One extension | Extension configuration or compatibility |
| All extensions | Extension host or application issue |
| One operating system | OS-specific environment or permissions |
| Remote environment only | Network, SSH, container, or remote server |

# 🗁 VS Code Diagnostic Tools

VS Code provides several built-in diagnostic features.

### 🖆 Command Palette

The Command Palette provides access to commands for inspecting and recovering the editor.

Open it with:

```text
Ctrl + Shift + P
```

Useful commands include:

| Command | Purpose |
|---|---|
| `Developer: Show Logs...` | Open available application logs |
| `Developer: Toggle Developer Tools` | Open the Chromium developer tools |
| `Developer: Reload Window` | Reload the current VS Code window |
| `Developer: Restart Extension Host` | Restart the extension host |
| `Developer: Show Running Extensions` | Inspect active extensions |
| `Help: Start Extension Bisect` | Identify problematic extensions |
| `Preferences: Open User Settings (JSON)` | Inspect user settings |
| `Preferences: Open Workspace Settings (JSON)` | Inspect workspace settings |

### 🖆 Output Panel

The Output panel displays diagnostic messages from extensions and internal services.

Open it through:

```text
View > Output
```

Select a relevant output channel.

Common channels include:

* Log (Window).
* Log (Extension Host).
* Log (Main).
* Git.
* ESLint.
* TypeScript.
* Remote - SSH.
* Dev Containers.
* Language-specific extension channels.

The available channels depend on the installed extensions and active environment.

### 🖆 Problems Panel

The Problems panel displays diagnostics reported by language services, linters, and other extensions.

Open it with:

```text
Ctrl + Shift + M
```

It can display:

* Errors.
* Warnings.
* Informational messages.
* Diagnostic locations.
* Source providers.

### 🖆 Developer Tools

Open Developer Tools using:

```text
Developer: Toggle Developer Tools
```

The developer tools provide access to:

* Console errors.
* Network activity.
* Application diagnostics.
* Renderer-related errors.

These tools are useful when the editor interface behaves unexpectedly.

# 🗁 Extension Troubleshooting

Extensions are a frequent source of VS Code problems.

A problematic extension may cause:

* Slow startup.
* High CPU usage.
* Memory consumption.
* Editor freezes.
* Incorrect diagnostics.
* Conflicting formatting.
* Unexpected keyboard behavior.
* Extension host crashes.

### 🖆 Start VS Code Without Extensions

Start VS Code with extensions disabled:

```bash
code --disable-extensions
```

If the problem disappears, an installed extension may be responsible.

This command does not permanently uninstall extensions.

### 🖆 Inspect Running Extensions

Open the Command Palette and execute:

```text
Developer: Show Running Extensions
```

Inspect:

* Activation time.
* Extension execution time.
* Runtime behavior.
* Extension host information.

### 🖆 Extension Bisect

Extension Bisect is a built-in diagnostic process that helps identify problematic extensions.

Run:

```text
Help: Start Extension Bisect
```

VS Code disables groups of extensions and asks whether the problem still occurs.

The process narrows down the extension responsible for the issue.

```mermaid
flowchart TD
    A[Start Extension Bisect] --> B[Disable a Group of Extensions]
    B --> C[Test the Problem]
    C --> D{Problem Still Exists?}
    D -->|Yes| E[Investigate the Active Group]
    D -->|No| F[Investigate the Disabled Group]
    E --> G[Divide Remaining Candidates]
    F --> G
    G --> H{One Extension Identified?}
    H -->|No| B
    H -->|Yes| I[Inspect or Remove the Extension]
```

### 🖆 Disable an Extension

Open Extensions:

```text
Ctrl + Shift + X
```

Select an extension and choose:

* Disable.
* Disable (Workspace).
* Uninstall.

Use workspace-specific disabling when an extension should remain available for other projects.

### 🖆 Extension Installation Problems

Possible causes:

* Network restrictions.
* Proxy configuration.
* Marketplace connectivity problems.
* Unsupported VS Code version.
* Incompatible operating system.
* Insufficient filesystem permissions.
* Corrupted extension files.

Inspect installed extensions:

```bash
code --list-extensions
```

List extensions with versions:

```bash
code --list-extensions --show-versions
```

Install an extension:

```bash
code --install-extension dbaeumer.vscode-eslint
```

Uninstall an extension:

```bash
code --uninstall-extension dbaeumer.vscode-eslint
```

# 🗁 Performance Troubleshooting

Performance problems can affect editor startup, file navigation, searching, formatting, and language intelligence.

### 🖆 Common Performance Symptoms

| Symptom | Possible Cause |
|---|---|
| Slow startup | Extension activation or workspace scanning |
| High CPU usage | Language server, extension, or file watcher |
| High memory usage | Large workspace or extension leak |
| Slow file search | Large generated directories |
| Editor freezing | Heavy extension or resource exhaustion |
| Delayed autocomplete | Language server or indexing |
| Slow Git operations | Large repository or expensive status checks |

### 🖆 Startup Performance

Start VS Code with startup profiling:

```bash
code --prof-startup
```

The command starts VS Code with startup profiling enabled.

Review the generated profiling information to identify expensive startup operations.

### 🖆 Process Explorer

Open the VS Code Process Explorer using:

```text
Developer: Open Process Explorer
```

Inspect resource consumption by individual VS Code processes.

Typical processes include:

* Main process.
* Window processes.
* Extension host.
* File watcher.
* Shared process.
* Language server processes.

### 🖆 Exclude Generated Directories

Large generated directories can increase file watching, searching, and indexing overhead.

Example workspace settings:

```json
{
  "files.exclude": {
    "**/node_modules": true,
    "**/dist": true,
    "**/build": true,
    "**/.next": true,
    "**/coverage": true
  },
  "search.exclude": {
    "**/node_modules": true,
    "**/dist": true,
    "**/build": true,
    "**/.next": true,
    "**/coverage": true
  },
  "files.watcherExclude": {
    "**/node_modules/**": true,
    "**/dist/**": true,
    "**/build/**": true,
    "**/coverage/**": true
  }
}
```

These settings serve different purposes:

* `files.exclude` controls visibility in the Explorer.
* `search.exclude` excludes paths from search.
* `files.watcherExclude` reduces filesystem watching.

Do not exclude directories that contain source files or generated artifacts needed by active development tools.

### 🖆 Large Workspace Problems

For large repositories:

* Open the repository root intentionally.
* Exclude generated directories from search.
* Avoid opening unrelated directories.
* Disable unnecessary extensions.
* Check language server memory usage.
* Avoid excessive file watchers.
* Keep dependencies and tooling organized.

### 🖆 GPU and Rendering Problems

Some interface problems can originate from graphics acceleration.

When investigating rendering issues, compare normal startup with GPU acceleration disabled:

```bash
code --disable-gpu
```

If the issue disappears, investigate graphics drivers and hardware acceleration compatibility.

Use this as a diagnostic comparison rather than an automatic permanent setting.

# 🗁 Settings Troubleshooting

Incorrect settings can produce unexpected editor behavior.

### 🖆 Identify Settings Conflicts

VS Code settings can come from multiple scopes:

* Default settings.
* User settings.
* Workspace settings.
* Workspace folder settings.
* Language-specific settings.
* Remote settings.

A workspace-level setting can override a user-level preference.

### 🖆 Inspect Effective Settings

Open Settings:

```text
Ctrl + ,
```

Search for the affected setting.

Use the Settings interface to inspect its current value and available scope.

For JSON configuration, open:

```text
Preferences: Open User Settings (JSON)
```

or:

```text
Preferences: Open Workspace Settings (JSON)
```

### 🖆 Reset an Individual Setting

Remove the overridden value from the relevant configuration file or use the setting's reset action in the Settings interface.

Example:

```json
{
  "editor.tabSize": 2,
  "editor.formatOnSave": true
}
```

If a setting causes unexpected behavior, remove that setting temporarily and reload the editor.

### 🖆 Validate JSON Configuration

Common JSON configuration mistakes include:

* Missing commas.
* Invalid property names.
* Incorrect value types.
* Duplicate properties.
* Trailing commas in unsupported JSON contexts.
* Invalid escape sequences.

Example of valid settings:

```json
{
  "editor.fontSize": 14,
  "editor.tabSize": 2,
  "editor.formatOnSave": true,
  "files.autoSave": "afterDelay"
}
```

VS Code highlights syntax errors in its JSON configuration editor.

# 🗁 Integrated Terminal Troubleshooting

Terminal problems may originate from the shell, environment variables, terminal profiles, permissions, or operating system configuration.

### 🖆 Terminal Does Not Open

Check:

* Whether the configured shell exists.
* Whether the shell path is correct.
* Whether the shell can run independently.
* Whether the terminal profile is valid.
* Whether terminal-related extensions interfere.

Try opening a different terminal profile.

### 🖆 Inspect Terminal Profiles

Example Linux configuration:

```json
{
  "terminal.integrated.profiles.linux": {
    "Bash": {
      "path": "/bin/bash"
    },
    "Zsh": {
      "path": "/usr/bin/zsh"
    }
  },
  "terminal.integrated.defaultProfile.linux": "Bash"
}
```

Verify the shell paths:

```bash
which bash
which zsh
```

### 🖆 PATH Environment Problems

The integrated terminal may inherit a different environment from an external terminal.

Inspect:

```bash
echo "$PATH"
```

Check executable availability:

```bash
which node
which npm
which git
```

On Windows PowerShell:

```powershell
$env:Path
```

Check executable paths:

```powershell
Get-Command node
Get-Command npm
Get-Command git
```

If a tool is unavailable, verify its installation and environment configuration.

### 🖆 Terminal Profile Does Not Apply

Check whether the correct operating-system-specific setting is configured:

* `terminal.integrated.profiles.linux`
* `terminal.integrated.profiles.windows`
* `terminal.integrated.profiles.osx`

Then verify:

* The profile name.
* The executable path.
* The selected default profile.
* Shell arguments.
* Environment variables.

# 🗁 Formatting and Linting Troubleshooting

Formatting and linting problems often occur when multiple tools attempt to control the same source files.

### 🖆 Formatter Does Not Run

Check:

* The default formatter.
* The formatter extension installation.
* Language-specific formatter settings.
* Workspace configuration.
* Formatter output logs.
* File-specific formatting support.

Example:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```

### 🖆 Multiple Formatters Conflict

A project may use Prettier, ESLint, and language-specific formatters.

Assign the intended formatter explicitly.

Example:

```json
{
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

### 🖆 ESLint Diagnostics Missing

Check whether ESLint is installed:

```bash
npm ls eslint
```

Check the project configuration:

```text
eslint.config.js
```

or another supported ESLint configuration file.

Inspect the ESLint output channel.

Verify that the extension supports the installed ESLint version and project configuration.

### 🖆 Formatting Works but Save Does Not

Inspect:

```json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  }
}
```

The exact supported code-action values depend on the installed VS Code and extension versions.

Also check whether another extension or save action modifies the file.

# 🗁 TypeScript and JavaScript Troubleshooting

VS Code provides built-in TypeScript language support.

Problems can occur when the editor uses a different TypeScript version from the project.

### 🖆 Inspect TypeScript Version

Open a TypeScript or JavaScript file.

Use the TypeScript version indicator in the status bar.

Select the appropriate version:

* VS Code's bundled TypeScript version.
* Workspace TypeScript version.

### 🖆 Use Workspace TypeScript

Install TypeScript in the project:

```bash
npm install --save-dev typescript
```

The package provides the project-local compiler.

Select:

```text
TypeScript: Select TypeScript Version
```

Then choose the workspace version.

### 🖆 Restart TypeScript Server

Run:

```text
TypeScript: Restart TS Server
```

This can resolve stale language service state.

### 🖆 Missing IntelliSense

Check:

* Whether the project has a valid `tsconfig.json`.
* Whether dependencies are installed.
* Whether the correct workspace folder is open.
* Whether TypeScript diagnostics contain errors.
* Whether the language server is running.
* Whether files are excluded from the TypeScript project.

Example:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "skipLibCheck": true
  },
  "include": [
    "src/**/*.ts"
  ]
}
```

# 🗁 Git Integration Troubleshooting

VS Code includes built-in Git integration.

Git-related problems may originate from the Git executable, repository configuration, authentication, or workspace structure.

### 🖆 Git Is Not Detected

Check:

```bash
git --version
```

Inspect the Git executable path:

```bash
which git
```

On Windows:

```powershell
Get-Command git
```

If Git is installed but VS Code cannot find it, inspect:

```json
{
  "git.path": "/usr/bin/git"
}
```

Use the correct executable path for the operating system.

### 🖆 Repository Not Detected

Check whether the current directory is a Git repository:

```bash
git status
```

Check repository metadata:

```bash
git rev-parse --show-toplevel
```

Verify that:

* The project contains a `.git` directory.
* The correct repository folder is open.
* Git integration is enabled.
* The workspace is not hiding repository information.

### 🖆 Git Authentication Failed

Check the configured remote:

```bash
git remote -v
```

Inspect the current identity:

```bash
git config user.name
git config user.email
```

For SSH remotes, test authentication with the hosting provider's documented SSH endpoint.

For HTTPS remotes, verify the credential manager and authentication method.

### 🖆 Git Changes Are Not Showing

Check:

```bash
git status --short
```

Inspect ignored files:

```bash
git check-ignore -v path/to/file
```

Review:

* `.gitignore`.
* Workspace Git settings.
* Repository status.
* Nested repositories.
* Source Control view filters.

# 🗁 Debugging Troubleshooting

Debugging problems can originate from launch configurations, runtime availability, source maps, breakpoints, or application execution.

### 🖆 Debugger Does Not Start

Check:

* Whether the correct runtime is installed.
* Whether the selected debug configuration is valid.
* Whether the program path exists.
* Whether the required debugger extension is installed.
* Whether the application can run outside VS Code.

### 🖆 Inspect launch.json

Example Node.js configuration:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Launch Application",
      "program": "${workspaceFolder}/src/index.js",
      "cwd": "${workspaceFolder}",
      "skipFiles": [
        "<node_internals>/**"
      ]
    }
  ]
}
```

Verify that the configured program exists.

### 🖆 Breakpoints Are Not Working

Possible causes:

* The source file is not part of the running application.
* The application executes a different build output.
* Source maps are missing or incorrect.
* The breakpoint is in unreachable code.
* The debugger attaches to the wrong process.
* The source file differs from the executed version.

### 🖆 Inspect Debug Console

Open:

```text
View > Debug Console
```

Review runtime messages, debugger errors, and application output.

### 🖆 Restart Debugging

Stop the current debugging session.

Then:

1. Confirm the application process has stopped.
2. Verify the launch configuration.
3. Rebuild the application if necessary.
4. Start a fresh debugging session.
5. Test a simple breakpoint.

# 🗁 Remote Development Troubleshooting

Remote development problems can involve SSH, containers, WSL, networking, or remote extension execution.

### 🖆 Remote - SSH Connection Failure

Test SSH independently:

```bash
ssh -v developer@192.168.1.100
```

Check:

* Hostname and port.
* SSH server availability.
* User authentication.
* SSH key permissions.
* Firewall rules.
* Network connectivity.
* Remote disk space.

Inspect the Remote - SSH output channel.

### 🖆 Remote Server Installation Failure

Possible causes:

* Insufficient disk space.
* Unsupported operating system.
* Missing system libraries.
* Remote permissions.
* Network restrictions.
* Interrupted installation.

Inspect:

```bash
df -h
uname -a
```

Use the Remote - SSH troubleshooting commands and logs to identify the failing step.

### 🖆 Dev Container Cannot Start

Check Docker:

```bash
docker info
```

Inspect containers:

```bash
docker ps -a
```

Inspect logs:

```bash
docker logs container-name
```

Check:

* Docker daemon availability.
* Image build errors.
* Container startup commands.
* Port conflicts.
* Filesystem mounts.
* Container permissions.

### 🖆 WSL Connection Failure

Inspect:

```powershell
wsl --list --verbose
wsl --status
```

Restart WSL if necessary:

```powershell
wsl --shutdown
```

Then reopen the Linux distribution and reconnect through VS Code.

# 🗁 Workspace Recovery

Sometimes the problem is isolated to workspace configuration or cached application state.

### 🖆 Test with a Temporary Profile

A separate VS Code profile can help determine whether user settings or extensions are responsible.

Create a profile through:

```text
Profiles: Create Profile
```

Start with an empty profile and open the affected project.

If the issue disappears, compare the original profile's settings and extensions.

### 🖆 Use a Temporary User Data Directory

Start a separate VS Code instance with isolated user data:

```bash
code --user-data-dir /tmp/vscode-diagnostic
```

This creates a separate user-data environment for diagnosis.

It does not modify the normal profile.

### 🖆 Use a Temporary Extensions Directory

Start VS Code with a separate extension directory:

```bash
code \
  --user-data-dir /tmp/vscode-diagnostic \
  --extensions-dir /tmp/vscode-extensions
```

This helps distinguish extension problems from workspace or application problems.

### 🖆 Reload the Window

Run:

```text
Developer: Reload Window
```

This restarts the current VS Code window and reloads its workspace.

It is useful for transient extension or editor state problems.

### 🖆 Clear Cache Carefully

Do not delete VS Code user data or extension directories as a first troubleshooting step.

They may contain:

* User settings.
* Extensions.
* Profiles.
* Workspace state.
* Authentication data.
* Cached application data.

Prefer isolated diagnostic profiles and targeted cleanup.

# 🗁 Common Error Reference

| Problem | Likely Cause | Recommended Action |
|---|---|---|
| VS Code starts slowly | Extension activation | Inspect startup performance |
| Editor freezes | Resource-intensive extension | Use Extension Bisect |
| IntelliSense unavailable | Language server issue | Restart the language server |
| Formatter not running | Formatter configuration | Inspect default formatter |
| Terminal unavailable | Invalid shell profile | Verify shell path |
| Git not detected | Git executable unavailable | Verify Git installation |
| Breakpoints ignored | Incorrect runtime or source maps | Inspect debugger configuration |
| Remote connection fails | SSH or network problem | Test SSH independently |
| Container fails | Docker or build configuration | Inspect Docker logs |
| Search is slow | Large workspace | Configure search exclusions |
| High CPU usage | Extension or file watcher | Inspect Process Explorer |
| Extension fails to install | Marketplace or compatibility issue | Inspect installation logs |

# 🗁 Advanced Troubleshooting Practices

### 🖆 Reproduce with a Minimal Project

Create a small project that reproduces the issue.

For example:

```text
diagnostic-project/
├── package.json
├── tsconfig.json
└── src/
    └── index.ts
```

Remove unrelated extensions and configuration.

A minimal reproduction helps determine whether the problem belongs to VS Code, an extension, or the original project.

### 🖆 Compare Working and Failing Environments

Compare:

* VS Code version.
* Operating system.
* Extension versions.
* Runtime versions.
* Environment variables.
* Workspace settings.
* Project dependencies.
* Filesystem permissions.

Example:

```bash
code --version
node --version
npm --version
git --version
```

### 🖆 Inspect Environment Variables

Environment variables can influence language servers, terminals, formatters, debuggers, and build tools.

Linux:

```bash
env | sort
```

PowerShell:

```powershell
Get-ChildItem Env: | Sort-Object Name
```

Compare the values between working and failing environments.

### 🖆 Document the Root Cause

Record:

* Problem description.
* Reproduction steps.
* Error messages.
* Environment information.
* Diagnostic findings.
* Root cause.
* Applied resolution.
* Verification result.

This makes recurring issues easier to resolve.

# 🗁 Practical Exercises

### 🖆 Exercise: Diagnose an Extension Conflict

Requirements:

1. Install several extensions.
2. Reproduce a known extension conflict or performance issue.
3. Start VS Code with extensions disabled.
4. Compare behavior.
5. Run Extension Bisect.
6. Identify the responsible extension.
7. Document the findings.

### 🖆 Exercise: Investigate Slow Startup

Requirements:

1. Start VS Code with startup profiling.
2. Inspect running extensions.
3. Open Process Explorer.
4. Identify expensive startup operations.
5. Disable unnecessary extensions.
6. Compare startup behavior.

### 🖆 Exercise: Fix Terminal Configuration

Requirements:

1. Configure an invalid terminal profile.
2. Reproduce the terminal startup failure.
3. Inspect the terminal error.
4. Verify available shell paths.
5. Correct the profile.
6. Restart the terminal.

### 🖆 Exercise: Diagnose Missing IntelliSense

Requirements:

1. Create a TypeScript project.
2. Configure `tsconfig.json`.
3. Install TypeScript locally.
4. Select the workspace TypeScript version.
5. Restart the TypeScript server.
6. Verify IntelliSense and diagnostics.

### 🖆 Exercise: Diagnose Git Integration

Requirements:

1. Open a Git repository.
2. Inspect Git status.
3. Temporarily configure an invalid Git executable path.
4. Observe the Source Control behavior.
5. Restore the correct executable path.
6. Verify repository detection.

### 🖆 Exercise: Build a Troubleshooting Report

Create a report for one VS Code problem containing:

* Problem summary.
* Environment details.
* Reproduction steps.
* Diagnostic commands.
* Relevant logs.
* Root cause.
* Resolution.
* Verification.

# 🗁 Summary

Effective VS Code troubleshooting requires identifying the affected component, collecting diagnostic evidence, and applying controlled changes.

The most useful diagnostic capabilities include:

* Output and Problems panels.
* Developer Tools.
* Process Explorer.
* Extension Bisect.
* Startup profiling.
* Isolated user profiles.
* Temporary user-data directories.
* Language server logs.
* Remote development logs.

Avoid changing multiple settings simultaneously. Isolate the cause, verify the fix, and document the resolution.

# 🗁 Further Learning

* [VS Code Troubleshooting Documentation](https://code.visualstudio.com/docs/supporting/troubleshoot-terminal-launch)
* [VS Code FAQ](https://code.visualstudio.com/docs/supporting/FAQ)
* [VS Code Performance Issues](https://github.com/microsoft/vscode/wiki/Performance-Issues)
* [VS Code Extension API](https://code.visualstudio.com/api)
* [VS Code Command Line Interface](https://code.visualstudio.com/docs/configure/command-line)
* [VS Code Remote Development](https://code.visualstudio.com/docs/remote/remote-overview)
