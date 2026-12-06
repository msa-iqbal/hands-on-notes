# VS Code Tasks

Visual Studio Code Tasks provide a way to automate repetitive development operations directly inside the editor.

Tasks allow developers to execute shell commands, run scripts, compile applications, execute tests, perform builds, and integrate external tools into development workflows.

Instead of manually entering commands in the integrated terminal, developers can define reusable tasks in a configuration file and execute them through the Command Palette, keyboard shortcuts, or other VS Code features.

Tasks are particularly useful for frontend and backend development, build automation, testing, code generation, and project maintenance.

### 🖆 Learning Objectives

By the end of this document, you will understand how to:

* Understand the VS Code task system.
* Create and configure `tasks.json`.
* Execute shell and process tasks.
* Configure task inputs and variables.
* Define task dependencies.
* Create build and test tasks.
* Configure problem matchers.
* Use background tasks and file watchers.
* Integrate tasks with debugging.
* Automate frontend and backend workflows.
* Troubleshoot task execution problems.

# 🗁 Understanding VS Code Tasks

A task is a reusable command or process defined in a VS Code configuration.

Tasks allow developers to execute operations without manually entering commands each time.

### 🖆 Common Task Examples

| Task | Example Command |
|---|---|
| Install dependencies | `npm install` |
| Start development server | `npm run dev` |
| Build application | `npm run build` |
| Run tests | `npm test` |
| Run linting | `npm run lint` |
| Compile TypeScript | `npx tsc` |
| Run Docker Compose | `docker compose up -d` |
| Execute database migration | `npm run migrate` |
| Run Python application | `python app.py` |
| Generate documentation | `npm run docs` |

### 🖆 Why Use Tasks?

Tasks provide several benefits:

* Automate repetitive commands.
* Standardize development workflows.
* Reduce manual command-entry errors.
* Execute multiple commands in sequence.
* Integrate builds with debugging.
* Capture and parse compiler output.
* Share project-specific automation with team members.
* Improve consistency across development environments.

### 🖆 Task Execution Architecture

```mermaid
flowchart TD
    A[Developer] --> B[VS Code Task System]
    B --> C[Task Configuration]
    C --> D{Task Type}
    D --> E[Shell Task]
    D --> F[Process Task]
    D --> G[Custom Task]
    E --> H[Terminal]
    F --> I[Process]
    G --> J[External Tool]
    H --> K[Task Output]
    I --> K
    J --> K
    K --> L[Problem Matcher]
    L --> M[Problems Panel]
```

# 🗁 Understanding tasks.json

The `tasks.json` file stores workspace-specific task definitions.

It is normally located inside the `.vscode` directory.

### 🖆 Project Structure

```text
my-project/
├── .vscode/
│   └── tasks.json
├── src/
├── package.json
└── README.md
```

### 🖆 Basic tasks.json Structure

```json
{
  "version": "2.0.0",
  "tasks": []
}
```

The `version` property identifies the task configuration format.

VS Code currently uses `2.0.0` for this task configuration schema.

### 🖆 Creating tasks.json

You can create a task configuration using:

1. Open the Command Palette.
2. Search for `Tasks: Configure Task`.
3. Select the appropriate task template.
4. Choose the task type or configuration source.
5. Edit the generated `tasks.json` file.

You can also create `.vscode/tasks.json` manually.

# 🗁 Understanding Task Types

VS Code supports different task execution types.

### 🖆 Shell Tasks

A shell task executes a command through a shell.

Example:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Show Project Files",
      "type": "shell",
      "command": "ls -la",
      "problemMatcher": []
    }
  ]
}
```

The shell interprets the command.

Shell tasks are useful when commands require shell features such as:

* Environment variable expansion.
* Pipes.
* Redirection.
* Shell operators.
* Shell-specific syntax.

### 🖆 Process Tasks

A process task executes an executable directly without invoking a shell to interpret the command string.

Example:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Show Node Version",
      "type": "process",
      "command": "node",
      "args": [
        "--version"
      ],
      "problemMatcher": []
    }
  ]
}
```

