# Authorization

Authorization is the process of determining whether an authenticated identity is permitted to perform a particular action on a specific resource.

It is a core component of Identity and Access Management (IAM).

Authentication verifies an identity. Authorization evaluates that identity's access rights.

For example, a developer may successfully authenticate to a cloud platform but still be denied permission to delete a production database.

Authorization controls:

* Which identities can access resources.
* Which operations they can perform.
* Which resources they can interact with.
* Under what conditions access is allowed.
* How permissions are inherited or restricted.
* How access decisions are enforced and audited.

A well-designed authorization system ensures that users and workloads receive only the access required for their responsibilities.

# 🗁 Authentication vs Authorization

| Characteristic | Authentication | Authorization |
|---|---|---|
| Purpose | Verify identity | Evaluate access rights |
| Main question | Who are you? | What can you do? |
| Uses | Passwords, MFA, certificates, tokens | Permissions, roles, policies, conditions |
| Input | Authentication evidence | Principal, action, resource, context |
| Output | Authenticated identity or session | Allow or deny decision |
| Example | Verify a developer's login | Allow the developer to deploy an application |

Authentication normally establishes the identity before protected operations are evaluated.

However, authorization may be evaluated repeatedly throughout a session for different requests and resources.

# 🗁 Authorization Components

An authorization system commonly evaluates several components.

| Component | Description | Example |
|---|---|---|
| Principal | Identity requesting access | Developer |
| Action | Operation being requested | Read object |
| Resource | Target of the operation | Storage bucket |
| Permission | Specific allowed operation | Object read |
| Policy | Rule defining access | Allow object reads |
| Effect | Result specified by a policy statement | Allow or deny |
| Condition | Additional requirement | Approved network |
| Context | Information about the request | Time, device, location |
| Decision | Final authorization result | Allow or deny |

The authorization engine evaluates applicable policies and constraints before the requested operation is performed.

# 🗁 Authorization Request Model

A simplified authorization request can be represented as:

```text
Principal + Action + Resource + Context
```

Example:

```text
Principal: developer@example.com
Action: storage.object.read
Resource: application-data/reports/report.pdf
Context: approved development environment
```

The authorization system evaluates the applicable rules and returns an access decision.

# 🗁 Authorization Architecture

```mermaid
flowchart TD
    Principal[Authenticated Principal]
    Request[Access Request]
    Context[Request Context]
    PEP[Policy Enforcement Point]
    PDP[Policy Decision Point]
    PAP[Policy Administration Point]
    Policy[Applicable Policies]
    Decision{Access Decision}
    Resource[Protected Resource]
    Audit[Authorization Audit Log]

    Principal --> Request
    Request --> Context
    Context --> PEP
    PEP --> PDP
    PAP --> Policy
    Policy --> PDP
    PDP --> Decision
    Decision -->|Permit| PEP
    Decision -->|Deny| PEP
    PEP -->|Allowed Request| Resource
    PEP -->|Rejected Request| Principal
    PDP --> Audit
    PEP --> Audit
```

Important architectural components:

* Policy Enforcement Point (PEP): intercepts requests and enforces decisions.
* Policy Decision Point (PDP): evaluates policies and determines whether access should be permitted.
* Policy Administration Point (PAP): manages authorization policies.
* Policy Information Point (PIP): provides contextual information used during policy evaluation.

These are conceptual components commonly associated with policy-based authorization architectures. A cloud provider may implement them internally rather than expose each component directly.

# 🗁 Authorization Decision

An authorization decision determines whether a requested operation can proceed.

Common decision outcomes include:

| Decision | Meaning |
|---|---|
| Permit | Requested access is allowed |
| Deny | Requested access is rejected |
| Not applicable | No applicable policy determines the request |
| Indeterminate | Evaluation cannot produce a reliable decision |

Many cloud IAM systems simplify the externally visible result to allow or deny, even when their internal policy evaluation is more sophisticated.

