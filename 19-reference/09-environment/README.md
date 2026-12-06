# Environment

Environment configuration is a fundamental part of software development, system administration, and DevOps. It defines the variables, paths, settings, and runtime configurations that control how applications and operating systems behave.

Environment settings help applications locate executables, access configuration values, connect to external services, and operate consistently across development, testing, and production systems.

This section covers environment variables, PATH configuration, operating-system environments, programming-language environments, Docker environments, and CI/CD environment configuration.

# 🗁 What Is an Environment?

An environment is the collection of variables, configuration values, system paths, runtime settings, and other conditions that influence how a program or operating system operates.

Examples include:

* Operating system configuration.
* User-specific settings.
* System-wide environment variables.
* Executable search paths.
* Programming-language runtime configuration.
* Application configuration.
* Database connection settings.
* Deployment environment settings.

# 🗁 Types of Environments

Software development commonly uses different environments for different stages of the application lifecycle.

| Environment | Purpose |
|---|---|
| Development | Used for writing and testing code |
| Testing | Used for automated and manual testing |
| Staging | Simulates the production environment |
| Production | Runs the application for actual users |
| Local | Runs services and applications on a developer's machine |
| CI | Executes automated build and testing pipelines |

# 🗁 Environment Configuration Architecture

```mermaid
flowchart TD
    A["Operating System"] --> B["Environment Variables"]
    A --> C["System Paths"]
    A --> D["Runtime Configuration"]
    B --> E["Application"]
    C --> F["Executable Discovery"]
    D --> E
    E --> G["Development"]
    E --> H["Testing"]
    E --> I["Staging"]
    E --> J["Production"]
```

# 🗁 Environment Variables

Environment variables are named values maintained by the operating system or process environment.

Applications use them to retrieve configuration without hardcoding values directly into source code.

Example:

```bash
APP_ENV=development
APP_PORT=3000
APP_NAME=my-application
```

Common environment variables include:

| Variable | Purpose |
|---|---|
| `PATH` | Directories searched for executable commands |
| `HOME` | User's home directory on Unix-like systems |
| `USER` | Current username on many Unix-like systems |
| `SHELL` | User's default shell on Unix-like systems |
| `TEMP` | Temporary directory on Windows |
| `TMP` | Temporary directory on Windows and Unix-like systems |
| `LANG` | Locale configuration |
| `TZ` | Time zone configuration |
| `JAVA_HOME` | Java installation directory |
| `NODE_ENV` | Common Node.js application environment convention |

Environment variable names and availability differ between operating systems.

# 🗁 Environment Variable Scope

Environment variables can exist at different scopes.

| Scope | Description |
|---|---|
| Process | Available to a specific running process |
| User | Configured for a particular user account |
| System | Configured for the operating system or all users |
| Session | Available within a shell or terminal session |
| Container | Configured for a container process |
| CI/CD | Provided to pipeline jobs and deployment workflows |

A child process generally inherits a copy of its parent's environment when it starts. Changes made inside a child process do not automatically modify the parent process environment.

# 🗁 PATH Variable

`PATH` is a special environment variable containing directories that the operating system or command interpreter searches when resolving executable commands.

Example:

```text
/usr/local/bin:/usr/bin:/bin
```

On Windows, directory entries are commonly separated by semicolons:

```text
C:\Windows\System32;C:\Windows;C:\Program Files\nodejs\
```

When a command is executed without specifying its full path, the command interpreter searches the directories listed in `PATH`.

# 🗁 Environment Configuration Files

Different operating systems and applications use different configuration files.

Common examples:

| File | Purpose |
|---|---|
| `.bashrc` | Bash interactive non-login shell configuration |
| `.bash_profile` | Bash login shell configuration |
| `.profile` | Common login environment configuration |
| `.zshrc` | Zsh interactive shell configuration |
| `.zprofile` | Zsh login shell configuration |
| `.env` | Application-specific environment configuration |
| `.npmrc` | npm configuration |
| `.gitconfig` | Git configuration |
| `.config/environment.d/` | User environment configuration on supported systemd systems |
| `~/.pam_environment` | Legacy PAM environment configuration; support varies |

