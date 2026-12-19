# IAM Roles

IAM roles are identities or authorization constructs that define a set of permissions and can be assigned to users, groups, applications, services, or workloads.

Roles help organizations control what an identity can do without managing permissions independently for every resource or user.

They are central to cloud access management because they support:

* Centralized permission management.
* Role-based access control (RBAC).
* Temporary access.
* Workload identity.
* Cross-account and cross-organization access.
* Privileged access management.
* Separation of duties.
* Least-privilege authorization.

Although AWS, Microsoft Azure, and Google Cloud all use the term *role*, their implementations differ.

# 🗁 What Is an IAM Role?

An IAM role represents a defined set of permissions that can be granted to an identity or assumed by an authorized principal.

A role commonly includes:

* Role name.
* Role identifier.
* Description.
* Permission definitions.
* Assignment scope.
* Trust or assignment configuration.
* Conditions and restrictions.
* Administrative ownership.

Example:

```text
Role: Application Developer

Permissions:
- Read development resources
- Deploy approved applications
- View application logs

Scope:
- Development environment
```

The role defines the allowed operations. The identity receiving the role determines who can exercise those permissions.

# 🗁 Why Use Roles?

Roles make authorization easier to manage as an organization grows.

**Consistent permissions**

Users with the same responsibilities can receive the same role.

**Separation of identity and permission**

A user's identity remains separate from the permissions associated with a role.

**Temporary access**

Some platforms support temporary role sessions or time-limited role assignments.

**Reduced credential exposure**

Workloads can receive temporary credentials through role-based identity mechanisms instead of storing long-lived access keys.

**Centralized administration**

Administrators can update a role's permissions without changing every user individually.

**Auditable access**

Role assignments and role usage can be recorded and reviewed.

# 🗁 Role-Based Access Architecture

A typical role-based access architecture connects identities to roles and roles to resources.

```mermaid
flowchart TD
    User[User Identity]
    Group[Identity Group]
    Workload[Application or Workload]
    Role[Assigned IAM Role]
    Policy[Permissions and Conditions]
    Resource[Cloud Resources]
    Audit[Audit Logs]

    User --> Group
    Group --> Role
    User --> Role
    Workload --> Role
    Role --> Policy
    Policy --> Resource
    Role --> Audit
    User --> Audit
```

This is a conceptual model. The actual assignment and credential mechanisms vary by cloud provider.

# 🗁 Role Components

A role-based authorization model may include the following components.

| Component | Purpose |
|---|---|
| Principal | Identity receiving or assuming access |
| Role | Defines an authorization capability |
| Permission | Describes an allowed operation |
| Resource | Object or service being accessed |
| Scope | Defines where the role applies |
| Condition | Restricts when or how access is allowed |
| Trust Policy | Defines who may assume a role in systems that use trust policies |
| Session | Represents temporary access in systems that issue role sessions |
| Audit Event | Records role assignment, assumption, or use |

Not every provider exposes all these components using the same terminology.

# 🗁 Role vs User

A user represents an identity, while a role represents an authorization construct or assumable identity, depending on the provider.

| Characteristic | User | Role |
|---|---|---|
| Primary purpose | Represent an identity | Define or provide access |
| Identity ownership | Usually associated with a person or account | Usually managed as an access configuration |
| Permissions | May receive direct or inherited permissions | Contains or provides permissions |
| Authentication | Authenticates as an identity | May be assumed or assigned |
| Temporary access | Depends on platform | Commonly supported |
| Example | developer01 | Application Developer |

A role does not necessarily represent a human user.

Applications, cloud services, automation systems, and federated identities can also receive role-based access.

# 🗁 Role vs Group

Groups organize identities, while roles define permissions.

| Characteristic | Group | Role |
|---|---|---|
| Main purpose | Organize identities | Define access |
| Contains | Users or supported groups | Permissions or actions |
| Represents | Membership | Authorization capability |
| Example | Developers | Application Developer |
| Assignment | Users join groups | Roles are assigned to principals |

Example:

```text
User: developer01
    |
    v
Group: Developers
    |
    v
Role: Application Developer
    |
    v
Development Resources
```

