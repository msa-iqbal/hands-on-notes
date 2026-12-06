# Users and Groups

Users and groups are fundamental identity objects in Microsoft Entra ID. They allow organizations to manage employee identities, external collaborators, application access, and administrative responsibilities.

A **user** represents an individual identity that can authenticate and access organizational resources.

A **group** is a collection of identities that simplifies permission management, application assignment, collaboration, and administration.

Instead of assigning permissions individually to hundreds of users, administrators can organize users into groups and assign access to those groups.

# 🗁 Understanding User Objects

A Microsoft Entra user object represents an identity in a tenant.

User objects contain identity and directory information, including:

* Display name.
* User principal name (UPN).
* Object ID.
* Email address.
* Department.
* Job title.
* Account status.
* Assigned licenses.
* Authentication methods.
* Group memberships.

Example user:

```json
{
  "displayName": "Muhammad Iqbal",
  "userPrincipalName": "iqbal@example.com",
  "mail": "iqbal@example.com",
  "department": "Engineering",
  "jobTitle": "Software Engineer",
  "accountEnabled": true
}
```

This is an illustrative representation of user properties, not a complete Microsoft Graph user object.

# 🗁 User Principal Name

The User Principal Name (UPN) is a sign-in name associated with a user account.

It generally follows this format:

```text
username@domain
```

Examples:

```text
admin@company.com
developer@company.com
support@company.com
```

A UPN is not necessarily the same as the user's email address.

An organization can configure different values for the UPN and mail properties.

# 🗁 Object ID

Every Microsoft Entra directory object has a unique object ID within its tenant.

The object ID identifies the specific directory object.

Example:

```text
Display Name:
  Muhammad Iqbal

User Principal Name:
  iqbal@example.com

Object ID:
  6f9619ff-8b86-d011-b42d-00cf4fc964ff
```

Object IDs are commonly used in:

* Azure role assignments.
* Application authorization.
* Microsoft Graph requests.
* Group membership operations.
* Automation scripts.
* Identity troubleshooting.

Do not confuse a user's object ID with their UPN or application client ID.

# 🗁 Types of Users

Microsoft Entra ID supports different user identity scenarios.

| User Type | Description |
|---|---|
| Member | An identity belonging to the organization's directory |
| Guest | An external identity invited to collaborate |
| Internal User | A person represented by an organizational identity |
| External User | An identity originating outside the organization |
| Cloud-only User | An identity managed directly in Microsoft Entra ID |
| Synchronized User | An identity synchronized from an external directory, such as Active Directory |

The user type and identity source are separate concepts. For example, a guest identity can have a different authentication source from a cloud-only member account.

# 🗁 Member Users

Member users generally represent people who belong to the organization.

Typical examples include:

* Employees.
* Developers.
* Administrators.
* IT support staff.
* Department managers.

Member users can be assigned groups, licenses, application access, and appropriate roles.

# 🗁 Guest Users

Guest users represent external people who need access to organizational resources.

Typical examples include:

* Contractors.
* Consultants.
* Vendors.
* Business partners.
* External developers.

Guest access allows collaboration without requiring the external person to become a regular internal workforce identity.

Guest accounts should have restricted permissions and periodic access reviews.

# 🗁 Cloud-Only Users

Cloud-only users are created and managed directly in Microsoft Entra ID.

Their identity lifecycle is managed through cloud identity services.

Common management operations include:

* Creating accounts.
* Updating profile properties.
* Resetting passwords.
* Disabling accounts.
* Assigning groups.
* Managing licenses.

Cloud-only identity management is useful for organizations that do not require synchronization from an on-premises directory.

# 🗁 Synchronized Users

Synchronized users originate from an external identity directory and are synchronized into Microsoft Entra ID.

A common architecture uses Microsoft Entra Connect Sync or Microsoft Entra Cloud Sync to synchronize identities from on-premises Active Directory Domain Services.

```mermaid
flowchart TD
    AD["On-Premises Active Directory"]
    Sync["Identity Synchronization"]
    Entra["Microsoft Entra ID"]
    Apps["Cloud Applications"]

    AD --> Sync
    Sync --> Entra
    Entra --> Apps
```

The synchronization configuration determines which identity attributes and objects are synchronized.

