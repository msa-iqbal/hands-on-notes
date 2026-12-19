# Google Cloud IAM Roles

Google Cloud Identity and Access Management (IAM) roles define collections of permissions that determine what an identity can do on Google Cloud resources.

Instead of assigning individual permissions to every user or workload, administrators assign roles to principals.

A principal can be a human user, service account, Google group, domain, or federated identity.

Understanding IAM roles is essential for implementing least-privilege access, securing cloud infrastructure, and managing permissions across projects and organizations.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud IAM roles.
* Explain the relationship between roles, permissions, principals, and policies.
* Identify basic, predefined, and custom roles.
* Assign roles to users and service accounts.
* Understand resource-level and inherited IAM permissions.
* Create and manage custom roles.
* Use IAM Conditions.
* Understand role administration and permission boundaries.
* Troubleshoot IAM role assignment problems.
* Apply least-privilege access control.

# 🗁 What Is an IAM Role?

An IAM role is a collection of permissions that allows a principal to perform specific operations on Google Cloud resources.

For example, a Cloud Storage viewer role contains permissions that allow a principal to inspect and read supported storage resources.

A role does not identify who receives access. It defines what permissions are granted when assigned.

Example:

```text
Role:
roles/storage.objectViewer

Principal:
user@example.com

Resource:
Cloud Storage bucket
```

The role grants the principal the permissions included in that role, subject to applicable IAM policies and other access controls.

# 🗁 IAM Role Architecture

Google Cloud IAM uses principals, roles, permissions, and policies together.

```mermaid
flowchart TD
    A["Principal"] --> B["IAM Policy Binding"]
    B --> C["IAM Role"]
    C --> D["Permissions"]
    D --> E["Google Cloud Resource"]
    E --> F["Authorized Operations"]
```

The principal receives a role through an IAM policy binding.

The role contains permissions that determine which operations the principal can perform.

# 🗁 Understanding IAM Terminology

| Term | Description |
|---|---|
| Principal | Identity receiving access |
| Permission | Authorization to perform a specific operation |
| Role | Collection of permissions |
| Binding | Association between a principal and a role |
| IAM Policy | Collection of bindings and applicable policy conditions |
| Resource | Google Cloud object being accessed |

Example:

```text
Principal:
serviceAccount:backend@PROJECT_ID.iam.gserviceaccount.com

Role:
roles/storage.objectViewer

Resource:
projects/PROJECT_ID/buckets/application-data
```

This binding allows the service account to perform the operations granted by the role on the specified bucket, subject to applicable access controls.

# 🗁 Types of IAM Roles

Google Cloud provides three major categories of IAM roles:

1. Basic roles.
2. Predefined roles.
3. Custom roles.

Each category serves different access-management requirements.

```mermaid
flowchart TD
    A["Google Cloud IAM Roles"] --> B["Basic Roles"]
    A --> C["Predefined Roles"]
    A --> D["Custom Roles"]
    B --> E["Owner, Editor, Viewer"]
    C --> F["Google-Managed Role Definitions"]
    D --> G["Organization or Project-Specific Roles"]
```

# 🗁 Basic Roles

Basic roles are broad roles that provide access across many Google Cloud services.

The three traditional basic roles are:

| Role | Role ID | Description |
|---|---|---|
| Viewer | `roles/viewer` | Read-only access to many resources |
| Editor | `roles/editor` | Broad access to modify many resources |
| Owner | `roles/owner` | Broad resource access and project administration capabilities |

Basic roles are convenient but often provide more permissions than a workload or user requires.

For production environments, prefer narrowly scoped predefined or custom roles.

# 🗁 Viewer Role

The Viewer role provides read access to many Google Cloud resources.

Role identifier:

```text
roles/viewer
```

Example assignment:

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

Typical use cases include:

* Infrastructure inspection.
* Resource inventory.
* Configuration review.
* Read-only operational access.

The exact permissions and service coverage should be checked before assigning the role.

# 🗁 Editor Role

