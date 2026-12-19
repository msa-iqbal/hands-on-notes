# Operating System Security Hardening

Security hardening is the process of reducing an operating system's attack surface by removing unnecessary components, restricting privileges, applying secure configurations, and enforcing security policies.

It aims to protect systems against unauthorized access, malware, privilege escalation, data exposure, and other security threats.

Security hardening is an ongoing process that requires regular assessment, maintenance, monitoring, and updates.

# 🗁 Security Hardening Fundamentals

### 🖆 What Is Security Hardening?

Security hardening involves configuring an operating system to minimize security weaknesses and unnecessary exposure.

Common hardening activities include:

* Removing unnecessary software.
* Disabling unused services.
* Applying security updates.
* Restricting user privileges.
* Enforcing strong authentication.
* Configuring firewalls.
* Protecting sensitive files.
* Enabling security auditing.
* Monitoring system activity.
* Securing remote administration.

### 🖆 Why Security Hardening Is Important

Security hardening helps organizations:

* Reduce the attack surface.
* Prevent unauthorized access.
* Limit privilege escalation.
* Protect sensitive information.
* Improve system reliability.
* Reduce malware exposure.
* Support regulatory compliance.
* Strengthen incident response.

### 🖆 Attack Surface Reduction

The attack surface represents the components and interfaces that an attacker may attempt to exploit.

Examples include:

* Network services.
* Open ports.
* User accounts.
* Installed applications.
* Kernel interfaces.
* Remote administration tools.
* Exposed APIs.
* Misconfigured permissions.

Reducing unnecessary exposure makes systems more difficult to compromise.

### 🖆 Security Hardening Architecture

```mermaid
flowchart TD
    A["Operating System"] --> B["Security Hardening"]
    B --> C["Remove Unnecessary Software"]
    B --> D["Restrict Services"]
    B --> E["Enforce Access Controls"]
    B --> F["Configure Firewall"]
    B --> G["Apply Security Updates"]
    B --> H["Enable Monitoring"]
    C --> I["Reduced Attack Surface"]
    D --> I
    E --> I
    F --> I
    G --> I
    H --> J["Improved Detection and Response"]
```

# 🗁 Security Hardening Principles

### 🖆 Least Privilege

The principle of least privilege means giving users, applications, and services only the permissions required to perform their tasks.

Examples:

* Avoid using the root account for ordinary administration.
* Use dedicated service accounts.
* Remove unnecessary administrative privileges.
* Restrict application filesystem access.
* Limit Linux capabilities.
* Use controlled privilege escalation.

### 🖆 Defense in Depth

Defense in depth uses multiple independent security controls.

For example:

* Firewall rules protect network access.
* Authentication controls user access.
* Filesystem permissions protect data.
* Encryption protects sensitive information.
* Monitoring detects suspicious behavior.
* Backups support recovery.

If one security control fails, additional controls can reduce the impact.

### 🖆 Secure by Default

Secure-by-default configuration means systems should begin with restrictive settings.

Examples:

* Disable unnecessary services.
* Deny unauthorized network access.
* Use non-privileged accounts.
* Restrict remote administration.
* Enable security updates.
* Require authentication for sensitive operations.

### 🖆 Minimize Attack Surface

Install and enable only the software and services required by the system.

Removing unnecessary components reduces the number of potential vulnerabilities and exposed interfaces.

### 🖆 Fail Securely

When a security check or authorization operation fails, the system should avoid granting access by default.

For example, a firewall should normally deny traffic that does not match an explicitly permitted rule.

# 🗁 System Hardening

### 🖆 Remove Unnecessary Software

Unnecessary applications increase maintenance requirements and may introduce vulnerabilities.

On Debian-based Linux systems, list installed packages:

```bash
dpkg -l
```

Search for a package:

```bash
apt list --installed | grep package_name
```

Remove an unnecessary package:

```bash
sudo apt remove package_name
```

Remove unused dependencies:

```bash
sudo apt autoremove
```

On Red Hat-based systems:

```bash
rpm -qa
```

Remove a package:

```bash
sudo dnf remove package_name
```

On Windows, review installed applications through Settings or PowerShell.

```powershell
Get-Package
```

Remove only software that is confirmed to be unnecessary.

### 🖆 Disable Unnecessary Services

Services may expose network ports, privileged interfaces, or background processes.

List running services on Linux:

```bash
systemctl list-units --type=service --state=running
```

List enabled services:

```bash
systemctl list-unit-files --type=service --state=enabled
```

Inspect a service:

```bash
systemctl status service_name
```

Disable a service from starting automatically:

```bash
sudo systemctl disable service_name
```

Stop a running service:

```bash
sudo systemctl stop service_name
```

On Windows, inspect services using PowerShell:

```powershell
Get-Service
```

Inspect a particular service:

```powershell
Get-Service -Name Spooler
```

Do not disable services without understanding their dependencies and operational purpose.

### 🖆 Restrict Network Services

Identify listening TCP and UDP sockets:

```bash
sudo ss -tulpn
```

Inspect active network connections:

```bash
sudo ss -tunap
```

Identify which services are exposed and whether external access is necessary.

### 🖆 Secure Remote Administration

Remote administration interfaces should be accessible only to authorized administrators.

For SSH on Linux, inspect the configuration:

```bash
sudo sshd -T
```

Review the configuration file:

```bash
sudo nano /etc/ssh/sshd_config
```

Common hardening settings include:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
```

These settings should be applied only after confirming that authorized key-based access works.

Validate SSH configuration:

```bash
sudo sshd -t
```

Restart the SSH service using the correct service name for the distribution:

```bash
sudo systemctl restart ssh
```

Some distributions use `sshd` instead of `ssh`.

### 🖆 Protect System Files

Important operating system configuration files should have restrictive permissions.

Inspect file permissions:

```bash
ls -l /etc/passwd
ls -l /etc/shadow
ls -ld /etc/ssh
```

Inspect file ownership:

```bash
stat /etc/passwd
```

Avoid changing permissions of critical system files without understanding the operating system's expected configuration.

# 🗁 User and Authentication Hardening

### 🖆 Remove Unnecessary Accounts

Unused accounts increase the number of identities that may be abused.

List local user accounts:

```bash
cat /etc/passwd
```

List accounts with interactive login shells:

```bash
grep -E '/(bash|sh|zsh)$' /etc/passwd
```

Inspect a user's account information:

```bash
id username
```

Disable access for an account when appropriate:

```bash
sudo usermod --lock username
```

Account removal should follow organizational retention and ownership requirements.

### 🖆 Enforce Strong Password Policies

Password policies should encourage:

* Sufficient password length.
* Unique passwords.
* Password manager usage.
* Protection against known compromised passwords.
* Appropriate authentication controls.
* Multi-factor authentication where supported.

Avoid relying only on arbitrary complexity rules.

### 🖆 Configure Password Aging

Linux systems can use password aging policies.

Inspect password aging information:

```bash
sudo chage -l username
```

Set a maximum password age:

```bash
sudo chage -M 90 username
```

Set a minimum password age:

```bash
sudo chage -m 1 username
```

Configure an account expiration date:

```bash
sudo chage -E 2027-12-31 username
```

Password aging requirements should follow the organization's security policy and authentication strategy.

### 🖆 Enable Multi-Factor Authentication

Multi-factor authentication requires more than one independent authentication factor.

Common factors include:

* Something the user knows.
* Something the user possesses.
* Something the user is.

Examples include passwords combined with hardware security keys or authenticator applications.

MFA can significantly reduce the impact of stolen passwords.

### 🖆 Restrict Sudo Access

Inspect sudo permissions:

```bash
sudo -l
```

Inspect sudo configuration:

```bash
sudo visudo
```

Review group membership:

```bash
getent group sudo
getent group wheel
```

Grant administrative privileges only to authorized users.

# 🗁 Linux Security Hardening

### 🖆 Apply Security Updates

Security updates fix known vulnerabilities in operating system components.

Update Debian-based systems:

```bash
sudo apt update
sudo apt upgrade
```

Update Red Hat-based systems:

```bash
sudo dnf upgrade
```

Inspect available Ubuntu security updates:

```bash
ubuntu-security-status
```

Regular patch management reduces exposure to known vulnerabilities.

### 🖆 Configure Automatic Updates

Automatic security updates help systems receive important patches without relying entirely on manual maintenance.

On Ubuntu and Debian-based systems, the `unattended-upgrades` package can automate selected updates.

Inspect its configuration:

```bash
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

Inspect its service status:

```bash
systemctl status unattended-upgrades
```

Update automation should be combined with testing, monitoring, and recovery procedures.

### 🖆 Configure File Permissions

Linux file permissions control access for owners, groups, and other users.

Inspect permissions:

```bash
ls -l
```

Set restrictive permissions on a private file:

```bash
chmod 600 secret.txt
```

Set restrictive permissions on a private directory:

```bash
chmod 700 private/
```

Change file ownership:

```bash
sudo chown username:groupname secret.txt
```

### 🖆 Configure Access Control Lists

