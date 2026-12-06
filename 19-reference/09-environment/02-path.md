# PATH Environment Variable

The `PATH` environment variable defines a list of directories that the operating system or command interpreter searches when locating executable programs.

It allows users and applications to run commands without specifying the complete filesystem path to each executable.

For example, instead of running:

```bash
/usr/bin/python3 --version
```

You can run:

```bash
python3 --version
```

provided that `/usr/bin` is included in the current process's `PATH`.

# 🗁 What Is PATH?

`PATH` is an environment variable containing multiple directory paths.

When a command is entered without an explicit directory component, the command interpreter searches the directories listed in `PATH` to locate the executable.

Linux and macOS use a colon (`:`) as the directory separator.

Example:

```bash
/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
```

Windows uses a semicolon (`;`) as the directory separator.

Example:

```text
C:\Windows\System32;C:\Windows;C:\Program Files\nodejs\
```

The exact directories depend on the operating system, installed software, and user configuration.

# 🗁 How PATH Works

When a command is executed, the shell or command interpreter resolves it according to its command lookup rules.

For a typical external executable:

1. The user enters a command.
2. The shell checks whether the command is an alias, function, builtin, or another shell-defined command.
3. If external executable lookup is required, the shell searches directories in `PATH`.
4. The first suitable executable found is selected according to the shell and operating-system rules.
5. The executable is launched.

```mermaid
flowchart TD
    A["User enters command"] --> B["Shell receives command"]
    B --> C{"Shell alias, function, or builtin?"}
    C -->|Yes| D["Execute shell-defined command"]
    C -->|No| E["Search PATH directories"]
    E --> F{"Executable found?"}
    F -->|Yes| G["Execute program"]
    F -->|No| H["Command not found"]
```

The precise lookup behavior varies between shells and operating systems. Some shells also cache executable locations.

# 🗁 Viewing PATH

**Linux and macOS**

Display PATH:

```bash
echo "$PATH"
```

Display each directory on a separate line:

```bash
printf '%s\n' "$PATH" | tr ':' '\n'
```

Use `printenv`:

```bash
printenv PATH
```

Inspect PATH with shell quoting:

```bash
declare -p PATH
```

The `declare` command is specific to Bash.

**Windows Command Prompt**

```cmd
echo %PATH%
```

Display individual entries:

```cmd
echo %PATH:;=&echo.%
```

**Windows PowerShell**

```powershell
$env:PATH
```

Display each entry separately:

```powershell
$env:PATH -split ';'
```

Inspect persistent user and machine PATH values:

```powershell
[Environment]::GetEnvironmentVariable(
    "Path",
    "User"
)

[Environment]::GetEnvironmentVariable(
    "Path",
    "Machine"
)
```

The process-level PATH may contain a combined value derived from persistent user and machine settings.

# 🗁 Checking Whether a Command Exists

Before modifying PATH, check whether the required executable is already discoverable.

**Linux and macOS**

Use `command -v`:

```bash
command -v python3
command -v git
command -v node
```

Use `which` when available:

```bash
which python3
```

Inspect all matching executable locations with `type -a`:

```bash
type -a python3
```

**Windows Command Prompt**

```cmd
where python
where git
where node
```

**Windows PowerShell**

```powershell
Get-Command python
Get-Command git
Get-Command node
```

Find the executable path:

```powershell
(Get-Command python).Source
```

`Get-Command` can also identify aliases, functions, and cmdlets, not only executable files.

# 🗁 Adding Directories to PATH

A directory can be added to PATH so its executables can be discovered by command lookup.

**Linux and macOS**

Add a directory to the beginning of PATH for the current shell:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Add a directory to the end:

```bash
export PATH="$PATH:$HOME/custom-bin"
```

Verify the change:

```bash
echo "$PATH"
```

Check whether a command is now discoverable:

```bash
command -v my-command
```

**Windows PowerShell**

Add a directory to the current process PATH:

```powershell
$env:PATH = "$HOME\custom-bin;$env:PATH"
```

Add a directory to the end:

```powershell
$env:PATH = "$env:PATH;$HOME\custom-bin"
```

Verify:

```powershell
$env:PATH -split ';'
```

**Windows Command Prompt**

Add a directory to the current Command Prompt session:

```cmd
set PATH=C:\Tools;%PATH%
```

Add a directory to the end:

```cmd
set PATH=%PATH%;C:\Tools
```

These changes affect the current process and its child processes. They do not permanently modify the user's PATH configuration.

# 🗁 Persistent PATH Configuration on Linux

On Linux, PATH configuration is commonly managed through shell startup files.

For Bash, edit:

```bash
nano ~/.bashrc
```

Add:

```bash
export PATH="$HOME/.local/bin:$PATH"
export PATH="$HOME/custom-bin:$PATH"
```

Reload the configuration:

```bash
source ~/.bashrc
```

For Zsh, edit:

```bash
nano ~/.zshrc
```

Add:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Reload:

```bash
source ~/.zshrc
```