Configuration files are not universally loaded by every shell or application. Their behavior depends on the operating system, shell type, and application startup mechanism.

# 🗁 Environment Variables and Application Configuration

Applications commonly use environment variables to separate configuration from application code.

Example Node.js application:

```javascript
const port = process.env.PORT || 3000;
const environment = process.env.NODE_ENV || "development";

console.log(`Environment: ${environment}`);
console.log(`Port: ${port}`);
```

Example `.env` file:

```dotenv
APP_NAME=my-application
APP_ENV=development
APP_PORT=3000
```

A `.env` file is not automatically loaded by every programming language or runtime. An application needs an appropriate library, framework, or runtime feature to load it.

# 🗁 Managing Secrets

Sensitive application values should not be embedded directly in source code.

Examples include:

* Database passwords.
* API keys.
* Access tokens.
* Private keys.
* Cloud credentials.
* Authentication secrets.

Recommended practices:

* Use environment variables or dedicated secret-management systems.
* Never commit real secrets to version control.
* Add local secret files to `.gitignore`.
* Restrict access to production secrets.
* Rotate compromised credentials.
* Avoid exposing secrets in logs.
* Use CI/CD secret stores for pipeline credentials.
* Separate secrets between development, testing, and production.

Environment variables are a configuration delivery mechanism, not a complete secret-management solution. Their values may be exposed through process inspection, debugging tools, logs, or application errors.

# 🗁 Development and Production Environments

Development and production environments should be configured independently.

| Configuration | Development | Production |
|---|---|---|
| Debugging | Usually enabled | Usually disabled |
| Logging | Detailed | Controlled and structured |
| Database | Local or test database | Production database |
| API credentials | Development credentials | Production credentials |
| Error details | Detailed diagnostics | Sanitized responses |
| Security | Development restrictions | Strict security controls |
| Build | Development build | Optimized production build |

# 🗁 Environment Management Best Practices

* Keep development, testing, staging, and production configurations separate.
* Use descriptive environment variable names.
* Document required configuration values.
* Avoid hardcoding machine-specific paths.
* Keep sensitive values outside source control.
* Validate required environment variables during application startup.
* Use consistent configuration across development teams.
* Use secret-management tools for sensitive production credentials.
* Avoid relying on undocumented shell startup behavior.
* Verify environment configuration after deployments.

# 🗁 Environment Troubleshooting

| Problem | Possible Cause | Suggested Solution |
|---|---|---|
| Command not found | Missing executable directory in `PATH` | Verify installation and PATH configuration |
| Application cannot read a variable | Variable not exported or passed to process | Check process environment |
| Incorrect runtime version | Multiple installations or PATH ordering | Inspect executable resolution |
| Configuration works locally but fails in production | Different environment settings | Compare deployment configuration |
| `.env` values are unavailable | File not loaded by application | Configure an appropriate loader |
| Permission denied | Incorrect file or directory permissions | Review ownership and access permissions |
| Application uses an old value | Existing process inherited an earlier environment | Restart the process with updated configuration |
| Secret is missing in CI/CD | Pipeline variable not configured or unavailable to the job | Check pipeline secret settings and permissions |

# 🗁 Environment Reference Structure

This section is organized into the following topics:

| File | Description |
|---|---|
| `01-environment-variables.md` | Environment variable concepts and management |
| `02-path.md` | PATH variable configuration and troubleshooting |
| `03-linux-environment.md` | Linux environment configuration |
| `04-windows-environment.md` | Windows environment configuration |
| `05-macos-environment.md` | macOS environment configuration |
| `06-node-js-environment.md` | Node.js runtime and environment configuration |
| `07-python-environment.md` | Python environment configuration |
| `08-java-environment.md` | Java environment configuration |
| `09-docker-environment.md` | Docker container environment configuration |
| `10-ci-cd-environment.md` | Environment configuration in CI/CD pipelines |

# 🗁 Related Topics

* Operating Systems
* Linux Administration
* Windows Administration
* macOS Administration
* Shell Scripting
* Application Configuration
* Node.js
* Python
* Java
* Docker
* CI/CD
* DevOps