# 🗁 Allow and Deny Policies

Authorization policies commonly contain allow and deny rules.

**Allow policy**

Grants permission to perform specified actions on specified resources.

Example:

A developer can read application logs.

**Deny policy**

Explicitly prohibits specified operations.

Example:

A developer cannot delete production databases.

Explicit deny behavior varies by platform, but in AWS IAM an applicable explicit deny overrides an applicable allow.

# 🗁 Default Deny

Default deny means access is rejected unless an applicable authorization rule grants permission.

This approach reduces accidental exposure caused by missing or incomplete policy configuration.

Example:

An identity has no permission to delete storage objects.

The authorization system denies the operation unless an applicable policy grants that permission.

Default deny is a fundamental security design principle, but the exact mechanics differ among authorization systems.

# 🗁 Explicit Deny

An explicit deny is a policy rule that directly prohibits an operation.

For example:

* Prevent deletion of production backups.
* Block access to restricted storage.
* Prohibit modification of security logging.
* Deny access outside approved conditions.

In AWS IAM, an applicable explicit deny takes precedence over an allow.

Azure and Google Cloud have their own deny-policy mechanisms and scope-specific evaluation behavior.

# 🗁 Authorization Evaluation Flow

```mermaid
flowchart TD
    Start[Access Request]
    Identity[Identify Principal]
    Action[Identify Requested Action]
    Resource[Identify Target Resource]
    Policies[Collect Applicable Policies]
    Context[Evaluate Conditions]
    Explicit{Applicable Explicit Deny?}
    Allow{Applicable Allow?}
    Permit[Permit Access]
    Deny[Reject Access]

    Start --> Identity
    Identity --> Action
    Action --> Resource
    Resource --> Policies
    Policies --> Context
    Context --> Explicit
    Explicit -->|Yes| Deny
    Explicit -->|No| Allow
    Allow -->|Yes| Permit
    Allow -->|No| Deny
```

This diagram illustrates a simplified policy evaluation model. Real cloud providers use different policy composition, inheritance, and restriction rules.

# 🗁 Permission Fundamentals

A permission specifies an operation that an identity may perform.

Common permission categories include:

| Category | Example Operations |
|---|---|
| Read | View resources and retrieve data |
| Write | Create or update data |
| Delete | Remove resources |
| List | Enumerate resources |
| Execute | Run an operation or function |
| Manage | Configure or administer resources |
| Delegate | Assign permissions or transfer authority |

Permissions should be specific enough to avoid granting unnecessary capabilities.

# 🗁 Resource-Level Permissions

Resource-level permissions restrict access to specific resources.

For example:

A developer may read objects in a development storage bucket but cannot access production storage.

A resource-level authorization rule can be more restrictive than a broad project-level or account-level assignment.

Where supported, prefer narrow resource scopes.

# 🗁 Scope and Inheritance

A scope defines the boundary at which a permission assignment or policy applies.

Common scopes include:

* Organization.
* Account.
* Management group.
* Subscription.
* Folder.
* Project.
* Resource group.
* Individual resource.

Permissions may be inherited from parent scopes.

For example:

A user assigned a role at a project level may receive access to supported resources within that project.

Inheritance can simplify administration, but broad parent-level assignments may unintentionally expose sensitive resources.

# 🗁 Role-Based Authorization

Role-Based Access Control (RBAC) assigns permissions through predefined or custom roles.

Example roles:

| Role | Typical Responsibility |
|---|---|
| Viewer | Read resource information |
| Developer | Build and deploy applications |
| Operator | Perform approved operational tasks |
| Administrator | Manage infrastructure |
| Security Analyst | Review security events |
| Auditor | Inspect configurations and evidence |

Roles simplify permission management by grouping related permissions.

However, roles must be designed carefully. A role with excessive permissions can create unnecessary security exposure.

