# Linux Environment

The Linux environment consists of environment variables, shell configuration, system settings, user preferences, runtime paths, and process-level configuration that determine how applications and commands operate.

Understanding Linux environment configuration is essential for software development, system administration, shell scripting, and DevOps.

This document covers Linux environment variables, shell startup files, user and system configuration, locale settings, environment management, and troubleshooting.

# 🗁 Understanding the Linux Environment

Linux processes receive an environment containing key-value pairs. These values influence application behavior and provide configuration information.

Common examples include:

| Variable | Purpose | Example |
|---|---|---|
| `HOME` | User's home directory | `/home/user` |
| `USER` | Current username | `developer` |
| `LOGNAME` | Login name | `developer` |
| `SHELL` | Configured login shell | `/bin/bash` |
| `PATH` | Executable search directories | `/usr/local/bin:/usr/bin:/bin` |
| `PWD` | Current working directory | `/home/user/project` |
| `OLDPWD` | Previous working directory | `/home/user` |
| `LANG` | Default locale | `en_US.UTF-8` |
| `LC_ALL` | Locale override | `C.UTF-8` |
| `TERM` | Terminal type | `xterm-256color` |
| `EDITOR` | Preferred command-line editor | `vim` |
| `VISUAL` | Preferred visual editor | `code --wait` |
| `TMPDIR` | Temporary directory override | `/tmp` |
| `XDG_CONFIG_HOME` | User configuration directory | `/home/user/.config` |
| `XDG_DATA_HOME` | User data directory | `/home/user/.local/share` |
| `XDG_CACHE_HOME` | User cache directory | `/home/user/.cache` |

Not every variable is guaranteed to exist in every Linux environment. Availability depends on the distribution, login mechanism, shell, desktop environment, and application.

# 🗁 Viewing the Current Environment

Display all exported environment variables:

```bash
printenv
```

Alternatively:

```bash
env
```

Display a specific variable:

```bash
printenv HOME
```

Read a variable using shell expansion:

```bash
echo "$PATH"
```

Display variable declarations in Bash:

```bash
declare -p
```

Display exported variables in Bash:

```bash
export -p
```

Display only selected variables:

```bash
printenv HOME USER SHELL PATH LANG
```

Avoid publishing complete environment output because it may contain credentials, access tokens, or other sensitive configuration.

# 🗁 Shell Variables and Environment Variables

Linux shells distinguish between ordinary shell variables and exported environment variables.

A shell variable exists in the current shell:

```bash
APP_NAME=my-application

echo "$APP_NAME"
```

A child process does not automatically inherit an unexported shell variable.

Example:

```bash
APP_NAME=my-application

bash -c 'echo "$APP_NAME"'
```

The child shell will normally print an empty value.

Export the variable:

```bash
export APP_NAME=my-application
```

Now child processes inherit it:

```bash
bash -c 'echo "$APP_NAME"'
```

Output:

```text
my-application
```

Export an existing shell variable:

```bash
APP_NAME=my-application
export APP_NAME
```

# 🗁 Temporary Environment Variables

Temporary variables are useful for testing, running applications with different configurations, and executing commands without permanently modifying the environment.

Set a variable for the current shell:

```bash
export APP_ENV=development
export APP_PORT=3000
```

Remove a variable:

```bash
unset APP_ENV
```

Set a variable for one command:

```bash
APP_ENV=testing npm test
```

Set multiple variables for one command:

```bash
APP_ENV=testing APP_PORT=3001 npm start
```

Use `env` to run a command with a modified environment:

```bash
env APP_ENV=production APP_PORT=8080 node server.js
```

Run a command with a clean environment:

```bash
env -i PATH=/usr/bin:/bin HOME="$HOME" bash
```

`env -i` removes inherited environment variables before applying the explicitly supplied values. This can affect commands that depend on other variables.

# 🗁 Persistent User Environment Variables

User-level environment variables are commonly configured through shell startup files.

The correct file depends on the shell and whether it is running as a login or interactive shell.

Common Bash files:

| File | Purpose |
|---|---|
| `~/.bash_profile` | Bash login-shell configuration |
| `~/.bash_login` | Alternative Bash login configuration |
| `~/.profile` | Common login-shell configuration |
| `~/.bashrc` | Bash interactive non-login configuration |

