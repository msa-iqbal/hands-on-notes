# Linux Groups and Group Membership

Linux uses groups to organize users and manage access to system resources.

Instead of assigning permissions individually to every user, administrators can create groups and grant permissions to group members.

Groups make permission management easier, especially on multi-user systems, development servers, shared directories, and production environments.

Understanding Linux groups is essential for filesystem permissions, service isolation, access control, and system administration.

# 🗁 Understanding Linux Groups

### 🖆 What Is a Linux Group?

A Linux group is a collection of user accounts that share a common group identity.

Every group has:

* A group name.
* A numeric Group ID (GID).
* Optional supplementary group members.
* Group ownership relationships with files and directories.

For example:

```text
developers
├── alice
├── bob
└── charlie
```

All members of the `developers` group can receive permissions associated with that group.

### 🖆 Why Are Groups Used?

Groups simplify access management.

Common use cases include:

* Sharing project directories.
* Managing application access.
* Controlling access to devices.
* Organizing system administrators.
* Managing database permissions.
* Controlling access to shared resources.

For example, instead of granting write permissions to three developers individually, an administrator can create a shared group and assign directory ownership to it.

### 🖆 Group Name and GID

Linux identifies groups using names and numeric GIDs.

Example:

```text
Group Name: developers
GID: 1001
```

| Attribute | Example | Purpose |
|---|---|---|
| Group name | `developers` | Human-readable identifier |
| GID | `1001` | Numeric group identifier |
| Members | `alice,bob` | Supplementary group membership |

The kernel primarily uses numeric GIDs when enforcing group-based access control.

### 🖆 Primary Group

Every user has a primary group.

The primary GID is stored in the user's account information, commonly in `/etc/passwd`.

Example:

```text
alice:x:1000:1001:Alice:/home/alice:/bin/bash
```

The fourth field represents the primary GID.

Files created by a user commonly inherit that user's effective filesystem group, which is normally the primary group unless group-related behavior is changed.

### 🖆 Supplementary Groups

A user can belong to additional groups beyond the primary group.

These are called supplementary groups.

Example:

```text
alice
├── Primary Group: alice
├── developers
├── docker
└── sudo
```

Supplementary groups provide additional access without changing the primary group.

Inspect membership:

```bash
id alice
```

Example output:

```text
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),1001(developers)
```

### 🖆 Primary vs Supplementary Groups

| Feature | Primary Group | Supplementary Groups |
|---|---|---|
| Number per user | One | Zero or more |
| Stored in `/etc/passwd` | Yes, as GID | No |
| Membership source | User account configuration | Group database and identity services |
| Main purpose | Default group identity | Additional access permissions |

A user can have the same primary group and supplementary group membership information represented through different account database mechanisms.

# 🗁 Linux Group Database

### 🖆 `/etc/group`

The `/etc/group` file contains local group definitions.

Inspect it:

```bash
cat /etc/group
```

Example entry:

```text
developers:x:1001:alice,bob,charlie
```

The file contains four colon-separated fields.

| Position | Field | Example |
|---|---|---|
| 1 | Group name | `developers` |
| 2 | Password placeholder | `x` |
| 3 | GID | `1001` |
| 4 | Supplementary members | `alice,bob,charlie` |

The fourth field lists supplementary members. A user's primary group relationship is represented by the user's primary GID in the passwd database.

### 🖆 `/etc/gshadow`

The `/etc/gshadow` file stores protected group administration information.

A simplified entry:

```text
developers:!:alice:alice,bob,charlie
```

Its fields include:

1. Group name.
2. Group password information.
3. Group administrators.
4. Group members.

Inspect permissions:

```bash
ls -l /etc/gshadow
```

This file is normally restricted to privileged access.

### 🖆 Group Database and NSS

Linux can obtain group information from local files and external identity services.

Inspect the configuration:

```bash
cat /etc/nsswitch.conf
```

Example:

```text
group: files systemd
```

Query a group through configured identity sources:

```bash
getent group developers
```

Display all groups visible through NSS:

```bash
getent group
```

# 🗁 Inspecting Groups

### 🖆 `groups`

Displays the groups associated with a user.

Current user:

```bash
groups
```

Another user:

```bash
groups alice
```

Example output:

```text
alice : alice sudo developers docker
```

### 🖆 `id`

