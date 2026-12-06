# Google Cloud Service Accounts

Google Cloud service accounts are identities designed for applications, virtual machines, services, automation tools, and other workloads that need to access Google Cloud resources.

Unlike human users, service accounts are primarily used by software rather than individuals.

A service account can receive IAM roles that determine which Google Cloud resources it can access and which operations it can perform.

Service accounts are fundamental to secure application authentication, automated deployments, service-to-service communication, and infrastructure management.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud service accounts.
* Explain service account architecture.
* Identify different service account types.
* Create and manage service accounts.
* Assign IAM roles to service accounts.
* Attach service accounts to Compute Engine instances.
* Use service accounts with Cloud Run.
* Understand service account authentication.
* Generate and manage service account keys.
* Use service account impersonation.
* Understand Workload Identity Federation.
* Apply service account security best practices.
* Troubleshoot service account permission problems.

# 🗁 What Is a Service Account?

A service account is a Google Cloud identity used by an application or workload to authenticate and access resources.

Examples include:

* Backend applications.
* Compute Engine virtual machines.
* Cloud Run services.
* Cloud Functions.
* Deployment pipelines.
* Scheduled automation.
* Data processing applications.
* Infrastructure management tools.

Example service account:

```text
application-runtime@my-project.iam.gserviceaccount.com
```

A service account can receive IAM roles just like other principals.

However, its purpose is workload authentication rather than ordinary human authentication.

# 🗁 Service Account Architecture

A workload uses its service account identity to obtain credentials and request access to Google Cloud services.

```mermaid
flowchart TD
    A["Application or Workload"] --> B["Service Account Identity"]
    B --> C["Google Cloud Authentication"]
    C --> D["IAM Authorization"]
    D --> E["Target Google Cloud Resource"]
    E --> F["Operation Allowed or Denied"]
```

Authentication establishes the workload identity.

IAM authorization determines whether that identity has permission to perform the requested operation.

# 🗁 Service Account Email Address

Every service account has a unique email address.

Typical format:

```text
SERVICE_ACCOUNT_NAME@PROJECT_ID.iam.gserviceaccount.com
```

Example:

```text
api-runtime@production-project.iam.gserviceaccount.com
```

The email address identifies the service account in IAM policies and Google Cloud configurations.

# 🗁 Types of Service Accounts

Google Cloud provides different service account categories and usage models.

| Type | Description |
|---|---|
| User-managed service account | Created and managed by the customer |
| Default service account | Created automatically for certain Google Cloud services or projects |
| Google-managed service account | Created and managed by Google for service operations |

User-managed service accounts provide explicit control over identity, permissions, and lifecycle.

Default service accounts can be convenient, but their permissions should be reviewed carefully.

Google-managed service agents are different from ordinary workload service accounts. They allow Google Cloud services to perform operations on behalf of a project or resource.

# 🗁 User-Managed Service Accounts

A user-managed service account is created by an administrator or automation process.

It can be assigned a dedicated set of IAM permissions.

Examples:

```text
frontend-runtime@project-id.iam.gserviceaccount.com
backend-runtime@project-id.iam.gserviceaccount.com
deployment-runtime@project-id.iam.gserviceaccount.com
```

Using separate service accounts for separate workloads improves security isolation.

For example, a frontend application should not automatically receive the same permissions as a database maintenance job.

# 🗁 Default Service Accounts

Some Google Cloud services create default service accounts automatically.

A default service account may be used by a workload when no custom service account is configured.

Historically, certain default service accounts received broad project-level permissions depending on project configuration and service behavior.

Do not assume that a default service account has minimal permissions.

Inspect its IAM policy and replace broad permissions with narrowly scoped roles where appropriate.

# 🗁 Google-Managed Service Agents

Google Cloud services may create service agents to perform service-specific operations.

Examples include service agents associated with:

* Cloud Run.
* Cloud Functions.
* Cloud Storage.
* Cloud Build.
* Compute Engine.
* Cloud Pub/Sub.

A service agent commonly uses an email address similar to:

```text
service-PROJECT_NUMBER@gcp-sa-SERVICE.iam.gserviceaccount.com
```

Service agents should not be confused with application runtime identities.

Do not remove their permissions without understanding the service dependencies.