For login-shell configuration, Bash may use `~/.bash_profile` or `~/.profile`, while Zsh commonly uses `~/.zprofile`.

The exact startup file depends on whether the shell is interactive, a login shell, or both.

**System-wide PATH configuration**

System administrators can configure PATH for multiple users.

Common locations include:

| File or Directory | Purpose |
|---|---|
| `/etc/environment` | System-wide environment assignments on many Linux distributions |
| `/etc/profile` | System-wide login-shell configuration |
| `/etc/profile.d/` | Additional shell configuration scripts |
| `/etc/bash.bashrc` | System-wide Bash interactive configuration on distributions that use it |

Example for `/etc/environment`:

```text
PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
```

Do not use shell commands such as `export` inside `/etc/environment`. It uses environment assignment syntax rather than shell-script syntax.

Changes to system-wide configuration may require a new login session or service restart.

# 🗁 Persistent PATH Configuration on Windows

Windows supports user-level and machine-level PATH configuration.

**Using the Environment Variables interface**

1. Open the Start menu.
2. Search for `Environment Variables`.
3. Select **Edit the system environment variables**.
4. Open the **Advanced** tab.
5. Select **Environment Variables**.
6. Find `Path` under User variables or System variables.
7. Select **Edit**.
8. Add the required directory as a separate entry.
9. Confirm the changes.
10. Open a new terminal to verify the configuration.

<text> </text>

**Using PowerShell**

Add a directory to the user-level PATH:

```powershell
$userPath = [Environment]::GetEnvironmentVariable(
    "Path",
    "User"
)

$newPath = "$HOME\custom-bin"

$entries = @(
    $userPath -split ';' |
    Where-Object { $_ }
)

if ($entries -notcontains $newPath) {
    $updatedPath = (@($entries) + $newPath) -join ';'

    [Environment]::SetEnvironmentVariable(
        "Path",
        $updatedPath,
        "User"
    )
}
```

Read the updated user PATH:

```powershell
[Environment]::GetEnvironmentVariable(
    "Path",
    "User"
)
```

For machine-level PATH modification, an elevated PowerShell session is required. Preserve existing entries and avoid replacing the complete machine PATH accidentally.

**Using the Windows Settings interface is generally safer** for routine modifications because it provides separate entries and reduces the risk of overwriting existing configuration.

# 🗁 PATH Ordering and Priority

PATH entries are generally searched in their configured order.

When multiple directories contain executables with the same name, the earlier matching entry can determine which executable is selected.

Example:

```bash
export PATH="$HOME/custom-bin:/usr/bin:/bin"
```

If both `$HOME/custom-bin` and `/usr/bin` contain an executable named `python3`, the shell may select the one in `$HOME/custom-bin`.

Check the selected executable:

```bash
command -v python3
```

Inspect all matching locations:

```bash
type -a python3
```

On Windows, command resolution also considers command extensions and other command-search rules. Use `where` or `Get-Command` to inspect the selected command.

# 🗁 Removing Directories from PATH

Removing an unnecessary or incorrect directory can prevent command conflicts.

**Linux and macOS**

For a temporary change, rebuild PATH without a specific entry:

```bash
REMOVE_DIR="$HOME/old-bin"

NEW_PATH=""

IFS=: read -r -a PATH_ENTRIES <<< "$PATH"

for entry in "${PATH_ENTRIES[@]}"; do
    if [[ "$entry" != "$REMOVE_DIR" ]]; then
        if [[ -n "$NEW_PATH" ]]; then
            NEW_PATH="$NEW_PATH:"
        fi

        NEW_PATH="$NEW_PATH$entry"
    fi
done

export PATH="$NEW_PATH"
```

This example uses Bash syntax.

For a permanent change, edit the relevant shell startup file and remove the corresponding PATH assignment.

**Windows PowerShell**

Remove a specific directory from the current process PATH:

```powershell
$removePath = "C:\Tools\Old"

$env:PATH = (
    $env:PATH -split ';' |
    Where-Object { $_ -ne $removePath }
) -join ';'
```

For persistent configuration, edit the user or machine PATH through the Environment Variables interface or an appropriate PowerShell script.

# 🗁 Creating PATH Entries for Development Tools

Many development tools require their installation directories to be included in PATH.

Examples:

| Tool | Common Executable Directory |
|---|---|
| Git | `C:\Program Files\Git\cmd` |
| Node.js | `C:\Program Files\nodejs` |
| Python | Python installation directory |
| Java | `$JAVA_HOME/bin` |
| Composer | Composer executable directory |
| Go | `$HOME/go/bin` |
| Rust | `$HOME/.cargo/bin` |
| User-installed Linux binaries | `$HOME/.local/bin` |

Installation paths vary depending on the installation method and operating system.

**Java**

Linux and macOS:

```bash
export JAVA_HOME="/path/to/jdk"
export PATH="$JAVA_HOME/bin:$PATH"
```