The `command` property identifies the executable, while `args` contains its arguments.

Process tasks are useful when you want to avoid shell-specific parsing behavior.

### 🖆 Shell vs Process Tasks

| Feature | Shell Task | Process Task |
|---|---|---|
| Executes through a shell | Yes | No |
| Shell operators | Supported | Not interpreted by a shell |
| Pipes and redirection | Supported through the shell | Require an explicit process or shell |
| Argument handling | Shell-dependent | Explicit argument array |
| Environment variables | Shell and task configuration | Task configuration and process environment |
| Typical use | Shell commands and scripts | Direct executable invocation |

Choose the task type based on how the command should be executed.

# 🗁 Creating Your First Task

Let's create a task that displays the Node.js version.

### 🖆 Create the Configuration

Create:

`.vscode/tasks.json`

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Node Version",
      "type": "process",
      "command": "node",
      "args": [
        "--version"
      ],
      "problemMatcher": []
    }
  ]
}
```

### 🖆 Execute the Task

1. Open the Command Palette.
2. Search for `Tasks: Run Task`.
3. Select `Node Version`.
4. VS Code executes the command.
5. Inspect the terminal output.

Expected output resembles:

```text
v22.x.x
```

The actual version depends on your Node.js installation.

# 🗁 Understanding Task Properties

Task definitions contain several properties that control execution behavior.

### 🖆 Important Properties

| Property | Purpose |
|---|---|
| `label` | Human-readable task name |
| `type` | Task execution type |
| `command` | Command or executable |
| `args` | Command arguments |
| `options` | Execution environment options |
| `group` | Task category |
| `problemMatcher` | Identifies problems in task output |
| `dependsOn` | Defines prerequisite tasks |
| `dependsOrder` | Controls dependency execution order |
| `presentation` | Controls terminal presentation |
| `isBackground` | Indicates a long-running background task |
| `runOptions` | Configures task execution behavior |
| `detail` | Provides additional task information |

The properties available for a particular task depend on the task type and configuration.

### 🖆 Example Configuration

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build Application",
      "type": "shell",
      "command": "npm run build",
      "options": {
        "cwd": "${workspaceFolder}"
      },
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": []
    }
  ]
}
```

# 🗁 Task Groups

Task groups classify tasks according to their purpose.

VS Code provides common task groups such as:

* `build`
* `test`

Tasks can also be executed without belonging to a specific group.

### 🖆 Build Task

A build task is used to compile or package an application.

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build",
      "type": "shell",
      "command": "npm run build",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": []
    }
  ]
}
```

### 🖆 Test Task

A test task executes the project's automated test suite.

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Run Tests",
      "type": "shell",
      "command": "npm test",
      "group": {
        "kind": "test",
        "isDefault": true
      },
      "problemMatcher": []
    }
  ]
}
```

### 🖆 Running Default Tasks

The default build task can be executed using:

`Tasks: Run Build Task`

The default test task can be executed using:

`Tasks: Run Test Task`

You can also assign keyboard shortcuts to these commands.

# 🗁 Task Variables

VS Code provides predefined variables that make task configurations reusable across projects and machines.

### 🖆 Common Variables

| Variable | Description |
|---|---|
| `${workspaceFolder}` | Workspace folder path |
| `${workspaceFolderBasename}` | Workspace folder name |
| `${file}` | Currently opened file |
| `${fileBasename}` | Current file name |
| `${fileDirname}` | Current file directory |
| `${fileBasenameNoExtension}` | Current file name without extension |
| `${relativeFile}` | Current file path relative to workspace |
| `${relativeFileDirname}` | Directory of current file relative to workspace |
| `${lineNumber}` | Current editor line number |
| `${selectedText}` | Currently selected text |
| `${env:NAME}` | Environment variable named `NAME` |
| `${config:NAME}` | VS Code configuration value |
| `${command:COMMAND_ID}` | Result of a supported VS Code command |