# 🗁 Creating a Service Account

You can create a user-managed service account through the Google Cloud Console or Google Cloud CLI.

Using the CLI:

```bash
gcloud iam service-accounts create application-runtime \
  --display-name="Application Runtime"
```

Specify the project:

```bash
gcloud config set project PROJECT_ID
```

The service account is created in the selected project.

# 🗁 Creating a Service Account with Description

A description helps administrators understand the purpose of an identity.

Example:

```bash
gcloud iam service-accounts create backend-runtime \
  --display-name="Backend Application Runtime" \
  --description="Identity used by the backend API service"
```

Use meaningful names and descriptions for easier administration.

# 🗁 Listing Service Accounts

List service accounts in a project:

```bash
gcloud iam service-accounts list
```

The output includes service account email addresses and display names.

You can also inspect a particular service account:

```bash
gcloud iam service-accounts describe \
  backend-runtime@PROJECT_ID.iam.gserviceaccount.com
```

# 🗁 Assigning IAM Roles to a Service Account

A service account needs appropriate permissions to access protected resources.

For example, grant read access to Cloud Storage objects:

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:backend-runtime@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

The principal format is:

```text
serviceAccount:SERVICE_ACCOUNT_EMAIL
```

A service account can receive roles at different resource levels.

Prefer granting permissions directly on the required resource instead of granting broad project-level access.

# 🗁 Service Account IAM Architecture

A service account can have different permissions depending on its responsibilities.

```mermaid
flowchart TD
    A["Backend Runtime Service Account"]
    A --> B["Cloud Storage Object Viewer"]
    A --> C["Cloud Logging Writer"]
    A --> D["Cloud Monitoring Metric Writer"]
    B --> E["Storage Bucket"]
    C --> F["Cloud Logging"]
    D --> G["Cloud Monitoring"]
```

The service account should receive only the permissions required for its operations.

# 🗁 Attaching a Service Account to Compute Engine

Compute Engine virtual machines can run with an attached service account.

Applications running inside the VM can obtain credentials through the metadata server.

Create a VM with a service account:

```bash
gcloud compute instances create app-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --service-account=backend-runtime@PROJECT_ID.iam.gserviceaccount.com \
  --scopes=cloud-platform
```

The `cloud-platform` OAuth scope provides access to the Cloud Platform API scope, but it does not grant IAM permissions by itself.

The service account's IAM roles determine which operations are authorized.

# 🗁 Compute Engine Metadata Server

Applications running inside Compute Engine instances can obtain access tokens through the metadata server.

Example request:

```bash
curl \
  -H "Metadata-Flavor: Google" \
  "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token"
```

The metadata server provides credentials for the VM's attached service account.

The application can use the returned access token to authenticate to supported Google Cloud APIs.

Do not expose metadata server credentials to untrusted users or applications.

# 🗁 Using a Service Account with Cloud Run

Cloud Run services can execute using a dedicated service account.

Configure the service account during deployment:

```bash
gcloud run deploy backend-api \
  --image=REGION-docker.pkg.dev/PROJECT_ID/REPOSITORY/backend-api:latest \
  --region=asia-south1 \
  --service-account=backend-runtime@PROJECT_ID.iam.gserviceaccount.com
```

The application uses this identity when accessing other Google Cloud services.

For example, a Cloud Run application might:

* Read objects from Cloud Storage.
* Access Secret Manager.
* Publish Pub/Sub messages.
* Write application logs.
* Access supported databases.

The required IAM roles must be assigned to the runtime service account.

# 🗁 Using a Service Account with Cloud Run Functions

Cloud Run functions can also execute with a dedicated runtime service account.

Example:

```bash
gcloud functions deploy process-data \
  --gen2 \
  --runtime=python312 \
  --region=asia-south1 \
  --source=. \
  --entry-point=process_data \
  --trigger-http \
  --service-account=backend-runtime@PROJECT_ID.iam.gserviceaccount.com
```

This identity controls the function's access to Google Cloud resources during execution.

# 🗁 Application Default Credentials

Application Default Credentials (ADC) provide a standard mechanism for applications to discover credentials.

Google Cloud client libraries use ADC to authenticate without requiring application code to manage access tokens manually.

ADC can obtain credentials from different sources depending on the execution environment.

