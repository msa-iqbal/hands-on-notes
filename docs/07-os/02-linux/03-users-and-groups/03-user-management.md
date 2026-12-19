# Linux User Management

Linux user management involves creating, modifying, inspecting, securing, and deleting user accounts.

System administrators use user-management tools to control who can access a system, which resources users can access, and what actions they are authorized to perform.

Linux provides command-line utilities such as `useradd`, `usermod`, `userdel`, `passwd`, and `chage` to manage local user accounts.

This document covers practical user administration workflows and the underlying account-management concepts.

# 🗁 User Management Fundamentals

### 🖆 What Is User Management?

User management is the process of administering user accounts throughout their lifecycle.

Typical operations include:

* Creating user accounts.
* Assigning UIDs and primary groups.
* Creating home directories.
* Configuring login shells.
* Managing supplementary group membership.
* Setting and changing passwords.
* Locking and unlocking accounts.
* Configuring account expiration.
* Deleting accounts.
* Auditing account information.

### 🖆 User Account Lifecycle

A typical account lifecycle looks like this:

```text
Account Creation
       |
       v
Account Configuration
       |
       v
Password and Authentication
       |
       v
Normal Account Usage
       |
       v
Permission and Group Changes
       |
       v
Account Locking or Suspension
       |
       v
Account Deletion
```

Not every account follows every stage. Service accounts, temporary accounts, and administrative accounts may have different lifecycles.

### 🖆 Important User Management Files

| File | Purpose |
|---|---|
| `/etc/passwd` | User account information |
| `/etc/shadow` | Password hashes and password-aging information |
| `/etc/group` | Group definitions |
| `/etc/gshadow` | Protected group administration information |
| `/etc/login.defs` | User and login defaults |
| `/etc/default/useradd` | Default settings for `useradd` on systems that use it |
| `/etc/skel/` | Default files copied into new home directories |
| `/etc/shells` | Valid login shell list |

These files are normally managed through dedicated administrative commands rather than edited directly.

# 🗁 Creating User Accounts

### 🖆 `useradd`

`useradd` creates a new Linux user account.

Basic syntax:

```bash
sudo useradd username
```

Example:

```bash
sudo useradd alice
```

This creates the account, but the exact defaults depend on the distribution and configuration.

Depending on the system, a home directory may not be created automatically.

### 🖆 Create a User with a Home Directory

Use the `-m` option:

```bash
sudo useradd -m alice
```

This creates:

```text
/home/alice/
```

The directory is normally initialized using files from `/etc/skel/`.

Inspect:

```bash
ls -la /home/alice
```

### 🖆 Create a User with a Specific Shell

Use `-s`:

```bash
sudo useradd -m -s /bin/bash alice
```

This creates the account with Bash as its configured login shell.

Other examples:

```bash
sudo useradd -m -s /bin/zsh developer
sudo useradd -m -s /bin/sh operator
```

The selected shell must exist on the system and should be appropriate for the account.

### 🖆 Create a User with a Specific UID

Use `-u`:

```bash
sudo useradd -m -u 1500 alice
```

Inspect:

```bash
id alice
```

A UID must be unique within the relevant identity namespace.

Avoid assigning arbitrary UIDs without checking the system's configured UID allocation policy.

### 🖆 Create a User with a Specific Primary Group

Use `-g`:

```bash
sudo useradd -m -g developers alice
```

The `developers` group must already exist.

Alternatively, specify a numeric GID:

```bash
sudo useradd -m -g 1001 alice
```

### 🖆 Create a User with Supplementary Groups

Use `-G`:

```bash
sudo useradd -m -G developers,docker alice
```

This assigns the specified supplementary groups during account creation.

The groups must already exist.

### 🖆 Create a User with a Comment

Use `-c`:

```bash
sudo useradd -m -c "Alice Developer" alice
```

The comment is stored in the GECOS field of `/etc/passwd`.

Inspect:

```bash
getent passwd alice
```

### 🖆 Create a User with a Custom Home Directory

Use `-d`:

```bash
sudo useradd -m -d /srv/users/alice alice
```

This configures `/srv/users/alice` as the user's home directory.

The `-m` option requests creation of the directory.

