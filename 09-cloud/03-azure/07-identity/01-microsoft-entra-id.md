# Microsoft Entra ID

Microsoft Entra ID is Microsoft's cloud-based identity and access management service. It provides authentication, authorization, identity governance, and access control for users, applications, devices, and other resources.

It was previously known as Azure Active Directory (Azure AD).

Microsoft Entra ID helps organizations manage identities and control access to cloud applications, Microsoft services, and integrated enterprise systems.

Common use cases include:

* User authentication.
* Single sign-on (SSO).
* Multi-factor authentication (MFA).
* Application identity management.
* Role-based access control.
* Conditional Access.
* Device identity management.
* Identity lifecycle management.
* External user collaboration.
* Enterprise application integration.

# 🗁 What Is Microsoft Entra ID?

Microsoft Entra ID is an identity provider (IdP).

An identity provider verifies an identity and issues security tokens that applications and services can use to establish authenticated sessions and authorize access.

Example:

```text
User
 |
 v
Application
 |
 v
Microsoft Entra ID
 |
 v
Authenticate User
 |
 v
Issue Security Token
 |
 v
Application Validates Token
 |
 v
Grant Authorized Access
```

Entra ID provides centralized identity management across supported applications and services.

# 🗁 Identity and Access Management

Identity and Access Management (IAM) is the discipline of managing digital identities and controlling access to resources.

IAM generally includes:

| Area | Purpose |
|---|---|
| Identity Management | Creates and manages identities |
| Authentication | Verifies identity |
| Authorization | Determines permitted operations |
| Access Control | Enforces access permissions |
| Identity Governance | Manages identity lifecycle and access reviews |
| Auditing | Records identity and access activities |

Microsoft Entra ID provides capabilities across these areas.

# 🗁 Core Identity Concepts

| Concept | Description |
|---|---|
| Identity | A representation of a user, application, or service |
| Tenant | A dedicated organizational identity boundary |
| User | An identity representing a person |
| Group | A collection of users or other supported identities |
| Application | An application identity definition |
| Service Principal | A security identity representing an application in a tenant |
| Managed Identity | An Azure-managed identity for supported workloads |
| Authentication | Verification of identity |
| Authorization | Evaluation of permissions |
| Token | A digitally signed security artifact containing claims |

Understanding these concepts is essential for designing secure Azure environments.

# 🗁 Microsoft Entra Tenant

A tenant is a dedicated instance of Microsoft Entra ID associated with an organization.

It contains the organization's identity directory and configuration.

A tenant stores and manages objects such as:

* Users.
* Groups.
* Applications.
* Service principals.
* Devices.
* Directory roles.
* Authentication methods.
* Conditional Access policies.

An organization can have multiple tenants for different administrative, organizational, or operational requirements.

```mermaid
flowchart TD
    Organization["Organization"]
    Tenant["Microsoft Entra Tenant"]
    Users["Users"]
    Groups["Groups"]
    Apps["Applications"]
    Devices["Devices"]
    Policies["Identity Policies"]

    Organization --> Tenant
    Tenant --> Users
    Tenant --> Groups
    Tenant --> Apps
    Tenant --> Devices
    Tenant --> Policies
```

A tenant is an identity boundary. It is not the same thing as an Azure subscription or resource group.

# 🗁 Tenant vs Subscription vs Resource Group

These Azure concepts serve different purposes.

| Concept | Responsibility |
|---|---|
| Microsoft Entra Tenant | Identity and directory management |
| Azure Subscription | Resource deployment, billing, and management boundary |
| Resource Group | Logical container for Azure resources |

Relationship:

```mermaid
flowchart TD
    Tenant["Microsoft Entra Tenant"]
    Subscription1["Azure Subscription A"]
    Subscription2["Azure Subscription B"]
    RG1["Resource Group A"]
    RG2["Resource Group B"]
    RG3["Resource Group C"]

    Tenant --> Subscription1
    Tenant --> Subscription2
    Subscription1 --> RG1
    Subscription1 --> RG2
    Subscription2 --> RG3
```

