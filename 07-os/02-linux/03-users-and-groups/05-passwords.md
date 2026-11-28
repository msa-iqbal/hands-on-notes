# Linux Password Management

Password management is an essential part of Linux user administration and system security.

Linux uses password authentication to verify user identities before granting access to accounts and protected resources.

Administrators must understand how passwords are stored, changed, verified, expired, and protected.

This document covers Linux password management, password databases, password policies, account expiration, password aging, Ubuntu terminal procedures, and administrative commands.

# 🗁 Linux Password Fundamentals

### 🖆 What Is a Linux Password?

A Linux password is an authentication secret associated with a user account.

When a user authenticates with a password, Linux verifies the supplied password against the stored password hash.

The actual plaintext password is not normally stored in the system's password database.

### 🖆 Password Authentication Process

A simplified password authentication process:

1. A user enters a username.
2. The authentication system identifies the account.
3. The user supplies a password.
4. The authentication system verifies the password against the stored password hash.
5. Authentication succeeds or fails.
6. Access is granted or denied according to authentication and authorization policies.

Linux commonly uses Pluggable Authentication Modules (PAM) to implement configurable authentication policies.

### 🖆 Password Hashing

Linux stores password hashes rather than plaintext passwords.

A password hashing function transforms a password into a derived value.

Conceptually:

```text
Plaintext password
        |
        v
Password hashing function
        |
        v
Stored password hash
```

During authentication, the supplied password is processed using the stored hash parameters and salt. The result is compared with the stored hash.

### 🖆 Password Salt

A salt is a random value used during password hashing.

It helps prevent attackers from efficiently using precomputed hash tables against multiple password records.

Modern password hashing schemes use salts and computationally expensive algorithms.

### 🖆 Password Hashing Algorithms

Linux systems may support different password hashing algorithms.

Common examples include:

| Algorithm | Description |
|---|---|
| yescrypt | Modern password hashing algorithm supported by some distributions |
| SHA-512 crypt | Password hashing scheme historically common on Linux |
| SHA-256 crypt | Another modular crypt format password hashing scheme |
| bcrypt | Adaptive password hashing algorithm |
| Argon2 | Memory-hard password hashing family |

The supported algorithms depend on the distribution, PAM configuration, and installed authentication libraries.

# 🗁 Linux Password Database

### 🖆 `/etc/passwd`

The `/etc/passwd` file contains account information.

Inspect:

```bash
cat /etc/passwd
```

Example:

```text
alice:x:1500:1500:Alice Developer:/home/alice:/bin/bash
```

The fields are:

```text
username:password:UID:GID:GECOS:home_directory:login_shell
```

The second field commonly contains `x`, indicating that the password hash is stored separately.

### 🖆 `/etc/shadow`

The `/etc/shadow` file stores password hashes and password-aging information.

Inspect with administrative privileges:

```bash
sudo cat /etc/shadow
```

Example:

```text
alice:$y$j9T$example-salt$example-hash:20400:0:99999:7:::
```

The actual hash format and values vary by system.

The general structure is:

```text
username:password:last_change:min:max:warn:inactive:expire:reserved
```

| Field | Description |
|---|---|
| Username | Account name |
| Password | Password hash or special account marker |
| Last change | Last password-change date, expressed in days since the Unix epoch |
| Minimum | Minimum days before a password can be changed again |
| Maximum | Maximum password age |
| Warning | Days before expiration when warnings begin |
| Inactive | Days after password expiration before account inactivity takes effect |
| Expire | Account expiration date, expressed in days since the Unix epoch |
| Reserved | Reserved field |

### 🖆 Shadow Password Markers

The password field may contain special values.

| Value | Meaning |
|---|---|
| `$y$...` | Example of a yescrypt password hash |
| `$6$...` | SHA-512 crypt hash |
| `$5$...` | SHA-256 crypt hash |
| `!` prefix | Password authentication is locked |
| `*` | No valid Unix password is available |
| Empty field | May permit passwordless authentication, depending on configuration |

A locked password does not necessarily disable every authentication method. SSH keys and other authentication mechanisms may still work.

### 🖆 Why `/etc/shadow` Is Protected

The shadow database contains sensitive authentication information.

