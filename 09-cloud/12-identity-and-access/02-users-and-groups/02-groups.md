# IAM Groups

IAM groups are collections of user identities managed together to simplify access administration.

Instead of assigning the same permissions to every user individually, administrators can place users into groups and assign permissions to those groups.

For example, an organization may create groups such as:

* Developers
* Cloud Administrators
* Security Analysts
* Database Administrators
* Network Engineers
* Auditors
* Support Engineers

When a user joins a group, the user receives the permissions associated with that group, subject to the authorization rules of the identity platform.

Groups make access management more consistent, scalable, and maintainable.

# 🗁 What Is an IAM Group?

An IAM group is a logical collection of identities that share common access requirements.

A group typically contains:

* A unique group identifier.
* A group name.
* A description.
* Member identities.
* Assigned roles or permissions.
* Ownership information.
* Membership rules.
* Lifecycle and review settings.

Example:

```text
Group: Developers

Members:
- developer01@example.com
- developer02@example.com
- developer03@example.com

Access:
- Read development resources
- Deploy approved applications
- View application logs
```

The group represents a shared access requirement rather than an individual person's identity.

# 🗁 Why Use Groups?

Groups simplify identity and access management.

**Centralized permission management**

Administrators can manage access for multiple users through one group.

**Consistent access**

Users with similar responsibilities can receive the same baseline permissions.

**Simplified onboarding**

New employees can receive standard access by joining the appropriate groups.

**Simplified offboarding**

Removing a user from a group removes the permissions provided through that membership, subject to other assignments.

**Improved auditing**

Group membership provides a structured way to review who has access to specific resources.

**Scalability**

Groups reduce repetitive permission assignments as an organization grows.

# 🗁 Group Architecture

A centralized identity platform can manage groups and connect them to applications and cloud resources.

```mermaid
flowchart TD
    Admin[Identity Administrator]
    Directory[Identity Directory]
    Group1[Developers Group]
    Group2[Administrators Group]
    Group3[Auditors Group]
    User1[Developer 01]
    User2[Developer 02]
    User3[Cloud Administrator]
    User4[Auditor]
    Roles[Role Assignments]
    Resources[Cloud Resources]
    Audit[Identity Audit Logs]

    Admin --> Directory
    Directory --> Group1
    Directory --> Group2
    Directory --> Group3
    User1 --> Group1
    User2 --> Group1
    User3 --> Group2
    User4 --> Group3
    Group1 --> Roles
    Group2 --> Roles
    Group3 --> Roles
    Roles --> Resources
    Directory --> Audit
    Roles --> Audit
```

This is a conceptual architecture. The actual relationship between groups, roles, and permissions depends on the identity platform.

# 🗁 Group Types

Organizations use different group types for different purposes.

| Group Type | Description | Example |
|---|---|---|
| Security Group | Controls access to resources | Developers |
| Distribution Group | Distributes messages to members | Engineering Announcements |
| Role-Based Group | Represents a job function | Database Administrators |
| Project Group | Provides access to a project | Project Phoenix |
| Department Group | Represents an organizational department | Finance |
| Dynamic Group | Membership is calculated from attributes | Engineering Employees |
| External Group | Contains external collaborators | Vendor Support |
| Privileged Group | Provides elevated permissions | Cloud Administrators |

Not every group type grants resource permissions. For example, a distribution group may exist only for communication.

# 🗁 Security Groups

Security groups are used to organize identities that require access to protected resources.

Examples:

* Application Developers.
* Database Readers.
* Network Operators.
* Security Administrators.
* Cloud Resource Viewers.

A security group can be associated with roles or access policies, depending on the platform.

# 🗁 Role-Based Groups

Role-based groups organize users according to their responsibilities.

Example:

```text
Group: Database-Administrators

Members:
- dbadmin01@example.com
- dbadmin02@example.com

Assigned Role:
- Database Administrator
```

This approach separates organizational responsibilities from individual user identities.

A user can change job responsibilities without requiring every resource permission to be reassigned manually.

# 🗁 Project-Based Groups

Project-based groups provide access to resources associated with a specific project.

Example:

```text
Project: Customer Portal

Groups:
- customer-portal-developers
- customer-portal-testers
- customer-portal-operators
- customer-portal-auditors
```

Project groups help isolate access between development teams and projects.

# 🗁 Dynamic Groups

Dynamic groups automatically include or exclude members based on defined attributes or rules.

Example membership rule:

```text
department = Engineering
AND
employmentStatus = Active
```

Users matching the rule become members automatically.

When a user's attributes change, group membership may also change after the identity platform processes the update.