Common Zsh files:

| File | Purpose |
|---|---|
| `~/.zshenv` | Read by every Zsh invocation |
| `~/.zprofile` | Zsh login-shell configuration |
| `~/.zshrc` | Zsh interactive-shell configuration |
| `~/.zlogin` | Read at the end of Zsh login initialization |

For variables intended for interactive Bash terminals, `~/.bashrc` is a common location.

Edit the file:

```bash
nano ~/.bashrc
```

Add:

```bash
export APP_ENV=development
export APP_PORT=3000
export EDITOR=nano
```

Reload the configuration:

```bash
source ~/.bashrc
```

Verify:

```bash
printenv APP_ENV
printenv APP_PORT
```

For Zsh:

```bash
nano ~/.zshrc
```

Add:

```bash
export APP_ENV=development
export APP_PORT=3000
```

Reload:

```bash
source ~/.zshrc
```

Avoid placing interactive commands or expensive initialization logic in files that are loaded by non-interactive shells.

# 🗁 Login Shells and Interactive Shells

Shell startup behavior determines which configuration files are loaded.

A login shell initializes the user's login session. An interactive shell provides a command-line interface for direct user interaction.

A shell can be both login and interactive.

Typical Bash startup behavior:

| Shell Type | Startup Files |
|---|---|
| Interactive login | `/etc/profile`, then the first available user file among `~/.bash_profile`, `~/.bash_login`, and `~/.profile` |
| Interactive non-login | `~/.bashrc` |
| Non-interactive | File specified by `BASH_ENV`, if set |

A common configuration pattern is to load `.bashrc` from `.bash_profile`:

```bash
if [ -f "$HOME/.bashrc" ]; then
    . "$HOME/.bashrc"
fi
```

This allows interactive Bash configuration to be reused in login sessions.

The exact startup behavior may vary when distributions provide additional shell configuration.

# 🗁 System-Wide Environment Configuration

System-wide environment configuration can provide values to multiple users.

Common configuration locations include:

| File or Directory | Purpose |
|---|---|
| `/etc/environment` | System-wide environment assignments on many distributions |
| `/etc/profile` | System-wide login-shell configuration |
| `/etc/profile.d/` | Additional login-shell configuration scripts |
| `/etc/bash.bashrc` | System-wide interactive Bash configuration on distributions that use it |
| `/etc/security/pam_env.conf` | PAM environment configuration |
| `/etc/environment.d/` | Environment configuration supported by systemd components |

**Configuring `/etc/environment`**

Edit the file:

```bash
sudo nano /etc/environment
```

Example:

```text
APP_ENV=production
APP_PORT=8080
JAVA_HOME=/usr/lib/jvm/default-java
```

The file uses assignment syntax rather than shell scripting syntax.

Do not write shell commands such as:

```bash
export APP_ENV=production
```

inside `/etc/environment`.

Changes generally become available to new login sessions after the relevant environment initialization occurs.

**Using `/etc/profile.d/`**

Create a custom shell configuration file:

```bash
sudo nano /etc/profile.d/application.sh
```

Add:

```bash
export APP_ENV=production
export APP_PORT=8080
```

Set appropriate permissions:

```bash
sudo chmod 644 /etc/profile.d/application.sh
```

This mechanism is commonly used for system-wide login-shell configuration. It does not guarantee that every service or non-login process receives these values.

# 🗁 PATH Configuration on Linux

`PATH` contains directories searched for executable commands.

Display PATH:

```bash
echo "$PATH"
```

Display entries separately:

```bash
printf '%s\n' "$PATH" | tr ':' '\n'
```

Add a directory for the current shell:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Add multiple directories:

```bash
export PATH="$HOME/.local/bin:$HOME/bin:$PATH"
```

Make the configuration persistent in Bash:

```bash
nano ~/.bashrc
```

Add:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Reload:

```bash
source ~/.bashrc
```

Verify executable resolution:

```bash
command -v python3
command -v node
command -v git
```

See `02-path.md` for detailed PATH management.

# 🗁 XDG Base Directory Specification

Linux desktop applications commonly follow the XDG Base Directory Specification to organize user-specific configuration, data, and cache files.

Important variables:

| Variable | Default Location | Purpose |
|---|---|---|
| `XDG_CONFIG_HOME` | `~/.config` | User configuration files |
| `XDG_DATA_HOME` | `~/.local/share` | User application data |
| `XDG_CACHE_HOME` | `~/.cache` | Non-essential cached data |
| `XDG_STATE_HOME` | `~/.local/state` | Persistent application state |
| `XDG_RUNTIME_DIR` | Session-specific runtime directory | Runtime files and sockets |
| `XDG_CONFIG_DIRS` | `/etc/xdg` | System-wide configuration search paths |
| `XDG_DATA_DIRS` | `/usr/local/share:/usr/share` | System-wide data search paths |

Inspect these variables:

```bash
printenv XDG_CONFIG_HOME
printenv XDG_DATA_HOME
printenv XDG_CACHE_HOME
printenv XDG_STATE_HOME
printenv XDG_RUNTIME_DIR
```

Create the default user directories:

```bash
mkdir -p ~/.config
mkdir -p ~/.local/share
mkdir -p ~/.cache
mkdir -p ~/.local/state
```

Applications should respect the relevant XDG variables when storing user-specific files.

# 🗁 Locale Configuration

Locale settings control language, character encoding, date formatting, numeric formatting, and other regional behavior.

Common locale variables:

| Variable | Purpose |
|---|---|
| `LANG` | Default locale |
| `LC_ALL` | Overrides all locale categories |
| `LC_CTYPE` | Character classification and encoding |
| `LC_TIME` | Date and time formatting |
| `LC_NUMERIC` | Numeric formatting |
| `LC_MONETARY` | Currency formatting |
| `LC_MESSAGES` | Language used for messages |

Display the active locale configuration:

```bash
locale
```

Display available locales:

```bash
locale -a
```

Set a locale temporarily:

```bash
export LANG=en_US.UTF-8
```

Override all locale categories temporarily:

```bash
export LC_ALL=C
```

`LC_ALL` overrides other locale settings and is generally not recommended as a permanent user configuration unless there is a specific requirement.

On Debian and Ubuntu, locale generation may be managed using:

```bash
sudo dpkg-reconfigure locales
```

On systems using `localectl`:

```bash
localectl status
```

Set the system locale where supported:

```bash
sudo localectl set-locale LANG=en_US.UTF-8
```

Available locales and administration commands vary by distribution.

# 🗁 Time Zone Configuration

The `TZ` environment variable can override the time zone used by a process.

Set the time zone for the current shell and child processes:

```bash
export TZ=UTC
```

Another example:

```bash
export TZ=Asia/Dhaka
```

Check the current system time:

```bash
date
```

Check the configured system time zone:

```bash
timedatectl
```

List available time zones:

```bash
timedatectl list-timezones
```

Set the system time zone:

```bash
sudo timedatectl set-timezone Asia/Dhaka
```

The system time zone and the process-specific `TZ` variable are separate configuration mechanisms.

# 🗁 Default Editor Configuration

Linux command-line applications often use `EDITOR` or `VISUAL` to determine which editor to launch.

Set the preferred editor temporarily:

```bash
export EDITOR=nano
export VISUAL=nano
```

Use Vim:

```bash
export EDITOR=vim
export VISUAL=vim
```

Make the setting persistent by adding it to the appropriate shell startup file.

Example:

```bash
echo 'export EDITOR=nano' >> ~/.bashrc
echo 'export VISUAL=nano' >> ~/.bashrc
```

Reload:

```bash
source ~/.bashrc
```

Some applications use their own editor settings and may ignore these variables.

# 🗁 Temporary Directory Configuration

Linux applications commonly use `/tmp` for temporary files.

The `TMPDIR` variable can specify an alternative temporary directory for applications that respect it.

Check the current value:

```bash
printenv TMPDIR
```

Create a temporary directory:

```bash
mkdir -p "$HOME/tmp"
chmod 700 "$HOME/tmp"
```

Use it for the current shell session:

```bash
export TMPDIR="$HOME/tmp"
```

Verify:

```bash
echo "$TMPDIR"
```

Not every application uses `TMPDIR`. Some applications use fixed locations or other configuration mechanisms.

# 🗁 Environment Variables for System Services

System services do not necessarily inherit the same environment as an interactive user's terminal.

A service started by systemd typically receives an environment defined by systemd and its service configuration.

