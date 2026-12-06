# Cloud Service Accounts

Cloud applications and automated workloads need identities to access cloud resources.

For example:

* A backend application needs to read objects from cloud storage.
* A virtual machine needs to retrieve secrets.
* A CI/CD pipeline needs permission to deploy infrastructure.
* A scheduled job needs to access a database.
* A containerized application needs to communicate with cloud services.

Using a human administrator's credentials for these workloads creates unnecessary security risks.

Cloud service identities provide a controlled way for applications, services, and automation systems to authenticate and obtain permissions.

# 🗁 What Is a Service Account?

A service account is a non-human identity used by an application, service, process, or automated workload.

It allows software to authenticate and access resources without using an individual employee's credentials.

A service identity commonly has:

* An identity identifier.
* Authentication credentials or a trusted identity mechanism.
* Assigned permissions.
* A defined purpose.
* An ownership record.
* A lifecycle.
* Audit records.

Example:

```text
Application: Invoice Processing Service

Identity: invoice-processor

Required access:
- Read invoice files.
- Write processed invoice records.
- Publish processing events.

Not required:
- Manage cloud users.
- Delete production databases.
- Modify organization security settings.
```

The identity should receive only the permissions needed by the application.

# 🗁 Human Identities vs Workload Identities

Human identities and workload identities serve different purposes.

| Characteristic | Human Identity | Workload Identity |
|---|---|---|
| Used by | People | Applications and automated processes |
| Authentication | Password, MFA, passkeys, federation | Managed credentials, certificates, tokens, federation |
| Lifecycle | Employee or contractor lifecycle | Application or workload lifecycle |
| Permissions | Based on job responsibilities | Based on application functionality |
| Ownership | Individual or team | Application or service owner |
| Typical access | Interactive | Programmatic |
| Credential handling | User authentication systems | Workload identity and credential systems |

Workload identities should not be shared casually between unrelated applications.

# 🗁 Why Service Accounts Matter

Service identities provide several important security and operational benefits.

**Credential separation**

Applications do not need to use employees' personal credentials.

**Least privilege**

Each workload can receive narrowly scoped permissions.

**Automation**

Scheduled jobs, deployment pipelines, and background services can authenticate programmatically.

**Auditability**

Activity can be associated with a specific application identity.

**Credential lifecycle management**

Credentials and identity relationships can be rotated, revoked, and monitored.

**Operational consistency**

Applications can use standardized identity mechanisms across development, staging, and production.

# 🗁 Service Account Architecture

A typical workload identity architecture:

```mermaid
flowchart TD
    Workload[Application or Workload]
    Identity[Workload Identity]
    Auth[Authentication Mechanism]
    Token[Temporary Credential or Token]
    Policy[Authorization Policies]
    Resource[Cloud Resource]
    Audit[Audit Logs]

    Workload --> Identity
    Identity --> Auth
    Auth --> Token
    Token --> Policy
    Policy --> Resource
    Workload --> Audit
    Resource --> Audit
```

The workload obtains an identity or credential, authenticates to the cloud platform, and requests access to a resource.

The resource or authorization service evaluates the permissions before allowing the operation.

# 🗁 Service Account vs Service Principal vs IAM Role

Cloud providers use different terminology and identity models.

| Concept | Platform | Purpose |
|---|---|---|
| IAM Role | AWS | Assumable identity with permissions |
| IAM User | AWS | Long-lived IAM identity, generally unsuitable for new workloads |
| Service Principal | Microsoft Entra ID | Application identity in a tenant |
| Managed Identity | Microsoft Azure | Azure-managed identity for supported workloads |
| Service Account | Google Cloud | Non-human principal for applications and workloads |
| Workload Identity Federation | Multiple platforms | Allows external workloads to obtain trusted cloud identities |

These concepts are related, but they are not interchangeable.

# 🗁 AWS Workload Identities

AWS commonly uses IAM roles for applications and automated workloads.

An IAM role is an identity that trusted principals can assume to obtain temporary security credentials.

Examples include:

* EC2 instance roles.
* ECS task roles.
* EKS workload roles.
* Lambda execution roles.
* Cross-account roles.
* CI/CD deployment roles.

A role includes:

* A trust policy.
* Permission policies.
* Optional permissions boundaries.
* A session configuration.

# 🗁 AWS Role-Based Workload Authentication

```mermaid
flowchart TD
    Workload[EC2, ECS, EKS, Lambda, or CI/CD]
    Trust[Role Trust Policy]
    Assume[Assume Role or Platform Credential Provider]
    STS[AWS STS Temporary Credentials]
    Permissions[Role Permission Policies]
    Service[AWS Service]
    Logs[CloudTrail Audit Events]

    Workload --> Trust
    Trust --> Assume
    Assume --> STS
    STS --> Permissions
    Permissions --> Service
    Assume --> Logs
    Service --> Logs
```