This separation helps administrators manage identities and permissions independently.

# 🗁 Common Types of IAM Roles

Organizations commonly design roles around responsibilities and technical access requirements.

**Read-only role**

Allows users to inspect resources without modifying them.

Example:

```text
Cloud Viewer
- View virtual machines
- View network configuration
- View storage metadata
```

**Developer role**

Provides access to development resources.

Example:

```text
Application Developer
- Read source-related cloud resources
- Deploy development applications
- View application logs
```

**Administrator role**

Provides broad administrative permissions within a defined scope.

Example:

```text
Project Administrator
- Manage project resources
- Configure services
- Manage selected access assignments
```

**Database administrator role**

Provides database management capabilities.

Example:

```text
Database Administrator
- Manage database instances
- Configure backups
- Manage database settings
```

**Network administrator role**

Provides network configuration capabilities.

Example:

```text
Network Administrator
- Manage virtual networks
- Configure routes
- Manage firewall rules
```

**Auditor role**

Provides access to review configurations and audit information.

Example:

```text
Security Auditor
- Read security configurations
- View audit logs
- Inspect access assignments
```

**Workload role**

Provides permissions to applications and cloud services.

Example:

```text
Application Runtime
- Read required secrets
- Access a specific storage bucket
- Publish messages to a specific queue
```

# 🗁 Role Assignment

Role assignment connects a principal to a role.

A role assignment may specify:

* Principal.
* Role.
* Resource scope.
* Assignment conditions.
* Assignment duration.
* Administrative approval.
* Assignment source.

Example:

```text
Principal: developers@example.com
Role: Application Developer
Scope: Development Project
Condition: Approved development access
```

Role assignments should be explicit and documented.

# 🗁 Role Assignment Architecture

```mermaid
flowchart TD
    Principal[User, Group, or Workload]
    Assignment[Role Assignment]
    Role[Role Definition]
    Scope[Resource Scope]
    Condition[Assignment Conditions]
    Access[Effective Permissions]

    Principal --> Assignment
    Role --> Assignment
    Scope --> Assignment
    Condition --> Assignment
    Assignment --> Access
```

# 🗁 Role Scope

Scope determines where a role's permissions apply.

Depending on the platform, scopes may include:

* Organization.
* Management group.
* Subscription.
* Project.
* Account.
* Resource group.
* Individual resource.

Example:

```text
Organization
    |
    +-- Production Project
    |       |
    |       +-- Database
    |       +-- Storage
    |
    +-- Development Project
            |
            +-- Application
            +-- Test Database
```

A role assigned at a parent scope may affect child resources when the platform supports inherited assignments.

Always understand the scope and inheritance behavior before assigning a role.

# 🗁 Role Inheritance

Role inheritance allows permissions assigned at a higher scope to apply to lower-level resources.

Example:

```mermaid
flowchart TD
    Org[Organization Scope]
    Project[Project Scope]
    Database[Database Resource]
    Storage[Storage Resource]
    VM[Virtual Machine]

    Org --> Project
    Project --> Database
    Project --> Storage
    Project --> VM
    Org -. Inherited Access .-> Database
    Org -. Inherited Access .-> Storage
    Org -. Inherited Access .-> VM
```

Inheritance can simplify management, but overly broad assignments can expose many resources.

The exact inheritance model differs among providers.

# 🗁 Temporary Role Access

Temporary access grants a role for a limited period.

It is useful for:

* Production troubleshooting.
* Incident response.
* Database maintenance.
* Security investigations.
* Infrastructure migrations.
* Emergency administration.

A temporary access workflow may look like this:

```mermaid
flowchart TD
    Request[Access Request]
    Approval{Approved?}
    Assign[Grant Temporary Role]
    Work[Perform Authorized Task]
    Expire[Assignment Expires]
    Review[Review Activity]
    Reject[Reject Request]

    Request --> Approval
    Approval -->|No| Reject
    Approval -->|Yes| Assign
    Assign --> Work
    Work --> Expire
    Expire --> Review
```

Temporary access should include:

* A defined purpose.
* An authorized approver.
* A limited duration.
* A restricted permission set.
* Audit logging.
* Automatic expiration where supported.