Typical sources include:

* Credentials provided through the metadata server.
* Credentials configured through the local development environment.
* Workload Identity Federation configuration.
* Explicit credential configuration supported by the library.

```mermaid
flowchart TD
    A["Google Cloud Client Library"] --> B["Application Default Credentials"]
    B --> C{"Credential Source"}
    C --> D["Attached Service Account"]
    C --> E["Local Developer Credentials"]
    C --> F["Workload Identity Federation"]
    D --> G["Access Token"]
    E --> G
    F --> G
    G --> H["Google Cloud API"]
```

ADC simplifies authentication across development and production environments.

# 🗁 Configuring ADC for Local Development

For local development, authenticate using:

```bash
gcloud auth application-default login
```

This creates local Application Default Credentials for supported Google Cloud client libraries.

This is separate from:

```bash
gcloud auth login
```

The first command configures ADC.

The second authenticates the Google Cloud CLI itself.

They serve different purposes and should not be treated as interchangeable.

# 🗁 Service Account Impersonation

Service account impersonation allows an authenticated principal to obtain short-lived credentials for a service account.

This avoids distributing long-lived private keys.

Example:

```bash
gcloud auth print-access-token \
  --impersonate-service-account=backend-runtime@PROJECT_ID.iam.gserviceaccount.com
```

The calling identity must have the appropriate service account impersonation permissions.

A commonly used predefined role is:

```text
roles/iam.serviceAccountTokenCreator
```

Grant it only to trusted principals and only on the service account that needs to be impersonated.

```mermaid
sequenceDiagram
    participant U as Developer
    participant I as Google IAM
    participant S as Service Account
    participant R as Cloud Resource

    U->>I: Request Impersonation
    I->>I: Check Token Creator Permission
    I->>S: Generate Short-Lived Credentials
    S-->>U: Access Token
    U->>R: API Request
    R->>R: Evaluate Service Account Permissions
    R-->>U: Operation Result
```

# 🗁 Service Account Keys

A service account key is a credential that can be used to authenticate as a service account.

A JSON private key is one type of service account key.

Example key creation:

```bash
gcloud iam service-accounts keys create service-account-key.json \
  --iam-account=backend-runtime@PROJECT_ID.iam.gserviceaccount.com
```

The generated file contains sensitive private key material.

Anyone who obtains a valid private key may be able to authenticate as the service account, subject to the identity's permissions and applicable controls.

# 🗁 Why Service Account Keys Are Risky

Long-lived service account keys introduce security risks.

Common problems include:

* Accidental exposure in source repositories.
* Credentials copied into build logs.
* Unauthorized access through leaked files.
* Difficult credential rotation.
* Uncontrolled distribution.
* Persistent access after an employee leaves.
* Compromised developer machines.

Prefer attached service accounts, service account impersonation, or Workload Identity Federation whenever possible.

# 🗁 Rotating and Deleting Service Account Keys

List the keys associated with a service account:

```bash
gcloud iam service-accounts keys list \
  --iam-account=backend-runtime@PROJECT_ID.iam.gserviceaccount.com
```

Delete an existing user-managed key:

```bash
gcloud iam service-accounts keys delete KEY_ID \
  --iam-account=backend-runtime@PROJECT_ID.iam.gserviceaccount.com
```

A key rotation process should include:

1. Create a replacement credential if a key is unavoidable.
2. Update dependent applications.
3. Verify that the new credential works.
4. Revoke the old credential.
5. Review audit logs.
6. Remove obsolete credential files.

Google-managed service account keys are managed by Google and cannot be treated like user-managed keys.

# 🗁 Workload Identity Federation

Workload Identity Federation allows external workloads to access Google Cloud resources without distributing service account private keys.

It supports federated identities from compatible external identity providers.

Examples include:

* GitHub Actions.
* GitLab CI/CD.
* Microsoft Azure workloads.
* Amazon Web Services workloads.
* Other OpenID Connect or supported identity providers.

```mermaid
flowchart TD
    A["External Workload"] --> B["External Identity Provider"]
    B --> C["Federation Provider"]
    C --> D["Google Security Token Service"]
    D --> E["Federated Access Token"]
    E --> F["Google Cloud Resource"]
```

