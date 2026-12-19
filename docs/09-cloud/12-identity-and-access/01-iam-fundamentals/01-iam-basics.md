# 🗁 IAM Basics

Identity and Access Management (IAM) is the framework of technologies, policies, and processes used to identify entities and control their access to digital resources.

In cloud computing, IAM determines:

* Who can access cloud resources.
* How an identity proves who it is.
* Which actions an identity can perform.
* Which resources an identity can access.
* Under what conditions access is permitted.
* How access activity is recorded and reviewed.

For example, a developer may be allowed to deploy an application to a development environment but prohibited from modifying production security policies.

IAM makes these distinctions possible through identities, authentication mechanisms, roles, permissions, and policies.

# 🗁 What Is an Identity?

An identity is a representation of an entity that can interact with a system.

An identity may represent a person, application, service, device, or external organization.

Examples:

| Identity | Description |
|---|---|
| Human user | Employee accessing a cloud console |
| Application identity | Backend API accessing a database |
| Service identity | Automated backup process |
| Device identity | Registered corporate laptop |
| External identity | Partner accessing shared resources |
| Workload identity | Containerized application accessing cloud services |

An identity usually has associated attributes, credentials, authentication methods, and permissions.

# 🗁 What Is Access Management?

Access management controls how authenticated identities interact with resources.

It defines which operations are permitted and which are denied.

Examples:

* Read an object from cloud storage.
* Create a virtual machine.
* Modify a database.
* Deploy an application.
* View monitoring dashboards.
* Manage identity policies.

Access management generally uses authorization policies, roles, permissions, and contextual conditions.

# 🗁 Identity vs Account vs Principal

These terms are related but have different meanings.

| Term | Meaning | Example |
|---|---|---|
| Identity | Representation of an entity | Developer identity |
| Account | A managed login or account record | Employee cloud account |
| Principal | An entity recognized by an authorization system | IAM user, role session, service identity |
| Credential | Evidence used to authenticate | Password, token, certificate |
| Session | An authenticated interaction period | Temporary cloud console session |
| Resource | An object being accessed | Storage bucket or database |

The exact terminology differs between cloud providers and identity systems.

# 🗁 IAM Core Components

A typical IAM system includes several components.

**Identity**

Represents a person or workload.

**Credential**

Used to prove identity during authentication.

**Authentication**

Verifies the identity.

**Authorization**

Determines permitted actions.

**Role**

Groups permissions into an assignable access profile or assumable identity, depending on the platform.

**Policy**

Defines access rules.

**Permission**

Specifies an allowed or denied operation.

**Resource**

The object being protected.

**Audit log**

Records authentication, authorization, and administrative events where supported.

# 🗁 IAM Architecture

A simplified IAM architecture contains an identity, authentication process, authorization engine, policy, and protected resource.

```mermaid
flowchart TD
    Principal[Identity or Principal]
    Credential[Credentials]
    Auth[Authentication]
    Context[Request Context]
    Policy[Access Policies]
    Decision{Authorization Decision}
    Resource[Cloud Resource]
    Audit[Audit Logging]

    Principal --> Credential
    Credential --> Auth
    Auth --> Context
    Context --> Policy
    Policy --> Decision
    Decision -->|Allow| Resource
    Decision -->|Deny| Resource
    Auth --> Audit
    Policy --> Audit
    Decision --> Audit
```

# 🗁 Authentication

Authentication verifies that an identity is genuine.

It answers:

**Who are you?**

Common authentication methods include:

* Passwords.
* Multi-factor authentication.
* Security keys.
* Biometric authentication.
* Digital certificates.
* Federated identity tokens.
* Workload identity credentials.

Example:

A cloud administrator signs in using an organizational account and completes an additional authentication challenge.

# 🗁 Authentication Factors

Authentication factors are commonly grouped into three categories.

| Factor | Description | Example |
|---|---|---|
| Something you know | Information known by the user | Password or PIN |
| Something you have | A physical or logical possession | Security key or authenticator device |
| Something you are | A biometric characteristic | Fingerprint or facial recognition |

Multi-factor authentication combines factors from different categories.

Using a password and a second password does not provide true multi-factor authentication because both belong to the same category.