Windows PowerShell:

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk"
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"
```

Verify:

```bash
java -version
javac -version
```

**Node.js**

Verify the executable:

```bash
node --version
npm --version
```

Locate Node.js:

```bash
command -v node
```

On Windows:

```cmd
where node
```

**Python**

Verify Python:

```bash
python --version
```

On systems using Python 3:

```bash
python3 --version
```

Locate the executable:

```bash
command -v python3
```

On Windows:

```cmd
where python
```

# 🗁 PATH in Docker Containers

Docker containers have their own process environments and filesystem contexts.

Inspect PATH inside a container:

```bash
docker run --rm alpine sh -c 'echo "$PATH"'
```

Set PATH in a Dockerfile:

```dockerfile
FROM alpine:latest

ENV PATH="/app/bin:${PATH}"

WORKDIR /app
```

Create a custom executable directory:

```dockerfile
FROM alpine:latest

RUN mkdir -p /app/bin

COPY scripts/ /app/bin/

ENV PATH="/app/bin:${PATH}"

CMD ["my-command"]
```

The directory must exist and contain executable files for command lookup to succeed.

Inspect PATH in a running container:

```bash
docker exec container_name printenv PATH
```

# 🗁 PATH in CI/CD Pipelines

CI/CD systems frequently modify PATH to make build tools and installed executables available to pipeline steps.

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

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Add custom directory to PATH
        run: echo "$HOME/.local/bin" >> "$GITHUB_PATH"

      - name: Verify command availability
        run: |
          echo "$PATH"
          command -v python3
```

GitHub Actions uses the `GITHUB_PATH` mechanism to add directories to PATH for subsequent workflow steps.

The change is not automatically applied to commands that have already started in an earlier step.

# 🗁 Command Lookup and PATH Caching

Some shells cache the location of previously discovered executables.

For example, Bash may remember the location of a command.

Display Bash's command hash table:

```bash
hash
```

Clear the command hash table:

```bash
hash -r
```

After modifying PATH or replacing an executable, clearing the hash table can help resolve stale command locations.

For Zsh, use:

```zsh
rehash
```

This forces Zsh to refresh its command lookup cache.

# 🗁 Common PATH Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| `command not found` | Executable directory is missing from PATH | Add the correct directory |
| Wrong executable runs | Another directory has higher search priority | Check PATH ordering |
| Works in one terminal but not another | Different shell startup configurations | Compare shell environments |
| Works after installation but fails after restart | PATH change was temporary | Configure persistent PATH |
| Windows command unavailable | New terminal has not inherited updated settings | Open a new terminal |
| Application cannot find a binary | Service has a different environment from the interactive user | Configure the service environment |
| Duplicate executable versions | Multiple installations exist | Inspect command lookup results |
| PATH contains invalid entries | Incorrect separators or malformed paths | Review PATH syntax |
| Command resolves to an unexpected alias or function | Shell-defined command overrides executable lookup | Inspect with `type` or `Get-Command` |

# 🗁 PATH Security Considerations

PATH configuration directly influences which executable may run when a command is invoked without an explicit path.

Incorrect PATH configuration can introduce security risks.

Recommended practices:

* Avoid adding untrusted directories to PATH.
* Do not place writable shared directories before trusted system directories.
* Use absolute executable paths in security-sensitive automation where appropriate.
* Review PATH entries before running administrative commands.
* Avoid empty PATH entries and unintended current-directory lookup behavior.
* Keep system executable directories intact.
* Avoid unnecessary duplicate entries.
* Restrict write permissions on executable directories.
* Review service-specific PATH configuration.
* Verify which executable is selected before running critical commands.

An attacker who can place a malicious executable in a higher-priority PATH directory may influence command execution.

# 🗁 PATH Best Practices

* Add only directories that contain trusted executables.
* Preserve existing PATH entries when adding new directories.
* Prefer user-level PATH modifications for personal development tools.
* Use system-level PATH only when multiple users need access.
* Keep PATH entries organized and avoid unnecessary duplicates.
* Use shell-specific startup files appropriately.
* Restart applications and services after persistent configuration changes.
* Check executable resolution with `command -v`, `where`, or `Get-Command`.
* Avoid hardcoding machine-specific paths in shared scripts.
* Document required PATH entries for development projects.

# 🗁 Quick Reference

| Task | Linux / macOS | Windows CMD | PowerShell |
|---|---|---|---|
| Display PATH | `echo "$PATH"` | `echo %PATH%` | `$env:PATH` |
| List entries | `tr ':' '\n' <<< "$PATH"` | `echo %PATH%` | `$env:PATH -split ';'` |
| Add temporarily | `export PATH="$HOME/bin:$PATH"` | `set PATH=C:\Tools;%PATH%` | `$env:PATH = "$HOME\bin;$env:PATH"` |
| Find executable | `command -v git` | `where git` | `Get-Command git` |
| Inspect matches | `type -a git` | `where git` | `Get-Command git -All` |
| Remove temporary entry | Rebuild PATH | Rebuild PATH | Rebuild PATH |