Displays UID, primary GID, and supplementary group information.

```bash
id alice
```

Display numeric group IDs:

```bash
id -G alice
```

Display group names:

```bash
id -Gn alice
```

Display the primary GID:

```bash
id -g alice
```

Display the primary group name:

```bash
id -gn alice
```

### 🖆 `getent`

Queries the configured group database.

Find a specific group:

```bash
getent group developers
```

Find a group by GID:

```bash
getent group 1001
```

Display all groups:

```bash
getent group
```

### 🖆 `groupmems`

On systems where the utility is installed, `groupmems` can inspect and manage group membership.

Display members:

```bash
sudo groupmems -g developers -l
```

Its availability and supported options depend on the installed account-management utilities.

### 🖆 `lid`

Some Linux distributions provide `lid` through account-management packages.

It can display groups associated with a user.

Example:

```bash
lid alice
```

This command is not universally available. Prefer `id`, `groups`, and `getent` for portable inspection.

# 🗁 Common Linux Groups

### 🖆 `sudo`

The `sudo` group is commonly used on Debian-based systems to identify users authorized to execute administrative commands through sudoers policy.

Inspect:

```bash
getent group sudo
```

Add a user to the group:

```bash
sudo usermod -aG sudo alice
```

The actual authorization depends on sudoers configuration.

### 🖆 `wheel`

The `wheel` group is commonly used by distributions such as Fedora and Arch Linux for administrative privilege policies.

Inspect:

```bash
getent group wheel
```

Add a user:

```bash
sudo usermod -aG wheel alice
```

The group grants administrative privileges only when the relevant policy is configured to recognize it.

### 🖆 `www-data`

On many Debian-based systems, `www-data` is used by web server processes.

Inspect:

```bash
getent group www-data
```

It may be associated with web server access to application files and directories.

### 🖆 `docker`

The `docker` group is commonly used to allow users to access the Docker daemon through its Unix socket.

Inspect:

```bash
getent group docker
```

Membership can grant powerful control over the host through the Docker daemon. It should be treated as a highly privileged permission, not an ordinary convenience group.

### 🖆 `audio`

The `audio` group may control access to audio devices on systems that use traditional group-based device permissions.

Inspect:

```bash
getent group audio
```

Modern desktop systems may manage device access through additional mechanisms.

### 🖆 `video`

The `video` group may provide access to graphics and video-related devices.

Inspect:

```bash
getent group video
```

Modern systems may also use dynamic device permissions and session management.

### 🖆 `plugdev`

Some distributions use `plugdev` for access to certain removable devices.

Its availability and purpose vary by distribution.

### 🖆 `adm`

On some Debian-based systems, the `adm` group provides access to selected system logs.

Inspect:

```bash
getent group adm
```

Group membership should be granted only when the user needs the associated information.

# 🗁 Group-Based File Permissions

### 🖆 File Group Ownership

Every Linux file has an owner and an associated group.

Example:

```bash
ls -l project.txt
```

Possible output:

```text
-rw-rw-r-- 1 alice developers 2048 Nov 27 10:00 project.txt
```

Interpretation:

| Field | Value | Meaning |
|---|---|---|
| Owner | `alice` | File owner |
| Group | `developers` | File group |
| Owner permissions | `rw-` | Read and write |
| Group permissions | `rw-` | Read and write |
| Other permissions | `r--` | Read only |

### 🖆 Group Read Permission

When a file has group read permission, members of the associated group can read the file, subject to other access-control mechanisms.

Example:

```bash
chmod 640 project.txt
```

Permissions:

```text
-rw-r-----
```

### 🖆 Group Write Permission

Group write permission allows members of the file's group to modify the file, provided other access controls permit it.

Example:

```bash
chmod 660 project.txt
```

Permissions:

```text
-rw-rw----
```

### 🖆 Group Execute Permission

For executable files, group execute permission allows eligible group members to execute the file.

Example:

```bash
chmod 750 deploy.sh
```

Permissions:

```text
-rwxr-x---
```

For directories, execute permission allows traversal and access to entries when the other required permissions are satisfied.

### 🖆 Group Ownership with `chgrp`

Change a file's group:

```bash
sudo chgrp developers project.txt
```

Verify:

```bash
ls -l project.txt
```

Change the group recursively:

```bash
sudo chgrp -R developers /srv/projects
```

