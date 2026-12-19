# Google Cloud IAM Troubleshooting

Google Cloud Identity and Access Management (IAM) controls who can access Google Cloud resources and what actions they can perform.

IAM troubleshooting involves identifying permission failures, understanding policy inheritance, inspecting role bindings, validating service account identities, and resolving access problems without granting excessive privileges.

An IAM error does not always mean that a user lacks a role. It may result from:

* An incorrect authenticated identity.
* A missing permission.
* An incorrect resource-level policy.
* An inherited organization or folder policy.
* An IAM condition that is not satisfied.
* A deny policy.
* A service account impersonation failure.
* A disabled API.
* A service-specific access control mechanism.

Effective troubleshooting starts by identifying the principal, target resource, requested permission, and applicable policies.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Diagnose common Google Cloud IAM permission errors.
* Identify the authenticated principal.
* Inspect IAM policies and role bindings.
* Understand inherited permissions.
* Troubleshoot predefined and custom roles.
* Diagnose service account access problems.
* Troubleshoot service account impersonation.
* Investigate IAM conditions and deny policies.
* Understand IAM Policy Troubleshooter.
* Use Google Cloud CLI for IAM diagnostics.
* Apply least-privilege remediation techniques.

# 🗁 Understanding IAM Access Evaluation

An IAM access decision depends on the principal, permission, resource, and applicable policy configuration.

```mermaid
flowchart TD
    A["User or Workload"] --> B["Authenticated Principal"]
    B --> C["Request to Access Resource"]
    C --> D["Requested Permission"]
    D --> E["IAM Allow Policies"]
    E --> F["Inherited Policies"]
    F --> G["IAM Conditions"]
    G --> H["Deny Policies and Applicable Restrictions"]
    H --> I{"Access Permitted?"}
    I -->|Yes| J["Operation Allowed"]
    I -->|No| K["Permission Denied"]
```

The exact authorization process depends on the service and the applicable policy mechanisms. Some services also enforce additional authorization controls beyond ordinary IAM allow policies.

# 🗁 Understanding IAM Permission Errors

A common Google Cloud error looks like:

```text
PERMISSION_DENIED:
Permission 'compute.instances.get' denied
on resource 'projects/example-project/zones/us-central1-a/instances/web-server'
```

This error provides important diagnostic information:

* `PERMISSION_DENIED` indicates an authorization failure.
* `compute.instances.get` identifies the required permission.
* The resource identifies where access was denied.
* The authenticated principal may be available in the surrounding error or audit log.

Start troubleshooting by identifying the exact missing permission instead of immediately granting a broad role.

# 🗁 Identify the Authenticated Identity

A common cause of IAM problems is using an unexpected Google account or service account.

Inspect the active Google Cloud CLI account:

```bash
gcloud auth list
```

Inspect the active configuration:

```bash
gcloud config list
```

Inspect the active project:

```bash
gcloud config get-value project
```

Inspect the current account:

```bash
gcloud config get-value account
```

Check whether the expected identity is active.

Authenticate using the intended user account:

```bash
gcloud auth login
```

For workloads using Application Default Credentials:

```bash
gcloud auth application-default login
```

These authentication mechanisms are separate. A successful `gcloud auth login` does not automatically configure Application Default Credentials for application code.

# 🗁 Verify the Target Project

A permission error may occur because the command targets the wrong project.

Inspect the current project:

```bash
gcloud config get-value project
```

Set the intended project:

```bash
gcloud config set project PROJECT_ID
```

Verify project details:

```bash
gcloud projects describe PROJECT_ID
```

Check:

* Project ID.
* Project number.
* Project state.
* Organization association.
* Billing configuration where relevant.
* Whether the resource belongs to the expected project.

Project IDs, display names, and project numbers are different identifiers. Use the correct identifier for each command and API.

# 🗁 Inspect Project IAM Policies

Inspect a project's IAM policy:

```bash
gcloud projects get-iam-policy PROJECT_ID
```

Display policy bindings in YAML:

```bash
gcloud projects get-iam-policy PROJECT_ID \
  --format=yaml
```

A policy contains bindings that associate principals with roles, optionally including conditions.

Example:

```yaml
bindings:
- role: roles/viewer
  members:
  - user:developer@example.com
- role: roles/compute.instanceAdmin.v1
  members:
  - group:cloud-operators@example.com
```

