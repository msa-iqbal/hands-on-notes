# Azure Identity Troubleshooting

Azure identity services provide authentication, authorization, identity management, and access control across cloud resources and applications.

Microsoft Entra ID is the central identity platform used by Azure and many Microsoft cloud services. Azure Role-Based Access Control (Azure RBAC) controls access to Azure resources, while Microsoft Entra ID manages identities, authentication, and directory-level permissions.

Identity-related failures can prevent users, applications, and services from accessing resources even when the underlying infrastructure is healthy.

Common identity problems include:

* Sign-in failures.
* Invalid or expired access tokens.
* Missing role assignments.
* Incorrect role assignment scopes.
* Managed identity failures.
* Service principal authentication problems.
* Conditional Access policy restrictions.
* Multi-factor authentication failures.
* Application registration misconfiguration.
* Cross-tenant access problems.
* Directory role permission issues.

This guide explains how to diagnose and resolve common Azure identity problems.

# 🗁 Azure Identity Architecture

A typical Azure resource access request involves authentication, token issuance, authorization, and resource access.

```mermaid
flowchart TD
    A["User or Application"] --> B["Microsoft Entra ID"]
    B --> C["Authentication"]
    C --> D{"Identity Verified?"}
    D -->|No| E["Authentication Failure"]
    D -->|Yes| F["Access Token Issued"]
    F --> G["Azure Resource"]
    G --> H["Azure RBAC Evaluation"]
    H --> I{"Permission Granted?"}
    I -->|No| J["Authorization Failure"]
    I -->|Yes| K["Resource Access Granted"]
```

Authentication and authorization are separate processes.

* Authentication determines who or what is making the request.
* Authorization determines which operations that identity can perform.

A successful sign-in does not automatically grant access to Azure resources.

# 🗁 Identify the Identity Type

Start by identifying which identity is experiencing the problem.

| Identity type | Description |
|---|---|
| User | Human identity in Microsoft Entra ID |
| Group | Collection of user or service identities |
| Service principal | Application identity in a tenant |
| Managed identity | Azure-managed identity for a supported resource |
| Workload identity | Identity used by an application or workload |
| Guest user | External identity invited into a tenant |

Different identity types use different authentication mechanisms and troubleshooting procedures.

# 🗁 Initial Troubleshooting Checklist

Collect the following information before changing identity configuration:

* Tenant ID.
* Subscription ID.
* User or application object ID.
* Application/client ID, if applicable.
* Resource ID.
* Requested operation.
* Authentication method.
* Error code and description.
* Sign-in timestamp.
* Conditional Access result.
* Role assignment scope.
* Recent identity or permission changes.

Determine whether the failure occurs during:

1. Identity discovery.
2. Authentication.
3. Token issuance.
4. Token validation.
5. Authorization.
6. Resource access.

This distinction helps identify the responsible component.

# 🗁 Microsoft Entra ID Sign-In Troubleshooting

Sign-in failures can result from incorrect credentials, account restrictions, authentication policy, Conditional Access, or identity configuration.

Common symptoms include:

* Incorrect username or password.
* Account disabled.
* Account locked or blocked.
* MFA failure.
* Conditional Access denial.
* Device compliance failure.
* Invalid authentication method.
* Tenant selection problems.

# 🗁 Check the Active Azure Account

Use Azure CLI to authenticate:

```bash
az login
```

Inspect the active account:

```bash
az account show \
  --output json
```

Display the active tenant and subscription:

```bash
az account show \
  --query "{tenantId:tenantId,subscriptionId:id,user:user.name}" \
  --output table
```

List available subscriptions:

```bash
az account list \
  --output table
```

Select the intended subscription:

```bash
az account set \
  --subscription "SUBSCRIPTION_ID"
```

A user may successfully authenticate to Microsoft Entra ID but still work in the wrong tenant or subscription.

# 🗁 Microsoft Entra Sign-In Logs

Sign-in logs provide information about authentication attempts and their outcomes.

Open the Azure portal:

1. Navigate to Microsoft Entra ID.
2. Open Monitoring and health.
3. Select Sign-in logs.
4. Locate the affected user or application.
5. Filter by date and status.
6. Open the failed sign-in event.
7. Review the failure reason and diagnostic details.

