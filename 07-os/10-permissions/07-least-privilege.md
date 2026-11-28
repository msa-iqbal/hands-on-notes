# Principle of Least Privilege

The Principle of Least Privilege (PoLP) is a fundamental security principle that requires users, applications, processes, and services to receive only the permissions and privileges necessary to perform their intended responsibilities.

It reduces the potential damage caused by compromised accounts, malicious software, configuration mistakes, and unauthorized access.

Least privilege is a foundational concept in operating-system security, identity and access management, application security, and infrastructure administration.

# 🗁 Least Privilege Fundamentals

### 🖆 What Is Least Privilege?

Least privilege means granting the minimum level of access required to complete a specific task.

For example, a web application that only needs to read static website files should not run with unrestricted root privileges.

A database reporting account that only needs to retrieve records should not receive permission to modify or delete database contents.

### 🖆 Why Least Privilege Matters

Applying least privilege helps:

* Reduce the attack surface.
* Limit unauthorized access.
* Prevent accidental system modifications.
* Contain security incidents.
* Reduce privilege-escalation opportunities.
* Protect sensitive information.
* Improve accountability.
* Simplify security auditing.

### 🖆 Core Principles

| Principle | Description |
|---|---|
| Minimum access | Grant only required permissions |
| Limited scope | Restrict access to necessary resources |
| Limited duration | Provide elevated access only when needed |
| Separation of duties | Divide sensitive responsibilities |
| Continuous review | Periodically verify access requirements |
| Accountability | Record and monitor privileged operations |

### 🖆 Least Privilege and Zero Trust

Least privilege is an important component of Zero Trust security architecture.

Zero Trust assumes that access should not be granted automatically based on network location or previous authentication.

Access decisions should consider identity, device state, resource sensitivity, and applicable security policies.

Least privilege complements Zero Trust by ensuring that an authenticated identity receives only the access required for its current task.

# 🗁 Privilege Levels

### 🖆 Standard User Access

Standard users should normally operate without administrative authority.

Typical activities include:

* Running ordinary applications.
* Accessing personal files.
* Editing authorized documents.
* Using permitted network services.
* Accessing assigned project resources.

### 🖆 Administrative Access

Administrative access should be restricted to authorized maintenance activities.

Examples include:

* Installing system packages.
* Managing operating-system services.
* Configuring network interfaces.
* Creating user accounts.
* Changing security policies.
* Managing storage devices.

### 🖆 Service Account Access

Service accounts should receive only the permissions required by their applications.

For example:

A web server may need:

* Read access to website files.
* Write access to a specific upload directory.
* Access to designated network ports.
* Permission to read selected configuration files.

It normally does not need unrestricted access to the entire filesystem.

### 🖆 Temporary Privileges

Some operations require temporary administrative access.

Instead of granting permanent administrator membership, use controlled elevation mechanisms.

Examples include:

* `sudo` on Linux.
* User Account Control on Windows.
* Privileged access management systems.
* Just-in-time administrative access.

# 🗁 Least Privilege on Linux

### 🖆 Avoid Routine Root Sessions

Use a standard user account for ordinary work.

Avoid performing daily development and administrative activities inside a permanent root shell.

Check the current identity:

```bash
whoami
```

Display numeric identity information:

```bash
id
```

### 🖆 Use sudo for Specific Operations

Execute only the required administrative command:

```bash
sudo systemctl restart nginx
```

Instead of maintaining an unrestricted root shell for routine tasks, use controlled command elevation.

### 🖆 Inspect sudo Permissions

Display permitted administrative commands:

```bash
sudo -l
```

Review the rules that apply to the current user.

### 🖆 Configure Restricted sudo Rules

Edit sudo configuration safely:

```bash
sudo visudo
```

Example restricted rule:

```text
alice ALL=(root) /usr/bin/systemctl restart nginx
```

This grants permission to execute the specified command as root.

For production environments, review command arguments and executable ownership carefully. A permitted command may provide indirect access to additional privileged operations.

### 🖆 Avoid Unrestricted sudo Rules

An unrestricted rule such as:

```text
alice ALL=(ALL:ALL) ALL
```

provides broad administrative authority.

Grant this level of access only when the account genuinely requires it.