### 🖆 Create a System User

Use `-r`:

```bash
sudo useradd -r -s /usr/sbin/nologin application
```

System accounts are generally intended for services rather than interactive users.

The selected UID range and account defaults depend on the distribution.

### 🖆 Create a User with Multiple Options

Example:

```bash
sudo useradd \
    -m \
    -u 1500 \
    -g developers \
    -G docker \
    -s /bin/bash \
    -c "Alice Developer" \
    alice
```

Inspect the result:

```bash
id alice
getent passwd alice
ls -ld /home/alice
```

# 🗁 Setting and Managing Passwords

### 🖆 `passwd`

The `passwd` command manages user passwords.

Set a password for a user:

```bash
sudo passwd alice
```

The administrator is prompted to enter and confirm the new password.

Change the current user's password:

```bash
passwd
```

### 🖆 Password Information

Inspect account password status:

```bash
sudo passwd -S alice
```

Possible status indicators include:

* `P`: A usable password is set.
* `L`: The password is locked.
* `NP`: No password is set.

Exact output formatting depends on the implementation.

### 🖆 Lock a User Password

Use:

```bash
sudo passwd -l alice
```

This locks password-based authentication by modifying the password field in the shadow database.

It does not necessarily disable every authentication method.

For example, SSH key authentication may remain available depending on SSH and account policy.

### 🖆 Unlock a User Password

Use:

```bash
sudo passwd -u alice
```

Inspect the account:

```bash
sudo passwd -S alice
```

Unlocking restores the previous usable password hash when the account has a valid one.

### 🖆 Delete a User Password

Use:

```bash
sudo passwd -d alice
```

This removes the stored password hash.

An account with no password hash is not automatically a secure passwordless account. Authentication behavior depends on the login service and system policy.

Do not use this as a substitute for a properly configured authentication mechanism.

# 🗁 Modifying User Accounts

### 🖆 `usermod`

`usermod` modifies existing user account properties.

Basic syntax:

```bash
sudo usermod [options] username
```

Common operations include:

* Changing usernames.
* Changing home directories.
* Changing login shells.
* Changing UIDs.
* Changing primary groups.
* Adding supplementary groups.
* Locking and unlocking accounts.
* Changing account expiration.

### 🖆 Change a Username

Use `-l`:

```bash
sudo usermod -l alice-new alice
```

This changes the login name from `alice` to `alice-new`.

The existing home directory is not automatically renamed by this operation.

Inspect:

```bash
getent passwd alice-new
```

### 🖆 Change a User's Home Directory

Use `-d`:

```bash
sudo usermod -d /home/alice-new alice-new
```

This changes the configured home-directory path but does not automatically move the existing files.

To move the home directory and update its contents:

```bash
sudo usermod -d /home/alice-new -m alice-new
```

Inspect:

```bash
getent passwd alice-new
ls -ld /home/alice-new
```

### 🖆 Change a Login Shell

Use `-s`:

```bash
sudo usermod -s /bin/zsh alice
```

Verify:

```bash
getent passwd alice
```

The new shell must exist and be suitable for the intended account.

### 🖆 Change a User's UID

Use `-u`:

```bash
sudo usermod -u 1600 alice
```

This changes the UID associated with the account.

Existing files retain their numeric ownership until their ownership is updated.

Before changing a UID, inspect files owned by the old UID and plan the ownership migration.

### 🖆 Change a Primary Group

Use `-g`:

```bash
sudo usermod -g developers alice
```

This changes the user's primary GID.

It does not automatically change the group ownership of existing files.

### 🖆 Add Supplementary Groups

Use `-aG`:

```bash
sudo usermod -aG developers,docker alice
```

The `-a` option appends the specified groups instead of replacing the existing supplementary group list.

This distinction is important.

Without `-a`, existing supplementary memberships can be removed.

### 🖆 Replace Supplementary Groups

Use `-G` without `-a` only when intentionally replacing the existing supplementary group list.

```bash
sudo usermod -G developers alice
```

Inspect the result:

```bash
id alice
```

### 🖆 Change Account Comment

Use `-c`:

```bash
sudo usermod -c "Senior Developer" alice
```

Verify:

```bash
getent passwd alice
```

