# IAM Policy Evaluation

IAM policy evaluation is the process of determining whether an identity is permitted to perform a requested operation on a resource.

Cloud platforms evaluate authorization rules using information such as:

* Identity and principal.
* Requested action.
* Target resource.
* Applicable policies.
* Resource scope.
* Request context.
* Explicit allow and deny rules.
* Additional security controls.

Understanding policy evaluation is essential for designing secure cloud environments and troubleshooting access-denied errors.

A policy may appear to grant access, but another applicable control can restrict or prevent the operation.

# 🗁 What Is Policy Evaluation?

Policy evaluation determines the authorization result for an access request.

Consider this example:

```text
Principal: developer01@example.com

Action: ReadObject

Resource: development-storage/reports/report.pdf

Applicable Policy:
Allow ReadObject on development-storage/reports/*

Decision: Allow
```

Now consider a different request:

```text
Principal: developer01@example.com

Action: DeleteObject

Resource: development-storage/reports/report.pdf

Applicable Policy:
Allow ReadObject on development-storage/reports/*

Decision: Deny
```

The second operation is not authorized because the policy does not grant the requested delete permission.

# 🗁 Authentication vs Policy Evaluation

Authentication and policy evaluation are different security processes.

| Concept | Purpose |
|---|---|
| Authentication | Verifies an identity |
| Authorization | Determines permitted operations |
| Policy Evaluation | Evaluates applicable authorization rules |
| Access Enforcement | Applies the authorization decision |
| Auditing | Records relevant access activity |

Example:

```mermaid
flowchart TD
    User[User]
    Auth[Authentication]
    Identity[Authenticated Identity]
    Request[Resource Request]
    Evaluation[Policy Evaluation]
    Decision{Authorized?}
    Access[Access Granted]
    Denied[Access Denied]

    User --> Auth
    Auth --> Identity
    Identity --> Request
    Request --> Evaluation
    Evaluation --> Decision
    Decision -->|Yes| Access
    Decision -->|No| Denied
```

Successful authentication does not automatically grant permission to access every resource.

# 🗁 Elements of an Authorization Request

A policy evaluation engine needs information about the request.

| Element | Description | Example |
|---|---|---|
| Principal | Requesting identity | ApplicationRole |
| Action | Requested operation | ReadObject |
| Resource | Target resource | Reports bucket |
| Context | Additional request information | Source network |
| Policies | Applicable authorization rules | Identity and resource policies |
| Scope | Resource hierarchy or boundary | Project |
| Session | Active identity or credential session | Temporary role session |

These elements are often represented conceptually as:

```text
Authorization Request =
Principal + Action + Resource + Context
```

The policy engine evaluates this request against the applicable authorization model.

# 🗁 Policy Decision Point

A Policy Decision Point (PDP) evaluates authorization rules and determines whether access should be allowed.

Its responsibilities may include:

* Collecting applicable policies.
* Evaluating permissions.
* Checking conditions.
* Applying policy-combination rules.
* Producing an authorization decision.

# 🗁 Policy Enforcement Point

A Policy Enforcement Point (PEP) enforces the authorization decision.

For example, an API gateway, application middleware, or cloud service may act as an enforcement point.

The PEP can:

* Allow a request.
* Reject a request.
* Return an authorization error.
* Record enforcement events.

# 🗁 Policy Administration Point

A Policy Administration Point (PAP) manages policy definitions.

Typical responsibilities include:

* Creating policies.
* Updating permissions.
* Approving changes.
* Publishing policy versions.
* Managing policy ownership.
* Retiring obsolete policies.

# 🗁 Policy Information Point

A Policy Information Point (PIP) provides attributes and contextual information used during policy evaluation.

Examples include:

* User department.
* Resource classification.
* Device compliance status.
* Network location.
* Authentication strength.
* Request time.
* Project ownership.

# 🗁 Policy-Based Authorization Architecture

