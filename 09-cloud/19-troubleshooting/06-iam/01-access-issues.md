# IAM Access Issues

Identity and Access Management (IAM) controls who can authenticate to cloud environments, which resources identities can access, and what operations they can perform.

IAM-related failures are among the most common causes of cloud application and infrastructure problems. A user may be unable to sign in, a service may fail to access a resource, or an application may receive authorization errors despite having valid credentials.

This document explains how to troubleshoot identity, authentication, authorization, role assignment, policy evaluation, federation, and service identity problems across cloud platforms.

# 🗁 Understanding IAM Access Failures

### 🖆 Authentication vs Authorization

Authentication verifies an identity. Authorization determines what that authenticated identity is allowed to do.

| Concept | Purpose | Example failure |
|---|---|---|
| Authentication | Verifies identity | Invalid credentials |
| Authorization | Controls permitted actions | Access denied |
| Identity federation | Establishes trust between identity systems | Invalid federation configuration |
| Role assignment | Grants permissions through a role | Missing role assignment |
| Policy evaluation | Determines effective access | Explicit deny |
| Credential management | Provides valid authentication credentials | Expired access token |

### 🖆 Common IAM Failure Categories

| Category | Symptoms | Possible causes |
|---|---|---|
| Login failures | User cannot sign in | Invalid credentials or account restrictions |
| MFA failures | Additional verification rejected | Incorrect MFA configuration |
| Access denied | Identity cannot access resource | Missing permission |
| Role assignment failures | Expected role is unavailable | Incorrect scope or assignment |
| Service identity failures | Application cannot access cloud services | Incorrect service account or managed identity |
| Federation failures | External identity cannot access cloud resources | Trust or claim mismatch |
| Token failures | API requests return 401 or 403 | Expired or incorrect token |
| Policy conflicts | Access remains denied after granting a role | Explicit deny or restrictive policy |
| Cross-account failures | One account cannot access another | Missing trust or resource policy |
| Conditional access failures | Access blocked under certain conditions | Device, network, location, or risk policy |

### 🖆 IAM Troubleshooting Workflow

```mermaid
flowchart TD
    A["Access Failure"] --> B["Identify the Principal"]
    B --> C["Check Authentication"]
    C --> D{"Authentication Successful?"}
    D -->|No| E["Investigate Credentials and Identity Provider"]
    D -->|Yes| F["Identify Target Resource and Action"]
    F --> G["Inspect Role Assignments and Policies"]
    G --> H["Check Scope and Explicit Deny"]
    H --> I["Inspect Conditions and Trust Relationships"]
    I --> J["Review Audit Logs"]
    J --> K["Apply Minimum Required Permission"]
    K --> L["Retest Access"]
    L --> M{"Resolved?"}
    M -->|Yes| N["Document Root Cause"]
    M -->|No| G
```

# 🗁 Identity and Principal Problems

### 🖆 Identify the Principal

A principal is an identity that requests access to a cloud resource.

Common principals include:

* Human users.
* Groups.
* Application identities.
* Service principals.
* Managed identities.
* Service accounts.
* Federated identities.
* Workload identities.

Before investigating permissions, identify the exact principal associated with the failed request.

A common troubleshooting mistake is checking permissions for the wrong user or service identity.

### 🖆 Verify Identity Details

Confirm:

1. Principal name or identifier.
2. Identity provider.
3. Account or tenant.
4. Organization or project.
5. Authentication method.
6. Assigned roles.
7. Relevant resource scope.
8. Identity status.

### 🖆 Common Identity Problems

| Problem | Possible cause | Resolution |
|---|---|---|
| User not found | Incorrect identity or tenant | Verify account identifier |
| Disabled account | Administrative restriction | Review account status |
| Locked account | Authentication protection | Investigate lockout reason |
| Deleted service identity | Application still references old identity | Update identity configuration |
| Wrong tenant | Authentication against another directory | Select the correct tenant |
| Wrong service account | Workload uses an unintended identity | Correct runtime identity configuration |

# 🗁 Authentication Problems

### 🖆 Invalid Credentials

Authentication can fail because of:

* Incorrect passwords.
* Expired credentials.
* Rotated client secrets.
* Invalid certificates.
* Incorrect API keys.
* Disabled accounts.
* Incorrect authentication endpoints.

For service applications, inspect the configured credential source and verify that the application uses the current credential version.

### 🖆 Token Expiration

Access tokens generally have limited lifetimes.

Expired tokens may cause API requests to return:

```text
HTTP 401 Unauthorized
```

Check:

* Token expiration time.
* Token issuer.
* Audience.
* Requested scopes.
* Tenant or identity domain.
* Clock synchronization.
* Token acquisition process.