# 🗁 Authorization

Authorization determines whether an authenticated identity can perform a requested action.

It answers:

**What are you allowed to do?**

Example:

A developer authenticates successfully but requests permission to delete a production database.

The authorization system evaluates the developer's permissions and denies the operation if the required permission is absent.

Authorization commonly evaluates:

* Principal.
* Requested action.
* Target resource.
* Applicable policies.
* Resource attributes.
* Request context.
* Explicit allow or deny rules.

# 🗁 Authentication vs Authorization

| Feature | Authentication | Authorization |
|---|---|---|
| Purpose | Verify identity | Control access |
| Main question | Who are you? | What can you do? |
| Happens | Before protected access | When access is evaluated |
| Uses | Passwords, tokens, certificates | Roles, policies, permissions |
| Failure result | Authentication failure | Access denied |
| Example | Verify administrator login | Allow administrator to create a VM |

```mermaid
flowchart TD
    User[User]
    Login[Authentication]
    Verified{Identity Valid?}
    Access[Authorization]
    Allowed{Permission Granted?}
    Resource[Access Resource]
    Denied[Reject Request]

    User --> Login
    Login --> Verified
    Verified -->|No| Denied
    Verified -->|Yes| Access
    Access --> Allowed
    Allowed -->|Yes| Resource
    Allowed -->|No| Denied
```

# 🗁 What Is a Permission?

A permission defines an operation that an identity may perform on a resource.

Examples:

| Permission | Meaning |
|---|---|
| `storage.objects.get` | Read a storage object in systems using this permission name |
| `storage.objects.create` | Create a storage object |
| `ec2:StartInstances` | Start an Amazon EC2 instance |
| `ec2:DescribeInstances` | Describe Amazon EC2 instances |
| `Microsoft.Compute/virtualMachines/read` | Read Azure virtual machine information |
| `Microsoft.Compute/virtualMachines/start/action` | Start an Azure virtual machine |

Permission names and syntax are provider-specific.

A permission may apply to one resource, a resource group, a project, a subscription, or a broader scope.

# 🗁 What Is a Policy?

A policy defines rules that determine whether access is allowed or denied.

A policy may specify:

* Principal.
* Action.
* Resource.
* Effect.
* Conditions.
* Contextual restrictions.

For example, an organization may allow developers to read application logs but prohibit them from deleting the logging infrastructure.

Policies can be attached to identities, roles, resources, or organizational boundaries depending on the cloud platform.

# 🗁 Policy-Based Access Control

A simplified access policy contains:

| Element | Example |
|---|---|
| Principal | Developer |
| Action | Read application logs |
| Resource | Production log group |
| Effect | Allow |
| Condition | Approved environment |

The authorization engine evaluates the applicable rules before granting access.

# 🗁 Identity and Resource Relationship

IAM controls interactions between principals and resources.

```mermaid
flowchart LR
    Developer[Developer Identity]
    API[Application Identity]
    Role[Assigned Role]
    Policy[Permission Policy]
    Storage[Object Storage]
    Database[Database]
    Logs[Monitoring Logs]

    Developer --> Role
    API --> Role
    Role --> Policy
    Policy --> Storage
    Policy --> Database
    Policy --> Logs
```

A role or policy should grant only the access required by its assigned identities.

# 🗁 Types of IAM Identities

# 🗁 Human Identities

Human identities represent people who interact with cloud systems.

Examples:

* Developers.
* System administrators.
* Security analysts.
* Database administrators.
* Auditors.
* Operations engineers.

Human identities are generally managed through an organizational identity provider or cloud identity service.

Recommended controls:

* Individual accounts.
* MFA.
* Role-based access.
* Access reviews.
* Account lifecycle management.
* Privileged access controls.
* Authentication monitoring.

# 🗁 Application Identities

Application identities allow software components to authenticate to other systems.

Examples:

* Backend API accessing a database.
* Web application accessing object storage.
* Payment service calling an internal API.
* Application accessing a message queue.

Applications should use dedicated identities rather than employee credentials.

# 🗁 Service Identities

Service identities represent automated processes or platform services.

Examples:

* Backup jobs.
* Monitoring agents.
* Scheduled automation.
* Deployment pipelines.
* Data processing jobs.

