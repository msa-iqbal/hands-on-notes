# Role-Based Access Control (RBAC)

Role-Based Access Control (RBAC) is an authorization system used to control who can perform which operations on specific resources.

In Microsoft Azure, Azure RBAC allows administrators to assign permissions to users, groups, service principals, and managed identities.

Instead of granting permissions individually, administrators assign predefined or custom roles at an appropriate scope.

Azure RBAC helps organizations implement:

* Least-privilege access.
* Centralized permission management.
* Delegated administration.
* Separation of duties.
* Resource-level access control.
* Auditable permission assignments.

# 🗁 What Is Azure RBAC?

Azure RBAC is Azure's authorization system for managing access to Azure resources.

It answers three fundamental questions:

1. Who needs access?
2. What operations can they perform?
3. Which resources can they access?

Example:

```text id="x6k5zc"
Principal:
  Backend-Developers Group

Role:
  Reader

Scope:
  Development Resource Group

Result:
  Group members can view supported resources
  within the assigned scope.
```

Azure RBAC evaluates role assignments to determine whether a principal is authorized to perform an operation.

# 🗁 Core RBAC Components

Azure RBAC consists of four primary components.

| Component | Description |
|---|---|
| Security Principal | Identity receiving access |
| Role Definition | Collection of permitted actions |
| Scope | Boundary where permissions apply |
| Role Assignment | Connects a principal, role, and scope |

Architecture:

```mermaid id="x5q0qs"
flowchart TD
    Principal["Security Principal"]
    Assignment["Role Assignment"]
    Role["Role Definition"]
    Scope["Resource Scope"]
    Resource["Azure Resource"]

    Principal --> Assignment
    Role --> Assignment
    Scope --> Assignment
    Assignment --> Resource
```

A role assignment combines the principal, role definition, and scope.

# 🗁 Security Principals

A security principal is an identity that can receive an Azure role assignment.

Supported principal types include:

| Principal Type | Description |
|---|---|
| User | Individual user identity |
| Group | Collection of user or other supported identities |
| Service Principal | Application identity in a tenant |
| Managed Identity | Azure-managed workload identity |

Example:

```text id="r2n9zx"
Azure Subscription
    |
    +---- User: administrator@company.com
    |
    +---- Group: Backend-Developers
    |
    +---- Service Principal: deployment-app
    |
    +---- Managed Identity: production-api
```

Using groups and managed identities helps reduce direct permission assignments and credential management overhead.

# 🗁 Role Definitions

A role definition is a collection of permissions that determines which operations a principal can perform.

A role definition can contain:

* Actions.
* Not actions.
* Data actions.
* Not data actions.
* Assignable scopes.
* Role metadata.

A role definition can be built into Azure or created as a custom role.

# 🗁 Azure RBAC Role Types

Azure provides several built-in roles.

Common examples:

| Role | Purpose |
|---|---|
| Owner | Manage resources and assign access |
| Contributor | Manage resources without assigning Azure RBAC roles |
| Reader | View resources without modifying them |
| User Access Administrator | Manage Azure role assignments |
| Role Based Access Control Administrator | Manage supported Azure role assignments |
| Virtual Machine Contributor | Manage virtual machines |
| Network Contributor | Manage supported networking resources |
| Storage Account Contributor | Manage storage account resources |
| Storage Blob Data Reader | Read blob data |
| Storage Blob Data Contributor | Read and write blob data |

Always verify the permissions included in a role before assigning it.

# 🗁 Owner Role

Owner provides broad resource-management permissions, including the ability to manage Azure role assignments at the assigned scope.

An Owner can:

* Create resources.
* Update resources.
* Delete resources.
* Manage supported resource configurations.
* Assign Azure RBAC roles.

Because it includes access-management capabilities, Owner should be restricted to trusted administrators.

# 🗁 Contributor Role

Contributor provides broad resource-management permissions without granting the ability to assign Azure RBAC roles.

A Contributor can:

* Create resources.
* Update resources.
* Delete resources.
* Configure supported resource settings.

However, Contributor does not automatically grant access to every resource's data plane.

For example, managing a storage account resource is different from reading the contents of its blobs.

# 🗁 Reader Role

Reader provides read-only access to supported Azure resource management information.

A Reader can inspect:

* Resource configurations.
* Resource properties.
* Resource hierarchy information.
* Supported monitoring and management information.

Reader cannot modify resources through the management operations covered by the role.

# 🗁 Azure Role Scope