### 🖆 Lock an Account

Use:

```bash
sudo usermod -L alice
```

This locks the password field.

### 🖆 Unlock an Account

Use:

```bash
sudo usermod -U alice
```

Unlocking the password does not necessarily reverse account expiration, shell restrictions, or other authentication policies.

### 🖆 Set an Account Expiration Date

Use `-e`:

```bash
sudo usermod -e 2027-01-31 alice
```

The account expiration date uses the `YYYY-MM-DD` format.

Inspect:

```bash
sudo chage -l alice
```

Remove the expiration date:

```bash
sudo usermod -e "" alice
```

### 🖆 Rename a User and Move Its Home Directory

A coordinated rename may involve:

```bash
sudo usermod -l alice-new alice
sudo usermod -d /home/alice-new -m alice-new
```

Inspect:

```bash
getent passwd alice-new
ls -ld /home/alice-new
```

Perform account renaming while the user is logged out and relevant processes are stopped.

Also review references to the old username or home-directory path in application configuration, scheduled jobs, SSH configuration, and other system resources.

# 🗁 Inspecting User Accounts

### 🖆 `getent passwd`

Display a specific user:

```bash
getent passwd alice
```

Display all users visible through the configured identity sources:

```bash
getent passwd
```

This can include accounts from external identity providers, not just `/etc/passwd`.

### 🖆 `id`

Inspect user and group identity:

```bash
id alice
```

Display only the UID:

```bash
id -u alice
```

Display the primary GID:

```bash
id -g alice
```

### 🖆 `groups`

Display group membership:

```bash
groups alice
```

### 🖆 `who`

Display currently logged-in users:

```bash
who
```

### 🖆 `w`

Display logged-in users and their activity:

```bash
w
```

### 🖆 `last`

Inspect historical login records:

```bash
last
```

Display the most recent ten entries:

```bash
last -n 10
```

### 🖆 `chage`

Inspect password-aging and account-expiration information:

```bash
sudo chage -l alice
```

# 🗁 Deleting User Accounts

### 🖆 `userdel`

The `userdel` command deletes a user account.

Basic syntax:

```bash
sudo userdel alice
```

This removes the account entry but does not normally remove the user's home directory or all files owned by that user.

### 🖆 Delete a User and Its Home Directory

Use `-r`:

```bash
sudo userdel -r alice
```

This requests removal of the user's home directory and mail spool, where applicable.

Before using it, confirm that important data has been backed up or transferred.

### 🖆 Check Whether a User Exists

Use:

```bash
getent passwd alice
```

Check the exit status:

```bash
if getent passwd alice > /dev/null; then
    echo "User exists"
else
    echo "User does not exist"
fi
```

### 🖆 Find Files Owned by a User

Before deleting an account, identify files associated with its UID.

```bash
sudo find / -xdev -uid 1500 -ls 2>/dev/null
```

Replace `1500` with the user's actual UID.

The `-xdev` option prevents traversal into other filesystems.

Search additional mounted filesystems separately if required.

### 🖆 Find Files Owned by a Username

Use:

```bash
sudo find / -xdev -user alice -ls 2>/dev/null
```

This helps identify files that may need to be transferred or removed.

### 🖆 Transfer File Ownership

If another user should inherit a directory:

```bash
sudo chown -R bob:bob /home/alice
```

Use this only after confirming the intended ownership and data-transfer requirements.

### 🖆 Safe Account Deletion Workflow

A controlled account-removal workflow:

1. Verify the username and UID.
2. Identify active sessions and processes.
3. Disable or lock access if necessary.
4. Back up required data.
5. Identify files owned by the account.
6. Transfer required files.
7. Review scheduled jobs and service dependencies.
8. Delete the account.
9. Verify that the account no longer exists.
10. Review remaining files and access policies.

# 🗁 Default User Configuration

### 🖆 `/etc/login.defs`

The `/etc/login.defs` file contains defaults used by certain account-management and login utilities.

Inspect:

```bash
cat /etc/login.defs
```

Relevant settings may include:

```text
UID_MIN
UID_MAX
GID_MIN
GID_MAX
PASS_MAX_DAYS
PASS_MIN_DAYS
PASS_WARN_AGE
CREATE_HOME
USERGROUPS_ENAB
```