# 🗁 Attribute-Based Authorization

Attribute-Based Access Control (ABAC) evaluates attributes associated with the principal, resource, action, and environment.

Example attributes:

**Principal attributes**

* Department.
* Job title.
* Organization.
* Clearance level.

**Resource attributes**

* Environment.
* Data classification.
* Project owner.
* Application name.

**Environment attributes**

* Request time.
* Network location.
* Device compliance.
* Authentication strength.

Example authorization rule:

Allow an engineering user to access a resource when the resource belongs to the development environment and the user belongs to the approved engineering department.

# 🗁 Policy-Based Authorization

Policy-Based Access Control uses policy rules to evaluate access requests.

A policy may combine:

* Principal identity.
* Role membership.
* Requested operation.
* Resource attributes.
* Environmental conditions.
* Organizational restrictions.

Policy-based authorization provides centralized control over complex access requirements.

# 🗁 RBAC vs ABAC vs PBAC

| Feature | RBAC | ABAC | PBAC |
|---|---|---|---|
| Main mechanism | Roles | Attributes | Policy rules |
| Access decision | Role assignment | Attribute evaluation | Policy evaluation |
| Complexity | Low to medium | Medium to high | Depends on policy design |
| Flexibility | Structured | Highly contextual | Highly configurable |
| Example | Developer can deploy | Engineering can access development resources | Permit access under approved conditions |

These approaches are not mutually exclusive. Modern authorization systems often combine roles, attributes, and policies.

# 🗁 Relationship-Based Access Control

Relationship-Based Access Control (ReBAC) evaluates relationships between identities and resources.

Example relationships:

* User belongs to a team.
* Team owns a project.
* Project contains a repository.
* User is a collaborator on a document.
* Service is associated with an application.

ReBAC is useful in systems where access depends on ownership, membership, collaboration, or hierarchical relationships.

# 🗁 Context-Aware Authorization

Context-aware authorization evaluates additional information about an access request.

Possible context signals include:

* Time of request.
* Source IP address.
* Network location.
* Device security posture.
* Authentication strength.
* Session risk.
* Resource sensitivity.
* Workload environment.

Example:

A cloud administrator may access a sensitive management interface only when using an approved device and satisfying the required MFA policy.

Contextual authorization should avoid relying on a single signal, such as IP address, as proof of identity.

# 🗁 Separation of Duties

Separation of duties ensures that sensitive operations are divided among multiple identities or responsibilities.

Example:

* Developer submits a production deployment.
* Release manager approves it.
* Deployment service executes it.
* Auditor reviews the deployment record.

This reduces the risk of a single identity controlling every stage of a sensitive operation.

# 🗁 Privileged Authorization

Privileged authorization controls access to sensitive administrative operations.

Examples:

* Modify IAM policies.
* Create administrator identities.
* Delete production databases.
* Change firewall rules.
* Disable audit logging.
* Modify encryption settings.

Privileged access should be:

* Restricted to approved identities.
* Granted only when necessary.
* Time-limited where supported.
* Protected by strong authentication.
* Monitored and audited.
* Reviewed periodically.

# 🗁 Just-in-Time Authorization

Just-in-Time (JIT) access grants elevated permissions only when required and for a limited duration.

Example:

A developer needs temporary permission to investigate a production issue.

Instead of maintaining permanent administrator access, the developer requests a temporary elevated role.

```mermaid
sequenceDiagram
    actor User
    participant Approval as Approval System
    participant IAM as IAM Platform
    participant Resource as Protected Resource

    User->>Approval: Request temporary elevated access
    Approval->>Approval: Validate request
    Approval-->>User: Request approved
    Approval->>IAM: Grant temporary role
    User->>Resource: Perform approved operation
    IAM->>IAM: Temporary assignment expires
    IAM-->>Resource: Elevated access no longer available
```

JIT access reduces standing privileges and limits the time during which elevated permissions are available.

