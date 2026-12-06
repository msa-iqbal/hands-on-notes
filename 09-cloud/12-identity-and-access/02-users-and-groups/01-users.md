# IAM Users

IAM users represent individual people or, in some identity systems, specific application identities that need to access cloud resources.

User identity management is a fundamental part of Identity and Access Management (IAM). It covers the creation, authentication, authorization, administration, monitoring, and retirement of user accounts.

In cloud environments, users may access resources through:

* Cloud management consoles.
* Command-line interfaces.
* Software development kits.
* Application programming interfaces.
* Remote administration tools.
* Federated identity systems.
* Enterprise single sign-on platforms.

A well-managed user identity provides accountability by associating actions with an identifiable principal.

# 🗁 What Is an IAM User?

An IAM user is an identity recognized by an identity or access management system.

Depending on the platform, the term may refer to a native cloud identity, an organizational directory user, or an external identity represented through federation.

Examples include:

| User Type | Description |
|---|---|
| Administrator | Manages cloud infrastructure and access |
| Developer | Builds and deploys applications |
| Database Administrator | Manages database systems |
| Security Analyst | Investigates security events |
| Auditor | Reviews configurations and compliance evidence |
| Operator | Performs approved operational tasks |
| Read-only User | Views resources without modifying them |

Each person should normally have an individual identity rather than sharing an account with colleagues.

# 🗁 User Identity Components

A user identity commonly contains several attributes and associated security settings.

| Component | Description | Example |
|---|---|---|
| User ID | Unique identifier | `usr-1024` |
| Username | Login identifier | `developer01` |
| Display Name | Human-readable name | `Development Engineer` |
| Email | Contact and identity attribute | `developer@example.com` |
| Status | Current account state | Active |
| Authentication Method | How identity is verified | Passkey or MFA |
| Group Membership | Groups associated with the user | Developers |
| Role Assignments | Assigned access roles | Application Developer |
| Creation Date | Account creation timestamp | Account provisioning date |
| Last Login | Most recent authentication activity | Last successful login |
| Manager | Responsible supervisor | Engineering Manager |

The exact attributes depend on the identity provider and organizational requirements.

# 🗁 User Identity Architecture

A centralized identity system can manage users and provide authentication to multiple applications and cloud services.

```mermaid
flowchart TD
    Admin[Identity Administrator]
    Directory[Central Identity Directory]
    User1[Developer]
    User2[Administrator]
    User3[Auditor]
    IdP[Identity Provider]
    Apps[Cloud Applications]
    Resources[Cloud Resources]
    Logs[Identity Audit Logs]

    Admin --> Directory
    User1 --> Directory
    User2 --> Directory
    User3 --> Directory
    Directory --> IdP
    IdP --> Apps
    Apps --> Resources
    Directory --> Logs
    IdP --> Logs
```

Centralized identity management helps organizations maintain consistent authentication, account lifecycle processes, and access governance.

# 🗁 User Account Types

Different account types serve different purposes.

# 🗁 Standard User Accounts

Standard accounts are assigned to employees and other individuals who require ordinary access to organizational systems.

Examples:

* Developers.
* Engineers.
* Support personnel.
* Business users.
* Analysts.

Standard accounts should receive permissions appropriate to their responsibilities.

# 🗁 Privileged User Accounts

Privileged accounts have elevated permissions that allow sensitive administrative operations.

Examples:

* Cloud administrator.
* Security administrator.
* Identity administrator.
* Database administrator.

Privileged accounts require stronger controls, including:

* Phishing-resistant MFA where supported.
* Restricted role assignments.
* Privileged access management.
* Session monitoring.
* Just-in-time access.
* Regular access reviews.

A normal user account should not automatically have permanent administrative privileges.

# 🗁 Emergency Access Accounts

Emergency access accounts are reserved for exceptional situations where normal administrative access is unavailable.

They are sometimes called break-glass accounts.

Examples of situations:

* Identity provider outage.
* Federation failure.
* Misconfigured conditional access.
* Loss of ordinary administrative access.
* Critical recovery operations.

