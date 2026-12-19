# Google Cloud IAM Users

Google Cloud Identity and Access Management (IAM) controls who can access Google Cloud resources and what actions they can perform.

An IAM user represents an identity that can authenticate to Google Cloud and receive permissions through IAM policies.

Google Cloud does not maintain a separate local username and password database for ordinary human IAM users. Instead, it uses Google identities, such as Google Workspace accounts, Cloud Identity accounts, and supported federated identities.

Understanding IAM users is essential for securing projects, managing teams, controlling access, and implementing least-privilege security.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud IAM users.
* Identify Google Cloud principals.
* Understand human and workload identities.
* Explain the relationship between users, groups, and IAM roles.
* Add users to Google Cloud projects.
* Assign and remove IAM permissions.
* Understand IAM policy inheritance.
* Manage access through Google Groups.
* Understand workforce identity federation.
* Audit and troubleshoot user permissions.

# 🗁 What Is a Google Cloud IAM User?

An IAM user is a human identity that receives permissions to access Google Cloud resources.

Examples include:

* Cloud administrators.
* Software developers.
* Database administrators.
* Security engineers.
* DevOps engineers.
* Project managers.
* External contractors.

A user can access resources only when the required permissions are granted through applicable IAM policies.

Example:

```text
User: developer@example.com
Project: production-project
Role: roles/viewer
```

The user can view supported project resources but cannot automatically modify them.

# 🗁 Google Cloud Principals

A principal is an identity that can be granted access through an IAM policy.

Google Cloud supports several principal types.

| Principal | Description | Example |
|---|---|---|
| Google Account | Individual Google identity | <developer@gmail.com> |
| Workspace identity | Organization-managed user | <developer@example.com> |
| Cloud Identity identity | Organization-managed identity | <engineer@example.com> |
| Google Group | Collection of identities | <developers@example.com> |
| Service account | Workload identity | <app-runtime@project-id.iam.gserviceaccount.com> |
| Workforce identity | Federated external workforce identity | Principal from an external identity provider |
| Workload identity | Federated workload identity | External CI/CD workload |

Principals are represented in IAM policies using identifiers appropriate to their identity type.

# 🗁 Google Workspace and Cloud Identity

Google Workspace and Cloud Identity provide organization-managed identities.

Google Workspace primarily provides productivity and collaboration services alongside identity management.

Cloud Identity provides identity and device management capabilities without requiring the full Google Workspace productivity subscription.

Organizations can use these identities to manage access to Google Cloud resources.

Examples:

```text
admin@example.com
developer@example.com
security@example.com
```

An organization can manage these accounts centrally through its identity administration environment.

# 🗁 Google Account vs IAM User

A Google Account is an identity used to authenticate with Google services.

An IAM user is a principal represented by that identity when access is granted to Google Cloud resources.

These concepts are related but not identical.

| Concept | Purpose |
|---|---|
| Google Account | Authenticates an individual |
| IAM principal | Represents an identity in an access policy |
| IAM role | Defines a collection of permissions |
| IAM policy | Binds principals to roles on resources |

Creating a Google Account does not automatically grant access to a Google Cloud project.

# 🗁 IAM Authorization Architecture

Google Cloud IAM evaluates the permissions associated with a principal when that principal attempts to access a resource.

```mermaid
flowchart TD
    A["Human User"] --> B["Google Identity"]
    B --> C["Authentication"]
    C --> D["IAM Policy Evaluation"]
    D --> E["Principal and Role Binding"]
    E --> F["Resource Permission Check"]
    F --> G["Access Granted or Denied"]
```

Authentication establishes who the user is.

Authorization determines what the user is allowed to do.

# 🗁 IAM Users, Groups, and Roles

Organizations should avoid assigning every permission individually to every employee.

Google Groups can simplify access management by grouping users according to responsibilities.

Example:

```text
Organization
│
├── developers@example.com
│   ├── developer1@example.com
│   ├── developer2@example.com
│   └── developer3@example.com
│
├── administrators@example.com
│   ├── admin1@example.com
│   └── admin2@example.com
│
└── auditors@example.com
    ├── auditor1@example.com
    └── auditor2@example.com
```

An IAM role can be assigned to a group instead of assigning it separately to every member.

```mermaid
flowchart TD
    A["Google Group: Developers"] --> B["IAM Role: Viewer"]
    B --> C["Google Cloud Project"]
    D["Developer 1"] --> A
    E["Developer 2"] --> A
    F["Developer 3"] --> A
```

When a user joins or leaves the group, their inherited group-based access changes accordingly.

# 🗁 Adding a User to a Google Cloud Project

A user must receive an appropriate IAM role before accessing protected project resources.

You can add a principal through the Google Cloud Console.

Steps:

1. Open the Google Cloud Console.
2. Select the required project.
3. Navigate to IAM and Admin.
4. Open the IAM page.
5. Select Grant Access.
6. Enter the user's email address.
7. Select an appropriate role.
8. Save the policy changes.

The selected role determines which permissions the user receives.

# 🗁 Adding a User Using Google Cloud CLI

Use the following command to grant a project-level role:

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

