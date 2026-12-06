# Access Control

Access control is a security mechanism that determines who or what can access system resources and which operations are permitted.

Operating systems use access control to protect files, directories, processes, devices, memory, and system services from unauthorized access.

It is a fundamental part of operating system security because it enforces permissions, separates users, and limits the actions that applications and processes can perform.

# 🗁 Access Control Fundamentals

### 🖆 What Is Access Control?

Access control is the process of granting or denying access to resources according to defined security policies.

It answers three important questions:

* Who is requesting access?
* Which resource is being accessed?
* What operation is being requested?

For example, a user may have permission to read a file but not modify or delete it.

### 🖆 Access Control Components

Access control commonly involves three components.

| Component | Description | Example |
|---|---|---|
| Subject | Entity requesting access | User or process |
| Object | Resource being accessed | File or directory |
| Permission | Allowed operation | Read, write, execute |

### 🖆 Access Control Decision Process

```mermaid
flowchart TD
    A["Access Request"] --> B["Identify Subject"]
    B --> C["Identify Object"]
    C --> D["Determine Requested Operation"]
    D --> E["Evaluate Security Policy"]
    E --> F{"Access Allowed?"}
    F -->|Yes| G["Grant Access"]
    F -->|No| H["Deny Access"]
    G --> I["Record Activity"]
    H --> I
```

### 🖆 Authentication vs Authorization

Authentication and authorization are related but different security processes.

| Concept | Purpose | Example |
|---|---|---|
| Authentication | Verifies identity | Password or SSH key |
| Authorization | Determines permissions | File read permission |
| Accounting | Records resource usage and activity | Audit logs |

Authentication establishes who the subject is. Authorization determines what that subject can do.

# 🗁 Access Control Principles

### 🖆 Least Privilege

The principle of least privilege requires users and processes to receive only the permissions necessary to perform their assigned tasks.

Examples:

* A web server should not run as root.
* A developer should not automatically receive administrator privileges.
* A monitoring service should only access the resources it monitors.
* A database account should have only the required database permissions.

### 🖆 Separation of Duties

Separation of duties divides sensitive operations among multiple users or roles.

For example, one employee may create a financial transaction while another employee approves it.

This reduces the risk of unauthorized or fraudulent activity.

### 🖆 Need to Know

Users should only access information required for their responsibilities.

Having access to a system does not automatically mean that every resource should be accessible.

### 🖆 Default Deny

Default deny means access is denied unless an explicit policy permits it.

This approach reduces accidental exposure caused by overly permissive configurations.

### 🖆 Complete Mediation

Complete mediation requires access-control decisions to be checked whenever a protected resource is accessed.

A previously approved request should not automatically authorize unrelated future operations.

# 🗁 Access Control Models

### 🖆 Discretionary Access Control

Discretionary Access Control (DAC) allows resource owners to control access to their resources.

Linux file ownership and traditional permission bits are common examples.

```bash
ls -l report.txt
```

Example:

```text
-rw-r----- 1 alice developers 2048 report.txt
```

The owner can modify permissions:

```bash
chmod 640 report.txt
```

### 🖆 Mandatory Access Control

Mandatory Access Control (MAC) enforces centrally defined security policies.

Access decisions can depend on security labels, classifications, and other policy rules.

Examples include:

* SELinux.
* AppArmor.
* High-security operating system environments.

### 🖆 Role-Based Access Control

Role-Based Access Control (RBAC) assigns permissions to roles.

Users receive roles according to their responsibilities.

Example:

| Role | Permissions |
|---|---|
| Administrator | System administration |
| Developer | Development resources |
| Auditor | Read audit records |
| Guest | Limited access |

### 🖆 Attribute-Based Access Control

Attribute-Based Access Control (ABAC) evaluates access using attributes associated with users, resources, actions, and environments.

Example attributes:

* Department.
* Job title.
* Security clearance.
* Resource classification.
* Access time.
* Device security status.

ABAC supports fine-grained and context-aware authorization.

# 🗁 Linux Access Control

### 🖆 Linux User and Group Identity

Linux associates processes with user and group identities.

Important identity values include:

* UID: User ID.
* GID: Primary group ID.
* Supplementary groups: Additional group memberships.

Inspect the current identity:

```bash
id
```

Inspect a specific user:

```bash
id alice
```

Display the current username:

```bash
whoami
```

### 🖆 File Ownership

Every ordinary Linux filesystem object has an owning user and group.

Inspect ownership:

```bash
ls -l
```

