# Google Cloud Projects

A **Google Cloud project** is the fundamental organizational unit for creating, enabling, managing, and controlling access to Google Cloud resources. Almost every Google Cloud service operates within a project.

Projects provide boundaries for resource organization, IAM permissions, API enablement, quotas, billing association, and operational management.

Understanding projects is essential before deploying virtual machines, configuring networks, creating databases, or using managed services.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain the purpose of Google Cloud projects.
* Distinguish between project ID, project number, and project name.
* Understand the Google Cloud resource hierarchy.
* Create and manage projects using the Cloud Console and `gcloud`.
* Associate projects with billing accounts.
* Enable and disable Google Cloud APIs.
* Understand project-level IAM, quotas, and lifecycle management.
* Apply project organization best practices.

# 🗁 What Is a Google Cloud Project?

A Google Cloud project is a logical container that groups related cloud resources and provides a management boundary.

For example, a web application might use one project to manage:

* Compute Engine virtual machines.
* Cloud Storage buckets.
* Cloud SQL databases.
* Virtual Private Cloud networks.
* Cloud Run services.
* IAM policies.
* Enabled APIs.
* Monitoring and logging configurations.

A project helps administrators manage these resources together.

**Example project structure:**

```text
E-Commerce Platform
│
├── Project: ecommerce-development
│   ├── Compute Engine
│   ├── Cloud Storage
│   ├── Cloud SQL
│   └── VPC Network
│
├── Project: ecommerce-staging
│   ├── Compute Engine
│   ├── Cloud Storage
│   ├── Cloud SQL
│   └── VPC Network
│
└── Project: ecommerce-production
    ├── Compute Engine
    ├── Cloud Storage
    ├── Cloud SQL
    └── VPC Network
```

Separating environments into projects helps isolate resources, permissions, quotas, and operational responsibilities.

# 🗁 Project Identifiers

Every Google Cloud project has three important identifiers:

| Identifier | Description | Mutable |
|---|---|---|
| Project name | Human-readable display name | Yes |
| Project ID | Globally unique identifier | No |
| Project number | Google-assigned numeric identifier | No |

Consider the following example:

```text
Project Name: E-Commerce Production
Project ID: ecommerce-production-2026
Project Number: 123456789012
```

**Project name**

* Used as a human-readable label.
* Does not need to be globally unique.
* Can be changed after project creation.
* Helps administrators identify projects.

**Project ID**

* Used in commands, APIs, configuration, and resource references.
* Must be globally unique across Google Cloud.
* Is selected during project creation.
* Cannot be changed after the project is created.
* Must follow Google's project ID validation rules.

**Project number**

* Assigned automatically by Google Cloud.
* Is a numeric identifier.
* Cannot be changed.
* Is commonly used internally by Google Cloud services and APIs.

# 🗁 Project ID Naming Considerations

A good project ID should be descriptive, consistent, and easy to recognize.

Recommended naming patterns:

```text
<organization>-<application>-<environment>
```

Examples:

```text
acme-api-development
acme-api-staging
acme-api-production

company-payment-dev
company-payment-prod

myapp-development
myapp-production
```

Avoid:

* Generic identifiers such as `project1`.
* Personal information.
* Unnecessary abbreviations.
* Environment names that are difficult to distinguish.
* IDs that might expose sensitive business information.

Because project IDs cannot be changed, choose them carefully.

# 🗁 Google Cloud Resource Hierarchy

Google Cloud uses a resource hierarchy to organize resources and apply centralized administration.

The primary hierarchy is:

```text
Organization
    │
    ▼
Folders
    │
    ▼
Projects
    │
    ▼
Resources
```

Each level provides an organizational or administrative boundary.

**Organization**

The organization node represents a company or institution.

It is commonly associated with Google Workspace or Cloud Identity.

An organization can contain folders and projects.

**Folders**

Folders group related projects and can contain nested folders.

They are useful for organizing departments, teams, applications, or environments.

**Projects**

Projects contain Google Cloud resources and provide project-level configuration, IAM, APIs, quotas, and billing association.

**Resources**

Resources are the actual cloud services and components deployed within projects.

Examples include:

* Virtual machines.
* Storage buckets.
* Database instances.
* VPC networks.
* Cloud Run services.
* Kubernetes clusters.

# 🗁 Resource Hierarchy Example