Some identity properties are authoritative in the source directory, so administrators must understand the synchronization direction before modifying them.

# 🗁 Creating Users

Users can be created through the Microsoft Entra admin center, Microsoft Graph, PowerShell, or supported automation workflows.

Typical creation steps:

1. Open the Microsoft Entra admin center.
2. Navigate to Users.
3. Select New user.
4. Choose the appropriate creation option.
5. Enter the user's identity information.
6. Configure account properties.
7. Assign required groups and licenses.
8. Review the configuration.
9. Create the user.

A new account should receive only the access required for its responsibilities.

# 🗁 Creating a User with Microsoft Graph PowerShell

Microsoft Graph PowerShell provides commands for managing directory users.

Install the module:

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser
```

Connect with the required delegated permissions:

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All"
```

Create a user:

```powershell
$passwordProfile = @{
    Password = "Replace-With-A-Strong-Temporary-Password"
    ForceChangePasswordNextSignIn = $true
}

New-MgUser `
    -DisplayName "Muhammad Iqbal" `
    -UserPrincipalName "iqbal@example.com" `
    -MailNickname "iqbal" `
    -AccountEnabled:$true `
    -PasswordProfile $passwordProfile
```

The example requires an appropriate verified domain and sufficient administrative permissions.

For production automation, obtain temporary passwords from a secure secret-management process rather than hardcoding them.

# 🗁 Creating a User with Microsoft Graph API

Microsoft Graph provides a REST API for creating user objects.

Endpoint:

```http
POST https://graph.microsoft.com/v1.0/users
```

Example request body:

```json
{
  "accountEnabled": true,
  "displayName": "Muhammad Iqbal",
  "mailNickname": "iqbal",
  "userPrincipalName": "iqbal@example.com",
  "passwordProfile": {
    "forceChangePasswordNextSignIn": true,
    "password": "Replace-With-A-Strong-Temporary-Password"
  }
}
```

The request requires an access token and appropriate Microsoft Graph permissions.

The exact permissions depend on the operation and whether delegated or application authentication is used.

# 🗁 Updating User Properties

Administrators can update supported user properties.

Examples include:

* Display name.
* Department.
* Job title.
* Office location.
* Contact information.
* Account status.

Microsoft Graph PowerShell example:

```powershell
Update-MgUser `
    -UserId "iqbal@example.com" `
    -Department "Engineering" `
    -JobTitle "Software Engineer" `
    -OfficeLocation "Dhaka"
```

Microsoft Graph REST example:

```http
PATCH https://graph.microsoft.com/v1.0/users/{user-id}
Content-Type: application/json
```

```json
{
  "department": "Engineering",
  "jobTitle": "Software Engineer",
  "officeLocation": "Dhaka"
}
```

Use the user's object ID or another supported user identifier in the endpoint.

# 🗁 Disabling and Deleting Users

Disabling an account prevents the user from signing in through that account.

It is commonly used when:

* An employee leaves the organization.
* An account is suspected of compromise.
* A temporary access restriction is required.
* An account should remain available for administrative investigation.

Microsoft Graph PowerShell:

```powershell
Update-MgUser `
    -UserId "iqbal@example.com" `
    -AccountEnabled:$false
```

Deleting a user:

```powershell
Remove-MgUser -UserId "iqbal@example.com"
```

Deletion and disabling are different operations.

Deleting a user generally moves the account into the deleted users state, where it can be restored during the applicable retention period if supported.

Before deleting an identity, review:

* Assigned licenses.
* Group ownership.
* Application ownership.
* Azure resource access.
* Mailbox and data retention requirements.
* Legal and organizational retention policies.

# 🗁 Password Management

Password management includes password changes, resets, and authentication policy enforcement.

Administrators may reset passwords when users lose access or when account recovery is required.

Microsoft Graph PowerShell example:

```powershell
$passwordProfile = @{
    Password = "Replace-With-A-Strong-Temporary-Password"
    ForceChangePasswordNextSignIn = $true
}

Update-MgUser `
    -UserId "iqbal@example.com" `
    -PasswordProfile $passwordProfile