Emergency accounts should be:

* Restricted to a small number of authorized custodians.
* Protected with strong credentials.
* Excluded from unnecessary dependencies.
* Monitored continuously.
* Tested periodically.
* Used only for documented emergency procedures.

Every emergency access event should be investigated and reviewed.

# 🗁 Shared Accounts

A shared account is used by multiple people.

Examples include:

* Shared administrator login.
* Common support account.
* Team-wide cloud credentials.

Shared accounts reduce accountability because actions cannot always be reliably attributed to an individual.

Organizations should prefer individual identities with role-based permissions.

If a shared identity is unavoidable for a specific technical requirement, its usage should be tightly controlled, documented, and audited.

# 🗁 Human Users vs Workload Identities

Human identities and workload identities should be managed separately.

| Characteristic | Human User | Workload Identity |
|---|---|---|
| Represents | Person | Application or automated process |
| Authentication | Password, passkey, MFA, federation | Temporary credentials, certificates, workload tokens |
| Lifecycle | Employment or organizational membership | Application deployment and service lifecycle |
| Access pattern | Interactive | Programmatic |
| Common example | Cloud engineer | Backend API |
| Management | Workforce identity system | Cloud IAM or workload identity platform |

Applications should not depend on an employee's personal account to access cloud resources.

# 🗁 User Provisioning

User provisioning is the process of creating and configuring an identity so that an individual can access required systems.

Provisioning usually includes:

1. Receive an approved access request.
2. Verify the person's identity.
3. Determine the required access.
4. Create the user account.
5. Configure authentication.
6. Assign groups.
7. Assign appropriate roles.
8. Apply access restrictions.
9. Notify the user.
10. Record the provisioning activity.

Provisioning should follow documented organizational approval procedures.

# 🗁 User Provisioning Workflow

```mermaid
flowchart TD
    Request[Access Request]
    Approval[Manager or Owner Approval]
    Verify[Verify User Identity]
    Create[Create User Account]
    Configure[Configure Authentication]
    Assign[Assign Groups and Roles]
    Validate[Validate Access]
    Active[Active User]
    Audit[Record Provisioning Activity]
    Reject[Reject Request]

    Request --> Approval
    Approval -->|Approved| Verify
    Approval -->|Rejected| Reject
    Verify --> Create
    Create --> Configure
    Configure --> Assign
    Assign --> Validate
    Validate --> Active
    Active --> Audit
```

# 🗁 User Authentication Configuration

After creating a user, the identity provider must be configured to authenticate that user.

Common authentication methods include:

* Passwords.
* Passkeys.
* FIDO2 security keys.
* Authenticator applications.
* Smart cards.
* Digital certificates.
* Federated authentication.

For workforce accounts, organizations should prefer centralized authentication and strong MFA.

# 🗁 Password Management

Password management includes creating, protecting, resetting, and retiring passwords.

Recommended practices:

* Require unique passwords.
* Encourage long passphrases.
* Use approved password managers.
* Avoid unnecessary password reuse.
* Protect password reset workflows.
* Store passwords using appropriate password-hashing mechanisms.
* Monitor suspicious authentication activity.
* Block known compromised passwords where supported.

Passwords should never be stored in plaintext or committed to source control.

# 🗁 Multi-Factor Authentication for Users

MFA requires users to provide additional authentication evidence beyond a password.

For example:

1. User enters a password.
2. Identity provider validates the password.
3. User completes a security-key challenge.
4. Identity provider establishes the authenticated session.

Recommended MFA priorities:

1. FIDO2 security keys or passkeys.
2. Other phishing-resistant enterprise authentication methods.
3. Authenticator applications.
4. SMS or email codes only where stronger alternatives are unavailable and organizational risk permits.

Privileged accounts should receive the strongest supported authentication controls.

# 🗁 User Authorization

After authentication, authorization determines what the user can access.

Authorization can be managed through:

* Direct permission assignments.
* Group membership.
* Role assignments.
* Resource policies.
* Conditional access rules.
* Attribute-based policies.

