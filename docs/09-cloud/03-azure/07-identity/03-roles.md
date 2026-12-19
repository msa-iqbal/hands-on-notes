# Microsoft Entra Roles

Microsoft Entra roles define administrative permissions for managing identity-related objects and services within a Microsoft Entra tenant.

They determine which administrative operations an identity can perform, such as managing users, groups, applications, authentication policies, and directory settings.

Role-based administration helps organizations enforce the principle of least privilege by granting administrators only the permissions required for their responsibilities.

Microsoft Entra roles are different from Azure resource roles. Microsoft Entra roles primarily control directory administration, while Azure RBAC controls access to Azure resources.

# 🗁 What Are Microsoft Entra Roles?

A Microsoft Entra role is a collection of permissions that can be assigned to users, groups, or supported service principals.

For example:

* User Administrator can manage supported user operations.
* Groups Administrator can manage supported group operations.
* Application Administrator can manage application registrations and enterprise applications.
* Security Administrator can manage supported security configurations.
* Global Administrator has broad administrative permissions across the tenant.

Example:

```text
Administrator
     |
     v
Microsoft Entra Role Assignment
     |
     v
Assigned Role
     |
     v
Role Permissions
     |
     v
Authorized Directory Operations
```

A role assignment determines the administrative permissions available to the assigned identity within the applicable scope.

# 🗁 Role-Based Access Control

Role-Based Access Control (RBAC) is an access-control model in which permissions are assigned through roles rather than granted individually to every user.

The basic components are:

| Component | Description |
|---|---|
| Security Principal | Identity receiving permissions |
| Role Definition | Collection of permitted operations |
| Scope | Boundary within which permissions apply |
| Role Assignment | Associates a principal with a role at a scope |

Example:

```mermaid
flowchart TD
    Admin["Administrator"]
    Assignment["Role Assignment"]
    Role["User Administrator"]
    Scope["Microsoft Entra Tenant"]
    Operations["Supported User Management Operations"]

    Admin --> Assignment
    Assignment --> Role
    Role --> Scope
    Scope --> Operations
```

This model simplifies administrative permission management and supports separation of duties.

# 🗁 Microsoft Entra Roles vs Azure RBAC

Although both systems use roles, they manage different administrative environments.

| Feature | Microsoft Entra Roles | Azure RBAC |
|---|---|---|
| Primary purpose | Directory administration | Azure resource access |
| Scope | Tenant and supported directory objects | Management group, subscription, resource group, resource |
| Example role | User Administrator | Virtual Machine Contributor |
| Manages | Users, groups, applications, directory settings | Virtual machines, storage accounts, networks |
| Management interface | Microsoft Entra admin center | Azure Portal and Azure RBAC |
| Permission model | Directory role permissions | Azure resource operations |

Example:

```text
Microsoft Entra Role:
  Groups Administrator

Can:
  Manage supported directory groups

Azure RBAC Role:
  Storage Account Contributor

Can:
  Manage storage account resources
```

An administrator may need both role types to perform operations across identity and Azure resource environments.

# 🗁 Built-In Microsoft Entra Roles

Microsoft provides predefined roles for common administrative responsibilities.

Important roles include:

| Role | Primary Responsibility |
|---|---|
| Global Administrator | Broad tenant administration |
| Global Reader | Read-only access to broad tenant information |
| User Administrator | Manage users and certain groups |
| Groups Administrator | Manage groups |
| Application Administrator | Manage application registrations and enterprise applications |
| Cloud Application Administrator | Manage cloud application configurations |
| Security Administrator | Manage supported security settings |
| Security Reader | Read supported security information |
| Conditional Access Administrator | Manage Conditional Access policies |
| Authentication Administrator | Manage supported authentication methods |
| Privileged Authentication Administrator | Manage authentication methods for privileged identities and other supported accounts |
| Privileged Role Administrator | Manage privileged role assignments |
| Directory Readers | Read directory information |
| License Administrator | Manage supported license assignments |
| Helpdesk Administrator | Perform supported user support operations |
| Reports Reader | Read supported reporting information |

