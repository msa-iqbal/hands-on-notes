# sudo — Execute Commands with Administrative Privileges

The `sudo` command allows authorized users to execute commands with the privileges of another user, usually the root administrator.

In Linux, ordinary users operate with restricted permissions. Administrative operations such as installing packages, modifying system configuration, managing services, and changing protected files require elevated privileges.

Instead of logging in directly as root, administrators commonly use `sudo` to execute individual commands with elevated permissions.

Understanding `sudo` is essential for:

* Linux system administration.
* Managing users and groups.
* Installing and removing software.
* Managing services.
* Configuring system files.
* Securing administrative access.
* Managing privileges through sudoers policies.

# 🗁 Understand sudo

The word `sudo` is commonly expanded as *superuser do*.

Its primary purpose is to execute a command with elevated privileges.

Basic syntax:

```bash
sudo COMMAND
```

Example:

```bash
sudo apt update
```

This executes the package index update with administrative privileges.

Another example:

```bash
sudo systemctl restart nginx
```

This restarts the Nginx service using elevated privileges.

Without `sudo`, an ordinary user may receive a permission error when attempting these operations.

# 🗁 Understand Root and sudo

Linux has a special administrative account called `root`.

The root account has user ID `0` and normally has unrestricted access to system resources.

Compare the two approaches:

| Feature | Root account | sudo |
|---|---|---|
| Administrative identity | Root | Usually the invoking user authenticated for privilege elevation |
| Command execution | Direct | Individual commands |
| Access control | Root account credentials | Sudoers policy |
| Accountability | Depends on logging | Can record invoking user and command |
| Recommended usage | Specialized administration | Routine administrative operations |

Example of checking the current user:

```bash
whoami
```

Example output:

```text
developer
```

Run a command with elevated privileges:

```bash
sudo whoami
```

Example output:

```text
root
```

The command runs with root privileges, but the current interactive shell remains the original user's shell.

# 🗁 Check sudo Installation

Most mainstream Linux distributions include sudo or provide it through their package manager.

Check whether it is installed:

```bash
sudo --version
```

Locate the executable:

```bash
command -v sudo
```

Example output:

```text
/usr/bin/sudo
```

On Ubuntu, sudo is commonly installed by default.

If sudo is missing and you have access to the root account, install it using the distribution's package manager:

```bash
apt update
apt install sudo
```

On Debian-based systems, the root account may be used for this initial installation.

# 🗁 Execute Commands with sudo

Place `sudo` before the command that requires elevated privileges.

Update package information:

```bash
sudo apt update
```

Install a package:

```bash
sudo apt install nginx
```

Edit a protected configuration file:

```bash
sudo nano /etc/hosts
```

Restart a service:

```bash
sudo systemctl restart nginx
```

Inspect system logs:

```bash
sudo journalctl -u nginx
```

The elevated privileges apply to the command launched through sudo, not automatically to every subsequent command in the original shell.

# 🗁 Understand sudo Authentication

When a user executes a sudo command, sudo may request authentication.

Example:

```bash
sudo apt update
```

Prompt:

```text
[sudo] password for developer:
```

Enter the password of the invoking user.

Important details:

* The password is normally the invoking user's password, not the root password.
* Password characters are not displayed while typing.
* Sudo may temporarily cache successful authentication.
* Authentication behavior is controlled by sudoers policy.
* Some commands may be configured to run without a password.

The authentication timestamp can allow subsequent commands to run without another password prompt for a configured period.

# 🗁 Understand sudo User Authorization

Not every Linux user is automatically authorized to use sudo.

On Ubuntu, users are commonly granted administrative access through the `sudo` group.

Check the current user's groups:

```bash
groups
```

Alternatively:

```bash
id
```

Example:

```text
uid=1000(developer) gid=1000(developer) groups=1000(developer),27(sudo)
```

The `sudo` group membership commonly grants administrative command execution through the default Ubuntu sudoers configuration.

Inspect group membership for another user:

```bash
groups developer
```

# 🗁 Add a User to the sudo Group

On Ubuntu, add an existing user to the sudo group:

```bash
sudo usermod -aG sudo developer
```

Explanation:

* `usermod` modifies an existing user account.
* `-a` appends supplementary group membership.
* `-G` specifies supplementary groups.
* `sudo` is the target group.
* `developer` is the username.

Verify:

```bash
groups developer
```

The user generally needs to start a new login session for the updated group membership to take effect in that session.

Check the effective group list in a new session:

```bash
id developer
```

**Important:** Use `-aG` rather than `-G` alone when adding a supplementary group. Without `-a`, existing supplementary group memberships may be replaced.

# 🗁 Remove a User from the sudo Group

On Ubuntu, remove a user from the sudo group:

```bash
sudo gpasswd -d developer sudo
```

Verify:

```bash
groups developer
```

Removing a user from the group does not necessarily remove every possible administrative permission.

The user might still have access through:

* Another authorized group.
* A specific sudoers rule.
* A directly assigned sudoers configuration.
* Another privilege-escalation mechanism.

Inspect the applicable sudoers configuration when reviewing administrative access.

# 🗁 Execute Commands as Another User

Use `sudo -u` to execute a command as a specified user.

Syntax:

```bash
sudo -u USER COMMAND
```

Example:

```bash
sudo -u www-data whoami
```

Expected output:

```text
www-data
```

Run a command as another user:

```bash
sudo -u postgres psql
```

This starts the PostgreSQL command-line client under the `postgres` account.

The invoking user must be authorized to run commands as that target user.

# 🗁 Execute Commands as Root Explicitly

The `-u` option can specify root:

```bash
sudo -u root whoami
```

Expected output:

```text
root
```

This is generally equivalent in purpose to:

```bash
sudo whoami
```

For routine administration, the simpler form is usually sufficient.

# 🗁 Open a Root Shell with sudo

Sometimes multiple administrative commands need to be executed.

Use:

```bash
sudo -i
```

This starts a root login shell.

Check:

```bash
whoami
```

Expected output:

```text
root
```

The shell remains privileged until you exit:

```bash
exit
```

Another option is:

```bash
sudo -s
```

This starts a shell with elevated privileges while preserving more of the invoking user's environment.

The two commands differ in how they initialize the shell environment.

Use individual `sudo` commands when possible. A persistent root shell increases the chance of accidentally executing an administrative operation.

# 🗁 Understand Important sudo Options

| Option | Purpose |
|---|---|
| `-u USER` | Execute as another user |
| `-g GROUP` | Execute with a specified primary group |
| `-i` | Start a login shell |
| `-s` | Start a shell |
| `-k` | Invalidate cached authentication |
| `-K` | Remove the cached authentication timestamp |
| `-v` | Validate or refresh authentication |
| `-l` | List allowed commands |
| `-n` | Non-interactive execution |
| `-E` | Preserve the environment, subject to policy |
| `-H` | Set HOME to the target user's home directory |

Examples:

Invalidate cached authentication:

```bash
sudo -k
```

Force a fresh authentication check:

```bash
sudo -v
```

List authorized commands:

```bash
sudo -l
```

Run without prompting:

```bash
sudo -n apt update
```

If authentication is required and cannot be completed non-interactively, the command fails.

# 🗁 Inspect sudo Permissions

Use:

```bash
sudo -l
```

This displays the commands the current user is allowed to execute through sudo.

For a more detailed policy inspection:

```bash
sudo -ll
```

An administrator can inspect another user's sudo permissions:

```bash
sudo -l -U developer
```

The administrator must have sufficient authorization to inspect that user's policy.

This is useful when troubleshooting why a user can execute some administrative commands but not others.

# 🗁 Understand the sudoers File

The sudoers configuration defines who can use sudo, which commands they can execute, and under what conditions.

The primary configuration file is:

```text
/etc/sudoers
```

Additional configuration files may be stored in:

```text
/etc/sudoers.d/
```

Inspect the main configuration:

```bash
sudo less /etc/sudoers
```

The sudoers file commonly contains a rule similar to:

```text
%sudo ALL=(ALL:ALL) ALL
```

Explanation:

| Part | Meaning |
|---|---|
| `%sudo` | Members of the sudo group |
| First `ALL` | All hosts |
| `(ALL:ALL)` | Any target user and group |
| Final `ALL` | All commands |

This rule is commonly used on Ubuntu to authorize members of the `sudo` group.

# 🗁 Edit sudoers Safely with visudo

Do not edit `/etc/sudoers` with an ordinary text editor.

Use:

```bash
sudo visudo
```

`visudo` validates sudoers syntax before accepting the changes.

This helps prevent configuration errors that could make administrative access unavailable.

To edit a separate configuration file:

```bash
sudo visudo -f /etc/sudoers.d/developer
```

The file must have suitable ownership and permissions. `visudo` handles the editing workflow and checks syntax.