The actual authentication flow varies by workload platform.

For example, EC2 can obtain temporary role credentials through instance metadata, while Lambda receives execution-role credentials through its runtime environment.

# 🗁 Create an AWS IAM Role for an EC2 Workload

Create a trust policy file named `ec2-trust-policy.json`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Create the role:

```bash
aws iam create-role \
  --role-name ApplicationEC2Role \
  --assume-role-policy-document file://ec2-trust-policy.json
```

Create a permission policy named `storage-read-policy.json`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::company-documents/reports/*"
    }
  ]
}
```

Create the managed policy:

```bash
aws iam create-policy \
  --policy-name ApplicationStorageRead \
  --policy-document file://storage-read-policy.json
```

Attach the policy:

```bash
aws iam attach-role-policy \
  --role-name ApplicationEC2Role \
  --policy-arn <policy-arn>
```

Create an instance profile:

```bash
aws iam create-instance-profile \
  --instance-profile-name ApplicationEC2Profile
```

Add the role:

```bash
aws iam add-role-to-instance-profile \
  --instance-profile-name ApplicationEC2Profile \
  --role-name ApplicationEC2Role
```

Associate the instance profile with an EC2 instance:

```bash
aws ec2 associate-iam-instance-profile \
  --instance-id <instance-id> \
  --iam-instance-profile Name=ApplicationEC2Profile
```

The application can then use the AWS SDK's default credential provider chain to obtain temporary credentials.

# 🗁 AWS Lambda Execution Roles

Lambda functions use execution roles to access AWS resources.

For example:

```text
Lambda Function: InvoiceProcessor

Execution Role:
InvoiceProcessorRole

Permissions:
- Read invoice objects from S3.
- Write processing logs to CloudWatch Logs.
- Publish events to an approved EventBridge event bus.
```

A Lambda execution role should be scoped to the specific services and resources required by the function.

# 🗁 AWS EKS Workload Identity

Applications running inside Amazon EKS can use workload identity mechanisms.

Common approaches include:

* IAM Roles for Service Accounts (IRSA).
* EKS Pod Identity.

These mechanisms associate Kubernetes workloads with AWS IAM permissions without distributing long-lived IAM user access keys.

The selected approach should follow the cluster's supported configuration and security requirements.

# 🗁 Microsoft Azure Managed Identities

Azure Managed Identities provide an identity for an Azure resource or workload.

Azure manages the underlying credentials and their lifecycle.

Applications can use managed identities to authenticate to supported Azure services.

Two common types exist.

**System-assigned managed identity**

* Created as part of an Azure resource.
* Has a lifecycle associated with that resource.
* Deleted when the resource's identity is removed or the resource is deleted.

**User-assigned managed identity**

* Created as a separate Azure resource.
* Can be assigned to multiple supported resources.
* Has an independent lifecycle.

# 🗁 Azure Managed Identity Architecture

```mermaid
flowchart TD
    Workload[Azure Workload]
    Identity[Managed Identity]
    Entra[Microsoft Entra ID]
    Token[Access Token]
    RBAC[Azure RBAC]
    Resource[Azure Resource]

    Workload --> Identity
    Identity --> Entra
    Entra --> Token
    Token --> RBAC
    RBAC --> Resource
```

The workload obtains a token through the Azure identity platform and uses it to authenticate to a supported service.

The target resource evaluates the permissions associated with the identity.

# 🗁 Create an Azure User-Assigned Managed Identity

Create a resource group:

```bash
az group create \
  --name rg-identity-lab \
  --location eastus
```

Create a managed identity:

```bash
az identity create \
  --name app-managed-identity \
  --resource-group rg-identity-lab
```

Inspect the identity:

```bash
az identity show \
  --name app-managed-identity \
  --resource-group rg-identity-lab
```

Retrieve its principal ID:

```bash
az identity show \
  --name app-managed-identity \
  --resource-group rg-identity-lab \
  --query principalId \
  --output tsv
```

Assign a role:

```bash
az role assignment create \
  --assignee <principal-id> \
  --role "Reader" \
  --scope <resource-id>
```

The assignment grants the identity the Reader role at the specified scope.

# 🗁 Azure Application Registrations and Service Principals

An application registration represents an application's identity configuration in Microsoft Entra ID.

A service principal is the application's identity instance in a tenant.

Applications can use service principals for authentication and authorization.

Common authentication methods include:

* Managed identity.
* Federated identity credentials.
* Certificates.
* Client secrets.

For Azure-hosted workloads, managed identities are generally preferable when supported.

For external workloads, federated identity credentials or certificate-based authentication can avoid long-lived client secrets.

# 🗁 Google Cloud Service Accounts

Google Cloud service accounts are non-human principals used by applications and workloads.

A service account can receive IAM roles on resources.

Examples include:

* Compute Engine workloads.
* Cloud Run services.
* Cloud Functions.
* GKE workloads.
* CI/CD systems.
* External automation.

A Google Cloud service account has an email-style identity.

Example:

```text
invoice-processor@company-project.iam.gserviceaccount.com
```

Service accounts can authenticate through attached identities, impersonation, or workload identity federation.

# 🗁 Google Cloud Service Account Architecture

```mermaid
flowchart TD
    Workload[Application or Compute Workload]
    Identity[Google Cloud Service Account]
    Credentials[Application Default Credentials]
    Token[Short-Lived Access Token]
    IAM[Google Cloud IAM]
    Resource[Cloud Resource]
    Audit[Cloud Audit Logs]

    Workload --> Identity
    Identity --> Credentials
    Credentials --> Token
    Token --> IAM
    IAM --> Resource
    Workload --> Audit
    Resource --> Audit
```

The exact credential acquisition method depends on where the workload runs.

# 🗁 Create a Google Cloud Service Account

Create a service account:

```bash
gcloud iam service-accounts create invoice-processor \
  --display-name="Invoice Processing Service"
```

Retrieve its email:

```bash
gcloud iam service-accounts list
```

Grant a role on a project:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="serviceAccount:invoice-processor@<project-id>.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

This example grants object viewer permissions at the project scope.

For production, prefer a narrower resource scope when the service supports the required access configuration.

Inspect service account details:

```bash
gcloud iam service-accounts describe \
  invoice-processor@<project-id>.iam.gserviceaccount.com
```

# 🗁 Google Cloud Service Account Impersonation

Service account impersonation allows an authorized principal to obtain short-lived credentials representing a service account.

It is useful for:

* Developer workflows.
* CI/CD pipelines.
* Cross-project access.
* Administrative automation.
* Controlled workload access.

Example:

```bash
gcloud auth print-access-token \
  --impersonate-service-account=invoice-processor@<project-id>.iam.gserviceaccount.com
```

The calling identity must have the required impersonation permissions.

Impersonation should be restricted to trusted principals and approved use cases.

# 🗁 Workload Identity Federation

Workload Identity Federation allows external workloads to access cloud resources using trusted external identity providers.

It reduces the need to create and distribute long-lived service account keys.

External identity providers may include:

* GitHub Actions.
* GitLab CI/CD.
* Kubernetes clusters.
* External identity providers supporting OIDC.
* Other trusted workload identity systems.

A simplified flow:

```mermaid
sequenceDiagram
    participant W as External Workload
    participant I as Identity Provider
    participant F as Cloud Federation Service
    participant C as Cloud Resource

    W->>I: Request identity token
    I-->>W: Issue signed token
    W->>F: Exchange token
    F->>F: Validate issuer, audience, subject, and claims
    F-->>W: Issue short-lived cloud credentials
    W->>C: Request resource access
    C->>C: Evaluate permissions
    C-->>W: Return authorized result
```

The cloud platform validates the external identity token and its trust configuration before issuing credentials.

# 🗁 Federation Trust Configuration

Federation trust should be restricted carefully.

Validate:

* Issuer.
* Audience.
* Subject.
* Token signature.
* Signing keys.
* Token expiration.
* Required claims.
* Repository or project identity.
* Environment or branch restrictions where supported.

Avoid broad trust rules that allow unrelated external workloads to impersonate production identities.

# 🗁 Service Account Keys

Some platforms support downloadable service account keys.

Examples include:

* AWS IAM access keys.
* Azure application client secrets.
* Google Cloud service account keys.

These credentials can be long-lived and difficult to manage safely.

Common risks include:

* Accidental source-control exposure.
* Credential theft.
* Unauthorized access.
* Poor rotation practices.
* Unclear ownership.
* Credential reuse.
* Delayed revocation.

Prefer temporary credentials, managed identities, workload identity federation, and supported credential brokers.

# 🗁 Credential Rotation

Credential rotation replaces credentials periodically or after a security event.

A rotation process should include:

1. Create or issue a replacement credential.
2. Update the authorized workload.
3. Validate authentication.
4. Confirm the new credential is being used.
5. Revoke the previous credential.
6. Record the change.
7. Monitor for authentication failures.

For temporary identity credentials, rotation is often handled automatically by the platform or SDK credential provider.

# 🗁 Service Account Lifecycle

Service accounts need a lifecycle similar to human identities.

```mermaid
flowchart TD
    Need[Identify Workload Requirement]
    Create[Create Workload Identity]
    Configure[Configure Authentication]
    Assign[Assign Least-Privilege Permissions]
    Deploy[Deploy Workload]
    Monitor[Monitor Identity Usage]
    Review[Review Permissions and Ownership]
    Decision{Still Required?}
    Update[Update Permissions]
    Disable[Disable or Revoke Identity]
    Remove[Remove Obsolete Identity]

    Need --> Create
    Create --> Configure
    Configure --> Assign
    Assign --> Deploy
    Deploy --> Monitor
    Monitor --> Review
    Review --> Decision
    Decision -->|Yes| Update
    Update --> Monitor
    Decision -->|No| Disable
    Disable --> Remove
```

# 🗁 Service Account Ownership

Every service identity should have a clearly defined owner.

Ownership information should include:

| Field | Description |
|---|---|
| Identity Name | Unique service identity name |
| Application | Associated application or workload |
| Owner Team | Responsible team |
| Business Purpose | Reason the identity exists |
| Environment | Development, staging, or production |
| Permissions | Assigned roles and policies |
| Authentication Method | Managed identity, federation, or other mechanism |
| Creation Date | Date the identity was created |
| Review Date | Next scheduled access review |
| Status | Active, suspended, or retired |

An identity without an owner is difficult to review and may remain active after its workload is removed.

# 🗁 Environment Separation

Separate identities should generally be used for different environments.

Example:

```text
Development:
invoice-processor-dev

Staging:
invoice-processor-staging

Production:
invoice-processor-prod
```

This prevents development workloads from automatically inheriting production access.

Separate cloud accounts, subscriptions, or projects can provide additional isolation.

# 🗁 Service Account Permission Design

Permissions should be based on actual application requirements.

Example:

| Workload | Required Permission | Unnecessary Permission |
|---|---|---|
| Report Generator | Read reporting data | Delete databases |
| Image Processor | Read and write approved objects | Manage IAM users |
| Deployment Pipeline | Deploy approved application resources | Modify organization-wide security |
| Monitoring Agent | Read metrics and logs | Modify application data |
| Backup Service | Read and create backup data | Change user credentials |

Avoid using administrator-level identities for routine application operations.

# 🗁 Service Account Security

Important security practices include:

* Use managed identities where supported.
* Prefer temporary credentials.
* Use workload identity federation for external workloads.
* Apply least privilege.
* Separate identities by application and environment.
* Avoid sharing credentials between unrelated services.
* Restrict impersonation permissions.
* Monitor identity usage.
* Review trust relationships.
* Rotate or revoke exposed credentials.
* Remove unused identities.
* Record ownership and business purpose.
* Protect credential storage.
* Use private network access where appropriate.
* Monitor unusual authentication activity.

# 🗁 Service Account Monitoring

Monitor workload identity activity to identify unexpected behavior.

Useful events include:

* Authentication attempts.
* Token issuance.
* Role assumption.
* Service account impersonation.
* Permission changes.
* Credential creation.
* Credential rotation.
* Failed authorization requests.
* Unusual resource access.
* Unexpected geographic or network activity.

Cloud audit services include:

| Platform | Audit and Monitoring Services |
|---|---|
| AWS | CloudTrail, CloudWatch, GuardDuty |
| Azure | Azure Activity Log, Microsoft Entra audit logs, Azure Monitor |
| Google Cloud | Cloud Audit Logs, Cloud Logging, Security Command Center |

Monitoring should identify both suspicious activity and operational failures.

# 🗁 Service Account Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| Application cannot authenticate | Missing or incorrectly configured identity | Verify workload identity configuration |
| AWS role cannot be assumed | Incorrect trust policy | Inspect the role trust relationship |
| EC2 cannot retrieve credentials | Instance profile missing or incorrectly associated | Verify instance profile and metadata configuration |
| Lambda cannot access storage | Missing execution-role permission | Review the Lambda execution role |
| Azure workload cannot obtain token | Managed identity is disabled or unavailable | Inspect the resource identity configuration |
| Azure access is denied | Missing role assignment or incorrect scope | Review effective RBAC permissions |
| Google Cloud service cannot access a resource | Missing IAM binding | Inspect resource IAM policy |
| Federation exchange fails | Issuer, audience, subject, or claims mismatch | Validate federation trust configuration |
| Expired credential causes failures | Long-lived or manually managed credential | Use supported automatic credential refresh or rotate the credential |
| Unexpected access is granted | Excessive permissions or broad trust | Review policies, assignments, and trust relationships |
| Service account remains after application removal | Incomplete deprovisioning | Identify ownership and retire the unused identity |

# 🗁 Practical Lab: AWS Workload Role

**Objective**

Create an IAM role for an application that needs read-only access to a specific S3 location.

Tasks:

1. Create an EC2 trust policy.
2. Create an IAM role.
3. Create a narrowly scoped S3 read policy.
4. Attach the policy to the role.
5. Create an instance profile.
6. Associate it with a test EC2 instance.
7. Verify that the workload can read approved objects.
8. Verify that it cannot delete objects.
9. Inspect CloudTrail events.

Expected result:

An EC2 workload authenticates through its assigned IAM role without requiring an IAM user's long-lived access keys.

# 🗁 Practical Lab: Azure Managed Identity

**Objective**

Configure an Azure managed identity for a workload.

Tasks:

1. Create a resource group.
2. Create a user-assigned managed identity.
3. Assign the identity to a supported Azure resource.
4. Grant a narrowly scoped Reader role.
5. Configure the application to use the managed identity.
6. Request an access token through the Azure identity SDK.
7. Access an authorized resource.
8. Verify that unauthorized operations are rejected.

Expected result:

The application authenticates through Microsoft Entra ID using its managed identity.

# 🗁 Practical Lab: Google Cloud Service Account

**Objective**

Create a service account and grant limited storage access.

Tasks:

1. Create a service account.
2. Grant the Storage Object Viewer role at an appropriate scope.
3. Configure a workload to use the service account.
4. Authenticate using Application Default Credentials.
5. Read an approved object.
6. Attempt an operation outside the assigned permissions.
7. Review Cloud Audit Logs.
8. Document the identity's permissions.

Expected result:

The workload uses a dedicated Google Cloud service identity with limited access.

# 🗁 Practical Lab: Workload Identity Federation

**Objective**

Understand how an external CI/CD workload can authenticate without a long-lived cloud credential.

Tasks:

1. Identify the external identity provider.
2. Define the trusted issuer.
3. Configure the expected audience.
4. Restrict the subject to the intended repository or workload.
5. Configure the cloud federation trust.
6. Associate the federated identity with a narrowly scoped cloud role or service account.
7. Run a test pipeline.
8. Verify token exchange.
9. Confirm that unrelated workloads cannot use the same trust configuration.

Expected result:

An external workload obtains short-lived cloud credentials through a validated federation relationship.

# 🗁 Service Account Review Checklist

* [ ] Every service identity has a documented business purpose.
* [ ] Every identity has an accountable owner.
* [ ] Permissions follow least privilege.
* [ ] Development and production identities are separated.
* [ ] Managed identity or federation is used where supported.
* [ ] Long-lived credentials are avoided.
* [ ] Trust relationships are narrowly scoped.
* [ ] Impersonation permissions are restricted.
* [ ] Credential rotation is documented.
* [ ] Audit logging is enabled.
* [ ] Unused identities are removed.
* [ ] Access is periodically reviewed.
* [ ] Application owners understand the identity lifecycle.

# 🗁 Knowledge Check

1. What is a cloud service account?
2. How does a workload identity differ from a human identity?
3. Why should applications avoid using personal administrator credentials?
4. What is an AWS IAM role?
5. What is an AWS trust policy?
6. What is an EC2 instance profile?
7. What is a Lambda execution role?
8. What are IRSA and EKS Pod Identity?
9. What is an Azure managed identity?
10. How do system-assigned and user-assigned managed identities differ?
11. What is a Microsoft Entra service principal?
12. What is a Google Cloud service account?
13. What is service account impersonation?
14. What is Workload Identity Federation?
15. Why should external workload trust be narrowly scoped?
16. What risks are associated with long-lived service account keys?
17. Why should service identities have owners?
18. Why should different environments use separate identities?
19. What events should be monitored for workload identities?
20. How should unused service identities be retired?

# 🗁 Summary

Service accounts and workload identities provide non-human identities for applications, services, and automated processes.

AWS commonly uses IAM roles, Azure provides managed identities and service principals, and Google Cloud provides service accounts.

Modern cloud identity designs should favor temporary credentials, managed identity mechanisms, and workload identity federation over long-lived credentials.

Every service identity should have a documented owner, narrowly scoped permissions, a defined lifecycle, and appropriate audit monitoring.

The next section explores Role-Based Access Control (RBAC) and how permissions can be organized into reusable roles.
