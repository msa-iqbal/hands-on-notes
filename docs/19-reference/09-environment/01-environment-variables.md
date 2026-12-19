# Environment Variables

Environment variables are named values provided to processes by the operating system, shell, container runtime, or deployment platform. They allow applications to access configuration settings without embedding machine-specific or environment-specific values directly in source code.

They are widely used in software development, system administration, application deployment, containerization, and CI/CD automation.

# 🗁 What Are Environment Variables?

An environment variable is a key-value pair associated with a process environment.

For example:

```bash
APP_NAME=my-application
APP_ENV=development
APP_PORT=3000
```

In this example:

| Variable | Value | Purpose |
|---|---|---|
| `APP_NAME` | `my-application` | Application name |
| `APP_ENV` | `development` | Application environment |
| `APP_PORT` | `3000` | Application port |

Applications can retrieve these values at runtime.

# 🗁 Why Environment Variables Are Important

Environment variables help separate application configuration from application code.

Common use cases include:

* Configuring application behavior.
* Selecting development, testing, staging, or production environments.
* Defining network ports and hostnames.
* Configuring database connections.
* Providing API endpoints.
* Selecting runtime modes.
* Configuring logging levels.
* Supplying credentials and access tokens.
* Controlling feature flags.
* Configuring CI/CD pipelines.
* Passing configuration into Docker containers.

# 🗁 Environment Variable Naming Conventions

Environment variable names are commonly written in uppercase with underscores separating words.

Examples:

```bash
APP_NAME=my-application
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=application_db
LOG_LEVEL=info
API_BASE_URL=https://api.example.com
```

Common conventions:

| Convention | Example |
|---|---|
| Uppercase | `DATABASE_HOST` |
| Words separated by underscores | `API_BASE_URL` |
| Descriptive names | `PAYMENT_TIMEOUT` |
| Consistent prefixes | `APP_DATABASE_HOST` |
| Avoid ambiguous abbreviations | `APPLICATION_PORT` |

Environment variable names are case-sensitive on most Unix-like systems. Windows environment variable names are generally case-insensitive.

# 🗁 Reading Environment Variables

Different operating systems and shells provide different commands for reading environment variables.

**Linux and macOS**

Read a variable:

```bash
echo "$HOME"
```

Read using `printenv`:

```bash
printenv HOME
```

Display all exported environment variables:

```bash
printenv
```

Another option:

```bash
env
```

**Windows Command Prompt**

Read a variable:

```cmd
echo %USERPROFILE%
```

Display all environment variables:

```cmd
set
```

Read a specific variable:

```cmd
echo %PATH%
```

**Windows PowerShell**

Read a variable:

```powershell
$env:USERPROFILE
```

Display all environment variables:

```powershell
Get-ChildItem Env:
```

Read a specific variable:

```powershell
$env:PATH
```

# 🗁 Creating Environment Variables

Environment variables can be created temporarily or configured persistently.

**Linux and macOS**

Create a shell variable:

```bash
APP_ENV=development
```

This variable exists in the current shell but is not automatically inherited by child processes.

Export it to child processes:

```bash
export APP_ENV=development
```

Create and export a variable:

```bash
export APP_PORT=3000
```

**Windows Command Prompt**

Create a temporary variable:

```cmd
set APP_ENV=development
```

Create a variable for a child process:

```cmd
set APP_PORT=3000
```

These variables remain available in the current Command Prompt session and are inherited by child processes.

**Windows PowerShell**

Create a temporary variable:

```powershell
$env:APP_ENV = "development"
```

Create another variable:

```powershell
$env:APP_PORT = "3000"
```

These changes affect the current PowerShell process and its child processes.

# 🗁 Exporting Variables in Unix Shells

In Bash and Zsh, the `export` command marks a shell variable for inclusion in the environment of subsequently started child processes.

Example:

```bash
APP_NAME=my-application
export APP_NAME
```

Equivalent:

```bash
export APP_NAME=my-application
```

Compare the following:

```bash
DATABASE_HOST=localhost
bash -c 'echo "$DATABASE_HOST"'
```

The child shell does not receive `DATABASE_HOST` because the variable was not exported.

Exported version:

```bash
export DATABASE_HOST=localhost
bash -c 'echo "$DATABASE_HOST"'
```

Output:

```text
localhost
```

# 🗁 Temporary Environment Variables

Temporary environment variables are available only within a particular shell session or process context.

**Linux and macOS**

```bash
export APP_ENV=development
export APP_PORT=3000
```

Remove a variable:

```bash
unset APP_ENV
```

Run a command with a variable set only for that command:

```bash
APP_ENV=testing npm test
```