Not every setting is honored by every utility or distribution.

### 🖆 `/etc/default/useradd`

Some distributions use `/etc/default/useradd` to define default account-creation behavior.

Inspect:

```bash
cat /etc/default/useradd
```

Possible settings include:

```text
GROUP
HOME
INACTIVE
EXPIRE
SHELL
SKEL
CREATE_MAIL_SPOOL
```

The available settings depend on the implementation.

### 🖆 Inspect `useradd` Defaults

Run:

```bash
useradd -D
```

Display configured defaults for account creation.

### 🖆 Modify `useradd` Defaults

For example, configure a default shell:

```bash
sudo useradd -D -s /bin/bash
```

Inspect the new defaults:

```bash
useradd -D
```

Changes should be made deliberately because they affect future account creation.

### 🖆 `/etc/skel`

The `/etc/skel` directory contains template files copied into newly created home directories when the creation process uses skeleton files.

Inspect:

```bash
ls -la /etc/skel
```

Example contents:

```text
/etc/skel/
├── .bashrc
├── .profile
└── .bash_logout
```

Create a custom template:

```bash
sudo touch /etc/skel/README.txt
```

New users created with home-directory initialization may receive this file.

### 🖆 Custom Skeleton Directory

Use `-k` to specify a custom skeleton directory:

```bash
sudo useradd -m -k /srv/user-skeleton alice
```

The custom directory should contain the intended template files and have suitable permissions.

# 🗁 Account Management with `chage`

### 🖆 What Is `chage`?

`chage` manages password-aging and account-expiration information.

It can configure:

* Minimum password age.
* Maximum password age.
* Warning period.
* Inactivity period.
* Account expiration date.

### 🖆 Set Maximum Password Age

Example:

```bash
sudo chage -M 90 alice
```

This configures a maximum password age of 90 days.

### 🖆 Set Minimum Password Age

Example:

```bash
sudo chage -m 1 alice
```

This configures a minimum password age of one day.

### 🖆 Set Password Expiration Warning

Example:

```bash
sudo chage -W 7 alice
```

This configures a warning period of seven days.

### 🖆 Set Account Inactivity Period

Example:

```bash
sudo chage -I 14 alice
```

This configures the account to become inactive after 14 days following password expiration.

The behavior depends on the account-aging configuration and authentication stack.

### 🖆 Set Account Expiration Date

Example:

```bash
sudo chage -E 2027-01-31 alice
```

### 🖆 Inspect All Aging Settings

Run:

```bash
sudo chage -l alice
```

This displays the account's current password-aging information.

# 🗁 Service and Non-Interactive User Accounts

### 🖆 Create a Dedicated Service Account

Applications should generally run under dedicated accounts rather than root.

Example:

```bash
sudo useradd \
    --system \
    --no-create-home \
    --shell /usr/sbin/nologin \
    application
```

This creates a system account without a home directory and with a non-interactive shell.

### 🖆 Create a Service Account with a Home Directory

Some services require a dedicated writable state directory.

Example:

```bash
sudo useradd \
    --system \
    --home-dir /var/lib/application \
    --create-home \
    --shell /usr/sbin/nologin \
    application
```

The service directory can then be configured with appropriate ownership and permissions.

### 🖆 Why Use `nologin`?

The `nologin` shell prevents ordinary interactive shell access.

Example:

```bash
getent passwd application
```

Possible result:

```text
application:x:998:998::/var/lib/application:/usr/sbin/nologin
```

This reduces unnecessary interactive access to service accounts.

However, shell restrictions alone do not replace service-specific authentication and authorization controls.

# 🗁 Administrative Automation

### 🖆 Create Multiple Users with a Shell Script

Example:

```bash
#!/usr/bin/env bash

set -euo pipefail

USERS=(
    alice
    bob
    charlie
)

for username in "${USERS[@]}"; do
    if getent passwd "$username" > /dev/null; then
        echo "User already exists: $username"
        continue
    fi

    useradd -m -s /bin/bash "$username"

    echo "Created user: $username"
done
```

Run it with administrative privileges.

This example creates accounts but does not configure passwords.