An Azure subscription trusts an associated Microsoft Entra tenant for identity and access management. Azure resources are organized into subscriptions and resource groups.

# 🗁 Authentication

Authentication verifies that an identity is who or what it claims to be.

Common authentication methods include:

* Passwords.
* Authenticator applications.
* Passkeys.
* FIDO2 security keys.
* Certificate-based authentication.
* Windows Hello for Business.
* Federated authentication.
* Temporary Access Pass.

Authentication methods and available policies depend on tenant configuration and licensing.

Example:

```text
User Enters Credentials
          |
          v
Microsoft Entra ID
          |
          v
Verify Authentication
          |
          v
Apply Authentication Requirements
          |
          v
Authentication Successful
```

Authentication establishes identity, but it does not automatically grant permission to every resource.

# 🗁 Authorization

Authorization determines what an authenticated identity is permitted to do.

For example:

```text
Authenticated User
        |
        v
Check Permissions
        |
        +---- Read Allowed
        |
        +---- Write Denied
        |
        +---- Delete Denied
```

Authorization can be enforced through application permissions, Azure RBAC, Microsoft Entra roles, and other resource-specific access-control mechanisms.

# 🗁 Single Sign-On

Single Sign-On (SSO) allows users to authenticate once and access multiple supported applications without repeatedly entering credentials.

Example:

```mermaid
flowchart TD
    User["User"]
    Entra["Microsoft Entra ID"]
    App1["Microsoft 365"]
    App2["Internal Web Application"]
    App3["Enterprise SaaS Application"]

    User --> Entra
    Entra --> App1
    Entra --> App2
    Entra --> App3
```

SSO improves usability and centralizes authentication management.

Common enterprise authentication protocols include:

* OpenID Connect.
* OAuth 2.0.
* SAML 2.0.
* WS-Federation in supported legacy scenarios.

The application and identity provider must support a compatible protocol.

# 🗁 OAuth 2.0

OAuth 2.0 is an authorization framework that allows applications to obtain limited access to protected resources.

For example, a web application can obtain an access token to call a protected API.

Typical flow:

```mermaid
sequenceDiagram
    participant U as User
    participant A as Application
    participant E as Microsoft Entra ID
    participant API as Protected API

    U->>A: Request Protected Resource
    A->>E: Authorization Request
    E->>U: Authentication and Consent
    U->>E: Complete Authentication
    E-->>A: Authorization Result
    A->>API: Request with Access Token
    API-->>A: Protected Resource
    A-->>U: Application Response
```

OAuth 2.0 defines authorization flows, not a general-purpose user authentication protocol by itself.

# 🗁 OpenID Connect

OpenID Connect (OIDC) is an identity layer built on top of OAuth 2.0.

It enables applications to authenticate users and obtain identity information.

OIDC introduces the ID token, which contains identity-related claims.

Common token types include:

| Token | Purpose |
|---|---|
| ID Token | Provides authentication and identity claims to the client |
| Access Token | Authorizes access to a protected resource |
| Refresh Token | Obtains new tokens when supported and permitted |

Applications should validate token signatures, issuer, audience, expiration, and other required claims.

# 🗁 SAML Authentication

Security Assertion Markup Language (SAML) is an XML-based standard used for exchanging authentication and authorization information between an identity provider and a service provider.

It is commonly used for enterprise SSO.

Example:

```text
User
 |
 v
Enterprise Application
 |
 v
Redirect to Identity Provider
 |
 v
Microsoft Entra ID
 |
 v
SAML Authentication Response
 |
 v
Enterprise Application
 |
 v
Authenticated Session
```

SAML remains important for integrating enterprise applications that do not support modern OIDC authentication.

# 🗁 Multi-Factor Authentication

Multi-Factor Authentication (MFA) requires users to provide additional authentication evidence.