The variable is passed to the `npm test` process and its child processes without permanently changing the current shell environment.

**Windows Command Prompt**

```cmd
set APP_ENV=development
```

Remove it:

```cmd
set APP_ENV=
```

**Windows PowerShell**

```powershell
$env:APP_ENV = "development"
```

Remove it:

```powershell
Remove-Item Env:APP_ENV
```

# 🗁 Persistent Environment Variables

Persistent environment variables remain configured beyond the current terminal session.

The configuration method depends on the operating system and the intended scope.

**Linux**

Add an export statement to the appropriate shell configuration file.

For Bash:

```bash
nano ~/.bashrc
```

Add:

```bash
export APP_ENV=development
export APP_PORT=3000
```

Reload the configuration:

```bash
source ~/.bashrc
```

For Zsh:

```bash
nano ~/.zshrc
```

Add:

```bash
export APP_ENV=development
```

Reload:

```bash
source ~/.zshrc
```

For system-wide environment configuration, distributions may provide files such as `/etc/environment`. Its syntax is not shell syntax, so shell commands such as `export` should not be placed in it.

Example:

```text
APP_ENV=production
APP_PORT=3000
```

Changes to system environment configuration may require a new login session or service restart to take effect.

**Windows PowerShell**

Set a persistent user-level variable:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_ENV",
    "development",
    "User"
)
```

Set a persistent machine-level variable from an elevated PowerShell session:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_ENV",
    "production",
    "Machine"
)
```

Read a persistent user-level variable:

```powershell
[Environment]::GetEnvironmentVariable(
    "APP_ENV",
    "User"
)
```

Persistent changes generally become available to newly started processes. Existing terminals and applications may retain their previous environment.

**Windows Command Prompt**

Set a persistent user-level variable:

```cmd
setx APP_ENV "development"
```

Set a persistent machine-level variable from an elevated Command Prompt:

```cmd
setx APP_ENV "production" /M
```

`setx` does not update the environment of the current terminal session. It also expands variable references when storing values and has limitations with long values. Use PowerShell or the Windows Environment Variables interface when preserving complex values or managing long PATH entries.

# 🗁 Environment Variable Scope

Environment variables are associated with process environments and can be configured at different levels.

| Scope | Description | Example |
|---|---|---|
| Process | Available to a particular process | Application runtime variable |
| User | Configured for a specific user account | User-level PATH |
| Machine | Configured system-wide on Windows | System PATH |
| Shell session | Available in the current shell and exported to child processes | `export APP_ENV=development` |
| Container | Provided to a container process | Docker `-e` |
| CI/CD | Provided to pipeline jobs | Pipeline environment configuration |

A process normally receives its initial environment from its parent process. Modifying a parent environment after a child process has started does not automatically update the child's environment.

# 🗁 Environment Variables in Different Shells

The syntax for assigning and reading environment variables depends on the shell.

| Operation | Bash / Zsh | PowerShell | Windows CMD |
|---|---|---|---|
| Assign | `export APP=x` | `$env:APP = "x"` | `set APP=x` |
| Read | `echo "$APP"` | `$env:APP` | `echo %APP%` |
| Remove | `unset APP` | `Remove-Item Env:APP` | `set APP=` |
| List | `printenv` | `Get-ChildItem Env:` | `set` |

# 🗁 Environment Variables in Programming Languages

Programming languages provide APIs for accessing process environment variables.

**JavaScript and Node.js**

Read an environment variable:

```javascript
const appEnvironment = process.env.APP_ENV;

console.log(appEnvironment);
```

Provide a default value:

```javascript
const port = process.env.APP_PORT || "3000";

console.log(`Application port: ${port}`);
```

Validate required configuration:

```javascript
const requiredVariables = [
    "DATABASE_HOST",
    "DATABASE_NAME",
    "DATABASE_USER"
];

for (const variable of requiredVariables) {
    if (!process.env[variable]) {
        throw new Error(
            `Missing required environment variable: ${variable}`
        );
    }
}
```

**Python**

Read an environment variable:

```python
import os

app_environment = os.environ.get("APP_ENV")

print(app_environment)
```

Provide a default value:

```python
import os

port = os.getenv("APP_PORT", "3000")

print(port)
```

Read a required variable:

```python
import os

database_host = os.environ["DATABASE_HOST"]
```

This raises a `KeyError` if the variable is unavailable.

**Java**

Read an environment variable:

```java
String appEnvironment =
    System.getenv("APP_ENV");

System.out.println(appEnvironment);
```

Provide a default value:

```java
String port =
    System.getenv().getOrDefault("APP_PORT", "3000");

System.out.println(port);
```

**PHP**