Verify:

* Principal identity.
* Role name.
* Resource scope.
* Conditional expression.
* Policy inheritance.
* Applicable deny policies.

A project-level policy does not necessarily show every permission that a principal receives through organization, folder, or other resource-level policies.

# 🗁 Inspect Resource-Level IAM Policies

Some Google Cloud resources support IAM policies at a more specific level.

For example, inspect a Cloud Storage bucket policy:

```bash
gcloud storage buckets get-iam-policy gs://BUCKET_NAME
```

Inspect a service account IAM policy:

```bash
gcloud iam service-accounts get-iam-policy \
  SERVICE_ACCOUNT_EMAIL
```

A principal may have access to one resource but not another resource in the same project.

Investigate the policy at the exact resource where the operation fails.

# 🗁 Troubleshoot Missing Roles

A principal needs the permissions required by the requested operation.

For example:

* Viewing a VM requires relevant Compute Engine read permissions.
* Creating a VM requires appropriate instance creation and supporting resource permissions.
* Updating a bucket requires relevant Cloud Storage permissions.
* Creating a service account requires service account creation permissions.

Identify the missing permission first.

Then determine which role provides it.

Inspect available predefined roles:

```bash
gcloud iam roles list
```

Inspect a specific role:

```bash
gcloud iam roles describe roles/compute.viewer
```

For project-level custom roles:

```bash
gcloud iam roles list \
  --project=PROJECT_ID
```

Inspect a custom role:

```bash
gcloud iam roles describe CUSTOM_ROLE_ID \
  --project=PROJECT_ID
```

For organization-level custom roles, use the appropriate organization scope.

# 🗁 Predefined Role Problems

Google Cloud provides predefined roles containing groups of permissions.

Common examples include:

| Role | Purpose |
|---|---|
| `roles/viewer` | Broad read-only access |
| `roles/editor` | Broad resource modification access |
| `roles/owner` | Broad project administration |
| `roles/compute.viewer` | View Compute Engine resources |
| `roles/compute.instanceAdmin.v1` | Manage Compute Engine instances |
| `roles/storage.objectViewer` | View Cloud Storage objects |
| `roles/storage.objectAdmin` | Manage Cloud Storage objects |
| `roles/iam.serviceAccountUser` | Attach or use service accounts in supported workflows |
| `roles/iam.serviceAccountTokenCreator` | Create tokens and impersonate identities where permitted |

A role name does not automatically describe every permission it grants. Inspect the role definition before assigning it.

Avoid using broad basic roles such as Owner or Editor merely to resolve an isolated permission error.

# 🗁 Custom Role Problems

Custom roles allow administrators to define a specific set of permissions.

A custom role may fail to provide access because:

* The required permission is missing.
* The role is disabled.
* The permission is not supported in custom roles.
* The role is assigned at the wrong resource scope.
* The role definition has changed.
* The principal does not receive the role binding.

Inspect a custom project role:

```bash
gcloud iam roles describe CUSTOM_ROLE_ID \
  --project=PROJECT_ID
```

List its permissions:

```bash
gcloud iam roles describe CUSTOM_ROLE_ID \
  --project=PROJECT_ID \
  --format="value(includedPermissions)"
```

Update a custom role when appropriate:

```bash
gcloud iam roles update CUSTOM_ROLE_ID \
  --project=PROJECT_ID \
  --file=role-definition.yaml
```

Example role definition:

```yaml
title: Application Support
description: Limited permissions for application troubleshooting
stage: GA
includedPermissions:
- compute.instances.get
- compute.instances.list
- logging.logEntries.list
```

Before updating a custom role, validate that every included permission is appropriate and supported.

# 🗁 Role Binding Problems

A role binding connects one or more principals to a role.

Common problems include:

* Incorrect principal type.
* Typographical errors in email addresses.
* Incorrect project ID.
* Missing role binding.
* Incorrect resource scope.
* Unexpected conditional binding.
* Removed group membership.

Example principal types:

```text
user:developer@example.com
group:developers@example.com
serviceAccount:app-runtime@PROJECT_ID.iam.gserviceaccount.com
domain:example.com
```

