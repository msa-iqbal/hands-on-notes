# Role-Based Access Control (RBAC)

Role-Based Access Control (RBAC) is an authorization model that assigns permissions to roles and then assigns those roles to users, groups, or workload identities.

Instead of granting individual permissions directly to every identity, administrators define reusable roles based on responsibilities.

For example, an organization might define:

* Administrator
* Developer
* Database Operator
* Security Auditor
* Read-Only User

Each role contains a specific set of permissions.

When a user receives a role, the user obtains the permissions associated with that role within its assigned scope.

RBAC simplifies access administration, improves consistency, and supports least-privilege security.

# 🗁 What Is Role-Based Access Control?

RBAC is an access control model based on organizational roles.

A role represents a collection of permissions required to perform a particular responsibility.

Example:

```text
Role: Database Reader

Permissions:
- View database configuration.
- Read database records.
- View database performance metrics.

Not allowed:
- Delete databases.
- Modify database configuration.
- Manage database users.
```

An administrator assigns this role to an appropriate identity.

The identity receives the role's permissions without requiring each permission to be assigned separately.

# 🗁 Core RBAC Components

RBAC has several fundamental components.

| Component | Description |
|---|---|
| User | Human identity requiring access |
| Group | Collection of identities |
| Role | Named collection of permissions |
| Permission | Allowed operation on a resource |
| Resource | Object or service being accessed |
| Assignment | Relationship between an identity and a role |
| Scope | Resource boundary where permissions apply |
| Session | Active authenticated interaction |

A role assignment connects an identity to a role at a particular scope.

# 🗁 RBAC Architecture

```mermaid
flowchart TD
    User[User or Workload Identity]
    Group[Identity Group]
    Assignment[Role Assignment]
    Role[RBAC Role]
    Permissions[Permissions]
    Resource[Cloud Resource]

    User --> Group
    User --> Assignment
    Group --> Assignment
    Assignment --> Role
    Role --> Permissions
    Permissions --> Resource
```

The authorization system evaluates the role assignment and determines whether the requested operation is permitted.

# 🗁 How RBAC Works

A typical RBAC authorization process follows these steps:

1. An identity authenticates.
2. The identity requests an operation on a resource.
3. The authorization system identifies applicable role assignments.
4. It evaluates the permissions associated with those roles.
5. It considers scope, conditions, and applicable restrictions.
6. The operation is allowed or denied.
7. The access decision can be recorded in audit logs.

Example:

```text
Identity: developer@example.com

Role: Developer

Scope: Development Project

Requested Operation:
Create application deployment

Result:
Allowed
```

If the same identity attempts to delete a production database without an applicable permission, the request should be denied.

# 🗁 RBAC vs Direct Permission Assignment

Direct permission assignment grants access to individual identities.

RBAC groups permissions into reusable roles.

| Characteristic | Direct Permissions | RBAC |
|---|---|---|
| Assignment | Individual permissions | Roles |
| Administration | More manual | More centralized |
| Reusability | Limited | High |
| Consistency | Harder to maintain | Easier to standardize |
| Scalability | Can become complex | Better for large organizations |
| Auditing | Requires reviewing many permissions | Role assignments provide clearer structure |

RBAC does not eliminate the need to review individual permissions. Role definitions must still be carefully designed.

# 🗁 Role Design

Roles should represent meaningful responsibilities rather than arbitrary permission collections.

Examples:

| Role | Typical Responsibilities |
|---|---|
| Viewer | Inspect resources and configurations |
| Developer | Deploy and manage application resources |
| Database Reader | Read database information |
| Database Operator | Perform approved operational tasks |
| Security Auditor | Inspect security configuration and logs |
| Network Administrator | Manage network resources |
| Billing Analyst | View cost and billing information |
| Cloud Administrator | Manage broad cloud infrastructure |

Avoid creating one role for every individual employee.

Prefer reusable roles that map to common responsibilities.

# 🗁 Role Hierarchy

Some RBAC systems support role hierarchies.

A higher-level role inherits permissions from lower-level roles.

Example:

```mermaid
flowchart TD
    Viewer[Viewer]
    Operator[Operator]
    Administrator[Administrator]

    Viewer --> Operator
    Operator --> Administrator
```

In this conceptual hierarchy:

* Operator inherits Viewer permissions.
* Administrator inherits Operator permissions.
* Administrator receives additional management permissions.