# 🗁 Privileged Roles

Privileged roles provide access to sensitive operations.

Examples:

* Global Administrator.
* Organization Administrator.
* Cloud Account Administrator.
* Security Administrator.
* IAM Administrator.
* Production Database Administrator.

Privileged roles can create, modify, or delete critical resources and security configurations.

They should be protected through:

* Strong authentication.
* Phishing-resistant MFA where supported.
* Just-in-time access.
* Approval workflows.
* Session restrictions.
* Activity monitoring.
* Regular access reviews.
* Emergency access procedures.

Avoid assigning privileged roles permanently when temporary elevation can satisfy the requirement.

# 🗁 Workload Roles

Workload roles provide permissions to applications and automated systems.

Examples:

* Virtual machine accessing object storage.
* Serverless function reading a secret.
* Container workload accessing a cloud API.
* CI/CD pipeline deploying infrastructure.
* Monitoring service collecting metrics.

A workload should receive only the permissions necessary for its function.

Example:

```mermaid
flowchart TD
    Application[Application Workload]
    Identity[Workload Identity]
    Role[Application Runtime Role]
    Policy[Restricted Permissions]
    Storage[Required Storage Bucket]
    Secret[Required Secret]

    Application --> Identity
    Identity --> Role
    Role --> Policy
    Policy --> Storage
    Policy --> Secret
```

Prefer platform-managed identity mechanisms and temporary credentials over static credentials stored in source code or configuration files.

# 🗁 AWS IAM Roles

AWS IAM roles are assumable identities with permissions.

A role has two important policy concepts:

* Trust policy: determines which principals can assume the role.
* Permissions policies: determine what the role can do after assuming it.

A simplified trust relationship:

```mermaid
flowchart TD
    Principal[Trusted Principal]
    Trust[Role Trust Policy]
    Role[AWS IAM Role]
    Permission[Permissions Policies]
    Resource[AWS Resources]

    Principal --> Trust
    Trust --> Role
    Role --> Permission
    Permission --> Resource
```

Example: create a role trust policy for an AWS account principal.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:root"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

The account principal shown is a trusted account principal, not an instruction to trust every identity without restriction. The caller must also have permission to assume the role, and additional trust conditions may be appropriate.

Create a role:

```bash
aws iam create-role \
  --role-name ApplicationRuntimeRole \
  --assume-role-policy-document file://trust-policy.json
```

Attach a managed policy:

```bash
aws iam attach-role-policy \
  --role-name ApplicationRuntimeRole \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
```

Inspect the role:

```bash
aws iam get-role \
  --role-name ApplicationRuntimeRole
```

List attached policies:

```bash
aws iam list-attached-role-policies \
  --role-name ApplicationRuntimeRole
```

Assume a role:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/ApplicationRuntimeRole \
  --role-session-name application-session
```

AWS STS returns temporary security credentials for the session.

In production, use narrowly scoped policies and trust conditions. Prefer workload identity integrations or managed role delivery over manually distributing temporary credentials.

# 🗁 Microsoft Azure RBAC Roles

Azure role-based access control defines permissions through role definitions and role assignments.

A role definition contains permissions such as:

* Actions.
* Not actions.
* Data actions.
* Not data actions.

A role assignment connects a security principal to a role at a specific scope.

Azure scopes commonly include:

* Management group.
* Subscription.
* Resource group.
* Individual resource.

Common built-in roles include:

| Role | Purpose |
|---|---|
| Owner | Manage resources and access assignments |
| Contributor | Manage resources without granting role assignments |
| Reader | View resources |
| User Access Administrator | Manage access assignments |
| Storage Blob Data Reader | Read supported blob data |

Example: list role definitions.

```bash
az role definition list \
  --output table
```

List role assignments:

```bash
az role assignment list \
  --all \
  --output table
```

Assign a role:

```bash
az role assignment create \
  --assignee <principal-id> \
  --role Reader \
  --scope /subscriptions/<subscription-id>/resourceGroups/<resource-group>
```

Inspect assignments at a resource group:

```bash
az role assignment list \
  --resource-group <resource-group> \
  --output table