A token with a valid signature can still be rejected if its audience or issuer does not match the target service.

### 🖆 OAuth Token Troubleshooting

A typical OAuth 2.0 client credentials flow involves:

```mermaid
sequenceDiagram
    participant A as Application
    participant I as Identity Provider
    participant R as Resource API
    A->>I: Request Access Token
    I->>I: Validate Client Credentials
    I-->>A: Return Access Token
    A->>R: API Request with Bearer Token
    R->>R: Validate Token and Permissions
    R-->>A: Response
```

When troubleshooting, distinguish between token acquisition failures and resource authorization failures.

### 🖆 Inspect HTTP Authentication Errors

| HTTP status | Meaning | Investigation |
|---|---|---|
| 400 | Invalid request | Check token request parameters |
| 401 | Authentication required or invalid | Check token and credentials |
| 403 | Request understood but access forbidden | Check permissions and policies |
| 404 | Resource not found or intentionally concealed | Check resource identifier and access context |
| 429 | Request rate exceeded | Inspect throttling and retry behavior |

# 🗁 Authorization and Permission Problems

### 🖆 Understanding Authorization Failures

An identity can authenticate successfully but still lack permission to perform an operation.

For example, an application may successfully authenticate to a storage service but fail when attempting to delete an object.

Authorization troubleshooting requires identifying three elements:

* Principal: Who is making the request?
* Action: What operation is being attempted?
* Resource: Which resource is targeted?

### 🖆 Common Authorization Errors

```text
AccessDenied
AccessDeniedException
AuthorizationFailed
PermissionDenied
Forbidden
InsufficientPermissions
```

These messages do not always identify the exact policy responsible for the denial. Inspect the provider's authorization and audit records.

### 🖆 Diagnose Permission Failures

1. Identify the principal.
2. Determine the exact API operation.
3. Identify the target resource.
4. Inspect identity-based policies.
5. Inspect resource-based policies.
6. Check role assignments.
7. Evaluate inherited permissions.
8. Check explicit deny rules.
9. Inspect conditional restrictions.
10. Test the operation again.

### 🖆 Least-Privilege Troubleshooting

Do not resolve access failures by assigning administrator permissions as a shortcut.

Instead:

* Identify the minimum required action.
* Restrict access to the intended resource.
* Use a suitable built-in role when possible.
* Create a custom role when necessary.
* Apply the assignment at the narrowest appropriate scope.
* Review the effective permissions after the change.

# 🗁 Role Assignment Problems

### 🖆 Common Role Assignment Failures

Role assignment problems can occur when:

* The wrong principal is selected.
* The role does not include the required action.
* The assignment is created at the wrong scope.
* The administrator lacks assignment permissions.
* The role is unavailable in the selected environment.
* The assignment has not propagated.
* A deny policy overrides the grant.

### 🖆 Scope and Inheritance

Cloud permissions are often applied at different levels.

A simplified hierarchy:

```mermaid
flowchart TD
    A["Organization or Tenant"] --> B["Management Group or Folder"]
    B --> C["Subscription or Project"]
    C --> D["Resource Group"]
    D --> E["Individual Resource"]
```

An assignment at a higher level may be inherited by lower-level resources, depending on the provider's IAM model.

A resource-level assignment generally has a narrower scope than an organization-level assignment.

### 🖆 Troubleshoot Scope

Check whether the role is assigned to:

* The correct organization.
* The correct account or subscription.
* The correct project.
* The correct resource group.
* The correct resource.

A role assigned in one project or subscription does not automatically provide access to unrelated environments.

# 🗁 Policy Evaluation Problems

### 🖆 Understanding Policy Evaluation

Cloud access decisions may involve multiple policy layers.

These can include:

* Identity-based policies.
* Resource-based policies.
* Organization policies.
* Permission boundaries.
* Service control policies.
* Session policies.
* Conditional access policies.
* Network-based restrictions.

A permission grant at one layer does not necessarily override restrictions at another.

### 🖆 Explicit Deny

An explicit deny can override an otherwise valid permission grant.

Example policy:

```json
{
  "Effect": "Deny",
  "Action": "storage:DeleteObject",
  "Resource": "*"
}
```

Even if another policy grants the same operation, the explicit deny can prevent it.

The action and service name in a policy must match the provider's actual authorization model; the example above is illustrative rather than a portable policy definition.

### 🖆 Policy Troubleshooting Checklist

* Inspect the complete effective policy set.
* Search for explicit deny statements.
* Check condition expressions.
* Verify resource matching.
* Review inherited restrictions.
* Check session-level permissions.
* Verify organization-level guardrails.
* Inspect recent policy modifications.