Inspect permissions:

```bash
ls -l /etc/shadow
```

Typical output:

```text
-rw-r----- 1 root shadow 1200 Nov 27 10:00 /etc/shadow
```

The exact ownership and permissions vary across distributions.

Ordinary users should not be able to read password hashes.

### 🖆 Read Password Information with `getent`

Use:

```bash
getent passwd alice
```

For shadow information:

```bash
sudo getent shadow alice
```

`getent` resolves records through the configured Name Service Switch sources, which may include local files and external identity providers.

# 🗁 Changing Linux Passwords

### 🖆 `passwd`

The `passwd` command manages account passwords.

Basic syntax:

```bash
passwd
```

When executed by a user without a username argument, it normally changes that user's password.

The user is prompted for the current password and the new password.

### 🖆 Change Another User's Password

Administrators can change another account's password:

```bash
sudo passwd alice
```

The administrator enters a new password for `alice`.

The existing password is not required.

### 🖆 Set a Root Password

On systems that support direct root-password authentication:

```bash
sudo passwd root
```

This sets or changes the root account password.

Some distributions configure root password authentication differently.

### 🖆 Force a Password Change at Next Login

Use:

```bash
sudo passwd -e alice
```

This expires the password immediately.

The user must change the password at the next applicable login.

### 🖆 Check Password Status

Use:

```bash
sudo passwd -S alice
```

Example output:

```text
alice P 20400 0 99999 7 -1
```

The fields commonly represent:

* Username.
* Password status.
* Last password change.
* Minimum password age.
* Maximum password age.
* Warning period.
* Inactivity period.

The output format may vary by implementation.

### 🖆 Avoid Plaintext Password Arguments

Avoid placing plaintext passwords directly in shell commands, scripts, command-line arguments, or shell history.

Use the interactive `passwd` command instead.

# 🗁 Changing Your Ubuntu Password Using the Terminal

Ubuntu provides the `passwd` command for changing account passwords from the terminal.

Open Terminal using:

```text
Ctrl + Alt + T
```

### 🖆 Check Your Current Username

Run:

```bash
whoami
```

This displays the username of the currently logged-in account.

### 🖆 Change Your Current Ubuntu Password

Run:

```bash
passwd
```

Enter your current password, then enter the new password twice.

Example prompts:

```text
Current password:
New password:
Retype new password:
passwd: password updated successfully
```

The terminal does not display password characters while you type.

This method verifies your current password and may reject a weak four-digit numeric password because of configured password-quality policies.

### 🖆 Set an Exactly Four-Digit Numeric Password

For example, a four-digit numeric password might look like `5831`. Choose your own password rather than copying an example.

Run:

```bash
sudo passwd "$USER"
```

This changes the password for your current account.

Enter your existing sudo password when requested. Then enter the new password twice:

```text
New password:
Retype new password:
```

If successful, the terminal displays:

```text
passwd: password updated successfully
```

On a typical Ubuntu installation, an administrator-initiated password change can bypass some password-quality checks because the administrator is not required to prove knowledge of the target user's current password.

However, stricter PAM policies may still reject a short password, particularly when `pam_pwquality` is configured with `enforce_for_root`.

A four-digit numeric password has only 10,000 possible combinations, so it provides very limited protection. Prefer a longer, unique passphrase for accounts that protect important files, administrative access, or remote services.

### 🖆 Check Your Ubuntu Version

If Ubuntu rejects the password, inspect the distribution version:

```bash
lsb_release -a
```

This helps identify the system version when investigating differences in authentication configuration.

### 🖆 Inspect Password-Quality Configuration

Check relevant settings:

```bash
sudo grep -E '^[[:space:]]*(minlen|enforcing|enforce_for_root|dictcheck|usercheck)' \
  /etc/security/pwquality.conf
```

The configuration file may not exist on every installation.

If it exists, open it:

```bash
sudo nano /etc/security/pwquality.conf
```

To configure a minimum password length of four characters under `pam_pwquality`, the relevant setting is:

```ini
minlen = 4
```

Save in Nano:

1. Press `Ctrl + O`.
2. Press `Enter`.
3. Press `Ctrl + X`.