Inspect a service:

```bash
systemctl cat application.service
```

Configure variables through a systemd service override:

```bash
sudo systemctl edit application.service
```

Add:

```ini
[Service]
Environment="APP_ENV=production"
Environment="APP_PORT=8080"
```

Alternatively, use an environment file:

```ini
[Service]
EnvironmentFile=/etc/application/application.env
```

Create the environment file:

```bash
sudo mkdir -p /etc/application
sudo nano /etc/application/application.env
```

Example contents:

```text
APP_ENV=production
APP_PORT=8080
LOG_LEVEL=info
```

Protect the file if it contains sensitive configuration:

```bash
sudo chmod 600 /etc/application/application.env
sudo chown root:root /etc/application/application.env
```

Reload systemd configuration:

```bash
sudo systemctl daemon-reload
```

Restart the service:

```bash
sudo systemctl restart application.service
```

Check its status:

```bash
systemctl status application.service
```

Inspect service logs:

```bash
journalctl -u application.service
```

Systemd environment files have their own parsing rules and are not general-purpose shell scripts. Do not assume that shell variable expansion or commands work inside them.

# 🗁 Environment Variables in Desktop Sessions

Linux desktop environments may initialize variables through display managers, session managers, PAM, systemd user services, and desktop-specific configuration.

Inspect the current graphical session:

```bash
printenv DISPLAY
printenv WAYLAND_DISPLAY
printenv XDG_SESSION_TYPE
printenv XDG_CURRENT_DESKTOP
```

Common variables:

| Variable | Purpose |
|---|---|
| `DISPLAY` | X11 display connection |
| `WAYLAND_DISPLAY` | Wayland display socket |
| `XDG_SESSION_TYPE` | Session type, such as `x11` or `wayland` |
| `XDG_CURRENT_DESKTOP` | Current desktop environment |
| `DBUS_SESSION_BUS_ADDRESS` | D-Bus session address |
| `DESKTOP_SESSION` | Desktop session identifier on some systems |

These variables depend on the graphical environment and may not exist in SSH sessions or headless systems.

# 🗁 Managing User Services and Environment

On systemd-based distributions, user services may receive environment variables from the systemd user manager.

Inspect the user manager environment:

```bash
systemctl --user show-environment
```

Set a variable for the user manager:

```bash
systemctl --user set-environment APP_ENV=development
```

Remove a variable:

```bash
systemctl --user unset-environment APP_ENV
```

Import selected variables from the current shell:

```bash
systemctl --user import-environment APP_ENV PATH
```

These commands affect the systemd user manager environment and can influence subsequently started user services. They do not retroactively change the environment of already-running services.

# 🗁 Linux Environment for Development Tools

Development tools frequently rely on environment variables.

**Java**

```bash
export JAVA_HOME="/path/to/jdk"
export PATH="$JAVA_HOME/bin:$PATH"
```

Verify:

```bash
java -version
javac -version
echo "$JAVA_HOME"
```

**Node.js**

```bash
node --version
npm --version
```

Inspect the executable:

```bash
command -v node
```

**Python**

```bash
python3 --version
python3 -m pip --version
```

Inspect the executable:

```bash
command -v python3
```

**Go**

```bash
go version
go env
```

Common Go-related variables include:

| Variable | Purpose |
|---|---|
| `GOROOT` | Go installation directory |
| `GOPATH` | Go workspace directory |
| `GOBIN` | Directory for installed Go executables |

Modern Go installations often determine `GOROOT` automatically. Avoid setting it unnecessarily unless the installation requires it.

Add the Go binary directory to PATH when needed:

```bash
export PATH="$HOME/go/bin:$PATH"
```

**Rust**

Rust's installer commonly configures:

```bash
export PATH="$HOME/.cargo/bin:$PATH"
```

Verify:

```bash
rustc --version
cargo --version
```

# 🗁 Environment Variables in Shell Scripts

Shell scripts can read environment variables and use them to control application behavior.

Example:

```bash
#!/usr/bin/env bash

APP_ENV="${APP_ENV:-development}"
APP_PORT="${APP_PORT:-3000}"

echo "Environment: $APP_ENV"
echo "Port: $APP_PORT"
```

Run the script:

```bash
chmod +x app.sh
./app.sh
```