Not every variable is meaningful in every task context.

### 🖆 Workspace Folder Example

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Show Workspace",
      "type": "shell",
      "command": "pwd",
      "options": {
        "cwd": "${workspaceFolder}"
      },
      "problemMatcher": []
    }
  ]
}
```

### 🖆 Current File Example

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Print Current File",
      "type": "shell",
      "command": "echo ${file}",
      "problemMatcher": []
    }
  ]
}
```

The command syntax and quoting may need adjustment for the selected operating system and shell.

### 🖆 Environment Variable Example

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Display Environment",
      "type": "shell",
      "command": "echo $APP_ENV",
      "windows": {
        "command": "echo %APP_ENV%"
      },
      "problemMatcher": []
    }
  ]
}
```

For cross-platform tasks, consider using a process task with explicit arguments or a project script that handles platform differences.

# 🗁 Task Inputs

Inputs allow tasks to request values from users when they execute.

They are defined in the top-level `inputs` array.

### 🖆 Input Types

Common input types include:

| Type | Description |
|---|---|
| `promptString` | Requests text input |
| `pickString` | Displays a list of choices |
| `command` | Uses the result of a VS Code command |

### 🖆 Prompt String Example

```json
{
  "version": "2.0.0",
  "inputs": [
    {
      "id": "environment",
      "type": "promptString",
      "description": "Enter the target environment",
      "default": "development"
    }
  ],
  "tasks": [
    {
      "label": "Show Environment",
      "type": "shell",
      "command": "echo ${input:environment}",
      "problemMatcher": []
    }
  ]
}
```

When the task runs, VS Code requests the environment value.

### 🖆 Pick String Example

```json
{
  "version": "2.0.0",
  "inputs": [
    {
      "id": "environment",
      "type": "pickString",
      "description": "Select an environment",
      "options": [
        "development",
        "staging",
        "production"
      ],
      "default": "development"
    }
  ],
  "tasks": [
    {
      "label": "Deploy Application",
      "type": "shell",
      "command": "npm run deploy -- --environment ${input:environment}",
      "problemMatcher": []
    }
  ]
}
```

This approach is useful when a task requires different execution parameters.

# 🗁 Task Dependencies

Task dependencies allow one task to execute other tasks before it starts.

They are configured using `dependsOn`.

### 🖆 Basic Dependency Example

Suppose an application requires:

1. Installing dependencies.
2. Running tests.
3. Building the application.

You can define separate tasks and connect them.

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Install Dependencies",
      "type": "shell",
      "command": "npm install",
      "problemMatcher": []
    },
    {
      "label": "Run Tests",
      "type": "shell",
      "command": "npm test",
      "problemMatcher": []
    },
    {
      "label": "Build Application",
      "type": "shell",
      "command": "npm run build",
      "problemMatcher": [],
      "dependsOn": [
        "Install Dependencies",
        "Run Tests"
      ]
    }
  ]
}
```

When `Build Application` runs, its dependencies are executed first.

### 🖆 Sequential Dependencies