```

Password operations require appropriate permissions and must follow the tenant's authentication policies.

Where supported, organizations should prefer phishing-resistant authentication methods rather than relying entirely on passwords.

# 🗁 Understanding Groups

A group is a directory object that contains users or other supported directory objects.

Groups simplify access management by allowing administrators to assign permissions and resources to multiple identities.

Example:

```text
Engineering Group
    |
    +---- Developer A
    |
    +---- Developer B
    |
    +---- Developer C
    |
    +---- Developer D
```

When group membership changes, access assigned through that group can be updated without modifying each user's individual assignment.

# 🗁 Types of Groups

Microsoft Entra ID supports two primary group membership categories:

1. Security groups.
2. Microsoft 365 groups.

Groups can also use different membership assignment methods.

| Group Type | Purpose |
|---|---|
| Security Group | Access control and permission assignment |
| Microsoft 365 Group | Collaboration across supported Microsoft 365 services |

Security groups and Microsoft 365 groups are not interchangeable in every scenario.

# 🗁 Security Groups

Security groups are primarily used to manage access to resources.

Common use cases include:

* Azure resource permissions.
* Application access.
* SharePoint permissions.
* Enterprise application assignments.
* Conditional Access targeting.
* Administrative access management.

Example:

```text
Security Group: Backend-Developers

Members:
  developer01@company.com
  developer02@company.com
  developer03@company.com

Assigned Access:
  Development Subscription
  Internal API
  Engineering Resources
```

A security group can be assigned an Azure RBAC role at an appropriate scope.

# 🗁 Microsoft 365 Groups

Microsoft 365 groups provide a shared membership model for collaboration across supported Microsoft 365 services.

Depending on configuration and service integration, a Microsoft 365 group can be associated with:

* Outlook group conversations.
* Shared calendars.
* SharePoint team sites.
* Planner.
* Microsoft Teams.

Microsoft 365 groups are designed for collaboration rather than being a universal replacement for security groups.

# 🗁 Group Membership Types

Microsoft Entra groups support several membership management approaches.

| Membership Type | Description |
|---|---|
| Assigned | Administrators manually add and remove members |
| Dynamic User | Membership is evaluated using user attributes |
| Dynamic Device | Membership is evaluated using device attributes |

Dynamic membership requires appropriate licensing and supported group configuration.

# 🗁 Assigned Membership

Assigned membership is manually managed.

Administrators explicitly add or remove members.

Example:

```text
Group: IT-Administrators

Members:
  admin01@company.com
  admin02@company.com
  admin03@company.com
```

This approach is suitable for groups whose membership changes infrequently or requires direct administrative control.

# 🗁 Dynamic User Groups

Dynamic user groups automatically evaluate membership based on user attributes.

For example, an organization can create a group containing all users whose department is Engineering.

Example membership rule:

```text
(user.department -eq "Engineering")
```

When a user's department changes, group membership is recalculated according to the configured rule.

A dynamic membership rule can use supported user properties and operators.

Example:

```text
(user.department -eq "Engineering")
and (user.accountEnabled -eq true)
```

This rule targets enabled users in the Engineering department.

Dynamic membership processing is asynchronous, so membership changes may not be immediate.

# 🗁 Dynamic Device Groups

Dynamic device groups use device attributes to determine membership.

Example:

```text
(device.deviceOSType -eq "Windows")
```

This rule targets devices whose operating system type is Windows.

Other supported attributes can be used to build more specific device groups.

Dynamic device groups are useful for device-management and access-control scenarios.

# 🗁 Creating a Security Group

Security groups can be created through the Microsoft Entra admin center or Microsoft Graph.

Typical steps:

1. Open Groups.
2. Select All groups.
3. Select New group.
4. Choose Security as the group type.
5. Select the membership type.
6. Enter a group name.
7. Add members when using assigned membership.
8. Create the group.

Example configuration:

```text
Group Name:
  Backend-Developers

Group Type:
  Security

Membership Type:
  Assigned

Description:
  Backend engineering access group
```

# 🗁 Creating a Group with Microsoft Graph PowerShell

Connect to Microsoft Graph:

```powershell
Connect-MgGraph -Scopes "Group.ReadWrite.All"
```

Create a security group:

```powershell
New-MgGroup `
    -DisplayName "Backend-Developers" `
    -Description "Backend engineering access group" `
    -MailEnabled:$false `
    -MailNickname "backend-developers" `
    -SecurityEnabled:$true
```