The Editor role provides broad permissions to modify many Google Cloud resources.

Role identifier:

```text
roles/editor
```

Example:

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="roles/editor"
```

It is generally unsuitable for ordinary application runtime identities because its permissions are broad.

Use service-specific roles whenever possible.

# 🗁 Owner Role

The Owner role provides broad project-level access, including project administration capabilities.

Role identifier:

```text
roles/owner
```

Example:

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:administrator@example.com" \
  --role="roles/owner"
```

Owner access should be tightly controlled.

Use narrower administrative roles and dedicated organization-level administration processes when possible.

# 🗁 Predefined Roles

Predefined roles are Google-managed collections of permissions designed for particular services and administrative responsibilities.

Examples:

| Role | Purpose |
|---|---|
| `roles/storage.objectViewer` | Read Cloud Storage objects |
| `roles/storage.objectCreator` | Create Cloud Storage objects |
| `roles/storage.admin` | Broad Cloud Storage administration |
| `roles/compute.viewer` | Read Compute Engine resources |
| `roles/compute.instanceAdmin.v1` | Manage Compute Engine instances |
| `roles/run.viewer` | View Cloud Run resources |
| `roles/run.developer` | Develop and deploy Cloud Run services within granted scope |
| `roles/logging.viewer` | View supported Cloud Logging data |
| `roles/monitoring.viewer` | View Cloud Monitoring data |
| `roles/secretmanager.secretAccessor` | Access Secret Manager secret payloads |

The permissions included in predefined roles can evolve as Google updates its services.

Always inspect the current role definition before using it in a security-sensitive environment.

# 🗁 Service-Specific Roles

Google Cloud provides roles for individual products.

For example, Cloud Storage roles can be used to separate object access from administrative operations.

```mermaid
flowchart TD
    A["Cloud Storage"] --> B["Object Viewer"]
    A --> C["Object Creator"]
    A --> D["Object User"]
    A --> E["Storage Admin"]
    B --> F["Read Objects"]
    C --> G["Create Objects"]
    D --> H["Supported Object Operations"]
    E --> I["Broad Storage Administration"]
```

Choose the narrowest role that satisfies the application's requirements.

# 🗁 Custom Roles

Custom roles allow organizations and project administrators to define a collection of permissions that matches specific requirements.

They are useful when predefined roles contain unnecessary permissions.

For example, an application might need to inspect Compute Engine instances and start or stop them, but should not be able to delete instances or modify networking.

A custom role can be designed around those requirements.

Custom roles can be created at:

* Organization level.
* Project level.

An organization-level custom role can be used across eligible projects within that organization, subject to IAM scope and inheritance.

A project-level custom role is limited to its project.

# 🗁 Creating a Custom Role

Create a custom role using a YAML definition.

Example file:

`compute-operator.yaml`

```yaml
title: Compute Instance Operator
description: Can inspect, start, and stop Compute Engine instances
stage: GA
includedPermissions:
  - compute.instances.get
  - compute.instances.list
  - compute.instances.start
  - compute.instances.stop
```

Create the role:

```bash
gcloud iam roles create computeOperator \
  --project=PROJECT_ID \
  --file=compute-operator.yaml
```

The custom role identifier becomes:

```text
projects/PROJECT_ID/roles/computeOperator
```

The included permissions must be valid and supported for custom roles.

# 🗁 Updating a Custom Role

Update an existing custom role:

```bash
gcloud iam roles update computeOperator \
  --project=PROJECT_ID \
  --file=compute-operator.yaml
```

Review changes carefully because modifying a role can affect every principal receiving it.

Custom role updates should follow change-management procedures.

# 🗁 Describing a Custom Role

Inspect the role definition:

```bash
gcloud iam roles describe computeOperator \
  --project=PROJECT_ID
```

This displays information such as:

* Role title.
* Description.
* Included permissions.
* Lifecycle stage.
* Role identifier.

# 🗁 Listing Custom Roles

List project-level custom roles:

```bash
gcloud iam roles list \
  --project=PROJECT_ID \
  --show-deleted
```

For organization-level custom roles:

```bash
gcloud iam roles list \
  --organization=ORGANIZATION_ID
```

Organization-level role management requires appropriate organization permissions.

# 🗁 Disabling and Deleting Custom Roles

A custom role can be disabled to prevent its continued use.

```bash
gcloud iam roles update computeOperator \
  --project=PROJECT_ID \
  --stage=DISABLED
```

Delete a project-level custom role:

```bash
gcloud iam roles delete computeOperator \
  --project=PROJECT_ID
```

Before deleting a role, identify the principals and policy bindings that depend on it.

Deleting a role can disrupt access for applications and users.

# 🗁 IAM Role Lifecycle

```mermaid
flowchart TD
    A["Identify Access Requirements"] --> B["Select Existing Role"]
    B --> C{"Suitable Role?"}
    C -->|Yes| D["Assign Predefined Role"]
    C -->|No| E["Design Custom Role"]
    E --> F["Validate Permissions"]
    F --> G["Create Custom Role"]
    D --> H["Test Access"]
    G --> H
    H --> I["Monitor and Review"]
    I --> J["Update or Revoke Access"]
```

Start with predefined roles whenever they provide an appropriate permission set.

Create custom roles only when necessary.

# 🗁 Assigning Roles to Users

Assign a role to an individual user:

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="roles/compute.viewer"
```

The user can inspect supported Compute Engine resources within the scope of the binding.

# 🗁 Assigning Roles to Groups

Google groups simplify permission administration.

Instead of assigning the same role to multiple individual users, assign it to a group.

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="group:developers@example.com" \
  --role="roles/compute.viewer"
```

Group membership determines which users receive the access granted through that group binding.

Use managed groups and periodically review their membership.

# 🗁 Assigning Roles to Service Accounts

A service account can receive roles like other principals.

Example:

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:backend-runtime@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

This allows the workload to access supported Cloud Storage objects within the scope of the policy binding.

A service account's identity and its resource permissions should be managed separately from the permissions needed to administer or impersonate that service account.

# 🗁 Resource-Level Role Assignment

IAM roles can be assigned at different resource levels.

For example, a role can be assigned at:

* Organization.
* Folder.
* Project.
* Supported individual resources.

A bucket-level role binding is more restrictive than a project-level binding when the application only needs access to one bucket.

Example:

```bash
gcloud storage buckets add-iam-policy-binding gs://application-data \
  --member="serviceAccount:backend-runtime@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

The exact supported role and resource-level authorization behavior depend on the target service.

# 🗁 IAM Policy Inheritance

Google Cloud resource hierarchy allows IAM policies to be inherited by child resources.

For example:

```mermaid
flowchart TD
    A["Organization"] --> B["Folder"]
    B --> C["Project"]
    C --> D["Cloud Storage Bucket"]
    C --> E["Compute Engine VM"]
    A -.-> F["Organization IAM Policy"]
    B -.-> G["Folder IAM Policy"]
    C -.-> H["Project IAM Policy"]
```

A principal can receive permissions through bindings on a resource or eligible ancestors.

A child resource does not automatically erase inherited permissions.

Consequently, granting a role at the organization or folder level can affect many projects and resources.

# 🗁 Understanding Role Scope

The resource where a role is granted determines the scope of the binding.

| Binding Location | Scope |
|---|---|
| Organization | Eligible descendants of the organization |
| Folder | Eligible descendants of the folder |
| Project | Resources within the project |
| Individual resource | That resource and its supported access scope |

Use the narrowest practical scope.

For example, an application that only reads one Cloud Storage bucket should generally receive access on that bucket rather than the entire project.

# 🗁 IAM Conditions

IAM Conditions allow policy bindings to apply only when specified conditions are satisfied.

Conditions use Common Expression Language (CEL).

They can restrict access using supported attributes such as:

* Resource names.
* Resource types.
* Request time.
* Other supported authorization context.

Example condition:

```text
request.time < timestamp("2027-01-01T00:00:00Z")
```

A role binding with this condition applies only before the specified timestamp.

Example policy binding:

```yaml
bindings:
  - role: roles/storage.objectViewer
    members:
      - user:developer@example.com
    condition:
      title: Temporary Storage Access
      description: Access expires at the specified time
      expression: request.time < timestamp("2027-01-01T00:00:00Z")