Change file ownership:

```bash
sudo chown alice report.txt
```

Change user and group ownership:

```bash
sudo chown alice:developers report.txt
```

Change ownership recursively:

```bash
sudo chown -R alice:developers project/
```

Recursive ownership changes should be limited to the intended directory tree.

### 🖆 File Permission Bits

Linux traditionally uses three permission categories:

* Owner.
* Group.
* Others.

Each category can have three basic permissions:

| Permission | Symbol | Meaning |
|---|---|---|
| Read | `r` | Read file contents or list directory entries |
| Write | `w` | Modify file contents or directory entries |
| Execute | `x` | Execute a file or traverse a directory |

Example:

```text
-rwxr-x---
```

Permission breakdown:

| Category | Permissions |
|---|---|
| Owner | Read, write, execute |
| Group | Read, execute |
| Others | No permissions |

### 🖆 Symbolic Permission Modification

Add execute permission for the owner:

```bash
chmod u+x script.sh
```

Remove write permission from others:

```bash
chmod o-w report.txt
```

Grant read permission to everyone:

```bash
chmod a+r report.txt
```

Set exact permissions:

```bash
chmod u=rw,g=r,o= report.txt
```

### 🖆 Numeric Permission Modification

Linux permission bits can also be represented numerically.

| Permission | Numeric value |
|---|---:|
| Read | 4 |
| Write | 2 |
| Execute | 1 |

The values are added together for each permission category.

| Numeric value | Permissions |
|---|---|
| 0 | None |
| 1 | Execute |
| 2 | Write |
| 3 | Write and execute |
| 4 | Read |
| 5 | Read and execute |
| 6 | Read and write |
| 7 | Read, write, execute |

Examples:

```bash
chmod 644 report.txt
chmod 755 script.sh
chmod 600 private.key
chmod 700 private-directory/
```

### 🖆 Directory Permissions

Directory permissions have specific meanings.

| Permission | Directory behavior |
|---|---|
| Read | List directory entries |
| Write | Create, remove, or rename entries, subject to other restrictions |
| Execute | Traverse or access entries when permitted |

A user generally needs execute permission on a directory to access objects inside it through that directory path.

### 🖆 Special Permission Bits

Linux supports additional permission bits.

| Permission | Numeric value | Purpose |
|---|---:|---|
| Setuid | 4000 | Execute a program with its owner's effective user ID |
| Setgid | 2000 | Execute a program with its group's effective group ID; on directories, inherit group ownership for new entries |
| Sticky bit | 1000 | Restricts deletion and renaming in shared directories |

Example:

```bash
chmod 4755 program
chmod 2775 shared-directory/
chmod 1777 /tmp
```

The behavior of special bits depends on the object type and filesystem rules.

# 🗁 Access Control Lists

### 🖆 What Is an ACL?

An Access Control List (ACL) extends traditional Linux permissions by allowing more detailed user and group permission assignments.

Traditional permission bits provide permissions for:

* Owner.
* Group.
* Others.

ACLs can provide additional entries for individual users and groups.

### 🖆 ACL Structure

Example:

```text
user::rw-
user:alice:r--
group::r--
group:developers:rw-
mask::rw-
other::---
```

This ACL describes permissions for the owning user, named user, owning group, named group, ACL mask, and others.

### 🖆 Inspect ACL Permissions

```bash
getfacl report.txt
```

### 🖆 Grant ACL Permissions

Grant Alice read permission:

```bash
setfacl -m u:alice:r report.txt
```

Grant a group read and write permissions:

```bash
setfacl -m g:developers:rw report.txt
```

### 🖆 Remove ACL Entries

Remove a specific user's ACL entry:

```bash
setfacl -x u:alice report.txt
```

Remove all extended ACL entries:

```bash
setfacl -b report.txt
```

### 🖆 Default ACL

Default ACLs define permissions inherited by newly created objects inside a directory.

Example:

```bash
setfacl -m d:g:developers:rwx shared/
```

New objects may inherit default ACL entries, subject to creation permissions and filesystem behavior.

# 🗁 Access Control Enforcement

### 🖆 Kernel Permission Checking

Linux enforces access-control decisions through kernel mechanisms.

When a process attempts to access a protected resource, the kernel evaluates relevant identity, permission, and security policy information.

The decision can involve:

* Process credentials.
* File ownership.
* Permission bits.
* ACL entries.
* Capabilities.
* Mandatory access control policies.
* Filesystem-specific rules.

### 🖆 Process Credentials