Add a project-level role binding:

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="roles/compute.viewer"
```

Inspect the updated policy:

```bash
gcloud projects get-iam-policy PROJECT_ID
```

Remove an unnecessary binding:

```bash
gcloud projects remove-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="roles/compute.viewer"
```

Be careful when removing bindings because they may be required by other workloads or operational processes.

# 🗁 IAM Policy Inheritance Problems

Google Cloud resource hierarchy:

```mermaid
flowchart TD
    A["Organization"] --> B["Folder"]
    B --> C["Nested Folder"]
    C --> D["Project"]
    D --> E["Cloud Resource"]
```

IAM policies can be inherited from parent resources.

A user may receive access through:

* Organization-level bindings.
* Folder-level bindings.
* Project-level bindings.
* Resource-level bindings.

For example, a user granted a role at a folder level may receive permissions on projects and supported resources beneath that folder.

Investigate the complete resource hierarchy:

```bash
gcloud projects describe PROJECT_ID \
  --format="yaml(parent)"
```

List projects in an organization:

```bash
gcloud projects list \
  --filter="parent.type=organization"
```

Inspect folder hierarchy:

```bash
gcloud resource-manager folders list \
  --organization=ORGANIZATION_ID
```

When diagnosing inherited access, inspect the relevant organization and folder policies as well as the project policy.

# 🗁 IAM Deny Policy Problems

IAM deny policies can prevent access even when an allow policy grants a role.

Deny policies are useful for enforcing restrictions across a resource hierarchy.

Symptoms include:

* A principal has an apparently correct role but access remains denied.
* A permission is explicitly denied by policy.
* Access works in one project but fails in another.
* An organization-wide restriction affects a workload.

Investigate:

* Organization-level deny policies.
* Folder-level deny policies.
* Project-level deny policies where supported.
* Denied permissions.
* Exception principals.
* Policy inheritance.
* Policy deployment changes.

Use IAM Policy Troubleshooter to identify applicable authorization restrictions.

Do not attempt to resolve a deny-policy problem by adding more allow roles.

# 🗁 IAM Conditions Troubleshooting

IAM Conditions allow role bindings to be evaluated using attributes such as resource names, resource types, and request context.

A binding may exist but not apply to a particular request.

Example conditional binding:

```yaml
bindings:
- role: roles/storage.objectViewer
  members:
  - user:developer@example.com
  condition:
    title: TemporaryBucketAccess
    description: Access limited to a specific bucket
    expression: resource.name.startsWith("projects/_/buckets/example-bucket/")
```

Common condition problems include:

* Incorrect resource name.
* Incorrect resource type.
* Invalid expression.
* Unexpected time restrictions.
* Request attributes not matching the condition.
* Binding applied to the wrong resource.

Inspect IAM policies and use Policy Troubleshooter to evaluate the condition.

A condition that is syntactically valid may still evaluate to false for a particular request.

# 🗁 Service Account Access Problems

Service accounts are non-human identities used by applications and workloads.

A service account can be associated with resources such as Compute Engine VMs or used by applications through supported authentication mechanisms.

Service account problems often involve two separate authorization relationships:

1. Permissions granted to the service account on target resources.
2. Permissions granted to a user or workload that wants to use or impersonate the service account.

Inspect service accounts:

```bash
gcloud iam service-accounts list \
  --project=PROJECT_ID
```

Describe a service account:

```bash
gcloud iam service-accounts describe \
  SERVICE_ACCOUNT_EMAIL
```

Verify:

* Service account email.
* Project association.
* Enabled or disabled state.
* Resource attachment.
* IAM policy.
* Required target-resource permissions.

# 🗁 Service Account Permission Problems

A service account may authenticate successfully but still lack permission to access a resource.

For example, a VM may use a service account that cannot read a Cloud Storage bucket.

Grant the required role to the service account:

```bash
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
  --member="serviceAccount:SERVICE_ACCOUNT_EMAIL" \
  --role="roles/storage.objectViewer"
```

Verify the bucket policy:

```bash
gcloud storage buckets get-iam-policy gs://BUCKET_NAME
```

Also inspect the VM's attached service account:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE \
  --format="yaml(serviceAccounts)"
```

Confirm that the application is actually using the expected identity.

# 🗁 Service Account User vs Token Creator

These roles solve different problems.

| Role | Main capability |
|---|---|
| `roles/iam.serviceAccountUser` | Allows supported attachment or use of a service account, including the `iam.serviceAccounts.actAs` permission |
| `roles/iam.serviceAccountTokenCreator` | Allows token creation and supported impersonation operations |