```

The condition must be supported by the resource and IAM policy type.

# 🗁 IAM Deny Policies

IAM deny policies provide an additional mechanism for preventing specified permissions from being used.

A deny policy can restrict access even when an allow policy grants a role containing the permission.

```mermaid
flowchart TD
    A["Access Request"] --> B["Evaluate Applicable Policies"]
    B --> C{"Applicable Deny?"}
    C -->|Yes| D["Access Denied"]
    C -->|No| E{"Applicable Allow Permission?"}
    E -->|Yes| F["Access Granted"]
    E -->|No| D
```

Deny policies are separate from role definitions.

They should be designed carefully because they can affect multiple identities and workloads across a resource hierarchy.

# 🗁 Basic Roles vs Predefined Roles vs Custom Roles

| Feature | Basic | Predefined | Custom |
|---|---|---|---|
| Maintained by | Google | Google | Customer |
| Permission scope | Broad | Service-oriented | Requirement-oriented |
| Flexibility | Low | Medium | High |
| Permission selection | Fixed | Fixed by Google | Selected by administrator |
| Typical use | Broad administrative access | Standard service access | Specialized access requirements |
| Recommended for least privilege | Generally no | Often yes | Yes, when properly designed |

# 🗁 Viewing Role Definitions

List predefined roles:

```bash
gcloud iam roles list
```

Inspect a predefined role:

```bash
gcloud iam roles describe roles/storage.objectViewer
```

You can also inspect roles in the Google Cloud IAM documentation.

Review the permissions included in a role before granting it.

# 🗁 Viewing Project IAM Policies

Retrieve the IAM policy for a project:

```bash
gcloud projects get-iam-policy PROJECT_ID
```

The output contains policy bindings and their associated principals.

To inspect a specific role binding, review the returned `bindings` entries.

# 🗁 Removing an IAM Role Binding

Remove a project-level role binding:

```bash
gcloud projects remove-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="roles/compute.viewer"
```

Removing a binding does not delete the role itself.

The principal may still have the same permissions through another binding, group membership, inherited policy, or another applicable authorization mechanism.

# 🗁 Role Administration vs Role Usage

There is an important distinction between granting someone a role and allowing someone to administer that role.

For example:

* A developer may receive a Compute Engine role to manage instances.
* An administrator may receive permissions to grant IAM roles.
* A service account may receive storage permissions to read application files.
* A deployment identity may need permission to attach a service account to a workload.

Do not assume that a principal receiving a service role can also assign that role to other principals.

IAM policy administration requires separate permissions.

# 🗁 Troubleshooting IAM Role Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Permission denied | Required permission missing | Inspect role permissions and policy bindings |
| User cannot access resource | Incorrect principal or missing binding | Verify identity and role assignment |
| Role assignment fails | Missing IAM policy administration permission | Grant the appropriate administrative permission |
| Custom role creation fails | Invalid or unsupported permission | Verify custom role eligibility |
| Custom role update fails | Invalid role definition | Validate YAML and role permissions |
| Access remains after removing a binding | Another binding or inherited role exists | Inspect all applicable policies and group memberships |
| Service account cannot access a bucket | Role assigned at incorrect scope | Verify bucket-level or project-level access |
| Conditional role does not work | Condition evaluates to false | Inspect CEL expression and request context |
| Role appears unavailable | Role is not applicable to the target resource | Check supported roles for the service |
| Access is unexpectedly denied | Applicable deny policy | Inspect deny policies and conditions |

# 🗁 Security Best Practices

* Apply least-privilege access.
* Prefer predefined roles over broad basic roles.
* Use custom roles when predefined roles are too permissive.
* Assign roles at the narrowest practical resource scope.
* Use groups for human-user access management.
* Separate human identities from workload identities.
* Avoid granting Owner and Editor roles unnecessarily.
* Review custom role permissions regularly.
* Audit IAM policy changes.
* Use IAM Conditions for supported temporary or context-dependent access.
* Understand inherited permissions before modifying policies.
* Use deny policies where organization-wide restrictions are required.
* Separate role administration from ordinary resource administration.
* Review service account permissions independently.
* Remove obsolete bindings and unused custom roles.

# 🗁 Practical Lab: Create and Assign a Custom IAM Role

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Permissions to create custom roles.
* Permissions to manage project IAM policies.

**Step 1: Configure the project**

```bash
gcloud config set project PROJECT_ID
```

**Step 2: Create a role definition**

Create a file named `storage-auditor.yaml`:

```yaml
title: Storage Auditor
description: Read-only access to selected Cloud Storage resources
stage: GA
includedPermissions:
  - storage.buckets.get
  - storage.buckets.list
  - storage.objects.get
  - storage.objects.list