Scope defines the boundary where an Azure role assignment applies.

Azure RBAC supports four primary scope levels:

1. Management group.
2. Subscription.
3. Resource group.
4. Individual resource.

```mermaid id="p3r8fr"
flowchart TD
    MG["Management Group"]
    SUB["Subscription"]
    RG["Resource Group"]
    VM["Virtual Machine"]
    STORAGE["Storage Account"]

    MG --> SUB
    SUB --> RG
    RG --> VM
    RG --> STORAGE
```

A role assignment at a higher scope is generally inherited by supported child scopes.

For example, a Reader assignment at subscription scope can provide read access to resources within its resource groups.

# 🗁 Management Group Scope

Management groups organize multiple Azure subscriptions into a hierarchy.

RBAC assignments at management group scope can provide inherited access across descendant subscriptions and resources.

Example:

```text id="8m2yqg"
Management Group: Company
    |
    +---- Subscription: Production
    |
    +---- Subscription: Development
    |
    +---- Subscription: Testing
```

A role assigned at the Company management group scope can apply to the descendant subscriptions within that hierarchy.

This approach is useful for enterprise-wide administration.

# 🗁 Subscription Scope

A subscription is a common boundary for Azure resource access management.

Example:

```text id="s4r5sz"
Subscription: Production

Role:
  Reader

Principal:
  Security-Auditors Group

Access:
  Supported resource information
  throughout the subscription
```

Subscription-level assignments are useful for teams that need consistent access across an entire environment.

# 🗁 Resource Group Scope

A resource group is a logical container for Azure resources.

RBAC assignments at resource group scope apply to supported resources within that resource group.

Example:

```text id="5fqj6f"
Resource Group: Development

Resources:
  Virtual Machine
  Storage Account
  Virtual Network

Role Assignment:
  Contributor

Principal:
  Development-Team
```

This allows a development team to manage its environment without automatically receiving access to unrelated production resources.

# 🗁 Resource Scope

A role can be assigned to an individual resource.

Example:

```text id="p80a1p"
Storage Account:
  companyfiles

Role:
  Reader

Principal:
  Audit-Team
```

Resource-level assignments provide more precise access control.

Use them when an identity requires access to one resource rather than an entire resource group or subscription.

# 🗁 Role Assignment

A role assignment connects:

* A security principal.
* A role definition.
* A scope.

Example:

```text id="az3f7b"
Principal:
  Backend-Developers

Role:
  Contributor

Scope:
  Development Resource Group
```

The assignment provides the group with the permissions defined by Contributor within the specified scope.

# 🗁 Inherited Permissions

Azure RBAC supports permission inheritance through the resource hierarchy.

A role assignment at a parent scope generally applies to supported child resources.

Example:

```mermaid id="a8fz4d"
flowchart TD
    SUB["Subscription"]
    RG1["Development Resource Group"]
    RG2["Production Resource Group"]
    VM["Development VM"]
    STORAGE["Development Storage"]

    SUB --> RG1
    SUB --> RG2
    RG1 --> VM
    RG1 --> STORAGE

    ROLE["Reader Assignment at Subscription Scope"]
    ROLE -.-> RG1
    ROLE -.-> RG2
    ROLE -.-> VM
    ROLE -.-> STORAGE
```

A child resource can inherit permissions from its parent scopes.

A role assignment at a resource scope does not automatically apply to its parent or sibling resources.

# 🗁 Data Plane vs Control Plane

Azure resources expose different kinds of operations.

**Control plane**

The control plane manages the Azure resource itself.

Examples:

* Create a storage account.
* Update a virtual machine configuration.
* Configure a virtual network.
* Delete an Azure resource.

**Data plane**

The data plane accesses or manages the contents and functionality provided by a resource.

Examples:

* Read blob contents.
* Upload files.
* Read secrets from a supported vault data plane.
* Query a database.

Example:

```mermaid id="6y6h0d"
flowchart TD
    User["Application or User"]
    Azure["Azure Resource"]
    Control["Control Plane"]
    Data["Data Plane"]
    Config["Resource Configuration"]
    Content["Resource Data"]

    User --> Azure
    Azure --> Control
    Azure --> Data
    Control --> Config
    Data --> Content
```

A role that permits control-plane management does not necessarily provide data-plane access.

For example:

* Storage Account Contributor can manage storage account resources.
* Storage Blob Data Reader can read supported blob data.

This distinction is essential when designing storage, database, and application permissions.

# 🗁 Azure RBAC vs Microsoft Entra Roles