```mermaid
flowchart TD
    A["Organization: example.com"]
    A --> B["Folder: Engineering"]
    A --> C["Folder: Finance"]

    B --> D["Project: API Development"]
    B --> E["Project: API Production"]

    C --> F["Project: Finance Application"]

    D --> G["Compute Engine"]
    D --> H["Cloud Storage"]

    E --> I["Cloud Run"]
    E --> J["Cloud SQL"]

    F --> K["BigQuery"]
    F --> L["Cloud Storage"]
```

Folders are optional. Projects can exist directly under an organization without being placed inside a folder.

Projects can also exist without an organization, depending on the account and administrative setup.

# 🗁 Project and Billing Relationship

Google Cloud billing accounts are separate from projects.

A project can be linked to a billing account to pay for its billable resource usage.

```mermaid
flowchart TD
    A["Billing Account"]
    B["Project: Development"]
    C["Project: Staging"]
    D["Project: Production"]

    A --> B
    A --> C
    A --> D

    B --> E["Development Resources"]
    C --> F["Staging Resources"]
    D --> G["Production Resources"]
```

Important points:

* A billing account can be linked to multiple projects.
* A project is associated with one billing account at a time.
* Billing permissions and project permissions are separate.
* Billing account access does not automatically grant access to project resources.
* Disabling billing can affect services that require an active billing account.

Some services and features have free usage allowances, but their availability and conditions depend on the product and account configuration.

# 🗁 Creating a Google Cloud Project

Projects can be created using the Google Cloud Console or the Google Cloud CLI.

# 🗁 Creating a Project Using Google Cloud Console

Follow these steps:

1. Open the [Google Cloud Console](https://console.cloud.google.com/).
2. Sign in with your Google account.
3. Open the project selector.
4. Select **New Project**.
5. Enter a project name.
6. Select an organization or location if applicable.
7. Select a parent folder if required.
8. Review the project ID.
9. Select **Create**.

After creation, the project becomes available in the project selector.

<escape>![Google Cloud project creation interface]</escape>

# 🗁 Creating a Project Using Google Cloud CLI

The `gcloud` command-line tool can create and manage Google Cloud projects.

Create a project:

```bash
gcloud projects create ecommerce-development \
  --name="E-Commerce Development"
```

Specify an organization:

```bash
gcloud projects create ecommerce-development \
  --name="E-Commerce Development" \
  --organization=123456789012
```

Create a project inside a folder:

```bash
gcloud projects create ecommerce-development \
  --name="E-Commerce Development" \
  --folder=987654321098
```

The organization and folder flags are alternatives because a project has one direct parent in the resource hierarchy.

Verify project creation:

```bash
gcloud projects describe ecommerce-development
```

List accessible projects:

```bash
gcloud projects list
```

# 🗁 Selecting the Active Project

The Google Cloud CLI supports project selection through its configuration system.

Set the active project:

```bash
gcloud config set project ecommerce-development
```

Display the active project:

```bash
gcloud config get-value project
```

Display the current configuration:

```bash
gcloud config list
```

You can also specify a project directly in an individual command:

```bash
gcloud compute instances list \
  --project=ecommerce-development
```

This is useful when working with multiple projects.

# 🗁 Understanding Billing Configuration

Creating a project does not automatically mean it has a billing account linked to it.

To use many billable services, associate the project with an active billing account.

List accessible billing accounts:

```bash
gcloud billing accounts list
```

Link a project to a billing account:

```bash
gcloud billing projects link ecommerce-development \
  --billing-account=000000-000000-000000
```

Check the project's billing configuration:

```bash
gcloud billing projects describe ecommerce-development
```

The billing account ID in these examples is a placeholder. Use an actual billing account ID to execute the command.

To link a project, the authenticated identity must have the required project and billing permissions.

# 🗁 Enabling Google Cloud APIs

Google Cloud services expose functionality through APIs.

A project generally needs the relevant API enabled before you can use the corresponding service.

For example:

* Compute Engine API: `compute.googleapis.com`
* Cloud Storage API: `storage.googleapis.com`
* Cloud SQL Admin API: `sqladmin.googleapis.com`
* Kubernetes Engine API: `container.googleapis.com`
* Cloud Run API: `run.googleapis.com`

List enabled APIs:

```bash
gcloud services list \
  --enabled \
  --project=ecommerce-development
```

Enable the Compute Engine API:

```bash
gcloud services enable compute.googleapis.com \
  --project=ecommerce-development
```

Enable multiple APIs:

```bash
gcloud services enable \
  compute.googleapis.com \
  storage.googleapis.com \
  sqladmin.googleapis.com \
  --project=ecommerce-development
```

List available services:

```bash
gcloud services list \
  --available \
  --project=ecommerce-development
```

API enablement may require the Service Usage API and appropriate IAM permissions.

# 🗁 Project IAM and Access Control

Identity and Access Management (IAM) controls who can perform actions within a project.

A project IAM policy binds principals to roles.

A principal can be:

* A Google account.
* A Google Group.
* A service account.
* A federated identity.
* Another supported identity.

A role defines a collection of permissions.

Common project-level roles include:

| Role | Purpose |
|---|---|
| Project Viewer | View project resources and metadata |
| Project Editor | Modify many project resources |
| Project Owner | Broad project administration and access management |
| Service Usage Admin | Enable and disable APIs |
| Browser | Browse the resource hierarchy and view project metadata |

Prefer predefined or custom roles with the minimum required permissions rather than granting broad access unnecessarily.

View project IAM policy:

```bash
gcloud projects get-iam-policy ecommerce-development
```

Add a project-level IAM binding:

```bash
gcloud projects add-iam-policy-binding ecommerce-development \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

Remove an IAM binding:

```bash
gcloud projects remove-iam-policy-binding ecommerce-development \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

IAM policies can be inherited from organization and folder ancestors. Effective access may also be affected by other policy mechanisms.

# 🗁 Project Quotas and Limits

Google Cloud applies quotas and limits to help manage service consumption and protect infrastructure.

Quotas may control:

* Number of virtual machine instances.
* CPU and GPU allocation.
* API requests.
* Storage operations.
* Network resources.
* Database instances.
* Concurrent service operations.

Some quotas are project-specific, while others are regional or service-specific.

View available quota information in the Cloud Console:

1. Open the Google Cloud Console.
2. Select the target project.
3. Navigate to **IAM & Admin** or the relevant service's quota page.
4. Open **Quotas & System Limits**.
5. Filter by service, region, or quota name.

You can also inspect quota information using service-specific APIs and commands.

When an application reaches a quota, requests may fail even when the project has sufficient billing capacity.

Quota increases can be requested for eligible quotas.

# 🗁 Project Lifecycle

A project moves through different states during its lifetime.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Active
    Active --> PendingDeletion
    PendingDeletion --> Active: Recover project
    PendingDeletion --> Deleted: Deletion completes
    Deleted --> [*]
```

**Created**

The project has been created and can be configured.

**Active**

The project is available for normal resource management and service operations.

**Pending deletion**

A deletion request has been submitted. The project enters a recovery period before permanent deletion.

**Deleted**

The project has been permanently deleted and cannot be restored through normal project recovery.

Google Cloud generally provides a 30-day recovery period for project deletion. The exact behavior and recovery eligibility should be checked against current Google Cloud documentation.

# 🗁 Viewing Project Information

Describe a project:

```bash
gcloud projects describe ecommerce-development
```

List projects:

```bash
gcloud projects list
```

Get a project's project ID:

```bash
gcloud projects describe ecommerce-development \
  --format="value(projectId)"
```

Get a project's project number:

```bash
gcloud projects describe ecommerce-development \
  --format="value(projectNumber)"
```

Get its lifecycle state:

```bash
gcloud projects describe ecommerce-development \
  --format="value(lifecycleState)"
```

Display selected project information:

```bash
gcloud projects describe ecommerce-development \
  --format="yaml(projectId,name,projectNumber,lifecycleState)"
```

# 🗁 Deleting a Project

Projects can be deleted through the Cloud Console or CLI.

Delete a project:

```bash
gcloud projects delete ecommerce-development
```

The deletion process affects resources associated with the project.

Before deleting a project:

* Confirm that the project is no longer required.
* Back up important data.
* Check application dependencies.
* Review service accounts and IAM policies.
* Identify resources that may need migration.
* Verify billing and operational implications.
* Coordinate with project owners and stakeholders.

A project deletion request generally starts a recovery period. During that period, an eligible project can be restored.

Undelete a project:

```bash
gcloud projects undelete ecommerce-development
```

Project deletion should be treated as a controlled administrative operation.

# 🗁 Managing Multiple Environments

A common cloud architecture uses separate projects for development, staging, and production.

```mermaid
flowchart TD
    A["Organization"]
    A --> B["Folder: Applications"]

    B --> C["Project: Development"]
    B --> D["Project: Staging"]
    B --> E["Project: Production"]

    C --> F["Development Services"]
    D --> G["Testing Services"]
    E --> H["Production Services"]
```

**Development project**

Used by developers to build and experiment with application features.

**Staging project**

Used for integration testing, acceptance testing, and pre-production validation.

**Production project**

Hosts live application workloads and production data.

Advantages of environment separation:

* Reduces accidental production changes.
* Provides independent IAM policies.
* Separates resource quotas.
* Improves billing visibility.
* Supports independent deployment workflows.
* Simplifies auditing and governance.

For larger organizations, folders can organize projects by department, business unit, or application.

# 🗁 Project Organization Best Practices

**Use consistent naming conventions**

Create predictable project IDs based on application, environment, and organizational requirements.

**Separate environments**

Use different projects for development, testing, staging, and production when appropriate.

**Apply least-privilege IAM**

Grant users and workloads only the permissions required for their responsibilities.

**Organize projects with folders**

Use folders to establish administrative boundaries for teams, departments, or environments.

**Monitor billing**

Use budgets, alerts, labels, and cost reports to understand cloud spending.

**Control API enablement**

Enable only the APIs required by the project.

**Monitor quotas**

Review quota consumption before deploying resource-intensive workloads.

**Protect production projects**

Use stricter IAM controls, deployment approvals, logging, and operational monitoring.

**Document ownership**

Record project purpose, owner, environment, billing contact, and operational responsibilities.

**Avoid unnecessary project proliferation**

Create projects when they provide meaningful isolation, governance, or operational benefits.

# 🗁 Practical Lab: Create and Configure a Project

In this lab, you will create a Google Cloud project and configure its basic settings.

**Requirements**

* A Google account.
* Access to Google Cloud.
* Google Cloud CLI installed.
* Permission to create projects.
* An active billing account if required by the services you intend to use.

**Step 1: Authenticate**

```bash
gcloud auth login
```

**Step 2: Create a project**

```bash
gcloud projects create hands-on-notes-dev \
  --name="Hands-on Notes Development"
```

**Step 3: Select the project**

```bash
gcloud config set project hands-on-notes-dev
```

**Step 4: Verify the project**

```bash
gcloud projects describe hands-on-notes-dev
```

**Step 5: Link billing**

```bash
gcloud billing accounts list
```

After identifying an accessible billing account:

```bash
gcloud billing projects link hands-on-notes-dev \
  --billing-account=YOUR_BILLING_ACCOUNT_ID
```

**Step 6: Enable Compute Engine API**

```bash
gcloud services enable compute.googleapis.com
```

**Step 7: Verify enabled APIs**

```bash
gcloud services list --enabled
```

**Step 8: Review the project IAM policy**

```bash
gcloud projects get-iam-policy hands-on-notes-dev
```

**Expected Result**

You should have:

* A newly created Google Cloud project.
* A configured active project in your CLI.
* A billing account linked if required.
* Compute Engine API enabled.
* The ability to inspect project IAM configuration.

# 🗁 Troubleshooting Common Project Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| Project creation denied | Insufficient permissions | Request project creation permissions |
| Project ID already exists | IDs must be globally unique | Choose another project ID |
| Billing account not found | Incorrect ID or insufficient access | Verify billing account access |
| API enablement denied | Missing Service Usage permissions | Request the required IAM role |
| API requests fail | Required API is disabled | Enable the relevant API |
| Resource creation denied | Missing service-specific permissions | Review project and inherited IAM policies |
| Quota exceeded | Service quota reached | Review usage and request an increase |
| Project not found | Incorrect ID or insufficient visibility | Verify the ID and access permissions |

# 🗁 Knowledge Check

1. What is the purpose of a Google Cloud project?
2. What is the difference between a project name and project ID?
3. Which identifier is assigned automatically by Google Cloud?
4. Can a project ID be changed after creation?
5. What is the correct Google Cloud resource hierarchy?
6. Can a billing account be associated with multiple projects?
7. Why must APIs be enabled before using many Google Cloud services?
8. What is the purpose of project-level IAM?
9. How do quotas differ from billing limits?
10. Why should production resources be separated from development resources?

# 🗁 Official Documentation

* [Google Cloud Projects](https://cloud.google.com/resource-manager/docs/creating-managing-projects)
* [Google Cloud Resource Hierarchy](https://cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy)
* [Google Cloud CLI Project Commands](https://cloud.google.com/sdk/gcloud/reference/projects)
* [Google Cloud Billing](https://cloud.google.com/billing/docs)
* [Google Cloud IAM](https://cloud.google.com/iam/docs/overview)
* [Service Usage API](https://cloud.google.com/service-usage/docs/overview)
* [Google Cloud Quotas](https://cloud.google.com/docs/quotas)