Recursive ownership changes should be applied carefully because they affect every matching item below the target directory.

### 🖆 Group Ownership with `chown`

Change both owner and group:

```bash
sudo chown alice:developers project.txt
```

Change only the group:

```bash
sudo chown :developers project.txt
```

Inspect ownership:

```bash
stat project.txt
```

# 🗁 Shared Directories and Group Collaboration

### 🖆 Creating a Shared Project Group

Suppose a development team has three users:

```text
alice
bob
charlie
```

Create a group:

```bash
sudo groupadd developers
```

Add the users:

```bash
sudo usermod -aG developers alice
sudo usermod -aG developers bob
sudo usermod -aG developers charlie
```

Verify:

```bash
getent group developers
```

### 🖆 Create a Shared Directory

Create a project directory:

```bash
sudo mkdir -p /srv/projects
```

Assign group ownership:

```bash
sudo chown root:developers /srv/projects
```

Set permissions:

```bash
sudo chmod 2770 /srv/projects
```

The permission `2770` includes the setgid bit.

Result:

```text
drwxrws---
```

### 🖆 Understanding the Setgid Bit on Directories

When the setgid bit is enabled on a directory, newly created files and subdirectories generally inherit the directory's group rather than the creator's primary group.

This helps maintain consistent group ownership in shared project directories.

Example:

```bash
sudo chmod g+s /srv/projects
```

Inspect:

```bash
ls -ld /srv/projects
```

### 🖆 Group Collaboration Workflow

```text
developers Group
       |
       ├── alice
       ├── bob
       └── charlie
              |
              v
       /srv/projects
              |
              v
       Shared Group Ownership
              |
              v
       Collaborative File Access
```

### 🖆 Setgid and Group Inheritance

Consider:

```text
drwxrws--- root developers /srv/projects
```

When Alice creates a file in the directory, the file's group will generally be `developers`.

This does not automatically guarantee that every group member can modify the file. The file's permission bits, default ACLs, and application behavior also matter.

# 🗁 Managing Group Membership

### 🖆 Add a User to a Supplementary Group

Use:

```bash
sudo usermod -aG developers alice
```

The options mean:

* `-a`: Append to the existing supplementary groups.
* `-G`: Specify supplementary groups.

The `-a` option is important because omitting it can replace the user's existing supplementary group list.

### 🖆 Verify Group Membership

Run:

```bash
id alice
groups alice
```

The updated membership may not appear in an already-running login session.

A new login session is normally required for the user's processes to receive the updated supplementary group list.

### 🖆 Add Multiple Groups

A user can be added to multiple supplementary groups:

```bash
sudo usermod -aG developers,docker alice
```

This preserves existing supplementary group memberships while adding the specified groups.

### 🖆 Remove a User from a Group

Use:

```bash
sudo gpasswd -d alice developers
```

Verify:

```bash
id alice
```

This removes the user from the supplementary membership list for that group. It does not change the user's primary GID.

### 🖆 Replace Supplementary Groups

The following command replaces a user's supplementary group list:

```bash
sudo usermod -G developers alice
```

Use it only when intentionally replacing existing supplementary memberships.

It can remove important access, including administrative access.

### 🖆 Change a User's Primary Group

Use:

```bash
sudo usermod -g developers alice
```

This changes the primary GID associated with the account.

It does not automatically change the group ownership of existing files.

### 🖆 Change a Group Name

Use:

```bash
sudo groupmod -n engineering developers
```

Verify:

```bash
getent group engineering
```

### 🖆 Change a Group GID

Use:

```bash
sudo groupmod -g 2000 engineering
```

Before changing a GID, inspect files and directories owned by the old GID. Existing filesystem ownership is stored numerically and may require separate migration.

### 🖆 Delete a Group

Use:

```bash
sudo groupdel engineering
```

A group generally cannot be deleted while it is the primary group of an existing user.

Before deleting a group, inspect:

* Its members.
* Users whose primary GID is the group.
* Files owned by the group.
* Application configurations referencing it.
* Service dependencies.

# 🗁 Group Permissions and Umask

### 🖆 Understanding Umask

The umask controls which permission bits are removed when new files and directories are created.

Inspect it:

```bash
umask
```

Example:

```text
0022
```

A umask of `0022` normally produces:

* Regular files: `644`.
* Directories: `755`.