Use `dependsOrder: "sequence"` when prerequisite tasks must execute in a specific order.

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Clean",
      "type": "shell",
      "command": "npm run clean",
      "problemMatcher": []
    },
    {
      "label": "Compile",
      "type": "shell",
      "command": "npm run compile",
      "problemMatcher": []
    },
    {
      "label": "Package",
      "type": "shell",
      "command": "npm run package",
      "problemMatcher": []
    },
    {
      "label": "Release Build",
      "dependsOn": [
        "Clean",
        "Compile",
        "Package"
      ],
      "dependsOrder": "sequence",
      "problemMatcher": []
    }
  ]
}
```

The task without a `type` and `command` acts as a coordinating task.

### 🖆 Parallel Dependencies

VS Code can execute dependencies in parallel.

```json
{
  "label": "Full Validation",
  "dependsOn": [
    "Run Unit Tests",
    "Run Linter",
    "Check Types"
  ],
  "dependsOrder": "parallel",
  "problemMatcher": []
}
```

Parallel execution is useful when the dependent tasks do not rely on one another's output.

# 🗁 Task Execution Options

The `options` property controls how a task executes.

### 🖆 Working Directory

Use `cwd` to define the task's working directory.

```json
{
  "label": "Build Backend",
  "type": "shell",
  "command": "npm run build",
  "options": {
    "cwd": "${workspaceFolder}/backend"
  },
  "problemMatcher": []
}
```

### 🖆 Environment Variables

The `env` property provides environment variables to the task process.

```json
{
  "label": "Development Task",
  "type": "process",
  "command": "node",
  "args": [
    "src/index.js"
  ],
  "options": {
    "cwd": "${workspaceFolder}",
    "env": {
      "NODE_ENV": "development",
      "APP_PORT": "3000"
    }
  },
  "problemMatcher": []
}
```

### 🖆 Shell Configuration

Shell tasks can specify a shell executable and arguments.

```json
{
  "label": "Run Bash Script",
  "type": "shell",
  "command": "./scripts/build.sh",
  "options": {
    "shell": {
      "executable": "/bin/bash",
      "args": [
        "-c"
      ]
    }
  },
  "problemMatcher": []
}
```

Executable paths and shell arguments must match the target environment.

# 🗁 Task Presentation

The `presentation` property controls how task output appears in the integrated terminal.

### 🖆 Important Presentation Properties

| Property | Purpose |
|---|---|
| `echo` | Controls whether the executed command is echoed |
| `reveal` | Controls when the terminal is revealed |
| `focus` | Controls whether the terminal receives focus |
| `panel` | Controls terminal panel reuse |
| `showReuseMessage` | Controls the terminal reuse message |
| `clear` | Clears the terminal before execution |
| `close` | Closes the terminal after execution when supported |

### 🖆 Example Presentation Configuration

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build Application",
      "type": "shell",
      "command": "npm run build",
      "presentation": {
        "echo": true,
        "reveal": "always",
        "focus": false,
        "panel": "shared",
        "showReuseMessage": false,
        "clear": true
      },
      "problemMatcher": []
    }
  ]
}
```

### 🖆 Reveal Options

| Value | Behavior |
|---|---|
| `always` | Always reveal the terminal |
| `silent` | Reveal the terminal only under specified conditions, such as errors |
| `never` | Do not automatically reveal the terminal |

The terminal can still be opened manually.

### 🖆 Terminal Panel Options

| Value | Behavior |
|---|---|
| `shared` | Reuses a shared terminal |
| `dedicated` | Reuses a terminal dedicated to the task |
| `new` | Creates a new terminal for each execution |

Choose a panel strategy according to the task's output and process behavior.

# 🗁 Problem Matchers

Problem matchers parse task output and identify errors, warnings, and other diagnostic information.

They can connect compiler and tool output to the VS Code Problems panel.

### 🖆 Why Problem Matchers Matter

Problem matchers help developers:

* Identify compilation errors.
* Navigate to problematic source locations.
* Inspect warnings.
* Integrate compiler diagnostics.
* Connect build output to editor diagnostics.

### 🖆 Built-in Problem Matchers

Common problem matcher identifiers include:

| Matcher | Purpose |
|---|---|
| `$tsc` | TypeScript compiler output |
| `$tsc-watch` | TypeScript watch-mode output |
| `$eslint-stylish` | ESLint output in stylish format |
| `$eslint-compact` | ESLint output in compact format |
| `$gcc` | GCC compiler output |
| `$msCompile` | Microsoft compiler output |
| `$go` | Go compiler output |

Availability depends on VS Code and installed extensions.

