# Google Cloud IAM Permissions

Google Cloud Identity and Access Management (IAM) permissions define the individual operations that a principal is allowed to perform on Google Cloud resources.

A permission represents authorization to perform a specific action, such as viewing a Compute Engine instance, creating a Cloud Storage object, or updating a Cloud Run service.

Permissions are the foundation of Google Cloud authorization. They are grouped into roles, and roles are granted to principals through IAM policies.

Understanding permissions is essential for designing secure cloud environments, implementing least privilege, troubleshooting access failures, and controlling administrative capabilities.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud IAM permissions.
* Explain the relationship between permissions and roles.
* Interpret permission naming conventions.
* Understand permission checks.
* Inspect permissions included in IAM roles.
* Understand resource-level authorization.
* Test IAM permissions.
* Understand inherited permissions.
* Work with IAM Conditions and deny policies.
* Troubleshoot permission-denied errors.
* Apply least-privilege authorization practices.

# 🗁 What Is an IAM Permission?

An IAM permission specifies whether a principal can perform a particular operation on a Google Cloud resource.

Examples:

```text
compute.instances.get
compute.instances.list
compute.instances.start
storage.objects.get
storage.objects.create
storage.objects.delete
run.services.get
run.services.update
```

Each permission represents a specific authorization capability.

Permissions are not normally assigned directly to principals. Instead, they are included in roles, and those roles are granted through IAM policy bindings.

# 🗁 IAM Authorization Architecture

Google Cloud authorization involves several components:

```mermaid
flowchart TD
    A["Principal"] --> B["Access Request"]
    B --> C["IAM Authorization"]
    C --> D["Evaluate Applicable Policies"]
    D --> E["Evaluate Permissions"]
    E --> F{"Access Allowed?"}
    F -->|Yes| G["Perform Operation"]
    F -->|No| H["Permission Denied"]
```

The authorization system evaluates applicable access policies and permissions before allowing an operation.

An IAM permission alone does not grant access. The principal must receive an appropriate role containing that permission through an applicable policy binding.

# 🗁 Permission Naming Convention

Google Cloud permissions generally use a structured naming convention.

Example:

```text
compute.instances.get
```

The components represent:

| Component | Meaning |
|---|---|
| `compute` | Google Cloud service |
| `instances` | Resource category |
| `get` | Operation |

Another example:

```text
storage.objects.delete
```

This identifies a permission associated with deleting Cloud Storage objects.

Permission names are identifiers, not executable commands.

# 🗁 Common Permission Operations

Google Cloud permissions frequently use operation names such as:

| Operation | General Meaning |
|---|---|
| `get` | Retrieve a specific resource |
| `list` | List resources |
| `create` | Create a resource |
| `update` | Modify a resource |
| `delete` | Delete a resource |
| `setIamPolicy` | Modify an IAM policy |
| `getIamPolicy` | Read an IAM policy |
| `use` | Use a supported resource |
| `start` | Start a resource |
| `stop` | Stop a resource |

The meaning and availability of an operation depend on the service and resource.

For example, `compute.instances.start` applies to starting Compute Engine instances, while another service may expose different lifecycle operations.

# 🗁 Permission vs Role

A permission represents an individual capability.

A role groups multiple permissions into a reusable collection.

| Permission | Role |
|---|---|
| Individual authorization capability | Collection of permissions |
| Defines a specific operation | Groups related capabilities |
| Not normally assigned directly | Assigned through IAM policy bindings |
| Example: `storage.objects.get` | Example: `roles/storage.objectViewer` |

Example:

```mermaid
flowchart TD
    A["IAM Role: Storage Object Viewer"]
    A --> B["storage.objects.get"]
    A --> C["storage.objects.list"]
    B --> D["Read Storage Objects"]
    C --> E["List Storage Objects"]
```

The exact permission set depends on the current role definition.

# 🗁 Common Google Cloud Permissions

The following examples illustrate permissions from different services.

| Service | Permission | Purpose |
|---|---|---|
| Compute Engine | `compute.instances.get` | View an instance |
| Compute Engine | `compute.instances.list` | List instances |
| Compute Engine | `compute.instances.start` | Start an instance |
| Compute Engine | `compute.instances.stop` | Stop an instance |
| Cloud Storage | `storage.objects.get` | Read an object |
| Cloud Storage | `storage.objects.create` | Create an object |
| Cloud Storage | `storage.objects.delete` | Delete an object |
| Cloud Run | `run.services.get` | View a service |
| Cloud Run | `run.services.update` | Update a service |
| Cloud Logging | `logging.logEntries.list` | List log entries |
| Secret Manager | `secretmanager.versions.access` | Access a secret version |

Some operations require additional permissions on related resources.

Always consult the relevant service documentation when designing access policies.

