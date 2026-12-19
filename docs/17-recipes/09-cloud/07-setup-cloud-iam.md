# Set Up Cloud IAM

Identity and Access Management (IAM) is the foundation of cloud security. It controls who can access cloud resources, which actions they can perform, and under what conditions access is granted.

Google Cloud IAM provides centralized authorization for users, groups, service accounts, and other identities.

This guide explains how to configure IAM in Google Cloud using the Google Cloud CLI and Console.

You will learn how to:

* Understand IAM principals, roles, and permissions.
* Grant and revoke project-level IAM access.
* Create custom IAM roles.
* Create service accounts for applications.
* Assign service account permissions.
* Use service account impersonation.
* Apply least-privilege access.
* Audit and troubleshoot IAM permissions.
* Manage IAM securely in production.

### 🖆 IAM Architecture

```mermaid
flowchart TD
    Principal["Principal<br/>User / Group / Service Account"]
    Policy["IAM Policy"]
    Binding["Role Binding"]
    Role["IAM Role"]
    Permissions["Permissions"]
    Resource["Cloud Resource"]

    Principal --> Binding
    Binding --> Role
    Role --> Permissions
    Policy --> Binding
    Permissions --> Resource
```

An IAM policy binds principals to roles on a resource. The permissions contained in those roles determine which operations the principals can perform.

# 🗁 Prerequisites

Prepare the following:

* An active Google Cloud project.
* Billing enabled if required by the services you use.
* Google Cloud CLI installed.
* An authenticated Google account.
* Permission to manage IAM policies and service accounts.

Authenticate:

```bash
gcloud auth login
```

Set the active project:

```bash
gcloud config set project YOUR_PROJECT_ID
```

Set a project variable:

```bash
export PROJECT_ID="YOUR_PROJECT_ID"
```

Verify the active project:

```bash
gcloud config get-value project
```

Enable the IAM API:

```bash
gcloud services enable iam.googleapis.com
```

Some IAM operations also require permissions from the Resource Manager or Service Usage APIs.

# 🗁 Understand IAM Fundamentals

### 🖆 Principal

A principal is an identity that can receive access to a resource.

Common principals include:

| Principal | Example |
|---|---|
| Google user | `user:developer@example.com` |
| Google group | `group:developers@example.com` |
| Service account | `serviceAccount:app-runtime@PROJECT_ID.iam.gserviceaccount.com` |
| Google Workspace domain | `domain:example.com` |
| All authenticated users | `allAuthenticatedUsers` |
| Everyone | `allUsers` |

Avoid granting access to broad principals such as `allUsers` unless public access is explicitly required.

### 🖆 Permission

A permission represents a specific operation on a resource.

Examples include:

* `compute.instances.get`
* `compute.instances.create`
* `storage.objects.get`
* `storage.objects.create`
* `iam.serviceAccounts.actAs`

Permissions are generally granted through roles rather than assigned individually in an IAM policy.

### 🖆 Role

A role is a collection of permissions.

Google Cloud provides several role types.

| Role type | Description |
|---|---|
| Basic roles | Broad Owner, Editor, and Viewer permissions |
| Predefined roles | Google-managed roles designed for specific services and responsibilities |
| Custom roles | User-defined collections of permissions |

### 🖆 IAM Policy

An IAM policy contains bindings between principals and roles.

A simplified policy structure looks like this:

```json
{
  "bindings": [
    {
      "role": "roles/viewer",
      "members": [
        "user:developer@example.com"
      ]
    }
  ]
}
```

This example grants the Viewer role to a user.

IAM policies can be attached to projects, folders, organizations, and supported individual resources.

### 🖆 IAM Inheritance

Permissions granted at higher levels in the resource hierarchy are inherited by descendant resources.

```mermaid
flowchart TD
    Organization["Organization"]
    Folder["Folder"]
    Project["Project"]
    Resource["Cloud Resource"]

    Organization --> Folder
    Folder --> Project
    Project --> Resource

    Organization -. "Inherited access" .-> Resource
    Folder -. "Inherited access" .-> Resource
    Project -. "Inherited access" .-> Resource
```