The exact permissions of each role are defined by Microsoft and can change as the platform evolves.

# 🗁 Global Administrator

Global Administrator is one of the most powerful Microsoft Entra directory roles.

It provides broad administrative control over the tenant.

Typical responsibilities include:

* Managing tenant-wide settings.
* Managing users and groups.
* Managing directory roles.
* Managing application configurations.
* Managing supported security settings.
* Managing tenant-level identity configurations.

Because of its extensive permissions, organizations should minimize the number of permanent Global Administrator assignments.

Recommended practices:

* Maintain dedicated administrative accounts.
* Require strong authentication.
* Use Privileged Identity Management where available.
* Protect emergency access accounts.
* Monitor privileged sign-ins.
* Review assignments regularly.

# 🗁 Global Reader

Global Reader provides broad read-only access to supported directory and administrative information.

It is useful for:

* Security assessments.
* Compliance reviews.
* Architecture reviews.
* Administrative audits.
* Read-only troubleshooting.

Global Reader does not provide the same modification permissions as Global Administrator.

However, read access to directory information can still expose sensitive organizational details and should be controlled.

# 🗁 User Administrator

User Administrator manages supported user-related operations.

Common responsibilities include:

* Creating users.
* Updating user properties.
* Managing supported account settings.
* Managing passwords for permitted accounts.
* Managing certain group operations.

Some privileged account and authentication operations require more powerful roles.

The role does not automatically grant unrestricted access to every user or every identity operation.

# 🗁 Groups Administrator

Groups Administrator manages supported directory group operations.

Common responsibilities include:

* Creating groups.
* Updating group properties.
* Managing group membership.
* Managing group ownership.
* Managing supported group settings.

This role is useful when group administration should be separated from broader tenant administration.

# 🗁 Application Administrator

Application Administrator manages application registrations and enterprise applications within the permissions and restrictions defined for the role.

Common responsibilities include:

* Managing application registrations.
* Configuring supported authentication settings.
* Managing enterprise applications.
* Managing supported application credentials.
* Configuring supported application permissions.

Application administration can have significant security implications because application credentials and permissions can provide access to organizational data.

Application permissions and consent policies should be reviewed carefully.

# 🗁 Cloud Application Administrator

Cloud Application Administrator manages supported cloud application configurations.

It is commonly used for enterprise application administration without granting the full set of permissions associated with Global Administrator.

Organizations should choose between Application Administrator and Cloud Application Administrator based on the required administrative tasks.

# 🗁 Security Administrator

Security Administrator manages supported security-related configurations.

Typical responsibilities include:

* Managing supported security settings.
* Configuring security policies.
* Responding to security-related administrative requirements.
* Managing supported security configurations in integrated services.

The exact permissions available depend on the role definition and connected service.

# 🗁 Security Reader

Security Reader provides read-only access to supported security information.

It is useful for:

* Security monitoring.
* Investigation.
* Compliance reviews.
* Security posture assessments.
* Read-only incident analysis.

It separates security visibility from the ability to modify security configurations.

# 🗁 Conditional Access Administrator

Conditional Access Administrator manages Conditional Access policies.

Typical responsibilities include:

* Creating policies.
* Updating policy conditions.
* Configuring grant controls.
* Configuring session controls.
* Managing policy state.

Conditional Access changes can affect large numbers of users.

A controlled deployment process should include:

1. Reviewing policy requirements.
2. Testing with a limited group.
3. Using report-only mode where appropriate.
4. Reviewing sign-in results.
5. Expanding enforcement gradually.
6. Maintaining emergency access procedures.

# 🗁 Authentication Administrator

Authentication Administrator manages supported authentication methods for users within the role's permitted administrative scope.

Common responsibilities include:

* Managing supported authentication methods.
* Helping users recover access.
* Resetting authentication methods where permitted.
* Supporting authentication troubleshooting.

Operations involving privileged users may require Privileged Authentication Administrator.