Depending on the configuration, an external workload can access Google Cloud directly as a federated principal or impersonate a service account.

This approach reduces dependency on long-lived private keys.

# 🗁 Service Account Impersonation vs Workload Identity Federation

These mechanisms are related but solve different identity problems.

| Feature | Service Account Impersonation | Workload Identity Federation |
|---|---|---|
| Main purpose | Obtain credentials as a service account | Federate an external identity into Google Cloud |
| Typical caller | Google-authenticated principal | External workload or identity |
| Credentials | Short-lived service account credentials | Federated credentials |
| Private key requirement | Not required | Not required |
| Common use | Developer access and automation | External CI/CD and cloud workloads |

Workload Identity Federation can be combined with service account impersonation.

# 🗁 Service Account Permissions

Several IAM roles control service account administration and usage.

| Role | Purpose |
|---|---|
| Service Account User | Allows attaching or using a service account in supported workflows |
| Service Account Token Creator | Allows generating credentials and tokens for a service account |
| Service Account Admin | Allows managing service accounts |
| Service Account Viewer | Allows viewing service account information |

These roles have different permission sets.

For example, the Service Account User role is not equivalent to the Service Account Token Creator role.

A principal that can attach a service account to a workload may indirectly gain the workload's permissions, depending on the deployment and execution controls.

# 🗁 Service Account Lifecycle

Service accounts should follow a controlled lifecycle.

```mermaid
flowchart TD
    A["Identify Workload Requirement"] --> B["Create Service Account"]
    B --> C["Assign Minimum Permissions"]
    C --> D["Attach to Workload"]
    D --> E["Monitor Usage"]
    E --> F{"Still Required?"}
    F -->|Yes| E
    F -->|No| G["Disable or Delete"]
```

Recommended lifecycle activities include:

* Documenting the workload owner.
* Defining the identity's purpose.
* Assigning minimum required permissions.
* Monitoring usage.
* Reviewing access periodically.
* Disabling unused identities.
* Removing obsolete identities after dependency checks.

# 🗁 Disabling a Service Account

A service account can be disabled when it should no longer be used.

```bash
gcloud iam service-accounts disable \
  backend-runtime@PROJECT_ID.iam.gserviceaccount.com
```

Re-enable it when required:

```bash
gcloud iam service-accounts enable \
  backend-runtime@PROJECT_ID.iam.gserviceaccount.com
```

Disabling a service account can interrupt workloads that depend on it.

Before disabling, identify its attached resources and active dependencies.

# 🗁 Deleting a Service Account

Delete a service account when it is no longer required and its dependencies have been removed.

```bash
gcloud iam service-accounts delete \
  backend-runtime@PROJECT_ID.iam.gserviceaccount.com
```

Deleting a service account can break applications, deployment pipelines, and other services that depend on it.

Review resource configurations and IAM bindings before deletion.

# 🗁 Monitoring Service Account Activity

Cloud Audit Logs provide visibility into administrative operations and resource access activity.

Useful audit activities include:

* Service account creation.
* Service account deletion.
* Key creation.
* Key deletion.
* IAM policy changes.
* Service account impersonation.
* Credential generation.
* Resource access.

Use Cloud Logging to investigate suspicious activity and unexpected permission changes.

# 🗁 Troubleshooting Service Account Problems

Common service account problems include:

| Problem | Possible Cause | Solution |
|---|---|---|
| Permission denied | Missing IAM role | Grant the required resource permission |
| Authentication failure | Invalid credential source | Verify ADC or workload identity configuration |
| VM cannot access API | Incorrect attached service account | Inspect instance configuration |
| Cloud Run cannot read storage | Missing storage permission | Grant the required bucket access |
| Token generation fails | Missing Token Creator permission | Verify impersonation permissions |
| Secret access denied | Missing Secret Manager role | Grant secret accessor on the required secret |
| Service account cannot be attached | Missing Service Account User permission | Grant the appropriate permission to the deploying principal |
| External workload authentication fails | Federation provider configuration issue | Check issuer, audience, attribute mapping, and conditions |
| Deployment fails | Invalid service account or insufficient deployment permissions | Verify the identity and deployment permissions |
| Application uses wrong identity | Incorrect ADC source | Inspect credential configuration and execution environment |