```

Azure RBAC role assignments can apply to users, groups, service principals, and managed identities.

# 🗁 Google Cloud IAM Roles

Google Cloud IAM roles are collections of permissions.

Common role categories include:

* Basic roles.
* Predefined roles.
* Custom roles.

Basic roles include Owner, Editor, and Viewer. They are broad and should generally be avoided when narrower roles are available.

Predefined roles are maintained by Google Cloud and provide service-specific permissions.

Custom roles allow organizations to define permission sets for specific requirements, subject to product and scope limitations.

Example: list project roles and permissions through an IAM policy inspection.

```bash
gcloud projects get-iam-policy <project-id>
```

Grant a predefined role to a user:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="user:developer01@example.com" \
  --role="roles/viewer"
```

Grant a role to a group:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="group:developers@example.com" \
  --role="roles/viewer"
```

List available predefined roles:

```bash
gcloud iam roles list
```

Google Cloud IAM bindings connect principals to roles in resource policies. Permissions can be inherited through the resource hierarchy, subject to applicable policies and controls.

# 🗁 Cloud Role Model Comparison

| Feature | AWS IAM | Microsoft Azure | Google Cloud |
|---|---|---|---|
| Role concept | Assumable identity with permissions | Permission definition assigned to a principal | Collection of permissions bound to a principal |
| Main permission mechanism | IAM policies | Azure RBAC role definitions | IAM roles and allow policy bindings |
| Trust configuration | Trust policy | Identity and assignment controls | Principal identity and federation configuration |
| Temporary access | STS role sessions | PIM and supported temporary assignments | Short-lived credentials and supported elevation workflows |
| Workload access | IAM roles and workload identity integrations | Managed identities and service principals | Service accounts and Workload Identity Federation |
| Scope | Account and supported resource policies | Management group, subscription, resource group, resource | Organization, folder, project, resource |

The same role name does not imply identical behavior across providers.

# 🗁 Role Design Principles

Effective role design requires a balance between security and operational usability.

**Define roles by responsibility**

Roles should reflect actual job functions or workload requirements.

**Use least privilege**

Grant only the permissions necessary for the intended task.

**Separate duties**

Avoid combining incompatible responsibilities into one role.

**Use clear names**

Role names should communicate their purpose.

**Define scope carefully**

Avoid assigning roles at broader scopes than necessary.

**Limit privileged access**

Use temporary elevation where possible.

**Review regularly**

Remove obsolete assignments and permissions.

**Monitor usage**

Identify unused, excessive, or suspicious role activity.

# 🗁 Common Role Design Mistakes

**Overly broad permissions**

Roles grant access to unrelated services or resources.

**Incorrect scope**

A role is assigned at an organization or subscription level when resource-level access would be sufficient.

**Permanent privilege**

Users retain administrative access long after completing their tasks.

**Role duplication**

Multiple roles provide nearly identical permissions without a clear reason.

**Confusing groups with roles**

Administrators treat identity collections as permission definitions.

**Unrestricted trust relationships**

An AWS role or federated identity trusts principals that do not need access.

**Static workload credentials**

Applications use permanent credentials instead of managed identity or temporary credentials.

**Unreviewed custom roles**

Custom roles accumulate unnecessary permissions over time.

# 🗁 Practical Lab: Design a Cloud Role Model

**Objective**

Design roles for a small cloud engineering organization.

Create the following role definitions:

| Role | Responsibilities | Access Scope |
|---|---|---|
| Cloud Viewer | Inspect infrastructure | Development project |
| Application Developer | Deploy applications | Development resources |
| Database Operator | Manage approved databases | Selected database resources |
| Network Administrator | Manage network configuration | Network resource group |
| Security Auditor | Review security and logs | Organization or project read scope |
| Cloud Administrator | Manage cloud infrastructure | Restricted administrative scope |

Tasks:

1. Identify the principal types that need each role.
2. Define required permissions.
3. Remove unnecessary permissions.
4. Determine appropriate resource scopes.
5. Identify privileged roles.
6. Define temporary elevation requirements.
7. Document ownership and review frequency.
8. Create a role assignment matrix.

Expected result:

A role model that separates organizational responsibilities and limits unnecessary permissions.

# 🗁 Practical Lab: Create an AWS IAM Role

**Objective**

Create a role with a trust policy and a permissions policy.

Create `trust-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:root"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Create the role:

```bash
aws iam create-role \
  --role-name LabReadOnlyRole \
  --assume-role-policy-document file://trust-policy.json
```

Attach a lab permissions policy:

```bash
aws iam attach-role-policy \
  --role-name LabReadOnlyRole \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
```

Inspect the role:

```bash
aws iam get-role \
  --role-name LabReadOnlyRole
```

Tasks:

1. Create the role.
2. Inspect its trust policy.
3. Inspect its permissions policies.
4. Verify that the trusted principal can assume it when properly authorized.
5. Test the resulting permissions.
6. Replace broad permissions with a narrower policy.
7. Remove the lab resources when finished.

Expected result:

An AWS IAM role with a clearly defined trust relationship and permission set.

# 🗁 Practical Lab: Assign an Azure RBAC Role

**Objective**

Assign a built-in role at a limited scope.

Inspect existing assignments:

```bash
az role assignment list \
  --all \
  --output table
```

Assign Reader at a resource-group scope:

```bash
az role assignment create \
  --assignee <principal-id> \
  --role Reader \
  --scope /subscriptions/<subscription-id>/resourceGroups/<resource-group>
```

Verify the assignment:

```bash
az role assignment list \
  --resource-group <resource-group> \
  --output table
```

Tasks:

1. Select a test principal.
2. Assign Reader to a test resource group.
3. Verify the assignment.
4. Compare its scope with a subscription-level assignment.
5. Remove the test assignment.

Expected result:

A working demonstration of scoped Azure RBAC.

# 🗁 Role Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| User cannot perform an operation | Missing role assignment | Inspect applicable role assignments |
| Role assignment does not work | Incorrect scope | Verify the resource hierarchy and assignment scope |
| AWS role assumption fails | Trust policy or caller permissions are incorrect | Inspect trust policy and `sts:AssumeRole` authorization |
| AWS workload cannot access a resource | Role permissions are insufficient | Review role policies and resource policies |
| Azure role does not provide expected access | Missing permissions or conflicting controls | Inspect role definition, scope, deny assignments, and conditions |
| Google Cloud permission is denied | Missing IAM binding or required permission | Inspect the effective IAM policy and service-specific requirements |
| User retains administrative access | Another assignment or group grants privileges | Review all applicable authorization paths |
| Temporary role access remains active | Session or assignment has not expired or been revoked | Review session and assignment expiration behavior |
| Workload uses old credentials | Cached or long-lived credentials | Refresh identity integration and eliminate static credentials |
| Custom role is too restrictive | Required permission is missing | Compare required operations with the role definition |

# 🗁 Knowledge Check

1. What is an IAM role?
2. How does a role differ from a user?
3. How does a role differ from a group?
4. What is a role assignment?
5. Why is role scope important?
6. What is role inheritance?
7. What is temporary role access?
8. Why are privileged roles sensitive?
9. What is a workload role?
10. What is the purpose of an AWS IAM trust policy?
11. How do AWS IAM roles receive permissions?
12. What is an Azure RBAC role definition?
13. What is an Azure role assignment?
14. What are the basic categories of Google Cloud IAM roles?
15. Why should broad basic roles be avoided when narrower roles are available?
16. What is the difference between a principal and a role?
17. Why should role permissions follow least privilege?
18. How can temporary access reduce administrative risk?
19. Why should role assignments be reviewed regularly?
20. Why do role implementations differ across cloud providers?

# 🗁 Summary

IAM roles define or provide permissions that principals use to access cloud resources.

They support consistent authorization, separation of duties, temporary access, workload identity, and least-privilege security.

AWS IAM roles are assumable identities controlled by trust and permissions policies. Azure RBAC uses role definitions assigned to principals at resource scopes. Google Cloud IAM uses roles containing permissions that are granted through policy bindings.

Understanding these differences is essential when designing secure multi-cloud environments.

The next topic introduces IAM policies, which describe the permissions and conditions used to control access.