For example, a user granted a role at the project level can receive that role's permissions on supported resources inside the project.

A resource-level policy can grant additional permissions, but it does not automatically remove inherited permissions.

# 🗁 Inspect Existing IAM Policies

View the IAM policy for the active project:

```bash
gcloud projects get-iam-policy "$PROJECT_ID"
```

Export the policy as JSON:

```bash
gcloud projects get-iam-policy "$PROJECT_ID" \
  --format=json > iam-policy.json
```

Inspect IAM bindings:

```bash
gcloud projects get-iam-policy "$PROJECT_ID" \
  --format="table(bindings.role,bindings.members)"
```

Review existing permissions before making changes.

Avoid replacing an entire policy when a targeted binding update is sufficient.

# 🗁 Grant Project-Level IAM Roles

### 🖆 Grant Viewer Access

Grant a developer read-only access to the project:

```bash
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

The Viewer role is useful for users who need to inspect project resources without modifying them.

### 🖆 Grant Compute Instance Administrator Access

Grant access to manage Compute Engine instances:

```bash
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="user:developer@example.com" \
  --role="roles/compute.instanceAdmin.v1"
```

This role provides broad instance-management permissions. Additional permissions may be necessary for related operations such as attaching service accounts or managing disks and networks.

### 🖆 Grant Cloud Storage Access

Grant object-level read access through a project-level role:

```bash
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="user:developer@example.com" \
  --role="roles/storage.objectViewer"
```

For a production application, consider granting access at the individual bucket level instead of the entire project.

### 🖆 Verify the Binding

```bash
gcloud projects get-iam-policy "$PROJECT_ID" \
  --flatten="bindings[].members" \
  --filter="bindings.members:user:developer@example.com" \
  --format="table(bindings.role,bindings.members)"
```

Use the exact principal identifier when reviewing a binding.

# 🗁 Create and Manage IAM Groups

Google Groups can simplify access management when multiple people need the same permissions.

Instead of granting access individually, grant a role to a group.

For example:

```bash
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="group:developers@example.com" \
  --role="roles/viewer"
```

Manage group membership through Google Workspace or the relevant identity provider.

### 🖆 Recommended Group Structure

| Group | Responsibility | Example role |
|---|---|---|
| cloud-admins | Cloud administration | Carefully scoped administrative roles |
| developers | Application development | Service-specific development roles |
| operations | Infrastructure operations | Compute and monitoring roles |
| security-team | Security review | Security and audit read roles |
| billing-team | Billing management | Billing-specific roles |

Prefer role assignments to groups over individual user assignments for teams with shared responsibilities.

# 🗁 Create a Service Account

Service accounts represent non-human identities used by applications, workloads, and automation.

For example, a backend application might use a dedicated service account to access Cloud Storage.

Create a service account:

```bash
gcloud iam service-accounts create app-runtime \
  --display-name="Application Runtime Service Account" \
  --description="Identity used by the backend application"
```

Define its email:

```bash
export SERVICE_ACCOUNT="app-runtime@$PROJECT_ID.iam.gserviceaccount.com"
```

List service accounts:

```bash
gcloud iam service-accounts list
```

Describe the service account:

```bash
gcloud iam service-accounts describe "$SERVICE_ACCOUNT"
```

### 🖆 Service Account Naming

Use names that describe the workload or responsibility.

Examples:

* `app-runtime`
* `cloud-storage-worker`
* `deployment-runner`
* `monitoring-agent`
* `backup-service`

Avoid using a single highly privileged service account for unrelated applications.

# 🗁 Assign Roles to a Service Account

Grant a service account access to a resource by binding an appropriate role to its identity.

For example, grant Cloud Storage object viewer access:

```bash
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:$SERVICE_ACCOUNT" \
  --role="roles/storage.objectViewer"
```

This grants read access to Cloud Storage objects covered by the project-level binding.

For a more restrictive setup, grant access on an individual bucket.

```bash
export BUCKET_NAME="YOUR_BUCKET_NAME"

