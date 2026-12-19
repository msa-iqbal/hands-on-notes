# Google Cloud Organizations

A **Google Cloud organization** is the top-level resource in the Google Cloud resource hierarchy. It represents a company, institution, or other organizational entity and provides centralized management of cloud resources.

Organizations allow administrators to manage projects, folders, identities, permissions, security policies, and governance across an entire Google Cloud environment.

For organizations managing multiple applications, teams, and environments, the organization resource provides a consistent administrative foundation.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain the purpose of a Google Cloud organization.
* Understand how organizations relate to Google Workspace and Cloud Identity.
* Identify the components of the Google Cloud resource hierarchy.
* Understand organization-level IAM and policy inheritance.
* Distinguish organization administrators from project administrators.
* Explore organization management using the Cloud Console and CLI.
* Apply organizational governance and security best practices.

# 🗁 What Is a Google Cloud Organization?

A Google Cloud organization is a resource that represents an entire business or institution within Google Cloud.

It provides a central point for managing cloud resources and enforcing policies.

An organization can contain:

* Folders.
* Projects.
* Cloud resources indirectly through projects.
* Organization-level IAM policies.
* Organization policies.
* Centralized administrative configurations.

For example, a company might organize its cloud infrastructure like this:

```text
Organization: example.com
│
├── Folder: Engineering
│   ├── Project: API Development
│   ├── Project: API Staging
│   └── Project: API Production
│
├── Folder: Finance
│   ├── Project: Finance Application
│   └── Project: Analytics
│
└── Folder: IT Operations
    ├── Project: Monitoring
    └── Project: Security
```

The organization provides a shared administrative boundary for these resources.

# 🗁 Requirements for an Organization Resource

A Google Cloud organization resource is generally created automatically when an eligible Google Workspace or Cloud Identity account is associated with a Google Cloud environment.

The organization is associated with the identity domain.

For example:

```text
Organization Domain: example.com
Organization Name: Example Corporation
Organization ID: 123456789012
```

The organization ID is a unique numeric identifier assigned by Google Cloud.

An organization resource is not automatically available to every personal Google account.

**Google Workspace**

Google Workspace provides organizational identity and productivity services, including managed users and groups.

**Cloud Identity**

Cloud Identity provides identity management capabilities for organizations without requiring the full Google Workspace productivity suite.

Both can establish the organizational identity foundation used by Google Cloud.

# 🗁 Organization Resource Hierarchy

The organization resource is the root of the Google Cloud resource hierarchy.

The hierarchy consists of:

1. Organization.
2. Folders.
3. Projects.
4. Resources.

```mermaid
flowchart TD
    A["Organization"]
    A --> B["Folder: Engineering"]
    A --> C["Folder: Finance"]

    B --> D["Folder: Development"]
    B --> E["Folder: Production"]

    D --> F["Project: API Development"]
    E --> G["Project: API Production"]

    C --> H["Project: Finance Application"]

    F --> I["Compute Engine"]
    F --> J["Cloud Storage"]

    G --> K["Cloud Run"]
    G --> L["Cloud SQL"]

    H --> M["BigQuery"]
```

Folders are optional and can contain nested folders.

Projects can be created directly under an organization or inside a folder.

Resources are created within projects according to the requirements of individual Google Cloud services.

# 🗁 Organization, Folder, and Project Differences

| Feature | Organization | Folder | Project |
|---|---|---|---|
| Purpose | Represents the business or institution | Groups related projects and folders | Contains cloud resources |
| Position | Root resource | Between organization and project | Below organization or folder |
| IAM policies | Supported | Supported | Supported |
| Organization policies | Can define organization-wide policies | Can define inherited or overridden policies | Can define applicable project-level policies |
| Billing association | Not a billing account | No direct billing association | Can be linked to a billing account |
| Typical owner | Organization administrators | Department administrators | Application or project administrators |

Each resource level provides a different scope for administration.

# 🗁 Organization Administrators

