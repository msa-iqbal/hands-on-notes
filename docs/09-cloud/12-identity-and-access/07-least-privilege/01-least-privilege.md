# Principle of Least Privilege

The Principle of Least Privilege (PoLP) is a fundamental security principle that ensures every user, application, service, and process receives only the permissions required to perform its intended tasks.

An identity should not receive additional access simply because it might be useful in the future.

For example, a reporting application that reads database records should not have permission to:

* Delete database instances.
* Create cloud administrators.
* Modify network security policies.
* Access unrelated production systems.
* Change organization-wide security settings.

It should receive only the permissions necessary to retrieve the required reporting data.

Least privilege reduces the impact of compromised accounts, accidental changes, malicious activity, and excessive access.

# 🗁 What Is the Principle of Least Privilege?

Least privilege means granting the minimum permissions necessary for a specific identity to perform an authorized task.

The principle applies to:

* Human users.
* Application identities.
* Service accounts.
* Virtual machines.
* Containers.
* Serverless functions.
* CI/CD pipelines.
* Database accounts.
* Network services.
* Administrative processes.

Example:

```text
Identity: application-log-reader

Required:
- Read application logs.
- View approved log groups.

Not Required:
- Delete logs.
- Modify IAM policies.
- Create virtual machines.
- Manage cloud accounts.
```

The identity should receive only the required read permissions.

# 🗁 Why Least Privilege Matters

Excessive permissions increase the potential impact of security incidents.

Consider an application that uses an administrator identity.

If an attacker compromises the application, the attacker may inherit administrative permissions.

If the application instead uses a restricted identity, the attacker's access is limited to the permissions assigned to that identity.

Benefits include:

* Reduced attack surface.
* Lower impact of credential compromise.
* Reduced accidental changes.
* Improved accountability.
* Easier access reviews.
* Better compliance.
* More predictable authorization.
* Stronger separation of responsibilities.

# 🗁 Least Privilege Architecture

```mermaid
flowchart TD
    Request[Identity Requests Operation]
    Identity[Identify Principal]
    Policy[Evaluate Assigned Permissions]
    Scope[Check Resource Scope]
    Context[Evaluate Conditions]
    Decision{Permission Required and Allowed?}
    Allow[Allow Operation]
    Deny[Deny Operation]
    Audit[Record Relevant Event]

    Request --> Identity
    Identity --> Policy
    Policy --> Scope
    Scope --> Context
    Context --> Decision
    Decision -->|Yes| Allow
    Decision -->|No| Deny
    Allow --> Audit
    Deny --> Audit
```

The authorization system evaluates the identity's permissions and applicable restrictions before allowing access.

# 🗁 Minimum Necessary Access

Every permission should have a clear operational purpose.

Consider this application:

```text
Application: Image Processor

Required operations:
- Read uploaded images.
- Write resized images.
- Read application configuration.

Unnecessary operations:
- Delete storage accounts.
- Create IAM users.
- Modify firewall rules.
- Access billing information.
```

The application should receive permissions for the approved storage locations and configuration resources only.

# 🗁 Least Privilege and the CIA Triad

Least privilege supports the three fundamental security objectives.

| Security Objective | How Least Privilege Helps |
|---|---|
| Confidentiality | Restricts access to sensitive information |
| Integrity | Prevents unauthorized modifications |
| Availability | Reduces accidental or malicious deletion and disruption |

For example, a monitoring identity that can read system metrics but cannot restart or delete production infrastructure has a smaller potential impact if compromised.

# 🗁 Least Privilege vs Excessive Privilege

| Characteristic | Least Privilege | Excessive Privilege |
|---|---|---|
| Access | Minimum required | Broader than necessary |
| Security exposure | Reduced | Increased |
| Credential compromise | Limited potential impact | Potentially severe impact |
| Administration | Requires deliberate permission design | Often easier initially |
| Auditing | More meaningful role assignments | More difficult to review |
| Operational risk | Controlled | Higher |

Excessive permissions often develop because administrators grant broad access to avoid troubleshooting authorization problems.

A better approach is to identify the missing permission and grant only what is necessary.

# 🗁 Least Privilege Implementation Process

A practical implementation process includes:

1. Identify identities and workloads.
2. Identify their business and technical responsibilities.
3. Document required operations.
4. Identify required resources.
5. Define the minimum permissions.
6. Assign permissions at the narrowest practical scope.
7. Test normal application operations.
8. Test prohibited operations.
9. Monitor actual permission usage.
10. Remove unnecessary permissions.
11. Review access periodically.

# 🗁 Permission Discovery

Before creating a role or policy, determine what an identity actually needs.

Useful information includes:

* Application documentation.
* API operations.
* Resource access requirements.
* Audit logs.
* Authorization failures.
* Cloud activity records.
* Developer and system owner input.
* Runtime behavior.

Permission discovery should cover normal operations, scheduled jobs, failure handling, and recovery procedures.

Do not grant administrator access merely because the required permissions are not yet understood.

# 🗁 Least Privilege and Scope

Permissions should be assigned at the narrowest practical resource scope.

Example:

```text
Cloud Organization
    |
    +-- Production Project
    |       |
    |       +-- Application Storage
    |       |
    |       +-- Application Database
    |
    +-- Development Project
            |
            +-- Development Storage
            |
            +-- Development Database
```

A reporting application that reads production reports should not automatically receive access to every resource in the production project.

Where supported, assign access directly to the approved storage resource or resource group.

# 🗁 Least Privilege and RBAC

Role-Based Access Control supports least privilege by grouping permissions into reusable roles.

Example:

| Role | Permissions |
|---|---|
| Application Viewer | Read application configuration |
| Log Reader | Read approved logs |
| Database Reader | Read approved database information |
| Deployment Operator | Deploy approved application resources |
| Security Auditor | Inspect security settings |

A role should contain only the permissions required by its intended responsibility.

Avoid assigning broad roles such as Owner or Administrator when a narrower role is sufficient.

# 🗁 Least Privilege and ABAC

Attribute-Based Access Control can add contextual restrictions to authorization decisions.

Example:

```text
Principal Department: Engineering
Resource Environment: Development
Requested Action: Deploy Application

Policy:
Allow deployment only when:
- Principal department is Engineering.
- Resource environment is Development.
- Identity is authenticated.
```

ABAC can restrict access based on:

* Department.
* Job role.
* Environment.
* Resource classification.
* Application identity.
* Network location.
* Time.
* Device posture.
* Request context.

RBAC and ABAC can be combined to provide structured roles with contextual authorization.

# 🗁 Just-in-Time Privileged Access

Just-in-Time (JIT) access provides privileged permissions only when they are needed.

Instead of maintaining permanent administrator access, an identity requests elevated permissions for a limited period.

Example:

```mermaid
flowchart TD
    User[Administrator]
    Request[Request Elevated Access]
    Approval[Approval or Policy Validation]
    Grant[Temporary Privileged Role]
    Task[Perform Approved Task]
    Expire[Access Expires]
    Review[Audit and Review]

    User --> Request
    Request --> Approval
    Approval -->|Approved| Grant
    Approval -->|Rejected| Review
    Grant --> Task
    Task --> Expire
    Expire --> Review
```

JIT access reduces the amount of time privileged permissions remain available.

# 🗁 Just-Enough Administration

Just-Enough Administration (JEA) limits administrative access to a defined set of approved operations.

Instead of giving an administrator unrestricted control over a system, JEA exposes only the commands and operations required for a task.

For example:

```text
Support Engineer:

Allowed:
- Restart approved application service.
- Read service status.
- Inspect application logs.

Not Allowed:
- Create operating system administrators.
- Modify firewall configuration.
- Change security policies.
- Delete application data.
```

JEA is especially useful in operational environments where support teams need limited administrative capabilities.

# 🗁 Temporary Access

Temporary access is useful for:

* Incident response.
* Production troubleshooting.
* Maintenance.
* Database migrations.
* Infrastructure deployment.
* Security investigations.
* Emergency recovery.

Temporary access should have:

* An explicit purpose.
* An authorized requester.
* Appropriate approval.
* A defined expiration.
* A limited scope.
* An audit trail.

Access should expire automatically whenever the platform supports it.

# 🗁 Privileged Identity Management

Privileged Identity Management (PIM) controls how privileged roles are assigned and activated.

A PIM workflow may require:

* Eligibility instead of permanent assignment.
* Multi-factor authentication.
* Approval.
* Justification.
* Time-limited activation.
* Notifications.
* Audit records.

Microsoft Entra Privileged Identity Management is one example of this approach.

Similar just-in-time privilege models are available through other cloud platforms and privileged access management solutions.

# 🗁 AWS Least Privilege

AWS IAM supports least privilege through:

* IAM policies.
* IAM roles.
* Resource-based policies.
* Permissions boundaries.
* Session policies.
* Service control policies.
* IAM Access Analyzer.
* Policy validation and simulation.

AWS workloads should generally use IAM roles and temporary credentials instead of embedded access keys.

# 🗁 AWS Least-Privilege Policy Example

Suppose an application needs to read objects from a specific S3 prefix.

A narrow policy might be:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::company-reports/approved/*"
    }
  ]
}
```

This policy grants object-read access to the specified prefix.

It does not grant:

* Object deletion.
* Bucket configuration changes.
* IAM administration.
* Access to unrelated buckets.

Some operations, such as listing bucket contents, require additional permissions on the bucket ARN. Add them only when the application actually needs them.

# 🗁 AWS Policy Simulation

AWS IAM Policy Simulator can help test authorization decisions.

Example:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn <role-or-user-arn> \
  --action-names s3:GetObject s3:DeleteObject \
  --resource-arns arn:aws:s3:::company-reports/approved/example.pdf
```

The simulation helps determine whether the evaluated identity is allowed to perform the requested operations under the simulated policy context.

It does not replace testing against the actual service and its complete authorization context.

# 🗁 AWS IAM Access Analyzer

IAM Access Analyzer helps identify unintended access and validate policies.

Useful capabilities include:

* External access analysis.
* Unused access analysis.
* Policy validation.
* Policy generation based on CloudTrail activity.
* Findings for resource access configurations.

Example:

```bash
aws accessanalyzer list-analyzers
```

Inspect findings:

```bash
aws accessanalyzer list-findings \
  --analyzer-arn <analyzer-arn>
```

Use findings to identify broad or unnecessary permissions and investigate unexpected external access.

# 🗁 AWS Service Control Policies

Service Control Policies (SCPs) establish maximum available permissions for principals in AWS Organizations accounts.

SCPs can restrict what identities in member accounts are allowed to do.

They do not directly grant permissions.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": [
        "iam:CreateAccessKey"
      ],
      "Resource": "*"
    }
  ]
}
```

This example denies access-key creation within the affected organizational scope, subject to AWS Organizations applicability and exceptions.

# 🗁 Azure Least Privilege

Azure supports least privilege through:

* Azure RBAC.
* Custom roles.
* Resource-level scope.
* Managed identities.
* Microsoft Entra groups.
* Privileged Identity Management.
* Conditional Access.
* Access reviews.
* Deny assignments.
* Azure Policy.

Azure role assignments should be scoped as narrowly as practical.

# 🗁 Azure Custom Role Example

A custom role can grant read access to selected resource types.

```json
{
  "Name": "Application Resource Inspector",
  "IsCustom": true,
  "Description": "Read selected application resource information.",
  "Actions": [
    "Microsoft.Web/sites/read",
    "Microsoft.Resources/subscriptions/resourceGroups/read"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/subscriptions/<subscription-id>"
  ]
}
```

Create the role:

```bash
az role definition create \
  --role-definition application-inspector.json
```

Assign it at a resource group scope:

```bash
az role assignment create \
  --assignee <principal-id> \
  --role "Application Resource Inspector" \
  --scope <resource-group-id>
```

# 🗁 Azure Privileged Identity Management

Microsoft Entra PIM helps control privileged role activation.

A typical workflow includes:

1. Assign an eligible role.
2. Configure activation requirements.
3. Require justification.
4. Require MFA where appropriate.
5. Require approval for sensitive roles.
6. Set an activation duration.
7. Review activation history.

This helps reduce permanent privileged access.

# 🗁 Azure Access Reviews

Access reviews allow organizations to periodically review whether identities should retain their access.

Reviews can cover:

* Group memberships.
* Application access.
* Privileged role assignments.
* Guest users.
* Resource access.

Reviewers should consider whether the identity still requires the permission and whether its scope remains appropriate.

# 🗁 Google Cloud Least Privilege

Google Cloud provides several capabilities for least-privilege access:

* Predefined IAM roles.
* Custom IAM roles.
* IAM Conditions.
* Service account impersonation.
* Workload Identity Federation.
* IAM Deny policies where supported.
* Principal Access Boundary policies where supported.
* Policy Troubleshooter.
* Policy Analyzer.
* IAM Recommender.

Prefer predefined roles that closely match the workload's requirements.

Avoid broad basic roles such as Owner and Editor for routine production workloads.

# 🗁 Google Cloud Custom Role Example

Create a custom role containing selected permissions:

```bash
gcloud iam roles create applicationInspector \
  --project=<project-id> \
  --title="Application Inspector" \
  --description="Read-only application inspection permissions" \
  --permissions=compute.instances.get,compute.instances.list \
  --stage=GA
```

Assign the role:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="user:developer@example.com" \
  --role="projects/<project-id>/roles/applicationInspector"
```

The role's permissions should be reviewed for service compatibility and scope requirements.

# 🗁 Google Cloud IAM Recommender

IAM Recommender can identify permissions and roles that appear unnecessary based on observed usage and available recommendation signals.

Example:

```bash
gcloud recommender recommendations list \
  --project=<project-id> \
  --location=global \
  --recommender=google.iam.policy.Recommender
```

Review recommendations carefully before applying changes.

A permission that has not recently been used may still be necessary for infrequent maintenance or disaster recovery.

# 🗁 Workload Least Privilege

Applications and automated workloads need the same permission discipline as human identities.

Examples:

| Workload | Required Access |
|---|---|
| Image Processor | Read and write approved object prefixes |
| Reporting Service | Read reporting database |
| Backup Agent | Create and inspect approved backups |
| Monitoring Agent | Read metrics and logs |
| CI/CD Pipeline | Deploy approved application resources |
| Secret Retrieval Service | Read specific application secrets |

Best practices include:

* Use a dedicated identity for each workload.
* Avoid shared administrator credentials.
* Use temporary credentials.
* Restrict permissions to approved resources.
* Separate environments.
* Review workload access.
* Monitor identity behavior.
* Remove identities when workloads are retired.

# 🗁 Least Privilege in CI/CD

CI/CD pipelines frequently require access to source repositories, build systems, artifact registries, and cloud deployment services.

A pipeline should not automatically receive full cloud administrator access.

Example:

```text
Pipeline: Production Deployment

Required:
- Read approved source repository.
- Publish application image.
- Deploy application to production service.
- Read required deployment configuration.

Not Required:
- Create organization administrators.
- Delete unrelated databases.
- Change account-wide security settings.
```

Use workload identity federation or other supported temporary authentication mechanisms.

Separate build, deployment, and infrastructure administration permissions where practical.

# 🗁 Least Privilege in Kubernetes

Kubernetes RBAC controls access to Kubernetes API resources.

Important objects include:

* Role.
* ClusterRole.
* RoleBinding.
* ClusterRoleBinding.
* ServiceAccount.

A Role grants permissions within a namespace.

A ClusterRole can define permissions across a cluster or reusable resource rules.

Example Role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: development
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

Bind the role to a service account:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: development
subjects:
  - kind: ServiceAccount
    name: application-reader
    namespace: development
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Apply the manifests:

```bash
kubectl apply -f pod-reader-role.yaml
kubectl apply -f pod-reader-binding.yaml
```

Check permissions:

```bash
kubectl auth can-i get pods \
  --as=system:serviceaccount:development:application-reader \
  -n development
```

Check a prohibited operation:

```bash
kubectl auth can-i delete pods \
  --as=system:serviceaccount:development:application-reader \
  -n development
```

The second operation should be denied by this Role.

# 🗁 Least Privilege in Databases

Database accounts should receive only the privileges required by their applications.

Example:

```sql
CREATE ROLE report_reader
LOGIN
PASSWORD 'replace-with-a-secure-secret';

GRANT CONNECT ON DATABASE reporting_db TO report_reader;

GRANT USAGE ON SCHEMA reporting TO report_reader;

GRANT SELECT ON ALL TABLES IN SCHEMA reporting TO report_reader;
```

Default privileges can be configured for future tables:

```sql
ALTER DEFAULT PRIVILEGES
IN SCHEMA reporting
GRANT SELECT ON TABLES TO report_reader;
```

For production, manage database credentials through a secure secrets-management system and use appropriate authentication and rotation mechanisms.

# 🗁 Permission Creep

Permission creep occurs when identities accumulate permissions over time.

Common causes include:

* Job changes.
* Temporary access that is never removed.
* Repeated emergency grants.
* Group membership changes.
* Application upgrades.
* Role expansion.
* Incomplete employee offboarding.

A periodic access review should identify permissions that are no longer necessary.

# 🗁 Permission Right-Sizing

Permission right-sizing is the process of adjusting permissions to match actual operational requirements.

A typical process:

```mermaid
flowchart TD
    Current[Current Permissions]
    Usage[Collect Access Usage]
    Analyze[Analyze Required Operations]
    Compare[Compare Assigned and Required Permissions]
    Reduce[Remove Unnecessary Permissions]
    Test[Test Application Behavior]
    Monitor[Monitor for Access Failures]
    Review[Periodic Review]

    Current --> Usage
    Usage --> Analyze
    Analyze --> Compare
    Compare --> Reduce
    Reduce --> Test
    Test --> Monitor
    Monitor --> Review
    Review --> Usage
```

Right-sizing should account for infrequent operations, maintenance windows, backup recovery, and emergency procedures.

# 🗁 Access Review Process

An access review should evaluate:

* Identity ownership.
* Business justification.
* Role assignment.
* Resource scope.
* Permission necessity.
* Last observed usage.
* Privileged access.
* Temporary access expiration.
* Environment separation.
* Group membership.

Possible review outcomes:

| Outcome | Action |
|---|---|
| Approved | Retain current access |
| Reduce | Remove unnecessary permissions |
| Reassign | Change role or scope |
| Suspend | Temporarily disable access |
| Revoke | Remove access completely |
| Investigate | Review unexpected or unclear access |

# 🗁 Monitoring and Auditing

Least privilege must be continuously monitored.

Useful events include:

* Role assignments.
* Policy modifications.
* Privilege escalation.
* Access denied events.
* Service account activity.
* Temporary role activation.
* Credential creation.
* Identity federation events.
* Group membership changes.
* Resource access.

Useful services:

| Platform | Relevant Services |
|---|---|
| AWS | CloudTrail, IAM Access Analyzer, GuardDuty |
| Azure | Microsoft Entra audit logs, Azure Activity Log, PIM |
| Google Cloud | Cloud Audit Logs, Policy Analyzer, IAM Recommender |

Monitoring helps identify excessive access, unexpected permission changes, and unusual identity behavior.

# 🗁 Common Least Privilege Mistakes

**Granting administrator access for convenience**

This creates unnecessary security exposure.

**Using wildcard permissions**

Broad action and resource wildcards may grant far more access than required.

**Sharing workload credentials**

Multiple applications sharing one identity make auditing and revocation difficult.

**Ignoring resource scope**

A permission assigned at account or project level may expose unrelated resources.

**Keeping temporary permissions permanently**

Emergency access should have an expiration and review process.

**Ignoring data-plane permissions**

A management role does not necessarily provide the required access to underlying data.

**Removing permissions without testing**

An unused permission may support an infrequent but important operational task.

**Ignoring non-human identities**

Service accounts, CI/CD pipelines, and automated processes often accumulate excessive access.

# 🗁 Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| Application receives access denied | Required permission is missing | Identify the exact operation and add a narrowly scoped permission |
| User has excessive access | Broad role assignment | Replace with a narrower role |
| Access unexpectedly persists | Inherited role or group membership | Inspect all applicable assignments |
| Application stops after permission reduction | Infrequent required permission was removed | Review logs and restore only the necessary permission |
| Workload uses administrator credentials | Identity design is incomplete | Configure a dedicated workload identity |
| Temporary access does not expire | Missing expiration configuration | Configure supported time-bound access |
| CI/CD pipeline has excessive access | Broad deployment identity | Separate build and deployment permissions |
| Kubernetes workload can modify resources | Overly broad RoleBinding or ClusterRoleBinding | Inspect RBAC rules and bindings |
| Database application can modify records | Excessive database grants | Review database roles and privileges |
| Permission review produces too many findings | Unclear ownership and role structure | Standardize role definitions and ownership |

# 🗁 Practical Lab: AWS Least-Privilege Policy

**Objective**

Create a role that can read objects from one S3 prefix but cannot delete them.

Tasks:

1. Identify the application's required storage prefix.
2. Create an IAM role.
3. Configure its trust policy.
4. Create a policy allowing `s3:GetObject` on the approved prefix.
5. Attach the policy to the role.
6. Test an object-read operation.
7. Test an object-delete operation.
8. Review the authorization result.
9. Inspect relevant CloudTrail events.

Expected result:

The application can read approved objects but cannot delete them.

# 🗁 Practical Lab: Azure Permission Right-Sizing

**Objective**

Replace broad resource access with a narrowly scoped role assignment.

Tasks:

1. Identify a user or group with excessive access.
2. Inspect its current role assignments.
3. Identify the actual operational requirement.
4. Select an appropriate built-in role or define a custom role.
5. Assign the role at the narrowest practical scope.
6. Test expected operations.
7. Test prohibited operations.
8. Review the final assignment.

Expected result:

The identity receives only the required Azure permissions.

# 🗁 Practical Lab: Google Cloud IAM Review

**Objective**

Identify and reduce unnecessary Google Cloud permissions.

Tasks:

1. Inspect project IAM policy bindings.
2. Identify broad basic roles.
3. Review service account permissions.
4. Inspect available IAM Recommender findings.
5. Identify unused or excessive access.
6. Propose narrower predefined or custom roles.
7. Test the replacement assignments.
8. Document the results.

Expected result:

The project uses more narrowly scoped role assignments.

# 🗁 Practical Lab: Kubernetes RBAC

**Objective**

Create a service account that can inspect pods but cannot modify or delete them.

Tasks:

1. Create a development namespace.
2. Create a Kubernetes service account.
3. Create a namespace-scoped Role.
4. Grant `get`, `list`, and `watch` permissions on pods.
5. Create a RoleBinding.
6. Test read operations.
7. Test pod deletion.
8. Inspect the authorization configuration.

Expected result:

The service account can inspect pods but cannot modify or delete them.

# 🗁 Least Privilege Implementation Checklist

* [ ] All human identities have documented responsibilities.
* [ ] All workload identities have documented purposes.
* [ ] Roles contain only necessary permissions.
* [ ] Assignments use narrow resource scopes.
* [ ] Privileged roles are restricted.
* [ ] Temporary access has an expiration.
* [ ] Workload identities use temporary credentials where supported.
* [ ] Development and production access are separated.
* [ ] Group memberships are reviewed.
* [ ] Unused permissions are identified.
* [ ] Access-denied events are monitored.
* [ ] Permission changes are audited.
* [ ] Service account ownership is documented.
* [ ] Emergency access is controlled.
* [ ] Periodic access reviews are completed.

# 🗁 Knowledge Check

1. What is the Principle of Least Privilege?
2. Why should identities receive only necessary permissions?
3. How does least privilege reduce the impact of credential compromise?
4. How does least privilege support the CIA triad?
5. Why is resource scope important?
6. How does RBAC support least privilege?
7. How can ABAC complement RBAC?
8. What is Just-in-Time access?
9. What is Just-Enough Administration?
10. How does AWS IAM support least privilege?
11. What is the purpose of an AWS permissions boundary?
12. How does Azure PIM reduce permanent privileged access?
13. What is the role of Google Cloud IAM Recommender?
14. Why should workloads use dedicated identities?
15. How can Kubernetes RBAC restrict pod access?
16. What is permission creep?
17. What is permission right-sizing?
18. Why should access reviews consider infrequent operations?
19. What is the risk of broad wildcard permissions?
20. How can an organization continuously enforce least privilege?

# 🗁 Summary

The Principle of Least Privilege ensures that every identity receives only the permissions necessary for its intended responsibilities.

It applies to human users, service accounts, applications, infrastructure, containers, databases, and automated pipelines.

RBAC, ABAC, scoped permissions, temporary access, privileged identity management, and continuous access reviews help enforce the principle.

Least privilege should be treated as an ongoing operational practice rather than a one-time configuration task.