# 🗁 Privileged Role Administrator

Privileged Role Administrator manages privileged directory role assignments and related role-management operations.

Typical responsibilities include:

* Assigning directory roles.
* Removing role assignments.
* Managing eligible role assignments through supported workflows.
* Managing privileged role settings in supported scenarios.

Because this role can grant administrative privileges to other identities, it should be tightly controlled and monitored.

# 🗁 Least Privilege Principle

The principle of least privilege means granting an identity only the permissions necessary to perform its assigned responsibilities.

Example:

| Job Responsibility | Appropriate Role Example |
|---|---|
| Review tenant configuration | Global Reader |
| Manage ordinary users | User Administrator |
| Manage directory groups | Groups Administrator |
| Manage application configurations | Application Administrator |
| Review security information | Security Reader |
| Manage Conditional Access policies | Conditional Access Administrator |

Avoid assigning Global Administrator simply because an administrator needs to perform one specialized task.

# 🗁 Role Assignment

A role assignment associates an identity with a directory role.

The assignment can be made through the Microsoft Entra admin center, Microsoft Graph, PowerShell, or supported administrative automation.

Typical assignment information includes:

* Role name.
* Role definition ID.
* Assigned identity.
* Assignment scope.
* Assignment type.
* Assignment duration, where applicable.

Example:

```mermaid
flowchart TD
    User["User Identity"]
    Role["Groups Administrator"]
    Assignment["Directory Role Assignment"]
    Tenant["Microsoft Entra Tenant"]

    User --> Assignment
    Role --> Assignment
    Assignment --> Tenant
```

A role assignment should be created only after verifying the administrator's responsibilities and the intended scope.

# 🗁 Assigning Roles Through Microsoft Entra Admin Center

Typical steps:

1. Open the Microsoft Entra admin center.
2. Navigate to Roles and administrators.
3. Search for the required role.
4. Open the role.
5. Select Add assignments.
6. Search for the user or supported group.
7. Select the intended identity.
8. Review the assignment.
9. Complete the operation.

The available assignment options depend on the role, identity type, licensing, and tenant configuration.

# 🗁 Assigning Roles with Microsoft Graph PowerShell

Microsoft Graph PowerShell provides commands for managing directory role assignments.

Connect with an appropriate permission:

```powershell
Connect-MgGraph -Scopes "RoleManagement.ReadWrite.Directory"
```

Retrieve the role definition:

```powershell
$role = Get-MgRoleManagementDirectoryRoleDefinition `
    -Filter "displayName eq 'Groups Administrator'"
```

Retrieve the user:

```powershell
$user = Get-MgUser `
    -UserId "admin@example.com"
```

Create the role assignment:

```powershell
New-MgRoleManagementDirectoryRoleAssignment `
    -PrincipalId $user.Id `
    -RoleDefinitionId $role.Id `
    -DirectoryScopeId "/"
```

The `/` directory scope represents the tenant-wide directory scope for this assignment.

The administrator running the command must have sufficient privileges and the required Microsoft Graph permissions.

# 🗁 Removing Role Assignments

Role assignments should be removed when an administrator no longer requires the associated privileges.

First retrieve the assignment:

```powershell
$assignments = Get-MgRoleManagementDirectoryRoleAssignment `
    -Filter "principalId eq '<principal-object-id>'"
```

Inspect the returned assignments and identify the exact assignment to remove.

Then:

```powershell
Remove-MgRoleManagementDirectoryRoleAssignment `
    -UnifiedRoleAssignmentId "<role-assignment-id>"
```

Avoid removing assignments without verifying the target identity and role.

# 🗁 Administrative Units

Administrative Units provide a way to delegate administrative permissions over a defined subset of directory objects.

They are useful for organizations with multiple departments, branches, or regional administration teams.

Example:

```mermaid
flowchart TD
    Tenant["Microsoft Entra Tenant"]
    HQ["Head Office Administrative Unit"]
    Branch["Branch Office Administrative Unit"]
    HQUsers["Head Office Users"]
    BranchUsers["Branch Users"]
    HQAdmin["Head Office Administrator"]
    BranchAdmin["Branch Administrator"]

    Tenant --> HQ
    Tenant --> Branch
    HQ --> HQUsers
    Branch --> BranchUsers
    HQAdmin --> HQ
    BranchAdmin --> Branch