Investigate:

* Sign-in status.
* Error code.
* Authentication requirement.
* Authentication details.
* Conditional Access result.
* Device information.
* Client application.
* Resource accessed.
* Correlation ID.

The correlation ID is useful when investigating related authentication events.

# 🗁 Common Authentication Errors

| Error or code | Possible cause | Investigation |
|---|---|---|
| `AADSTS50034` | User account not found in the selected tenant | Verify tenant and username |
| `AADSTS50053` | Account blocked or locked under applicable security conditions | Inspect sign-in details and account status |
| `AADSTS50076` | Additional MFA requirement | Complete required MFA |
| `AADSTS50079` | User must register or satisfy an MFA requirement | Review authentication registration |
| `AADSTS700016` | Application identifier not found in the directory | Verify application ID and tenant |
| `AADSTS7000215` | Invalid client secret | Verify and rotate the application secret |
| `AADSTS7000222` | Client secret expired | Create and configure a replacement credential |
| `AADSTS50105` | User is not assigned to the application when assignment is required | Review application assignment |
| `AADSTS53003` | Access blocked by Conditional Access | Inspect the applied policy |

Error codes can have context-dependent details. Always inspect the complete sign-in error description rather than relying only on the code.

# 🗁 Conditional Access Troubleshooting

Conditional Access policies evaluate signals such as:

* User identity.
* Group membership.
* Target application.
* Device compliance.
* Sign-in risk.
* Location.
* Client application.
* Authentication strength.

A policy may require MFA, block access, or require a compliant device.

Troubleshooting process:

1. Open Microsoft Entra ID.
2. Navigate to Protection and Conditional Access.
3. Review the applicable policies.
4. Inspect the sign-in event.
5. Identify which policies were applied.
6. Check the policy result and grant controls.
7. Verify whether the user or device satisfies the requirements.

Do not disable all Conditional Access policies to solve an individual sign-in failure. Identify the specific policy and correct the underlying condition or policy configuration.

# 🗁 Multi-Factor Authentication Troubleshooting

MFA failures can result from:

* Incorrect authenticator registration.
* Lost or replaced devices.
* Incorrect authentication method.
* Temporary authentication service issues.
* Authentication strength requirements.
* Outdated application sessions.
* Number-matching or notification problems.

Investigate the user's authentication methods in Microsoft Entra ID.

The appropriate recovery process may include:

* Re-registering authentication methods.
* Using an approved alternative verification method.
* Reviewing authentication method policies.
* Revoking compromised or obsolete sessions.
* Requiring a fresh authentication challenge.

Follow organizational identity recovery procedures when an account owner loses access to their registered authentication methods.

# 🗁 Token Troubleshooting

Access tokens allow applications to access protected resources.

A token may be rejected because of:

* Expiration.
* Incorrect audience.
* Invalid issuer.
* Incorrect tenant.
* Missing claims.
* Invalid signature.
* Incorrect scopes or roles.
* Token revocation or session policy changes.

A JWT access token generally contains three sections:

```text
header.payload.signature
```

The payload may contain claims such as:

| Claim | Purpose |
|---|---|
| `iss` | Token issuer |
| `aud` | Intended audience |
| `exp` | Expiration timestamp |
| `nbf` | Not-before timestamp |
| `iat` | Issued-at timestamp |
| `tid` | Tenant identifier |
| `oid` | Object identifier |
| `sub` | Subject identifier |
| `scp` | Delegated permissions |
| `roles` | Application or resource roles |

The claims present depend on the token type and authorization flow.

# 🗁 Inspect JWT Tokens

For local development, decode a token to inspect its claims.

A simple Python example:

```python
import base64
import json

def decode_jwt_payload(token):
    payload = token.split(".")[1]

    payload += "=" * (-len(payload) % 4)

    decoded = base64.urlsafe_b64decode(payload)

    return json.loads(decoded)

token = "ACCESS_TOKEN"

claims = decode_jwt_payload(token)

print(json.dumps(claims, indent=2))
```

This example only decodes the payload. It does not verify the token signature, issuer, audience, or validity.

Never use an unverified decoded token as proof of authentication.

For actual token validation, use the identity platform's supported libraries and validate the signature, issuer, audience, expiration, and required claims.