### 🖆 Policy Simulation

AWS provides an IAM policy simulator that helps evaluate whether a principal is allowed to perform a particular action.

Example CLI command:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/MyRole \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::example-bucket/example.txt
```

The result helps identify the authorization decision and relevant policy evaluation details.

# 🗁 Service Identity Problems

### 🖆 Understanding Workload Identities

Cloud applications frequently use non-human identities to access other services.

Examples:

* AWS IAM roles for Lambda.
* Azure managed identities.
* Google Cloud service accounts.
* Kubernetes workload identities.

These identities eliminate or reduce the need to manage long-lived credentials directly inside application code.

### 🖆 Common Service Identity Failures

| Symptom | Possible cause |
|---|---|
| Application receives access denied | Identity lacks required permission |
| Token cannot be acquired | Identity configuration is incorrect |
| Application uses unexpected identity | Runtime identity assignment is incorrect |
| Resource access fails | Resource policy does not trust the identity |
| Secret retrieval fails | Missing secret access permission |
| Workload identity fails | Federation trust configuration is incorrect |

### 🖆 AWS Lambda Execution Role

Inspect the configured role:

```bash
aws lambda get-function-configuration \
  --function-name my-function \
  --query 'Role'
```

Inspect role details:

```bash
aws iam get-role \
  --role-name my-lambda-role
```

Inspect attached policies:

```bash
aws iam list-attached-role-policies \
  --role-name my-lambda-role
```

Verify that the role has:

* A valid trust policy.
* Required service permissions.
* Access to the intended resources.
* Necessary logging permissions.

### 🖆 Azure Managed Identity

Inspect an application's managed identity:

```bash
az functionapp identity show \
  --name my-function-app \
  --resource-group my-resource-group
```

List role assignments:

```bash
az role assignment list \
  --assignee PRINCIPAL_ID \
  --all \
  --output table
```

Verify that the principal ID corresponds to the application's actual managed identity.

### 🖆 Google Cloud Service Account

Inspect service accounts:

```bash
gcloud iam service-accounts list
```

Inspect project IAM bindings:

```bash
gcloud projects get-iam-policy PROJECT_ID
```

Inspect a function's configured service account:

```bash
gcloud functions describe FUNCTION_NAME \
  --gen2 \
  --region=REGION \
  --format="value(serviceConfig.serviceAccountEmail)"
```

# 🗁 Identity Federation Problems

### 🖆 Understanding Federation Failures

Identity federation allows users or workloads from one identity system to access resources in another environment without necessarily creating separate permanent credentials.

Examples include:

* Enterprise single sign-on.
* SAML federation.
* OpenID Connect federation.
* Workforce identity federation.
* Workload identity federation.

### 🖆 Common Federation Errors

| Error | Possible cause |
|---|---|
| Invalid issuer | Issuer does not match trusted identity provider |
| Invalid audience | Token audience is not accepted |
| Invalid signature | Signing key or certificate mismatch |
| Claim mismatch | Required token claim is missing or incorrect |
| Trust failure | External identity is not trusted |
| Subject mismatch | Subject condition does not match |
| Expired assertion | Authentication assertion has expired |

### 🖆 Federation Troubleshooting

Verify:

1. Identity provider configuration.
2. Issuer URL.
3. Audience.
4. Subject identifier.
5. Signing certificate or key.
6. Token expiration.
7. Required claims.
8. Trust policy conditions.
9. Role or service account mapping.

### 🖆 Federation Flow

```mermaid
sequenceDiagram
    participant W as External Workload
    participant I as Identity Provider
    participant C as Cloud Identity Service
    participant R as Cloud Resource
    W->>I: Request Identity Assertion
    I-->>W: Return Signed Assertion
    W->>C: Exchange Assertion
    C->>C: Validate Trust and Claims
    C-->>W: Return Temporary Credentials
    W->>R: Access Resource
    R-->>W: Authorization Result
```

# 🗁 Cross-Account and Cross-Project Access Problems

### 🖆 Understanding Cross-Environment Access

Cloud architectures often separate workloads and resources into multiple accounts, subscriptions, or projects.

Cross-environment access requires the correct identity permissions and trust configuration.

For example:

* An application in one AWS account reads an S3 bucket in another account.
* An Azure workload accesses a resource in another subscription or tenant.
* A Google Cloud workload accesses resources in another project.

### 🖆 Common Cross-Account Problems

* Missing trust relationship.
* Incorrect principal identifier.
* Missing resource-based policy.
* Incorrect account or project ID.
* Missing target-side permission.
* Incorrect role assumption configuration.
* Organization-level restrictions.

### 🖆 AWS Cross-Account Troubleshooting

A typical cross-account role access flow requires:

1. A role in the target account.
2. A trust policy allowing the source principal.
3. Permission for the source principal to assume the target role.
4. Permissions attached to the target role.
5. A valid role assumption request.

Example:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/CrossAccountRole \
  --role-session-name TroubleshootingSession
```