### 🖆 TypeScript Build Task

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Compile TypeScript",
      "type": "shell",
      "command": "npx tsc",
      "problemMatcher": "$tsc",
      "group": {
        "kind": "build",
        "isDefault": true
      }
    }
  ]
}
```

When TypeScript compilation reports diagnostics, VS Code can display them in the Problems panel.

### 🖆 Custom Problem Matcher

You can define a custom problem matcher for tools that do not have a suitable built-in matcher.

Example:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Custom Compiler",
      "type": "shell",
      "command": "npm run custom-build",
      "problemMatcher": {
        "owner": "custom",
        "fileLocation": [
          "relative",
          "${workspaceFolder}"
        ],
        "pattern": {
          "regexp": "^(.*):(\\d+):(\\d+):\\s+(error|warning):\\s+(.*)$",
          "file": 1,
          "line": 2,
          "column": 3,
          "severity": 4,
          "message": 5
        }
      }
    }
  ]
}
```

The regular expression must match the actual output format of the tool.

# 🗁 Background Tasks

Background tasks run processes that continue operating instead of completing immediately.

Common examples include:

* Development servers.
* File watchers.
* TypeScript watch mode.
* Webpack development builds.
* Vite development servers.
* Continuous test runners.

### 🖆 Background Task Example

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "TypeScript Watch",
      "type": "shell",
      "command": "npx tsc --watch",
      "isBackground": true,
      "problemMatcher": "$tsc-watch"
    }
  ]
}
```

The watch problem matcher identifies when the background task is ready and when its execution cycles complete.

### 🖆 Background Task Lifecycle

```mermaid
flowchart TD
    A[Start Background Task] --> B[Launch Process]
    B --> C[Watch for Output]
    C --> D{Ready Signal Detected?}
    D -->|No| C
    D -->|Yes| E[Task Is Ready]
    E --> F[Continue Monitoring]
    F --> G{Process Stops?}
    G -->|No| F
    G -->|Yes| H[Task Terminates]
```

### 🖆 Background Task Considerations

* Use an appropriate background problem matcher.
* Define a reliable readiness pattern.
* Understand how the process terminates.
* Avoid starting duplicate development servers.
* Use dedicated terminals for long-running processes.

# 🗁 File Watcher Tasks

File watchers execute commands when source files change.

They are commonly used for:

* Automatic compilation.
* Regenerating assets.
* Running tests after modifications.
* Updating generated documentation.
* Monitoring configuration files.

### 🖆 Example TypeScript Watch Task

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Watch TypeScript",
      "type": "shell",
      "command": "npx tsc --watch",
      "isBackground": true,
      "problemMatcher": "$tsc-watch"
    }
  ]
}
```

The TypeScript compiler watches source files and recompiles them when changes occur.

# 🗁 Platform-Specific Tasks

Some commands work differently across Windows, Linux, and macOS.

VS Code supports platform-specific task configuration.

### 🖆 Platform Properties

| Property | Platform |
|---|---|
| `windows` | Windows-specific overrides |
| `linux` | Linux-specific overrides |
| `osx` | macOS-specific overrides |

### 🖆 Example Cross-Platform Task

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "List Project Files",
      "type": "shell",
      "command": "ls -la",
      "windows": {
        "command": "dir"
      },
      "linux": {
        "command": "ls -la"
      },
      "osx": {
        "command": "ls -la"
      },
      "problemMatcher": []
    }
  ]
}
```

For complex cross-platform automation, Node.js scripts or project package scripts are often easier to maintain than multiple shell-specific command definitions.

# 🗁 Integrating Tasks with Debugging

VS Code tasks can be connected to debugging configurations.

The `preLaunchTask` property runs a task before a debugging session begins.

The `postDebugTask` property runs a task after the debugging session ends.

### 🖆 Pre-Launch Task Example

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build Application",
      "type": "shell",
      "command": "npm run build",
      "problemMatcher": []
    }
  ]
}
```

Corresponding `launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Application",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/dist/index.js",
      "preLaunchTask": "Build Application"
    }
  ]
}
```

The task label must match the value specified in `preLaunchTask`.