Replace `PROJECT_ID` with the actual project ID.

The principal format for an individual user is:

```text
user:EMAIL_ADDRESS
```

For example:

```text
user:developer@example.com
```

The command adds an IAM policy binding to the project.

# 🗁 Assigning Developer Access

A developer may need permissions to deploy applications, inspect logs, or manage specific resources.

Avoid granting broad administrative access when narrower predefined or custom roles are sufficient.

Example:

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

Additional permissions should be granted according to the developer's actual responsibilities.

For example, a deployment workflow may require separate permissions for Cloud Run, Artifact Registry, Cloud Build, and service account usage.

# 🗁 Viewing Project IAM Policies

Retrieve the IAM policy for a project:

```bash
gcloud projects get-iam-policy PROJECT_ID
```

Example output:

```yaml
bindings:
- members:
  - user:developer@example.com
  role: roles/viewer

- members:
  - user:admin@example.com
  role: roles/owner

version: 1
```

This output shows the principals associated with project-level role bindings.

The complete effective access of a principal may also depend on inherited policies, resource-level policies, group membership, and other applicable authorization controls.

# 🗁 Removing a User's Project Access

Remove a specific role binding:

```bash
gcloud projects remove-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

This removes the specified project-level binding.

It does not automatically remove access granted through:

* Google Groups.
* Organization-level IAM policies.
* Folder-level IAM policies.
* Resource-level IAM policies.
* Other applicable identity or access mechanisms.

Access reviews should examine all relevant sources of permissions.

# 🗁 IAM Role Types

Google Cloud provides different categories of IAM roles.

| Role Type | Description |
|---|---|
| Basic roles | Broad project-level roles such as Owner, Editor, and Viewer |
| Predefined roles | Google-managed collections of service-specific permissions |
| Custom roles | Organization-defined or project-defined permission collections |

Examples of predefined roles:

```text
roles/viewer
roles/editor
roles/owner
roles/compute.viewer
roles/storage.objectViewer
roles/run.viewer
```

Basic roles are broad. Prefer predefined or custom roles that grant only the permissions required.

# 🗁 IAM Policy Inheritance

IAM policies can be attached at different levels of the Google Cloud resource hierarchy.

The hierarchy is:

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

Permissions granted at a higher level can be inherited by descendant resources.

```mermaid
flowchart TD
    A["Organization IAM Policy"] --> B["Folder IAM Policy"]
    B --> C["Project IAM Policy"]
    C --> D["Resource IAM Policy"]
    A --> E["Inherited Permissions"]
    B --> E
    C --> E
```

For example, a user granted a role at the organization level may receive the corresponding permissions across descendant projects.

An organization-level binding should therefore be reviewed carefully.

# 🗁 Google Groups for Access Management

Google Groups provide a scalable way to manage access for teams.

Example group:

```text
developers@example.com
```

Grant a role to the group:

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="group:developers@example.com" \
  --role="roles/viewer"
```

The principal format for a group is:

```text
group:GROUP_EMAIL_ADDRESS
```

Benefits include:

* Centralized access administration.
* Simplified onboarding.
* Simplified offboarding.
* Consistent team permissions.
* Reduced policy duplication.
* Easier access reviews.

Group membership must be managed through the identity administration system responsible for the group.

# 🗁 Workforce Identity Federation

Workforce Identity Federation allows organizations to use external identity providers for workforce authentication.

Supported identity providers can include enterprise identity platforms such as Microsoft Entra ID and other compatible OpenID Connect or SAML providers.

This approach can reduce the need to create and maintain separate Google identities for external workforce users.

```mermaid
flowchart TD
    A["Employee"] --> B["External Identity Provider"]
    B --> C["Authentication"]
    C --> D["Workforce Identity Federation"]
    D --> E["Google Cloud IAM"]
    E --> F["Cloud Resource"]
```

Workforce identity federation is useful for:

* External contractors.
* Enterprise identity integration.
* Centralized authentication.
* Organizations using multiple identity providers.
* Reducing long-lived credential dependencies.

Federated principals use principal identifiers rather than ordinary `user:email` identifiers.

# 🗁 User Authentication and Authorization

Authentication and authorization are separate security processes.

**Authentication**

Verifies the identity of a user.

Examples:

* Password authentication.
* Multi-factor authentication.
* Security keys.
* Federated identity authentication.

**Authorization**

Determines whether the authenticated principal can perform an operation.

Examples:

* Viewing a Compute Engine instance.
* Creating a Cloud Storage bucket.
* Deploying a Cloud Run service.
* Managing IAM policies.

```mermaid
sequenceDiagram
    participant U as User
    participant I as Identity Provider
    participant G as Google Cloud IAM
    participant R as Cloud Resource

    U->>I: Authenticate
    I-->>U: Identity Verified
    U->>G: Request Resource Access
    G->>G: Evaluate IAM Policies
    G->>R: Authorize Operation
    R-->>U: Response
```

# 🗁 Multi-Factor Authentication

Multi-factor authentication (MFA) adds an additional authentication factor beyond a password.

Common factors include:

* Authenticator applications.
* Security keys.
* Passkeys.
* Supported device-based verification methods.