# 🗁 Access Token Audience Problems

The `aud` claim identifies the resource for which the token was issued.

A token intended for Microsoft Graph cannot automatically be used to authenticate to Azure Storage.

For example:

* Microsoft Graph requires a Graph access token.
* Azure Storage requires a token intended for the Azure Storage resource.
* A custom API requires a token intended for that API.

When an API rejects a token, verify that the client requested the correct resource or scope.

# 🗁 Azure RBAC Troubleshooting

Azure RBAC controls access to Azure resources.

An RBAC role assignment consists of:

* Security principal.
* Role definition.
* Scope.

A missing or incorrectly scoped role assignment is a common reason for Azure authorization failures.

# 🗁 Inspect Role Assignments

List role assignments for a subscription:

```bash
az role assignment list \
  --subscription "SUBSCRIPTION_ID" \
  --all \
  --output table
```

List assignments for a resource group:

```bash
az role assignment list \
  --resource-group rg-production \
  --all \
  --output table
```

List assignments for a specific resource:

```bash
az role assignment list \
  --scope "/subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-production/providers/Microsoft.Storage/storageAccounts/mystorageaccount" \
  --all \
  --output table
```

Check:

* Principal ID.
* Principal type.
* Role definition.
* Assignment scope.
* Assignment inheritance.
* Role conditions, if applicable.

# 🗁 RBAC Scope Troubleshooting

Azure RBAC supports several scopes:

| Scope | Description |
|---|---|
| Management group | Applies to subscriptions and resources within the hierarchy |
| Subscription | Applies to the subscription and its descendants |
| Resource group | Applies to resources within the resource group |
| Resource | Applies to the specific resource and supported descendants |

A role assignment at a parent scope can be inherited by child resources.

A role assignment at a resource scope does not automatically grant access to unrelated resources.

For example, a user with `Contributor` at one resource group does not automatically receive the same access in another resource group.

Inspect the complete scope hierarchy when an assignment appears to exist but access is denied.

# 🗁 Assign an Azure RBAC Role

Example: Assign the Reader role to a user at resource group scope.

```bash
az role assignment create \
  --assignee user@example.com \
  --role Reader \
  --scope "/subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-production"
```

For an application or managed identity, use its principal object ID.

```bash
az role assignment create \
  --assignee-object-id "PRINCIPAL_OBJECT_ID" \
  --assignee-principal-type ServicePrincipal \
  --role Reader \
  --scope "/subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-production"
```

The identity performing the role assignment must have permission to create role assignments at the target scope, such as an appropriate role with `Microsoft.Authorization/roleAssignments/write`.

# 🗁 Built-In Role Troubleshooting

Azure provides built-in roles for common resource management operations.

| Role | Purpose |
|---|---|
| Owner | Full resource management access, including role assignment management |
| Contributor | Manage resources without granting role assignment management |
| Reader | View resources without modifying them |
| User Access Administrator | Manage access to Azure resources |
| Role Based Access Control Administrator | Manage role assignments within its permitted scope and conditions |

Do not assume that Contributor can grant permissions to other identities. Contributor does not include general role assignment management permission.

Also distinguish Azure RBAC roles from Microsoft Entra directory roles. They operate in different authorization systems.

# 🗁 Role Assignment Propagation

New role assignments may take time to become effective across Azure services.

If access fails immediately after an assignment:

1. Verify that the assignment was created successfully.
2. Confirm the principal object ID.
3. Confirm the target scope.
4. Wait for propagation.
5. Refresh the access token or reauthenticate where appropriate.
6. Retry the original operation.

For applications, acquire a new access token after relevant permission changes.

Do not repeatedly create duplicate role assignments while waiting for propagation.

# 🗁 Data-Plane and Control-Plane Authorization

Azure resources often expose separate management and data operations.

| Authorization type | Example |
|---|---|
| Control plane | Create a storage account |
| Control plane | Change a virtual network configuration |
| Data plane | Read Blob contents |
| Data plane | Write messages to a queue |
| Data plane | Read secrets from a supported vault data endpoint |

A user may have permission to manage a resource but lack permission to access its stored data.

For example, the Azure `Contributor` role can manage many storage account resource properties but does not automatically grant access to Blob data.