Authentication factors generally belong to different categories:

| Factor | Example |
|---|---|
| Something You Know | Password or PIN |
| Something You Have | Security key or authenticator device |
| Something You Are | Biometric characteristic |

MFA reduces the risk of account compromise when a password is stolen.

Microsoft Entra ID supports MFA through several authentication methods and policy configurations.

# 🗁 Conditional Access

Conditional Access evaluates signals associated with a sign-in and applies access decisions based on configured policies.

Signals can include:

* User identity.
* Group membership.
* Application.
* Device state.
* Location.
* Sign-in risk.
* User risk.
* Authentication strength.

Possible policy decisions include:

* Allow access.
* Require MFA.
* Require an approved authentication strength.
* Require a compliant device.
* Require a hybrid joined device.
* Block access.
* Require additional controls.

Example:

```mermaid
flowchart TD
    SignIn["User Sign-In"]
    Evaluate["Evaluate Conditional Access"]
    Trusted{"Meets Access Conditions?"}
    MFA["Require MFA"]
    Device["Check Device Compliance"]
    Allow["Allow Access"]
    Block["Block Access"]

    SignIn --> Evaluate
    Evaluate --> Trusted
    Trusted -->|No| Block
    Trusted -->|Yes| MFA
    MFA --> Device
    Device --> Allow
```

Conditional Access policies should be designed and tested carefully to avoid unintended access restrictions.

# 🗁 Identity Protection

Microsoft Entra ID Protection provides identity risk detection and risk-based remediation capabilities.

It can help identify suspicious identity activity, including:

* Leaked credentials.
* Unusual sign-in behavior.
* Anonymous IP address usage.
* Suspicious authentication patterns.
* Potential account compromise.

Risk signals can be incorporated into Conditional Access policies where supported.

# 🗁 Identity Types

Microsoft Entra ID supports several identity types.

| Identity Type | Description |
|---|---|
| Member User | Internal organizational user |
| Guest User | External user invited to collaborate |
| Application Identity | Identity used by an application |
| Service Principal | Tenant-local application security identity |
| Managed Identity | Azure-managed identity for supported workloads |
| Device Identity | Identity representing a registered or joined device |

The identity type determines how authentication, authorization, and lifecycle management are handled.

# 🗁 Application Registration

An application registration defines an application's identity and authentication configuration in a Microsoft Entra tenant.

It provides information such as:

* Application ID.
* Supported account types.
* Redirect URIs.
* API permissions.
* Authentication configuration.
* Credential configuration.
* Exposed API scopes.

Application registrations are commonly used when developing applications that authenticate through Microsoft Entra ID.

Example:

```text
Web Application
      |
      v
Application Registration
      |
      +---- Client ID
      |
      +---- Redirect URI
      |
      +---- API Permissions
      |
      +---- Authentication Configuration
```

An application registration defines the application's identity configuration. It is not itself the running application.

# 🗁 Application ID and Service Principal

An application registration creates an application object in its home tenant.

When an application is used in a tenant, a corresponding service principal represents that application in that tenant.

| Application Object | Service Principal |
|---|---|
| Defines the application | Represents the application in a tenant |
| Contains application configuration | Contains tenant-specific configuration |
| Has an application/client ID | Has a service principal object ID |
| Associated with the application's home tenant | Can exist in multiple tenants for multitenant applications |

This distinction is important when assigning permissions to enterprise applications.

# 🗁 Managed Identities

Managed identities provide Azure resources with automatically managed identities.

Applications can use these identities to authenticate to supported Azure services without storing credentials in application configuration.

Two primary types exist:

**System-assigned managed identity**

* Created for a specific Azure resource.
* Lifecycle is tied to that resource.
* Deleted when the associated resource is deleted.

**User-assigned managed identity**

* Created as a standalone Azure resource.
* Can be assigned to multiple supported Azure resources.
* Has an independent lifecycle.

Architecture:

```mermaid
flowchart TD
    VM["Virtual Machine"]
    Function["Azure Function"]
    Identity["User-Assigned Managed Identity"]
    Entra["Microsoft Entra ID"]
    Storage["Azure Storage"]

    VM --> Identity
    Function --> Identity
    Identity --> Entra
    Entra --> Storage
```

The managed identity must receive the appropriate permissions on the target resource.

# 🗁 Microsoft Entra Roles

Microsoft Entra roles provide permissions to manage directory objects and identity-related services.

Examples include:

| Role | Responsibility |
|---|---|
| Global Administrator | Broad administrative control over the tenant |
| User Administrator | Manages users and certain groups |
| Groups Administrator | Manages groups |
| Application Administrator | Manages application registrations and enterprise applications |
| Cloud Application Administrator | Manages cloud application configurations |
| Security Administrator | Manages supported security configurations |
| Conditional Access Administrator | Manages Conditional Access policies |
| Privileged Role Administrator | Manages privileged role assignments |

Assign directory roles according to administrative responsibilities and least-privilege requirements.

Microsoft Entra roles are different from Azure resource roles.

# 🗁 Microsoft Entra ID vs Azure RBAC

These systems control different administrative boundaries.

| Feature | Microsoft Entra Roles | Azure RBAC |
|---|---|---|
| Scope | Directory and identity administration | Azure resource management |
| Primary responsibility | Manage identity-related objects and services | Manage Azure resources |
| Example | User Administrator | Virtual Machine Contributor |
| Typical resource | Users, groups, applications | Virtual machines, storage accounts |
| Assignment boundary | Directory role scope | Management group, subscription, resource group, or resource |

Example:

```text
Microsoft Entra Role:
  User Administrator

Purpose:
  Manage user identities

Azure RBAC Role:
  Storage Blob Data Contributor

Purpose:
  Read, write, and delete blob data
  within the assigned scope
```

A user may need both a directory role and an Azure RBAC role to perform different administrative tasks.

# 🗁 External Identities

Microsoft Entra External ID provides identity capabilities for external users and customers.

Common scenarios include:

* Business-to-business collaboration.
* Partner access.
* Supplier access.
* Customer-facing applications.
* External application authentication.

External identity capabilities and tenant configurations depend on the selected identity scenario.

# 🗁 Guest Users and B2B Collaboration

Business-to-business (B2B) collaboration allows organizations to invite external users to access supported organizational resources.

Example:

```text
External Organization
        |
        v
External User
        |
        v
Invitation
        |
        v
Microsoft Entra Tenant
        |
        v
Guest Identity
        |
        v
Assigned Resources
```

Guest users can collaborate using their supported external identity while the resource organization controls their access.

Recommended controls include:

* Restrict guest permissions.
* Apply Conditional Access policies.
* Review external collaboration settings.
* Use access reviews.
* Remove access when collaboration ends.

# 🗁 Device Identity

Microsoft Entra ID supports device identities that help organizations manage device-based access.

Common device states include:

* Microsoft Entra registered.
* Microsoft Entra joined.
* Microsoft Entra hybrid joined.

These states have different enrollment and management characteristics.

Device identity can be used with Conditional Access to enforce access requirements based on device registration and compliance signals.

# 🗁 Microsoft Entra Domain Services

Microsoft Entra Domain Services provides managed domain services such as:

* Domain join.
* Group Policy support.
* LDAP.
* Kerberos.
* NTLM.

It enables supported applications and workloads to use traditional domain-based authentication capabilities without deploying and managing domain controllers directly.

It is a separate managed service and is not the same thing as Microsoft Entra ID itself.

# 🗁 Identity Governance

Identity governance provides controls for managing access throughout an identity's lifecycle.

Important capabilities include:

* Access reviews.
* Entitlement management.
* Lifecycle workflows.
* Privileged Identity Management.
* Access package management.

These capabilities help organizations maintain appropriate access as users join, change roles, or leave the organization.