For a Microsoft 365 group, the configuration differs. Microsoft 365 groups are mail-enabled and use different settings.

# 🗁 Adding Members to Groups

Administrators can add users to assigned-membership groups.

Microsoft Graph PowerShell:

```powershell
$group = Get-MgGroup `
    -Filter "displayName eq 'Backend-Developers'"

$user = Get-MgUser `
    -UserId "developer01@company.com"

New-MgGroupMember `
    -GroupId $group.Id `
    -DirectoryObjectId $user.Id
```

The user and group must exist in the tenant, and the administrator must have sufficient permissions.

# 🗁 Removing Members from Groups

To remove a member:

```powershell
Remove-MgGroupMemberByRef `
    -GroupId "<group-object-id>" `
    -DirectoryObjectId "<user-object-id>"
```

Removing a user from a group removes access granted through that group, subject to other independent assignments.

For example, the user may still retain access through another group or a direct role assignment.

# 🗁 Listing Group Members

Microsoft Graph PowerShell:

```powershell
Get-MgGroupMember `
    -GroupId "<group-object-id>"
```

To retrieve users and inspect their properties:

```powershell
Get-MgGroupMember `
    -GroupId "<group-object-id>" `
    -All |
    Select-Object Id, AdditionalProperties
```

For scripts that need strongly typed user properties, retrieve the corresponding user objects through Microsoft Graph.

# 🗁 Nested Groups

Nested groups allow a group to contain another group where the group type and operation support nesting.

Example:

```mermaid
flowchart TD
    Organization["Organization"]
    Engineering["Engineering Group"]
    Backend["Backend Developers"]
    Frontend["Frontend Developers"]
    User1["Backend Developer"]
    User2["Frontend Developer"]

    Organization --> Engineering
    Engineering --> Backend
    Engineering --> Frontend
    Backend --> User1
    Frontend --> User2
```

Nested groups can simplify directory organization, but support for nested membership evaluation varies by service and feature.

Do not assume every Azure RBAC, application, or Conditional Access scenario automatically expands nested group membership.

# 🗁 Group Ownership

Group owners are responsible for managing supported group properties and membership.

Owners can help distribute group administration without granting every owner broad directory administrator privileges.

Example:

```text
Group:
  Backend-Developers

Owners:
  Engineering Manager
  Technical Lead

Members:
  Backend Development Team
```

Organizations should assign owners to important groups and regularly review ownership.

# 🗁 Group-Based Licensing

Group-based licensing allows administrators to assign supported product licenses to groups.

When users become members of a licensed group, eligible licenses can be assigned automatically.

Example:

```mermaid
flowchart TD
    Group["Engineering Group"]
    License["Microsoft 365 License"]
    User1["Developer A"]
    User2["Developer B"]
    User3["Developer C"]

    Group --> User1
    Group --> User2
    Group --> User3
    License --> Group
```

This approach simplifies license management for departments and teams.

License availability, service plans, and licensing requirements must be reviewed before deployment.

# 🗁 Group-Based Application Assignment

Enterprise applications can be assigned to groups where the application and tenant configuration support group assignment.

Example:

```text
Enterprise Application:
  Internal Engineering Portal

Assigned Group:
  Backend-Developers

Access:
  All eligible group members
```

When a user is added to the group, the application assignment can provide access without an individual assignment.

Some application features, including group-based assignment and provisioning behavior, have licensing or configuration requirements.

# 🗁 Groups and Azure RBAC

Security groups can be used to assign Azure resource permissions.

Example:

```mermaid
flowchart TD
    Users["Individual Users"]
    Group["Cloud-Administrators Group"]
    Role["Contributor Role"]
    Scope["Resource Group"]
    Resources["Azure Resources"]

    Users --> Group
    Group --> Role
    Role --> Scope
    Scope --> Resources
```

Instead of assigning a role to every administrator individually, assign the role to the security group.

Example Azure CLI command:

```bash
az role assignment create \
  --assignee-object-id "<group-object-id>" \
  --assignee-principal-type Group \
  --role "Reader" \
  --scope "/subscriptions/<subscription-id>/resourceGroups/<resource-group>"
