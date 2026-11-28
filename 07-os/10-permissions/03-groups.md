# Operating System Groups

Groups are collections of user accounts that share common access permissions and administrative responsibilities.

Operating systems use groups to simplify permission management, organize users, and enforce access-control policies across shared resources.

Instead of assigning permissions individually to every user, administrators can assign permissions to a group and manage membership centrally.

# 🗁 Group Fundamentals

### 🖆 What Is a Group?

A group is a security principal that represents multiple users or, in some systems, other identities.

Group membership allows users to receive permissions associated with the group.

For example, a development team may have access to a shared project directory through a group named `developers`.

### 🖆 Why Groups Are Important

Groups provide several advantages:

* Simplify permission management.
* Support shared resource access.
* Organize users by department or responsibility.
* Reduce repetitive permission assignments.
* Improve administrative consistency.
* Support separation of duties.
* Make access reviews easier.

### 🖆 Group Components

A group commonly contains:

| Component | Description |
|---|---|
| Group name | Human-readable group identifier |
| Group ID | Numeric or unique security identifier |
| Members | Users associated with the group |
| Group permissions | Access rights assigned to the group |
| Group ownership | Administrative ownership where supported |

The exact implementation varies between operating systems.

# 🗁 Group Identification

### 🖆 Group Name

A group name is a readable identifier used to reference a group.

Examples:

```text
developers
administrators
operators
www-data
postgres
```

Group names are used in administrative commands and permission listings.

### 🖆 Group ID

On Linux and other Unix-like systems, each group has a numeric Group ID (GID).

The kernel uses numeric identities when evaluating many group-based permission checks.

Display the current user's group information:

```bash
id
```

Display the primary GID:

```bash
id -g
```

Display the primary group name:

```bash
id -gn
```

Display all group IDs:

```bash
id -G
```

Display all group names:

```bash
id -nG
```

### 🖆 Windows Group Identity

Windows groups are security principals identified by Security Identifiers (SIDs).

A group SID represents the group independently of its display name.

Inspect the current user's group memberships:

```powershell
whoami /groups
```

Display local groups:

```powershell
Get-LocalGroup
```

### 🖆 macOS Group Identity

macOS uses Unix-style group identities and numeric GIDs.

Display current group information:

```bash
id
```

List local group records:

```bash
dscl . -list /Groups
```

Inspect a group:

```bash
dscl . -read /Groups/staff
```

# 🗁 Linux Group Management

### 🖆 Group Database

Linux commonly stores local group information in `/etc/group`.

Inspect group entries:

```bash
cat /etc/group
```

Example:

```text
developers:x:1002:alice,bob,charlie
```

The fields are:

| Field | Meaning |
|---|---|
| `developers` | Group name |
| `x` | Group password information is stored separately |
| `1002` | GID |
| `alice,bob,charlie` | Supplementary group members |

### 🖆 Group Password Information

The `/etc/gshadow` file stores protected group administration and membership information.

Inspect it with administrative privileges:

```bash
sudo cat /etc/gshadow
```

Access to this file is restricted because it contains sensitive group-management information.

### 🖆 Viewing Groups

Display all available group records:

```bash
getent group
```

Look up a specific group:

```bash
getent group developers
```

Display groups associated with a user:

```bash
groups alice
```

Display the current user's groups:

```bash
groups
```

Inspect numeric group information:

```bash
id alice
```

### 🖆 Creating Groups

Use `groupadd` to create a group:

```bash
sudo groupadd developers
```

Specify a GID:

```bash
sudo groupadd -g 1500 developers
```

The specified GID must be available and appropriate for the system's account-management configuration.

### 🖆 Modifying Groups

Rename a group:

```bash
sudo groupmod -n engineers developers
```

Change a group's GID:

```bash
sudo groupmod -g 1600 engineers
```

Changing a GID may require ownership reconciliation for files and resources associated with the previous GID.

### 🖆 Deleting Groups

Delete a group:

```bash
sudo groupdel developers
```

A group cannot normally be deleted while it is the primary group of an existing user account.

Before deleting a group, inspect its members and resources associated with its GID.

# 🗁 Group Membership Management

### 🖆 Primary Groups

A primary group is the default group associated with a Linux user account.

Files created by a user commonly receive the user's effective group as their group owner, subject to directory inheritance and process settings.

Inspect the primary group:

```bash
id -gn alice
```