Not every cloud provider implements role inheritance in this exact manner. Some systems use role composition, scope inheritance, or separate permission assignments instead.

# 🗁 Role Assignment

A role assignment connects an identity to a role.

It commonly contains:

* Principal.
* Role definition.
* Resource scope.
* Assignment identifier.
* Optional conditions.
* Assignment metadata.

Example:

```text
Principal:
engineering-team

Role:
Developer

Scope:
development-project

Purpose:
Deploy and manage application services.
```

Role assignments should be documented and reviewed regularly.

# 🗁 RBAC Scope

Scope determines where a role assignment applies.

A role may be assigned at:

* Organization level.
* Account level.
* Project or subscription level.
* Resource group level.
* Individual resource level.

A broader scope generally exposes more resources to the assigned identity.

Example:

```text
Organization
    |
    +-- Production Project
    |       |
    |       +-- Application Resource Group
    |       |
    |       +-- Database Resource Group
    |
    +-- Development Project
            |
            +-- Application Resource Group
```

An identity assigned a role at the development project scope may receive access to applicable resources within that project.

The exact inheritance behavior depends on the cloud platform.

# 🗁 AWS RBAC

AWS IAM supports role-based access patterns through IAM roles, policies, groups, and identity assignments.

AWS IAM roles contain permissions through attached policies.

Users and federated identities can assume roles when the role's trust policy permits it.

For example:

```text
Role: DeveloperRole

Permissions:
- Deploy approved application resources.
- Read application logs.
- Inspect infrastructure configuration.

Trust:
- Authorized developer identity provider.
```

AWS IAM policies define the permissions associated with roles.

# 🗁 AWS IAM Role Policy Example

Create a policy named `DeveloperReadPolicy`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeSecurityGroups",
        "logs:DescribeLogGroups",
        "logs:FilterLogEvents"
      ],
      "Resource": "*"
    }
  ]
}
```

This example grants selected read and inspection operations. Some AWS API actions do not support resource-level permissions and therefore require `"Resource": "*"`.

Create the policy:

```bash
aws iam create-policy \
  --policy-name DeveloperReadPolicy \
  --policy-document file://developer-read-policy.json
```

Create a role using an appropriate trust policy:

```bash
aws iam create-role \
  --role-name DeveloperRole \
  --assume-role-policy-document file://developer-trust-policy.json
```

Attach the policy:

```bash
aws iam attach-role-policy \
  --role-name DeveloperRole \
  --policy-arn <policy-arn>
```

Inspect the role:

```bash
aws iam get-role \
  --role-name DeveloperRole
```

List attached policies:

```bash
aws iam list-attached-role-policies \
  --role-name DeveloperRole
```

# 🗁 AWS IAM Groups and Roles

IAM groups organize IAM users and allow administrators to attach common policies.

IAM roles provide assumable identities with permissions.

These concepts serve different purposes:

| AWS Component | Purpose |
|---|---|
| IAM User | Identity for an individual or integration |
| IAM Group | Organizes IAM users |
| IAM Role | Assumable identity |
| IAM Policy | Defines allowed or denied actions |
| Trust Policy | Defines who or what can assume a role |

For modern cloud workloads, prefer temporary role credentials and federated identities instead of long-lived IAM user credentials.

# 🗁 Azure Role-Based Access Control

Azure RBAC is Microsoft's authorization system for managing access to Azure resources.

An Azure role definition contains permissions.

A role assignment associates a security principal with a role at a particular scope.

Azure RBAC uses three major components:

* Security principal.
* Role definition.
* Scope.

Security principals can include:

* Users.
* Groups.
* Service principals.
* Managed identities.

# 🗁 Azure RBAC Architecture

```mermaid
flowchart TD
    Principal[User, Group, or Managed Identity]
    Role[Azure Role Definition]
    Assignment[Role Assignment]
    Scope[Management Group, Subscription, Resource Group, or Resource]
    Resource[Azure Resource]

    Principal --> Assignment
    Role --> Assignment
    Assignment --> Scope
    Scope --> Resource
