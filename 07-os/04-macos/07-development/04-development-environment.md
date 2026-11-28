# macOS Development Environment

A macOS development environment is the collection of tools, runtimes, SDKs, package managers, configuration files, and workflows used to build, test, debug, and deploy software.

macOS is widely used for web development, mobile development, backend engineering, DevOps, and native Apple-platform development.

# 🗁 Development Environment Components

A typical macOS development environment includes:

* **Command-line tools:** Terminal, Zsh, Git, SSH, and other shell utilities.
* **Package managers:** Homebrew and language-specific package managers.
* **Programming languages:** JavaScript, TypeScript, Python, Go, Java, Swift, and others.
* **Runtime environments:** Node.js, Python, Java Virtual Machine, and .NET.
* **Editors and IDEs:** Visual Studio Code, Xcode, IntelliJ IDEA, and similar tools.
* **Version control:** Git and remote repository platforms.
* **Containers and virtualization:** Docker, virtual machines, and related tools.
* **Development services:** Databases, local servers, and background processes.

# 🗁 Environment Architecture

A development environment can be understood as several layers working together.

```text
macOS
|
+-- Shell
|   |
|   +-- Zsh
|   +-- Terminal
|   +-- Environment Variables
|
+-- Development Tools
|   |
|   +-- Git
|   +-- Homebrew
|   +-- Xcode Command Line Tools
|   +-- Editors and IDEs
|
+-- Language Runtimes
|   |
|   +-- Node.js
|   +-- Python
|   +-- Java
|   +-- Go
|   +-- Swift
|
+-- Project Dependencies
|   |
|   +-- npm
|   +-- pnpm
|   +-- pip
|   +-- Composer
|
+-- Development Services
    |
    +-- Databases
    +-- Web Servers
    +-- Docker Containers
    +-- Local APIs
```

# 🗁 Inspecting the Development Environment

Use these commands to inspect the installed tools and system configuration.

```zsh
# macOS version
sw_vers

# Kernel information
uname -a

# Current shell
echo "$SHELL"

# Current user
whoami

# Current working directory
pwd

# Command search paths
echo "$PATH"

# Git version
git --version

# Homebrew version
brew --version

# Xcode command-line tools
xcode-select -p
```

Check whether a particular development tool is available:

```zsh
command -v git
command -v brew
command -v node
command -v npm
command -v python3
command -v docker
```

# 🗁 Installing Common Development Tools

Homebrew provides a convenient way to install and maintain development tools.

```zsh
# Update Homebrew metadata
brew update

# Install common utilities
brew install git
brew install wget
brew install curl
brew install jq
brew install tree

# Install development runtimes
brew install node
brew install python
brew install go

# List installed packages
brew list

# Show package information
brew info node
```

Install applications distributed as macOS GUI applications:

```zsh
brew install --cask visual-studio-code
brew install --cask docker
```

# 🗁 Environment Variables

Environment variables configure applications and command-line tools.

Common variables include:

| Variable | Purpose |
|---|---|
| `PATH` | Directories searched for executable commands |
| `HOME` | Current user's home directory |
| `SHELL` | User's configured shell |
| `USER` | Current username |
| `TMPDIR` | Temporary directory |
| `LANG` | Language and locale configuration |

Inspect environment variables:

```zsh
printenv
printenv PATH
printenv HOME
```

Define a variable temporarily:

```zsh
export APP_ENV=development
echo "$APP_ENV"
```

For persistent Zsh configuration, add variables to `~/.zshrc`:

```zsh
export APP_ENV=development
export EDITOR="code"
```

Reload the configuration:

```zsh
source ~/.zshrc
```

Avoid placing passwords, API keys, or other secrets directly in shell configuration files that may be committed to version control.

# 🗁 PATH Configuration

The `PATH` variable contains directories where the shell searches for executable commands.

Display the directories:

```zsh
echo "$PATH"
```

Display each directory separately:

```zsh
echo "$PATH" | tr ':' '\n'
```

Add a custom executable directory to the PATH in `~/.zshrc`:

```zsh
export PATH="$HOME/bin:$PATH"
```

Apply the change:

```zsh
source ~/.zshrc
```

Verify command resolution:

```zsh
command -v my-command
```

# 🗁 Project Directory Organization

Keep development projects organized under a dedicated directory.

Example:

```text
~/Development/
|
+-- frontend/
|   |
|   +-- react-app/
|   +-- next-app/
|
+-- backend/
|   |
|   +-- node-api/
|   +-- python-api/
|
+-- mobile/
|   |
|   +-- ios-app/
|
+-- experiments/
|
+-- tools/
```

Create the directory structure:

```zsh
mkdir -p ~/Development/{frontend,backend,mobile,experiments,tools}
```

Navigate to the development directory:

```zsh
cd ~/Development
```

# 🗁 Project-Specific Tool Versions

Different projects may require different versions of the same programming language or runtime.

For example:

* One Node.js project may require Node.js 20.
* Another project may require Node.js 22.
* A Python project may require Python 3.11.
* Another may require Python 3.12.

Version managers help avoid conflicts between projects.

Common tools include:

| Tool | Purpose |
|---|---|
| `nvm` | Node.js version management |
| `fnm` | Fast Node.js version management |
| `pyenv` | Python version management |
| `asdf` | Multiple language and runtime versions |
| `mise` | Development runtime and tool version management |

For Node.js projects, a project can specify its expected version through configuration files such as `.nvmrc`.

Example:

```text
20
```

With NVM installed:

```zsh
nvm install
nvm use
node --version
```

# 🗁 Git Configuration

Configure Git identity and inspect the configuration:

```zsh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

git config --global init.defaultBranch main

git config --global --list
```

Generate an SSH key when required for remote Git hosting:

```zsh
ssh-keygen -t ed25519 -C "you@example.com"
```

Start the SSH agent and add the key:

```zsh
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

# 🗁 Local Development Services

Many applications require local services such as databases, caches, and web servers.

Homebrew can install services such as PostgreSQL and Redis:

```zsh
brew install postgresql@16
brew install redis
```

Start a service:

```zsh
brew services start postgresql@16
brew services start redis
```

List managed services:

```zsh
brew services list
```

Stop a service:

```zsh
brew services stop redis
```

# 🗁 Development Environment Troubleshooting

**Command not found**

Check whether the executable exists and whether its directory is included in `PATH`.

```zsh
command -v node
echo "$PATH"
```

**Incorrect runtime version**

Inspect the active version and check the project's version configuration.

```zsh
node --version
python3 --version
```

**Homebrew command not found**

Inspect the Homebrew installation and shell environment:

```zsh
command -v brew
brew --prefix
```

**Permission problems**

Inspect file ownership and permissions:

```zsh
ls -ld .
ls -l
```

Avoid using `sudo` indiscriminately with Homebrew or project package managers. Correct ownership and permissions instead.

**Port already in use**

Find the process listening on a port:

```zsh
lsof -i :3000
```

Terminate a process only after identifying it:

```zsh
kill PID
```

# 🗁 Development Environment Best Practices

* Keep development tools and runtimes updated.
* Use version managers when projects require different runtime versions.
* Maintain separate environments for unrelated projects.
* Store project-specific configuration in the project repository.
* Keep secrets outside source control.
* Use Git for source-code version management.
* Prefer project-local dependencies over unnecessary global installations.
* Document required tools and runtime versions in project documentation.
* Avoid unnecessary system-wide modifications.
* Back up important configuration files.

# 🗁 Summary

A well-organized macOS development environment combines system utilities, shell configuration, package managers, programming runtimes, project dependencies, and development services.

Understanding how these components interact makes it easier to maintain consistent project environments, diagnose configuration problems, and work efficiently across multiple development stacks.