### 🖆 Post-Debug Task Example

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Application",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/dist/index.js",
      "postDebugTask": "Cleanup"
    }
  ]
}
```

The referenced `Cleanup` task must also be defined in `tasks.json`.

# 🗁 Frontend Development Tasks

Frontend applications commonly require dependency installation, linting, testing, development servers, and production builds.

### 🖆 Example Frontend Package Scripts

`package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "lint": "eslint .",
    "test": "vitest run"
  }
}
```

### 🖆 Frontend tasks.json

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Frontend: Install",
      "type": "shell",
      "command": "npm install",
      "problemMatcher": []
    },
    {
      "label": "Frontend: Development",
      "type": "shell",
      "command": "npm run dev",
      "isBackground": true,
      "problemMatcher": []
    },
    {
      "label": "Frontend: Build",
      "type": "shell",
      "command": "npm run build",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": []
    },
    {
      "label": "Frontend: Lint",
      "type": "shell",
      "command": "npm run lint",
      "problemMatcher": []
    },
    {
      "label": "Frontend: Test",
      "type": "shell",
      "command": "npm run test",
      "group": {
        "kind": "test",
        "isDefault": true
      },
      "problemMatcher": []
    }
  ]
}
```

For a development server that must signal readiness to dependent tasks, configure an appropriate background problem matcher for the actual server output.

# 🗁 Backend Development Tasks

Backend projects commonly require:

* Dependency installation.
* Database migrations.
* Server startup.
* Automated testing.
* Code formatting.
* Linting.
* Production builds.

### 🖆 Example Backend Package Scripts

```json
{
  "scripts": {
    "dev": "node --watch src/index.js",
    "start": "node src/index.js",
    "test": "jest",
    "lint": "eslint src",
    "migrate": "node scripts/migrate.js"
  }
}
```

### 🖆 Backend tasks.json

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Backend: Development Server",
      "type": "shell",
      "command": "npm run dev",
      "isBackground": true,
      "problemMatcher": []
    },
    {
      "label": "Backend: Test",
      "type": "shell",
      "command": "npm test",
      "group": {
        "kind": "test",
        "isDefault": true
      },
      "problemMatcher": []
    },
    {
      "label": "Backend: Lint",
      "type": "shell",
      "command": "npm run lint",
      "problemMatcher": []
    },
    {
      "label": "Backend: Migration",
      "type": "shell",
      "command": "npm run migrate",
      "problemMatcher": []
    }
  ]
}
```

Database migrations should be executed against the intended environment.

# 🗁 Monorepo Task Configuration

Monorepos contain multiple applications and packages within a shared repository.

VS Code tasks can coordinate commands across these directories.

### 🖆 Example Monorepo Structure

```text
monorepo/
├── apps/
│   ├── web/
│   │   └── package.json
│   └── api/
│       └── package.json
├── packages/
│   └── shared/
│       └── package.json
├── package.json
└── .vscode/
    └── tasks.json
```

### 🖆 Monorepo Tasks

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Web: Build",
      "type": "shell",
      "command": "npm run build",
      "options": {
        "cwd": "${workspaceFolder}/apps/web"
      },
      "problemMatcher": []
    },
    {
      "label": "API: Build",
      "type": "shell",
      "command": "npm run build",
      "options": {
        "cwd": "${workspaceFolder}/apps/api"
      },
      "problemMatcher": []
    },
    {
      "label": "Build All",
      "dependsOn": [
        "Web: Build",
        "API: Build"
      ],
      "dependsOrder": "parallel",
      "problemMatcher": []
    }
  ]
}
```

This example assumes both applications can be built independently.

For larger monorepos, tools such as pnpm, Turborepo, and Nx can provide more advanced dependency-aware task execution.

# 🗁 Useful Task Commands

VS Code provides several commands for managing tasks.

### 🖆 Common Task Commands