Read an environment variable:

```php
$appEnvironment = getenv("APP_ENV");

echo $appEnvironment;
```

Provide a default value:

```php
$port = getenv("APP_PORT") ?: "3000";
```

# 🗁 Environment Variables in `.env` Files

A `.env` file is a text file containing application-specific configuration values.

Example:

```dotenv
APP_NAME=my-application
APP_ENV=development
APP_PORT=3000

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=application_db
DATABASE_USER=app_user

LOG_LEVEL=debug
```

Common applications and frameworks support `.env` files through dedicated loaders or built-in configuration mechanisms.

Examples:

| Technology | Common approach |
|---|---|
| Node.js | `dotenv` package or supported runtime features |
| Laravel | Built-in environment configuration |
| Django | Third-party environment configuration packages |
| Flask | Environment variables or dotenv integration |
| Docker Compose | `.env` files for Compose interpolation |
| Vite | Built-in `.env` file support |
| Next.js | Built-in environment variable loading |

A `.env` file is not itself an operating-system environment. The application or tool must load its values into the process environment or otherwise read the file.

Example using Node.js and `dotenv`:

```bash
npm install dotenv
```

Application code:

```javascript
require("dotenv").config();

const port = process.env.APP_PORT || 3000;

console.log(`Running on port ${port}`);
```

For modern Node.js projects, use the loading mechanism supported by the installed Node.js version and project configuration.

# 🗁 Environment Variable Expansion

Some shells support variable expansion, allowing one variable to reference another.

**Bash and Zsh**

```bash
APP_NAME=my-application
APP_ENV=development

echo "$APP_NAME"
echo "$APP_ENV"
```

Use an existing variable in another assignment:

```bash
APP_HOME="$HOME/my-application"

echo "$APP_HOME"
```

**Windows PowerShell**

```powershell
$env:APP_NAME = "my-application"
$env:APP_HOME = "$HOME\my-application"
```

**Windows Command Prompt**

```cmd
set APP_NAME=my-application
set APP_HOME=%USERPROFILE%\my-application
```

Expansion rules differ between shells and configuration systems. A variable reference written in a `.env` file is not guaranteed to be expanded automatically.

# 🗁 Common Environment Variables

| Variable | Common Meaning | Typical Example |
|---|---|---|
| `PATH` | Executable search directories | `/usr/bin:/bin` |
| `HOME` | User home directory | `/home/user` |
| `USER` | Current username | `developer` |
| `SHELL` | User's configured shell | `/bin/bash` |
| `PWD` | Current working directory | `/home/user/project` |
| `TMPDIR` | Temporary directory on Unix-like systems | `/tmp` |
| `TEMP` | Temporary directory, commonly on Windows | `C:\Temp` |
| `TMP` | Temporary directory | `/tmp` |
| `LANG` | Locale setting | `en_US.UTF-8` |
| `TZ` | Time zone setting | `UTC` |
| `EDITOR` | Preferred text editor | `vim` |
| `VISUAL` | Preferred visual editor | `code --wait` |
| `JAVA_HOME` | Java installation directory | `/usr/lib/jvm/...` |
| `NODE_ENV` | Common Node.js application mode | `production` |
| `CI` | Indicates a CI environment in many systems | `true` |

Some variables are operating-system conventions, while others are conventions adopted by specific tools and frameworks. Their presence and exact behavior are not universal.

# 🗁 Environment Variables and PATH

`PATH` is one of the most important environment variables.

It contains a list of directories used to locate executable commands.

Linux and macOS example:

```bash
echo "$PATH"
```

Add a directory for the current shell session:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Windows PowerShell:

```powershell
$env:PATH = "$HOME\bin;$env:PATH"
```

Windows Command Prompt:

```cmd
set PATH=C:\Tools;%PATH%
```

Avoid replacing the entire existing PATH unless necessary. Doing so can make essential system commands unavailable.

See `02-path.md` for detailed PATH configuration and troubleshooting.

# 🗁 Environment Variables in Docker

Docker supports environment variables when creating containers.

Set a variable directly:

```bash
docker run -e APP_ENV=production nginx
```

Pass multiple variables:

```bash
docker run \
    -e APP_ENV=production \
    -e APP_PORT=8080 \
    nginx
```

Load variables from a file:

```bash
docker run --env-file .env nginx
```

Define variables in Docker Compose:

```yaml
services:
  app:
    image: example-app:latest
    environment:
      APP_ENV: production
      APP_PORT: "3000"
```

Container environment variables are available to processes inside the container. They do not automatically become environment variables on the host.

# 🗁 Environment Variables in CI/CD