Organization administrators manage the overall Google Cloud environment.

Their responsibilities may include:

* Managing organization-level IAM.
* Creating and managing folders.
* Controlling project creation.
* Defining organization policies.
* Establishing security requirements.
* Managing administrative delegation.
* Coordinating governance and compliance.

Organization administration should be separated from everyday application development.

A developer who only needs access to one application should not automatically receive organization-wide administrative privileges.

# 🗁 Organization IAM

Google Cloud Identity and Access Management (IAM) controls access to organization resources.

IAM uses three major concepts:

* **Principal:** The identity receiving access.
* **Role:** A collection of permissions.
* **Policy binding:** Connects a principal to a role at a particular resource scope.

Example:

```text
Principal:
  user:admin@example.com

Role:
  roles/resourcemanager.organizationAdmin

Resource:
  Organization
```

This binding grants the principal the permissions included in the organization administrator role at the organization scope.

# 🗁 Common Organization-Level Roles

| Role | Purpose |
|---|---|
| Organization Administrator | Administers organization-level access and policies |
| Organization Viewer | Views organization resources and metadata |
| Folder Admin | Manages folders |
| Project Creator | Creates projects under permitted parent resources |
| Billing Account Administrator | Manages billing account administration |
| Organization Policy Administrator | Manages organization policies |

The exact permissions of a role should be reviewed in the current IAM documentation before assigning it.

Some roles manage resources at a particular hierarchy level, while billing roles operate on billing account resources.

# 🗁 IAM Policy Inheritance

Google Cloud IAM policies can be inherited from parent resources.

A principal granted a role at the organization level can receive applicable permissions on descendant folders, projects, and resources.

```mermaid
flowchart TD
    A["Organization IAM Policy"]
    A --> B["Engineering Folder"]
    A --> C["Finance Folder"]

    B --> D["Development Project"]
    B --> E["Production Project"]

    C --> F["Finance Project"]

    D --> G["Cloud Resources"]
    E --> H["Cloud Resources"]
    F --> I["Cloud Resources"]
```

For example, granting a principal a suitable viewer role at the organization level can provide inherited viewing permissions across descendant resources.

Important considerations:

* Parent IAM permissions can apply to descendants.
* Child resources can have additional IAM bindings.
* Access from multiple applicable bindings is evaluated together.
* IAM deny policies and other security controls can restrict effective access.
* Removing a parent binding can remove the inherited access it provided.

IAM inheritance simplifies centralized administration but must be designed carefully.

# 🗁 Organization Policies

Organization Policy Service allows administrators to enforce centralized constraints across an organization's cloud resources.

These policies help establish consistent security and operational requirements.

Examples include:

* Restricting resource locations.
* Controlling public IP address usage.
* Restricting allowed resource types.
* Enforcing security-related configuration requirements.
* Controlling service account key creation.
* Restricting external sharing in supported services.

Organization policies are different from IAM policies.

| IAM Policy | Organization Policy |
|---|---|
| Controls who can perform actions | Controls which configurations or operations are allowed |
| Grants or restricts permissions | Enforces organizational constraints |
| Uses principals and roles | Uses constraints and policy rules |
| Controls access | Controls resource configuration and behavior |

Example:

```text
Organization:
  example.com

Constraint:
  Restrict resource locations

Policy:
  Allow selected approved locations
```

This helps prevent teams from creating resources in locations outside organizational requirements.

# 🗁 Policy Inheritance and Overrides

Organization policies can be defined at different levels of the resource hierarchy.

A policy defined at an organization level can apply to descendant folders and projects.

A child resource can define its own policy behavior where the constraint supports inheritance and overriding.

```mermaid
flowchart TD
    A["Organization Policy"]
    A --> B["Engineering Folder"]
    A --> C["Finance Folder"]

    B --> D["Development Project"]
    B --> E["Production Project"]

    C --> F["Finance Project"]

    D --> G["Inherited Policy"]
    E --> H["Inherited Policy"]
    F --> I["Inherited Policy"]
```