Service identities should have narrowly scoped permissions and controlled credential lifecycles.

# 🗁 Workload Identities

A workload identity represents an application or workload running in a cloud environment.

Examples:

* Virtual machine application.
* Kubernetes pod.
* Serverless function.
* Containerized microservice.

Workload identity mechanisms allow applications to access cloud resources without embedding long-lived credentials in source code or deployment artifacts.

# 🗁 Device Identities

Device identities represent registered devices.

Examples:

* Corporate laptops.
* Managed mobile devices.
* Servers.
* Network appliances.

Device identity and device compliance signals can contribute to conditional access decisions.

# 🗁 IAM Access Models

Different access control models define how permissions are assigned.

# 🗁 Role-Based Access Control

Role-Based Access Control (RBAC) assigns permissions through roles.

Example:

* Developer role.
* Administrator role.
* Auditor role.
* Read-only role.

Users receive permissions through their assigned roles.

# 🗁 Attribute-Based Access Control

Attribute-Based Access Control (ABAC) evaluates attributes associated with the principal, resource, action, and environment.

Example:

A user may access a resource only when:

* The user belongs to the engineering department.
* The resource belongs to the development environment.
* The request originates from an approved network.
* The requested action is permitted.

# 🗁 Policy-Based Access Control

Policy-Based Access Control (PBAC) uses explicit policy rules to evaluate access requests.

Policies can incorporate identities, roles, resources, attributes, and contextual conditions.

# 🗁 Access Control Model Comparison

| Model | Access Decision | Example |
|---|---|---|
| RBAC | Assigned role | Developer role can deploy applications |
| ABAC | Evaluated attributes | Engineering users can access development resources |
| PBAC | Policy evaluation | Allow access only during approved conditions |

These models can be combined in cloud IAM systems.

# 🗁 Least Privilege

Least privilege means granting an identity only the permissions required to perform its responsibilities.

Example:

A monitoring application needs permission to read metrics and logs.

It does not need permission to:

* Delete virtual machines.
* Modify IAM policies.
* Create administrator accounts.
* Change network routing.
* Delete databases.

Least privilege reduces the impact of compromised identities and accidental operations.

# 🗁 Deny by Default

Deny by default means that access is not granted unless an applicable authorization rule allows it.

This principle prevents unrestricted access when no explicit permission has been assigned.

An explicit deny rule, when supported, may override an otherwise applicable allow rule.

# 🗁 Separation of Duties

Separation of duties divides sensitive responsibilities between different identities or teams.

Example:

* Developers create deployment requests.
* Release managers approve production deployments.
* Deployment identities execute approved releases.
* Auditors review deployment records.

This reduces the risk of unauthorized changes and misuse of privileges.

# 🗁 IAM Identity Lifecycle

Identity lifecycle management controls identities from creation to retirement.

Typical stages:

1. Identity request.
2. Identity verification.
3. Approval.
4. Account provisioning.
5. Role assignment.
6. Authentication.
7. Access review.
8. Permission modification.
9. Suspension or deactivation.
10. Final removal and evidence retention.

```mermaid
flowchart TD
    Request[Identity Request]
    Verify[Verify Identity]
    Approve[Approve Access]
    Create[Create Identity]
    Assign[Assign Permissions]
    Active[Active Identity]
    Review[Periodic Review]
    Change{Access Required?}
    Update[Update Permissions]
    Disable[Disable Identity]
    Archive[Retain Required Records]

    Request --> Verify
    Verify --> Approve
    Approve --> Create
    Create --> Assign
    Assign --> Active
    Active --> Review
    Review --> Change
    Change -->|Yes| Update
    Update --> Active
    Change -->|No| Disable
    Disable --> Archive
```

# 🗁 Cloud IAM Terminology

| Term | Meaning |
|---|---|
| Principal | Entity requesting access |
| Identity Provider | System responsible for authenticating identities |
| Credential | Authentication material |
| Token | Digitally represented authentication or authorization information |
| Session | Time-bounded authenticated interaction |
| Role | Collection of permissions or an assumable identity |
| Policy | Rules governing access |
| Permission | Specific authorized operation |
| Scope | Boundary within which access applies |
| Trust Relationship | Configuration defining which identities may assume or use another identity |
| Federation | Trust between identity systems |
| SSO | Single Sign-On |
| MFA | Multi-Factor Authentication |
| JIT Access | Just-in-Time access |
| PAM | Privileged Access Management |