```

# 🗁 Azure Built-In Roles

Common Azure built-in roles include:

| Role | Purpose |
|---|---|
| Owner | Manage resources and access |
| Contributor | Manage resources without granting access to others |
| Reader | View resources |
| User Access Administrator | Manage user access assignments |
| Virtual Machine Contributor | Manage virtual machines |
| Storage Blob Data Reader | Read blob data |
| Storage Blob Data Contributor | Read, write, and delete blob data |

Azure includes separate management-plane and data-plane permissions.

For example, the Reader role generally allows inspection of resource configuration but does not automatically grant access to the underlying contents of every data service.

# 🗁 Create an Azure RBAC Role Assignment

Get the current subscription:

```bash
az account show --query id --output tsv
```

Get a resource group scope:

```bash
az group show \
  --name rg-development \
  --query id \
  --output tsv
```

Assign the Reader role:

```bash
az role assignment create \
  --assignee <user-or-principal-id> \
  --role "Reader" \
  --scope <resource-group-id>
```

Inspect role assignments:

```bash
az role assignment list \
  --assignee <user-or-principal-id> \
  --all \
  --output table
```

Remove an assignment:

```bash
az role assignment delete \
  --assignee <user-or-principal-id> \
  --role "Reader" \
  --scope <resource-group-id>
```

# 🗁 Azure Custom Roles

Azure allows administrators to create custom role definitions.

A custom role can define:

* Actions.
* NotActions.
* DataActions.
* NotDataActions.
* AssignableScopes.

Example custom role definition:

```json
{
  "Name": "Application Deployment Reader",
  "IsCustom": true,
  "Description": "Can inspect selected application resources.",
  "Actions": [
    "Microsoft.Web/sites/read",
    "Microsoft.Resources/subscriptions/resourceGroups/read"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/subscriptions/<subscription-id>"
  ]
}
```

Create the role:

```bash
az role definition create \
  --role-definition custom-role.json
```

Custom roles should be narrowly scoped and maintained as part of the organization's access governance process.

# 🗁 Google Cloud IAM Roles

Google Cloud IAM uses roles as collections of permissions.

An IAM policy binds principals to roles on resources.

Google Cloud provides three major role categories.

| Role Type | Description |
|---|---|
| Basic Roles | Broad primitive roles such as Owner, Editor, and Viewer |
| Predefined Roles | Provider-maintained roles for specific services |
| Custom Roles | Organization-defined collections of permissions |

Predefined roles are generally preferable to broad basic roles for production access.

# 🗁 Google Cloud IAM Role Assignment

Example:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

Assign a role to a group:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="group:developers@example.com" \
  --role="roles/viewer"
```

Assign a role to a service account:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="serviceAccount:app-service@<project-id>.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

Inspect the project IAM policy:

```bash
gcloud projects get-iam-policy <project-id>
```

Remove a binding:

```bash
gcloud projects remove-iam-policy-binding <project-id> \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

# 🗁 Google Cloud Custom Roles

Custom roles allow organizations to combine specific permissions.

Example:

```bash
gcloud iam roles create applicationInspector \
  --project=<project-id> \
  --title="Application Inspector" \
  --description="Read-only application inspection role" \
  --permissions=compute.instances.get,compute.instances.list \
  --stage=GA
```

Assign the custom role:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="user:developer@example.com" \
  --role="projects/<project-id>/roles/applicationInspector"
```

The permissions must be supported for custom roles and the selected scope.

# 🗁 RBAC Across Cloud Providers

| Feature | AWS | Azure | Google Cloud |
|---|---|---|---|
| Main authorization system | IAM | Azure RBAC | Cloud IAM |
| Permission collection | IAM policy | Role definition | IAM role |
| Assignment | Policy attachment and role assumption | Role assignment | IAM policy binding |
| Principal types | Users, roles, federated principals | Users, groups, service principals, managed identities | Users, groups, service accounts, federated principals |
| Scope | Account and supported resource policies | Management group, subscription, resource group, resource | Organization, folder, project, resource |
| Custom roles | Customer-managed IAM policies and roles | Custom role definitions | Custom roles |

The implementation differs across platforms. Do not assume that identical role names or permissions have identical effects.

# 🗁 RBAC and the Principle of Least Privilege

RBAC supports least privilege by allowing administrators to define narrowly scoped roles.

For example:

```text
Role: ApplicationLogReader

Permissions:
- Read application logs.
- Inspect log groups.

Scope:
- Production application logging resources.

Assigned To:
- Application Support Team
```

This is preferable to granting broad administrative access to the entire cloud account.

Role permissions should be based on actual job responsibilities and operational requirements.

# 🗁 RBAC and Groups

Assigning roles to groups simplifies administration.

Instead of assigning the same role to many individual users, administrators can:

1. Create a group.
2. Add authorized identities.
3. Assign a role to the group.
4. Manage membership through identity governance.

Example:

```mermaid
flowchart TD
    A[Developer A]
    B[Developer B]
    C[Developer C]
    G[Engineering Group]
    R[Developer Role]
    S[Development Resources]

    A --> G
    B --> G
    C --> G
    G --> R
    R --> S
```

When an employee joins or leaves the team, group membership can be updated without changing the role definition.

# 🗁 RBAC and Separation of Duties

Separation of duties prevents one identity from controlling every stage of a sensitive process.

Example:

| Responsibility | Role |
|---|---|
| Write application code | Developer |
| Approve production release | Release Approver |
| Deploy production application | Deployment Operator |
| Review security controls | Security Auditor |

An organization can require independent approval before production changes are deployed.

This reduces the risk of unauthorized or accidental changes.

# 🗁 RBAC and Role Explosion

Role explosion occurs when an organization creates too many roles.

Common causes include:

* Creating a separate role for every employee.
* Defining roles for every individual task.
* Duplicating roles across teams without standardization.
* Creating roles for temporary requirements that are never removed.
* Using role names that do not reflect actual responsibilities.

Ways to prevent role explosion:

* Define standard organizational roles.
* Reuse common permission collections.
* Use groups for identity membership.
* Use scope to limit access.
* Use conditions or attributes when supported.
* Review role usage regularly.
* Remove obsolete roles.

# 🗁 RBAC Limitations

RBAC is useful but does not solve every authorization problem.

Common limitations include:

* Complex environments may require many roles.
* Job responsibilities can overlap.
* Static roles may not represent changing context.
* Temporary access can be difficult to model.
* Resource-specific conditions may require additional controls.
* Membership changes may introduce administrative overhead.

Attribute-Based Access Control (ABAC) can complement RBAC when authorization decisions depend on attributes such as department, environment, resource classification, or request context.

# 🗁 RBAC vs ABAC

| Characteristic | RBAC | ABAC |
|---|---|---|
| Decision basis | Assigned roles | Attributes and policy conditions |
| Main components | Users, roles, permissions | Subjects, resources, actions, environment attributes |
| Administration | Role and membership management | Attribute and policy management |
| Flexibility | Structured and predictable | Highly context-sensitive |
| Complexity | Can grow with role count | Can grow with policy complexity |
| Example | Developer can deploy to development | Developer can deploy only when environment is development |

The two models can be combined.

For example, a user may need the Developer role and must also satisfy an environment condition before deploying a resource.

# 🗁 RBAC Auditing

Regularly audit:

* Role definitions.
* Role assignments.
* Group memberships.
* Privileged identities.
* Custom roles.
* Scope inheritance.
* Unused permissions.
* Temporary access.
* External identities.
* Changes to role definitions.

Useful audit questions include:

* Who has administrator access?
* Which identities can modify production resources?
* Are any roles assigned at unnecessarily broad scopes?
* Are inactive users still members of privileged groups?
* Are custom roles still required?
* Do service identities have excessive permissions?
* Are role assignments approved and documented?

# 🗁 RBAC Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| User cannot access a resource | Missing role assignment | Verify principal and role assignment |
| User has access to unexpected resources | Role assigned at a broad scope | Review inherited assignments |
| Role assignment has no effect | Incorrect principal or scope | Verify identity and resource identifiers |
| Application receives access denied | Missing permission in workload role | Inspect the effective permissions |
| User cannot create resources | Role contains only read permissions | Assign an appropriate operational role |
| Azure user can manage resources but not data | Management-plane role without data-plane permissions | Review required data actions |
| Google Cloud permission is missing | Assigned role does not include the required permission | Inspect the predefined or custom role |
| AWS role assumption fails | Trust policy does not allow the principal | Inspect the role trust policy |
| Custom role cannot be created | Unsupported permission or scope | Validate role definition requirements |
| Former employee retains access | Stale group membership or direct assignment | Remove identity memberships and assignments |

# 🗁 Practical Lab: Design an RBAC Model

**Objective**

Design an RBAC model for a small software organization.

Organization:

```text
Engineering Department
    |
    +-- Backend Team
    |
    +-- Frontend Team
    |
    +-- DevOps Team

Operations Department
    |
    +-- Support Team
    |
    +-- Security Team
```

Create the following roles:

| Role | Permissions |
|---|---|
| Developer | Manage development application resources |
| DevOps Engineer | Manage deployment infrastructure |
| Support Engineer | Read application logs and metrics |
| Security Auditor | Inspect security configuration |
| Release Approver | Approve production deployment requests |
| Cloud Administrator | Manage approved cloud administration tasks |

Tasks:

1. Identify users and groups.
2. Define responsibilities.
3. Create role definitions.
4. Map permissions to roles.
5. Assign roles to groups.
6. Define development and production scopes.
7. Restrict privileged access.
8. Document role ownership.
9. Test allowed and denied operations.
10. Review the model for excessive permissions.

Expected result:

A documented RBAC design with reusable roles, clear ownership, and appropriately restricted resource scopes.

# 🗁 Practical Lab: Azure RBAC

**Objective**

Assign a development team read-only access to a resource group.

Tasks:

1. Create or identify a test resource group.
2. Identify an authorized user or group.
3. Assign the Reader role at the resource group scope.
4. Inspect the role assignment.
5. Sign in as the assigned identity.
6. Verify that resource information can be viewed.
7. Attempt a prohibited modification.
8. Remove the assignment after testing.

Useful commands:

```bash
az role assignment create \
  --assignee <principal-id> \
  --role "Reader" \
  --scope <resource-group-id>
```

```bash
az role assignment list \
  --assignee <principal-id> \
  --all \
  --output table
```

# 🗁 Practical Lab: Google Cloud IAM

**Objective**

Grant a development group read-only project access.

Tasks:

1. Identify a test Google Cloud project.
2. Create or identify a development group.
3. Assign the Viewer role.
4. Inspect the project IAM policy.
5. Verify that group members can inspect resources.
6. Test an operation requiring additional permissions.
7. Remove the binding after testing.

Useful command:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="group:developers@example.com" \
  --role="roles/viewer"
```

# 🗁 RBAC Best Practices

* Define roles around real responsibilities.
* Prefer predefined roles when appropriate.
* Create custom roles only when necessary.
* Assign roles to groups where practical.
* Use narrow resource scopes.
* Apply least privilege.
* Separate development and production permissions.
* Avoid broad administrator roles.
* Use temporary privileged access where supported.
* Review assignments regularly.
* Remove obsolete roles and memberships.
* Document role ownership.
* Audit permission changes.
* Test both allowed and denied operations.
* Combine RBAC with conditions or ABAC when necessary.
* Maintain separation of duties for sensitive operations.

# 🗁 RBAC Implementation Checklist

* [ ] Identify all human and workload identities.
* [ ] Identify organizational responsibilities.
* [ ] Define standard roles.
* [ ] Map permissions to each role.
* [ ] Identify resource scopes.
* [ ] Assign roles to appropriate groups or principals.
* [ ] Separate production and development access.
* [ ] Review privileged roles.
* [ ] Configure audit logging.
* [ ] Test authorization decisions.
* [ ] Document role owners.
* [ ] Establish periodic access reviews.
* [ ] Remove unused assignments.
* [ ] Maintain role definitions through controlled change management.

# 🗁 Knowledge Check

1. What is Role-Based Access Control?
2. What is the difference between a role and a permission?
3. What are the core components of RBAC?
4. How does a role assignment work?
5. Why is scope important?
6. What is role inheritance?
7. How does AWS IAM implement role-based access patterns?
8. What is the difference between an AWS IAM role and an IAM policy?
9. What are the three main components of Azure RBAC?
10. What is the difference between Azure management-plane and data-plane permissions?
11. What are the three major categories of Google Cloud IAM roles?
12. Why are groups useful in RBAC?
13. What is separation of duties?
14. What causes role explosion?
15. How does RBAC differ from ABAC?
16. Why should privileged role assignments be reviewed?
17. How can an organization prevent excessive permissions?
18. Why should production access be separated from development access?
19. What should an RBAC audit examine?
20. How does RBAC support least privilege?

# 🗁 Summary

Role-Based Access Control organizes permissions into reusable roles and assigns those roles to users, groups, and workload identities.

AWS IAM, Azure RBAC, and Google Cloud IAM provide different implementations of role-based authorization.

A well-designed RBAC system uses meaningful roles, appropriate scopes, group-based assignments, least privilege, separation of duties, and regular access reviews.

RBAC provides a structured authorization foundation and can be combined with attribute-based policies and other controls for more advanced access requirements.