ACLs provide more granular access permissions than traditional Unix file permissions.

Inspect ACLs:

```bash
getfacl secret.txt
```

Grant a user read access:

```bash
sudo setfacl -m u:username:r secret.txt
```

Remove a user's ACL entry:

```bash
sudo setfacl -x u:username secret.txt
```

Review ACLs when investigating unexpected access.

### 🖆 Configure Linux Capabilities

Linux capabilities divide traditional root privileges into smaller units.

Inspect process capabilities:

```bash
grep Cap /proc/self/status
```

Inspect file capabilities:

```bash
getcap -r /usr/bin 2>/dev/null
```

Remove unnecessary file capabilities when their removal is compatible with application requirements:

```bash
sudo setcap -r /path/to/program
```

### 🖆 Configure AppArmor

AppArmor provides mandatory access control through application-specific profiles.

Check AppArmor status:

```bash
sudo aa-status
```

List available profiles:

```bash
ls /etc/apparmor.d/
```

Profiles can restrict filesystem access, capabilities, and other application operations.

### 🖆 Configure SELinux

SELinux provides mandatory access control using security labels and policies.

Check status:

```bash
sestatus
```

Inspect the current enforcement mode:

```bash
getenforce
```

Common modes include:

| Mode | Description |
|---|---|
| Enforcing | Policies are enforced |
| Permissive | Violations are logged but not blocked |
| Disabled | SELinux is not enforcing policy |

Production systems should use an appropriate enforcing policy whenever supported by the operating environment.

# 🗁 Firewall Hardening

### 🖆 Why Firewall Hardening Matters

Firewalls control network traffic entering, leaving, or passing through a system.

A hardened firewall should allow only necessary communication.

Common policies include:

* Deny unsolicited inbound traffic.
* Restrict administrative access.
* Allow required application ports.
* Limit access to trusted networks.
* Log relevant security events.

### 🖆 Configure UFW

UFW is a firewall management utility commonly used on Ubuntu.

Check its status:

```bash
sudo ufw status verbose
```

Set default policies:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Allow SSH:

```bash
sudo ufw allow OpenSSH
```

Enable the firewall:

```bash
sudo ufw enable
```

Inspect active rules:

```bash
sudo ufw status numbered
```

Allow a specific application port:

```bash
sudo ufw allow 443/tcp
```

Before enabling a firewall on a remote system, ensure that the management connection is permitted.

### 🖆 Configure firewalld

On systems using firewalld, inspect its status:

```bash
sudo firewall-cmd --state
```

List active zones:

```bash
sudo firewall-cmd --get-active-zones
```

List active rules:

```bash
sudo firewall-cmd --list-all
```

Allow HTTPS permanently:

```bash
sudo firewall-cmd --permanent --add-service=https
```

Reload the configuration:

```bash
sudo firewall-cmd --reload
```

### 🖆 Restrict Unnecessary Ports

Inspect listening ports:

```bash
sudo ss -tulpn
```

Review firewall rules:

```bash
sudo ufw status verbose
```

Remove rules for services that are no longer required.

# 🗁 Windows Security Hardening

### 🖆 Enable Windows Defender

Microsoft Defender Antivirus provides malware protection for Windows.

Check its status using PowerShell:

```powershell
Get-MpComputerStatus
```

Inspect antivirus preferences:

```powershell
Get-MpPreference
```

### 🖆 Configure Windows Firewall

Inspect firewall profiles:

```powershell
Get-NetFirewallProfile
```

Enable all standard profiles:

```powershell
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True
```

Inspect firewall rules:

```powershell
Get-NetFirewallRule
```

Inspect enabled inbound rules:

```powershell
Get-NetFirewallRule -Direction Inbound -Enabled True
```

### 🖆 Configure User Account Control

User Account Control (UAC) helps prevent unauthorized administrative operations.

Inspect related registry settings:

```powershell
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System"
```

UAC should remain appropriately configured for the system's security requirements.

### 🖆 Enable BitLocker

BitLocker protects supported Windows volumes using encryption.

Inspect status:

```powershell
manage-bde -status
```

Inspect available protectors:

```powershell
manage-bde -protectors -get C:
```

Use an appropriate recovery-key management process.

### 🖆 Review Windows Services

List services:

```powershell
Get-Service
```

Inspect automatic services:

```powershell
Get-CimInstance Win32_Service |
    Where-Object {$_.StartMode -eq "Auto"} |
    Select-Object Name, State, StartMode
```

Disable only services that are confirmed to be unnecessary.

# 🗁 macOS Security Hardening

### 🖆 Enable FileVault