Direct permission assignment can be appropriate for exceptional cases, but group-based role management is generally easier to maintain.

# 🗁 User Lifecycle Management

User lifecycle management controls an identity from initial creation through retirement.

Typical lifecycle stages:

| Stage | Description |
|---|---|
| Joiner | New person joins the organization |
| Provisioning | Account and required access are created |
| Active | User performs assigned responsibilities |
| Mover | User changes department or job responsibilities |
| Access Review | Existing permissions are reviewed |
| Suspension | Access is temporarily disabled |
| Leaver | User leaves the organization |
| Deprovisioning | Accounts and permissions are removed |

The joiner-mover-leaver model helps ensure that access remains aligned with organizational responsibilities.

# 🗁 Joiner-Mover-Leaver Process

```mermaid
flowchart TD
    Joiner[New Employee]
    Provision[Create Identity and Assign Access]
    Active[Active Employment]
    Mover[Role or Department Change]
    Review[Review Existing Access]
    Update[Modify Groups and Permissions]
    Leaver[Employment Ends]
    Disable[Disable Account and Sessions]
    Revoke[Revoke Credentials and Access]
    Retain[Retain Required Audit Records]

    Joiner --> Provision
    Provision --> Active
    Active --> Mover
    Mover --> Review
    Review --> Update
    Update --> Active
    Active --> Leaver
    Leaver --> Disable
    Disable --> Revoke
    Revoke --> Retain
```

# 🗁 User Deprovisioning

Deprovisioning removes or disables access when an account is no longer required.

Typical actions include:

* Disable the user account.
* Revoke active sessions.
* Revoke refresh tokens where supported.
* Remove group memberships.
* Remove role assignments.
* Revoke credentials and keys.
* Disable application access.
* Transfer ownership of business resources.
* Preserve required audit records.
* Review delegated permissions.

Disabling a login alone may not immediately invalidate every existing session or credential. The deprovisioning process must address all relevant access paths.

# 🗁 User Suspension vs Deletion

| Operation | Description | Typical Use |
|---|---|---|
| Suspend | Temporarily prevents access | Investigation or temporary absence |
| Disable | Prevents normal account authentication | Employment termination or security response |
| Delete | Removes the identity record according to platform behavior | Approved identity retirement |
| Revoke Sessions | Invalidates active sessions where supported | Suspected account compromise |
| Revoke Credentials | Invalidates keys, certificates, or tokens where supported | Credential exposure |

Organizations should define retention and deletion requirements before permanently removing user records.

# 🗁 User Access Reviews

Access reviews verify that users still require their assigned permissions.

A review should examine:

* Active accounts.
* Inactive accounts.
* Privileged users.
* Group memberships.
* Role assignments.
* External users.
* Temporary access.
* Emergency accounts.
* Unused permissions.
* Conflicting responsibilities.

Example review schedule:

| Account Category | Suggested Review Frequency |
|---|---|
| Privileged accounts | Monthly or more frequently according to risk |
| Standard users | Quarterly |
| External users | Monthly or at contract milestones |
| Emergency accounts | Periodic testing and review |
| Temporary access | At expiration or completion |
| Service-related human access | Based on operational risk |

The final schedule should follow organizational policy and applicable compliance requirements.

# 🗁 User Account Security

User account security protects identities from unauthorized access.

Important controls include:

**Account protection**

Use unique identities, strong authentication, and secure recovery mechanisms.

**Login protection**

Apply rate limiting, suspicious-login detection, and risk-based authentication where supported.

**Privilege control**

Avoid permanent administrator permissions for ordinary activities.

**Session protection**

Use appropriate session expiration, token revocation, and device controls.

**Monitoring**

Track login activity, role changes, password resets, and privileged operations.

**Lifecycle automation**

Automate account provisioning and deprovisioning using approved identity workflows.

# 🗁 External and Guest Users

External users are identities belonging to organizations outside the primary organization.

Examples:

* Contractors.
* Consultants.
* Business partners.
* Vendors.
* External auditors.

Guest access should be restricted to the resources required for the collaboration.

Recommended controls:

* Verify the external identity.
* Require strong authentication.
* Set access expiration.
* Restrict resource scope.
* Review guest membership.
* Monitor external account activity.
* Remove access when collaboration ends.

External access should not automatically inherit broad internal permissions.

# 🗁 User Identity Federation

Federation allows an organization to use an external identity provider to authenticate users.

For example, a company may use its workforce identity provider to authenticate employees who access AWS, Azure, Google Cloud, or third-party applications.

Common federation technologies include:

* OpenID Connect.
* SAML 2.0.

Federation reduces the need to maintain separate passwords across applications and supports centralized identity governance.

Federated authentication does not automatically determine all application permissions. Authorization must still be configured separately.

# 🗁 User Attributes

User attributes provide information used for identity management, access control, and administration.

Examples:

| Attribute | Example | Purpose |
|---|---|---|
| Department | Engineering | Organizational grouping |
| Job Title | Software Engineer | Responsibility context |
| Location | Dhaka | Administrative information |
| Employee ID | EMP-1024 | Internal identification |
| Manager | Engineering Manager | Approval workflow |
| Employment Status | Active | Lifecycle management |
| User Type | Employee | Identity classification |
| Cost Center | IT-Operations | Financial administration |

Attributes should be accurate, protected, and updated when user responsibilities change.

# 🗁 Directory Services

A directory service stores and organizes identity information.

It may contain:

* Users.
* Groups.
* Computers.
* Organizational units.
* Attributes.
* Authentication-related information.
* Directory access policies.

Common directory technologies include:

* Microsoft Active Directory.
* Microsoft Entra ID.
* OpenLDAP.
* Cloud Identity.
* Enterprise identity providers.

# 🗁 LDAP Fundamentals

Lightweight Directory Access Protocol (LDAP) is used to access and manage directory information.

LDAP commonly represents directory entries in a hierarchical structure.

Example distinguished name:

```text
uid=developer01,ou=engineering,dc=example,dc=com
```

Common LDAP attributes include:

* `uid`
* `cn`
* `sn`
* `mail`
* `givenName`
* `memberOf`

LDAP is a directory access protocol. It should not be confused with a complete authentication and federation architecture.

# 🗁 Microsoft Entra ID Users

Microsoft Entra ID manages workforce and external identities for Microsoft cloud environments and integrated applications.

Common capabilities include:

* User creation.
* Group membership.
* Authentication methods.
* MFA.
* Conditional Access.
* Identity protection.
* Guest user management.
* Access reviews.
* Self-service password reset.

Example: list users with Azure CLI.

```bash
az ad user list \
  --output table
```

Create a user:

```bash
az ad user create \
  --display-name "Development Engineer" \
  --user-principal-name developer@example.com \
  --password "<temporary-password>" \
  --force-change-password-next-sign-in true
```

Use approved secure provisioning practices for initial credentials. Do not place real passwords in shared scripts, shell history, or source control.

Inspect a specific user:

```bash
az ad user show \
  --id developer@example.com
```

Disable a user:

```bash
az ad user update \
  --id developer@example.com \
  --account-enabled false
```

# 🗁 AWS IAM Users

AWS IAM users are identities created within an AWS account.

They can have:

* Console passwords.
* Access keys.
* Attached identity-based policies.
* Group memberships.
* MFA devices.

AWS IAM users are different from IAM roles.

An IAM role is an assumable identity that provides temporary credentials when an authorized principal assumes it.

For human workforce access, AWS IAM Identity Center and federated access are generally preferable to creating long-lived IAM user credentials for every employee.

Example: list IAM users.

```bash
aws iam list-users
```

Create an IAM user:

```bash
aws iam create-user \
  --user-name developer01
```

List user information:

```bash
aws iam get-user \
  --user-name developer01
```

List a user's group memberships:

```bash
aws iam list-groups-for-user \
  --user-name developer01
```

List attached user policies:

```bash
aws iam list-attached-user-policies \
  --user-name developer01
```

Create an access key only when a justified use case requires it:

```bash
aws iam create-access-key \
  --user-name developer01
```