The effective policy depends on the constraint type, inheritance behavior, and policies configured at each level.

Administrators should review the effective policy rather than assuming that a local configuration completely replaces its ancestors.

# 🗁 Creating and Managing Folders

Folders organize projects into logical groups.

For example:

```text
Organization
│
├── Engineering
│   ├── Development
│   └── Production
│
├── Finance
│
└── Operations
```

Folders can be created through the Google Cloud Console or the Resource Manager API.

Using the Cloud Console:

1. Open the Google Cloud Console.
2. Select the organization.
3. Navigate to **IAM & Admin**.
4. Open **Manage Resources**.
5. Select the organization or parent folder.
6. Select **Create Folder**.
7. Enter the folder name.
8. Confirm creation.

Using the Google Cloud CLI, first inspect available folder commands:

```bash
gcloud resource-manager folders --help
```

Create a folder:

```bash
gcloud resource-manager folders create \
  --display-name="Engineering" \
  --organization=123456789012
```

Create a nested folder:

```bash
gcloud resource-manager folders create \
  --display-name="Development" \
  --folder=987654321098
```

The organization and folder IDs shown above are illustrative placeholders.

# 🗁 Viewing Organization Information

Google Cloud CLI provides commands for inspecting organization resources.

List organizations accessible to the authenticated identity:

```bash
gcloud organizations list
```

Describe an organization:

```bash
gcloud organizations describe 123456789012
```

List folders:

```bash
gcloud resource-manager folders list \
  --organization=123456789012
```

List projects:

```bash
gcloud projects list
```

The results depend on the permissions of the authenticated identity.

# 🗁 Managing Organization IAM Policies

View an organization IAM policy:

```bash
gcloud organizations get-iam-policy 123456789012
```

Add an organization-level IAM binding:

```bash
gcloud organizations add-iam-policy-binding 123456789012 \
  --member="user:admin@example.com" \
  --role="roles/resourcemanager.organizationViewer"
```

Remove an organization-level IAM binding:

```bash
gcloud organizations remove-iam-policy-binding 123456789012 \
  --member="user:admin@example.com" \
  --role="roles/resourcemanager.organizationViewer"
```

These commands require suitable organization-level permissions.

Before modifying an organization policy, inspect the existing configuration and confirm that the change will not unintentionally affect production workloads.

# 🗁 Organization Policy Management

Organization policies can be managed through the Cloud Console, Google Cloud CLI, and Resource Manager APIs.

The exact command syntax depends on the policy operation and constraint.

A typical policy workflow is:

1. Identify the relevant organization policy constraint.
2. Review its default behavior.
3. Define the intended organizational rule.
4. Apply the policy at the appropriate hierarchy level.
5. Inspect the effective policy.
6. Test affected workloads.
7. Monitor policy violations and operational impact.

For example, an administrator may restrict resource locations to approved regions to meet regulatory or operational requirements.

Do not apply restrictive policies without checking their effect on existing resources and deployment workflows.

# 🗁 Organization and Billing Administration

An organization and a billing account are separate Google Cloud resources.

An organization can contain many projects, and those projects can be associated with one or more billing accounts according to the organization's financial structure.

```mermaid
flowchart TD
    A["Organization"]
    A --> B["Engineering Folder"]
    A --> C["Finance Folder"]

    B --> D["Development Project"]
    B --> E["Production Project"]
    C --> F["Finance Project"]

    G["Billing Account A"]
    H["Billing Account B"]

    G --> D
    G --> E
    H --> F
```

Billing administration includes:

* Managing billing account access.
* Linking projects to billing accounts.
* Monitoring cloud expenditure.
* Creating budgets and alerts.
* Reviewing billing reports.
* Managing payment and invoicing configurations.

Organization administrators do not automatically receive every billing permission. Billing access must be managed through the appropriate billing IAM policies.

# 🗁 Security Best Practices

**Use centralized identity management**

Manage workforce identities through Google Workspace or Cloud Identity.