### 🖆 Use Dedicated Service Accounts

Create a system account for a service:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin webapp
```

Inspect the account:

```bash
id webapp
```

The account can be used to run an application without providing an interactive login shell.

The actual service configuration must assign only the filesystem and system access required by the application.

### 🖆 Restrict File Permissions

Protect application configuration:

```bash
sudo chown root:webapp /etc/webapp/config.yml
sudo chmod 640 /etc/webapp/config.yml
```

This gives the root owner read and write access and the `webapp` group read access.

Restrict private credentials:

```bash
chmod 600 ~/.ssh/id_ed25519
```

### 🖆 Use Linux Capabilities

Capabilities can grant selected privileges without giving a process unrestricted root authority.

Inspect capabilities:

```bash
getcap -r /usr/bin /usr/sbin 2>/dev/null
```

Assign a narrowly scoped capability when appropriate:

```bash
sudo setcap cap_net_bind_service=+ep ./server
```

Remove the capability when it is no longer required:

```bash
sudo setcap -r ./server
```

Capability assignments should be reviewed alongside executable ownership, integrity, and deployment controls.

### 🖆 Restrict Service Privileges

Inspect service configuration:

```bash
systemctl cat nginx
```

Systemd supports multiple security-hardening options.

Examples include:

```ini
[Service]
User=webapp
Group=webapp
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/webapp
```

These settings can restrict privilege acquisition, filesystem visibility, and writable locations.

Their compatibility must be evaluated against the application's runtime requirements.

### 🖆 Inspect SUID and SGID Files

Find privileged executables:

```bash
sudo find / -type f -perm /6000 2>/dev/null
```

Review whether each executable requires its special permission bits.

Avoid removing system-required permissions without understanding their purpose.

# 🗁 Least Privilege on Windows

### 🖆 Use Standard User Accounts

Users should perform ordinary activities with standard accounts.

Administrator access should be reserved for tasks that require elevation.

Inspect the current identity:

```powershell
whoami
```

Inspect group memberships:

```powershell
whoami /groups
```

### 🖆 Use User Account Control

UAC provides controlled elevation for administrative operations.

It helps prevent ordinary application processes from automatically receiving full administrative authority.

Users should review elevation requests and verify that the requested operation is expected.

### 🖆 Restrict Local Administrators

Inspect local administrator membership:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

Remove an unnecessary member:

```powershell
Remove-LocalGroupMember -Group "Administrators" -Member "Alice"
```

Ensure that authorized administrative access remains available before changing privileged group membership.

### 🖆 Configure NTFS Permissions

Grant a user only the access required for a directory.

Example:

```powershell
icacls C:\Projects /grant Alice:(RX)
```

Grant Modify access when modification is required:

```powershell
icacls C:\Projects /grant Alice:(M)
```

Inspect the resulting permissions:

```powershell
icacls C:\Projects
```

### 🖆 Use Dedicated Service Identities

Windows services should run under identities with limited permissions.

Possible identities include:

* Local Service.
* Network Service.
* Dedicated local service accounts.
* Group Managed Service Accounts.

Avoid using Local System or highly privileged domain accounts when a less privileged identity is sufficient.

### 🖆 Restrict User Rights

Review Local Security Policy:

```powershell
secpol.msc
```

Navigate to:

```text
Local Policies
    User Rights Assignment
```

Review rights such as:

* Log on as a service.
* Log on as a batch job.
* Back up files and directories.
* Restore files and directories.
* Debug programs.
* Load and unload device drivers.

Assign each right only to identities that require it.

# 🗁 Least Privilege on macOS

### 🖆 Use Standard Accounts

Use a standard macOS account for routine activities.

Reserve administrator accounts for system-management tasks.

Inspect the current identity:

```bash
id
```

Check administrative group membership:

```bash
dseditgroup -o checkmember -m alice admin
```

### 🖆 Use sudo for Administrative Operations

Execute administrative commands through `sudo`:

```bash
sudo softwareupdate --list
```

Inspect allowed operations:

```bash
sudo -l
```

### 🖆 Restrict File Access

Protect sensitive files:

```bash
chmod 600 ~/.ssh/id_ed25519
```

Assign appropriate ownership and permissions to application directories.

### 🖆 Use Application Sandboxing

macOS application sandboxing can restrict an application to specific resources and operations.

Applications may also be subject to privacy controls that regulate access to resources such as:

* Documents.
* Desktop files.
* Camera.
* Microphone.
* Contacts.
* Location information.

Grant application access only when it is necessary for the application's intended functionality.

### 🖆 Respect System Integrity Protection

System Integrity Protection (SIP) restricts modification of protected system resources.

It helps prevent even privileged users and processes from modifying certain operating-system components.

Do not disable SIP as a routine workaround for permission problems.

# 🗁 Application and Process Least Privilege

### 🖆 Run Applications Without Unnecessary Privileges

Applications should run under dedicated identities whenever possible.

For example:

```text
Web Application
    |
    v