# 🗁 Privileged Identity Management

Privileged Identity Management (PIM) helps organizations manage privileged access.

It supports just-in-time and time-limited role activation for supported roles.

Common controls include:

* Eligible role assignments.
* Time-limited activation.
* Approval requirements.
* MFA requirements.
* Justification.
* Activation notifications.
* Access reviews.

Example:

```mermaid
flowchart TD
    Admin["Administrator"]
    Eligible["Eligible Role Assignment"]
    Request["Request Activation"]
    Approval{"Approval Required?"}
    Activate["Activate Privileged Role"]
    Expire["Role Activation Expires"]

    Admin --> Eligible
    Eligible --> Request
    Request --> Approval
    Approval -->|Yes| Activate
    Approval -->|No| Activate
    Activate --> Expire
```

PIM reduces standing administrative privileges by requiring activation when elevated access is needed.

# 🗁 Audit Logs and Sign-In Logs

Microsoft Entra ID provides logs for monitoring identity-related activities.

**Audit logs** record directory and configuration changes.

Examples:

* User creation.
* Group membership changes.
* Application registration changes.
* Role assignments.
* Policy modifications.

**Sign-in logs** record authentication activity.

Examples:

* Successful sign-ins.
* Failed sign-ins.
* Authentication methods.
* Conditional Access results.
* Device information.
* Application information.

Logs can help investigate suspicious activity and troubleshoot authentication failures.

# 🗁 Security Best Practices

Recommended Microsoft Entra ID security practices:

* Enforce MFA for privileged and sensitive accounts.
* Use phishing-resistant authentication methods where appropriate.
* Apply Conditional Access policies.
* Protect emergency access accounts.
* Use least-privilege directory roles.
* Minimize permanent privileged assignments.
* Use PIM for eligible privileged roles.
* Prefer managed identities for Azure workloads.
* Avoid storing client secrets in source code.
* Rotate application credentials.
* Review application permissions.
* Monitor audit and sign-in logs.
* Conduct regular access reviews.
* Restrict external collaboration appropriately.
* Disable unused identities.
* Establish identity lifecycle procedures.
* Test Conditional Access policies before broad enforcement.

# 🗁 Microsoft Entra ID Management

Microsoft Entra ID can be managed through:

* Microsoft Entra admin center.
* Azure Portal.
* Microsoft Graph API.
* Microsoft Graph PowerShell.
* Supported Azure CLI identity commands.
* Infrastructure automation tools.

Microsoft Graph is the primary API platform for accessing many Microsoft Entra directory objects and operations.

# 🗁 Practical Example: Register a Web Application

**Objective:** Register a web application so that it can authenticate users through Microsoft Entra ID.

**Step 1: Open Microsoft Entra Admin Center**

Navigate to the Microsoft Entra admin center.

**Step 2: Open App Registrations**

Select:

```text
Identity
  |
  v
Applications
  |
  v
App Registrations
```

**Step 3: Create an Application Registration**

Select New registration.

Configure:

```text
Name:
  Hands-on-Notes Web Application

Supported Account Types:
  Accounts in this organizational directory

Redirect URI:
  https://localhost:3000/auth/callback
```

The redirect URI is an example for a local development application. Configure the actual URI used by your application.

**Step 4: Register the Application**

Complete the registration.

Record the following values:

* Application (client) ID.
* Directory (tenant) ID.

**Step 5: Configure Authentication**

Open the Authentication section.

Configure the appropriate platform and redirect URI for your application.

**Step 6: Configure API Permissions**

Add only the permissions required by the application.

For Microsoft Graph access, review whether delegated or application permissions are appropriate.

**Step 7: Configure the Application**

Use the Microsoft Authentication Library (MSAL) or another supported authentication library to integrate the application with Microsoft Entra ID.

**Step 8: Test Authentication**

Run the application and verify that users can authenticate and return to the configured redirect URI.

# 🗁 Practical Example: Managed Identity Access to Storage