A process has credentials that influence its access rights.

Important identifiers include:

* Real UID.
* Effective UID.
* Saved set-user-ID.
* Real GID.
* Effective GID.
* Supplementary groups.

Inspect process credentials:

```bash
grep -E "^(Uid|Gid|Groups):" /proc/self/status
```

### 🖆 Effective User ID

The effective user ID is especially important when the kernel evaluates many permission checks.

Inspect process identity:

```bash
ps -o pid,uid,euid,gid,egid,comm -p $$
```

Programs with special permissions may execute with an effective identity different from the identity of the user who started them.

### 🖆 Linux Capabilities

Linux capabilities divide traditional root privileges into smaller units.

Instead of granting a process unrestricted root privileges, selected capabilities can provide specific administrative powers.

Examples:

| Capability | Purpose |
|---|---|
| `CAP_NET_ADMIN` | Network administration |
| `CAP_NET_BIND_SERVICE` | Bind to privileged network ports |
| `CAP_SYS_ADMIN` | Broad system administration operations |
| `CAP_CHOWN` | Change file ownership |
| `CAP_DAC_OVERRIDE` | Bypass certain discretionary access checks |

Inspect process capabilities:

```bash
getcap /usr/bin/ping
```

Inspect the current process capability information:

```bash
grep Cap /proc/self/status
```

# 🗁 Privileged Access Management

### 🖆 Root Account

The root account is the traditional Linux superuser.

It has extensive privileges over system resources.

Inspect root account information:

```bash
getent passwd root
```

Switch to a root login shell:

```bash
sudo -i
```

### 🖆 sudo

`sudo` allows authorized users to execute commands with another user's privileges.

Execute a command as root:

```bash
sudo systemctl restart ssh
```

Inspect sudo permissions:

```bash
sudo -l
```

### 🖆 sudoers Configuration

The sudoers policy controls which users can execute privileged commands.

Edit the configuration safely:

```bash
sudo visudo
```

An illustrative rule:

```text
alice ALL=(root) /usr/bin/systemctl restart ssh
```

This rule allows Alice to execute the specified command as root, subject to the sudoers policy.

### 🖆 Restrict Administrative Access

Good administrative practices include:

* Grant sudo permissions only when necessary.
* Avoid unnecessary root sessions.
* Review privileged accounts regularly.
* Restrict access to sensitive configuration files.
* Audit privileged command execution.
* Use separate administrative and standard accounts when appropriate.

# 🗁 Windows Access Control

### 🖆 Windows Security Identifiers

Windows identifies security principals using Security Identifiers (SIDs).

A SID uniquely identifies a user, group, or other security principal within the relevant security authority.

Examples include:

* Local user accounts.
* Domain accounts.
* Built-in groups.
* Service identities.

### 🖆 Windows Access Tokens

Windows creates access tokens for authenticated processes.

An access token contains security information such as:

* User SID.
* Group SIDs.
* Privileges.
* Logon session information.
* Other security attributes.

The operating system uses token information during access checks.

### 🖆 Windows Security Descriptors

A Windows security descriptor contains security information associated with a securable object.

Important components include:

| Component | Purpose |
|---|---|
| Owner SID | Identifies the owner |
| Group SID | Identifies the primary group |
| DACL | Defines access permissions |
| SACL | Defines auditing rules |

### 🖆 Discretionary Access Control List

A Discretionary Access Control List (DACL) contains Access Control Entries (ACEs).

Each ACE specifies a security principal and the access rights allowed or denied.

### 🖆 System Access Control List

A System Access Control List (SACL) defines which access events should be audited.

It can be used to monitor successful or failed access attempts according to the configured audit policy.

### 🖆 Inspect Windows File Permissions

Using Command Prompt:

```cmd
icacls C:\Users
```

Display permissions for a specific file:

```cmd
icacls C:\Users\Public\example.txt
```

Using PowerShell:

```powershell
Get-Acl C:\Users\Public\example.txt
```

# 🗁 Access Control Auditing

### 🖆 What Is Access Auditing?

Access auditing records security-related activities to support monitoring, investigation, and compliance.

Examples include:

* Successful authentication.
* Failed authentication.
* File access.
* Permission modification.
* Privileged command execution.
* User account changes.

### 🖆 Linux Audit Framework

Linux Audit provides a framework for recording security-relevant system events.

The audit daemon is commonly called `auditd`.

Inspect audit service status:

```bash
sudo systemctl status auditd
```

Search audit records:

```bash
sudo ausearch -m USER_LOGIN
```

Display audit reports:

```bash
sudo aureport
```

The availability of these commands depends on the installed audit packages and system configuration.

### 🖆 Monitor File Access

Audit rules can track access to important files.

Example:

```bash
sudo auditctl -w /etc/passwd -p wa -k identity_changes
```

This rule monitors write and attribute-change access to `/etc/passwd`.

Search related events:

```bash
sudo ausearch -k identity_changes
```

Persistent audit rules should be configured through the distribution's audit rule configuration rather than relying only on temporary runtime rules.

# 🗁 Access Control Troubleshooting

### 🖆 Permission Denied

A permission-denied error can result from several conditions:

* Incorrect file ownership.
* Missing permission bits.
* ACL restrictions.
* Missing directory traversal permission.
* Mandatory access control restrictions.
* Filesystem mount options.
* Insufficient process capabilities.

Inspect permissions:

```bash
ls -l report.txt
```

Inspect ACL entries:

```bash
getfacl report.txt
```

Inspect parent directories:

```bash
namei -l /path/to/report.txt
```

### 🖆 Diagnose User and Group Membership

Display current identity:

```bash
id
```

Inspect group membership:

```bash
groups
```

Inspect account information:

```bash
getent passwd alice
```

### 🖆 Diagnose SELinux Restrictions

Inspect SELinux status:

```bash
sestatus
```

Inspect file security context:

```bash
ls -Z report.txt
```

Review recent SELinux denial messages:

```bash
sudo ausearch -m AVC -ts recent
```

### 🖆 Diagnose AppArmor Restrictions

Inspect AppArmor status:

```bash
sudo aa-status
```

Review kernel messages:

```bash
sudo journalctl -k | grep -i apparmor
```

### 🖆 Diagnose Windows Permission Problems

Inspect effective file permissions:

```cmd
icacls C:\path\to\file.txt
```

Inspect the security descriptor through PowerShell:

```powershell
Get-Acl C:\path\to\file.txt | Format-List
```

# 🗁 Practical Exercises

### 🖆 Exercise: Configure File Permissions

Create a test directory and file:

```bash
mkdir access-lab
cd access-lab
touch report.txt
```

Set permissions:

```bash
chmod 640 report.txt
```

Inspect the result:

```bash
ls -l report.txt
```

Explain which users can read and modify the file.

### 🖆 Exercise: Configure Group Access

Create a group:

```bash
sudo groupadd project-team
```

Change the file group:

```bash
sudo chown :project-team report.txt
```

Set group permissions:

```bash
chmod 640 report.txt
```

Verify ownership:

```bash
ls -l report.txt
```

### 🖆 Exercise: Configure ACL

Grant an additional user read permission:

```bash
sudo setfacl -m u:alice:r report.txt
```

Inspect the ACL:

```bash
getfacl report.txt
```

Remove the additional permission:

```bash
sudo setfacl -x u:alice report.txt
```

### 🖆 Exercise: Inspect Process Credentials

Display the current shell's credentials:

```bash
grep -E "^(Uid|Gid|Groups):" /proc/$$/status
```

Compare the real and effective user IDs.

### 🖆 Exercise: Audit Privileged Access

Inspect sudo permissions:

```bash
sudo -l
```

Review authentication-related logs:

```bash
sudo journalctl | grep -i sudo
```

Identify which events are recorded and where they are stored.

# 🗁 Summary

Access control determines which subjects can perform operations on protected system resources.

Important concepts include:

* Subjects, objects, and permissions.
* Authentication and authorization.
* Least privilege.
* Separation of duties.
* DAC, MAC, RBAC, and ABAC.
* Linux ownership and permission bits.
* Access Control Lists.
* Process credentials.
* Linux capabilities.
* sudo and privileged access.
* Windows security descriptors and access tokens.
* Security auditing.

Effective access control reduces unauthorized access, limits privilege escalation opportunities, and protects operating system resources.

# 🗁 Further Learning

* [Linux man-pages: chmod](https://man7.org/linux/man-pages/man1/chmod.1.html)
* [Linux man-pages: acl](https://man7.org/linux/man-pages/man5/acl.5.html)
* [Linux man-pages: capabilities](https://man7.org/linux/man-pages/man7/capabilities.7.html)
* [Linux Audit Documentation](https://github.com/linux-audit/audit-documentation)
* [Microsoft Access Control](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/access-control)
* [Microsoft Windows Access Tokens](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens)