These role systems manage different permission domains.

| Feature | Azure RBAC | Microsoft Entra Roles |
|---|---|---|
| Purpose | Azure resource authorization | Directory administration |
| Scope | Management group, subscription, resource group, resource | Tenant and supported directory scopes |
| Example | Virtual Machine Contributor | User Administrator |
| Controls | Azure resource operations | Identity and directory operations |
| Common management area | Azure Portal | Microsoft Entra admin center |

An identity can receive both types of roles when its responsibilities require them.

# 🗁 Built-In Role Definitions

Azure built-in roles are predefined by Microsoft.

They cover common operational requirements.

Examples:

| Category | Example Roles |
|---|---|
| General | Owner, Contributor, Reader |
| Identity and Access | User Access Administrator, Role Based Access Control Administrator |
| Compute | Virtual Machine Contributor |
| Networking | Network Contributor |
| Storage | Storage Account Contributor |
| Storage Data | Storage Blob Data Reader, Storage Blob Data Contributor |
| Monitoring | Monitoring Reader |
| Security | Security Reader |

Built-in roles should be preferred when their permissions meet the requirement.

# 🗁 Custom Roles

Custom roles allow organizations to define permissions for specific administrative responsibilities.

They are useful when built-in roles provide more permissions than necessary or do not match a particular operational requirement.

A custom role can define:

* Allowed actions.
* Excluded actions.
* Allowed data actions.
* Excluded data actions.
* Assignable scopes.

Example:

```json id="5v6d2p"
{
  "Name": "Custom VM Operator",
  "IsCustom": true,
  "Description": "Manage virtual machine operations without managing network resources.",
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/restart/action",
    "Microsoft.Compute/virtualMachines/deallocate/action"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/subscriptions/<subscription-id>"
  ]
}
```

This example is illustrative. A production role must be validated against the actual operations required by the workload.

# 🗁 Creating a Custom Role with Azure CLI

Create a JSON definition:

```json id="v9tzxv"
{
  "Name": "Custom VM Operator",
  "IsCustom": true,
  "Description": "Manage selected virtual machine operations.",
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/restart/action"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/subscriptions/<subscription-id>"
  ]
}
```

Save the file as:

```text id="1i3zbh"
custom-vm-operator.json
```

Create the role:

```bash id="v7x4by"
az role definition create \
  --role-definition custom-vm-operator.json
```

Verify the role:

```bash id="u2pj0v"
az role definition list \
  --name "Custom VM Operator" \
  --output table
```

Custom roles should be reviewed and tested before being assigned to production identities.

# 🗁 Assigning Roles Through Azure Portal

Typical steps:

1. Open the Azure Portal.
2. Navigate to the target management group, subscription, resource group, or resource.
3. Open Access control (IAM).
4. Select Add.
5. Select Add role assignment.
6. Choose the required role.
7. Select the appropriate principal type.
8. Search for the user, group, service principal, or managed identity.
9. Review the assignment.
10. Complete the assignment.

The available options depend on the role, scope, and administrator permissions.

# 🗁 Assigning Roles with Azure CLI

Azure CLI provides the `az role assignment create` command.

Example:

```bash id="3caz0g"
az role assignment create \
  --assignee-object-id "<principal-object-id>" \
  --assignee-principal-type Group \
  --role "Reader" \
  --scope "/subscriptions/<subscription-id>/resourceGroups/<resource-group>"
```

For a user:

```bash id="l5eqs8"
az role assignment create \
  --assignee "<user-principal-name>" \
  --role "Reader" \
  --scope "/subscriptions/<subscription-id>"
```

For a managed identity, use its principal ID:

```bash id="3t9qkn"
az role assignment create \
  --assignee-object-id "<managed-identity-principal-id>" \
  --assignee-principal-type ServicePrincipal \
  --role "Storage Blob Data Reader" \
  --scope "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Storage/storageAccounts/<storage-account>"
```

The principal type for a managed identity is represented as a service principal in Azure role assignments.

# 🗁 Listing Role Assignments

List assignments in the current subscription:

```bash id="i7d0ub"
az role assignment list \
  --all \
  --output table
```

List assignments at a resource group scope:

```bash id="w2y1od"
az role assignment list \
  --resource-group "<resource-group>" \
  --output table
```

List assignments for a principal:

```bash id="4j3mfp"
az role assignment list \
  --assignee "<principal-object-id>" \
  --all \
  --output table
```