# 🗁 Configure a User-Specific sudo Rule

Suppose a user named `developer` needs permission to execute administrative commands.

Open a dedicated sudoers file:

```bash
sudo visudo -f /etc/sudoers.d/developer
```

Add:

```text
developer ALL=(ALL:ALL) ALL
```

Save and exit.

Validate the configuration:

```bash
sudo visudo -c
```

Inspect the user's permissions:

```bash
sudo -l -U developer
```

This rule grants broad administrative access. In many environments, group-based authorization is simpler and easier to maintain.

# 🗁 Grant Permission for a Specific Command

Instead of granting unrestricted administrative access, authorize a specific command.

Example:

```text
developer ALL=(root) /usr/bin/systemctl restart nginx
```

This allows the user to execute the specified command as root.

The executable path must match the actual command path.

Find it with:

```bash
command -v systemctl
```

Validate the sudoers configuration:

```bash
sudo visudo -c
```

Inspect:

```bash
sudo -l -U developer
```

**Security consideration:** Restricting sudo to a command is only effective when the command and its permitted arguments do not provide an unintended path to broader privileges. Some programs allow shell escapes, arbitrary configuration files, or other privileged operations.

# 🗁 Configure Passwordless sudo

Sudoers supports the `NOPASSWD` tag.

Example:

```text
developer ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx
```

This permits the specified command without an interactive password prompt.

Validate:

```bash
sudo visudo -c
```

Test as the authorized user:

```bash
sudo -n /usr/bin/systemctl restart nginx
```

Passwordless sudo should be restricted to narrowly defined commands and appropriate accounts.

Avoid granting unrestricted passwordless root access unless there is a carefully justified operational requirement.

# 🗁 Understand sudo Command Logging

Sudo records administrative activity through system logging mechanisms.

On Ubuntu, inspect authentication-related logs:

```bash
sudo journalctl -t sudo
```

You can also inspect:

```bash
sudo grep sudo /var/log/auth.log
```

Example log entries may include:

* The invoking user.
* The command executed.
* The target user.
* The working directory.
* Authentication and authorization events.

The exact logging destination depends on the system configuration.

Logs are useful for auditing administrative activity and troubleshooting authorization problems.

# 🗁 Understand sudo and Environment Variables

Sudo applies environment restrictions according to its security policy.

For example:

```bash
sudo env
```

The resulting environment may differ from the invoking user's environment.

Inspect a variable:

```bash
echo "$HOME"
sudo printenv HOME
```

The values may differ depending on the command and sudo configuration.

The `-E` option requests environment preservation:

```bash
sudo -E COMMAND
```

However, preservation is subject to policy and security restrictions.

For a root login environment:

```bash
sudo -i
```

Use environment preservation carefully. Variables such as `PATH` can affect which executables are selected.

# 🗁 Understand sudo and Shell Redirection

A common mistake is assuming that placing `sudo` before a command also elevates shell redirection.

This command may fail:

```bash
sudo echo "127.0.0.1 example.local" > /etc/hosts
```

The reason is that the current user's shell performs the `>` redirection before executing `sudo echo`.

The shell itself does not have permission to write to `/etc/hosts`.

Use `tee` instead:

```bash
echo "127.0.0.1 example.local" | sudo tee -a /etc/hosts
```

To overwrite a file:

```bash
echo "configuration" | sudo tee /etc/example.conf
```

For interactive editing:

```bash
sudo nano /etc/hosts
```

Understanding shell redirection is important when writing administrative scripts.

# 🗁 Understand sudo and Scripts

A script may require administrative privileges for certain operations.

Example:

```bash
#!/usr/bin/env bash

set -e

echo "Updating package information..."
sudo apt update

echo "Installing Nginx..."
sudo apt install -y nginx

echo "Installation completed."
```

Execute:

```bash
chmod +x install-nginx.sh
./install-nginx.sh
```

The script invokes sudo for commands requiring elevated privileges.

Alternatively, a script can check whether it is running as root:

```bash
if [[ "$EUID" -ne 0 ]]; then
    echo "Please run this script with sudo."
    exit 1
fi
```

Then execute:

```bash
sudo ./install-nginx.sh
```

The appropriate approach depends on whether the entire script requires administrative access or only selected operations.

# 🗁 Understand sudo Security Best Practices

Follow these practices when managing sudo:

* Grant administrative access only to trusted users.
* Prefer group-based authorization where appropriate.
* Use `visudo` for sudoers modifications.
* Prefer specific command permissions over unrestricted access when practical.
* Avoid unnecessary passwordless sudo rules.
* Review sudo access periodically.
* Monitor administrative logs.
* Avoid running ordinary applications as root.
* Use individual sudo commands instead of maintaining a persistent root shell.
* Protect scripts and executables referenced by sudoers rules.
* Avoid unsafe environment preservation.
* Keep sudo and the operating system updated.

The principle of least privilege should guide every sudo configuration.

# 🗁 Troubleshoot sudo

**User is not in the sudoers file**

Example:

```text
developer is not in the sudoers file.
This incident will be reported.
```

On Ubuntu, an administrator can add the user to the sudo group:

```bash
sudo usermod -aG sudo developer
```

The user must start a new login session before the new supplementary group membership is reflected in that session.

**Incorrect password**

Check that you are entering the invoking user's password.

The password is not displayed while typing.

If the user has forgotten their password, an administrator can reset it through the appropriate account-management procedure.

**Command is not allowed**

Inspect the current policy:

```bash
sudo -l
```

Ask an administrator to review the relevant sudoers rules.

**Sudoers syntax error**

Validate:

```bash
sudo visudo -c
```

Use `visudo` to correct the configuration.

**Sudo cannot find a command**

Find the command path:

```bash
command -v nginx
command -v systemctl
```

Check the command path and allowed arguments in the sudoers configuration.

**Shell redirection fails**

Instead of:

```bash
sudo echo "data" > /etc/example.conf
```

Use:

```bash
echo "data" | sudo tee /etc/example.conf
```

**Authentication is required in a script**

For interactive execution, sudo can prompt for the user's password.

For non-interactive execution:

```bash
sudo -n COMMAND
```

The command succeeds only if the current authentication state and sudoers policy permit it without prompting.

# 🗁 Practical Exercises

Create a practice user:

```bash
sudo adduser labuser
```

Inspect the account:

```bash
id labuser
groups labuser
```

Add the user to the sudo group:

```bash
sudo usermod -aG sudo labuser
```

Verify group membership:

```bash
id labuser
```

Switch to the user:

```bash
su - labuser
```

Check identity:

```bash
whoami
```

Test administrative access:

```bash
sudo whoami
```

Expected output:

```text
root
```

Inspect allowed commands:

```bash
sudo -l
```

Return to the original account:

```bash
exit
```

Inspect the sudoers configuration:

```bash
sudo visudo -c
```

Create a restricted sudoers rule using:

```bash
sudo visudo -f /etc/sudoers.d/labuser
```

Add:

```text
labuser ALL=(root) /usr/bin/systemctl status nginx
```

Validate:

```bash
sudo visudo -c
```

Inspect the user's permissions:

```bash
sudo -l -U labuser
```

Finally, remove the practice authorization and account when finished:

```bash
sudo rm /etc/sudoers.d/labuser
sudo gpasswd -d labuser sudo
sudo deluser --remove-home labuser
```

# 🗁 Knowledge Check

1. What is the primary purpose of `sudo`?
2. What is the difference between executing a command as root and opening a root shell?
3. Which password does sudo normally request?
4. Which Ubuntu group commonly grants administrative access?
5. Why should `usermod -aG` be used when adding a supplementary group?
6. What does `sudo -u` do?
7. What is the difference between `sudo -i` and `sudo -s`?
8. What does `sudo -l` display?
9. What is the purpose of `/etc/sudoers`?
10. Why should `visudo` be used instead of a normal editor?
11. What does `NOPASSWD` mean?
12. Why can `sudo echo "data" > /etc/file` fail?
13. How does `sudo tee` solve the shell-redirection problem?
14. Where can Ubuntu sudo activity commonly be inspected?
15. Why is the principle of least privilege important when configuring sudo?

# 🗁 Key Takeaways

* `sudo` executes commands with privileges granted by sudoers policy.
* Root is the Linux administrative account with UID `0`.
* Ubuntu commonly authorizes administrative users through the `sudo` group.
* Use `sudo -u` to execute commands as another user.
* Use `sudo -i` to start a root login shell.
* Use `sudo -l` to inspect permitted commands.
* Configure sudo through `/etc/sudoers` and `/etc/sudoers.d/`.
* Always use `visudo` to edit sudoers configuration safely.
* Restrict administrative access according to the principle of least privilege.
* Use `sudo tee` when writing protected files through shell pipelines.
* Review sudo logs to audit administrative activity.