CI/CD platforms use environment variables to provide configuration to automated workflows.

Typical examples include:

* Build environment.
* Deployment environment.
* Registry credentials.
* API endpoints.
* Build flags.
* Commit identifiers.
* Branch names.
* Deployment targets.

Example GitHub Actions workflow:

```yaml
name: Build Application

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    env:
      APP_ENV: production

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build
```

For sensitive values, use the platform's secret-management mechanism instead of hardcoding credentials in workflow files.

# 🗁 Environment Variables and Security

Environment variables can contain sensitive information, but they should not be treated as a secure storage system by themselves.

Security practices:

* Never hardcode production credentials in source code.
* Do not commit secret `.env` files.
* Add local environment files to `.gitignore`.
* Use dedicated secret-management systems for sensitive credentials.
* Restrict access to CI/CD secrets.
* Avoid printing environment variables in application logs.
* Do not expose server-side secrets to frontend code.
* Rotate credentials when they are compromised.
* Use separate credentials for development and production.
* Avoid passing secrets through command-line arguments when safer alternatives exist.

Example `.gitignore`:

```gitignore
.env
.env.local
.env.*.local
```

If a project needs to share configuration structure, commit a sanitized template:

```text
.env.example
```

Example `.env.example`:

```dotenv
APP_ENV=development
APP_PORT=3000

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=application_db
DATABASE_USER=your_database_user
DATABASE_PASSWORD=
```

# 🗁 Debugging Environment Variables

When an application cannot access an expected environment variable, inspect the environment in which the process actually runs.

**Linux and macOS**

```bash
printenv APP_ENV
env | grep '^APP_'
```

Check whether a variable is exported:

```bash
export -p | grep APP_ENV
```

Inspect the executable environment of a running process, where permissions allow:

```bash
ps e -p PID
```

Replace `PID` with the actual process ID. Avoid exposing the output because it may contain secrets.

**Windows PowerShell**

```powershell
Get-ChildItem Env:APP_ENV
```

Check PATH:

```powershell
$env:PATH -split ";"
```

Inspect persistent user and machine values:

```powershell
[Environment]::GetEnvironmentVariable(
    "APP_ENV",
    "User"
)

[Environment]::GetEnvironmentVariable(
    "APP_ENV",
    "Machine"
)
```

**Windows Command Prompt**

```cmd
echo %APP_ENV%
```

List matching variables:

```cmd
set APP_
```

# 🗁 Common Problems and Solutions

| Problem | Cause | Solution |
|---|---|---|
| Variable is undefined | Variable was never created or passed to the process | Define it in the correct process environment |
| Child process cannot access variable | Shell variable was not exported | Use `export` in Bash or Zsh |
| Persistent variable is unavailable | Existing process has an older environment | Open a new terminal or restart the application |
| `.env` values are missing | Application does not load the file | Configure a supported dotenv loader |
| Wrong configuration is loaded | Incorrect environment or configuration precedence | Inspect active configuration sources |
| PATH command cannot be found | Executable directory is missing from PATH | Add the correct directory |
| Variable contains unexpected spaces | Incorrect quoting or assignment syntax | Review shell-specific quoting rules |
| Production secret is unavailable | Deployment secret is not configured or accessible | Verify secret settings and permissions |
| Variable is exposed in logs | Application prints sensitive configuration | Remove sensitive logging and redact values |

# 🗁 Best Practices

* Use uppercase names with underscores for application configuration.
* Choose descriptive and consistent variable names.
* Keep environment-specific settings outside application source code.
* Document all required environment variables.
* Provide a sanitized `.env.example` file.
* Validate mandatory configuration during application startup.
* Use explicit defaults only when they are safe and meaningful.
* Keep production and development credentials separate.
* Prefer dedicated secret stores for sensitive values.
* Avoid exposing secrets through frontend bundles or logs.
* Preserve existing PATH entries when modifying PATH.
* Understand the difference between process, user, and system-level variables.
* Restart services when their inherited environment needs to change.

# 🗁 Quick Reference

| Task | Linux / macOS | Windows PowerShell | Windows CMD |
|---|---|---|---|
| Read variable | `echo "$APP_ENV"` | `$env:APP_ENV` | `echo %APP_ENV%` |
| Create variable | `export APP_ENV=dev` | `$env:APP_ENV = "dev"` | `set APP_ENV=dev` |
| Remove variable | `unset APP_ENV` | `Remove-Item Env:APP_ENV` | `set APP_ENV=` |
| List variables | `printenv` | `Get-ChildItem Env:` | `set` |
| Set for one command | `APP_ENV=test command` | `$env:APP_ENV="test"; command` | `set APP_ENV=test && command` |
