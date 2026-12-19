# Windows Groups

Windows groups are collections of user accounts that share common permissions and access rights. Instead of assigning permissions individually to every user, administrators can assign permissions to a group and manage access through group membership.

Groups simplify account administration, improve security, and make permission management easier in environments with multiple users.

# 🗁 What Are Windows Groups?

A Windows group is a security principal that contains one or more user accounts or other supported security principals.

A group can be granted permissions to access resources such as:

* Files and folders.
* Printers.
* Shared network resources.
* Applications and system components.
* Administrative functions.
* Remote access services.

When a user becomes a member of a group, the user can receive the permissions assigned to that group.

For example, an organization might create the following groups:

| Group | Purpose |
|---|---|
| Administrators | Manage the computer and perform administrative tasks. |
| Users | Perform standard everyday computing tasks. |
| Remote Desktop Users | Connect to the computer through Remote Desktop, subject to other access requirements. |
| Backup Operators | Perform supported backup and restore operations. |
| Developers | Access development tools and project resources. |
| IT Support | Access approved support and maintenance resources. |

# 🗁 Types of Windows Groups

Windows primarily uses two types of security groups.

**Local Groups**

Local groups are created and managed on an individual Windows computer. Their membership and permissions apply within the scope of that computer.

Examples include:

* Administrators
* Users
* Guests
* Remote Desktop Users
* Backup Operators

Local groups are useful for managing permissions on standalone computers and individual servers.

**Domain Groups**

Domain groups are managed through Active Directory Domain Services (AD DS).

They allow administrators to manage access across multiple domain-joined computers and network resources.

Domain groups are commonly used in organizations with centralized identity and access management.

# 🗁 Security Groups vs Distribution Groups

Active Directory supports security groups and distribution groups.

| Group Type | Purpose | Can Be Assigned Permissions? |
|---|---|---|
| Security Group | Manage access to resources | Yes |
| Distribution Group | Distribute email messages to members | No |

Security groups are used for authorization. Distribution groups are primarily used for email distribution.

# 🗁 Common Built-in Local Groups

Windows includes predefined local groups with specific privileges.

| Group | Description |
|---|---|
| Administrators | Members have extensive administrative privileges on the local computer. |
| Users | Members can perform standard tasks without unrestricted administrative privileges. |
| Guests | Intended for limited guest access; the built-in Guest account is normally disabled. |
| Remote Desktop Users | Members can be granted permission to sign in through Remote Desktop. |
| Backup Operators | Members can perform supported backup and restore operations. |
| Power Users | A legacy compatibility group with limited relevance on modern Windows systems. |
| Network Configuration Operators | Members can manage certain network configuration settings. |
| Event Log Readers | Members can read event logs. |
| Performance Monitor Users | Members can access performance monitoring data. |
| Hyper-V Administrators | Members can manage Hyper-V features when available. |

The exact groups available depend on the Windows edition, installed roles, and system configuration.

# 🗁 Viewing Local Groups

You can view local groups using several Windows tools.

**Computer Management**

1. Press `Win + R`.
2. Type `compmgmt.msc`.
3. Press Enter.
4. Expand **Local Users and Groups**.
5. Select **Groups**.

**Command Prompt**

List local groups:

```cmd
net localgroup
```

Display members of a group:

```cmd
net localgroup Administrators
```

**PowerShell**

List local groups:

```powershell
Get-LocalGroup
```

Display group properties:

```powershell
Get-LocalGroup -Name "Administrators"
```

Display group members:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

# 🗁 Creating a Local Group

You can create a local group through Computer Management or PowerShell.

**Using Computer Management**

1. Open `compmgmt.msc`.
2. Expand **Local Users and Groups**.
3. Select **Groups**.
4. Right-click the Groups folder.
5. Select **New Group**.
6. Enter a group name.
7. Add members if required.
8. Select **Create**.

**Using PowerShell**

Create a group:

```powershell
New-LocalGroup -Name "Developers" -Description "Local development team"
```

Verify the group:

```powershell
Get-LocalGroup -Name "Developers"
```

# 🗁 Adding Users to Groups

Adding a user to a group grants that user the permissions assigned to the group.

**Using Command Prompt**

```cmd
net localgroup Developers username /add
```

Add an existing local user to the Administrators group:

```cmd
net localgroup Administrators username /add
```

**Using PowerShell**

```powershell
Add-LocalGroupMember -Group "Developers" -Member "username"
```

Add multiple users:

```powershell
Add-LocalGroupMember -Group "Developers" -Member "user1", "user2"
```

For domain accounts, specify the appropriate domain-qualified account name, for example:

```powershell
Add-LocalGroupMember -Group "Developers" -Member "CONTOSO\alice"
```

# 🗁 Removing Users from Groups

You can remove a user from a local group without deleting the user account.

**Command Prompt**

```cmd
net localgroup Developers username /delete
```

**PowerShell**

```powershell
Remove-LocalGroupMember -Group "Developers" -Member "username"
```

Verify membership:

```powershell
Get-LocalGroupMember -Group "Developers"
```

Removing a user from a group removes the permissions obtained through that group, unless the user receives the same permissions through another group or direct assignment.

# 🗁 Deleting a Local Group

A local group can be deleted when it is no longer required.

**Command Prompt**

```cmd
net localgroup Developers /delete
```

**PowerShell**

```powershell
Remove-LocalGroup -Name "Developers"
```

Deleting a group does not delete the user accounts that were members of that group.

# 🗁 Managing Groups with PowerShell

The `Microsoft.PowerShell.LocalAccounts` module provides cmdlets for managing local users and groups.

| Command | Purpose |
|---|---|
| `Get-LocalGroup` | Lists local groups. |
| `Get-LocalGroupMember` | Lists members of a local group. |
| `New-LocalGroup` | Creates a local group. |
| `Add-LocalGroupMember` | Adds members to a local group. |
| `Remove-LocalGroupMember` | Removes members from a local group. |
| `Set-LocalGroup` | Modifies local group properties. |
| `Remove-LocalGroup` | Deletes a local group. |

Example: create a group and add a user.

```powershell
New-LocalGroup -Name "ITSupport" -Description "IT support team"

Add-LocalGroupMember -Group "ITSupport" -Member "support1"

Get-LocalGroupMember -Group "ITSupport"
```

These cmdlets are generally available in supported Windows desktop and server environments. They are not available in 32-bit PowerShell running on a 64-bit Windows system.

# 🗁 Understanding Group Membership and Permissions

Windows combines permissions from multiple security groups when evaluating a user's access.

For example:

```text
User: alice
|
+-- Users
|   |
|   +-- Read access to shared resources
|
+-- Developers
|   |
|   +-- Modify access to project files
|
+-- Remote Desktop Users
    |
    +-- Remote Desktop sign-in permission
```

Alice receives access based on her group memberships, direct permissions, and applicable security policies.

However, effective access can also be affected by explicit deny permissions, share permissions, user rights assignments, and other security controls.

# 🗁 Best Practices

* Assign permissions to groups instead of individual users whenever practical.
* Follow the principle of least privilege.
* Avoid using the Administrators group for everyday accounts.
* Remove users from groups when their responsibilities change.
* Review privileged group membership regularly.
* Use descriptive group names that reflect responsibilities.
* Separate administrative groups from ordinary user groups.
* Document the purpose and ownership of custom groups.
* Use centralized domain groups for organization-wide access management.

# 🗁 Practical Exercises

**Exercise 1: List Local Groups**

Display all local groups using PowerShell:

```powershell
Get-LocalGroup
```

**Exercise 2: Inspect Administrators**

Display the members of the local Administrators group:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

**Exercise 3: Create a Development Group**

Create a local group named `Developers`:

```powershell
New-LocalGroup -Name "Developers"
```

**Exercise 4: Add a User**

Add an existing local account to the group:

```powershell
Add-LocalGroupMember -Group "Developers" -Member "username"
```

**Exercise 5: Verify and Remove Membership**

Verify the group membership:

```powershell
Get-LocalGroupMember -Group "Developers"
```

Remove the user:

```powershell
Remove-LocalGroupMember -Group "Developers" -Member "username"
```

# 🗁 Knowledge Check

1. What is a Windows group?
2. What is the difference between local groups and domain groups?
3. What is the difference between security groups and distribution groups?
4. Which built-in group provides extensive local administrative privileges?
5. Which command lists local groups in PowerShell?
6. How can you add a user to the local Administrators group?
7. Does deleting a group also delete its member accounts?
8. Why is assigning permissions to groups preferable to assigning them individually?

# 🗁 Summary

Windows groups simplify user and permission management by allowing administrators to assign access rights to collections of accounts.

Local groups manage access on individual computers, while domain groups support centralized access management through Active Directory.

Understanding group types, built-in groups, membership management, and PowerShell administration is essential for managing Windows users and permissions securely.