The starting permission modes are typically `666` for regular files and `777` for directories.

### 🖆 Group Collaboration and Umask

A shared project directory may need group write access.

A umask of `0002` commonly produces:

* Regular files: `664`.
* Directories: `775`.

Set it for the current shell:

```bash
umask 0002
```

Inspect:

```bash
umask
```

The umask affects newly created files and directories, not existing permissions.

### 🖆 Setgid with Umask

For collaborative directories:

```bash
sudo chown root:developers /srv/projects
sudo chmod 2775 /srv/projects
```

Then use:

```bash
umask 0002
```

New entries commonly receive group-write permissions and inherit the directory's group.

The resulting permissions can still be affected by application-specific creation modes and default ACLs.

# 🗁 Group Administration Commands

### 🖆 `groupadd`

Creates a new group.

```bash
sudo groupadd developers
```

Create a group with a specific GID:

```bash
sudo groupadd -g 1500 developers
```

### 🖆 `groupmod`

Modifies group properties.

Rename a group:

```bash
sudo groupmod -n engineering developers
```

Change its GID:

```bash
sudo groupmod -g 1600 engineering
```

### 🖆 `groupdel`

Deletes a group:

```bash
sudo groupdel engineering
```

### 🖆 `gpasswd`

Manages group membership and group administration.

Add a member:

```bash
sudo gpasswd -a alice developers
```

Remove a member:

```bash
sudo gpasswd -d alice developers
```

### 🖆 `usermod`

Modifies user account settings.

Add supplementary group membership:

```bash
sudo usermod -aG developers alice
```

Change primary group:

```bash
sudo usermod -g developers alice
```

### 🖆 `newgrp`

Starts a new shell with a different effective group identity.

Example:

```bash
newgrp developers
```

Inspect the current group identity:

```bash
id
```

Exit the new shell:

```bash
exit
```

`newgrp` is useful when a process needs to use a different group identity without starting a completely new login session.

# 🗁 Troubleshooting Group Membership

### 🖆 Group Membership Does Not Appear

Inspect:

```bash
id alice
getent group developers
```

If the group membership was recently changed, start a new login session.

### 🖆 Permission Denied in Shared Directory

Inspect:

```bash
ls -ld /srv/projects
id
```

Check:

* Directory ownership.
* Group membership.
* Directory permissions.
* Setgid configuration.
* ACL entries.
* Active process credentials.

### 🖆 New Files Have the Wrong Group

Inspect:

```bash
ls -ld /srv/projects
```

Enable setgid if required:

```bash
sudo chmod g+s /srv/projects
```

Verify the creating user's group memberships:

```bash
id alice
```

Check whether the directory has ACLs:

```bash
getfacl /srv/projects
```

### 🖆 Group Write Permission Is Missing

Inspect:

```bash
ls -l project.txt
```

Grant group write permission when appropriate:

```bash
chmod g+w project.txt
```

Verify:

```bash
ls -l project.txt
```

### 🖆 User Cannot Access a Device

Inspect device ownership and permissions:

```bash
ls -l /dev/example
```

Check the user's groups:

```bash
id alice
```

Some device access policies use groups, while modern desktop systems may use additional session-based device management.

# 🗁 Security Best Practices

### 🖆 Apply Least Privilege

Only add users to groups they actually need.

Avoid granting broad administrative access through groups without understanding the consequences.

### 🖆 Review Privileged Groups

Regularly review membership in groups such as:

* `sudo`
* `wheel`
* `docker`
* `disk`
* `adm`

Some of these groups provide access to sensitive system resources.

### 🖆 Use Dedicated Application Groups

For production services, create dedicated groups when shared resource access is required.

For example:

```text
application
├── application-service
├── application-deployment
└── application-logs
```

This separates different operational responsibilities.

### 🖆 Avoid Unnecessary Shared Membership

Do not place unrelated applications or teams in the same group simply for convenience.

Separate groups make permission boundaries easier to understand and audit.

### 🖆 Audit Group Membership

Inspect group membership:

```bash
getent group
```

Inspect important groups:

```bash
getent group sudo
getent group wheel
getent group docker
```

Investigate unexpected memberships.

### 🖆 Understand Privileged Groups

Membership in `docker` can provide control over the Docker daemon and may effectively grant root-equivalent capabilities on the host.