Display its numeric GID:

```bash
id -g alice
```

### 🖆 Supplementary Groups

Supplementary groups provide additional group memberships beyond the primary group.

A user may belong to several supplementary groups.

Example:

```text
alice:
    primary: developers
    supplementary:
        docker
        administrators
        monitoring
```

Inspect group memberships:

```bash
id alice
```

### 🖆 Adding Users to Groups

Add a user to an additional group:

```bash
sudo usermod -aG developers alice
```

The `-aG` options append the supplementary group without replacing existing supplementary group memberships.

Alternatively, use `gpasswd`:

```bash
sudo gpasswd -a alice developers
```

### 🖆 Removing Users from Groups

Remove a user from a supplementary group:

```bash
sudo gpasswd -d alice developers
```

Inspect the result:

```bash
groups alice
```

### 🖆 Changing a User's Primary Group

Change the primary group:

```bash
sudo usermod -g developers alice
```

This changes the user's primary group assignment.

Review existing file ownership separately because changing a primary group does not automatically update every file previously owned by the user's old group.

### 🖆 Applying Group Membership Changes

Existing login sessions may continue using their current group credentials.

To apply updated memberships, the user may need to start a new login session.

For a new shell with updated supplementary groups:

```bash
newgrp developers
```

# 🗁 Group-Based Permissions

### 🖆 Group Ownership

Linux file-system objects commonly have a user owner and a group owner.

Inspect ownership:

```bash
ls -l
```

Example:

```text
-rw-rw-r-- 1 alice developers 2048 Nov 29 10:00 report.txt
```

Here:

* `alice` is the user owner.
* `developers` is the group owner.
* The group has read and write permissions.

### 🖆 Changing Group Ownership

Change the group owner of a file:

```bash
sudo chgrp developers report.txt
```

Alternatively:

```bash
sudo chown :developers report.txt
```

Change group ownership recursively:

```bash
sudo chgrp -R developers project/
```

Recursive ownership changes should be reviewed carefully because they affect every matching object under the target directory.

### 🖆 Group Permission Example

Create a shared directory:

```bash
sudo mkdir /srv/project
```

Assign group ownership:

```bash
sudo chgrp developers /srv/project
```

Grant group access:

```bash
sudo chmod 770 /srv/project
```

This gives the owner and group full access while denying access to others.

### 🖆 Setgid Directories

The Set Group ID (SGID) permission on a directory causes newly created files and subdirectories to inherit the directory's group on typical Linux filesystems.

Set SGID:

```bash
sudo chmod 2770 /srv/project
```

Inspect the directory:

```bash
ls -ld /srv/project
```

Example permission representation:

```text
drwxrws---
```

The `s` in the group execute position indicates SGID is enabled.

This is particularly useful for collaborative directories.

### 🖆 Shared Directory Example

Create a shared directory:

```bash
sudo mkdir -p /srv/development
```

Set its group:

```bash
sudo chgrp developers /srv/development
```

Enable SGID and group access:

```bash
sudo chmod 2770 /srv/development
```

Users who belong to `developers` can collaborate according to the directory's permissions.

For more consistent access across newly created objects, default ACLs can also be configured.

# 🗁 Windows Group Management

### 🖆 Local Groups

Windows local groups organize users and other supported security principals.

Examples include:

* Administrators.
* Users.
* Guests.
* Remote Desktop Users.
* Backup Operators.

Available groups depend on the Windows edition and installed components.

### 🖆 Viewing Groups

List local groups:

```powershell
Get-LocalGroup
```

Inspect a group:

```powershell
Get-LocalGroup -Name "Administrators"
```

Display group members:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

### 🖆 Creating Groups

Create a local group:

```powershell
New-LocalGroup -Name "Developers" -Description "Development team"
```

### 🖆 Adding Group Members

Add a local user to a group:

```powershell
Add-LocalGroupMember -Group "Developers" -Member "Alice"
```

Add multiple members:

```powershell
Add-LocalGroupMember -Group "Developers" -Member "Alice","Bob"
```

### 🖆 Removing Group Members

Remove a member:

```powershell
Remove-LocalGroupMember -Group "Developers" -Member "Alice"
```

### 🖆 Deleting Groups

Remove a local group:

```powershell
Remove-LocalGroup -Name "Developers"
```

Before deleting a group, review its membership and resource permissions.

### 🖆 Domain Groups

