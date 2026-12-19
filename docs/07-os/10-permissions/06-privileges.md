# Operating System Privileges

Operating system privileges are special rights that allow users, processes, and services to perform operations beyond ordinary access permissions.

Privileges control access to sensitive system resources and administrative operations, such as managing users, changing system configuration, loading kernel modules, and controlling services.

Understanding privileges is essential for system administration, security engineering, privilege management, and operating-system hardening.

# 🗁 Privilege Fundamentals

### 🖆 What Are Privileges?

A privilege is an authorization to perform a particular operation or access a protected system resource.

Examples include:

* Creating and managing user accounts.
* Installing system software.
* Starting and stopping system services.
* Changing network configuration.
* Accessing protected files.
* Loading kernel modules.
* Managing storage devices.
* Changing security policies.
* Shutting down or restarting a system.

### 🖆 Privileges vs Permissions

Privileges and permissions are related but represent different aspects of access control.

| Concept | Description | Example |
|---|---|---|
| Permissions | Control access to individual objects | Read a configuration file |
| Privileges | Authorize protected system operations | Change system time |
| Authentication | Establish an identity | Password or SSH key |
| Authorization | Determine allowed actions | Access an administrative resource |
| Ownership | Associate an object with an identity | File owned by `alice` |

A user may have permission to modify a file without having administrative privileges.

Similarly, a process may have a particular system privilege without owning the resources it accesses.

### 🖆 Privileged and Unprivileged Users

Operating systems distinguish between ordinary users and identities with elevated authority.

| Identity | Typical capabilities |
|---|---|
| Standard user | Access personal files and permitted applications |
| Administrator | Perform authorized system-management operations |
| Root user | Has extensive authority on Unix-like systems |
| Service account | Performs operations required by a service |
| System account | Supports operating-system components |

The exact capabilities depend on the operating system and security configuration.

### 🖆 Privilege Escalation

Privilege escalation occurs when a user or process obtains authority beyond its intended permissions.

Two common categories are:

* Vertical privilege escalation: obtaining a higher privilege level, such as becoming an administrator.
* Horizontal privilege escalation: accessing another user's resources or identity without authorization at the same privilege level.

Privilege escalation can result from vulnerable software, incorrect permissions, insecure configurations, or compromised credentials.

# 🗁 Linux Privilege Architecture

### 🖆 Root User

Linux uses the root account as its traditional superuser identity.

The root account normally has UID `0`.

Inspect the current identity:

```bash
id
```

Check the root account:

```bash
getent passwd root
```

Switch to a root login shell:

```bash
sudo -i
```

Execute a command as root:

```bash
sudo systemctl restart nginx
```

### 🖆 UID and GID

Linux uses numeric user and group identities for access-control decisions.

* UID identifies a user.
* GID identifies a group.
* Supplementary GIDs represent additional group memberships.

Inspect identity information:

```bash
id
```

Display effective UID:

```bash
id -u
```

Display effective GID:

```bash
id -g
```

### 🖆 Real and Effective User IDs

Linux processes can have several user identities.

| Identity | Description |
|---|---|
| Real UID | Identifies the user who initiated the process |
| Effective UID | Determines the user identity used for many permission checks |
| Saved Set-User-ID | Allows certain programs to switch back to a previously saved effective identity |
| Filesystem UID | Used by Linux for filesystem permission checks |

Inspect process identity information:

```bash
grep -E '^(Uid|Gid):' /proc/self/status
```

The four values displayed for each identity field correspond to real, effective, saved, and filesystem IDs.

### 🖆 Effective Privileges

Linux traditionally grants extensive superuser authority to processes running with effective UID `0`.

However, Linux also supports capabilities that divide many traditional root privileges into smaller units.

A process may therefore receive selected administrative capabilities without requiring unrestricted root authority.

# 🗁 Linux sudo

### 🖆 What Is sudo?

`sudo` allows authorized users to execute commands with another user's privileges, commonly root.

It supports controlled administrative access without requiring users to share the root account password.

Example:

```bash
sudo apt update
```

Execute a command as another user:

```bash
sudo -u postgres psql
```

### 🖆 Checking sudo Access

Display the current user's sudo permissions:

```bash
sudo -l
```

Display sudo privileges for a specific user:

```bash
sudo -l -U alice
```

The second command generally requires administrative authorization.

### 🖆 Editing sudo Configuration

The primary sudo policy file is:

```text
/etc/sudoers
```

Edit it safely using:

```bash
sudo visudo
```

`visudo` validates the configuration before saving it, helping prevent syntax errors that could break sudo access.

### 🖆 Granting Administrative Access