FileVault protects the startup volume through encryption.

Check its status:

```bash
fdesetup status
```

### 🖆 Configure Firewall

Inspect the application firewall status:

```bash
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate
```

Enable the firewall:

```bash
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on
```

### 🖆 Inspect Gatekeeper

Gatekeeper helps control which applications can run.

Inspect its status:

```bash
spctl --status
```

### 🖆 Apply macOS Updates

Inspect available software updates:

```bash
softwareupdate --list
```

Install available updates:

```bash
sudo softwareupdate --install --all
```

Review update requirements and restart applications or the system when necessary.

# 🗁 Security Monitoring and Auditing

### 🖆 Monitor Authentication Events

Authentication logs can help identify suspicious login attempts.

On systems using systemd:

```bash
sudo journalctl -u ssh
```

Review recent authentication-related events:

```bash
sudo journalctl | grep -i authentication
```

On Debian-based systems, inspect:

```bash
sudo less /var/log/auth.log
```

On Red Hat-based systems, inspect:

```bash
sudo less /var/log/secure
```

Log locations vary by distribution and logging configuration.

### 🖆 Audit System Activity

Linux Audit provides mechanisms for recording security-relevant system events.

Check audit service status:

```bash
sudo systemctl status auditd
```

Inspect audit rules:

```bash
sudo auditctl -l
```

Search audit events:

```bash
sudo ausearch -m USER_LOGIN
```

Audit configuration should focus on events relevant to the system's security requirements.

### 🖆 Monitor System Changes

Important system changes may include:

* New user accounts.
* Modified permissions.
* Changed firewall rules.
* New listening services.
* Modified authentication settings.
* Unexpected scheduled tasks.
* Changes to critical system files.

File integrity monitoring tools can help detect unauthorized modifications.

### 🖆 Monitor Failed Login Attempts

On Linux systems using systemd:

```bash
sudo journalctl --since "24 hours ago" | grep -i "failed"
```

For SSH-related events:

```bash
sudo journalctl -u ssh --since "24 hours ago"
```

Monitoring should be combined with alerting and incident response procedures.

# 🗁 Automated Security Assessment

### 🖆 Lynis

Lynis is a security auditing tool for Unix-like systems.

Run a system audit:

```bash
sudo lynis audit system
```

Lynis examines security configuration and provides recommendations.

### 🖆 OpenSCAP

OpenSCAP supports automated security compliance assessment using standardized security content.

Check available tools:

```bash
oscap --version
```

Run a compliance assessment using an appropriate installed security profile and content file:

```bash
sudo oscap xccdf eval \
  --profile profile_id \
  --results results.xml \
  security-content.xml
```

The profile and content file must exist and be compatible with the target operating system.

### 🖆 CIS Benchmarks

The Center for Internet Security (CIS) publishes security configuration benchmarks.

CIS Benchmarks provide recommendations for hardening:

* Linux distributions.
* Windows systems.
* Cloud platforms.
* Network devices.
* Databases.
* Container environments.

Hardening should follow the benchmark appropriate for the operating system version and organizational requirements.

# 🗁 Security Hardening Lifecycle

### 🖆 Assessment

Identify the system's current security posture.

Assessment activities include:

* Inventory installed software.
* Review user accounts.
* Inspect running services.
* Identify exposed ports.
* Review permissions.
* Check update status.
* Examine security policies.

### 🖆 Planning

Define hardening requirements based on:

* System purpose.
* Threat model.
* Business requirements.
* Regulatory requirements.
* Compatibility constraints.
* Availability requirements.

### 🖆 Implementation

Apply security controls in a controlled sequence.

Examples:

* Remove unnecessary packages.
* Disable unused services.
* Configure firewall rules.
* Restrict administrative access.
* Apply security updates.
* Enable auditing.
* Configure encryption.

### 🖆 Validation

Verify that security controls work as expected.

Validation activities include:

* Testing application functionality.
* Checking firewall rules.
* Verifying user permissions.
* Inspecting service exposure.
* Reviewing security logs.
* Running vulnerability assessments.

### 🖆 Continuous Maintenance

Security hardening is not a one-time operation.

Regular activities include:

* Patch management.
* Configuration reviews.
* Account reviews.
* Vulnerability scanning.
* Log monitoring.
* Backup testing.
* Security policy updates.

### 🖆 Hardening Lifecycle Diagram

```mermaid
flowchart TD
    A["Security Assessment"] --> B["Identify Weaknesses"]
    B --> C["Plan Hardening Controls"]
    C --> D["Implement Changes"]
    D --> E["Validate Configuration"]
    E --> F{"Requirements Met?"}
    F -->|No| C
    F -->|Yes| G["Monitor and Maintain"]
    G --> A
```