Likewise, direct access to storage devices can expose sensitive data or permit destructive changes.

Group membership should be treated as an access-control decision.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Existing Groups

Run:

```bash
getent group
```

Identify:

* Group names.
* GIDs.
* Supplementary members.

### 🖆 Exercise: Inspect Your Group Membership

Run:

```bash
groups
id
id -Gn
id -G
```

Identify your primary and supplementary groups.

### 🖆 Exercise: Create a Test Group

Create a group:

```bash
sudo groupadd testgroup
```

Inspect it:

```bash
getent group testgroup
```

Delete it after testing:

```bash
sudo groupdel testgroup
```

### 🖆 Exercise: Create a Shared Project Directory

Create a group:

```bash
sudo groupadd projectteam
```

Create a directory:

```bash
sudo mkdir -p /srv/projectteam
```

Assign ownership:

```bash
sudo chown root:projectteam /srv/projectteam
```

Enable setgid:

```bash
sudo chmod 2770 /srv/projectteam
```

Inspect:

```bash
ls -ld /srv/projectteam
```

### 🖆 Exercise: Test Group Inheritance

Create a test user and add it to the project group on a test system:

```bash
sudo useradd -m testuser
sudo usermod -aG projectteam testuser
```

Start a new session:

```bash
sudo -iu testuser
```

Create a file:

```bash
touch /srv/projectteam/test.txt
```

Inspect its group ownership from another session:

```bash
ls -l /srv/projectteam/test.txt
```

The file should inherit the directory's group when the directory's setgid behavior applies.

### 🖆 Exercise: Test Umask

Run:

```bash
umask 0002

touch umask-test.txt
mkdir umask-test-dir

ls -l umask-test.txt
ls -ld umask-test-dir
```

Explain why the resulting file and directory permissions differ.

### 🖆 Exercise: Test Group Membership Changes

On a test account:

```bash
sudo groupadd qa-team
sudo usermod -aG qa-team testuser
```

Inspect:

```bash
id testuser
getent group qa-team
```

Remove the user:

```bash
sudo gpasswd -d testuser qa-team
```

Verify the updated membership.

### 🖆 Exercise: Audit Privileged Groups

Run:

```bash
getent group sudo
getent group wheel
getent group docker
getent group disk
```

Identify which groups exist and explain the security implications of their membership.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a Linux group?
2. What is a GID?
3. What is the difference between a primary group and a supplementary group?
4. Where is a user's primary GID stored?
5. What information does `/etc/group` contain?
6. What is the purpose of `/etc/gshadow`?
7. How does NSS resolve group information?
8. What does `groups` display?
9. What does `id -Gn` display?
10. What does `getent group` do?
11. What is the purpose of the `sudo` group?
12. What is the `wheel` group commonly used for?
13. Why can membership in the `docker` group be dangerous?
14. How do you add a user to a supplementary group without removing existing memberships?
15. What is the difference between `-g` and `-G` in `usermod`?
16. Why is the `-a` option important with `usermod -G`?
17. What does `gpasswd -d` do?
18. What is the purpose of the setgid bit on a directory?
19. How does umask affect newly created files?
20. What is the difference between `2770` and `0770` directory permissions?
21. Why might a user need to start a new login session after group membership changes?
22. Why does changing a group GID require careful filesystem ownership management?
23. How can you identify files owned by a particular group?
24. Why should unrelated applications use separate groups?
25. How can group membership be audited for security?

# 🗁 Key Takeaways

* Linux groups organize users and simplify access control.
* Every group has a name and numeric GID.
* Each user has one primary group and can belong to multiple supplementary groups.
* `/etc/group` stores local group definitions and supplementary membership information.
* `/etc/gshadow` stores protected group administration information.
* NSS controls group information lookup.
* `id`, `groups`, and `getent` are important group-inspection commands.
* `groupadd`, `groupmod`, and `groupdel` manage group definitions.
* `usermod` and `gpasswd` manage group membership.
* `chgrp` and `chown` manage group ownership.
* The setgid bit helps maintain group ownership in shared directories.
* Umask influences the permissions of newly created files and directories.
* Group membership changes generally require a new login session to affect newly started processes.
* Privileged groups must be managed carefully.
* Dedicated groups improve security and simplify collaboration.
* Least privilege should guide every group-membership decision.