This changes the minimum-length requirement only. It does not disable every password-quality check.

Other PAM settings, such as dictionary checks, user-name checks, character-class requirements, and `pam_unix` restrictions, may still reject a four-digit numeric password.

If the password remains rejected, inspect the exact error and the active PAM configuration before changing additional authentication settings.

### 🖆 Change Another Ubuntu User's Password

If you administer multiple Ubuntu accounts, list local usernames:

```bash
cut -d: -f1 /etc/passwd
```

Reset a specific user's password:

```bash
sudo passwd username
```

Replace `username` with the actual account name.

Example:

```bash
sudo passwd iqbal
```

Enter the new password twice.

This operation does not require knowing the target user's current password, but it requires administrator privileges.

### 🖆 Recover a Forgotten Ubuntu Password

If you are already logged in through another administrator account, reset the forgotten password with:

```bash
sudo passwd username
```

If you cannot log in to any administrator account, Ubuntu's recovery mode may provide another way to reset the password.

General recovery procedure:

1. Restart the computer.
2. Open the GRUB menu. Depending on the system, press `Esc` or hold `Shift` during startup.
3. Select **Advanced options for Ubuntu**.
4. Choose a kernel entry marked **(recovery mode)**.
5. Select the root shell option.
6. Remount the root filesystem as writable:

   ```bash
   mount -o remount,rw /
   ```

7. Identify the account if necessary:

   ```bash
   ls /home
   ```

8. Reset the password:

   ```bash
   passwd username
   ```

9. Restart:

   ```bash
   reboot
   ```

The recovery procedure may differ on encrypted installations, customized boot configurations, or systems with additional security controls.

### 🖆 Check Your Ubuntu Password Status

Check the current account:

```bash
passwd -S
```

Check another account:

```bash
sudo passwd -S username
```

Common status indicators:

| Status | Meaning |
|---|---|
| `P` | A usable password is set |
| `L` | The password is locked |
| `NP` | No password is set |

These commands display password status, not the password itself.

### 🖆 Lock or Unlock an Ubuntu Password

Lock a user's password:

```bash
sudo passwd -l username
```

Unlock it:

```bash
sudo passwd -u username
```

Locking a password does not necessarily disable other authentication methods, such as SSH keys.

### 🖆 Test the New Ubuntu Password

After changing the password:

1. Save your work.
2. Press `Super + L` to lock the screen.
3. Enter your new password.
4. Confirm that Ubuntu unlocks successfully.

Keep your current session available until you have verified that the new password works.

# 🗁 Locking and Unlocking Passwords

### 🖆 Lock a User Password

Use:

```bash
sudo passwd -l alice
```

This locks password authentication for the account by modifying its shadow password field.

Inspect:

```bash
sudo passwd -S alice
```

### 🖆 Unlock a User Password

Use:

```bash
sudo passwd -u alice
```

This unlocks the password field when the account has a valid password hash.

### 🖆 Lock Passwords with `usermod`

Lock:

```bash
sudo usermod -L alice
```

Unlock:

```bash
sudo usermod -U alice
```

These commands operate on the account's password field.

### 🖆 Password Locking Versus Account Locking

Password locking and account expiration are different operations.

| Operation | Purpose |
|---|---|
| `passwd -l` | Lock password authentication |
| `passwd -u` | Unlock password authentication |
| `usermod -L` | Lock the password field |
| `usermod -U` | Unlock the password field |
| `usermod -e` | Set account expiration |
| `chage -E` | Set account expiration |

Password locking does not automatically disable SSH public-key authentication, existing sessions, or every other authentication mechanism.

For a complete account-disable procedure, administrators must consider all configured authentication methods and active sessions.

# 🗁 Password Aging and Expiration

### 🖆 What Is Password Aging?

Password aging defines how long a password remains valid and when users must change it.

Linux supports password-aging settings through the shadow database.

Typical policies include:

* Minimum password age.
* Maximum password age.
* Password expiration warnings.
* Password inactivity.
* Account expiration.

### 🖆 `chage`

The `chage` command manages password-aging information.

Basic syntax:

```bash
sudo chage [options] username
```

### 🖆 Display Password Aging Information

Use:

```bash
sudo chage -l alice
```

Example output:

```text
Last password change                    : Nov 27, 2026
Password expires                        : never
Password inactive                       : never
Account expires                         : never
Minimum number of days between changes  : 0
Maximum number of days between changes  : 99999
Number of days of warning before expiry : 7
```

Actual output depends on the account configuration.

### 🖆 Set Maximum Password Age

Use `-M`:

```bash
sudo chage -M 90 alice
```

The password must be changed after the configured maximum age.

### 🖆 Set Minimum Password Age

Use `-m`:

```bash
sudo chage -m 7 alice
```

This sets a minimum interval of seven days between password changes.

### 🖆 Set Password Expiration Warning

Use `-W`:

```bash
sudo chage -W 14 alice
```

The user receives expiration warnings during the configured warning period.

### 🖆 Set Password Inactivity Period

Use `-I`:

```bash
sudo chage -I 30 alice
```

This configures an inactivity period after password expiration.

It is not the same as account expiration.

### 🖆 Set Account Expiration Date

Use `-E`:

```bash
sudo chage -E 2027-12-31 alice
```

This sets the account's expiration date.

After the expiration date, the account is treated as expired for applicable login authentication.

To remove an account expiration date:

```bash
sudo chage -E -1 alice
```

### 🖆 Force Password Change at Next Login

Use:

```bash
sudo chage -d 0 alice
```

This sets the last password-change date to the Unix epoch, forcing a password change at the next applicable login.

### 🖆 Configure a Complete Password Aging Policy

Example:

```bash
sudo chage -m 1 -M 90 -W 14 -I 30 alice
```

This configures:

* Minimum password age: 1 day.
* Maximum password age: 90 days.
* Warning period: 14 days.
* Inactivity period: 30 days after password expiration.

Verify:

```bash
sudo chage -l alice
```

# 🗁 Password Policies

### 🖆 What Is a Password Policy?

A password policy defines requirements for account passwords.

It may include:

* Minimum password length.
* Password complexity.
* Password history.
* Password reuse restrictions.
* Password expiration.
* Failed-login controls.
* Account lockout rules.

Linux distributions commonly implement password policies through PAM and related configuration files.

### 🖆 PAM Password Configuration

PAM stands for Pluggable Authentication Modules.

It provides a modular framework for authentication and account-management policies.

Common configuration locations include:

```text
/etc/pam.d/
/etc/security/
```

Inspect the PAM configuration directory:

```bash
ls -l /etc/pam.d/
```

The main configuration files differ by distribution.

For example:

* Debian and Ubuntu commonly use `common-auth` and `common-password`.
* RHEL-family distributions commonly use `system-auth` and `password-auth`, often managed through `authselect`.

Do not assume that one distribution's PAM configuration applies to another.

### 🖆 Password Quality with `pam_pwquality`

The `pam_pwquality` module can enforce password-quality requirements.

Configuration commonly resides in:

```text
/etc/security/pwquality.conf
```

Example policy:

```ini
minlen = 12
minclass = 3
maxrepeat = 3
```

These settings represent:

* Minimum length: 12 characters.
* Minimum character classes: 3.
* Maximum consecutive repeated characters: 3.

The module must also be enabled in the applicable PAM password stack.

### 🖆 Password History with `pam_pwhistory`

The `pam_pwhistory` module can prevent users from reusing recent passwords.

Example PAM configuration concept:

```text
password required pam_pwhistory.so remember=5
```

This example illustrates a history depth of five passwords.

The exact configuration and control flags must match the distribution's PAM stack.

### 🖆 Failed Login Restrictions

Linux systems can restrict authentication after repeated failed login attempts.

Possible mechanisms include:

* `pam_faillock`.
* `pam_tally2` on older systems.
* SSH authentication restrictions.
* Identity-provider policies.

For example, inspect failed-login records when `pam_faillock` is configured:

```bash
sudo faillock --user alice
```

Reset applicable failure records:

```bash
sudo faillock --user alice --reset
```

These commands depend on the distribution and PAM configuration.

### 🖆 Password Policy and Modern Security

Password security should emphasize:

* Long passwords or passphrases.
* Unique passwords for different services.
* Secure password hashing.
* Multi-factor authentication where available.
* Protection against password reuse.
* Monitoring suspicious authentication activity.
* Secure account recovery procedures.