```

For example:

* A regional administrator manages users in one region.
* A department administrator manages supported objects in one department.
* A local helpdesk team handles user administration for a specific organizational unit.

Administrative Unit support and role scope are not universal across all directory roles and operations. Verify the supported scope before designing delegated administration.

# 🗁 Role Assignment Scope

Microsoft Entra directory roles can be assigned at supported directory scopes.

Common examples include:

* Tenant-wide directory scope.
* Administrative Unit scope.

The role's supported scope determines where its permissions can be applied.

This differs from Azure RBAC, which supports resource hierarchy scopes such as management groups, subscriptions, resource groups, and individual resources.

# 🗁 Permanent and Eligible Role Assignments

Privileged Identity Management supports different approaches to privileged role assignment.

**Permanent assignment**

The identity has the assigned role continuously.

**Eligible assignment**

The identity is eligible to activate the role when required, subject to configured activation controls.

Example:

```mermaid
flowchart TD
    Admin["Administrator"]
    Eligible["Eligible Role"]
    Request["Activation Request"]
    MFA["Authentication Requirement"]
    Approval{"Approval Required?"}
    Active["Active Privileged Role"]
    Expire["Assignment Activation Expires"]

    Admin --> Eligible
    Eligible --> Request
    Request --> MFA
    MFA --> Approval
    Approval -->|Yes| Active
    Approval -->|No| Active
    Active --> Expire
```

Eligible assignments reduce standing privilege and support just-in-time administrative access.

# 🗁 Role Activation Controls

Privileged Identity Management can enforce activation requirements such as:

* Multi-factor authentication.
* Approval.
* Justification.
* Ticket information.
* Activation duration.
* Notifications.
* Access reviews.

These controls help organizations ensure that privileged access is intentional and traceable.

# 🗁 Role Management Security

Administrative role management is a critical security responsibility.

Recommended practices:

* Minimize permanent Global Administrator assignments.
* Use dedicated administrative identities.
* Require strong authentication.
* Use phishing-resistant methods where appropriate.
* Use PIM for eligible privileged access.
* Review role assignments regularly.
* Separate security administration from routine user administration.
* Monitor privileged role changes.
* Alert on unexpected role assignments.
* Protect emergency access accounts.
* Document administrative responsibilities.
* Use Administrative Units when delegated scope is appropriate.
* Avoid granting broad roles for isolated tasks.

# 🗁 Monitoring Role Assignments

Microsoft Entra audit logs record directory changes, including supported role assignment operations.

Administrators should monitor:

* New role assignments.
* Role assignment removals.
* Changes to privileged role settings.
* PIM activation events.
* Administrative Unit changes.
* Unexpected Global Administrator assignments.

Monitoring helps detect privilege escalation and unauthorized administrative changes.

# 🗁 Troubleshooting Role Assignments

**Administrator cannot perform an operation**

Check:

1. Whether the correct directory role is assigned.
2. Whether the assignment is active.
3. Whether the assignment scope includes the target object.
4. Whether the operation requires a more privileged role.
5. Whether the administrator has completed required activation.
6. Whether additional Microsoft Graph permissions or consent are required.

**Role assignment fails**

Check:

1. Whether the role definition exists.
2. Whether the target identity exists.
3. Whether the role supports the requested scope.
4. Whether the assigning administrator has sufficient permissions.
5. Whether the identity type is supported.
6. Whether PIM or role-assignment restrictions apply.

**Administrator cannot manage users in an Administrative Unit**

Check:

1. Whether the user belongs to the Administrative Unit.
2. Whether the role is assigned at the intended Administrative Unit scope.
3. Whether the requested operation supports scoped administration.
4. Whether the role has the required permissions.

# 🗁 Practical Lab: Assign a Directory Role

**Objective:** Assign the Groups Administrator role to a test administrator using Microsoft Graph PowerShell.

**Step 1: Connect to Microsoft Graph**

```powershell
Connect-MgGraph -Scopes `
    "RoleManagement.ReadWrite.Directory", `
    "User.Read.All"