# 🗁 Authorization in Distributed Systems

Modern cloud applications often consist of multiple services.

Each service may need to authorize requests independently.

Example:

* API gateway receives an external request.
* Authentication service verifies the token.
* Order service checks the user's order permissions.
* Payment service verifies payment-specific access.
* Database enforces its own database-level privileges.

A successful authorization at one layer does not automatically authorize every downstream operation.

# 🗁 Application-Level Authorization

Applications should enforce authorization at appropriate security boundaries.

Common approaches include:

* Middleware-based permission checks.
* Route-level authorization.
* Service-level authorization.
* Object-level access checks.
* Database-level permissions.
* Policy engines.

Example using Express.js middleware:

```javascript
function requirePermission(permission) {
  return (req, res, next) => {
    const permissions = req.user?.permissions ?? [];

    if (!permissions.includes(permission)) {
      return res.status(403).json({
        message: "Forbidden"
      });
    }

    next();
  };
}

app.delete(
  "/api/projects/:projectId",
  requirePermission("project:delete"),
  deleteProject
);
```

This is an illustrative application-level check. Production systems must ensure that `req.user` and its permissions come from trusted authentication and authorization mechanisms.

# 🗁 Object-Level Authorization

Object-level authorization determines whether a user can access a particular object.

For example:

A user may have permission to read documents generally but should only access documents belonging to their organization.

An application must check ownership, tenant boundaries, or other relevant relationships.

Failure to enforce object-level authorization can result in insecure direct object reference vulnerabilities and broken object-level authorization.

Example:

```javascript
async function getDocument(req, res) {
  const document = await Document.findById(req.params.id);

  if (!document) {
    return res.status(404).json({
      message: "Document not found"
    });
  }

  if (document.organizationId !== req.user.organizationId) {
    return res.status(403).json({
      message: "Access denied"
    });
  }

  return res.json(document);
}
```

The database query and authorization check should be designed to prevent cross-tenant data exposure and race conditions.

# 🗁 Database-Level Authorization

Databases provide their own authorization mechanisms.

Common controls include:

* Database users.
* Roles.
* Schema permissions.
* Table permissions.
* Column-level permissions.
* Row-level security.
* Stored procedure execution permissions.

Example PostgreSQL authorization:

```sql
CREATE ROLE app_reader;

GRANT CONNECT ON DATABASE application_db
TO app_reader;

GRANT USAGE ON SCHEMA public
TO app_reader;

GRANT SELECT ON TABLE public.products
TO app_reader;
```

This grants the role read access to the specified table, subject to other applicable database controls.

Example PostgreSQL row-level security:

```sql
ALTER TABLE documents
ENABLE ROW LEVEL SECURITY;

CREATE POLICY document_owner_policy
ON documents
FOR SELECT
USING (
    owner_id = current_setting('app.user_id', true)::uuid
);
```

The application must establish the user context securely. User-controlled session variables must not be trusted without appropriate database and application safeguards.

# 🗁 Authorization in AWS

AWS authorization uses IAM policies and other service-specific controls.

Important concepts include:

* Identity-based policies.
* Resource-based policies.
* IAM roles.
* Trust policies.
* Permission boundaries.
* Session policies.
* Service control policies.
* Resource control policies where supported.
* Explicit denies.

AWS policy evaluation depends on the principal, resource, action, applicable policy types, and request context.

An explicit deny in an applicable policy overrides an allow.

Example: inspect the policies attached to an IAM role.

```bash
aws iam list-attached-role-policies \
  --role-name <role-name>
```

List inline role policies:

```bash
aws iam list-role-policies \
  --role-name <role-name>
```

Retrieve a role's trust policy:

```bash
aws iam get-role \
  --role-name <role-name>
```