gcloud storage buckets add-iam-policy-binding \
  "gs://$BUCKET_NAME" \
  --member="serviceAccount:$SERVICE_ACCOUNT" \
  --role="roles/storage.objectViewer"
```

Inspect the bucket IAM policy:

```bash
gcloud storage buckets get-iam-policy "gs://$BUCKET_NAME"
```

The application can now use its service account identity to access permitted objects, provided its execution environment is configured to use that identity.

# 🗁 Attach a Service Account to a Compute Engine VM

A Compute Engine VM can use an attached service account to authenticate to Google Cloud APIs.

Create a VM with the service account:

```bash
gcloud compute instances create app-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --service-account="$SERVICE_ACCOUNT" \
  --scopes=https://www.googleapis.com/auth/cloud-platform
```

The `cloud-platform` OAuth scope allows the VM to request access to Google Cloud APIs, but IAM roles still determine which operations the service account can perform.

### 🖆 Why Use Attached Service Accounts?

Attached service accounts allow applications to obtain credentials from the environment instead of storing long-lived credentials in source code or configuration files.

For applications running on Google Cloud, use the platform's supported Application Default Credentials (ADC) mechanism.

# 🗁 Understand Service Account Impersonation

Service account impersonation allows one principal to obtain short-lived credentials for another service account, subject to IAM permissions.

It is useful for:

* Local development.
* CI/CD deployments.
* Administrative operations.
* Cross-service automation.
* Avoiding long-lived service account keys.

### 🖆 Grant Service Account Token Creator

Allow a developer to impersonate a service account:

```bash
gcloud iam service-accounts add-iam-policy-binding \
  "$SERVICE_ACCOUNT" \
  --member="user:developer@example.com" \
  --role="roles/iam.serviceAccountTokenCreator"
```

This role is powerful because it allows the principal to mint credentials for the service account. Grant it only to trusted identities.

### 🖆 Impersonate the Service Account

Use the service account identity with the Google Cloud CLI:

```bash
gcloud auth print-access-token \
  --impersonate-service-account="$SERVICE_ACCOUNT"
```

Run a command using impersonation:

```bash
gcloud storage buckets list \
  --impersonate-service-account="$SERVICE_ACCOUNT"
```

The impersonating identity needs the required permission to impersonate the service account, and the target service account needs the permissions required by the requested operation.

# 🗁 Create a Custom IAM Role

Custom roles allow you to define a more specific set of permissions than a broad predefined role.

Use custom roles when predefined roles do not match the required responsibility.

### 🖆 Define a Role

Create a YAML file named `custom-role.yaml`:

```yaml
title: "Application Instance Operator"
description: "Allows viewing and starting or stopping Compute Engine instances"
stage: "GA"
includedPermissions:
  - compute.instances.get
  - compute.instances.list
  - compute.instances.start
  - compute.instances.stop
```

The permissions listed must be valid for custom roles and supported at the selected scope.

### 🖆 Create the Project-Level Custom Role

```bash
gcloud iam roles create appInstanceOperator \
  --project="$PROJECT_ID" \
  --file=custom-role.yaml
```

### 🖆 List Custom Roles

```bash
gcloud iam roles list \
  --project="$PROJECT_ID" \
  --filter="name:appInstanceOperator"
```

### 🖆 Describe the Role

```bash
gcloud iam roles describe appInstanceOperator \
  --project="$PROJECT_ID"
```

### 🖆 Assign the Custom Role

```bash
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="user:developer@example.com" \
  --role="projects/$PROJECT_ID/roles/appInstanceOperator"
```

### 🖆 Update a Custom Role

Modify `custom-role.yaml`, then update the role:

```bash
gcloud iam roles update appInstanceOperator \
  --project="$PROJECT_ID" \
  --file=custom-role.yaml