### 🖆 Create a User and Add It to a Group

Example:

```bash
#!/usr/bin/env bash

set -euo pipefail

USERNAME="developer"
GROUPNAME="developers"

if ! getent group "$GROUPNAME" > /dev/null; then
    groupadd "$GROUPNAME"
fi

if ! getent passwd "$USERNAME" > /dev/null; then
    useradd -m -s /bin/bash "$USERNAME"
fi

usermod -aG "$GROUPNAME" "$USERNAME"

echo "Account configured: $USERNAME"
```

This example checks whether the group and account exist before creating them.

### 🖆 Verify Account Configuration

Run:

```bash
id developer
getent passwd developer
getent group developers
```

Automation should always verify the resulting account state rather than assuming every command succeeded.

# 🗁 Troubleshooting User Management

### 🖆 User Already Exists

An attempt to create an existing user may fail.

Inspect:

```bash
getent passwd alice
id alice
```

Do not create another account with the same username or reuse a UID without checking existing ownership.

### 🖆 Group Does Not Exist

If account creation fails because a specified group is missing:

```bash
getent group developers
```

Create the group first:

```bash
sudo groupadd developers
```

Then create or modify the user.

### 🖆 Home Directory Was Not Created

Inspect:

```bash
getent passwd alice
ls -ld /home/alice
```

If the home directory is missing, create it and assign ownership:

```bash
sudo mkdir -p /home/alice
sudo chown alice:alice /home/alice
sudo chmod 700 /home/alice
```

Choose permissions according to the system's home-directory policy.

### 🖆 User Cannot Log In

Inspect:

```bash
getent passwd alice
sudo passwd -S alice
sudo chage -l alice
```

Check:

* Whether the account exists.
* Whether the account has a valid login shell.
* Whether the password is locked or expired.
* Whether the account has expired.
* Whether authentication policy permits login.
* Whether the login service has additional restrictions.

### 🖆 User Cannot Access Files

Inspect identity:

```bash
id alice
```

Inspect file ownership:

```bash
ls -l /path/to/file
```

Inspect directory permissions:

```bash
namei -l /path/to/file
```

Check ACLs if configured:

```bash
getfacl /path/to/file
```

### 🖆 UID Changed but File Ownership Did Not

Changing a user's UID does not automatically update every file's numeric ownership.

Inspect files owned by the old UID:

```bash
sudo find / -xdev -uid 1000 -ls 2>/dev/null
```

Update ownership only after confirming that those files should belong to the modified account.

# 🗁 Security Best Practices

### 🖆 Use Individual Accounts

Avoid sharing accounts between multiple people.

Individual accounts improve:

* Accountability.
* Auditability.
* Access revocation.
* Permission management.
* Incident investigation.

### 🖆 Avoid Direct Root Login for Routine Work

Use a regular account and controlled privilege elevation.

For example:

```bash
sudo systemctl restart nginx
```

This provides a more controlled administrative workflow than performing all work in a permanent root shell.

### 🖆 Use Dedicated Service Accounts

Run applications under dedicated accounts.

A service account should receive only the filesystem, network, and process permissions it requires.

### 🖆 Lock Unused Accounts

Unused accounts should be reviewed and disabled according to organizational policy.

Password locking can be one part of this process, but other authentication mechanisms and active sessions must also be considered.

### 🖆 Review Account Expiration

Temporary and contractor accounts should have appropriate expiration policies.

Inspect:

```bash
sudo chage -l alice
```

### 🖆 Audit UID and GID Assignments

Inspect accounts with UID zero:

```bash
getent passwd | awk -F: '$3 == 0 {print $1 ":" $3}'
```

Normally, only the root account should have UID zero.

Unexpected UID-zero accounts require investigation.

### 🖆 Protect Account Database Files

Inspect permissions:

```bash
ls -l /etc/passwd /etc/shadow /etc/group /etc/gshadow
```

Do not make sensitive account databases writable by ordinary users.

### 🖆 Keep Account Changes Auditable

Use supported administration tools and retain relevant system logs.

Avoid modifying account database files manually unless performing a carefully controlled recovery operation.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a User Account

Create a test account:

```bash
sudo useradd -m -s /bin/bash labuser
```