If role assumption fails, inspect the trust policy and the caller's `sts:AssumeRole` permission.

# 🗁 Conditional Access and MFA Problems

### 🖆 Conditional Access Failures

Conditional access evaluates additional conditions before allowing access.

Conditions may include:

* User identity.
* Device compliance.
* Authentication strength.
* Network location.
* Sign-in risk.
* Application.
* Session context.

A user with an otherwise valid account and password may still be denied.

### 🖆 MFA Troubleshooting

Common MFA problems:

* Incorrect authenticator code.
* Incorrect device time.
* Lost authentication device.
* Invalid recovery method.
* MFA enrollment incomplete.
* Authentication policy mismatch.

### 🖆 Troubleshooting Steps

1. Confirm the user identity.
2. Check MFA enrollment.
3. Verify device time synchronization.
4. Review sign-in logs.
5. Inspect conditional access results.
6. Identify the specific policy causing denial.
7. Apply the approved recovery process.
8. Retest authentication.

Do not disable MFA globally to resolve an individual authentication problem.

# 🗁 Audit Logs and Access Investigation

### 🖆 Why Audit Logs Matter

Audit logs help identify:

* Who attempted access.
* Which resource was targeted.
* What action was requested.
* Whether access succeeded.
* Which policy or condition affected the decision.
* When the request occurred.
* Which IP address or client initiated the request.

### 🖆 AWS CloudTrail

Search recent events:

```bash
aws cloudtrail lookup-events \
  --max-results 20
```

Filter for a particular event name:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes \
  AttributeKey=EventName,AttributeValue=AssumeRole
```

Useful event categories include:

* Console sign-in.
* Role assumption.
* Policy modification.
* Access key changes.
* Resource access.
* Identity creation and deletion.

### 🖆 Azure Activity Logs

Inspect recent activity:

```bash
az monitor activity-log list \
  --resource-group my-resource-group \
  --max-events 20 \
  --output table
```

For identity sign-in failures, use the appropriate Microsoft Entra sign-in logs.

### 🖆 Google Cloud Audit Logs

Read recent audit entries:

```bash
gcloud logging read \
  'logName:"cloudaudit.googleapis.com"' \
  --limit=20 \
  --format=json
```

Inspect:

* Principal identity.
* Service name.
* Method name.
* Resource name.
* Authorization information.
* Request status.

### 🖆 Access Investigation Workflow

```mermaid
flowchart TD
    A["Access Denied Event"] --> B["Find Audit Record"]
    B --> C["Identify Principal"]
    C --> D["Identify Requested Action"]
    D --> E["Identify Target Resource"]
    E --> F["Inspect Authorization Decision"]
    F --> G["Review Policies and Conditions"]
    G --> H["Determine Root Cause"]
    H --> I["Apply Corrective Change"]
    I --> J["Verify Access"]
    J --> K["Record Investigation"]