# 🗁 Security Hardening Checklist

### 🖆 Operating System Checklist

* [ ] Install supported operating system versions.
* [ ] Apply security updates.
* [ ] Remove unnecessary software.
* [ ] Disable unused services.
* [ ] Restrict unnecessary network ports.
* [ ] Configure firewall policies.
* [ ] Protect critical system files.
* [ ] Enable appropriate logging.

### 🖆 User Security Checklist

* [ ] Remove unnecessary accounts.
* [ ] Review administrative privileges.
* [ ] Enforce strong authentication.
* [ ] Enable MFA where supported.
* [ ] Restrict remote root or administrator access.
* [ ] Review sudo permissions.
* [ ] Disable inactive accounts according to policy.

### 🖆 Application Security Checklist

* [ ] Install software from trusted sources.
* [ ] Remove unused applications.
* [ ] Keep applications updated.
* [ ] Restrict application permissions.
* [ ] Use secure service accounts.
* [ ] Review exposed application interfaces.
* [ ] Apply sandboxing where appropriate.

### 🖆 Data Protection Checklist

* [ ] Encrypt sensitive storage.
* [ ] Protect encryption keys.
* [ ] Secure backup files.
* [ ] Restrict filesystem access.
* [ ] Review data retention policies.
* [ ] Test backup restoration.

### 🖆 Monitoring Checklist

* [ ] Enable authentication logging.
* [ ] Monitor failed login attempts.
* [ ] Review system events.
* [ ] Monitor unexpected services.
* [ ] Audit privilege changes.
* [ ] Monitor critical configuration files.
* [ ] Maintain incident response procedures.

# 🗁 Practical Exercises

### 🖆 Exercise: Audit a Linux System

Collect basic system information:

```bash
hostnamectl
uname -a
cat /etc/os-release
```

List installed packages:

```bash
dpkg -l
```

List running services:

```bash
systemctl list-units --type=service --state=running
```

Inspect listening ports:

```bash
sudo ss -tulpn
```

Identify unnecessary software and exposed services.

### 🖆 Exercise: Review User Permissions

List users:

```bash
cut -d: -f1 /etc/passwd
```

Inspect administrative groups:

```bash
getent group sudo
getent group wheel
```

Inspect your own privileges:

```bash
sudo -l
```

Identify accounts with unnecessary administrative access.

### 🖆 Exercise: Configure a Basic Linux Firewall

Check UFW status:

```bash
sudo ufw status verbose
```

Allow SSH:

```bash
sudo ufw allow OpenSSH
```

Set restrictive incoming traffic policy:

```bash
sudo ufw default deny incoming
```

Enable UFW:

```bash
sudo ufw enable
```

Verify the resulting rules:

```bash
sudo ufw status numbered
```

Perform this exercise in a controlled environment and ensure required management access remains available.

### 🖆 Exercise: Inspect System Security Logs

Review recent system events:

```bash
sudo journalctl -p warning
```

Review authentication events:

```bash
sudo journalctl -u ssh
```

Identify failed login attempts and unusual activity.

### 🖆 Exercise: Run a Security Audit

Install Lynis on a supported Debian-based system:

```bash
sudo apt install lynis
```

Run an audit:

```bash
sudo lynis audit system
```

Review the warnings and suggestions.

Prioritize findings according to severity, exploitability, and system requirements.

# 🗁 Summary

Operating system security hardening reduces the attack surface and strengthens protection against unauthorized access, vulnerabilities, and malicious activity.

Important hardening practices include:

* Removing unnecessary software.
* Disabling unused services.
* Applying security updates.
* Enforcing least privilege.
* Configuring strong authentication.
* Restricting filesystem permissions.
* Configuring firewalls.
* Enabling security monitoring.
* Applying application isolation.
* Encrypting sensitive data.
* Performing regular security audits.

Effective hardening requires assessment, implementation, validation, and continuous maintenance.

# 🗁 Further Learning

* [Center for Internet Security (CIS)](https://www.cisecurity.org/)
* [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
* [NIST Security Configuration Checklists](https://csrc.nist.gov/projects/security-configuration-checklist-program)
* [Lynis Documentation](https://cisofy.com/lynis/)
* [OpenSCAP Documentation](https://www.open-scap.org/)
* [Ubuntu Security Documentation](https://ubuntu.com/security)
* [Red Hat Security Documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)
* [Microsoft Security Documentation](https://learn.microsoft.com/en-us/windows/security/)