Override configuration for one execution:

```bash
APP_ENV=production APP_PORT=8080 ./app.sh
```

Validate required configuration:

```bash
#!/usr/bin/env bash

set -euo pipefail

: "${DATABASE_HOST:?DATABASE_HOST is required}"
: "${DATABASE_NAME:?DATABASE_NAME is required}"

echo "Database configuration is available."
```

The `:?` expansion causes the script to exit with an error if the variable is unset or empty.

# 🗁 Environment Variables and SSH

SSH sessions may receive environment variables through login initialization or explicitly configured SSH behavior.

Display variables after connecting:

```bash
ssh user@example.com
printenv
```

Forward a selected variable using SSH's `SendEnv` and server-side `AcceptEnv` configuration when supported.

Client configuration example:

```sshconfig
Host example-server
    HostName example.com
    User developer
    SendEnv APP_ENV
```

The SSH server must allow the variable through its `AcceptEnv` configuration.

For example, server configuration may contain:

```text
AcceptEnv APP_ENV
```

SSH environment forwarding should be restricted to the variables that are actually needed. Do not forward sensitive local environment variables indiscriminately.

# 🗁 Inspecting Process Environments

Linux exposes process information through the `/proc` filesystem on systems where it is available.

Inspect a process environment:

```bash
tr '\0' '\n' < /proc/PID/environ
```

Replace `PID` with the process ID.

Find a process ID:

```bash
pgrep -a application
```

Inspect the current shell process:

```bash
tr '\0' '\n' < /proc/$$/environ
```

Access to another process's environment may be restricted by permissions, security settings, namespaces, or kernel configuration.

Environment output can contain secrets. Avoid sharing it without reviewing and redacting sensitive values.

# 🗁 Troubleshooting Linux Environment Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| Variable is empty | Variable is unset or not exported | Define and export it |
| Variable works in terminal but not in service | Service has a different environment | Configure the systemd service environment |
| PATH changes do not apply | Wrong shell startup file was edited | Identify the active shell and startup mode |
| Command not found | Executable directory is missing from PATH | Add the directory and verify command lookup |
| Configuration is not loaded | Shell configuration file was not sourced | Reload the appropriate file or start a new session |
| Locale is incorrect | Missing locale or conflicting locale variables | Check `locale` and configure a supported locale |
| Application uses wrong time zone | Process-specific `TZ` or system time zone differs | Inspect both configurations |
| GUI application cannot access display | Display session variables are unavailable | Launch within the correct graphical session |
| User service has old values | User manager or service inherited an earlier environment | Update the manager environment and restart the service |
| Environment differs over SSH | SSH login initialization differs from local shell initialization | Inspect SSH and login-shell configuration |

# 🗁 Linux Environment Best Practices

* Use the correct shell startup file for the intended configuration scope.
* Keep user-specific settings in the user's home directory.
* Use system-wide configuration only when necessary.
* Avoid duplicating PATH entries.
* Preserve existing PATH values when adding directories.
* Keep shell startup files readable and organized.
* Avoid expensive operations in frequently loaded startup files.
* Use descriptive environment variable names.
* Store sensitive credentials in dedicated secret-management systems.
* Avoid exposing environment values in logs or diagnostic output.
* Configure systemd services explicitly instead of relying on interactive shell configuration.
* Use XDG directories for application configuration, data, and cache.
* Validate required environment variables before starting applications.
* Restart affected processes after changing their inherited environment.

# 🗁 Quick Reference

| Task | Command |
|---|---|
| Display all exported variables | `printenv` |
| Display one variable | `printenv HOME` |
| Display PATH | `echo "$PATH"` |
| Export a variable | `export APP_ENV=development` |
| Remove a variable | `unset APP_ENV` |
| Set variable for one command | `APP_ENV=test command` |
| Reload Bash configuration | `source ~/.bashrc` |
| Edit Bash configuration | `nano ~/.bashrc` |
| Edit Zsh configuration | `nano ~/.zshrc` |
| Display active locale | `locale` |
| Display system time zone | `timedatectl` |
| Display login shell | `echo "$SHELL"` |
| Display command location | `command -v git` |
| Inspect user manager environment | `systemctl --user show-environment` |
| Inspect service configuration | `systemctl cat application.service` |