Dedicated Service Account
    |
    v
Restricted Application Directory
    |
    v
Required Network and Database Access
```

Avoid running ordinary applications as root or Local System.

### 🖆 Separate Application Components

Different application components may require different privileges.

For example:

| Component | Required access |
|---|---|
| Reverse proxy | Bind to required ports and read proxy configuration |
| Web application | Read application files and access required data |
| Database service | Access database storage and network resources |
| Backup process | Read designated backup sources and write backup destinations |
| Monitoring agent | Read selected system metrics and logs |

Separating these responsibilities limits the impact of a compromised component.

### 🖆 Restrict Writable Directories

Applications should write only to designated locations.

Example Linux directory structure:

```text
/opt/webapp/
    bin/
    config/
    public/

/var/lib/webapp/
    data/

/var/log/webapp/
    application.log/
```

The application should not receive unnecessary write access to executable files or protected configuration.

### 🖆 Restrict Network Privileges

Applications should listen only on required network interfaces and ports.

Limit outbound network access where practical.

Use firewall policies to control communication between services.

### 🖆 Protect Secrets

Do not expose database passwords, API keys, and private keys to processes that do not require them.

Use appropriate secret-management mechanisms and restrict access to credential files.

# 🗁 Least Privilege in Containers

### 🖆 Run Containers as Non-Root

Container processes should run as non-root users whenever possible.

Example Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY --chown=node:node . .

USER node

CMD ["node", "server.js"]
```

The application runs under the image's `node` user rather than root.

### 🖆 Drop Unnecessary Capabilities

Docker allows Linux capabilities to be restricted.

Example:

```bash
docker run \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  --security-opt=no-new-privileges \
  nginx
```

This removes the default capability set and adds only the specified capability.

The application must be tested to ensure it has the privileges required to operate.

### 🖆 Use Read-Only Filesystems

A container can use a read-only root filesystem:

```bash
docker run \
  --read-only \
  --tmpfs /tmp \
  nginx
```

This prevents ordinary writes to the container's root filesystem while allowing temporary storage at `/tmp`.

### 🖆 Avoid Privileged Containers

The following option grants extensive host-related privileges:

```bash
docker run --privileged nginx
```

Avoid privileged containers unless a specific infrastructure requirement justifies them.

Prefer narrowly scoped device access, capabilities, and security settings.

### 🖆 Restrict Container Resources

Apply CPU and memory limits:

```bash
docker run \
  --memory=512m \
  --cpus=1 \
  nginx
```

Resource limits are not substitutes for access-control privileges, but they help restrict the impact of resource exhaustion.

# 🗁 Least Privilege in Kubernetes

### 🖆 Service Accounts

Kubernetes workloads use service accounts to establish identities for communication with the Kubernetes API.

Create a dedicated service account:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: webapp
  namespace: production
automountServiceAccountToken: false
```

Disabling automatic token mounting is appropriate when the workload does not need Kubernetes API access.

### 🖆 Role-Based Access Control

Kubernetes RBAC controls access to API resources.

Example Role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

This role permits reading pod information in the specified namespace.

### 🖆 RoleBinding

Bind the Role to the service account:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: webapp-pod-reader
  namespace: production
subjects:
  - kind: ServiceAccount
    name: webapp
    namespace: production
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

The service account receives the permissions defined by the Role within that namespace.

### 🖆 Container Security Context

Configure a restricted container security context:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-webapp
spec:
  serviceAccountName: webapp
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: webapp
      image: example/webapp:1.0
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
```