| Command | Purpose |
|---|---|
| `Tasks: Run Task` | Select and execute a task |
| `Tasks: Run Build Task` | Execute the default build task |
| `Tasks: Run Test Task` | Execute the default test task |
| `Tasks: Configure Task` | Create or configure tasks |
| `Tasks: Restart Running Task` | Restart a running task |
| `Tasks: Terminate Task` | Terminate a running task |
| `Tasks: Show Running Tasks` | Display running tasks |
| `Tasks: Rerun Last Task` | Execute the previously run task again |

Commands can be accessed through the Command Palette.

### 🖆 Keyboard Shortcuts

| Action | Windows / Linux | macOS |
|---|---|---|
| Run Build Task | `Ctrl + Shift + B` | `Cmd + Shift + B` |
| Open Command Palette | `Ctrl + Shift + P` | `Cmd + Shift + P` |
| Open Integrated Terminal | `Ctrl + `` | `Control + `` |

Additional task shortcuts can be configured through Keyboard Shortcuts.

# 🗁 Task Automation Best Practices

### 🖆 Keep Tasks Focused

Each task should perform one clearly defined operation.

Examples:

* Install dependencies.
* Run tests.
* Build application.
* Start development server.
* Run database migrations.

Focused tasks are easier to maintain and combine.

### 🖆 Use Meaningful Labels

Prefer descriptive labels:

```text
Frontend: Development Server
Backend: Run Tests
Database: Run Migrations
Project: Production Build
```

Avoid ambiguous labels such as:

```text
Task 1
Command
Run
```

### 🖆 Reuse Project Scripts

Whenever possible, define common commands in `package.json`, `Makefile`, or another project-level automation system.

Then let VS Code Tasks invoke those commands.

This keeps the command definitions consistent across editors, terminals, and CI environments.

### 🖆 Use Dependencies for Complex Workflows

Break complex operations into smaller tasks and connect them with `dependsOn`.

Use sequential execution when order matters and parallel execution when tasks are independent.

### 🖆 Configure Problem Matchers

Use problem matchers for compilers and tools that produce structured diagnostic output.

This makes build errors easier to inspect and navigate.

### 🖆 Avoid Hardcoded Machine-Specific Paths

Prefer VS Code variables such as:

```text
${workspaceFolder}
```

Avoid absolute paths tied to a particular developer's computer.

### 🖆 Handle Secrets Properly

Do not store private credentials in shared `tasks.json` files.

Use appropriate environment configuration and secrets-management tools.

### 🖆 Share Workspace Tasks

Commit useful `.vscode/tasks.json` configurations when they are appropriate for the whole team.

Ensure shared tasks work across supported operating systems or clearly document their environment requirements.

# 🗁 Troubleshooting Tasks

### 🖆 Task Does Not Appear

Possible causes:

* Invalid JSON syntax.
* Incorrect configuration location.
* Missing task label.
* Task definition is incomplete.
* The wrong workspace folder is open.

Solutions:

1. Verify `.vscode/tasks.json`.
2. Check JSON syntax.
3. Save the configuration.
4. Run `Tasks: Run Task`.
5. Inspect the available task list.

### 🖆 Command Not Found

Possible causes:

* Required executable is not installed.
* Executable is missing from `PATH`.
* Incorrect working directory.
* Wrong command syntax for the operating system.

Verify:

```bash
node --version
npm --version
```

For a task that invokes an executable, ensure the executable is available in the environment used by VS Code.

### 🖆 Task Executes in the Wrong Directory

Check the `options.cwd` property.

Example:

```json
{
  "options": {
    "cwd": "${workspaceFolder}/backend"
  }
}
```

### 🖆 Dependency Task Does Not Execute in the Expected Order

Check:

* `dependsOn` task labels.
* `dependsOrder`.
* Whether dependencies are configured for sequential or parallel execution.
* Whether prerequisite tasks complete successfully.

### 🖆 Background Task Never Becomes Ready

Possible causes:

* Missing background problem matcher.
* Incorrect readiness pattern.
* Development server does not produce the expected output.
* Task is configured as a background task without a reliable readiness signal.