On Debian and Ubuntu, users commonly receive administrative access through the `sudo` group.

Add a user:

```bash
sudo usermod -aG sudo alice
```

On distributions using the `wheel` group, administrative access may be configured through that group.

Example:

```bash
sudo usermod -aG wheel alice
```

The relevant group and policy must be configured by the distribution.

### 🖆 sudoers Rules

A sudoers rule can define which commands a user may execute.

Example:

```text
alice ALL=(ALL:ALL) ALL
```

This allows Alice to execute any command as any user and group on the applicable hosts, subject to sudo authentication and policy.

A more restricted rule:

```text
alice ALL=(root) /usr/bin/systemctl restart nginx
```

This allows Alice to execute the specified service restart command as root.

The command path and allowed arguments should be reviewed carefully.

### 🖆 Passwordless sudo

A sudoers entry may allow a command without password authentication:

```text
alice ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx
```

Passwordless rules should be narrowly scoped.

Avoid granting unrestricted passwordless root access unless there is a deliberate and justified administrative requirement.

### 🖆 sudo Environment

Sudo may modify the execution environment to reduce security risks.

Inspect sudo configuration:

```bash
sudo visudo
```

Common policy controls include:

* Environment variable handling.
* Secure path configuration.
* Command restrictions.
* Authentication requirements.
* Logging behavior.
* Allowed target users and groups.

# 🗁 Linux Capabilities

### 🖆 What Are Capabilities?

Linux capabilities divide traditional superuser authority into smaller units.

Instead of granting a process unrestricted root privileges, administrators can assign selected capabilities.

This supports the principle of least privilege.

### 🖆 Common Capabilities

| Capability | Purpose |
|---|---|
| `CAP_CHOWN` | Change file ownership |
| `CAP_DAC_OVERRIDE` | Bypass certain discretionary access checks |
| `CAP_DAC_READ_SEARCH` | Bypass certain read and directory search checks |
| `CAP_FOWNER` | Bypass certain ownership restrictions |
| `CAP_NET_ADMIN` | Perform network administration operations |
| `CAP_NET_BIND_SERVICE` | Bind to privileged Internet ports |
| `CAP_NET_RAW` | Use raw and packet sockets |
| `CAP_SYS_ADMIN` | Perform a broad collection of administrative operations |
| `CAP_SYS_BOOT` | Perform system reboot operations |
| `CAP_SYS_CHROOT` | Use the `chroot` operation |

Capabilities are powerful and should be granted selectively.

### 🖆 Inspecting Process Capabilities

Display capability information for a process:

```bash
getpcaps 1234
```

Inspect the current shell's capabilities:

```bash
grep '^Cap' /proc/self/status
```

The capability fields are represented as hexadecimal bitmasks.

For human-readable capability names, use tools such as `capsh`:

```bash
capsh --print
```

### 🖆 Inspecting File Capabilities

Display file capabilities:

```bash
getcap /usr/bin/ping
```

Search for files with capabilities:

```bash
sudo getcap -r /usr/bin /usr/sbin 2>/dev/null
```

### 🖆 Assigning File Capabilities

Grant a program permission to bind to privileged network ports:

```bash
sudo setcap cap_net_bind_service=+ep ./server
```

Inspect the assigned capability:

```bash
getcap ./server
```

Remove file capabilities:

```bash
sudo setcap -r ./server
```

File capabilities should be assigned only to trusted executables.

### 🖆 Capability Sets

Linux processes use several capability sets.

| Set | Description |
|---|---|
| Permitted | Capabilities the process is allowed to make effective |
| Effective | Capabilities currently active for permission checks |
| Inheritable | Capabilities that may be preserved across certain execution transitions |
| Bounding | Limits capabilities that can be acquired through applicable transitions |
| Ambient | Capabilities preserved across execution of non-privileged programs under supported conditions |

Capability transitions are governed by kernel rules, executable metadata, and process configuration.

# 🗁 Linux Privileged Executables

### 🖆 Set User ID Executables

An executable with the SUID bit may run with the effective user identity of its owner.

Inspect SUID files:

```bash
find /usr -type f -perm -4000 2>/dev/null
```

Inspect a specific executable:

```bash
ls -l /usr/bin/passwd
```

SUID executables require careful security review because vulnerabilities may allow privilege escalation.

### 🖆 Set Group ID Executables

An executable with the SGID bit may run with the effective group identity of its owning group.

Find SGID files:

```bash
find /usr -type f -perm -2000 2>/dev/null
```

Inspect an executable:

```bash
ls -l /usr/bin/wall
```

### 🖆 Reviewing Privileged Files

Find files with either SUID or SGID bits:

```bash
find / -type f -perm /6000 2>/dev/null
```

Review each result to determine whether the special permission is required.

Do not remove special bits indiscriminately because system applications may depend on them.

# 🗁 Windows Privilege Architecture

### 🖆 Windows Security Principals

Windows uses security principals to represent users, groups, and other identities.

Each principal is identified by a Security Identifier (SID).

Examples include:

* Local users.
* Local groups.
* Domain users.
* Domain groups.
* Service identities.
* Built-in system identities.

### 🖆 Access Tokens

When a user logs in, Windows creates an access token containing security information about the user and its security context.

An access token may contain:

* User SID.
* Group SIDs.
* Privileges.
* Restricted SIDs.
* Integrity level.
* Other security attributes.

Processes normally operate using an access token.

Inspect the current identity:

```powershell
whoami
```

Inspect the access token's group information:

```powershell
whoami /groups
```

Inspect enabled and disabled privileges:

```powershell
whoami /priv
```

### 🖆 Administrator Account

Windows administrators have elevated rights to perform system-management operations.

However, membership in the Administrators group does not necessarily mean every process runs with full administrative authority.

User Account Control (UAC) helps separate standard application execution from elevated administrative execution.

### 🖆 User Account Control

UAC is a Windows security feature that prompts for consent or credentials when an operation requires elevation under the applicable policy.

Common operations requiring elevation include:

* Installing system-wide software.
* Changing protected system configuration.
* Modifying certain services.
* Writing to protected system locations.
* Managing security settings.

Applications can request elevation through their execution manifest or other supported mechanisms.

### 🖆 Run as Administrator

Open PowerShell with administrative privileges through the Windows interface.

Alternatively, launch a process with elevated credentials:

```powershell
Start-Process powershell -Verb RunAs
```

A separate credential-based execution can use:

```powershell
Start-Process powershell -Credential (Get-Credential)
```

Credential-based execution and UAC elevation are different mechanisms and depend on the supplied account and Windows configuration.

# 🗁 Windows User Rights and Privileges

### 🖆 User Rights Assignment

Windows provides user rights that authorize specific system operations.

Examples include:

* Log on locally.
* Access this computer from the network.
* Back up files and directories.
* Restore files and directories.
* Shut down the system.
* Change the system time.
* Load and unload device drivers.
* Debug programs.

These rights are managed through Local Security Policy or domain policy.

### 🖆 Viewing User Rights

Open the Local Security Policy console:

```powershell
secpol.msc
```

Navigate to:

```text
Local Policies
    User Rights Assignment
```

On systems without the Local Security Policy console, policy management may require other administrative tools.

### 🖆 Windows Privilege Names

Windows uses privilege identifiers such as:

| Privilege | Purpose |
|---|---|
| `SeBackupPrivilege` | Back up files and directories |
| `SeRestorePrivilege` | Restore files and directories |
| `SeDebugPrivilege` | Debug and adjust process memory |
| `SeShutdownPrivilege` | Shut down the system |
| `SeSystemtimePrivilege` | Change system time |
| `SeLoadDriverPrivilege` | Load and unload device drivers |
| `SeTakeOwnershipPrivilege` | Take ownership of objects |

A privilege may be present in an access token but disabled until enabled by the process when permitted.

### 🖆 Group Policy

Domain administrators can centrally configure user rights through Group Policy.

This supports consistent privilege assignments across managed Windows computers.

# 🗁 Windows Service Privileges

### 🖆 Service Accounts

Windows services can run under dedicated identities.

Common service identities include:

* Local System.
* Local Service.
* Network Service.
* Dedicated local or domain service accounts.
* Group Managed Service Accounts.

The selected identity determines the service's available permissions and network access.

### 🖆 Inspecting Service Accounts

Display service information:

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, StartName, State
```

Inspect a specific service:

```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
    Select-Object Name, StartName, State