Use the appropriate subscription context when working with multiple subscriptions.

# 🗁 Removing Role Assignments

Remove a role assignment when access is no longer required.

Example:

```bash id="m3v8fq"
az role assignment delete \
  --assignee-object-id "<principal-object-id>" \
  --role "Reader" \
  --scope "/subscriptions/<subscription-id>/resourceGroups/<resource-group>"
```

Where multiple matching assignments may exist, inspect the assignment list first and remove the exact intended assignment.

# 🗁 Azure RBAC Conditions

Azure role assignment conditions allow additional restrictions for supported role operations.

They can be used to refine access in supported scenarios, particularly selected data-plane operations.

For example, supported Azure Storage conditions can restrict which blobs a principal can access based on specified attributes.

Conditions do not replace the underlying role definition or scope. They add additional evaluation requirements to supported role assignments.

Always verify the service, role, and operation support before relying on a condition.

# 🗁 Deny Assignments

Deny assignments explicitly prevent specified actions for applicable principals and scopes.

They can override otherwise permitted access in supported Azure resource scenarios.

Deny assignments are commonly associated with Azure-managed protections and deployment mechanisms.

Important characteristics:

* They define denied actions.
* They can apply to specified principals.
* They have an applicable scope.
* They are evaluated during authorization.
* They are not managed in exactly the same way as ordinary role assignments.

Do not assume that every resource administrator can remove or modify a deny assignment.

# 🗁 Role Assignment Inheritance and Evaluation

When Azure evaluates access, it considers applicable role assignments across the resource hierarchy and supported authorization rules.

A simplified model:

```mermaid id="6v4qjp"
flowchart TD
    Request["Resource Operation Request"]
    Principal["Identify Principal"]
    Scope["Determine Target Scope"]
    Assignments["Collect Applicable Role Assignments"]
    Permissions["Evaluate Role Permissions"]
    Conditions["Evaluate Supported Conditions"]
    Deny["Evaluate Applicable Deny Rules"]
    Result{"Authorized?"}
    Allow["Allow Operation"]
    Reject["Deny Operation"]

    Request --> Principal
    Principal --> Scope
    Scope --> Assignments
    Assignments --> Permissions
    Permissions --> Conditions
    Conditions --> Deny
    Deny --> Result
    Result -->|Yes| Allow
    Result -->|No| Reject
```

This is a simplified conceptual flow. Actual Azure authorization behavior depends on the resource provider, authorization system, applicable conditions, and deny mechanisms.

# 🗁 Privileged Identity Management for Azure Resources

Microsoft Entra Privileged Identity Management supports eligible and time-bound access workflows for supported Azure resource roles.

It helps administrators avoid unnecessary permanent access.

Example:

```text id="n4j2tr"
Administrator
     |
     v
Eligible Azure Role
     |
     v
Request Activation
     |
     v
Complete Required Controls
     |
     v
Temporary Active Access
     |
     v
Activation Expires
```

Activation requirements may include:

* MFA.
* Approval.
* Justification.
* Ticket information.
* Maximum activation duration.

The availability and configuration of PIM features depend on licensing and supported resource-role scenarios.

# 🗁 Azure RBAC Security Best Practices

Recommended practices:

* Apply least privilege.
* Prefer built-in roles when appropriate.
* Create custom roles only when necessary.
* Use groups for shared permissions.
* Prefer managed identities for Azure workloads.
* Avoid unnecessary Owner assignments.
* Assign roles at the narrowest practical scope.
* Use PIM for privileged access.
* Review role assignments regularly.
* Monitor privileged role changes.
* Separate control-plane and data-plane permissions.
* Document custom role definitions.
* Remove unused assignments.
* Review inherited permissions.
* Use resource locks and other controls where appropriate.
* Test permission changes in non-production environments.

# 🗁 Troubleshooting Azure RBAC

**User cannot access a resource**

Check:

1. Whether the correct principal received the role.
2. Whether the role assignment exists.
3. Whether the assigned scope includes the target resource.
4. Whether the role contains the required operation.
5. Whether a deny assignment applies.
6. Whether a role assignment condition restricts the operation.
7. Whether the user is relying on current group membership and token information.
8. Whether the resource uses additional data-plane authorization controls.

**User can view a storage account but cannot read blobs**

Possible cause:

The user has a control-plane role but does not have the required blob data permissions.

Resolution:

Assign an appropriate data-plane role, such as Storage Blob Data Reader, at the correct scope.

**Role assignment does not appear immediately**