Dynamic groups reduce manual administration but depend on accurate identity attributes and carefully designed membership rules.

# 🗁 Group Membership

Group membership defines which identities belong to a group.

Membership can be managed in several ways.

**Manual membership**

An administrator explicitly adds or removes users.

**Dynamic membership**

The identity platform evaluates user attributes and automatically calculates membership.

**Synchronized membership**

Membership is synchronized from another directory or identity source.

**Application-managed membership**

An application or identity governance system manages group membership through supported APIs or provisioning workflows.

# 🗁 Group Membership Model

```mermaid
flowchart TD
    Directory[Identity Directory]
    Users[User Identities]
    Rules[Membership Rules]
    Manual[Manual Assignments]
    Sync[Directory Synchronization]
    Group[Target Group]
    Access[Group-Based Access]

    Directory --> Users
    Users --> Rules
    Users --> Manual
    Users --> Sync
    Rules --> Group
    Manual --> Group
    Sync --> Group
    Group --> Access
```

# 🗁 Direct and Indirect Membership

**Direct membership**

A user is explicitly added to a group.

Example:

```text
User: developer01
Group: Developers
Membership: Direct
```

**Indirect membership**

A user receives membership through another group or supported relationship.

Example:

```text
User: developer01
    |
    v
Engineering Group
    |
    v
Application Developers Group
```

Indirect membership can simplify administration but makes effective access more difficult to understand.

Not all cloud identity systems support nested groups in the same way. Verify the behavior of the specific platform and application.

# 🗁 Nested Groups

Nested groups are groups that contain other groups.

Example:

```text
Organization
    |
    +-- Engineering
    |      |
    |      +-- Backend Developers
    |      |
    |      +-- Frontend Developers
    |
    +-- IT Operations
           |
           +-- Cloud Administrators
           |
           +-- Network Engineers
```

Nested groups can represent organizational hierarchies and simplify membership management.

However, they introduce complexity:

* Permissions may be inherited indirectly.
* Membership changes may propagate asynchronously.
* Some applications do not evaluate nested membership.
* Troubleshooting effective access becomes harder.
* Nested structures can create unexpected privilege expansion.

Use nesting only when the identity platform and consuming applications support the intended behavior.

# 🗁 Group-Based Authorization

Group-based authorization assigns permissions or roles to groups rather than individual users.

Example:

```text
Group: Developers
    |
    v
Role: Application Developer
    |
    v
Resources:
- Development Storage
- Development Database
- Application Logs
```

When a user joins the Developers group, the user receives the permissions associated with that assignment.

When the user leaves the group, those group-derived permissions should no longer apply after relevant propagation and session effects are considered.

A user may still retain access through other groups or direct assignments.

# 🗁 Group vs Role

Groups and roles are related but represent different concepts.

| Characteristic | Group | Role |
|---|---|---|
| Purpose | Organize identities | Define permissions |
| Contains | Users or supported groups | Permissions or actions |
| Represents | Membership or organizational relationship | Access capability |
| Example | Developers | Application Reader |
| Assignment | Users join groups | Principals receive roles |
| Main responsibility | Identity organization | Authorization |

Example:

```text
User
  |
  v
Developers Group
  |
  v
Application Developer Role
  |
  v
Development Resources
```

Some identity systems support groups that are assigned roles. Others provide different permission-assignment mechanisms.

# 🗁 Group Naming Conventions

Consistent naming makes group administration easier.

A naming convention should communicate the group's purpose, environment, and access level.

Examples:

```text
grp-engineering-developers
grp-security-analysts
grp-cloud-administrators
grp-production-readers
grp-development-deployers
grp-project-customer-portal
```

For larger environments, a structured naming convention can include:

```text
<organization>-<department>-<environment>-<access>
```

Example:

```text
company-engineering-production-read
```

Avoid ambiguous names such as:

```text
group1
admins
test
users
```

Names should remain understandable to administrators and auditors.

# 🗁 Group Ownership

Every important group should have a defined owner.

A group owner is responsible for ensuring that the group remains appropriate for its intended purpose.

Responsibilities may include:

* Approving membership requests.
* Reviewing existing members.
* Confirming business justification.
* Removing unnecessary members.
* Maintaining group documentation.
* Reviewing associated permissions.
* Reporting suspicious membership changes.

For privileged groups, ownership should be clearly documented and subject to additional oversight.

# 🗁 Group Lifecycle Management

Group lifecycle management covers the creation, modification, review, and retirement of groups.

Typical lifecycle stages:

| Stage | Description |
|---|---|
| Request | Business owner requests a group |
| Approval | Authorized person approves its creation |
| Creation | Administrator creates the group |
| Configuration | Membership and permissions are configured |
| Operation | Users are added and removed |
| Review | Membership and permissions are reviewed |
| Modification | Group purpose or membership changes |
| Retirement | Group is no longer required |
| Deletion | Group is removed according to policy |

# 🗁 Group Lifecycle Workflow

```mermaid
flowchart TD
    Request[Group Creation Request]
    Approval{Approved?}
    Create[Create Group]
    Configure[Configure Membership and Access]
    Active[Active Group]
    Review[Periodic Review]
    Update{Changes Required?}
    Modify[Update Membership or Permissions]
    Retire[Retire Group]
    Delete[Remove Group]
    Reject[Reject Request]

    Request --> Approval
    Approval -->|No| Reject
    Approval -->|Yes| Create
    Create --> Configure
    Configure --> Active
    Active --> Review
    Review --> Update
    Update -->|Yes| Modify
    Modify --> Active
    Update -->|No| Retire
    Retire --> Delete
```

# 🗁 Group Provisioning

Group provisioning creates and configures groups according to organizational requirements.

A provisioning process should include:

1. Define the business purpose.
2. Identify the group owner.
3. Determine required membership.
4. Select manual or dynamic membership.
5. Define naming conventions.
6. Assign required roles or permissions.
7. Configure approval requirements.
8. Configure expiration or review settings.
9. Validate effective access.
10. Record the change.

Group creation should follow a controlled process, especially when the group provides privileged access.

# 🗁 Group Membership Management

Membership management controls who can join or leave a group.

Common operations include:

* Add user.
* Remove user.
* Change membership type.
* Update dynamic membership rules.
* Approve membership requests.
* Review current members.
* Suspend membership.
* Synchronize membership.

Membership changes should be recorded in audit logs.

# 🗁 Group Access Reviews

A group access review verifies whether each member still needs the group's permissions.

Important review questions:

* Does the group still have a valid purpose?
* Is every member authorized?
* Does each member still need the assigned access?
* Are external members still required?
* Is the group privileged?
* Are nested memberships understood?
* Is the group owner still valid?
* Are associated roles still appropriate?
* Should the group be retired?

Privileged groups should receive more frequent and more rigorous reviews than ordinary collaboration groups.

# 🗁 Group Expiration

Temporary groups should have defined expiration conditions.

Examples:

* Project completion.
* Contractor engagement end date.
* Temporary incident-response assignment.
* Short-term migration activity.
* Temporary production support.

Expiration can be enforced through identity governance automation or scheduled reviews.

A group without an owner or review date can become an unmanaged access path.

# 🗁 Group Synchronization

Organizations may synchronize groups between identity directories and applications.

Common synchronization scenarios include:

* On-premises Active Directory to Microsoft Entra ID.
* Workforce identity provider to cloud applications.
* Directory groups to SaaS applications.
* SCIM-based group provisioning.
* Hybrid identity environments.

Synchronization requires consistent identifiers and attribute mappings.

Common synchronization problems include:

* Duplicate groups.
* Incorrect group identifiers.
* Missing memberships.
* Conflicting sources of authority.
* Provisioning delays.
* Unsupported nested group behavior.

# 🗁 SCIM Group Provisioning

System for Cross-domain Identity Management (SCIM) supports identity provisioning between compatible systems.

SCIM can manage:

* User creation and updates.
* Group creation.
* Group membership.
* User deactivation.
* Attribute synchronization.

A simplified SCIM group resource looks like this:

```json
{
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:Group"
  ],
  "displayName": "Developers",
  "members": [
    {
      "value": "user-001",
      "display": "developer01@example.com"
    },
    {
      "value": "user-002",
      "display": "developer02@example.com"
    }
  ]
}
```

The exact SCIM behavior depends on the service provider and supported schema extensions.

# 🗁 Microsoft Entra ID Groups

Microsoft Entra ID supports groups for organizing identities and managing access to applications and resources.

Common group types include:

* Security groups.
* Microsoft 365 groups.
* Assigned-membership groups.
* Dynamic-membership groups.

Security groups can be used for application assignments and supported authorization scenarios.

Microsoft 365 groups also support collaboration capabilities across Microsoft services.

Example: list groups with Azure CLI.

```bash
az ad group list \
  --output table
```

Inspect a group:

```bash
az ad group show \
  --group <group-name>
```

List group members:

```bash
az ad group member list \
  --group <group-name> \
  --output table
```

Create a security group:

```bash
az ad group create \
  --display-name "Developers" \
  --mail-nickname "developers" \
  --description "Application development team"
```

Add a user:

```bash
az ad group member add \
  --group "Developers" \
  --member-id <user-object-id>
```

Remove a user:

```bash
az ad group member remove \
  --group "Developers" \
  --member-id <user-object-id>
```

Azure role assignments can grant permissions to groups at supported scopes.

# 🗁 AWS IAM Groups

AWS IAM groups are collections of IAM users.

Policies attached to an IAM group provide permissions to its IAM users.

Important characteristics:

* IAM groups contain IAM users.
* IAM groups cannot contain other IAM groups.
* IAM groups are not principals that can assume roles.
* IAM groups do not provide permissions directly to AWS workload identities.
* IAM Identity Center provides a separate group-based workforce access model.

For modern workforce access, IAM Identity Center is generally preferable to managing individual long-lived IAM user credentials.

Example: list IAM groups.

```bash
aws iam list-groups
```

Create a group:

```bash
aws iam create-group \
  --group-name Developers
```

Add a user to a group:

```bash
aws iam add-user-to-group \
  --user-name developer01 \
  --group-name Developers
```

List group members:

```bash
aws iam get-group \
  --group-name Developers
```

Attach a managed policy:

```bash
aws iam attach-group-policy \
  --group-name Developers \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
```

The example policy is broad read-only access across supported services. Production environments should generally use narrower permissions designed for the group's actual responsibilities.

Remove a user from a group:

```bash
aws iam remove-user-from-group \
  --user-name developer01 \
  --group-name Developers
```

# 🗁 Google Cloud Groups

Google Cloud commonly uses Google Groups or supported external identity groups to organize users and grant access.

Groups can be referenced in IAM policy bindings where the identity source and integration support them.

Example member:

```text
group:developers@example.com
```

Example IAM policy binding:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="group:developers@example.com" \
  --role="roles/viewer"
```

This grants the Viewer role to the group at the specified project scope.

List project IAM policy:

```bash
gcloud projects get-iam-policy <project-id>
```

Group membership is generally administered through the relevant group management system rather than through the project IAM policy itself.

# 🗁 Cloud Group Management Comparison

| Feature | AWS IAM Groups | Microsoft Entra ID Groups | Google Cloud Groups |
|---|---|---|---|
| Primary purpose | Organize IAM users and attach policies | Organize identities and manage access | Organize principals for IAM bindings |
| Contains users | Yes | Yes | Yes |
| Contains nested groups | No | Supported in applicable scenarios | Depends on group source and integration |
| Role-based access | Policies attached to groups | Groups can receive Azure role assignments | Groups can receive IAM roles |
| Dynamic membership | Not native to IAM groups | Supported for eligible group types and licensing | Depends on identity provider and group source |
| Workforce identity integration | IAM Identity Center | Microsoft Entra ID | Cloud Identity, Google Workspace, or federation |

# 🗁 Group Security Best Practices

* Use groups for consistent access management.
* Assign permissions according to business responsibilities.
* Define an owner for every important group.
* Use clear naming conventions.
* Avoid unnecessary nested groups.
* Restrict membership changes for privileged groups.
* Review group membership regularly.
* Use dynamic membership only with reliable attributes.
* Set expiration for temporary access groups.
* Remove inactive and unnecessary groups.
* Monitor privileged group membership changes.
* Audit group-to-role assignments.
* Avoid broad administrator groups.
* Document group purpose and ownership.
* Test access changes before applying them broadly.

# 🗁 Common Group Management Mistakes

**Overly broad groups**

A group grants more permissions than its members require.

**Unmanaged membership**

Users remain members after changing jobs or leaving the organization.

**Unclear group ownership**

No person is responsible for reviewing group membership.

**Excessive nesting**

Complex group relationships make effective access difficult to understand.

**Duplicate groups**

Multiple groups serve the same purpose with inconsistent membership.

**Incorrect dynamic rules**

An inaccurate attribute condition adds unauthorized users.

**Uncontrolled privileged membership**

Users can add themselves or others to administrative groups.

**Incomplete synchronization**

Group membership differs between the source directory and connected applications.

# 🗁 Practical Lab: Design an Organizational Group Structure

**Objective**

Design groups for a cloud engineering organization.

Create the following structure:

```text
Organization
|
+-- Engineering
|   |
|   +-- Backend Developers
|   +-- Frontend Developers
|   +-- DevOps Engineers
|
+-- IT Operations
|   |
|   +-- Cloud Administrators
|   +-- Network Engineers
|   +-- Database Administrators
|
+-- Security
|   |
|   +-- Security Analysts
|   +-- Security Administrators
|
+-- Compliance
    |
    +-- Auditors