Identify the authorization plane before changing role assignments.

# 🗁 Managed Identity Troubleshooting

Managed identities allow Azure resources to authenticate to supported services without storing application credentials.

Two managed identity types exist:

* System-assigned managed identity.
* User-assigned managed identity.

Common problems include:

* Identity not enabled.
* Wrong identity selected.
* Incorrect principal ID.
* Missing RBAC role.
* Incorrect token audience.
* Token acquisition failure.
* Incorrect application configuration.

# 🗁 System-Assigned Managed Identity

Inspect a virtual machine's identity:

```bash
az vm show \
  --resource-group rg-compute \
  --name vm-app-01 \
  --query identity \
  --output json
```

Enable a system-assigned managed identity:

```bash
az vm identity assign \
  --resource-group rg-compute \
  --name vm-app-01
```

Inspect the principal ID:

```bash
az vm show \
  --resource-group rg-compute \
  --name vm-app-01 \
  --query "identity.principalId" \
  --output tsv
```

Verify that the expected identity is enabled and that the application is running in the correct Azure resource.

# 🗁 User-Assigned Managed Identity

Inspect user-assigned identities:

```bash
az identity list \
  --resource-group rg-identity \
  --output table
```

Inspect an identity:

```bash
az identity show \
  --resource-group rg-identity \
  --name identity-app \
  --output json
```

Assign a user-assigned identity to a virtual machine:

```bash
az vm identity assign \
  --resource-group rg-compute \
  --name vm-app-01 \
  --identities "/subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-identity/providers/Microsoft.ManagedIdentity/userAssignedIdentities/identity-app"
```

When multiple user-assigned identities are available, applications may need to select the intended identity explicitly.

# 🗁 Managed Identity Token Testing

For a virtual machine with a system-assigned managed identity, the Azure Instance Metadata Service can provide access tokens.

Example using the IMDS endpoint:

```bash
curl -H Metadata:true \
  "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fmanagement.azure.com%2F"
```

This example requests a token for Azure Resource Manager.

For Azure Storage, request a token for the Storage resource instead:

```bash
curl -H Metadata:true \
  "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fstorage.azure.com%2F"
```

For a user-assigned managed identity, include its client ID:

```bash
curl -H Metadata:true \
  "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fstorage.azure.com%2F&client_id=USER_ASSIGNED_CLIENT_ID"
```

The IMDS endpoint is available from supported Azure compute environments. It is not a general-purpose token endpoint for arbitrary local machines.

Protect returned access tokens. Do not include token values in logs or screenshots.

# 🗁 Service Principal Troubleshooting

A service principal represents an application identity in a Microsoft Entra tenant.

Applications commonly authenticate using:

* Client secrets.
* Certificates.
* Federated identity credentials.

Common service principal failures include:

* Incorrect tenant ID.
* Incorrect client ID.
* Invalid client secret.
* Expired client secret.
* Invalid certificate.
* Missing application consent.
* Missing resource role assignment.
* Incorrect federated identity configuration.

Inspect application registrations and enterprise applications in Microsoft Entra ID.

# 🗁 Application Registration Configuration

Verify:

* Application (client) ID.
* Directory (tenant) ID.
* Supported account types.
* Redirect URIs.
* API permissions.
* Client credentials.
* Application roles.
* Federated identity credentials, where applicable.

The application registration and its service principal are related but distinct directory objects.

The application object defines the application's registration, while the service principal represents its local identity in a tenant.

# 🗁 Service Principal Authentication Testing

Example using Azure CLI:

```bash
az login \
  --service-principal \
  --username "APPLICATION_CLIENT_ID" \
  --password "CLIENT_SECRET" \
  --tenant "TENANT_ID"
```

For certificate authentication:

```bash
az login \
  --service-principal \
  --username "APPLICATION_CLIENT_ID" \
  --certificate "/path/to/certificate.pem" \
  --tenant "TENANT_ID"
```

After authentication:

```bash
az account show \
  --output table
```

Verify that the intended tenant and subscription are active.

For production workloads, prefer managed identity or federated identity credentials when the hosting environment supports them.

# 🗁 Application Permission and Consent Troubleshooting