```

Custom roles require maintenance. Review permission availability and role stage when updating them.

# 🗁 Configure IAM for CI/CD

CI/CD systems need controlled access to deploy applications and manage infrastructure.

Avoid giving deployment pipelines the Owner or Editor role simply because a deployment command fails.

A deployment identity should receive only the permissions needed for its specific workflow.

### 🖆 Recommended Deployment Identity

For example:

```text
Service account:
deployment-runner@PROJECT_ID.iam.gserviceaccount.com

Responsibilities:
- Deploy application artifacts.
- Update approved runtime services.
- Read deployment configuration.
- Access required secrets.
```

The actual role set depends on the deployment platform and resources.

### 🖆 Workload Identity Federation

Workload Identity Federation allows external workloads, such as GitHub Actions runners, to authenticate to Google Cloud without storing service account keys.

A typical authentication flow:

```mermaid
sequenceDiagram
    participant CI as CI/CD Runner
    participant IDP as External Identity Provider
    participant STS as Google Security Token Service
    participant IAM as Service Account IAM
    participant GCP as Google Cloud API

    CI->>IDP: Request identity token
    IDP-->>CI: Signed identity token
    CI->>STS: Exchange token
    STS-->>CI: Federated credential
    CI->>IAM: Impersonate service account
    IAM-->>CI: Short-lived access token
    CI->>GCP: Call authorized API
    GCP-->>CI: Operation result
```

This approach reduces the risk associated with long-lived service account keys.

Official documentation:

<https://cloud.google.com/iam/docs/workload-identity-federation>

# 🗁 Remove IAM Access

Access should be removed when users change responsibilities, leave an organization, or no longer need a permission.

### 🖆 Remove a Project-Level Role

```bash
gcloud projects remove-iam-policy-binding "$PROJECT_ID" \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

### 🖆 Remove a Service Account Binding

```bash
gcloud iam service-accounts remove-iam-policy-binding \
  "$SERVICE_ACCOUNT" \
  --member="user:developer@example.com" \
  --role="roles/iam.serviceAccountTokenCreator"
```

### 🖆 Delete a Custom Role

Delete a custom role only after verifying that no required workload depends on it.

```bash
gcloud iam roles delete appInstanceOperator \
  --project="$PROJECT_ID"
```

### 🖆 Delete a Service Account

Deleting a service account can disrupt workloads that depend on it.

After checking dependencies:

```bash
gcloud iam service-accounts delete "$SERVICE_ACCOUNT"
```

# 🗁 Audit and Troubleshoot IAM

### 🖆 Review Project IAM Bindings

```bash
gcloud projects get-iam-policy "$PROJECT_ID" \
  --format=json
```

### 🖆 List Service Accounts

```bash
gcloud iam service-accounts list \
  --project="$PROJECT_ID"
```

### 🖆 Test IAM Permissions

Use the IAM Policy Troubleshooter to investigate why a principal can or cannot access a resource.

Documentation:

<https://cloud.google.com/policy-intelligence/docs/troubleshoot-access>

### 🖆 Check Effective Access

When investigating access, consider:

* Direct project-level bindings.
* Inherited organization and folder bindings.
* Resource-level policies.
* Group membership.
* Service account impersonation.
* IAM Conditions.
* Organization policies.
* Explicit deny policies where supported.

An access failure is not necessarily caused by a missing project-level role.

### 🖆 Enable IAM Audit Logs

Google Cloud Audit Logs provide records of administrative and data-access activities.

Review the appropriate log categories:

* Admin Activity logs.
* Data Access logs.
* System Event logs.
* Policy Denied logs.

Admin Activity logs are generally enabled by default. Data Access logging often requires explicit configuration and can generate additional logging volume and cost.

View logs through the Logs Explorer in Google Cloud Console or use the Logging CLI.

Example:

```bash
gcloud logging read \
  'logName:"cloudaudit.googleapis.com"' \
  --project="$PROJECT_ID" \
  --limit=20 \
  --format=json
```

For targeted investigations, filter by principal, service, method, resource, and time range.

Documentation:

<https://cloud.google.com/logging/docs/audit>

# 🗁 IAM Security Best Practices

### 🖆 Apply Least Privilege

Grant only the permissions required for a specific job or application.

Prefer:

* Service-specific predefined roles.
* Resource-level access where supported.
* Custom roles when necessary.
* Dedicated identities for separate workloads.

Avoid granting Owner or Editor access to routine application users.

### 🖆 Prefer Groups for Human Access

Manage team access through identity groups.

This simplifies onboarding, offboarding, and periodic access reviews.

### 🖆 Use Service Accounts for Workloads

Use dedicated service accounts for applications and automation.

Avoid using personal user credentials for production workloads.

### 🖆 Avoid Long-Lived Service Account Keys

Prefer:

* Attached service accounts.
* Application Default Credentials.
* Service account impersonation.
* Workload Identity Federation.

If keys are unavoidable, restrict their use, protect their storage, rotate them according to policy, and monitor their activity.

### 🖆 Review IAM Regularly

Perform periodic access reviews.

Check for:

* Unused accounts.
* Excessive permissions.
* Unnecessary service account keys.
* Broad project-level bindings.
* Unintended public access.
* Privileged accounts without a business requirement.

### 🖆 Protect Privileged Roles

Restrict administrative roles to a small number of trusted identities.

Separate administrative responsibilities where practical.

Use audit logs to investigate privileged operations.

### 🖆 Use IAM Conditions When Appropriate

IAM Conditions allow access bindings to be constrained by supported attributes such as time, resource, or request context.

Use conditions only when their behavior is understood and tested.

Documentation:

<https://cloud.google.com/iam/docs/conditions-overview>

# 🗁 Common IAM Problems

| Problem | Possible cause | Solution |
|---|---|---|
| Permission denied | Missing required permission | Identify the denied permission and grant an appropriate role |
| Service account cannot access storage | Role assigned to the wrong identity or resource | Inspect the bucket and project IAM policies |
| VM cannot authenticate to Google APIs | Incorrect attached service account or OAuth scope | Verify VM identity and API scopes |
| Impersonation fails | Missing Token Creator permission | Review the service account IAM policy |
| Custom role creation fails | Unsupported or invalid permission | Check permission availability for custom roles |
| Access remains after removing a binding | Inherited access or another binding | Inspect the complete effective access path |
| CI/CD deployment fails | Deployment identity lacks required permissions | Grant narrowly scoped deployment permissions |
| Application uses the wrong identity | Credentials are coming from an unexpected source | Inspect ADC and runtime service account configuration |

# 🗁 Production Readiness Checklist

* [ ] Project IAM policy reviewed.
* [ ] Human access assigned through appropriate groups.
* [ ] Least-privilege roles selected.
* [ ] Service accounts created for individual workloads.
* [ ] Application service accounts have only required permissions.
* [ ] Resource-level access used where appropriate.
* [ ] Service account impersonation restricted.
* [ ] Workload Identity Federation configured for supported external automation.
* [ ] Unnecessary service account keys removed.
* [ ] Privileged roles restricted.
* [ ] Audit logging reviewed.
* [ ] IAM changes documented.
* [ ] Periodic access reviews scheduled.
* [ ] Offboarding and access-revocation procedures documented.

# 🗁 Official Documentation

* IAM overview: <https://cloud.google.com/iam/docs/overview>
* IAM roles: <https://cloud.google.com/iam/docs/roles-overview>
* IAM policies: <https://cloud.google.com/iam/docs/policies>
* IAM permissions: <https://cloud.google.com/iam/docs/permissions-reference>
* Service accounts: <https://cloud.google.com/iam/docs/service-accounts>
* Service account impersonation: <https://cloud.google.com/iam/docs/service-account-impersonation>
* Custom roles: <https://cloud.google.com/iam/docs/creating-custom-roles>
* Workload Identity Federation: <https://cloud.google.com/iam/docs/workload-identity-federation>
* IAM Conditions: <https://cloud.google.com/iam/docs/conditions-overview>
* IAM Policy Troubleshooter: <https://cloud.google.com/policy-intelligence/docs/troubleshoot-access>
* Cloud Audit Logs: <https://cloud.google.com/logging/docs/audit>