```

**Step 3: Create the custom role**

```bash
gcloud iam roles create storageAuditor \
  --project=PROJECT_ID \
  --file=storage-auditor.yaml
```

**Step 4: Inspect the role**

```bash
gcloud iam roles describe storageAuditor \
  --project=PROJECT_ID
```

**Step 5: Assign the role**

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="projects/PROJECT_ID/roles/storageAuditor"
```

**Step 6: Review the project IAM policy**

```bash
gcloud projects get-iam-policy PROJECT_ID
```

**Step 7: Remove the role binding**

```bash
gcloud projects remove-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="projects/PROJECT_ID/roles/storageAuditor"
```

**Step 8: Delete the custom role**

```bash
gcloud iam roles delete storageAuditor \
  --project=PROJECT_ID
```

# 🗁 Knowledge Check

1. What is a Google Cloud IAM role?
2. What is the difference between a role and a permission?
3. What is an IAM policy binding?
4. What are the three main categories of IAM roles?
5. What permissions do the basic Viewer, Editor, and Owner roles generally provide?
6. Why should basic roles be used cautiously?
7. What is a predefined IAM role?
8. What is a custom IAM role?
9. Where can custom roles be created?
10. What is the difference between organization-level and project-level custom roles?
11. How do you create a custom role using YAML?
12. How do you update a custom role?
13. How do you assign a role to a user?
14. How do you assign a role to a service account?
15. What is resource-level IAM?
16. How does IAM policy inheritance work?
17. What are IAM Conditions?
18. What is Common Expression Language?
19. What is an IAM deny policy?
20. Can a principal receive permissions through multiple IAM bindings?
21. What is the difference between role administration and role usage?
22. Why should roles be assigned at the narrowest practical scope?
23. How do you inspect the permissions included in a predefined role?
24. How do you troubleshoot an unexpected permission-denied error?

# 🗁 Official Documentation

* [IAM Overview](https://cloud.google.com/iam/docs/overview)
* [Understanding Roles](https://cloud.google.com/iam/docs/roles-overview)
* [Basic and Predefined Roles](https://cloud.google.com/iam/docs/understanding-roles)
* [Custom Roles](https://cloud.google.com/iam/docs/creating-custom-roles)
* [Managing Custom Roles](https://cloud.google.com/iam/docs/creating-custom-roles)
* [Granting and Revoking IAM Roles](https://cloud.google.com/iam/docs/granting-changing-revoking-access)
* [IAM Policy Inheritance](https://cloud.google.com/iam/docs/resource-hierarchy-access-control)
* [IAM Conditions](https://cloud.google.com/iam/docs/conditions-overview)
* [IAM Deny Policies](https://cloud.google.com/iam/docs/deny-overview)
* [IAM Best Practices](https://cloud.google.com/iam/docs/using-iam-securely)