# 🗁 IAM Across AWS, Azure, and Google Cloud

# 🗁 AWS IAM

AWS Identity and Access Management controls access to AWS services and resources.

Important concepts:

* IAM users.
* IAM groups.
* IAM roles.
* IAM policies.
* Trust policies.
* Permission boundaries.
* Resource-based policies.
* Temporary security credentials.

Example: list IAM users.

```bash
aws iam list-users
```

List IAM roles:

```bash
aws iam list-roles
```

List attached policies for a user:

```bash
aws iam list-attached-user-policies \
  --user-name <user-name>
```

Inspect an IAM policy:

```bash
aws iam get-policy \
  --policy-arn <policy-arn>
```

AWS IAM policy example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::example-bucket/*"
    }
  ]
}
```

This policy allows the specified object-read operation on objects in the example bucket. It does not grant permission to list the bucket or perform other operations.

# 🗁 Microsoft Azure IAM

Azure uses Microsoft Entra ID for identity and authentication capabilities and Azure RBAC for authorization to Azure resources.

Important concepts:

* Entra ID users.
* Groups.
* Service principals.
* Managed identities.
* Azure role definitions.
* Role assignments.
* Management groups.
* Subscriptions.
* Resource groups.
* Resources.

List Azure role assignments:

```bash
az role assignment list \
  --all \
  --output table
```

List users:

```bash
az ad user list \
  --output table
```

List groups:

```bash
az ad group list \
  --output table
```

Inspect available role definitions:

```bash
az role definition list \
  --output table
```

Azure role assignment example:

```bash
az role assignment create \
  --assignee <principal-id> \
  --role "Reader" \
  --scope <resource-scope>
```

This grants the Reader role at the specified scope, subject to the applicable Azure RBAC behavior and organizational restrictions.

# 🗁 Google Cloud IAM

Google Cloud IAM controls access to Google Cloud resources.

Important concepts:

* Google identities.
* Service accounts.
* IAM roles.
* IAM policy bindings.
* Organization policies.
* Resource hierarchy.
* Conditional IAM policies.

List project IAM policy:

```bash
gcloud projects get-iam-policy <project-id>
```

List service accounts:

```bash
gcloud iam service-accounts list
```

List project resources and related access information using supported Cloud Asset Inventory queries and IAM inspection tools.

Example: grant a role to a principal:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

This grants the Viewer role at the project level. A narrower resource scope may be preferable when supported and appropriate.

# 🗁 Cloud Provider IAM Comparison

| Capability | AWS | Azure | Google Cloud |
|---|---|---|---|
| Identity management | IAM and IAM Identity Center | Microsoft Entra ID | Cloud IAM and Cloud Identity |
| Human identities | IAM or federated identities | Entra ID users | Google identities or federation |
| Workload identities | IAM roles | Managed identities and service principals | Service accounts and workload identity federation |
| Permission structure | IAM policies | Role definitions and assignments | IAM roles and policy bindings |
| Resource hierarchy | Organization, account, resource | Management group, subscription, resource group, resource | Organization, folder, project, resource |
| Policy conditions | Supported IAM policy conditions | Conditional access and supported authorization conditions | IAM conditions |
| Audit | CloudTrail | Entra and Azure Activity logs | Cloud Audit Logs |

# 🗁 IAM Best Practices

* Use individual identities for people.
* Prefer centralized workforce identity management.
* Enforce MFA for privileged access.
* Apply least privilege.
* Use groups and roles for consistent permission assignment.
* Separate human and workload identities.
* Prefer short-lived credentials where supported.
* Avoid embedding credentials in applications.
* Restrict privileged role assignments.
* Review access regularly.
* Monitor identity and policy changes.
* Automate identity deprovisioning.
* Document emergency access procedures.
* Test authorization boundaries.

# 🗁 Common IAM Mistakes

**Using one shared administrator account**

Shared identities reduce accountability and make activity attribution difficult.

**Granting excessive permissions**

Broad permissions increase the impact of compromised credentials.

**Using long-lived access keys unnecessarily**

Long-lived credentials increase the exposure window when compromised.

**Ignoring inactive accounts**

Unused identities can become overlooked access paths.

**Mixing human and application credentials**

Application access should not depend on an employee's personal credentials.

**Failing to review role assignments**

Permissions may remain after responsibilities change.

**Trusting network location alone**

Network location does not prove that an identity or device is trustworthy.

**Failing to audit IAM changes**

Unmonitored policy changes can create unauthorized access.

# 🗁 Practical Lab: Design a Basic IAM Model

**Objective**

Design an IAM model for a small cloud engineering team.

Assume the organization has:

* Two developers.
* One cloud administrator.
* One security analyst.
* One auditor.
* One backend application.
* One database.
* One deployment pipeline.

Create the following identity inventory:

| Identity | Type | Responsibility |
|---|---|---|
| Developer A | Human | Application development |
| Developer B | Human | Application development |
| Cloud Administrator | Human | Infrastructure administration |
| Security Analyst | Human | Security monitoring |
| Auditor | Human | Compliance review |
| Backend API | Workload | Database access |
| Deployment Pipeline | Workload | Application deployment |

Tasks:

1. Identify the resources each identity needs.
2. Define roles for human identities.
3. Create separate workload identities.
4. Assign the minimum required permissions.
5. Define authentication requirements.
6. Identify privileged operations.
7. Define access review frequency.
8. Document how access is revoked.

**Expected result**

A documented IAM model with identities, roles, permissions, and access governance procedures.

# 🗁 Practical Lab: Analyze an IAM Policy

**Objective**

Understand how an IAM policy controls access.

Consider this AWS IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::application-data/*"
    }
  ]
}
```

Tasks:

1. Identify the allowed actions.
2. Identify the target resource.
3. Determine whether the policy grants bucket listing.
4. Determine whether it grants object deletion.
5. Explain how the policy could be narrowed.
6. Identify additional policies or controls that may affect the final authorization decision.

Expected observations:

* Object read is allowed by this statement.
* Object write is allowed by this statement.
* Bucket listing is not granted by this statement.
* Object deletion is not granted by this statement.
* Other applicable policies, boundaries, organization controls, and explicit denies may affect the final decision.

# 🗁 IAM Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| User cannot sign in | Invalid credentials or authentication policy | Verify identity and authentication configuration |
| Access denied | Missing permission | Inspect applicable authorization policies |
| Application cannot access storage | Incorrect workload identity or resource policy | Verify identity and resource permissions |
| Role cannot be assumed | Incorrect trust relationship | Review trusted principals and conditions |
| Unexpected administrator access | Excessive role assignment | Audit and reduce privileged access |
| API authentication failure | Invalid or expired token | Validate issuer, audience, signature, and expiration |
| Disabled user still has access | Active sessions or alternate identities | Revoke sessions and inspect all access paths |
| Permission changes not visible | Cached credentials or propagation delay | Refresh credentials and verify effective access |
| Deployment pipeline fails | Missing deployment permissions | Identify the required actions and grant scoped access |

# 🗁 Knowledge Check

1. What is IAM?
2. What is the difference between an identity and a principal?
3. What is a credential?
4. What is authentication?
5. What is authorization?
6. How do roles and policies differ?
7. What is the purpose of a permission?
8. What is a workload identity?
9. Why should application identities be separated from human identities?
10. What is least privilege?
11. What does deny by default mean?
12. How does RBAC differ from ABAC?
13. What is identity lifecycle management?
14. Why should privileged access be monitored?
15. How do AWS IAM, Azure RBAC, and Google Cloud IAM differ?

# 🗁 Summary

IAM provides the mechanisms and processes needed to identify entities and control their access to cloud resources.

Its core components include identities, credentials, authentication, authorization, roles, policies, permissions, resources, and audit records.

A secure IAM implementation uses individual identities, strong authentication, least privilege, controlled workload access, role-based permissions, and continuous access reviews.

The next document explores authentication in detail, including authentication factors, MFA, credentials, tokens, and cloud authentication mechanisms.