```

**Step 2: Retrieve the Role Definition**

```powershell
$role = Get-MgRoleManagementDirectoryRoleDefinition `
    -Filter "displayName eq 'Groups Administrator'"
```

**Step 3: Retrieve the Test Administrator**

```powershell
$user = Get-MgUser `
    -UserId "admin@example.com"
```

**Step 4: Create the Role Assignment**

```powershell
$assignment = New-MgRoleManagementDirectoryRoleAssignment `
    -PrincipalId $user.Id `
    -RoleDefinitionId $role.Id `
    -DirectoryScopeId "/"
```

**Step 5: Verify the Assignment**

```powershell
Get-MgRoleManagementDirectoryRoleAssignment `
    -Filter "principalId eq '$($user.Id)'"
```

**Step 6: Review the Result**

Confirm:

* The correct user is assigned.
* The role is Groups Administrator.
* The scope is tenant-wide.
* The assignment is visible in the directory.

**Step 7: Clean Up**

Remove the test assignment using its exact assignment ID if it is no longer required.

```powershell
Remove-MgRoleManagementDirectoryRoleAssignment `
    -UnifiedRoleAssignmentId $assignment.Id
```

Perform this lab in a test tenant with an appropriately privileged administrator account.

# 🗁 Knowledge Check

1. What is a Microsoft Entra directory role?
2. What is Role-Based Access Control?
3. What are the components of a role assignment?
4. How do Microsoft Entra roles differ from Azure RBAC roles?
5. What permissions does Global Administrator provide?
6. What is the purpose of Global Reader?
7. What is the responsibility of User Administrator?
8. What does Groups Administrator manage?
9. How do Application Administrator and Cloud Application Administrator differ?
10. What is the purpose of Conditional Access Administrator?
11. What is the difference between Security Administrator and Security Reader?
12. What is Privileged Role Administrator?
13. What is the principle of least privilege?
14. How can a directory role be assigned through Microsoft Graph PowerShell?
15. How can a role assignment be removed?
16. What is an Administrative Unit?
17. How does scoped directory administration work?
18. What is the difference between permanent and eligible role assignments?
19. How does PIM support just-in-time administration?
20. What activation controls can PIM enforce?
21. Why should organizations minimize permanent Global Administrator assignments?
22. How can audit logs help detect privilege escalation?
23. How would you design delegated administration for a multinational organization?
24. How would you investigate an administrator who cannot manage a particular directory object?

# 🗁 Official Documentation

* [Microsoft Entra Built-In Roles](https://learn.microsoft.com/entra/identity/role-based-access-control/permissions-reference)
* [Microsoft Entra Role-Based Access Control](https://learn.microsoft.com/entra/identity/role-based-access-control/custom-overview)
* [Assign Microsoft Entra Roles](https://learn.microsoft.com/entra/identity/role-based-access-control/manage-roles-portal)
* [Manage Role Assignments with Microsoft Graph](https://learn.microsoft.com/graph/api/rbacapplication-post-roleassignments)
* [Microsoft Graph Role Management](https://learn.microsoft.com/graph/api/resources/rolemanagement)
* [Administrative Units](https://learn.microsoft.com/entra/identity/role-based-access-control/administrative-units)
* [Privileged Identity Management](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-configure)
* [Activate Microsoft Entra Roles](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-how-to-activate-role)
* [Microsoft Entra Audit Logs](https://learn.microsoft.com/entra/identity/monitoring-health/concept-audit-logs)
* [Azure RBAC Overview](https://learn.microsoft.com/azure/role-based-access-control/overview)