```

# 🗁 Common IAM Troubleshooting Scenarios

### 🖆 Scenario: User Cannot Access a Cloud Console

Symptoms:

* Sign-in attempt fails.
* Credentials appear valid.
* User cannot reach the management console.

Investigation:

1. Verify the username and tenant.
2. Check account status.
3. Inspect identity provider logs.
4. Review MFA configuration.
5. Check conditional access policies.
6. Verify account sign-in restrictions.

Possible resolution: Correct the identity configuration or resolve the specific authentication policy failure.

### 🖆 Scenario: Application Receives HTTP 403

Symptoms:

* API authentication succeeds.
* API returns `403 Forbidden`.
* The application cannot perform an operation.

Investigation:

1. Identify the principal in the token.
2. Inspect token scopes and claims.
3. Identify the requested API action.
4. Inspect identity permissions.
5. Check resource-based authorization.
6. Review explicit deny and conditional policies.

Possible resolution: Grant the required minimum permission at the appropriate scope.

### 🖆 Scenario: Cloud Function Cannot Read Storage

Symptoms:

* Function executes successfully.
* Storage request fails with an authorization error.

Investigation:

1. Identify the function execution identity.
2. Verify the storage resource.
3. Inspect assigned roles.
4. Check resource-level permissions.
5. Review encryption key permissions if applicable.
6. Check network restrictions.

Possible resolution: Assign the appropriate storage read permission to the correct execution identity.

### 🖆 Scenario: Federated Workload Cannot Obtain Credentials

Symptoms:

* Workload identity exchange fails.
* External identity provider successfully issues a token.
* Cloud credentials are not returned.

Investigation:

1. Verify the issuer.
2. Check the audience.
3. Inspect subject claims.
4. Review trust conditions.
5. Verify identity mapping.
6. Inspect federation audit logs.

Possible resolution: Correct the trust configuration and identity mapping.

# 🗁 IAM Troubleshooting Best Practices

### 🖆 Identity Management

* Use centralized identity management.
* Prefer managed identities and workload identities.
* Remove inactive identities.
* Review service account ownership.
* Rotate credentials according to organizational policy.
* Avoid shared human accounts.

### 🖆 Authorization Management

* Apply least privilege.
* Use groups and roles instead of individual permission duplication.
* Scope permissions narrowly.
* Review inherited access.
* Audit privileged role assignments.
* Avoid broad wildcard permissions unless justified.

### 🖆 Operational Practices

* Maintain an identity inventory.
* Monitor failed sign-in attempts.
* Enable audit logging.
* Document trust relationships.
* Review access after personnel or application changes.
* Test recovery procedures.
* Track permission changes.

### 🖆 Security Monitoring

Monitor:

* Repeated authentication failures.
* Unexpected privilege escalation.
* New privileged role assignments.
* Unusual service account activity.
* Changes to trust policies.
* Unexpected cross-account access.
* Access from unusual locations or clients.

# 🗁 Practical Labs

### 🖆 Lab: Diagnose an Access Denied Error

Objective: Identify why a principal cannot access a cloud resource.

Tasks:

1. Create a test identity.
2. Create a storage resource.
3. Attempt to access the resource without permission.
4. Inspect the error.
5. Review the principal's role assignments.
6. Grant the minimum required permission.
7. Retry the operation.
8. Inspect the audit record.

Expected result: The identity gains access only to the intended operation and resource.

### 🖆 Lab: Troubleshoot an AWS IAM Role

Objective: Diagnose an execution role configuration failure.

Tasks:

1. Create an IAM role.
2. Attach an execution policy.
3. Configure a Lambda function to use the role.
4. Invoke the function.
5. Inspect CloudWatch logs.
6. Identify missing permissions.
7. Correct the role policy.
8. Verify successful execution.

Expected result: The function accesses its required AWS resource using its assigned execution role.

### 🖆 Lab: Investigate a Token Failure

Objective: Understand OAuth token validation.

Tasks:

1. Obtain an access token from a test identity provider.
2. Inspect its claims.
3. Check issuer and audience.
4. Test access to a protected API.
5. Introduce an invalid audience in a test configuration.
6. Observe the authentication failure.
7. Correct the configuration.
8. Test again.

Expected result: The application obtains and uses a token accepted by the intended API.

### 🖆 Lab: Troubleshoot Cross-Account Access

Objective: Understand cloud trust relationships.

Tasks:

1. Create two test AWS accounts or use an isolated training environment.
2. Create a role in the target account.
3. Configure its trust policy.
4. Configure the source principal's role assumption permission.
5. Attempt to assume the target role.
6. Inspect CloudTrail if the operation fails.
7. Correct the trust or permission configuration.
8. Verify access to the intended target resource.

Expected result: The source identity accesses the target resource through a controlled cross-account role.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between authentication and authorization?
2. What is a principal in IAM?
3. Why can a successfully authenticated user receive HTTP 403?
4. What is an explicit deny?
5. How does permission inheritance affect cloud access?
6. What is the purpose of a service identity?
7. What is the difference between a managed identity and a service account?
8. What causes an OAuth token validation failure?
9. Why are issuer and audience claims important?
10. What is identity federation?
11. Why can cross-account role assumption fail?
12. How do audit logs help troubleshoot access problems?
13. What is least-privilege access?
14. Why should administrator permissions not be used as a general troubleshooting solution?
15. How do conditional access policies affect authentication?

### 🖆 Practical Challenge

An application running in a cloud function can successfully obtain an access token but receives `403 Forbidden` when attempting to read a storage resource.

Investigate the problem by:

1. Identifying the function's execution identity.
2. Inspecting the token's identity claims.
3. Identifying the requested storage operation.
4. Reviewing role assignments.
5. Checking resource-level policies.
6. Inspecting explicit deny rules.
7. Verifying encryption key permissions.
8. Reviewing audit logs.
9. Applying the minimum required permission.
10. Testing the operation again.

Expected outcome: The function accesses the intended storage resource using a correctly configured identity and least-privilege permissions.