```

The group receives the Reader role at the specified resource-group scope.

Users obtain that access through their applicable group membership.

# 🗁 Group Lifecycle Management

Groups require ongoing administration.

A complete lifecycle generally includes:

1. Group creation.
2. Owner assignment.
3. Membership management.
4. Access assignment.
5. Periodic access review.
6. Membership updates.
7. Group expiration or removal when no longer required.

Organizations should avoid creating large numbers of unmanaged groups without ownership or documented purposes.

# 🗁 User Lifecycle Management

User lifecycle management controls identity changes throughout an individual's relationship with an organization.

```mermaid
flowchart TD
    Joiner["Employee Joins"]
    Create["Create Identity"]
    Assign["Assign Groups and Access"]
    Active["Active Employment"]
    Change["Role or Department Changes"]
    Update["Update Access"]
    Leaver["Employee Leaves"]
    Disable["Disable Account"]
    Revoke["Revoke Sessions and Access"]
    Retain["Handle Data and Retention"]

    Joiner --> Create
    Create --> Assign
    Assign --> Active
    Active --> Change
    Change --> Update
    Update --> Active
    Active --> Leaver
    Leaver --> Disable
    Disable --> Revoke
    Revoke --> Retain
```

A robust lifecycle process should coordinate identity changes with HR, IT operations, application owners, and data-retention requirements.

# 🗁 Bulk User Management

Bulk user management is useful when onboarding or updating many users.

Microsoft Graph PowerShell can process records from CSV files.

Example CSV:

```csv
DisplayName,UserPrincipalName,Department,JobTitle
Developer One,developer1@example.com,Engineering,Backend Developer
Developer Two,developer2@example.com,Engineering,Frontend Developer
Support One,support1@example.com,IT,Support Engineer
```

Example PowerShell:

```powershell
$users = Import-Csv "./users.csv"