In Active Directory environments, domain groups support centralized identity and access management.

Common group scopes include:

* Domain Local.
* Global.
* Universal.

These scopes determine how groups can contain members and how their permissions can be assigned across a domain or forest.

# 🗁 macOS Group Management

### 🖆 Viewing Groups

List local groups:

```bash
dscl . -list /Groups
```

Inspect group information:

```bash
dscl . -read /Groups/staff
```

Display the current user's group memberships:

```bash
id
```

### 🖆 Creating Groups

Create a group record:

```bash
sudo dseditgroup -o create developers
```

### 🖆 Adding Group Members

Add a user:

```bash
sudo dseditgroup -o edit -a alice -t user developers
```

### 🖆 Removing Group Members

Remove a user:

```bash
sudo dseditgroup -o edit -d alice -t user developers
```

### 🖆 Deleting Groups

Delete a group:

```bash
sudo dseditgroup -o delete developers
```

Use caution when modifying system-managed groups because macOS services and applications may depend on them.

# 🗁 Group Administration and Security

### 🖆 Principle of Least Privilege

Users should belong only to groups required for their responsibilities.

Avoid unnecessary membership in privileged groups.

### 🖆 Administrative Group Membership

Administrative groups provide access to sensitive operations.

Examples include:

* `sudo` on some Linux distributions.
* `wheel` on some Unix-like systems.
* `Administrators` on Windows.
* `admin` on macOS.

Membership behavior depends on operating-system configuration and security policy.

### 🖆 Shared Resource Management

Groups provide a practical way to manage access to:

* Shared project directories.
* Application configuration.
* Development environments.
* Log directories.
* Database resources.
* Network-mounted storage.

### 🖆 Group Auditing

Periodically review:

* Group membership.
* Privileged groups.
* Unused groups.
* Orphaned file ownership.
* Shared directory permissions.
* Group-related ACL entries.
* Changes to administrative memberships.

### 🖆 Avoid Excessive Group Privileges

Do not add users to powerful groups simply to bypass a permission problem.

Determine which resource and operation require access, then grant the narrowest suitable permission.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Linux Groups

Run:

```bash
groups
id
getent group
```

Identify:

* Primary group.
* Supplementary groups.
* Group names.
* Numeric GIDs.

### 🖆 Exercise: Create a Group

Create a test group:

```bash
sudo groupadd labgroup
```

Inspect it:

```bash
getent group labgroup
```

### 🖆 Exercise: Add Users to a Group

Add a test user:

```bash
sudo usermod -aG labgroup alice
```

Verify membership:

```bash
id alice
groups alice
```

### 🖆 Exercise: Create a Shared Directory

Create a directory:

```bash
sudo mkdir -p /srv/labgroup
```

Assign group ownership:

```bash
sudo chgrp labgroup /srv/labgroup
```

Set group permissions and SGID:

```bash
sudo chmod 2770 /srv/labgroup
```

Inspect the result:

```bash
ls -ld /srv/labgroup
```

### 🖆 Exercise: Verify Group Inheritance

Create a file inside the shared directory as a member of the group:

```bash
touch /srv/labgroup/test.txt
```

Inspect its group ownership:

```bash
ls -l /srv/labgroup/test.txt
```

Verify that the directory's group is inherited.

### 🖆 Exercise: Inspect Windows Groups

Open PowerShell:

```powershell
Get-LocalGroup
```

Inspect administrator membership:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

Create a test group:

```powershell
New-LocalGroup -Name "LabDevelopers"
```

Add a user:

```powershell
Add-LocalGroupMember -Group "LabDevelopers" -Member "Alice"
```

Verify membership:

```powershell
Get-LocalGroupMember -Group "LabDevelopers"
```

# 🗁 Key Takeaways

* Groups organize users and simplify permission management.
* Linux identifies groups using numeric GIDs.
* Windows uses Security Identifiers for group identities.
* macOS supports Unix-style groups and directory-based group management.
* Linux stores local group information in `/etc/group` and protected group administration data in `/etc/gshadow`.
* Primary groups and supplementary groups serve different purposes.
* `groupadd`, `groupmod`, and `groupdel` manage Linux groups.
* `usermod` and `gpasswd` manage group membership.
* Group ownership and permissions enable controlled resource sharing.
* SGID directories support group inheritance for collaborative workspaces.
* Regular group audits help prevent excessive privileges and unauthorized access.