Microsoft Graph and other protected APIs can require application permissions or delegated permissions.

Important differences:

| Permission type | Description |
|---|---|
| Delegated permission | Application acts on behalf of a signed-in user |
| Application permission | Application acts using its own identity |

Some permissions require administrator consent.

Check:

* API permission configuration.
* Granted consent.
* Required delegated scopes.
* Application roles.
* Token claims.
* Resource-specific authorization.

A permission appearing in an application registration does not necessarily mean consent has been granted or that the token contains the required authorization claims.

# 🗁 Microsoft Entra Directory Role Troubleshooting

Microsoft Entra directory roles control administrative operations within the directory.

Examples include:

* Global Administrator.
* User Administrator.
* Application Administrator.
* Cloud Application Administrator.
* Security Administrator.
* Privileged Role Administrator.

A directory role does not automatically grant broad Azure resource permissions.

For example, a User Administrator can manage many user-related directory operations but does not automatically receive Contributor access to every Azure subscription.

When directory operations fail, inspect:

* Assigned directory roles.
* Role activation status.
* Administrative unit scope.
* Privileged Identity Management activation.
* Role eligibility.
* Role assignment conditions and restrictions.

# 🗁 Privileged Identity Management Troubleshooting

Microsoft Entra Privileged Identity Management (PIM) supports controlled access to privileged roles.

A role assignment may be:

* Permanent active.
* Time-bound active.
* Eligible for activation.

If a user has an eligible role but cannot perform an administrative operation, verify whether activation is required.

Troubleshooting steps:

1. Open Microsoft Entra Privileged Identity Management.
2. Navigate to the relevant role.
3. Inspect the user's assignment.
4. Verify eligibility and activation requirements.
5. Complete approval or MFA requirements where applicable.
6. Confirm that the role is active.
7. Retry the operation.

Do not assume that an eligible assignment is equivalent to an active assignment.

# 🗁 Cross-Tenant Access Troubleshooting

Cross-tenant access problems commonly affect guest users, external applications, and multi-tenant architectures.

Investigate:

* Correct tenant selection.
* Guest user existence.
* Invitation acceptance.
* Cross-tenant access settings.
* External collaboration restrictions.
* Conditional Access.
* Resource tenant authorization.
* Application account-type configuration.

A guest user may successfully authenticate in their home tenant but still lack access to resources in the resource tenant.

The resource tenant must grant the appropriate permissions.

# 🗁 Identity and Access Diagnostics

Use Microsoft Entra sign-in logs, audit logs, and Azure Activity Log to investigate identity-related changes.

These sources answer different questions:

| Log source | Primary purpose |
|---|---|
| Sign-in logs | Authentication activity |
| Audit logs | Directory configuration and identity changes |
| Azure Activity Log | Azure resource management operations |
| Workload identity logs | Supported workload authentication activity |

Correlate events using:

* Timestamp.
* User or service principal ID.
* Correlation ID.
* Application ID.
* Resource ID.
* Operation name.

# 🗁 Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Identity Access Failure"] --> B{"Can Identity Authenticate?"}
    B -->|No| C["Inspect Credentials, MFA, and Conditional Access"]
    B -->|Yes| D{"Is Token Valid for Target Resource?"}
    D -->|No| E["Inspect Token Audience, Issuer, Expiration, and Claims"]
    D -->|Yes| F{"Is Authorization Granted?"}
    F -->|No| G["Inspect RBAC, Directory Roles, and Scope"]
    F -->|Yes| H{"Can Resource Operation Succeed?"}
    H -->|No| I["Inspect Resource Policy and Data-Plane Permissions"]
    H -->|Yes| J["Access Restored"]
```

# 🗁 Practical Troubleshooting Lab

**Scenario:** A virtual machine application uses a system-assigned managed identity to read files from an Azure Blob Storage container.

The application receives an authorization error even though the VM is running.

The objective is to identify and correct the identity authorization problem.

**Step 1: Inspect the VM identity**

```bash
az vm show \
  --resource-group rg-compute \
  --name vm-app-01 \
  --query identity \
  --output json
```

Confirm that the system-assigned identity is enabled.

**Step 2: Retrieve the principal ID**

```bash
PRINCIPAL_ID=$(az vm show \
  --resource-group rg-compute \
  --name vm-app-01 \
  --query identity.principalId \
  --output tsv)