**Apply least privilege**

Grant organization-level roles only to trusted administrators who require broad access.

**Delegate administration**

Use folders and project-level permissions to give teams appropriate responsibilities without granting unnecessary organization-wide access.

**Use organization policies**

Enforce security and governance requirements consistently.

**Separate billing responsibilities**

Avoid granting billing account administration to every project administrator.

**Protect administrative identities**

Use strong authentication and appropriate identity security controls.

**Audit IAM changes**

Review administrative access and policy modifications regularly.

**Monitor organization activity**

Use Cloud Audit Logs and appropriate monitoring services to track administrative operations.

**Control project creation**

Establish clear rules about who can create projects and where they should be placed.

**Document governance standards**

Maintain documentation covering folder structures, project naming, access requirements, and policy expectations.

# 🗁 Practical Lab: Explore an Organization

This lab focuses on inspecting an existing organization and understanding its resource hierarchy.

**Requirements**

* Access to a Google Cloud organization.
* An authenticated Google Cloud CLI session.
* Permission to view organization and folder resources.

**Step 1: Authenticate**

```bash
gcloud auth login
```

**Step 2: List organizations**

```bash
gcloud organizations list
```

**Step 3: Inspect the organization**

```bash
gcloud organizations describe ORGANIZATION_ID
```

**Step 4: List organization folders**

```bash
gcloud resource-manager folders list \
  --organization=ORGANIZATION_ID
```

**Step 5: List accessible projects**

```bash
gcloud projects list
```

**Step 6: Inspect organization IAM**

```bash
gcloud organizations get-iam-policy ORGANIZATION_ID
```

**Step 7: Review the hierarchy**

Use the Google Cloud Console's **Manage Resources** page to inspect the organization, folders, and projects.

**Expected Result**

You should understand:

* Whether an organization resource is available.
* Which folders exist.
* Which projects are accessible.
* How IAM policies are assigned at the organization level.
* How resources are arranged within the hierarchy.

# 🗁 Troubleshooting Common Organization Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| Organization not visible | Account is not associated with an organization | Verify the managed identity and organization association |
| Organization creation unavailable | Google Workspace or Cloud Identity setup is incomplete | Review identity-domain configuration |
| Folder creation denied | Missing folder creation permissions | Request the appropriate Resource Manager role |
| Project creation denied | Missing project creation permissions or restrictive policies | Review IAM and organization policies |
| IAM policy update denied | Insufficient organization-level permissions | Request the appropriate administrative role |
| Resource deployment blocked | Organization policy constraint | Inspect the effective organization policy |
| Billing access denied | Billing IAM permissions are missing | Request access on the billing account |
| Folder not visible | Insufficient visibility permissions | Review inherited and direct IAM permissions |

# 🗁 Knowledge Check

1. What is a Google Cloud organization?
2. What is the top-level resource in the Google Cloud resource hierarchy?
3. How is an organization commonly associated with Google Workspace?
4. What is the difference between an organization and a project?
5. Why are folders useful?
6. How does IAM policy inheritance work?
7. What is the difference between IAM policies and organization policies?
8. Can an organization administrator automatically manage every billing account?
9. Why should project creation be controlled?
10. How can an organization enforce consistent security requirements?

# 🗁 Official Documentation

* [Google Cloud Resource Hierarchy](https://cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy)
* [Google Cloud Organizations](https://cloud.google.com/resource-manager/docs/creating-managing-organization)
* [Google Cloud Folders](https://cloud.google.com/resource-manager/docs/creating-managing-folders)
* [Google Cloud IAM Overview](https://cloud.google.com/iam/docs/overview)
* [IAM Policy Inheritance](https://cloud.google.com/iam/docs/resource-hierarchy-access-control)
* [Organization Policy Service](https://cloud.google.com/resource-manager/docs/organization-policy/overview)
* [Cloud Identity](https://cloud.google.com/identity)
* [Google Cloud Billing](https://cloud.google.com/billing/docs)