```mermaid
flowchart TD
    Client[Client Application]
    PEP[Policy Enforcement Point]
    PDP[Policy Decision Point]
    PAP[Policy Administration Point]
    PIP[Policy Information Point]
    Policies[Policy Repository]
    Resources[Protected Resources]

    Client --> PEP
    PEP --> PDP
    PDP --> Policies
    PDP --> PIP
    PAP --> Policies
    PDP --> PEP
    PEP --> Resources
```

This is a conceptual policy architecture. Cloud providers may implement these responsibilities inside managed services rather than exposing separate components.

# 🗁 Authorization Decisions

A policy evaluation system may produce different decision types.

| Decision | Meaning |
|---|---|
| Permit | Access is authorized |
| Deny | Access is not authorized |
| Not Applicable | No applicable rule determines the result |
| Indeterminate | Evaluation cannot produce a reliable decision |

Some systems expose only allow or deny results to clients. Others distinguish additional internal decision states.

# 🗁 Default Deny

Default deny means access is rejected unless an applicable authorization rule permits it.

Example:

```text
User requests:
- Read database
- Delete database

Policy grants:
- Read database

Results:
- Read database: Allowed
- Delete database: Denied
```

Default deny reduces the risk of granting access accidentally.

# 🗁 Explicit Deny

An explicit deny is a policy rule that specifically prohibits an operation.