Access-key creation should be followed by secure storage, restricted permissions, monitoring, and a defined rotation or retirement process. Prefer temporary credentials when supported.

# 🗁 Google Cloud User Identities

Google Cloud human identities generally originate from Google Workspace, Cloud Identity, or an external identity provider.

These identities can be granted access to Google Cloud resources through IAM policy bindings.

Google Cloud service accounts are separate workload identities and should not be treated as ordinary human user accounts.

Example: inspect the active Google Cloud identity.

```bash
gcloud auth list
```

Inspect project IAM policy:

```bash
gcloud projects get-iam-policy <project-id>
```

Grant a user the Viewer role:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

Remove a role binding when access is no longer required:

```bash
gcloud projects remove-iam-policy-binding <project-id> \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

# 🗁 User Management Across Cloud Providers

| Capability | AWS | Microsoft Azure | Google Cloud |
|---|---|---|---|
| Human identity management | IAM users or federated identities | Microsoft Entra ID | Cloud Identity, Google Workspace, or federation |
| Centralized workforce access | IAM Identity Center | Microsoft Entra ID | Cloud Identity and federation |
| User grouping | IAM groups and identity center groups | Entra ID groups | Google Groups and supported identity groups |
| User authorization | IAM policies and roles | Azure RBAC assignments | IAM policy bindings |
| MFA | Supported IAM and federation methods | Entra authentication methods | Google identity authentication methods |
| External access | Federated access | B2B collaboration | Workforce federation and external identities |
| Audit | CloudTrail and related services | Entra audit and sign-in logs | Cloud Audit Logs and identity logs |

The provider-specific identity model should be understood before designing cross-cloud user management.

# 🗁 User Management Automation

Organizations often automate identity lifecycle operations using:

* Identity Governance and Administration (IGA) platforms.
* SCIM provisioning.
* Directory synchronization.
* Human Resources integrations.
* Identity provider APIs.
* Infrastructure as Code.
* Workflow automation.

System for Cross-domain Identity Management (SCIM) is a standard for exchanging identity information between systems.

SCIM commonly supports user and group provisioning, updates, and deactivation.

Automation should include approval controls, error handling, audit records, and reconciliation.

# 🗁 User Security Monitoring

User identity events should be monitored continuously.

Important events include:

* User creation.
* User deletion.
* Account disablement.
* Password reset.
* MFA enrollment or removal.
* Successful login.
* Failed login.
* New device registration.
* Role assignment.
* Group membership changes.
* Privileged access activation.
* External guest invitation.
* Unusual session activity.

Example monitoring metrics:

| Metric | Purpose |
|---|---|
| Active user count | Understand account population |
| Inactive account count | Identify stale identities |
| MFA coverage | Measure authentication protection |
| Privileged user count | Track administrative exposure |
| Failed login rate | Detect suspicious authentication |
| External user count | Monitor guest access |
| Access review completion | Measure governance effectiveness |
| Deprovisioning time | Measure access removal efficiency |

# 🗁 Common User Management Mistakes

**Shared user accounts**

Multiple people use the same identity, reducing accountability.

**Excessive permissions**

Users receive administrative permissions without a valid business requirement.

**Inactive accounts**

Former employees or unused identities retain access.

**Incomplete deprovisioning**

Accounts are disabled, but sessions, credentials, or delegated access remain active.

**Uncontrolled guest accounts**

External identities retain access after collaboration ends.

**Manual provisioning without approval**

Accounts are created without appropriate ownership or access validation.

**Poor attribute management**

Outdated department or job information causes incorrect access assignments.

**Weak recovery processes**

Insecure password reset and recovery workflows allow account takeover.

# 🗁 Practical Lab: Create a User Management Inventory

**Objective**

Build a user inventory for a cloud engineering organization.

Create the following sample records:

| User ID | Username | Department | Role | Status |
|---|---|---|---|---|
| USR-001 | developer01 | Engineering | Developer | Active |
| USR-002 | developer02 | Engineering | Developer | Active |
| USR-003 | cloudadmin | IT Operations | Administrator | Active |
| USR-004 | analyst01 | Security | Security Analyst | Active |
| USR-005 | auditor01 | Compliance | Auditor | Active |
| USR-006 | contractor01 | External | Contractor | Temporary |

Tasks:

1. Identify human and external identities.
2. Define authentication requirements.
3. Identify privileged users.
4. Assign appropriate groups.
5. Define access expiration for the contractor.
6. Establish an access review schedule.
7. Document deprovisioning procedures.
8. Identify accounts that require additional monitoring.

Expected result:

A user inventory that supports identity governance and access reviews.

# 🗁 Practical Lab: Design a Joiner-Mover-Leaver Workflow

**Objective**

Create a documented user lifecycle process.

Tasks:

1. Define the identity creation request.
2. Identify the approving manager.
3. Determine required user attributes.
4. Define default group membership.
5. Specify role assignment rules.
6. Define the process for department changes.
7. Establish access review requirements.
8. Define account suspension and deprovisioning.
9. Identify credentials and sessions requiring revocation.
10. Record all lifecycle activities.

Expected result:

A repeatable lifecycle workflow that keeps access aligned with current responsibilities.

# 🗁 Practical Lab: Inspect Cloud User Accounts

**Objective**

Review user identities in a test cloud environment.

AWS:

```bash
aws iam list-users
aws iam list-groups
aws iam list-roles
```

Azure:

```bash
az ad user list --output table
az ad group list --output table
az role assignment list --all --output table
```

Google Cloud:

```bash
gcloud auth list
gcloud projects get-iam-policy <project-id>
```

Tasks:

1. Identify human identities.
2. Identify privileged identities.
3. Review group memberships.
4. Inspect role assignments.
5. Identify unnecessary access.
6. Review account status.
7. Document recommendations.

Use authorized accounts and test environments for these exercises.

# 🗁 User Management Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| User cannot sign in | Disabled account or invalid credentials | Verify account status and authentication configuration |
| User has unexpected access | Excessive group or role membership | Review effective permissions |
| New user cannot access an application | Missing group assignment or provisioning delay | Inspect application assignment and synchronization |
| Former employee can still access resources | Incomplete deprovisioning | Revoke sessions, credentials, and remaining assignments |
| MFA enrollment fails | Unsupported method or device issue | Verify authentication policy and device registration |
| Guest user cannot access a resource | Missing external collaboration permissions | Review guest invitation and resource authorization |
| User receives excessive privileges | Broad role inherited from a parent scope | Inspect inherited assignments and narrow the scope |
| Directory synchronization fails | Connector or attribute mapping issue | Inspect synchronization logs and configuration |
| Password reset does not work | Recovery policy or identity verification issue | Review password reset configuration |
| User appears in multiple directories | Duplicate identity or synchronization issue | Reconcile identity records and source-of-authority settings |

# 🗁 Knowledge Check

1. What is an IAM user?
2. Why should employees have individual accounts?
3. What is the difference between a standard and privileged user?
4. What is a break-glass account?
5. Why should shared accounts be avoided?
6. How do human identities differ from workload identities?
7. What is user provisioning?
8. What is deprovisioning?
9. What is the joiner-mover-leaver model?
10. Why is disabling an account not always sufficient for complete access revocation?
11. What is an access review?
12. Why should external users have expiration dates?
13. What is directory service?
14. What is LDAP?
15. What is SCIM used for?
16. How do AWS IAM users differ from IAM roles?
17. Where are typical Azure workforce identities managed?
18. How do Google Cloud human identities differ from service accounts?
19. What is privileged access monitoring?
20. Which identity lifecycle events should be audited?

# 🗁 Summary

IAM user management provides the processes and controls required to manage human identities throughout their organizational lifecycle.

A secure implementation uses individual accounts, strong authentication, appropriate group and role assignments, controlled external access, regular reviews, and reliable deprovisioning.

Centralized identity management and lifecycle automation help maintain consistent access governance across cloud environments.

The next document explores groups, including group membership, permission inheritance, nested groups, and group-based access management.