Set a password:

```bash
sudo passwd labuser
```

Inspect:

```bash
id labuser
getent passwd labuser
ls -la /home/labuser
```

### 🖆 Exercise: Modify a User Account

Change the comment:

```bash
sudo usermod -c "Linux Lab User" labuser
```

Change the shell:

```bash
sudo usermod -s /bin/sh labuser
```

Verify:

```bash
getent passwd labuser
```

### 🖆 Exercise: Add Supplementary Group Membership

Create a group:

```bash
sudo groupadd labteam
```

Add the test user:

```bash
sudo usermod -aG labteam labuser
```

Verify:

```bash
id labuser
groups labuser
```

### 🖆 Exercise: Configure Account Aging

Set password aging:

```bash
sudo chage -m 1 -M 90 -W 7 labuser
```

Inspect:

```bash
sudo chage -l labuser
```

### 🖆 Exercise: Lock and Unlock an Account

Lock:

```bash
sudo passwd -l labuser
```

Inspect:

```bash
sudo passwd -S labuser
```

Unlock:

```bash
sudo passwd -u labuser
```

Verify the final status.

### 🖆 Exercise: Change the Home Directory

Create a new destination:

```bash
sudo mkdir -p /srv/labuser
```

Move the home directory:

```bash
sudo usermod -d /srv/labuser -m labuser
```

Verify:

```bash
getent passwd labuser
ls -ld /srv/labuser
```

### 🖆 Exercise: Inspect User-Owned Files

Find files owned by the test account:

```bash
sudo find / -xdev -user labuser -ls 2>/dev/null
```

Identify files that would require attention before account deletion.

### 🖆 Exercise: Delete the Test Account

Remove the test account and its home directory:

```bash
sudo userdel -r labuser
```

Remove the test group if it is no longer needed:

```bash
sudo groupdel labteam
```

Verify:

```bash
getent passwd labuser
getent group labteam
```

### 🖆 Exercise: Create a Service Account

Create a system account:

```bash
sudo useradd \
    --system \
    --no-create-home \
    --shell /usr/sbin/nologin \
    labservice
```

Inspect:

```bash
id labservice
getent passwd labservice
```

Explain why a service account should generally not have interactive shell access.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is Linux user management?
2. What is the purpose of `useradd`?
3. What does the `-m` option do?
4. What is the purpose of the `-s` option?
5. How do you create a user with a specific UID?
6. What is the difference between `-g` and `-G`?
7. Why should `usermod -aG` be preferred when adding supplementary groups?
8. What is the purpose of `passwd`?
9. What happens when a password is locked?
10. Does password locking necessarily disable SSH key authentication?
11. What is the purpose of `usermod`?
12. How do you change a username?
13. How do you move a user's home directory?
14. What happens to existing file ownership when a UID changes?
15. What is the purpose of `userdel -r`?
16. Why should user-owned files be inspected before account deletion?
17. What is `/etc/login.defs`?
18. What is `/etc/default/useradd`?
19. What is `/etc/skel`?
20. What is the purpose of `chage`?
21. What is the difference between password expiration and account expiration?
22. Why are dedicated service accounts useful?
23. What does `/usr/sbin/nologin` accomplish?
24. Why should root privileges be used only when necessary?
25. How can administrators audit accounts with UID zero?

# 🗁 Key Takeaways

* Linux user management controls the complete lifecycle of user accounts.
* `useradd` creates accounts.
* `usermod` modifies existing accounts.
* `userdel` removes accounts.
* `passwd` manages password information.
* `chage` manages password aging and account expiration.
* `useradd -m` creates a home directory.
* `usermod -aG` adds supplementary groups without replacing existing memberships.
* `usermod -g` changes the primary group.
* `userdel -r` removes an account and requests removal of its home directory and mail spool.
* UID changes require careful filesystem ownership management.
* `/etc/skel` provides default home-directory templates.
* `/etc/login.defs` and `/etc/default/useradd` influence account defaults.
* Dedicated service accounts reduce unnecessary privilege.
* Account locking does not necessarily disable every authentication method.
* Account deletion should include data review, ownership transfer, and dependency checks.
* Individual accounts and least privilege improve security and accountability.