# 🗁 Security Best Practices

* Use dedicated service accounts for individual workloads.
* Apply least-privilege IAM permissions.
* Avoid broad Owner and Editor roles.
* Prefer attached service accounts over downloaded keys.
* Use Workload Identity Federation for external workloads.
* Use service account impersonation for controlled delegation.
* Avoid sharing service account credentials.
* Never commit private keys to source control.
* Store unavoidable secrets securely.
* Rotate and revoke credentials appropriately.
* Monitor service account activity.
* Review service account permissions regularly.
* Document service account ownership.
* Remove unused service accounts.
* Protect metadata server access.
* Avoid granting Token Creator permissions broadly.
* Separate development and production identities.

# 🗁 Practical Lab: Create and Attach a Service Account

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Appropriate IAM administration permissions.
* Permission to create Compute Engine instances.

**Step 1: Configure the project**

```bash
gcloud config set project PROJECT_ID
```

**Step 2: Create a service account**

```bash
gcloud iam service-accounts create lab-runtime \
  --display-name="Lab Runtime Service Account"
```

**Step 3: Grant Cloud Storage read access**

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:lab-runtime@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

**Step 4: Create a Compute Engine VM**

```bash
gcloud compute instances create lab-vm \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --service-account=lab-runtime@PROJECT_ID.iam.gserviceaccount.com \
  --scopes=cloud-platform
```

**Step 5: Connect to the VM**

```bash
gcloud compute ssh lab-vm \
  --zone=asia-south1-a
```

**Step 6: Obtain an access token from the metadata server**

```bash
curl \
  -H "Metadata-Flavor: Google" \
  "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token"
```

**Step 7: Verify the service account configuration**

From your local terminal:

```bash
gcloud compute instances describe lab-vm \
  --zone=asia-south1-a \
  --format="get(serviceAccounts.email)"
```

**Step 8: Clean up the VM**

```bash
gcloud compute instances delete lab-vm \
  --zone=asia-south1-a
```

**Step 9: Remove the lab IAM binding**

```bash
gcloud projects remove-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:lab-runtime@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

**Step 10: Delete the service account**

```bash
gcloud iam service-accounts delete \
  lab-runtime@PROJECT_ID.iam.gserviceaccount.com
```

# 🗁 Knowledge Check

1. What is a Google Cloud service account?
2. How does a service account differ from a human user?
3. What is a user-managed service account?
4. What is a default service account?
5. What is a Google-managed service agent?
6. What is the standard service account email format?
7. How do you create a service account using Google Cloud CLI?
8. How do you grant IAM roles to a service account?
9. How does a Compute Engine VM use an attached service account?
10. What is the Compute Engine metadata server?
11. What is Application Default Credentials?
12. What is the difference between `gcloud auth login` and `gcloud auth application-default login`?
13. What is service account impersonation?
14. What is the purpose of the Service Account Token Creator role?
15. What is a service account key?
16. Why are long-lived service account keys risky?
17. What is Workload Identity Federation?
18. How can an external CI/CD system access Google Cloud without a private key?
19. What is the difference between Service Account User and Service Account Token Creator?
20. How do you disable a service account?
21. How do you delete an unused service account?
22. Why should each workload have a dedicated service account?
23. How can service account activity be audited?
24. What should be checked when a workload receives a permission-denied error?

# 🗁 Official Documentation

* [Service Accounts Overview](https://cloud.google.com/iam/docs/service-accounts)
* [Create and Manage Service Accounts](https://cloud.google.com/iam/docs/creating-managing-service-accounts)
* [Service Account Roles](https://cloud.google.com/iam/docs/service-account-permissions)
* [Service Account Keys](https://cloud.google.com/iam/docs/keys-create-delete)
* [Service Account Impersonation](https://cloud.google.com/iam/docs/service-account-impersonation)
* [Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials)
* [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation)
* [Compute Engine Service Accounts](https://cloud.google.com/compute/docs/access/service-accounts)
* [Cloud Run Service Identity](https://cloud.google.com/run/docs/securing/service-identity)
* [Cloud Audit Logs](https://cloud.google.com/logging/docs/audit)
* [IAM Best Practices](https://cloud.google.com/iam/docs/using-iam-securely)