**Objective:** Allow an Azure workload to access a storage account without storing a storage key.

Architecture:

```mermaid
flowchart TD
    App["Azure Workload"]
    Identity["System-Assigned Managed Identity"]
    Entra["Microsoft Entra ID"]
    RBAC["Storage Blob Data Role"]
    Storage["Azure Blob Storage"]

    App --> Identity
    Identity --> Entra
    Entra --> RBAC
    RBAC --> Storage
```

Implementation overview:

1. Create an Azure resource that supports managed identity.
2. Enable its system-assigned managed identity.
3. Open the target storage account.
4. Assign the identity the appropriate data-plane role, such as Storage Blob Data Reader or Storage Blob Data Contributor.
5. Configure the application to obtain a token using the managed identity.
6. Access Blob Storage through the supported SDK or API.
7. Verify that access is limited to the assigned scope.

The Azure role assignment should use a data-plane role when the application needs to access blob contents rather than merely manage the storage account resource.

# 🗁 Knowledge Check

1. What is Microsoft Entra ID?
2. What was Microsoft Entra ID previously called?
3. What is identity and access management?
4. What is a Microsoft Entra tenant?
5. What is the difference between a tenant and an Azure subscription?
6. What is authentication?
7. What is authorization?
8. What is Single Sign-On?
9. What is OAuth 2.0?
10. What is OpenID Connect?
11. What is the purpose of a SAML assertion?
12. What is Multi-Factor Authentication?
13. What is Conditional Access?
14. What is identity risk detection?
15. What is an application registration?
16. What is the difference between an application object and a service principal?
17. What is a managed identity?
18. What is the difference between system-assigned and user-assigned managed identities?
19. What is a Microsoft Entra directory role?
20. How does Microsoft Entra RBAC differ from Azure RBAC?
21. What is external identity management?
22. What is B2B collaboration?
23. What is the purpose of device identity?
24. What is Microsoft Entra Domain Services?
25. What is identity governance?
26. How does Privileged Identity Management reduce security risks?
27. What is the difference between audit logs and sign-in logs?
28. How can a web application authenticate users through Microsoft Entra ID?
29. How can an Azure Function access Blob Storage without storing credentials?
30. How would you design an identity and access management strategy for an enterprise Azure environment?

# 🗁 Official Documentation

* [Microsoft Entra ID Overview](https://learn.microsoft.com/entra/fundamentals/whatis)
* [Microsoft Entra Tenant](https://learn.microsoft.com/entra/fundamentals/what-is-a-tenant)
* [Authentication Concepts](https://learn.microsoft.com/entra/identity/authentication/concept-authentication-methods)
* [Single Sign-On](https://learn.microsoft.com/entra/identity/enterprise-apps/what-is-single-sign-on)
* [OAuth 2.0 and OpenID Connect](https://learn.microsoft.com/entra/identity-platform/v2-protocols)
* [Microsoft Entra Conditional Access](https://learn.microsoft.com/entra/identity/conditional-access/overview)
* [Microsoft Entra ID Protection](https://learn.microsoft.com/entra/id-protection/overview-identity-protection)
* [Application Registration](https://learn.microsoft.com/entra/identity-platform/quickstart-register-app)
* [Service Principals](https://learn.microsoft.com/entra/identity-platform/app-objects-and-service-principals)
* [Managed Identities](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview)
* [Microsoft Entra Roles](https://learn.microsoft.com/entra/identity/role-based-access-control/permissions-reference)
* [Azure RBAC](https://learn.microsoft.com/azure/role-based-access-control/overview)
* [External Identities](https://learn.microsoft.com/entra/external-id/external-identities-overview)
* [Privileged Identity Management](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-configure)
* [Microsoft Entra Audit Logs](https://learn.microsoft.com/entra/identity/monitoring-health/concept-audit-logs)
* [Microsoft Graph](https://learn.microsoft.com/graph/overview)