Organizations should enforce appropriate authentication policies through their identity administration environment.

MFA strengthens account security but does not replace IAM authorization controls.

# 🗁 Least-Privilege Access

Least privilege means granting only the permissions necessary to perform an assigned responsibility.

For example:

| User Responsibility | Appropriate Access Approach |
|---|---|
| View project resources | Viewer or narrower service-specific roles |
| Inspect Cloud Storage objects | Storage object viewing permissions |
| Deploy Cloud Run services | Required deployment and supporting service permissions |
| Manage Compute Engine instances | Relevant Compute Engine roles |
| Administer IAM | Carefully controlled IAM administration roles |

Avoid assigning Owner or Editor to ordinary users simply because it is convenient.

# 🗁 Temporary and External User Access

Temporary users and contractors should receive access appropriate to their assignment.

Recommended practices:

* Use organization-managed identities where possible.
* Prefer group-based access.
* Grant narrowly scoped roles.
* Review access regularly.
* Remove access when the assignment ends.
* Use federation where appropriate.
* Avoid sharing individual accounts.
* Monitor privileged activity.

Temporary access should have a defined owner and review process.

# 🗁 Auditing IAM Users

IAM access should be reviewed regularly.

Useful commands:

```bash
gcloud projects get-iam-policy PROJECT_ID
```

Inspect organization policies and inherited access using the appropriate resource-level IAM commands and administrative tools.

Cloud Audit Logs can help identify administrative changes and resource access activity.

Important audit activities include:

* New principal additions.
* Role assignment changes.
* Privilege escalation.
* User removal.
* Group membership changes.
* Service account impersonation.
* Changes to IAM policies.

# 🗁 Troubleshooting IAM User Access

Common IAM user problems include:

| Problem | Possible Cause | Solution |
|---|---|---|
| User cannot access project | No applicable IAM binding | Grant an appropriate role |
| Permission denied | Required permission is missing | Review the required permission and role |
| User cannot view resource | Role does not include viewing permission | Assign a suitable role |
| Group access not working | User is not a group member | Verify group membership |
| Access remains after role removal | Permission inherited from another level | Review inherited and resource-level policies |
| Federated user cannot access resources | Federation mapping or principal binding issue | Inspect provider configuration and principal identifiers |
| User cannot deploy resources | Missing supporting permissions | Review deployment dependencies and required roles |
| IAM update fails | Insufficient policy modification permissions | Verify the administrator's permissions |

# 🗁 Practical Lab: Manage IAM Users

**Requirements**

* An existing Google Cloud project.
* Google Cloud CLI.
* A Google identity with permission to modify project IAM policies.

**Step 1: Set the project**

```bash
gcloud config set project PROJECT_ID
```

**Step 2: Inspect the current IAM policy**

```bash
gcloud projects get-iam-policy PROJECT_ID
```

**Step 3: Add a developer as a viewer**

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

**Step 4: Verify the binding**

```bash
gcloud projects get-iam-policy PROJECT_ID
```

**Step 5: Grant access to a development group**

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="group:developers@example.com" \
  --role="roles/viewer"
```

**Step 6: Remove the individual user binding**

```bash
gcloud projects remove-iam-policy-binding PROJECT_ID \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

**Step 7: Verify the updated policy**

```bash
gcloud projects get-iam-policy PROJECT_ID
```

Confirm that the individual user binding has been removed while the group binding remains.

# 🗁 Knowledge Check

1. What is Google Cloud IAM?
2. What is an IAM principal?
3. What is the difference between a Google Account and an IAM principal?
4. What is Google Workspace?
5. What is Cloud Identity?
6. What is the difference between authentication and authorization?
7. How do you grant a user access to a Google Cloud project?
8. What is the purpose of an IAM role?
9. What are basic, predefined, and custom roles?
10. Why should broad basic roles be used carefully?
11. What is the purpose of Google Groups?
12. How can a group receive project-level permissions?
13. What is IAM policy inheritance?
14. How do you remove a user's project-level role binding?
15. Why might a user retain access after a project-level binding is removed?
16. What is workforce identity federation?
17. What is multi-factor authentication?
18. What does least-privilege access mean?
19. How can IAM policy changes be audited?
20. What steps would you take to troubleshoot a permission-denied error?

# 🗁 Official Documentation

* [Google Cloud IAM Overview](https://cloud.google.com/iam/docs/overview)
* [IAM Principals](https://cloud.google.com/iam/docs/principal-identifiers)
* [IAM Roles](https://cloud.google.com/iam/docs/roles-overview)
* [IAM Policies](https://cloud.google.com/iam/docs/policies)
* [Granting, Changing, and Revoking Access](https://cloud.google.com/iam/docs/granting-changing-revoking-access)
* [Google Cloud Resource Hierarchy](https://cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy)
* [Google Groups](https://support.google.com/a/answer/9400082)
* [Workforce Identity Federation](https://cloud.google.com/iam/docs/workforce-identity-federation)
* [IAM Best Practices](https://cloud.google.com/iam/docs/using-iam-securely)
* [Cloud Audit Logs](https://cloud.google.com/logging/docs/audit)