Check:

* Whether the assignment operation succeeded.
* Whether the correct subscription is selected.
* Whether the role assignment is being viewed at the correct scope.
* Whether authorization or identity changes are still propagating.

Role assignment and identity changes can take time to become effective.

**Custom role assignment fails**

Check:

* Whether the custom role definition exists.
* Whether its assignable scopes include the intended scope.
* Whether the assigning administrator has sufficient privileges.
* Whether the role definition contains valid permission operations.

# 🗁 Practical Lab: Configure Resource Group Access

**Objective:** Create a security group, assign the Reader role at resource group scope, and verify the assignment.

**Step 1: Set the Subscription**

```bash id="8u6p2z"
az account set \
  --subscription "<subscription-id>"
```

**Step 2: Retrieve the Resource Group Scope**

```bash id="0n8f7j"
RESOURCE_GROUP="development-rg"

SCOPE=$(az group show \
  --name "$RESOURCE_GROUP" \
  --query id \
  --output tsv)

echo "$SCOPE"
```

**Step 3: Retrieve the Group Object ID**

```bash id="3y7s9d"
GROUP_ID="<security-group-object-id>"
```

Use a security group created in your test tenant.

**Step 4: Assign Reader**

```bash id="0y3i7q"
az role assignment create \
  --assignee-object-id "$GROUP_ID" \
  --assignee-principal-type Group \
  --role "Reader" \
  --scope "$SCOPE"
```

**Step 5: Verify the Assignment**

```bash id="8j3p6u"
az role assignment list \
  --scope "$SCOPE" \
  --all \
  --output table
```

**Step 6: Review Effective Access**

Sign in as a test group member and inspect the resource group.

Confirm that the user can view supported resource information but cannot perform operations requiring write permissions.

**Step 7: Remove the Assignment**

```bash id="3d5k1m"
az role assignment delete \
  --assignee-object-id "$GROUP_ID" \
  --role "Reader" \
  --scope "$SCOPE"
```

This lab should be performed in a non-production subscription.

# 🗁 Knowledge Check

1. What is Azure RBAC?
2. What are the four main components of an Azure RBAC role assignment?
3. What is a security principal?
4. What is a role definition?
5. What is a role assignment?
6. What are the four primary Azure RBAC scopes?
7. How does role inheritance work?
8. What is the difference between Owner and Contributor?
9. Why does Contributor not automatically provide access to blob contents?
10. What is the difference between control-plane and data-plane permissions?
11. What are built-in roles?
12. When should an organization create a custom role?
13. What are Actions and DataActions?
14. How can a custom role be created using Azure CLI?
15. How can a role be assigned to a security group?
16. How can Azure RBAC assignments be listed?
17. What are role assignment conditions?
18. What is a deny assignment?
19. How does PIM help protect Azure resource access?
20. Why should role assignments use the narrowest practical scope?
21. How can managed identities simplify application authorization?
22. How would you troubleshoot a user who can manage a storage account but cannot read its blobs?
23. How would you design access control for development, testing, and production subscriptions?
24. How would you audit excessive Azure RBAC permissions in an enterprise environment?

# 🗁 Official Documentation

* [Azure Role-Based Access Control Overview](https://learn.microsoft.com/azure/role-based-access-control/overview)
* [Understand Azure Role Definitions](https://learn.microsoft.com/azure/role-based-access-control/role-definitions)
* [Understand Azure Role Assignments](https://learn.microsoft.com/azure/role-based-access-control/role-assignments)
* [Azure RBAC Scope](https://learn.microsoft.com/azure/role-based-access-control/scope-overview)
* [Built-In Azure Roles](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles)
* [Create Custom Azure Roles](https://learn.microsoft.com/azure/role-based-access-control/custom-roles)
* [Assign Azure Roles](https://learn.microsoft.com/azure/role-based-access-control/role-assignments-portal)
* [Azure CLI Role Assignments](https://learn.microsoft.com/cli/azure/role/assignment)
* [Azure CLI Role Definitions](https://learn.microsoft.com/cli/azure/role/definition)
* [Azure RBAC Conditions](https://learn.microsoft.com/azure/role-based-access-control/conditions-overview)
* [Deny Assignments](https://learn.microsoft.com/azure/role-based-access-control/deny-assignments)
* [Privileged Identity Management for Azure Resources](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-resource-roles-overview)
* [Azure RBAC Troubleshooting](https://learn.microsoft.com/azure/role-based-access-control/troubleshooting)