Mandatory periodic password changes are not always beneficial when there is no evidence of compromise. Password changes should be required when credentials are compromised or when organizational policy and applicable compliance requirements demand them.

# 🗁 Root Password Management

### 🖆 Root Account Password

The root account is the traditional Linux superuser account.

It normally has UID `0`.

Inspect:

```bash
getent passwd root
```

Set or change its password:

```bash
sudo passwd root
```

### 🖆 Lock the Root Password

Use:

```bash
sudo passwd -l root
```

This disables password authentication for the root account.

It does not necessarily disable all root access mechanisms.

### 🖆 Unlock the Root Password

Use:

```bash
sudo passwd -u root
```

This unlocks a previously locked password field when a valid password hash is available.

### 🖆 Root Access Through `sudo`

Many distributions encourage administrative access through `sudo`.

Example:

```bash
sudo apt update
```

Instead of logging in directly as root, an authorized user executes individual administrative commands.

Inspect sudo permissions:

```bash
sudo -l
```

### 🖆 Root Account Security

Administrative best practices include:

* Restrict direct root login where practical.
* Use individual administrative accounts.
* Grant only necessary sudo permissions.
* Protect authentication credentials.
* Audit administrative access.
* Use multi-factor authentication where supported.

# 🗁 Password Management with Configuration Tools

### 🖆 `login.defs`

The `/etc/login.defs` file contains default settings used by account-management utilities.

Inspect:

```bash
cat /etc/login.defs
```

Relevant settings may include:

```text
PASS_MAX_DAYS
PASS_MIN_DAYS
PASS_WARN_AGE
```

Example:

```text
PASS_MAX_DAYS 90
PASS_MIN_DAYS 1
PASS_WARN_AGE 14
```

These settings can influence default password-aging values for newly created accounts.

They do not necessarily update existing users.

### 🖆 Set Defaults for New Accounts

Edit the appropriate settings in:

```text
/etc/login.defs
```

Then create a test account:

```bash
sudo useradd -m testuser
```

Inspect its password-aging information:

```bash
sudo chage -l testuser
```

The resulting values depend on distribution defaults and account-creation configuration.

### 🖆 Configure Defaults with `useradd`

The `useradd` command can also accept password-aging options.

Example:

```bash
sudo useradd -m -K PASS_MAX_DAYS=90 testuser
```

The `-K` option overrides selected defaults for that account-creation operation on implementations that support it.

Inspect the resulting account:

```bash
sudo chage -l testuser
```

# 🗁 SSH and Password Authentication

### 🖆 SSH Password Authentication

SSH can authenticate users through passwords.

Inspect the SSH server configuration:

```bash
sudo grep -E '^(PasswordAuthentication|PermitRootLogin)' /etc/ssh/sshd_config
```

The effective configuration may also be influenced by included configuration files and `Match` blocks.

### 🖆 Disable SSH Password Authentication

An administrator may configure:

```text
PasswordAuthentication no
```

This disables password authentication through SSH when the effective SSH configuration applies it.

SSH public-key authentication can remain available.

Before reloading SSH configuration, ensure that an alternative administrative access method is working.

### 🖆 Allow SSH Public-Key Authentication

A common SSH configuration is:

```text
PubkeyAuthentication yes
PasswordAuthentication no
```

Validate the configuration:

```bash
sudo sshd -t
```

Reload the service using the service manager appropriate for the distribution:

```bash
sudo systemctl reload ssh
```

On some distributions, the service is named `sshd` instead:

```bash
sudo systemctl reload sshd
```

### 🖆 Test SSH Authentication

From a client:

```bash
ssh alice@192.0.2.10
```

For explicit public-key authentication:

```bash
ssh -i ~/.ssh/id_ed25519 alice@192.0.2.10
```

SSH authentication is separate from local password authentication, so disabling a user's password does not automatically disable SSH key access.

# 🗁 Password Troubleshooting

### 🖆 User Cannot Log In

Inspect the account:

```bash
id alice
getent passwd alice
sudo passwd -S alice
sudo chage -l alice
```

Check:

* Whether the account exists.
* Whether the password is locked.
* Whether the account has expired.
* Whether the password has expired.
* Whether the login shell is valid.
* Whether the authentication service is functioning.

### 🖆 Password Has Expired

Inspect:

```bash
sudo chage -l alice
```

Force a password change if required:

```bash
sudo passwd -e alice
```

Or:

```bash
sudo chage -d 0 alice
```

### 🖆 Password Is Locked

Inspect:

```bash
sudo passwd -S alice
```

Unlock when appropriate:

```bash
sudo passwd -u alice
```

### 🖆 User Account Has Expired

Inspect:

```bash
sudo chage -l alice
```

Remove account expiration if the account should remain active:

```bash
sudo chage -E -1 alice
```

### 🖆 Inspect Authentication Logs

On systems using systemd journal:

```bash
sudo journalctl -u ssh
```

Some systems use `sshd`:

```bash
sudo journalctl -u sshd
```

Authentication events may also be recorded in:

```text
/var/log/auth.log
/var/log/secure
```

Typical usage:

```bash
sudo tail -f /var/log/auth.log
```

Or:

```bash
sudo tail -f /var/log/secure
```

The log location depends on the distribution and logging configuration.

### 🖆 Check PAM Configuration

Inspect relevant files:

```bash
ls -l /etc/pam.d/
```

Then inspect the authentication and password-management stack used by the relevant service.

A misconfigured PAM stack can prevent otherwise valid users from authenticating.

# 🗁 Password Management Commands Reference

### 🖆 Essential Commands

| Command | Purpose |
|---|---|
| `passwd` | Change a password |
| `passwd username` | Change another user's password as an administrator |
| `passwd -S` | Display password status |
| `passwd -l` | Lock password authentication |
| `passwd -u` | Unlock password authentication |
| `passwd -e` | Expire a password immediately |
| `chage -l` | Display password-aging information |
| `chage -m` | Set minimum password age |
| `chage -M` | Set maximum password age |
| `chage -W` | Set password-expiration warning period |
| `chage -I` | Set password inactivity period |
| `chage -E` | Set account expiration date |
| `chage -d 0` | Force password change at next applicable login |
| `usermod -L` | Lock a password |
| `usermod -U` | Unlock a password |
| `getent shadow` | Resolve shadow database information |
| `faillock` | Inspect or reset failure records when configured |
| `sudo -l` | Display sudo privileges |

### 🖆 Common Administration Examples

```bash
# Change your password
passwd

# Change another user's password
sudo passwd alice

# Check password status
sudo passwd -S alice

# Lock a password
sudo passwd -l alice

# Unlock a password
sudo passwd -u alice

# Force a password change
sudo passwd -e alice

# Display password aging
sudo chage -l alice

# Set maximum password age
sudo chage -M 90 alice

# Set minimum password age
sudo chage -m 1 alice

# Set password warning period
sudo chage -W 14 alice

# Set inactivity period
sudo chage -I 30 alice

# Set account expiration
sudo chage -E 2027-12-31 alice

# Remove account expiration
sudo chage -E -1 alice
```

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Test User

Create an account:

```bash
sudo useradd -m -s /bin/bash passwordtest
```

Set its password:

```bash
sudo passwd passwordtest
```

Inspect:

```bash
getent passwd passwordtest
sudo passwd -S passwordtest
```

### 🖆 Exercise: Inspect Shadow Information

Inspect the account's shadow entry:

```bash
sudo getent shadow passwordtest
```

Identify:

* Password hash field.
* Last password-change date.
* Minimum password age.
* Maximum password age.
* Warning period.
* Inactivity period.
* Account expiration.

Do not share the actual password hash in logs, tickets, or public documentation.

### 🖆 Exercise: Configure Password Aging

Set the following policy:

* Minimum password age: 1 day.
* Maximum password age: 60 days.
* Warning period: 10 days.
* Inactivity period: 15 days.

Execute:

```bash
sudo chage -m 1 -M 60 -W 10 -I 15 passwordtest
```

Verify:

```bash
sudo chage -l passwordtest
```

### 🖆 Exercise: Force a Password Change

Execute:

```bash
sudo chage -d 0 passwordtest
```

Inspect:

```bash
sudo chage -l passwordtest
```

Test authentication through an appropriate login session.

### 🖆 Exercise: Lock and Unlock the Password

Lock:

```bash
sudo passwd -l passwordtest
```

Inspect:

```bash
sudo passwd -S passwordtest
```

Unlock:

```bash
sudo passwd -u passwordtest
```

Inspect again.

### 🖆 Exercise: Configure Account Expiration

Set an expiration date:

```bash
sudo chage -E 2027-12-31 passwordtest
```

Inspect:

```bash
sudo chage -l passwordtest
```

Remove the expiration date:

```bash
sudo chage -E -1 passwordtest
```

### 🖆 Exercise: Review Authentication Logs

Inspect recent authentication events:

```bash
sudo journalctl --since "1 hour ago" | grep -iE 'authentication|password|failed|invalid'
```

If the system uses traditional authentication log files, inspect the relevant file under `/var/log`.

### 🖆 Exercise: Test Ubuntu Password Changes

On an Ubuntu test account:

1. Check the current username with `whoami`.
2. Change the password with `passwd`.
3. Inspect password status using `passwd -S`.
4. Display password-aging information using `sudo chage -l "$USER"`.
5. Change another test user's password using `sudo passwd username`.
6. Lock and unlock a test password.
7. Verify the new password through a fresh login or screen-unlock session.

### 🖆 Exercise: Clean Up

Remove the test account:

```bash
sudo userdel -r passwordtest
```

Verify:

```bash
getent passwd passwordtest
```

# 🗁 Knowledge Check

### 🖆 Questions

1. Why does Linux store password hashes instead of plaintext passwords?
2. What is password hashing?
3. What is a salt?
4. What is the purpose of `/etc/passwd`?
5. What is the purpose of `/etc/shadow`?
6. What does `x` in the password field of `/etc/passwd` commonly indicate?
7. What information is stored in `/etc/shadow`?
8. Why is `/etc/shadow` protected?
9. What does `passwd` do?
10. How do you change another user's password?
11. How do you lock and unlock password authentication?
12. Does locking a password necessarily disable SSH public-key authentication?
13. What is password aging?
14. What is the purpose of `chage`?
15. What is the difference between password expiration and account expiration?
16. What does `chage -M` configure?
17. What does `chage -W` configure?
18. What does `chage -I` configure?
19. How can you force a user to change their password at the next login?
20. What is PAM?
21. What is the purpose of `pam_pwquality`?
22. What is the purpose of `pam_pwhistory`?
23. What is the role of `/etc/login.defs`?
24. How can authentication failures be investigated?
25. Why is SSH public-key authentication useful?
26. Why should administrators avoid exposing password hashes?
27. How do you change your current Ubuntu password from Terminal?
28. What is the difference between `passwd` and `sudo passwd "$USER"`?
29. How can you inspect Ubuntu password-quality settings?
30. What does `minlen` configure in `pwquality.conf`?
31. How do you reset another Ubuntu user's password?
32. How can you recover a forgotten password using Ubuntu recovery mode?
33. What do `P`, `L`, and `NP` indicate in `passwd -S` output?
34. Why should a four-digit numeric password not be used for important accounts?
35. Why should you verify a new password before closing your existing session?

# 🗁 Key Takeaways

* Linux uses password hashes rather than storing plaintext passwords.
* `/etc/passwd` stores account information.
* `/etc/shadow` stores protected password and aging information.
* `passwd` changes, locks, unlocks, and expires passwords.
* `chage` manages password-aging and account-expiration settings.
* PAM provides a modular authentication framework.
* Password-quality and password-history policies can be implemented through PAM modules.
* Password expiration and account expiration are separate concepts.
* Locking password authentication does not necessarily disable every authentication method.
* SSH public-key authentication can operate independently of local password authentication.
* Ubuntu users can change their own passwords using `passwd`.
* Administrators can reset another user's password using `sudo passwd username`.
* `pwquality.conf` controls configurable password-quality requirements when its PAM module is active.
* Recovery mode can provide a password-reset route when administrator access is unavailable.
* Authentication logs help diagnose login problems.
* Secure password management is a fundamental responsibility of Linux system administration.