```

**Step 3: Inspect existing role assignments**

```bash
az role assignment list \
  --assignee "$PRINCIPAL_ID" \
  --all \
  --output table
```

**Step 4: Assign the required Blob data role**

```bash
az role assignment create \
  --assignee-object-id "$PRINCIPAL_ID" \
  --assignee-principal-type ServicePrincipal \
  --role "Storage Blob Data Reader" \
  --scope "/subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-storage/providers/Microsoft.Storage/storageAccounts/mystorageaccount"
```

**Step 5: Acquire a Storage access token**

From the VM, request a token through the managed identity endpoint:

```bash
curl -H Metadata:true \
  "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fstorage.azure.com%2F"
```

**Step 6: Test access using the intended identity**

Use an application or Azure CLI session authenticated as the VM's managed identity.

For Azure CLI on a supported Azure VM:

```bash
az login --identity
```

Then test Blob access:

```bash
az storage blob list \
  --account-name mystorageaccount \
  --container-name documents \
  --auth-mode login \
  --output table
```

**Step 7: Verify the result**

If the identity has the required role, the network path is permitted, and the assignment has propagated, the application should be able to read the container's Blob data.

Document the identity, role, scope, and corrective action.

# 🗁 Best Practices

* Prefer managed identities for Azure-hosted workloads.
* Use federated identity credentials for supported external workload scenarios.
* Avoid long-lived client secrets.
* Store unavoidable credentials in a secure secret-management service.
* Apply least-privilege Azure RBAC assignments.
* Separate directory roles from Azure resource roles.
* Use appropriate data-plane roles for stored data.
* Review Conditional Access policies regularly.
* Require MFA for appropriate privileged operations.
* Use Privileged Identity Management for eligible privileged roles.
* Monitor sign-in and audit logs.
* Review application permissions and administrator consent.
* Rotate and remove obsolete credentials.
* Verify tenant, audience, and scope when debugging tokens.
* Document service principals and managed identity dependencies.
* Avoid granting subscription-wide permissions when resource-level permissions are sufficient.

# 🗁 Knowledge Check

1. What is the difference between authentication and authorization?
2. Why does successful Microsoft Entra sign-in not guarantee Azure resource access?
3. What are the three main components of an Azure RBAC role assignment?
4. What is the difference between an Azure directory role and an Azure RBAC role?
5. Why can a Contributor role holder be unable to read Blob data?
6. What is the difference between system-assigned and user-assigned managed identities?
7. What does the `aud` claim represent in an access token?
8. Why must an access token be intended for the correct resource?
9. What is the difference between delegated and application permissions?
10. Why does an eligible PIM role not necessarily provide immediate administrative access?

# 🗁 Summary

Azure identity troubleshooting requires separating authentication failures from authorization failures and understanding how Microsoft Entra ID, managed identities, service principals, Azure RBAC, and directory roles interact.

The most reliable troubleshooting process is to identify the requesting identity, inspect authentication logs, validate the token, review role assignments and scope, and test the actual resource operation.

Managed identities, least-privilege access, Conditional Access, Privileged Identity Management, and centralized auditing provide a strong foundation for secure Azure identity management.

# 🗁 Official Documentation

* [Microsoft Entra ID documentation](https://learn.microsoft.com/entra/identity/)
* [Microsoft Entra sign-in logs](https://learn.microsoft.com/entra/identity/monitoring-health/concept-sign-ins)
* [Conditional Access documentation](https://learn.microsoft.com/entra/identity/conditional-access/)
* [Azure RBAC documentation](https://learn.microsoft.com/azure/role-based-access-control/)
* [Managed identities for Azure resources](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/)
* [Service principal documentation](https://learn.microsoft.com/entra/identity-platform/app-objects-and-service-principals)
* [Access tokens](https://learn.microsoft.com/entra/identity-platform/access-tokens)
* [Privileged Identity Management](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/)
* [Microsoft Entra audit logs](https://learn.microsoft.com/entra/identity/monitoring-health/concept-audit-logs)
* [Cross-tenant access settings](https://learn.microsoft.com/entra/external-id/cross-tenant-access-overview)