Simulate whether an identity policy permits an operation:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn <principal-arn> \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::example-bucket/example.txt
```

The IAM policy simulator is useful for analysis, but it does not necessarily reproduce every runtime service authorization condition or external control.

# 🗁 AWS Identity-Based Policy Example

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadApplicationObjects",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::application-data/*"
    }
  ]
}
```

This policy allows reading objects from the specified bucket.

It does not grant object deletion or bucket listing through this statement.

# 🗁 AWS Explicit Deny Example

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PreventProductionDeletion",
      "Effect": "Deny",
      "Action": [
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::production-data/*"
    }
  ]
}
```

An applicable explicit deny prevents the specified deletion operation even if another applicable policy allows it.

# 🗁 Authorization in Microsoft Azure

Azure uses Azure Role-Based Access Control (Azure RBAC) to authorize access to Azure resources.

Important concepts include:

* Security principals.
* Role definitions.
* Role assignments.
* Scopes.
* Management groups.
* Subscriptions.
* Resource groups.
* Resources.
* Deny assignments.
* Conditions in supported scenarios.

A role assignment connects a principal, role definition, and scope.

Example:

```text
Principal + Role Definition + Scope = Role Assignment
```

Azure role assignments may be inherited through supported scope hierarchies.

Example: inspect role assignments.

```bash
az role assignment list \
  --all \
  --output table
```

List assignments for a specific scope:

```bash
az role assignment list \
  --scope <resource-scope> \
  --output table
```

Create a role assignment:

```bash
az role assignment create \
  --assignee <principal-id> \
  --role "Reader" \
  --scope <resource-scope>
```

Azure authorization can also be affected by deny assignments and other applicable platform controls.

# 🗁 Azure Custom Role Example

A custom role definition describes the permissions available to users assigned that role.

Illustrative JSON structure:

```json
{
  "Name": "Application Resource Reader",
  "IsCustom": true,
  "Description": "Read selected application resources",
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Storage/storageAccounts/read"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/subscriptions/<subscription-id>"
  ]
}
```

This example illustrates management-plane permissions. Data-plane permissions are defined separately where applicable.

# 🗁 Authorization in Google Cloud

Google Cloud IAM uses roles and policy bindings to grant permissions to principals.

Important concepts include:

* Basic roles.
* Predefined roles.
* Custom roles.
* IAM allow policies.
* IAM deny policies where supported.
* IAM conditions.
* Resource hierarchy.
* Principal access boundaries where supported.

An IAM policy binding associates a principal with a role.

Example:

```text
Principal + Role + Resource Policy = Access Grant
```

Google Cloud permissions are generally granted through roles rather than individually assigned in ordinary IAM policy bindings.

Example: inspect a project's IAM policy.

```bash
gcloud projects get-iam-policy <project-id>
```

Example: grant a predefined role.

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="user:developer@example.com" \
  --role="roles/viewer"
```

This grants the Viewer role at the project level.

A narrower resource-level assignment should be used when supported and appropriate.

# 🗁 Cloud Authorization Comparison

| Feature | AWS | Azure | Google Cloud |
|---|---|---|---|
| Main authorization model | IAM policies | Azure RBAC | Cloud IAM |
| Permission structure | Actions and resources | Role definitions | Permissions grouped into roles |
| Assignment mechanism | Identity and resource policies | Role assignments | IAM policy bindings |
| Scope | Account and supported resource scopes | Management group through resource | Organization through resource |
| Conditions | Supported policy conditions | Supported role assignment conditions and other controls | IAM conditions |
| Explicit deny | IAM explicit deny | Deny assignments and other controls | IAM deny policies where supported |
| Policy boundaries | Permission boundaries and organization controls | Scope and applicable platform controls | Deny policies and principal access boundaries where supported |

Although the providers share authorization concepts, their policy evaluation engines are not interchangeable.

# 🗁 Policy Evaluation Considerations

Authorization decisions may be affected by several policy layers.

**Identity policies**

Define permissions associated with an identity.

**Resource policies**

Define which principals can access a resource.

**Trust policies**

Define which principals may assume a role or establish a trusted relationship.

**Permission boundaries**

Restrict the maximum permissions an identity-based policy can grant in supported systems.

**Session policies**

Further restrict permissions available during a temporary session in supported systems.

**Organization-level policies**

Apply administrative restrictions across accounts, projects, or organizational structures.

**Conditional policies**

Evaluate additional context before permitting access.

A policy that appears to grant permission does not necessarily guarantee that the final request will be allowed.

# 🗁 Authorization Auditing

Authorization auditing records access decisions and administrative changes.

Important events include:

* Permission granted.
* Permission denied.
* Role assignment created.
* Role assignment removed.
* Policy modified.
* Privileged access activated.
* Resource policy changed.
* Service identity permissions modified.
* Access boundary changed.
* Administrative role assumed.

Useful audit information includes:

| Field | Purpose |
|---|---|
| Principal | Identify who requested access |
| Action | Identify the requested operation |
| Resource | Identify the target |
| Decision | Record allow or deny |
| Timestamp | Establish when it occurred |
| Source context | Understand request origin |
| Policy information | Support investigation |
| Correlation ID | Connect related events |

Audit records should be protected against unauthorized modification and retained according to organizational requirements.

# 🗁 Common Authorization Vulnerabilities

**Excessive permissions**

Identities receive broader permissions than their responsibilities require.

**Broken Object-Level Authorization**

Users can access objects belonging to other users or tenants.

**Privilege escalation**

An identity can obtain higher privileges through unintended permission combinations.

**Insecure direct object references**

An application exposes object identifiers without properly checking authorization.

**Missing function-level authorization**

Sensitive application functions can be called without the required permissions.

**Confused deputy problem**

A privileged service is tricked into using its authority on behalf of an unauthorized requester.

**Cross-tenant access**

A user from one tenant can access another tenant's resources.

**Policy misconfiguration**

Incorrect conditions, scopes, or inheritance expose protected resources.

# 🗁 Authorization Best Practices

* Apply least privilege.
* Use default-deny authorization.
* Prefer narrowly scoped resource permissions.
* Use roles for consistent permission management.
* Separate human and workload permissions.
* Avoid permanent administrator access.
* Use JIT access for elevated operations.
* Review inherited permissions.
* Validate ownership and tenant boundaries.
* Enforce authorization at every relevant application layer.
* Protect policy administration.
* Monitor privilege changes.
* Test authorization rules.
* Document sensitive access paths.
* Review permissions periodically.
* Separate deployment approval from execution where appropriate.

# 🗁 Practical Lab: Build an Authorization Matrix

**Objective**

Design access permissions for a small cloud application.

Assume the application has the following identities:

* Developer.
* Cloud administrator.
* Security analyst.
* Auditor.
* Backend application.

Resources:

* Application storage.
* Production database.
* Development database.
* Monitoring dashboard.
* Deployment pipeline.

Create an authorization matrix.

| Identity | Storage | Production DB | Development DB | Monitoring | Deployment |
|---|---|---|---|---|---|
| Developer | Read/write development data | No access by default | Read/write as required | Read | Submit deployment |
| Cloud Administrator | Administrative access as required | Administrative access | Administrative access | Administrative access | Manage configuration |
| Security Analyst | Read relevant security data | Limited security visibility | Limited security visibility | Read | No deployment by default |
| Auditor | Read approved evidence | Read-only where approved | Read-only where approved | Read | Read deployment records |
| Backend Application | Application-specific access | Application-specific database access | Only if required | Publish required telemetry | No administrative access |

Tasks:

1. Identify each identity's responsibilities.
2. Define required actions for each resource.
3. Assign appropriate roles.
4. Identify excessive permissions.
5. Define privileged operations.
6. Add conditions where necessary.
7. Document access review requirements.

Expected result:

An authorization matrix that supports least privilege and separation of duties.

# 🗁 Practical Lab: Evaluate an Access Request

**Objective**

Understand how authorization policies determine access.

Consider the following request:

```text
Principal: developer@example.com
Action: storage.objects.delete
Resource: production-backups/archive.zip
Context: Development network
```

Applicable policy rules:

```text
Rule A:
Allow storage.objects.read
for development resources.

Rule B:
Allow storage.objects.write
for development resources.

Rule C:
Deny storage.objects.delete
for production resources.
```

Tasks:

1. Identify the principal.
2. Identify the requested action.
3. Identify the target resource.
4. Determine whether Rule A applies.
5. Determine whether Rule B applies.
6. Determine whether Rule C applies.
7. Explain the final access decision.
8. Identify what would need to change for a legitimate deletion request to be approved.

Expected result:

The request is denied because the requested production deletion operation is explicitly prohibited by Rule C.

# 🗁 Practical Lab: Inspect Cloud Permissions

**Objective**

Inspect existing permissions in a cloud environment.

AWS:

```bash
aws iam list-roles
aws iam list-policies --scope Local
aws iam list-attached-user-policies \
  --user-name <user-name>
```

Azure:

```bash
az role assignment list \
  --all \
  --output table

az role definition list \
  --output table
```

Google Cloud:

```bash
gcloud projects get-iam-policy <project-id>

gcloud iam roles list
```

Tasks:

1. Identify privileged roles.
2. Identify broad permission assignments.
3. Find unnecessary permissions.
4. Review role scopes.
5. Identify inherited access.
6. Document potential privilege escalation paths.
7. Recommend permission reductions.

Perform inspection using an authorized test environment.

# 🗁 Authorization Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| Access denied | Missing permission | Inspect effective permissions and applicable policies |
| Unexpected access granted | Broad inherited role | Review parent-scope assignments |
| Role assignment has no effect | Incorrect scope or principal | Verify role assignment details |
| Explicit deny blocks access | Applicable deny rule | Review the deny policy and approved exception process |
| Application exposes another user's data | Missing object-level authorization | Enforce ownership and tenant checks |
| Workload cannot access a resource | Incorrect workload role or resource policy | Verify principal and required permissions |
| Privilege escalation detected | Excessive role-management permissions | Restrict role administration and delegation |
| Deployment fails | Missing deployment permissions | Identify required operations and assign scoped access |
| Cross-tenant access occurs | Tenant isolation failure | Enforce tenant-aware authorization at service and data layers |
| Permission changes are inconsistent | Policy propagation or cached authorization state | Verify current policy and refresh relevant sessions or caches |

# 🗁 Knowledge Check

1. What is authorization?
2. How does authorization differ from authentication?
3. What are principal, action, and resource?
4. What is an authorization policy?
5. What is the difference between an allow and an explicit deny?
6. What does default deny mean?
7. What is RBAC?
8. How does ABAC evaluate access?
9. What is Policy-Based Access Control?
10. What is Relationship-Based Access Control?
11. What is a Policy Enforcement Point?
12. What is a Policy Decision Point?
13. What is scope inheritance?
14. What is Just-in-Time authorization?
15. Why is object-level authorization important?
16. How does AWS IAM evaluate explicit deny?
17. What is an Azure role assignment?
18. What is a Google Cloud IAM policy binding?
19. What is privilege escalation?
20. Why should authorization decisions be audited?

# 🗁 Summary

Authorization determines whether an authenticated principal can perform a specific action on a protected resource.

It uses permissions, roles, policies, scopes, attributes, relationships, and contextual conditions to make access decisions.

Effective authorization requires least privilege, default-deny behavior, appropriate resource boundaries, secure policy administration, and continuous auditing.

Authorization must be enforced consistently across cloud infrastructure, applications, APIs, and databases.

This completes the IAM fundamentals subsection. The next section begins with user identity management.