```

Tasks:

1. Define the purpose of each group.
2. Identify the owner.
3. Define membership requirements.
4. Determine whether membership should be manual or dynamic.
5. Identify privileged groups.
6. Assign appropriate roles.
7. Define access review intervals.
8. Document group expiration requirements.

Expected result:

A documented group structure that supports organizational access governance.

# 🗁 Practical Lab: Create and Manage AWS IAM Groups

**Objective**

Understand IAM group management in AWS.

Create a group:

```bash
aws iam create-group \
  --group-name Developers
```

Create an IAM user:

```bash
aws iam create-user \
  --user-name developer01
```

Add the user:

```bash
aws iam add-user-to-group \
  --user-name developer01 \
  --group-name Developers
```

Inspect membership:

```bash
aws iam get-group \
  --group-name Developers
```

Attach a policy suitable for the lab:

```bash
aws iam attach-group-policy \
  --group-name Developers \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
```

Tasks:

1. Create a Developers group.
2. Add a test user.
3. Attach a suitable test policy.
4. Inspect group membership.
5. Verify the resulting permissions.
6. Remove the test user.
7. Detach the policy.
8. Delete the test group after removing its policies.

Expected result:

A working demonstration of group-based permissions for AWS IAM users.

# 🗁 Practical Lab: Review Group Membership

**Objective**

Identify unnecessary or risky group memberships.

Use a sample inventory:

| User | Group | Access Level | Required? |
|---|---|---|---|
| developer01 | Developers | Development access | Yes |
| developer01 | Cloud Administrators | Administrative | No |
| analyst01 | Security Analysts | Security read access | Yes |
| contractor01 | Production Operators | Production access | Review |
| auditor01 | Auditors | Audit read access | Yes |

Tasks:

1. Identify excessive privileges.
2. Identify memberships requiring review.
3. Confirm the owner of each group.
4. Recommend membership changes.
5. Record approval requirements.
6. Define an audit trail for changes.

Expected result:

A group membership review that identifies unnecessary access and documents remediation.

# 🗁 Group Management Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| User cannot access a resource | Missing group membership | Verify direct and supported indirect membership |
| Group permissions are not effective | Incorrect role or policy assignment | Inspect the group-to-role relationship |
| User retains access after removal | Another group or direct assignment grants access | Review all applicable permission sources |
| Dynamic group has incorrect members | Incorrect attributes or membership rule | Validate rule conditions and source attributes |
| Nested membership does not work | Application does not support nested groups | Verify supported membership evaluation |
| Group synchronization fails | Directory connector or attribute mapping issue | Inspect synchronization logs |
| User cannot be added to a group | Unsupported identity type or insufficient admin permissions | Verify group restrictions and administrator privileges |
| Unexpected administrator access | User belongs to a privileged group | Review privileged group membership and inherited access |
| Duplicate groups appear | Multiple provisioning sources or inconsistent naming | Reconcile group ownership and source of authority |
| Removed member still has an active session | Existing session or cached authorization state | Apply session revocation and reauthentication controls where supported |

# 🗁 Knowledge Check

1. What is an IAM group?
2. Why are groups useful in cloud IAM?
3. What is a security group?
4. How does a dynamic group work?
5. What is the difference between direct and indirect membership?
6. What are nested groups?
7. How do groups differ from roles?
8. What is group-based authorization?
9. Why should every important group have an owner?
10. What is group lifecycle management?
11. Why are access reviews important?
12. What is SCIM group provisioning?
13. Can AWS IAM groups contain other IAM groups?
14. What is the difference between AWS IAM groups and IAM Identity Center groups?
15. How can Microsoft Entra ID groups be used for Azure access?
16. How can Google Cloud groups receive IAM permissions?
17. What risks can result from excessive group nesting?
18. Why should privileged group membership be monitored?
19. What happens when a user is removed from one group but retains another permission assignment?
20. Why should temporary groups have expiration or review dates?

# 🗁 Summary

IAM groups organize users according to shared responsibilities and access requirements.

They simplify permission management, onboarding, offboarding, access reviews, and identity governance.

Effective group management requires clear ownership, controlled membership, appropriate role assignments, accurate attributes, and regular reviews.

Groups should be designed to reduce administrative complexity without creating excessive or hidden access paths.

This completes the Users and Groups subsection. The next section introduces IAM roles and explains how role-based access works across cloud platforms.
