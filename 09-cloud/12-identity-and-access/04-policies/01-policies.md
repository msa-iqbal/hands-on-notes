# IAM Policies

IAM policies define the permissions and access conditions that control how identities interact with resources.

They are a fundamental part of cloud security because they determine:

* Who can access a resource.
* Which operations are permitted.
* Which resources can be accessed.
* Under what conditions access is allowed.
* Which actions must be explicitly denied.

Policies provide a structured way to express authorization rules.

For example, an application developer may be allowed to read objects from a development storage bucket but not delete objects or access production data.

# 🗁 What Is an IAM Policy?

An IAM policy is a document or configuration that defines authorization rules.

A policy commonly specifies:

* Effect: whether an operation is allowed or denied.
* Principal: who is requesting access, when supported by the policy type.
* Action: which operation is requested.
* Resource: which resource the operation targets.
* Condition: additional restrictions on access.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::company-documents/public/*"
    }
  ]
}
```

This AWS identity policy allows the actions represented by `s3:GetObject` on objects under the specified bucket path, subject to other applicable authorization controls.

# 🗁 Why IAM Policies Matter

IAM policies provide the foundation for controlled access.

**Access control**

Policies determine which operations identities can perform.

**Least privilege**

Policies can restrict permissions to the exact resources and actions required.

**Consistency**

Reusable policies help standardize permissions across users, groups, roles, and workloads.

**Security enforcement**

Explicit restrictions can prevent unauthorized operations.

**Governance**

Policies make access rules easier to document, review, and audit.

**Automation**

Policy documents can be managed through APIs, CLI tools, and infrastructure as code.

# 🗁 Policy Architecture

A policy participates in an authorization decision.

```mermaid
flowchart TD
    Principal[User, Group, Role, or Workload]
    Request[Access Request]
    Policy[Applicable Policies]
    Context[Request Context]
    Evaluation[Policy Evaluation]
    Decision{Decision}
    Allow[Access Allowed]
    Deny[Access Denied]
    Audit[Audit Event]

    Principal --> Request
    Request --> Policy
    Request --> Context
    Policy --> Evaluation
    Context --> Evaluation
    Evaluation --> Decision
    Decision -->|Allow| Allow
    Decision -->|Deny| Deny
    Allow --> Audit
    Deny --> Audit
```

The exact evaluation process depends on the cloud provider and policy type.

# 🗁 Policy Components

| Component | Purpose | Example |
|---|---|---|
| Effect | Defines the authorization result | Allow |
| Principal | Identifies the requesting identity | AWS account or role |
| Action | Identifies the requested operation | `s3:GetObject` |
| Resource | Identifies the target resource | Storage bucket object |
| Condition | Adds contextual restrictions | Source IP or encryption requirement |
| Version | Identifies the policy language version | AWS policy version |
| Statement | Groups authorization rules | One or more policy statements |

Not every policy language uses all these fields. For example, Azure RBAC role definitions and Google Cloud IAM policies use different structures.

# 🗁 Policy Effect

The effect describes the outcome of a policy rule.

The most common effects are:

**Allow**

Permits an operation when the applicable authorization model allows it.

**Deny**

Blocks an operation when the applicable authorization model evaluates the denial.

Example:

```json
{
  "Effect": "Allow",
  "Action": "storage:Read",
  "Resource": "development-storage"
}
```

A conceptual denial:

```json
{
  "Effect": "Deny",
  "Action": "storage:Delete",
  "Resource": "production-storage"
}
```

These examples use conceptual policy syntax. Actual field names and supported behavior vary by provider.

# 🗁 Policy Actions

Actions describe the operations that an identity can perform.

Examples include:

* Read.
* Write.
* Create.
* Update.
* Delete.
* List.
* Execute.
* Deploy.
* Configure.
* Manage permissions.

Cloud providers use service-specific permission identifiers.

AWS examples:

```text
s3:GetObject
s3:PutObject
s3:DeleteObject
ec2:DescribeInstances
ec2:StartInstances
iam:CreateRole
```

Azure uses operation names such as:

```text
Microsoft.Compute/virtualMachines/read
Microsoft.Storage/storageAccounts/read
Microsoft.Web/sites/write
```

Google Cloud uses permissions such as:

```text
compute.instances.get
compute.instances.list
storage.objects.get
storage.objects.create
```

A policy should include only the operations required by the intended task.

# 🗁 Policy Resources

A resource identifies the object or service that an action targets.

Examples:

* Storage bucket.
* Virtual machine.
* Database instance.
* Secret.
* Network.
* Cloud project.
* Subscription.
* Application.

A narrowly scoped resource definition is generally safer than a broad wildcard.

Example:

```text
Specific resource:
arn:aws:s3:::company-documents/reports/*

Broad resource:
*
```

A wildcard can match many resources, depending on the policy language and service. Use it only when the intended scope genuinely requires it.

# 🗁 Policy Conditions

Conditions add restrictions to policy evaluation.

Examples:

* Source IP address.
* Requested region.
* Resource tags.
* Time range.
* MFA authentication state.
* Transport encryption.
* Principal attributes.
* Network location.
* Device compliance.
* Request context.

Conceptual example:

```text
Allow access when:
- The user belongs to the Finance group.
- The request originates from an approved network.
- MFA has been satisfied.
- The requested resource is in the Finance environment.
```

Conditions provide additional context-aware authorization.

# 🗁 Policy Types

Different policy types serve different authorization purposes.

| Policy Type | Purpose |
|---|---|
| Identity-Based Policy | Defines permissions associated with an identity |
| Resource-Based Policy | Defines access directly on a resource |
| Trust Policy | Defines which principals can assume an identity or role |
| Managed Policy | Reusable policy managed centrally |
| Inline Policy | Policy embedded directly in an identity or resource configuration |
| Permission Boundary | Limits the maximum permissions an identity can receive in supported models |
| Session Policy | Restricts permissions for a temporary session in supported models |
| Organization Policy | Establishes governance constraints across organizational scopes |
| Deny Policy | Explicitly prohibits specified access in supported authorization systems |

These categories are not implemented identically across cloud providers.

# 🗁 Identity-Based Policies

Identity-based policies attach permissions to an identity.

Depending on the platform, the identity may be:

* User.
* Group.
* Role.
* Service principal.
* Workload identity.

Example:

```text
Identity: ApplicationDeveloper

Allowed:
- Read development storage
- View application logs

Not allowed:
- Delete production databases
- Modify organization security policies
```

Identity-based policies are useful when permissions should follow a principal across multiple resources.

# 🗁 Resource-Based Policies

Resource-based policies define access on a resource itself.

They are useful when resource owners need to control which identities can access their resources.

Examples:

* AWS S3 bucket policies.
* AWS SQS queue policies.
* AWS KMS key policies.
* Azure resource-specific access controls where supported.
* Google Cloud resource IAM policies.

A simplified AWS S3 bucket policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowApplicationRoleRead",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/ApplicationRole"
      },
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::company-documents/reports/*"
    }
  ]
}
```

This allows the specified role principal to read matching objects, subject to applicable AWS authorization controls.

# 🗁 Managed Policies

Managed policies are reusable permission definitions maintained independently from individual identities.

Advantages include:

* Centralized updates.
* Reusability.
* Easier auditing.
* Standardized access.
* Reduced duplication.

Managed policies may be provider-managed or customer-managed.

For example, AWS provides AWS-managed policies, while organizations can create customer-managed IAM policies.

# 🗁 Inline Policies

Inline policies are embedded directly into an identity or supported resource configuration.

They can be useful for permissions that are tightly associated with one identity.

However, extensive inline policy usage can make administration and auditing more difficult.

Use reusable managed policies when multiple identities need the same permission set.

# 🗁 Policy Reuse and Structure

Policies should be designed around clear responsibilities.

Example structure:

```text
IAM Policies
|
+-- ReadOnlyPolicies
|   |
|   +-- StorageReadOnly
|   +-- ComputeReadOnly
|   +-- DatabaseReadOnly
|
+-- DeveloperPolicies
|   |
|   +-- ApplicationDeployment
|   +-- DevelopmentStorageAccess
|
+-- SecurityPolicies
    |
    +-- SecurityAudit
    +-- LogReadOnly
```

Policy names should describe their purpose rather than the name of an individual user.

# 🗁 Policy Evaluation

Policy evaluation determines whether an access request is permitted.

A simplified conceptual process:

```mermaid
flowchart TD
    Request[Access Request]
    Identity[Identify Principal]
    Policies[Collect Applicable Policies]
    Context[Evaluate Conditions]
    Rules[Evaluate Allow and Deny Rules]
    Decision{Authorized?}
    Permit[Permit Request]
    Reject[Reject Request]

    Request --> Identity
    Identity --> Policies
    Policies --> Context
    Context --> Rules
    Rules --> Decision
    Decision -->|Yes| Permit
    Decision -->|No| Reject
```

This diagram represents a general concept, not a universal provider evaluation algorithm.

AWS, Azure, and Google Cloud have different policy combination and inheritance rules.

# 🗁 Explicit Deny and Default Deny

**Explicit deny**

A policy specifically prohibits an operation.

**Default deny**

An operation is not permitted because no applicable authorization rule grants it.

In AWS IAM, an explicit deny overrides an allow.

Azure RBAC and Google Cloud IAM have their own evaluation models, including deny controls and other restrictions where supported.

A secure design should avoid granting permissions simply because an identity exists.

# 🗁 Wildcard Permissions

Wildcards represent multiple actions or resources.

Example:

```json
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
```

This is a broad permission example and is generally unsuitable for ordinary application identities.

A narrower policy is preferable:

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject"
  ],
  "Resource": "arn:aws:s3:::company-documents/reports/*"
}
```

Wildcards should be reviewed carefully because they can unintentionally grant access to additional services, operations, or resources.

# 🗁 Policy Versioning

Policy versioning helps track changes to authorization rules.

A policy management process should record:

* Policy identifier.
* Version.
* Change author.
* Change date.
* Business justification.
* Approval.
* Previous configuration.
* Validation results.

Version control makes it easier to investigate access changes and recover from mistakes.

# 🗁 Policy Management Lifecycle

```mermaid
flowchart TD
    Need[Identify Access Requirement]
    Design[Design Policy]
    Review[Security Review]
    Approval{Approved?}
    Implement[Deploy Policy]
    Test[Test Authorization]
    Monitor[Monitor Usage]
    ReviewAgain[Periodic Review]
    Update[Update Policy]
    Retire[Retire Policy]

    Need --> Design
    Design --> Review
    Review --> Approval
    Approval -->|No| Design
    Approval -->|Yes| Implement
    Implement --> Test
    Test --> Monitor
    Monitor --> ReviewAgain
    ReviewAgain --> Update
    Update --> Monitor
    ReviewAgain --> Retire
```

# 🗁 AWS IAM Policies

AWS IAM policies are JSON documents containing one or more statements.

Common policy types include:

* Identity-based policies.
* Resource-based policies.
* Trust policies.
* Permissions boundaries.
* Session policies.
* Service control policies.

Example: create an identity-based policy document.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadDevelopmentReports",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::company-documents/development/reports/*"
    }
  ]
}
```

Create a customer-managed policy:

```bash
aws iam create-policy \
  --policy-name DevelopmentReportsReadOnly \
  --policy-document file://policy.json
```

List policies:

```bash
aws iam list-policies \
  --scope Local
```

Inspect a policy:

```bash
aws iam get-policy \
  --policy-arn <policy-arn>
```

Attach a policy to a user:

```bash
aws iam attach-user-policy \
  --user-name developer01 \
  --policy-arn <policy-arn>
```

Attach a policy to a role:

```bash
aws iam attach-role-policy \
  --role-name ApplicationRole \
  --policy-arn <policy-arn>
```

Inspect a user's attached policies:

```bash
aws iam list-attached-user-policies \
  --user-name developer01
```

AWS policy evaluation considers applicable identity-based and resource-based policies, permissions boundaries, session policies, organization controls, and other service-specific authorization rules.

# 🗁 Microsoft Azure Policies and RBAC

Azure uses multiple policy and authorization mechanisms.

It is important to distinguish:

**Azure RBAC**

Controls who can perform management-plane and supported data-plane operations on Azure resources.

**Azure Policy**

Evaluates and enforces organizational rules about resource configuration and compliance.

Azure Policy is not a replacement for Azure RBAC.

For example:

* RBAC determines who can create a storage account.
* Azure Policy can restrict which regions or configurations are permitted.

Example: list role assignments.

```bash
az role assignment list \
  --all \
  --output table
```

Inspect policy definitions:

```bash
az policy definition list \
  --output table
```

List policy assignments:

```bash
az policy assignment list \
  --output table
```

Inspect a policy assignment:

```bash
az policy assignment show \
  --name <assignment-name>
```

Example conceptual Azure Policy rule:

```json
{
  "if": {
    "field": "location",
    "notIn": [
      "eastus",
      "westus"
    ]
  },
  "then": {
    "effect": "deny"
  }
}
```

This example illustrates a location restriction. A complete Azure Policy definition also requires metadata and parameter or rule configuration as appropriate.

# 🗁 Google Cloud IAM Policies

Google Cloud IAM policies bind principals to roles on resources.

An IAM policy commonly contains:

* Bindings.
* Principals.
* Roles.
* Conditions.
* Policy version.

Example:

```json
{
  "bindings": [
    {
      "role": "roles/viewer",
      "members": [
        "user:developer01@example.com",
        "group:developers@example.com"
      ]
    }
  ],
  "version": 1
}
```

Get a project's IAM policy:

```bash
gcloud projects get-iam-policy <project-id>
```

Add a policy binding:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="group:developers@example.com" \
  --role="roles/viewer"
```

Remove a binding:

```bash
gcloud projects remove-iam-policy-binding <project-id> \
  --member="group:developers@example.com" \
  --role="roles/viewer"
```

Google Cloud also provides organization policies for governance constraints. These are distinct from IAM allow policies.

# 🗁 Policy Conditions

Conditional authorization restricts access based on additional attributes.

Examples:

* Access only during approved working hours.
* Access only to resources with a specific tag.
* Access only through a trusted network.
* Access only for a defined project.
* Access only when a supported authentication requirement is met.

Example conceptual rule:

```text
Allow:
- Action: ReadObject
- Resource: FinanceReports

Condition:
- Principal department = Finance
- Resource environment = Production
- Request is from an approved network
```

Conditional access must be implemented using the provider's supported condition language and context attributes.

# 🗁 Policy Auditing

Policy auditing examines permissions and authorization configurations.

Review:

* Policies with wildcard actions.
* Policies with wildcard resources.
* Explicit deny statements.
* Unused permissions.
* Direct user assignments.
* Privileged permissions.
* Unrestricted resource policies.
* Unexpected trust relationships.
* Policies without clear ownership.
* Changes made outside approved workflows.

Useful audit evidence includes:

* Policy documents.
* Role assignments.
* Change history.
* Access logs.
* Policy evaluation results.
* Approval records.

# 🗁 Policy Testing

Policies should be tested before production deployment.

Testing should verify:

* Required actions are permitted.
* Unnecessary actions are denied.
* Resource restrictions work.
* Conditions behave as intended.
* Inheritance is understood.
* Conflicting policies are handled correctly.
* Application workloads retain necessary access.

Useful tools include:

* AWS IAM Access Analyzer.
* AWS IAM Policy Simulator.
* Azure access control inspection and policy evaluation tools.
* Google Cloud Policy Troubleshooter.
* Provider-specific policy validation tools.

Testing should include both positive and negative authorization cases.

# 🗁 Policy as Code

Policy as Code manages authorization definitions through version-controlled files and automated deployment workflows.

Benefits include:

* Reproducible policy changes.
* Code review.
* Automated validation.
* Change history.
* Consistent environments.
* Easier rollback.

A simplified workflow:

```mermaid
flowchart TD
    Developer[Policy Developer]
    Repository[Version Control]
    Review[Pull Request Review]
    Validation[Policy Validation]
    Approval{Approved?}
    Deploy[Deploy Policy]
    Verify[Verify Effective Access]
    Audit[Record Change]

    Developer --> Repository
    Repository --> Review
    Review --> Validation
    Validation --> Approval
    Approval -->|No| Developer
    Approval -->|Yes| Deploy
    Deploy --> Verify
    Verify --> Audit
```

Policies should be stored and reviewed like other security-sensitive infrastructure code.

# 🗁 Common Policy Management Mistakes

**Overly broad permissions**

Policies grant more actions or resources than required.

**Incorrect resource matching**

A policy targets the wrong resource identifier or scope.

**Unintended wildcard usage**

Wildcards grant access beyond the intended target.

**Conflicting policies**

Different authorization controls produce unexpected results.

**Missing conditions**

Access is granted without necessary contextual restrictions.

**Unreviewed policy changes**

Authorization changes are deployed without proper validation.

**Policy duplication**

Similar policies become inconsistent over time.

**Missing ownership**

No team is responsible for maintaining a policy.

**Ignoring provider-specific evaluation**

A policy design assumes AWS, Azure, and Google Cloud behave identically.

# 🗁 Practical Lab: Create an AWS Read-Only Policy

**Objective**

Create a policy that allows reading objects from a specific S3 bucket path.

Create `policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadReports",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::company-documents/reports/*"
    }
  ]
}
```

Create the policy:

```bash
aws iam create-policy \
  --policy-name ReportsReadOnly \
  --policy-document file://policy.json
```

Tasks:

1. Create the policy.
2. Attach it to a test role.
3. Test reading an object in the reports path.
4. Test reading an object outside the path.
5. Test deleting an object.
6. Inspect the authorization results.
7. Document the effective permissions.

Expected result:

A narrowly scoped policy that permits the intended read operation without granting unrelated access.

# 🗁 Practical Lab: Review Azure Policy Assignments

**Objective**

Inspect governance policy assignments in an Azure environment.

List definitions:

```bash
az policy definition list \
  --output table
```

List assignments:

```bash
az policy assignment list \
  --output table
```

Inspect a selected assignment:

```bash
az policy assignment show \
  --name <assignment-name>
```

Tasks:

1. Identify a policy assignment.
2. Determine its scope.
3. Inspect its effect.
4. Review the policy rule.
5. Identify which resources it evaluates.
6. Document its intended governance outcome.

Expected result:

An understanding of how Azure Policy enforces resource configuration requirements separately from RBAC permissions.

# 🗁 Practical Lab: Inspect Google Cloud IAM Policies

**Objective**

Review a project's IAM bindings.

Retrieve the policy:

```bash
gcloud projects get-iam-policy <project-id>
```

Tasks:

1. Identify the principals.
2. Identify their assigned roles.
3. Locate broad roles.
4. Identify direct user assignments.
5. Review group-based assignments.
6. Recommend narrower role assignments.
7. Record the changes required.

Expected result:

A documented IAM policy review with recommendations for least-privilege access.

# 🗁 Policy Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| Access is denied | Missing allow permission | Inspect applicable policies and role assignments |
| Unexpected access is granted | Broad policy or inherited assignment | Review all effective authorization paths |
| AWS policy does not match resource | Incorrect ARN or resource pattern | Verify the resource ARN and supported action-resource combination |
| AWS role cannot be assumed | Trust policy or caller authorization is incorrect | Inspect the trust relationship and caller permissions |
| Azure resource creation is blocked | Azure Policy deny effect | Inspect policy assignments and compliance details |
| Azure user cannot manage a resource | Missing RBAC permission or restrictive control | Review role assignments, scope, and applicable restrictions |
| Google Cloud permission is denied | Missing IAM binding or permission | Use Policy Troubleshooter and inspect the resource policy |
| Conditional access fails | Condition does not match request context | Verify attributes, operators, and condition evaluation |
| Policy update has no visible effect | Propagation delay or cached authorization state | Check provider propagation behavior and refresh sessions where needed |
| Policy validation fails | Invalid syntax or unsupported fields | Validate against the provider's policy schema |

# 🗁 Knowledge Check

1. What is an IAM policy?
2. What are the main components of a policy?
3. What is the difference between Allow and Deny?
4. What is default deny?
5. What is an identity-based policy?
6. What is a resource-based policy?
7. What is a trust policy?
8. What is a managed policy?
9. What is an inline policy?
10. What is a policy condition?
11. Why should wildcard permissions be restricted?
12. What is the purpose of policy versioning?
13. How does policy evaluation work at a conceptual level?
14. Why do AWS, Azure, and Google Cloud policy models differ?
15. What is the difference between Azure RBAC and Azure Policy?
16. What is a Google Cloud IAM binding?
17. What is Policy as Code?
18. Why should authorization policies be tested before deployment?
19. What should be included in a policy audit?
20. How do policy conditions support least-privilege authorization?

# 🗁 Summary

IAM policies define authorization rules that control which principals can perform operations on resources.

They can specify effects, actions, resources, principals, and contextual conditions, depending on the policy system.

Identity-based policies, resource-based policies, trust policies, managed policies, and governance policies serve different purposes.

AWS, Microsoft Azure, and Google Cloud implement policy management and evaluation differently. Understanding these differences is essential for designing secure cloud environments.

The next document explains how policies are evaluated and how multiple authorization controls affect the final access decision.