`roles/iam.serviceAccountUser` does not provide general permission to create access tokens.

`roles/iam.serviceAccountTokenCreator` does not automatically grant permission to access the resources that the service account can access.

A user who attaches a service account to a VM may need Service Account User permission, while the service account itself needs the appropriate resource permissions.

# 🗁 Service Account Impersonation Problems

Service account impersonation allows an authorized principal to obtain short-lived credentials for a service account.

A typical CLI workflow:

```bash
gcloud auth login
```

Configure impersonation for a command:

```bash
gcloud config set auth/impersonate_service_account \
  SERVICE_ACCOUNT_EMAIL
```

Test access:

```bash
gcloud projects describe PROJECT_ID
```

Clear impersonation:

```bash
gcloud config unset auth/impersonate_service_account
```

Common problems include:

* Missing Service Account Token Creator permission.
* Incorrect service account email.
* Disabled service account.
* Organization restrictions.
* Missing target-resource permissions.
* Invalid authentication credentials.
* Incorrect impersonation chain.

Grant impersonation permission where appropriate:

```bash
gcloud iam service-accounts add-iam-policy-binding \
  SERVICE_ACCOUNT_EMAIL \
  --member="user:developer@example.com" \
  --role="roles/iam.serviceAccountTokenCreator"
```

The impersonated service account still needs the permissions required for the target operation.

# 🗁 Attached Service Account Problems

Applications running on Compute Engine commonly use an attached service account through Application Default Credentials.

Inspect the VM configuration:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE \
  --format="yaml(serviceAccounts)"
```

Inside the VM, inspect the metadata server identity endpoint:

```bash
curl -H "Metadata-Flavor: Google" \
  http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/email
```

Common problems include:

* No service account attached.
* Incorrect service account attached.
* Required OAuth access scope restrictions.
* Missing IAM permissions.
* Metadata server access failure.
* Application not using ADC.
* Service account disabled.

For modern workloads, prefer attached service accounts and short-lived credentials rather than long-lived service account key files.

# 🗁 OAuth Access Scope Problems

Compute Engine instances can have OAuth access scopes that restrict the OAuth scopes available to applications using the attached service account.

The effective authorization also depends on IAM permissions.

A service account may have an appropriate IAM role while the VM's configured access scopes still restrict an API request.

Inspect configured scopes:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE \
  --format="yaml(serviceAccounts[].scopes)"
```

When diagnosing older VM configurations, check both:

* Service account IAM permissions.
* VM OAuth access scopes.

For new deployments, the recommended approach is to use the `cloud-platform` access scope and control permissions through IAM roles.

# 🗁 Service Account Key Problems

Service account key files are long-lived credentials.

Common problems include:

* Incorrect key file path.
* Invalid JSON.
* Deleted key.
* Disabled service account.
* Expired or revoked credentials.
* Application loading the wrong credential file.
* Key rotation not completed.

Inspect service account keys:

```bash
gcloud iam service-accounts keys list \
  --iam-account=SERVICE_ACCOUNT_EMAIL
```

Avoid creating service account keys unless a specific integration requires them.

Prefer:

* Attached service accounts.
* Workload Identity Federation.
* Service account impersonation.
* Short-lived credentials.

If a key is compromised, revoke it and migrate the affected workload to a safer authentication mechanism.

# 🗁 Workload Identity Federation Problems

Workload Identity Federation allows external workloads to authenticate to Google Cloud without storing long-lived service account keys.

It is commonly used with:

* External cloud providers.
* On-premises workloads.
* CI/CD platforms.
* External identity providers.

Common problems include:

* Incorrect workload identity provider configuration.
* Incorrect issuer URI.
* Invalid audience.
* Attribute mapping problems.
* Attribute condition failures.
* Missing service account impersonation permissions.
* External identity token validation failures.

Inspect workload identity pools:

```bash
gcloud iam workload-identity-pools list \
  --location=global \
  --project=PROJECT_ID
```

Inspect providers:

```bash
gcloud iam workload-identity-pools providers list \
  --workload-identity-pool=POOL_ID \
  --location=global \
  --project=PROJECT_ID
```

Verify:

* Identity provider issuer.
* Audience.
* Attribute mapping.
* Attribute conditions.
* Principal identifier.
* Service account impersonation binding.

# 🗁 API Enablement Problems

An API-related error can be confused with an IAM permission failure.

A service may reject requests because its API is not enabled in the project.

List enabled services:

```bash
gcloud services list \
  --enabled \
  --project=PROJECT_ID
```

Check a specific service:

```bash
gcloud services list \
  --enabled \
  --filter="name:compute.googleapis.com" \
  --project=PROJECT_ID
```

Enable an API:

```bash
gcloud services enable compute.googleapis.com \
  --project=PROJECT_ID
```

The identity enabling the API must have the necessary permissions.

Distinguish between:

* API not enabled.
* Missing IAM permission.
* Billing requirements.
* Quota restrictions.
* Service availability.
* Organization policy restrictions.

# 🗁 Organization Policy Problems

Organization Policy provides centralized constraints that govern how Google Cloud resources can be configured.

These constraints are different from IAM role bindings.

Examples include restrictions on:

* External IP addresses.
* Resource locations.
* Service account key creation.
* Allowed resource configurations.
* Domain-restricted sharing.

A user may have permission to create a resource but still be prevented by an organization policy constraint.

Inspect organization policy configuration through the Google Cloud Console or the Organization Policy API.

For a supported constraint, use the corresponding policy inspection commands:

```bash
gcloud org-policies describe CONSTRAINT_NAME \
  --project=PROJECT_ID
```

For example, investigate the relevant policy when VM creation fails because external IP addresses are restricted.

Do not resolve an organization policy restriction by adding IAM roles. Investigate the policy owner and intended security requirements.

# 🗁 IAM Policy Troubleshooter

IAM Policy Troubleshooter helps determine why a principal can or cannot access a resource.

It evaluates applicable policy information for a specified principal, resource, and permission.

Use the Google Cloud Console:

<https://console.cloud.google.com/iam-admin/troubleshooter>

Typical troubleshooting inputs include:

* Principal email or identity.
* Resource name.
* Permission.
* Relevant policy context.

Example investigation:

```text
Principal:
developer@example.com

Resource:
projects/example-project/zones/us-central1-a/instances/web-server

Permission:
compute.instances.get
```

Review the result to identify:

* Applicable allow bindings.
* Inherited permissions.
* Conditional bindings.
* Deny policy effects.
* Other authorization restrictions reported by the tool.

Policy Troubleshooter is especially useful when an IAM policy appears correct but access is still denied.

# 🗁 Test IAM Permissions

Some Google Cloud APIs support testing which permissions a principal has on a resource.

The IAM `testIamPermissions` API is useful for checking effective permissions in supported service contexts.

Example REST request structure:

```http
POST https://cloudresourcemanager.googleapis.com/v1/projects/PROJECT_ID:testIamPermissions
Authorization: Bearer ACCESS_TOKEN
Content-Type: application/json

{
  "permissions": [
    "resourcemanager.projects.get",
    "resourcemanager.projects.getIamPolicy"
  ]
}
```

The response identifies the requested permissions that the caller has.

Important considerations:

* The API only supports the relevant resource and permission model.
* It does not replace Policy Troubleshooter.
* It does not explain every reason a permission is unavailable.
* It is not a general-purpose method for testing arbitrary principals' permissions.

# 🗁 IAM Audit Logs

Cloud Audit Logs can help investigate permission failures and changes to IAM configuration.

Important audit log categories include:

* Admin Activity.
* Data Access.
* System Event.
* Policy Denied.

Policy Denied audit logs are particularly useful when a request is rejected by an authorization policy.

Open Cloud Logging:

<https://console.cloud.google.com/logs>

Example query:

```text
log_id("cloudaudit.googleapis.com/policy")
```

Search for permission-denied messages:

```text
protoPayload.status.code = 7
```

Search by principal:

```text
protoPayload.authenticationInfo.principalEmail =
"developer@example.com"
```

Search for a specific permission:

```text
protoPayload.authorizationInfo.permission =
"compute.instances.get"
```

The available fields depend on the service and log entry type.

Data Access audit logs may require explicit configuration for some services. Verify audit logging configuration before relying on their availability.

# 🗁 Troubleshooting IAM with Google Cloud CLI

Useful IAM commands:

| Command | Purpose |
|---|---|
| `gcloud auth list` | Lists authenticated accounts |
| `gcloud config list` | Displays active CLI configuration |
| `gcloud projects get-iam-policy` | Inspects project IAM policy |
| `gcloud projects add-iam-policy-binding` | Adds a project role binding |
| `gcloud projects remove-iam-policy-binding` | Removes a project role binding |
| `gcloud iam roles list` | Lists roles |
| `gcloud iam roles describe` | Inspects a role |
| `gcloud iam service-accounts list` | Lists service accounts |
| `gcloud iam service-accounts describe` | Inspects a service account |
| `gcloud iam service-accounts get-iam-policy` | Inspects service account policy |
| `gcloud iam service-accounts keys list` | Lists service account keys |
| `gcloud services list --enabled` | Lists enabled APIs |

For IAM command help:

```bash
gcloud iam --help
```

For project IAM commands:

```bash
gcloud projects --help
```

# 🗁 Common IAM Problems and Solutions

| Problem | Possible cause | Investigation |
|---|---|---|
| Permission denied | Missing permission | Identify required permission |
| Unexpected account | Wrong active identity | `gcloud auth list` |
| Wrong project | Incorrect CLI configuration | Inspect active project |
| Service account access denied | Missing resource role | Inspect target resource policy |
| Impersonation failure | Missing Token Creator role | Inspect service account policy |
| VM application cannot access APIs | Scopes or IAM restrictions | Inspect VM and service account |
| Access works in one project only | Different inherited policies | Compare resource hierarchy |
| Access denied despite allow role | Deny policy or condition | Use Policy Troubleshooter |
| API request rejected | API not enabled | Inspect enabled services |
| Resource creation blocked | Organization Policy constraint | Inspect organization policy |
| External workload authentication fails | Federation configuration error | Inspect identity provider |
| IAM change has unexpected effect | Binding removed or changed | Review audit logs |

# 🗁 Systematic IAM Troubleshooting Workflow

Follow a consistent process for every IAM failure.

```mermaid
flowchart TD
    A["IAM Access Failure"] --> B["Identify Principal"]
    B --> C["Identify Target Resource"]
    C --> D["Identify Required Permission"]
    D --> E["Verify Project and Resource Scope"]
    E --> F["Inspect IAM Allow Policies"]
    F --> G["Check Inherited Bindings"]
    G --> H["Inspect Conditions and Deny Policies"]
    H --> I["Check Service Account and Identity Configuration"]
    I --> J["Check API and Organization Policy"]
    J --> K["Use Policy Troubleshooter"]
    K --> L["Apply Least-Privilege Fix"]
    L --> M["Retest the Operation"]
    M --> N["Document the Root Cause"]
```

# 🗁 Practical Lab: Troubleshoot Project IAM Access

**Requirements**

* A Google Cloud project.
* Google Cloud CLI.
* Permission to manage project IAM policies.
* Two user identities or one user and a test identity.

**Step 1: Set the project**

```bash
gcloud config set project PROJECT_ID
```

**Step 2: Verify the active identity**

```bash
gcloud auth list
```

**Step 3: Inspect the project IAM policy**

```bash
gcloud projects get-iam-policy PROJECT_ID
```

**Step 4: Create a test custom role**

Create a file named `viewer-lab.yaml`:

```yaml
title: IAM Troubleshooting Viewer
description: Limited read access for IAM troubleshooting
stage: GA
includedPermissions:
- resourcemanager.projects.get
- compute.instances.list
- compute.instances.get
```

Create the role:

```bash
gcloud iam roles create iamTroubleshootingViewer \
  --project=PROJECT_ID \
  --file=viewer-lab.yaml
```

**Step 5: Assign the custom role**

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="projects/PROJECT_ID/roles/iamTroubleshootingViewer"
```

Replace the example email address with the test user's identity.

**Step 6: Inspect the role**

```bash
gcloud iam roles describe iamTroubleshootingViewer \
  --project=PROJECT_ID
```

**Step 7: Verify the project policy**

```bash
gcloud projects get-iam-policy PROJECT_ID
```

Confirm that the test user appears in the expected binding.

**Step 8: Test permitted operations**

Authenticate as the test user and inspect Compute Engine instances:

```bash
gcloud compute instances list \
  --project=PROJECT_ID