The image must support the specified non-root user and read-only filesystem.

### 🖆 Verify Kubernetes Permissions

Inspect the permissions available to the current identity:

```bash
kubectl auth can-i --list
```

Check a specific operation:

```bash
kubectl auth can-i list pods -n production
```

Check permissions as another service account:

```bash
kubectl auth can-i get pods \
  --as=system:serviceaccount:production:webapp \
  -n production
```

The requesting identity must be authorized to impersonate the specified service account.

# 🗁 Least Privilege and Identity Management

### 🖆 Role-Based Access Control

Role-Based Access Control (RBAC) assigns permissions to roles rather than directly to every individual user.

Example:

```text
Users
  |
  v
Assigned Roles
  |
  v
Permissions
  |
  v
Protected Resources
```

Example roles:

| Role | Typical permissions |
|---|---|
| Developer | Modify assigned source repositories |
| Tester | Execute tests and inspect test results |
| Auditor | Read selected records and logs |
| Operator | Manage designated services |
| Administrator | Perform authorized system-wide operations |

### 🖆 Attribute-Based Access Control

Attribute-Based Access Control (ABAC) evaluates access using attributes associated with:

* User identity.
* Resource.
* Requested action.
* Environment or context.

For example, access may be granted only when:

* The user belongs to the finance department.
* The requested resource is a finance report.
* The operation is read-only.
* The request originates from an approved device.

### 🖆 Just-in-Time Access

Just-in-Time (JIT) access provides elevated privileges only for a limited period.

A typical workflow is:

1. User requests elevated access.
2. The request is authenticated and authorized.
3. Approval is obtained when required.
4. Temporary privileges are granted.
5. The task is performed.
6. Privileges are automatically revoked.
7. The operation is recorded.

JIT access reduces the amount of time an identity maintains elevated privileges.

### 🖆 Privileged Access Management

Privileged Access Management (PAM) systems help control, monitor, and audit access to administrative identities.

Common capabilities include:

* Privileged credential storage.
* Temporary credential issuance.
* Session recording.
* Approval workflows.
* Credential rotation.
* Administrative activity monitoring.

# 🗁 Least Privilege Implementation Strategy

### 🖆 Identify Resources

Identify the resources that require protection.

Examples include:

* Operating-system files.
* Application directories.
* Databases.
* Network services.
* Administrative interfaces.
* Backup storage.
* Secrets and credentials.

### 🖆 Identify Identities

List the users, groups, applications, and services that need access.

Distinguish between human identities and machine identities.

### 🖆 Define Required Operations

Determine which operations each identity must perform.

Examples include:

* Read.
* Write.
* Execute.
* Create.
* Delete.
* Manage.
* Configure.
* Administer.

### 🖆 Assign Minimum Permissions

Grant only the permissions required by each identity.

Use groups and roles to simplify consistent access management.

### 🖆 Test Access

Verify that authorized operations work and unauthorized operations are denied.

Test under the actual identity and process context rather than assuming that configuration changes have the intended effect.

### 🖆 Monitor and Review

Review permissions periodically and after changes such as:

* Employee departure.
* Department transfer.
* Application deployment.
* Service replacement.
* Infrastructure migration.
* Security incident.

### 🖆 Revoke Unnecessary Access

Remove obsolete accounts, group memberships, credentials, and privilege assignments.

Ensure that access is revoked across all relevant systems.

# 🗁 Common Least Privilege Mistakes

### 🖆 Giving Everyone Administrator Access

Granting administrator privileges to all users increases the potential impact of compromised accounts.

Use standard accounts and controlled elevation instead.

### 🖆 Running Every Service as Root

Running services as root increases the consequences of application vulnerabilities.

Use dedicated service identities and restricted capabilities.

### 🖆 Using Broad File Permissions

Permissions such as:

```bash
chmod -R 777 /var/www
```

allow excessive access and may expose application code and data to unauthorized modification.

Assign appropriate ownership, groups, and permissions instead.

### 🖆 Excessive Group Membership

Users may accumulate privileged group memberships over time.

Review group membership and remove access that is no longer required.

### 🖆 Unrestricted Service Accounts

Service accounts with broad filesystem, network, or administrative access create unnecessary security exposure.