# 🗁 Permission Categories

Permissions can be understood by the types of operations they enable.

**Read permissions**

Allow principals to inspect supported resources.

Examples:

```text
compute.instances.get
storage.objects.get
run.services.get
```

**Create permissions**

Allow principals to create supported resources.

Examples:

```text
storage.objects.create
compute.instances.create
```

**Update permissions**

Allow principals to modify existing resources.

Examples:

```text
compute.instances.update
run.services.update
```

**Delete permissions**

Allow principals to remove supported resources.

Examples:

```text
storage.objects.delete
compute.instances.delete
```

**Administrative permissions**

Allow principals to perform sensitive administrative operations.

Examples:

```text
resourcemanager.projects.setIamPolicy
storage.buckets.setIamPolicy
```

These categories are conceptual. Actual permission names and authorization requirements vary by service.

# 🗁 Understanding Permission Dependencies

Some operations require more than one permission.

For example, creating a resource may require permission to create the resource and additional permissions to use associated resources.

A deployment workflow might require:

* Permission to create or update a service.
* Permission to use an artifact repository.
* Permission to act as a runtime service account.
* Permission to access required networking resources.

A permission-denied error can therefore originate from a supporting resource rather than the primary resource being deployed.

# 🗁 Permission Evaluation

When a principal requests access, Google Cloud evaluates applicable authorization policies.

Important factors include:

* The identity making the request.
* The target resource.
* Applicable allow policies.
* Applicable deny policies.
* IAM Conditions.
* Resource hierarchy and inherited policies.
* Service-specific authorization behavior.

A simplified authorization model is:

```mermaid
flowchart TD
    A["Incoming Request"] --> B["Identify Principal"]
    B --> C["Identify Target Resource"]
    C --> D["Evaluate Applicable Deny Policies"]
    D --> E{"Denied?"}
    E -->|Yes| F["Reject Request"]
    E -->|No| G["Evaluate Allow Policies"]
    G --> H["Check Role Permissions"]
    H --> I["Evaluate Conditions"]
    I --> J{"Authorized?"}
    J -->|Yes| K["Allow Operation"]
    J -->|No| F
```

This is a conceptual model. Google Cloud services can have additional authorization checks and service-specific access controls.

# 🗁 Allow Policies

Allow policies grant principals permissions through role bindings.

Example:

```yaml
bindings:
  - role: roles/storage.objectViewer
    members:
      - user:developer@example.com
```

This binding grants the role's permissions to the specified principal at the resource where the policy is applied.

The binding can also contain a condition.

# 🗁 Deny Policies

Deny policies prevent specified permissions from being exercised by applicable principals.

A deny policy can override an otherwise applicable allow grant.

For example, an organization might prohibit certain identities from deleting critical resources, even if an inherited role contains a deletion permission.

Deny policies are managed separately from allow-policy role bindings.

# 🗁 Resource-Level Permission Scope

Permissions are evaluated in relation to the resource being accessed.

For example, a Cloud Storage object can be accessed through a role granted at the bucket level or through another applicable policy.

```mermaid
flowchart TD
    A["Organization"] --> B["Folder"]
    B --> C["Project"]
    C --> D["Storage Bucket"]
    D --> E["Storage Object"]
    F["IAM Allow Policy"] -.-> C
    G["IAM Allow Policy"] -.-> D
```

A project-level binding can affect eligible descendant resources.

A bucket-level binding can provide more narrowly scoped access.

Not every Google Cloud resource supports identical IAM policy behavior. Check the relevant service documentation.

# 🗁 Inherited Permissions

IAM policies can be inherited through the resource hierarchy.

Example:

```text
Organization
└── Folder
    └── Project
        └── Cloud Storage Bucket
```

If a principal receives a role at the organization level, its permissions can apply to eligible descendant resources.

The principal may therefore have access even when no direct binding exists on the project or bucket.

When investigating unexpected access, inspect both direct and inherited bindings.

# 🗁 IAM Conditions and Permission Evaluation

IAM Conditions add context-dependent restrictions to supported allow-policy bindings.

Conditions use Common Expression Language (CEL).

Example:

```text
request.time < timestamp("2027-01-01T00:00:00Z")
```

A role binding containing this condition applies only while the expression evaluates to true.

Another example:

```text
resource.name.startsWith("projects/_/buckets/application-")
```

This type of expression can restrict a binding based on a supported resource attribute.

The actual attributes available depend on the resource and authorization context.

# 🗁 Testing IAM Permissions

Google Cloud provides the `testIamPermissions` API method for checking which specified permissions a caller has on a supported resource.

This method evaluates the permissions of the identity making the request.

It does not accept an arbitrary user identity for impersonated permission testing.

Example request structure:

```http
POST https://storage.googleapis.com/storage/v1/b/BUCKET_NAME/iam/testPermissions?permissions=storage.buckets.get&permissions=storage.objects.list
Authorization: Bearer ACCESS_TOKEN
```

The response identifies the permissions available to the caller for that resource.

For services that expose `testIamPermissions`, this can help troubleshoot authorization behavior.

It does not replace reviewing IAM policies and service-specific access controls.

# 🗁 Inspecting Permissions in a Predefined Role

Use Google Cloud CLI to inspect a predefined role.

Example:

```bash
gcloud iam roles describe roles/storage.objectViewer
```

The output contains the role's metadata and included permissions.

To inspect a Compute Engine role:

```bash
gcloud iam roles describe roles/compute.viewer
```

This helps administrators understand which operations a role enables.

# 🗁 Finding Roles That Contain a Permission

The IAM role catalog and service documentation can help identify roles containing a particular permission.

For example, when an application requires:

```text
storage.objects.get
```

Review relevant Cloud Storage roles and select one that provides the required access without granting unnecessary capabilities.

Do not assume that a role name describes every permission it contains.

# 🗁 IAM Policy Inspection

Retrieve a project's IAM policy:

```bash
gcloud projects get-iam-policy PROJECT_ID
```

Example output structure:

```yaml
bindings:
  - members:
      - user:developer@example.com
    role: roles/compute.viewer

  - members:
      - serviceAccount:backend-runtime@PROJECT_ID.iam.gserviceaccount.com
    role: roles/storage.objectViewer

version: 1
```

The output represents policy bindings at the requested resource.

For a complete investigation, also inspect applicable parent policies and resource-level policies.

# 🗁 Permission Troubleshooting

A permission-denied error usually indicates that an authorization check failed.

Common causes include:

| Problem | Possible Cause | Investigation |
|---|---|---|
| Cannot view an instance | Missing `compute.instances.get` | Inspect Compute Engine roles |
| Cannot start an instance | Missing `compute.instances.start` | Check instance-management permissions |
| Cannot read a storage object | Missing `storage.objects.get` | Inspect bucket access |
| Cannot create a storage object | Missing `storage.objects.create` | Check object creation permissions |
| Cannot deploy Cloud Run | Missing deployment or supporting permissions | Inspect deployment identity and dependencies |
| Cannot assign an IAM role | Missing policy administration permissions | Inspect IAM administration roles |
| Cannot attach a service account | Missing `iam.serviceAccounts.actAs` permission | Check Service Account User access |
| Cannot impersonate a service account | Missing token creation permissions | Check Token Creator access |
| Access works for one project but not another | Different policies or resource hierarchy | Compare applicable IAM policies |
| Access is unexpectedly denied | Deny policy or failed condition | Inspect deny policies and CEL expressions |

# 🗁 Troubleshooting Workflow

Use a systematic approach when investigating authorization failures.

```mermaid
flowchart TD
    A["Permission-Denied Error"] --> B["Identify Principal"]
    B --> C["Identify Requested Operation"]
    C --> D["Identify Target Resource"]
    D --> E["Determine Required Permission"]
    E --> F["Inspect Assigned Roles"]
    F --> G["Inspect Direct and Inherited Policies"]
    G --> H["Check IAM Conditions and Deny Policies"]
    H --> I["Check Service-Specific Authorization"]
    I --> J["Apply Minimum Required Fix"]
    J --> K["Retest Operation"]
```

Avoid immediately granting Owner or Editor access as a troubleshooting shortcut.

Identify the missing permission and assign the narrowest appropriate role.

# 🗁 IAM Policy Troubleshooter

Google Cloud provides Policy Troubleshooter to help determine why a principal can or cannot access a resource.

It evaluates authorization information and provides explanations about applicable policy bindings and permissions.

It is useful when:

* A user cannot access a resource.
* A service account receives permission-denied errors.
* Inherited permissions cause unexpected access.
* A condition prevents an otherwise valid role binding.
* An administrator needs to understand an authorization decision.

Policy Troubleshooter supports specific authorization systems and resource types. Its results should be interpreted within the scope of the checks it performs.

# 🗁 IAM Recommender

IAM Recommender analyzes permission usage and can suggest more restrictive role assignments.

It can help identify:

* Unused permissions.
* Overly broad role assignments.
* Opportunities to replace broad roles.
* Potential least-privilege improvements.

Recommendations should be reviewed before implementation because historical usage does not necessarily represent every future operational requirement.

# 🗁 Least-Privilege Permission Design

Least privilege means granting only the permissions necessary to perform a specific responsibility.

Example application requirements:

| Workload | Required Capability | Possible Role |
|---|---|---|
| Reporting application | Read storage objects | `roles/storage.objectViewer` |
| File uploader | Create storage objects | `roles/storage.objectCreator` |
| Log collector | Write application logs | `roles/logging.logWriter` |
| Monitoring agent | Write monitoring metrics | `roles/monitoring.metricWriter` |
| Cloud Run runtime | Access secret payloads | `roles/secretmanager.secretAccessor` |

The exact role should be validated against the application's operations and resource scope.

# 🗁 Security Best Practices

* Grant roles instead of attempting to assign individual permissions directly.
* Use predefined roles when they provide suitable access.
* Create custom roles when predefined roles are unnecessarily broad.
* Apply least-privilege permissions.
* Assign roles at the narrowest supported resource scope.
* Review inherited IAM policies.
* Inspect role definitions before granting access.
* Avoid unnecessary Owner and Editor assignments.
* Use IAM Conditions for supported contextual restrictions.
* Use deny policies for appropriate centralized restrictions.
* Audit IAM policy changes.
* Investigate permission-denied errors systematically.
* Review IAM Recommender suggestions.
* Separate resource access from IAM administration.
* Monitor sensitive permissions such as `setIamPolicy` and service account impersonation capabilities.

# 🗁 Practical Lab: Inspect and Troubleshoot IAM Permissions

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Permissions to inspect IAM policies.
* An existing Cloud Storage bucket.
* A test user or service account.

**Step 1: Configure the project**

```bash
gcloud config set project PROJECT_ID
```

**Step 2: Inspect a predefined role**

```bash
gcloud iam roles describe roles/storage.objectViewer
```

Review its included permissions.

**Step 3: Inspect the project IAM policy**

```bash
gcloud projects get-iam-policy PROJECT_ID
```

Identify the principals and their assigned roles.

**Step 4: Assign a storage viewer role**

```bash
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
  --member="user:developer@example.com" \
  --role="roles/storage.objectViewer"
```

**Step 5: Inspect the bucket IAM policy**

```bash
gcloud storage buckets get-iam-policy gs://BUCKET_NAME
```

**Step 6: Test access**

Authenticate as the test user and attempt to list objects:

```bash
gcloud storage ls gs://BUCKET_NAME
```

**Step 7: Remove the test binding**

```bash
gcloud storage buckets remove-iam-policy-binding gs://BUCKET_NAME \
  --member="user:developer@example.com" \
  --role="roles/storage.objectViewer"
```

**Step 8: Review the result**

Inspect the bucket policy again:

```bash
gcloud storage buckets get-iam-policy gs://BUCKET_NAME
```

Verify that the test binding is no longer present.

# 🗁 Knowledge Check

1. What is a Google Cloud IAM permission?
2. How does a permission differ from a role?
3. What does `compute.instances.get` represent?
4. What are the common permission operation names?
5. Are IAM permissions normally assigned directly to principals?
6. What is an IAM allow policy?
7. What is an IAM deny policy?
8. How are roles and permissions evaluated during authorization?
9. What is resource-level authorization?
10. How does IAM policy inheritance work?
11. What are IAM Conditions?
12. What is Common Expression Language?
13. What is the purpose of `testIamPermissions`?
14. What does `gcloud iam roles describe` do?
15. How do you inspect a project's IAM policy?
16. What is the difference between direct and inherited access?
17. What is Policy Troubleshooter?
18. What is IAM Recommender?
19. Why should Owner and Editor roles be restricted?
20. How do you investigate a permission-denied error?
21. What is the `iam.serviceAccounts.actAs` permission used for?
22. Why might a deployment require permissions on supporting resources?
23. How does least-privilege permission design improve security?
24. Why should administrators inspect role definitions before assigning them?

# 🗁 Official Documentation

* [IAM Overview](https://cloud.google.com/iam/docs/overview)
* [IAM Permissions Reference](https://cloud.google.com/iam/docs/permissions-reference)
* [Understanding Roles](https://cloud.google.com/iam/docs/roles-overview)
* [Granting, Changing, and Revoking Access](https://cloud.google.com/iam/docs/granting-changing-revoking-access)
* [IAM Policy Inheritance](https://cloud.google.com/iam/docs/resource-hierarchy-access-control)
* [IAM Conditions](https://cloud.google.com/iam/docs/conditions-overview)
* [IAM Deny Policies](https://cloud.google.com/iam/docs/deny-overview)
* [Testing IAM Permissions](https://cloud.google.com/iam/docs/reference/rest/v1/permissions/testIamPermissions)
* [Policy Troubleshooter](https://cloud.google.com/policy-intelligence/docs/troubleshoot-access)
* [IAM Recommender](https://cloud.google.com/policy-intelligence/docs/recommender-overview)
* [IAM Best Practices](https://cloud.google.com/iam/docs/using-iam-securely)