```

**Step 9: Test an operation outside the custom role**

Attempt to create a VM:

```bash
gcloud compute instances create iam-lab-vm \
  --zone=us-central1-a \
  --machine-type=e2-micro \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --project=PROJECT_ID
```

The custom role does not include the permissions required to create an instance. The request should fail unless another applicable role or permission source grants the required access.

**Step 10: Investigate the failure**

Identify the missing permission from the error.

Use IAM Policy Troubleshooter to inspect the principal, resource, and permission.

**Step 11: Remove the test binding**

```bash
gcloud projects remove-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="projects/PROJECT_ID/roles/iamTroubleshootingViewer"
```

**Step 12: Delete the custom role**

```bash
gcloud iam roles delete iamTroubleshootingViewer \
  --project=PROJECT_ID
```

This lab demonstrates how to identify the difference between read access and resource creation permissions without granting broad project roles.

# 🗁 IAM Troubleshooting Best Practices

* Identify the exact principal involved in the failed request.
* Verify the active account and project.
* Identify the exact missing permission.
* Inspect policies at the resource where access fails.
* Check organization and folder inheritance.
* Inspect IAM Conditions before changing bindings.
* Investigate deny policies when allow bindings appear correct.
* Distinguish user permissions from service account permissions.
* Understand the difference between Service Account User and Token Creator.
* Prefer attached service accounts for Google Cloud workloads.
* Prefer Workload Identity Federation for supported external workloads.
* Avoid long-lived service account keys.
* Use custom roles only when predefined roles are insufficient.
* Follow least-privilege access design.
* Review IAM changes through audit logs.
* Verify organization policy restrictions separately from IAM.
* Do not grant Owner or Editor merely to make an error disappear.
* Retest the exact failed operation after making changes.
* Document why access was denied and how it was corrected.

# 🗁 Knowledge Check

1. What is the difference between an IAM principal and a permission?
2. What information should you collect from a `PERMISSION_DENIED` error?
3. How can you verify the active Google Cloud CLI identity?
4. What is the difference between `gcloud auth login` and `gcloud auth application-default login`?
5. How can you inspect a project's IAM policy?
6. What is the difference between a role and a role binding?
7. How do predefined roles differ from custom roles?
8. What is IAM policy inheritance?
9. How can a user have access through an organization or folder?
10. What is an IAM deny policy?
11. How do IAM Conditions affect role bindings?
12. What is the difference between a user account and a service account?
13. What permissions does `roles/iam.serviceAccountUser` provide?
14. What is the purpose of `roles/iam.serviceAccountTokenCreator`?
15. Why does successful service account impersonation not guarantee access to a target resource?
16. What are Application Default Credentials?
17. How do Compute Engine OAuth access scopes affect API access?
18. Why should long-lived service account keys generally be avoided?
19. What is Workload Identity Federation?
20. How can an API-not-enabled error differ from an IAM permission error?
21. What is the purpose of Organization Policy?
22. How does IAM Policy Troubleshooter help diagnose access failures?
23. What does `testIamPermissions` return?
24. What are Policy Denied audit logs?
25. Why should IAM remediation follow the principle of least privilege?

# 🗁 Official Documentation

* [Google Cloud IAM Overview](https://cloud.google.com/iam/docs/overview)
* [IAM Roles](https://cloud.google.com/iam/docs/roles-overview)
* [IAM Policies](https://cloud.google.com/iam/docs/policies)
* [Granting and Revoking IAM Access](https://cloud.google.com/iam/docs/granting-changing-revoking-access)
* [IAM Conditions](https://cloud.google.com/iam/docs/conditions-overview)
* [IAM Deny Policies](https://cloud.google.com/iam/docs/deny-overview)
* [IAM Policy Troubleshooter](https://cloud.google.com/policy-intelligence/docs/troubleshoot-access)
* [Service Accounts](https://cloud.google.com/iam/docs/service-accounts)
* [Service Account Impersonation](https://cloud.google.com/iam/docs/service-account-impersonation)
* [Service Account Keys](https://cloud.google.com/iam/docs/keys)
* [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation)
* [Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials)
* [Organization Policy](https://cloud.google.com/resource-manager/docs/organization-policy/overview)
* [Cloud Audit Logs](https://cloud.google.com/logging/docs/audit)
* [IAM REST API](https://cloud.google.com/iam/docs/reference/rest)