Use an appropriate background matcher and verify that its patterns match the actual process output.

### 🖆 Problems Panel Does Not Show Errors

Possible causes:

* Missing problem matcher.
* Incorrect regular expression.
* Compiler output format differs from the matcher.
* File paths cannot be resolved.

Check the problem matcher configuration and compare its pattern against actual command output.

### 🖆 Task Does Not Stop Properly

Possible causes:

* Child processes remain active.
* The task command starts another process.
* The shell does not terminate the entire process tree.
* A long-running watcher is still active.

Use `Tasks: Show Running Tasks` and terminate the appropriate task.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Build Task

Create a task that runs:

```bash
npm run build
```

Requirements:

* Use a shell task.
* Set the label to `Build Project`.
* Configure it as the default build task.
* Display output in the integrated terminal.

### 🖆 Exercise: Create a Test Task

Create a task that runs:

```bash
npm test
```

Requirements:

* Use a test task group.
* Configure a meaningful label.
* Execute it through `Tasks: Run Test Task`.

### 🖆 Exercise: Create a Task with User Input

Create a task that asks for an environment:

```text
development
staging
production
```

Use the selected value as an argument to a deployment command.

### 🖆 Exercise: Create Sequential Dependencies

Create three tasks:

```text
Clean
Compile
Package
```

Create another task named `Release Build` that executes these tasks sequentially.

### 🖆 Exercise: Create a Background Development Task

Create a task that runs:

```bash
npm run dev
```

Configure it as a background task and inspect how VS Code manages its terminal session.

### 🖆 Exercise: Integrate Tasks with Debugging

Create a build task and reference it through `preLaunchTask` in `launch.json`.

Verify that the application builds before the debugger starts.

# 🗁 Quick Reference

| Task Feature | Configuration |
|---|---|
| Task file | `.vscode/tasks.json` |
| Configuration version | `"2.0.0"` |
| Shell task | `"type": "shell"` |
| Process task | `"type": "process"` |
| Task label | `"label": "Build"` |
| Command | `"command": "npm"` |
| Arguments | `"args": ["run", "build"]` |
| Working directory | `"options": {"cwd": "${workspaceFolder}"}` |
| Build group | `"group": "build"` or build group object |
| Test group | `"group": "test"` or test group object |
| Dependencies | `"dependsOn": ["Task A"]` |
| Sequential dependencies | `"dependsOrder": "sequence"` |
| Parallel dependencies | `"dependsOrder": "parallel"` |
| Background task | `"isBackground": true` |
| Problem matcher | `"problemMatcher": "$tsc"` |
| Task input | `"${input:environment}"` |
| Environment variable | `"${env:APP_ENV}"` |
| Pre-debug task | `preLaunchTask` in `launch.json` |
| Run task | `Tasks: Run Task` |
| Run build task | `Ctrl + Shift + B` |

# 🗁 Summary

VS Code Tasks provide a reusable automation system for development workflows.

Their major capabilities include:

* Shell and process task execution.
* Workspace-specific task configuration.
* Task variables and user inputs.
* Sequential and parallel dependencies.
* Build and test task groups.
* Problem matchers and compiler diagnostics.
* Background tasks and file watchers.
* Integration with debugging configurations.
* Frontend, backend, and monorepo automation.

For maintainable development workflows, define reusable project commands in the appropriate build system and use VS Code Tasks as an editor-level interface for executing them.

# 🗁 Further Learning

* [VS Code Tasks Documentation](https://code.visualstudio.com/docs/debugtest/tasks)
* [VS Code Tasks Reference](https://code.visualstudio.com/docs/editor/tasks)
* [VS Code Variables Reference](https://code.visualstudio.com/docs/reference/variables-reference)
* [VS Code Debugging Documentation](https://code.visualstudio.com/docs/debugtest/debugging)
* [npm Scripts Documentation](https://docs.npmjs.com/cli/using-npm/scripts)