foreach ($user in $users) {
    Update-MgUser `
        -UserId $user.UserPrincipalName `
        -Department $user.Department `
        -JobTitle $user.JobTitle
}
```

This example updates existing users. User creation requires a separate operation and appropriate password or authentication provisioning.

For production bulk operations:

* Validate input records.
* Check for duplicate UPNs.
* Handle errors per user.
* Log successful and failed operations.
* Use least-privilege permissions.
* Test with a small dataset first.

# 🗁 User and Group Security Best Practices

Recommended practices:

* Use groups instead of repeated individual permission assignments.
* Follow least-privilege principles.
* Assign owners to important groups.
* Use dynamic groups when attribute-based membership is appropriate.
* Review guest accounts regularly.
* Disable accounts promptly when access is no longer required.
* Monitor user and group changes through audit logs.
* Avoid unnecessary permanent administrative permissions.
* Use PIM for eligible privileged roles.
* Review group-based license assignments.
* Document group naming conventions.
* Avoid assuming nested groups work in every service.
* Protect administrative accounts with strong authentication.
* Use automated identity lifecycle workflows where appropriate.
* Periodically review group memberships and application assignments.

# 🗁 Troubleshooting Users and Groups

**User cannot sign in**

Check:

1. Whether the account is enabled.
2. Whether the user is entering the correct sign-in identifier.
3. Whether authentication methods are configured.
4. Whether Conditional Access blocks the sign-in.
5. Whether the account has relevant sign-in restrictions.
6. Whether the sign-in logs contain additional failure information.

**User cannot access an application**

Check:

1. Whether the application requires assignment.
2. Whether the user or group is assigned.
3. Whether the correct application permissions exist.
4. Whether Conditional Access blocks access.
5. Whether the application has completed provisioning.
6. Whether the user's group membership is current.

**User does not appear in a dynamic group**

Check:

1. The dynamic membership rule.
2. The user's actual directory attributes.
3. Whether the user meets every rule condition.
4. Whether membership processing has completed.
5. Whether the group has the correct membership type.

**User cannot be added to a group**

Check:

1. Whether the target group exists.
2. Whether the user object exists.
3. Whether the group supports the requested membership operation.
4. Whether the group is synchronized from an external directory.
5. Whether the administrator has sufficient permissions.

# 🗁 Practical Lab: Create an Engineering User and Group

**Objective:** Create a user, create a security group, add the user, and verify membership using Microsoft Graph PowerShell.

**Step 1: Connect to Microsoft Graph**

```powershell
Connect-MgGraph -Scopes `
    "User.ReadWrite.All", `
    "Group.ReadWrite.All"
```

**Step 2: Create a User**

```powershell
$passwordProfile = @{
    Password = "Replace-With-A-Strong-Temporary-Password"
    ForceChangePasswordNextSignIn = $true
}

$user = New-MgUser `
    -DisplayName "Lab Developer" `
    -UserPrincipalName "labdeveloper@example.com" `
    -MailNickname "labdeveloper" `
    -AccountEnabled:$true `
    -PasswordProfile $passwordProfile
```

**Step 3: Create a Security Group**

```powershell
$group = New-MgGroup `
    -DisplayName "Lab-Backend-Developers" `
    -Description "Hands-on-Notes backend development lab" `
    -MailEnabled:$false `
    -MailNickname "lab-backend-developers" `
    -SecurityEnabled:$true
```

**Step 4: Add the User to the Group**

```powershell
New-MgGroupMember `
    -GroupId $group.Id `
    -DirectoryObjectId $user.Id
```

**Step 5: Verify Membership**

```powershell
Get-MgGroupMember `
    -GroupId $group.Id
```

**Step 6: Inspect the User**

```powershell
Get-MgUser `
    -UserId $user.Id |
    Select-Object DisplayName, UserPrincipalName, AccountEnabled
```

**Step 7: Clean Up Lab Resources**

After completing the lab, remove the test group and user if they are no longer needed.

```powershell
Remove-MgGroup -GroupId $group.Id
Remove-MgUser -UserId $user.Id
```

Use a dedicated test tenant and verified test domain for this lab. Do not use production identities or credentials.

# 🗁 Knowledge Check

1. What is a Microsoft Entra user object?
2. What is a User Principal Name?
3. What is the purpose of an object ID?
4. What is the difference between member and guest users?
5. What is a cloud-only user?
6. What is a synchronized user?
7. What is the difference between disabling and deleting a user?
8. How can Microsoft Graph PowerShell create a user?
9. What is a security group?
10. What is a Microsoft 365 group?
11. What is the difference between assigned and dynamic membership?
12. What is a dynamic user group?
13. What is a dynamic device group?
14. How can users be added to a group through Microsoft Graph?
15. What is group ownership?
16. What is nested group membership?
17. What is group-based licensing?
18. How can groups simplify Azure RBAC administration?
19. Why should important groups have owners?
20. What is identity lifecycle management?
21. How can bulk user updates be automated?
22. Why should guest accounts be reviewed periodically?
23. How can an organization troubleshoot dynamic group membership?
24. Why should group membership not be assumed to work identically across all Azure services?
25. How would you design user and group management for a growing software engineering organization?

# 🗁 Official Documentation

* [Microsoft Entra Users](https://learn.microsoft.com/entra/fundamentals/how-to-manage-users)
* [Add or Delete Users](https://learn.microsoft.com/entra/fundamentals/add-users)
* [Microsoft Graph Users API](https://learn.microsoft.com/graph/api/resources/user)
* [Create Users with Microsoft Graph](https://learn.microsoft.com/graph/api/user-post-users)
* [Update Users with Microsoft Graph](https://learn.microsoft.com/graph/api/user-update)
* [Delete Users with Microsoft Graph](https://learn.microsoft.com/graph/api/user-delete)
* [Microsoft Entra Groups](https://learn.microsoft.com/entra/fundamentals/concept-learn-about-groups)
* [Create Groups with Microsoft Graph](https://learn.microsoft.com/graph/api/group-post-groups)
* [Manage Group Membership](https://learn.microsoft.com/graph/api/group-post-members)
* [Dynamic Membership Rules](https://learn.microsoft.com/entra/identity/users/groups-dynamic-membership)
* [Group-Based Licensing](https://learn.microsoft.com/entra/identity/users/licensing-groups-assign)
* [Microsoft Graph PowerShell SDK](https://learn.microsoft.com/powershell/microsoftgraph/overview)
* [Azure RBAC](https://learn.microsoft.com/azure/role-based-access-control/overview)
* [Identity Governance](https://learn.microsoft.com/entra/id-governance/identity-governance-overview)