```

### 🖆 Principle of Least Privilege for Services

A service should run under an identity with only the permissions required for its operation.

Avoid running every application service under Local System or a highly privileged domain account.

# 🗁 macOS Privilege Management

### 🖆 Administrator Accounts

macOS distinguishes between standard users and administrator users.

Administrator accounts can perform authorized system-management operations, often through authentication prompts.

Inspect the current identity:

```bash
id
```

Inspect administrative group membership:

```bash
dseditgroup -o checkmember -m alice admin
```

### 🖆 sudo on macOS

macOS supports `sudo` for authorized administrative operations.

Example:

```bash
sudo softwareupdate --list
```

Inspect sudo permissions:

```bash
sudo -l
```

Edit sudo policy:

```bash
sudo visudo
```

### 🖆 Root Account

The root account exists in macOS but is normally disabled for direct login.

Administrative operations are generally performed through authorized administrator accounts and `sudo`.

### 🖆 macOS Security Controls

macOS includes additional security mechanisms that restrict privileged operations.

Examples include:

* System Integrity Protection (SIP).
* Gatekeeper.
* Application sandboxing.
* Transparency, Consent, and Control (TCC).
* Mandatory access-control policies.

Having administrator privileges does not automatically bypass every system security mechanism.

# 🗁 Privilege Escalation and Security

### 🖆 Common Privilege Escalation Causes

Privilege escalation may occur because of:

* Vulnerable privileged applications.
* Misconfigured sudo rules.
* Excessive group membership.
* Insecure service permissions.
* Writable privileged executables.
* Exposed administrative credentials.
* Improper SUID or SGID configuration.
* Excessive Windows user rights.
* Insecure scheduled tasks.
* Unpatched operating systems.

### 🖆 Privileged Process Risks

A privileged process can access resources that ordinary processes cannot.

If an attacker compromises such a process, the attacker may gain access to sensitive resources.

Reduce this risk by:

* Minimizing privileged code.
* Using dedicated service identities.
* Separating privileged and unprivileged operations.
* Restricting executable ownership and write access.
* Keeping privileged software updated.
* Auditing administrative activity.

### 🖆 Credential Protection

Administrative credentials should be protected through:

* Strong authentication.
* Multi-factor authentication.
* Secure credential storage.
* Restricted account usage.
* Credential rotation where appropriate.
* Monitoring of privileged authentication events.

### 🖆 Privilege Auditing

Regularly review:

* Administrator accounts.
* Root access.
* sudoers configuration.
* Linux capabilities.
* SUID and SGID executables.
* Windows user rights.
* Service identities.
* Privileged group memberships.
* Privileged process activity.

# 🗁 Privilege Monitoring

### 🖆 Linux Monitoring

Inspect active users:

```bash
who
```

Inspect logged-in sessions:

```bash
w
```

Inspect sudo activity on systems using journal-based logging:

```bash
sudo journalctl _COMM=sudo
```

On Debian and Ubuntu, sudo events may also be recorded in:

```bash
sudo grep sudo /var/log/auth.log
```

Inspect process identities:

```bash
ps -eo pid,ppid,user,euser,group,egroup,comm
```

### 🖆 Windows Monitoring

Inspect current identity:

```powershell
whoami /all
```

Inspect privileged groups:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

Review Windows security events through Event Viewer:

```powershell
eventvwr.msc
```

Relevant security events depend on audit policy and operating-system configuration.

### 🖆 macOS Monitoring

Inspect the current user:

```bash
id
```

Review recent authentication and administrative activity through the unified logging system:

```bash
log show --last 1h --style compact
```

Filter for relevant processes or subsystems when investigating specific administrative activity.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Linux Identity

Run:

```bash
id
whoami
groups
```

Identify:

* Real UID.
* Effective UID.
* Primary GID.
* Supplementary groups.

### 🖆 Exercise: Inspect sudo Permissions

Run:

```bash
sudo -l
```

Review which commands the current account is authorized to execute.

### 🖆 Exercise: Inspect Linux Capabilities

Inspect the current shell:

```bash
capsh --print
```

Inspect a system executable:

```bash
getcap /usr/bin/ping
```

If no capabilities are assigned, investigate how the executable performs its required operation on the installed distribution.

### 🖆 Exercise: Find Privileged Executables

Search for SUID and SGID files:

```bash
sudo find / -type f -perm /6000 2>/dev/null
```

Review the results and identify the owning users and groups.

### 🖆 Exercise: Inspect Windows Privileges

Open PowerShell:

```powershell
whoami /priv
```

Identify enabled and disabled privileges.

Inspect administrator membership:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

### 🖆 Exercise: Inspect Windows Services

Run:

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, StartName, State
```

Identify services running under highly privileged identities.

# 🗁 Key Takeaways

* Privileges authorize sensitive operating-system operations.
* Permissions and privileges are related but distinct access-control concepts.
* Linux uses root identity, sudo, and capabilities to manage elevated authority.
* Real, effective, saved, and filesystem user IDs represent different process identities.
* Linux capabilities divide many traditional root privileges into smaller units.
* SUID and SGID executables require careful security management.
* Windows uses access tokens, user rights, and UAC to control administrative authority.
* Windows services should use appropriately restricted service identities.
* macOS combines administrator authorization with additional system security controls.
* Privilege escalation can result from vulnerable software and incorrect security configuration.
* Least privilege, credential protection, and regular auditing reduce administrative security risks.