Assign each service a dedicated identity with narrowly defined access.

### 🖆 Permanent Administrative Privileges

Some users need elevated access only occasionally.

Use temporary elevation rather than permanent administrative membership whenever practical.

### 🖆 Ignoring Inherited Permissions

Directory ACLs and inherited Windows permissions can provide access beyond what an individual file's basic permission listing suggests.

Review inherited access rules as part of permission auditing.

# 🗁 Least Privilege Auditing

### 🖆 Linux Privilege Audit

Inspect administrative group membership:

```bash
getent group sudo
getent group wheel
```

Inspect sudo policies:

```bash
sudo -l
sudo visudo -c
```

Find SUID and SGID files:

```bash
sudo find / -type f -perm /6000 2>/dev/null
```

Inspect file capabilities:

```bash
sudo getcap -r /usr/bin /usr/sbin 2>/dev/null
```

Review system service configurations:

```bash
systemctl list-units --type=service --state=running
```

Inspect a specific service:

```bash
systemctl show nginx \
  -p User \
  -p Group \
  -p NoNewPrivileges \
  -p ProtectSystem
```

### 🖆 Windows Privilege Audit

Inspect administrator membership:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

Inspect the current token:

```powershell
whoami /all
```

Review service identities:

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, StartName, State
```

Inspect directory ACLs:

```powershell
icacls C:\Projects
```

Review user-right assignments through Local Security Policy or the organization's domain policy tools.

### 🖆 macOS Privilege Audit

Inspect administrator membership:

```bash
dseditgroup -o read admin
```

Inspect sudo permissions:

```bash
sudo -l
```

Inspect privileged executables:

```bash
sudo find / -type f -perm /6000 2>/dev/null
```

Inspect file ACLs:

```bash
ls -le /Applications
```

Review application privacy permissions and system security configuration where relevant.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Restricted Linux User

Create a dedicated user:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin labservice
```

Inspect the account:

```bash
id labservice
```

Verify that it does not have unnecessary administrative group memberships.

### 🖆 Exercise: Configure Restricted File Access

Create an application directory:

```bash
sudo mkdir -p /opt/labapp
```

Assign ownership:

```bash
sudo chown root:labservice /opt/labapp
```

Set permissions:

```bash
sudo chmod 750 /opt/labapp
```

Inspect the result:

```bash
ls -ld /opt/labapp
```

### 🖆 Exercise: Configure Limited sudo Access

Create a sudoers rule using:

```bash
sudo visudo -f /etc/sudoers.d/labservice
```

Example:

```text
alice ALL=(root) /usr/bin/systemctl status nginx
```

Validate the configuration:

```bash
sudo visudo -c
```

Inspect the user's permissions:

```bash
sudo -l -U alice
```

Remove the test rule after completing the exercise.

### 🖆 Exercise: Audit Linux Capabilities

List file capabilities:

```bash
sudo getcap -r /usr/bin /usr/sbin 2>/dev/null
```

Review why each executable needs its assigned capabilities.

### 🖆 Exercise: Audit Windows Administrators

Open PowerShell:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

Identify accounts that do not require permanent administrative access.

Inspect the current user's privileges:

```powershell
whoami /priv
```

### 🖆 Exercise: Audit Application Permissions

Choose an application directory and inspect:

* Directory ownership.
* File ownership.
* Group memberships.
* Read and write permissions.
* Executable permissions.
* ACL entries.
* Service identity.
* Required network access.

Document the minimum permissions required by the application.

# 🗁 Key Takeaways

* Least privilege grants only the access required for a task.
* It reduces attack surfaces and limits the impact of compromised accounts and processes.
* Standard users should perform ordinary activities without unnecessary administrative authority.
* Linux provides controlled elevation through sudo and granular privileges through capabilities.
* Windows uses access tokens, UAC, user rights, and service identities to manage privileges.
* macOS combines administrator authorization with additional system security controls.
* Applications and services should run with dedicated, restricted identities.
* Containers and Kubernetes workloads should use non-root identities and restricted capabilities.
* RBAC, ABAC, JIT access, and PAM support structured privilege management.
* Regular auditing and access reviews prevent privilege accumulation.
* Temporary, task-specific elevation is preferable to unnecessary permanent administrative access.