In AWS IAM, an applicable explicit deny overrides an allow.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "arn:aws:s3:::company-data/*"
    },
    {
      "Effect": "Deny",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::company-data/critical/*"
    }
  ]
}
```

The policy allows the specified S3 actions on the bucket objects but explicitly denies deletion of objects under the critical prefix.

The result is that the explicit denial takes precedence for matching requests.

Other providers have their own deny-policy and authorization evaluation mechanisms.

# 🗁 Allow and Deny Evaluation

A simplified authorization model:

```mermaid
flowchart TD
    Request[Access Request]
    Rules[Collect Applicable Rules]
    ExplicitDeny{Explicit Deny?}
    Allow{Applicable Allow?}
    Permit[Permit]
    Reject[Reject]

    Request --> Rules
    Rules --> ExplicitDeny
    ExplicitDeny -->|Yes| Reject
    ExplicitDeny -->|No| Allow
    Allow -->|Yes| Permit
    Allow -->|No| Reject
```

This diagram illustrates a common deny-first authorization principle. It is not a complete universal evaluation algorithm for every cloud provider.

# 🗁 Policy Combination

An authorization request may be affected by multiple policy sources.

Examples include:

* Identity-based policies.
* Resource-based policies.
* Role permissions.
* Organization-level restrictions.
* Permission boundaries.
* Session restrictions.
* Resource ownership.
* Conditional access.
* Service-specific authorization rules.

The final decision depends on the provider's policy-combination rules.

Do not assume that an allow in one policy always overrides a restriction in another.

# 🗁 AWS IAM Policy Evaluation

AWS IAM evaluates authorization using the applicable identity-based policies, resource-based policies, permissions boundaries, session policies, service control policies, resource control policies where applicable, and other service-specific controls.

The evaluation depends on the principal type, resource, action, and policy context.

Important principles:

* Requests are denied by default.
* An applicable explicit deny overrides an allow.
* An applicable allow is required.
* Permissions boundaries and session policies can limit effective permissions.
* Organization-level controls can restrict access.
* Resource-based policies can affect authorization.
* Some services have additional resource-specific rules.

# 🗁 AWS Policy Evaluation Flow

```mermaid
flowchart TD
    Request[Incoming AWS API Request]
    Authenticate[Authenticate Principal]
    Collect[Collect Applicable Policies]
    ExplicitDeny{Applicable Explicit Deny?}
    Allow{Applicable Allow?}
    Other[Check Applicable Boundaries and Organization Controls]
    Final{All Required Controls Satisfied?}
    Permit[Allow Request]
    Reject[Reject Request]

    Request --> Authenticate
    Authenticate --> Collect
    Collect --> ExplicitDeny
    ExplicitDeny -->|Yes| Reject
    ExplicitDeny -->|No| Allow
    Allow -->|No| Reject
    Allow -->|Yes| Other
    Other --> Final
    Final -->|Yes| Permit
    Final -->|No| Reject
```

This is a conceptual flow, not a complete representation of every AWS policy evaluation path. Resource-based policy behavior, principal types, and service-specific rules can change how permissions combine.

# 🗁 AWS Identity and Resource Policies

AWS commonly uses two major policy categories for access grants.

**Identity-based policies**

Attached to users, groups, or roles.

They define which operations an identity may perform.

**Resource-based policies**

Attached to supported resources.

They define which principals can access those resources.

Example:

```text
IAM Role
    |
    +-- Identity Policy
    |      |
    |      +-- Allow ReadObject
    |
    v
S3 Bucket
    |
    +-- Bucket Policy
           |
           +-- Allow Trusted Role
```

The effective result depends on the principal type and the applicable policy rules.

For example, resource-based policies granting directly to an IAM role session can have different interactions with implicit restrictions than policies granting to the role ARN.

# 🗁 AWS Permissions Boundaries

A permissions boundary establishes the maximum permissions an identity-based policy can grant to an IAM user or role.

It does not independently grant permissions.

Conceptually:

```text
Identity Policy Permissions
          |
          v
Permissions Boundary
          |
          v
Maximum Identity Permissions
```

Example:

```text
Identity Policy:
- Read S3
- Write S3
- Delete S3

Permissions Boundary:
- Read S3
- Write S3

Result:
- Read S3: Potentially allowed
- Write S3: Potentially allowed
- Delete S3: Not permitted through the bounded identity permissions
```

Other applicable policies and service controls still participate in the final authorization decision.

# 🗁 AWS Session Policies

Session policies restrict permissions available to a temporary role session.

They are commonly used with AWS STS role assumption.

Conceptual example:

```text
Role Permissions:
- Read Storage
- Write Storage
- Read Logs

Session Policy:
- Read Storage only

Effective Session Permissions:
- Read Storage
```

Session policies do not expand the role's permissions. They limit the permissions available to the session.

# 🗁 AWS Policy Simulation

AWS provides IAM policy simulation tools for testing authorization behavior.

Simulate a policy decision:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/ApplicationRole \
  --action-names s3:GetObject s3:DeleteObject \
  --resource-arns arn:aws:s3:::company-documents/reports/report.pdf
```

The result can help identify whether an operation is allowed or denied under the simulated policy context.

Simulation does not reproduce every service-specific runtime condition. Validate important permissions with controlled integration tests.

# 🗁 Microsoft Azure RBAC Evaluation

Azure RBAC evaluates role assignments associated with a principal and resource scope.

A role assignment connects:

* Security principal.
* Role definition.
* Scope.
* Optional supported conditions.

Azure scopes include:

* Management group.
* Subscription.
* Resource group.
* Resource.

Assignments can be inherited from parent scopes.

Azure also supports deny assignments and other controls that can affect access.

# 🗁 Azure RBAC Evaluation Flow

```mermaid
flowchart TD
    Request[Azure Resource Request]
    Principal[Identify Security Principal]
    Scope[Determine Resource Scope]
    Assignments[Collect Applicable Role Assignments]
    Permissions[Evaluate Role Permissions]
    Restrictions[Evaluate Deny Assignments and Conditions]
    Decision{Operation Authorized?}
    Allow[Allow Operation]
    Deny[Reject Operation]

    Request --> Principal
    Principal --> Scope
    Scope --> Assignments
    Assignments --> Permissions
    Permissions --> Restrictions
    Restrictions --> Decision
    Decision -->|Yes| Allow
    Decision -->|No| Deny
```

This is a conceptual overview. Azure authorization can involve additional resource-provider and data-plane checks.

# 🗁 Azure Role Permission Evaluation

Azure role definitions include permission fields such as:

* Actions.
* NotActions.
* DataActions.
* NotDataActions.

`NotActions` and `NotDataActions` are exclusions within a role definition, not universal explicit-deny rules.

For example:

```json
{
  "permissions": [
    {
      "actions": [
        "Microsoft.Storage/storageAccounts/read",
        "Microsoft.Storage/storageAccounts/listKeys/action"
      ],
      "notActions": [
        "Microsoft.Storage/storageAccounts/delete"
      ],
      "dataActions": [],
      "notDataActions": []
    }
  ]
}
```

A role definition can be combined with other applicable role assignments. A `NotActions` exclusion does not independently deny a permission granted through another role assignment.

# 🗁 Azure Policy and RBAC Interaction

Azure RBAC and Azure Policy serve different purposes.

| Mechanism | Purpose |
|---|---|
| Azure RBAC | Controls who can perform operations |
| Azure Policy | Evaluates resource configuration and governance requirements |
| Deny Assignment | Blocks applicable operations or access in supported scenarios |
| Conditional Access | Controls identity authentication and access conditions |

Example:

```text
User:
- Has Contributor role.

Requested operation:
- Create a virtual machine.

Azure RBAC:
- Permits the operation.

Azure Policy:
- Denies deployment in an unapproved region.

Final result:
- Deployment is rejected.
```

An authorization permission does not guarantee that a resource operation will satisfy every governance or service control.

# 🗁 Azure Access Inspection

List role assignments:

```bash
az role assignment list \
  --all \
  --output table
```

Inspect a principal's assignments:

```bash
az role assignment list \
  --assignee <principal-id> \
  --all \
  --output table
```

List policy assignments:

```bash
az policy assignment list \
  --output table
```

Use Azure access-control inspection tools and deployment diagnostics to distinguish missing RBAC permissions from governance-policy restrictions.

# 🗁 Google Cloud IAM Evaluation

Google Cloud IAM evaluates access through policies associated with resources and inherited through the resource hierarchy.

Important concepts include:

* Principal.
* Role.
* Permission.
* IAM binding.
* Resource hierarchy.
* IAM conditions.
* Deny policies.
* Principal access boundaries where supported.

An IAM allow policy binding connects a principal or group to a role.

Example:

```json
{
  "bindings": [
    {
      "role": "roles/storage.objectViewer",
      "members": [
        "group:developers@example.com"
      ]
    }
  ],
  "version": 1
}
```

The binding grants the role to the group on the resource where the policy is applied, subject to other applicable controls.

# 🗁 Google Cloud Evaluation Flow

```mermaid
flowchart TD
    Request[Google Cloud Request]
    Principal[Identify Principal]
    Resource[Identify Target Resource]
    AllowPolicies[Evaluate Inherited Allow Policies]
    Conditions[Evaluate IAM Conditions]
    DenyPolicies[Evaluate Applicable Deny Policies]
    Boundaries[Evaluate Principal Access Boundaries Where Applicable]
    Decision{Access Permitted?}
    Allow[Allow Request]
    Deny[Reject Request]

    Request --> Principal
    Principal --> Resource
    Resource --> AllowPolicies
    AllowPolicies --> Conditions
    Conditions --> DenyPolicies
    DenyPolicies --> Boundaries
    Boundaries --> Decision
    Decision -->|Yes| Allow
    Decision -->|No| Deny
```

This is a simplified conceptual model. The exact evaluation behavior depends on supported policy types, resource hierarchy, and service-specific authorization.

# 🗁 Google Cloud Policy Troubleshooting

Google Cloud provides Policy Troubleshooter to help determine why a principal can or cannot access a resource.

It can help inspect:

* Principal.
* Resource.
* Permission.
* Applicable IAM policies.
* Conditions.
* Relevant authorization constraints.

Inspect a project's IAM policy:

```bash
gcloud projects get-iam-policy <project-id>
```

List project roles and members from the policy:

```bash
gcloud projects get-iam-policy <project-id> \
  --format=json
```

Review the returned bindings and identify which role provides the required permission.

# 🗁 Conditional Policy Evaluation

Conditional authorization evaluates additional attributes before permitting access.

Example:

```text
Principal:
- developer01@example.com

Requested Action:
- Read application data

Resource:
- Development database

Conditions:
- Department = Engineering
- Environment = Development
- Access method = Approved workload identity

Result:
- Allow only when all required conditions match.
```

Conditions can reduce unnecessary access by making authorization dependent on the actual request context.

# 🗁 Attribute-Based Policy Evaluation

Attribute-Based Access Control (ABAC) uses attributes of the principal, resource, action, and environment.

Example:

```text
Principal.department = Engineering
Resource.environment = Development
Action = Read
```

A conceptual policy:

```text
Allow when:
Principal.department == Resource.ownerDepartment
AND
Resource.environment == Development
AND
Action == Read
```

ABAC is useful when permissions depend on dynamic organizational or resource attributes rather than fixed group membership alone.

# 🗁 Time-Based Policy Evaluation

Some authorization systems support time-based restrictions.

Example:

```text
Allow access:
- Monday to Friday
- 09:00 to 18:00
- Approved working hours
```

Time-based access can help restrict temporary or sensitive operations.

It should be combined with reliable time sources, session management, and appropriate authentication controls.

# 🗁 Network-Based Policy Evaluation

Network context can also influence authorization.

Examples:

* Approved corporate network.
* Private endpoint.
* Trusted VPN.
* Restricted IP range.
* Approved workload network.

Example conceptual rule:

```text
Allow:
- Read production reports

Only when:
- Request originates from approved network
- Identity is authorized
- Required authentication controls are satisfied
```

Network restrictions should complement identity authorization rather than replace it.

# 🗁 Session and Token Considerations

Authorization decisions may be affected by active sessions and issued tokens.

Important concepts include:

**Access token**

Used to authorize access to protected APIs or services.

**ID token**

Used in OpenID Connect to communicate authentication claims to a client.

**Refresh token**

Used to obtain new tokens without repeating the complete authentication process, subject to the identity provider's rules.

**Role session**

A temporary authorization context associated with an assumed role.

**Session expiration**

The time after which a session or token is no longer valid.

Removing a role assignment does not always immediately terminate existing sessions. Revocation and propagation behavior depends on the provider and token type.

For sensitive access changes, consider session revocation and reauthentication controls.

# 🗁 Policy Evaluation and Troubleshooting Workflow

```mermaid
flowchart TD
    Start[Access Failure or Unexpected Access]
    Identity[Verify Principal]
    Action[Verify Requested Action]
    Resource[Verify Resource and Scope]
    Policies[Inspect Applicable Policies]
    Conditions[Check Conditions and Context]
    Inheritance[Check Inherited Assignments]
    Sessions[Check Sessions and Tokens]
    Decision{Root Cause Identified?}
    Fix[Correct Policy or Assignment]
    Test[Test Authorization Again]
    Audit[Record Change and Evidence]

    Start --> Identity
    Identity --> Action
    Action --> Resource
    Resource --> Policies
    Policies --> Conditions
    Conditions --> Inheritance
    Inheritance --> Sessions
    Sessions --> Decision
    Decision -->|No| Policies
    Decision -->|Yes| Fix
    Fix --> Test
    Test --> Audit
```

# 🗁 Common Policy Evaluation Mistakes

**Assuming all cloud providers evaluate policies identically**

Each provider has different policy combination and inheritance behavior.

**Ignoring resource-based policies**

An identity policy alone may not explain the complete authorization decision.

**Misunderstanding explicit deny**

An applicable deny may override an allow.

**Ignoring scope inheritance**

A parent assignment can provide access to child resources.

**Confusing NotActions with explicit deny**

Azure `NotActions` does not function as a universal deny rule.

**Ignoring conditions**

An otherwise valid role assignment may not satisfy a required condition.

**Ignoring session restrictions**

Temporary sessions may have narrower permissions than the underlying role.

**Assuming access revocation is instantaneous**

Existing tokens and sessions may remain valid until expiration or revocation mechanisms take effect.

**Testing only successful requests**

Negative authorization tests are also necessary.

# 🗁 Practical Lab: AWS Policy Evaluation

**Objective**

Understand how AWS evaluates identity-based policies and explicit denies.

Create a test policy with an allow statement and a specific deny statement.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowObjectRead",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::company-lab-data/*"
    },
    {
      "Sid": "DenyCriticalObjectDeletion",
      "Effect": "Deny",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::company-lab-data/critical/*"
    }
  ]
}
```

Tasks:

1. Create a test IAM policy.
2. Attach it to a test role.
3. Simulate `s3:GetObject`.
4. Simulate `s3:DeleteObject`.
5. Compare the results.
6. Inspect the explicit deny statement.
7. Document the authorization decisions.

Expected result:

An understanding of how applicable explicit denies affect AWS authorization.

# 🗁 Practical Lab: Azure RBAC Evaluation

**Objective**

Understand how role assignments and scope affect access.

List role assignments:

```bash
az role assignment list \
  --all \
  --output table
```

Inspect assignments for a principal:

```bash
az role assignment list \
  --assignee <principal-id> \
  --all \
  --output json
```

Tasks:

1. Identify a principal.
2. Identify its assigned roles.
3. Record the scope of each assignment.
4. Identify inherited assignments.
5. Inspect applicable deny assignments and conditions where relevant.
6. Review Azure Policy if a deployment is rejected.
7. Document the final access analysis.

Expected result:

An understanding of how Azure role assignments, scopes, and additional controls affect resource operations.

# 🗁 Practical Lab: Google Cloud IAM Evaluation

**Objective**

Inspect an IAM policy and understand role-based access.

Retrieve the project policy:

```bash
gcloud projects get-iam-policy <project-id>
```

Review:

* Principals.
* Role bindings.
* Conditions.
* Resource scope.
* Inherited organization or folder policies where applicable.

Tasks:

1. Identify a principal.
2. Find its assigned roles.
3. Identify the permissions required by a test operation.
4. Use Policy Troubleshooter for the principal, resource, and permission.
5. Compare the result with the IAM policy.
6. Document why the request is permitted or denied.

Expected result:

A practical understanding of Google Cloud IAM troubleshooting.

# 🗁 Policy Evaluation Best Practices

* Apply default-deny principles.
* Use explicit restrictions where supported and appropriate.
* Keep permissions narrowly scoped.
* Understand provider-specific policy evaluation.
* Review identity-based and resource-based policies.
* Examine inherited role assignments.
* Use conditions for contextual authorization.
* Review permissions boundaries and session policies where applicable.
* Monitor privileged access.
* Test both permitted and prohibited operations.
* Record policy changes.
* Review active sessions after sensitive access changes.
* Use provider troubleshooting tools.
* Automate policy validation.
* Document authorization decisions.

# 🗁 Knowledge Check

1. What is IAM policy evaluation?
2. What is the difference between authentication and authorization?
3. What is a Policy Decision Point?
4. What is a Policy Enforcement Point?
5. What is a Policy Administration Point?
6. What is a Policy Information Point?
7. What does default deny mean?
8. What is an explicit deny?
9. Why do policy-combination rules matter?
10. How do AWS identity-based and resource-based policies differ?
11. What is an AWS permissions boundary?
12. What is an AWS session policy?
13. How does Azure RBAC determine resource permissions?
14. What is the difference between Azure `NotActions` and an explicit deny?
15. How does Azure Policy differ from Azure RBAC?
16. What is a Google Cloud IAM binding?
17. How do inherited policies affect Google Cloud authorization?
18. What is conditional authorization?
19. How can token and session lifetimes affect access revocation?
20. Why should both successful and denied authorization requests be tested?

# 🗁 Summary

IAM policy evaluation determines whether a principal can perform an operation on a resource.

It considers the identity, requested action, target resource, applicable policies, scope, and request context.

AWS uses a combination of identity policies, resource policies, boundaries, session policies, and organizational controls. Azure evaluates role assignments, scopes, and additional authorization restrictions. Google Cloud evaluates IAM bindings, inherited policies, conditions, and supported deny controls.

Understanding each provider's evaluation model is essential for troubleshooting access problems and implementing least-privilege authorization.
