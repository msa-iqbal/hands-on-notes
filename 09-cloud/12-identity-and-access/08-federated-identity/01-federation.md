# Federated Identity

Federated Identity is an identity management approach that allows users, applications, and workloads to access resources across different organizations, identity providers, and security domains without requiring separate credentials for every environment.

Instead of creating and maintaining an independent identity in every system, an organization can trust an external Identity Provider (IdP) to authenticate an identity and provide verifiable identity information.

The receiving system, known as the Service Provider (SP) or relying party, validates the trusted identity assertion or token and makes its own authorization decision.

Federated identity is widely used in:

* Enterprise cloud environments.
* Single Sign-On (SSO).
* Workforce identity management.
* Business-to-business integrations.
* Cross-account cloud access.
* CI/CD authentication.
* Kubernetes workload authentication.
* Multi-cloud architectures.
* External application access.

# 🗁 What Is Identity Federation?

Identity federation establishes a trust relationship between separate identity domains.

An identity authenticated by one trusted identity provider can be recognized by another system.

Example:

```text
Organization Identity Provider
          |
          | Authenticates User
          |
          v
     Identity Assertion
          |
          | Federation Protocol
          |
          v
       Cloud Platform
          |
          | Authorization
          |
          v
     Cloud Resources
```

The cloud platform trusts the configured identity provider but still evaluates whether the authenticated identity is authorized to access a requested resource.

Federation therefore separates authentication from authorization.

# 🗁 Why Identity Federation Is Important

Without federation, users may need separate accounts and credentials for different systems.

This can create:

* Password duplication.
* Increased credential management overhead.
* Inconsistent authentication policies.
* Difficult employee offboarding.
* More opportunities for credential compromise.
* Complex access reviews.
* Poor user experience.

Federation centralizes authentication and allows organizations to establish consistent identity trust across multiple systems.

# 🗁 Identity Federation Components

| Component | Description |
|---|---|
| Identity Provider (IdP) | Authenticates identities and issues identity assertions or tokens |
| Service Provider (SP) | Consumes federated identity information |
| Relying Party (RP) | Application or service that trusts an identity provider |
| Principal | User, application, or workload requesting access |
| Assertion | Signed statement containing identity information |
| Token | Credential containing claims used for authentication or authorization |
| Trust Relationship | Configuration defining which identity provider is trusted |
| Federation Protocol | Standard used to exchange identity information |
| Claims | Attributes describing an identity or authentication event |
| Authorization Policy | Determines what an authenticated identity can access |

# 🗁 Federation Architecture

```mermaid
flowchart TD
    User[User or Workload]
    IdP[Identity Provider]
    Auth[Authentication]
    Assertion[Signed Assertion or Token]
    RP[Relying Party or Cloud Platform]
    Validation[Validate Issuer, Signature, Audience, and Claims]
    Authorization[Evaluate Authorization Policy]
    Resource[Protected Resource]

    User --> IdP
    IdP --> Auth
    Auth --> Assertion
    Assertion --> RP
    RP --> Validation
    Validation --> Authorization
    Authorization --> Resource
```

The relying party must validate the received identity information before trusting it.

# 🗁 Identity Provider

An Identity Provider is responsible for authenticating an identity and issuing trusted identity information.

Common responsibilities include:

* User authentication.
* Multi-factor authentication.
* Password and credential management.
* Identity lifecycle management.
* Token or assertion issuance.
* Identity attribute management.
* Authentication policy enforcement.
* Session management.

Examples include:

* Microsoft Entra ID.
* Google Cloud Identity.
* Okta.
* Ping Identity.
* Keycloak.
* AWS IAM Identity Center.

An organization can use an existing enterprise identity provider to authenticate users accessing multiple cloud platforms.

# 🗁 Service Provider and Relying Party

A Service Provider consumes identity information from a trusted identity provider.

A Relying Party is a system that relies on an external identity provider to authenticate a principal.

Examples include:

* Cloud management consoles.
* SaaS applications.
* Internal business applications.
* Developer portals.
* Enterprise dashboards.
* APIs supporting federated authentication.

The receiving application must validate the identity information and independently determine the permissions available to the principal.

# 🗁 Federation vs Authentication

Authentication verifies an identity.

Federation allows one identity domain to establish trust with another.

Example:

```text
Authentication:
Who are you?

Federation:
Which trusted identity provider verified you?

Authorization:
What are you allowed to access?
```

These are related but distinct security functions.

# 🗁 Federation Protocols

Common federation and identity protocols include:

| Protocol | Purpose |
|---|---|
| SAML 2.0 | XML-based identity federation and SSO |
| OpenID Connect (OIDC) | Authentication layer built on OAuth 2.0 |
| OAuth 2.0 | Authorization framework for delegated access |
| WS-Federation | Older web identity federation protocol |
| SCIM | Identity provisioning and lifecycle synchronization |

OAuth 2.0 and OIDC are related but not interchangeable.

OAuth 2.0 primarily defines delegated authorization.

OpenID Connect adds an authentication and identity layer on top of OAuth 2.0.

SAML 2.0 is commonly used for enterprise browser-based SSO.

SCIM is primarily a provisioning protocol, not an authentication federation protocol.

# 🗁 Security Assertion Markup Language (SAML)

SAML 2.0 is an XML-based standard for exchanging authentication and authorization-related information between identity providers and service providers.

It is commonly used for enterprise web applications.

A SAML assertion can contain:

* Subject identity.
* Authentication information.
* Identity attributes.
* Conditions.
* Issuer information.
* Audience restrictions.
* Validity periods.

SAML assertions are commonly digitally signed.

# 🗁 SAML Authentication Flow

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant SP as Service Provider
    participant IdP as Identity Provider

    User->>Browser: Open application
    Browser->>SP: Request protected resource
    SP->>Browser: Redirect to IdP
    Browser->>IdP: Authentication request
    IdP->>User: Request authentication
    User->>IdP: Submit credentials and MFA
    IdP->>Browser: Return signed SAML response
    Browser->>SP: Submit SAML response
    SP->>SP: Validate signature and conditions
    SP->>SP: Create application session
    SP->>Browser: Return protected resource
```

The service provider must validate the assertion's signature, issuer, audience, timestamps, and other required conditions.

# 🗁 OpenID Connect

OpenID Connect is an identity authentication protocol built on OAuth 2.0.

It allows applications to authenticate users through an OpenID Provider.

OIDC commonly uses:

* Authorization Code Flow.
* ID Tokens.
* Access Tokens.
* Refresh Tokens.
* UserInfo Endpoint.
* Discovery Metadata.
* JSON Web Tokens (JWT).

An ID token communicates authentication-related claims to the client.

An access token is used to access protected resources.

A refresh token can be used to obtain new tokens when permitted by the authorization server.

These tokens have different purposes and should not be treated as interchangeable.

# 🗁 OIDC Authentication Flow

```mermaid
sequenceDiagram
    actor User
    participant Client as Application
    participant OP as OpenID Provider
    participant API as Resource API

    User->>Client: Open application
    Client->>OP: Authorization request
    OP->>User: Authenticate
    User->>OP: Complete authentication
    OP->>Client: Authorization code
    Client->>OP: Exchange code using PKCE
    OP->>Client: ID token and access token
    Client->>Client: Validate ID token
    Client->>API: Request with access token
    API->>API: Validate access token
    API->>Client: Protected resource
```

For browser-based and public clients, Authorization Code Flow with PKCE is the preferred modern pattern.

# 🗁 OAuth 2.0 and Federation

OAuth 2.0 is an authorization framework that allows a client to obtain limited access to protected resources.

Common OAuth 2.0 concepts include:

* Resource Owner.
* Client.
* Authorization Server.
* Resource Server.
* Access Token.
* Scope.
* Grant Type.

OAuth 2.0 alone does not define a standardized authentication identity token.

When an application needs authentication and standardized identity claims, OpenID Connect is generally the appropriate protocol.

# 🗁 Federation Trust Relationship

Federation depends on an explicitly configured trust relationship.

A relying party must establish which identity provider it trusts and how identity assertions or tokens will be validated.

Important trust properties include:

* Trusted issuer.
* Signing keys or certificates.
* Expected audience.
* Subject restrictions.
* Allowed claims.
* Token expiration.
* Clock synchronization.
* Approved authentication methods.
* Allowed algorithms.
* Trust policy conditions.

A trust relationship should be limited to the intended identities and applications.

# 🗁 Issuer Validation

The issuer identifies the authority that issued an assertion or token.

The relying party should compare the token issuer against the expected trusted issuer.

For OIDC, the `iss` claim identifies the issuer.

Example:

```json
{
  "iss": "https://identity.example.com",
  "sub": "user-12345",
  "aud": "application-client-id"
}
```

A token from an unexpected issuer must not be accepted merely because its structure appears valid.

# 🗁 Audience Validation

The audience identifies the intended recipient of an assertion or token.

For JWT-based tokens, the audience is commonly represented by the `aud` claim.

Example:

```json
{
  "iss": "https://identity.example.com",
  "aud": "application-client-id",
  "sub": "user-12345"
}
```

The receiving application must verify that the audience matches its expected identifier.

Audience validation helps prevent tokens issued for one application from being reused against another application.

# 🗁 Subject Validation

The subject identifies the principal represented by the assertion or token.

For JWT-based tokens, the `sub` claim commonly represents a stable subject identifier within the issuer's identity domain.

Example:

```json
{
  "iss": "https://identity.example.com",
  "sub": "employee-789"
}
```

Applications should use stable identity identifiers rather than assuming that email addresses are permanent or globally unique.

# 🗁 Signature Validation

Federated identity assertions and tokens must be validated using trusted cryptographic keys.

For signed JWTs, validation commonly includes:

1. Identify the expected signing algorithm.
2. Obtain trusted public keys.
3. Select the appropriate key using the token's key identifier where applicable.
4. Verify the signature.
5. Validate issuer.
6. Validate audience.
7. Validate expiration and not-before timestamps.
8. Validate required claims.

Do not trust a JWT simply because it can be decoded.

Decoding a JWT is not equivalent to verifying its signature.

# 🗁 Token Claims

Claims are statements about an identity or authentication event.

Common OIDC claims include:

| Claim | Description |
|---|---|
| `iss` | Issuer |
| `sub` | Subject |
| `aud` | Audience |
| `exp` | Expiration time |
| `iat` | Issued-at time |
| `nbf` | Not-before time |
| `email` | Email address, when provided |
| `email_verified` | Email verification status |
| `name` | Display name |
| `groups` | Group information, when supported |

Applications should request and consume only the claims they need.

A claim should not automatically be treated as proof of authorization unless the application's authorization policy explicitly defines how it is used.

# 🗁 Identity Federation Types

Common federation arrangements include:

**Workforce Federation**

Employees use an enterprise identity provider to access cloud consoles and business applications.

**Customer Identity Federation**

External customers authenticate through supported identity providers.

**Business-to-Business Federation**

Partner organizations access approved applications or resources through a configured trust relationship.

**Workload Identity Federation**

Applications and workloads obtain cloud credentials using trusted external identities.

**Cross-Cloud Federation**

A workload or user authenticated in one cloud environment accesses another cloud provider through an established trust relationship.

# 🗁 Workforce Identity Federation

Workforce federation allows employees to use centrally managed enterprise identities across applications and cloud environments.

Example:

```text
Enterprise Identity Provider
        |
        +-- Cloud Management Console
        |
        +-- Source Code Platform
        |
        +-- Internal Applications
        |
        +-- SaaS Services
```

The organization can centralize:

* Authentication requirements.
* MFA policies.
* Conditional Access.
* Employee lifecycle management.
* Identity governance.
* Authentication logging.

Authorization remains configured within the individual applications and cloud platforms.

# 🗁 Workload Identity Federation

Workload Identity Federation allows an application or service to authenticate using an external identity instead of relying on long-lived cloud credentials.

Examples include:

* GitHub Actions accessing AWS.
* GitLab CI/CD accessing Google Cloud.
* Azure-hosted workloads accessing another cloud.
* Kubernetes workloads accessing cloud services.
* External applications accessing approved cloud APIs.

The external identity provider issues a verifiable token.

The cloud platform validates the token and exchanges or maps the external identity into an authorized cloud identity.

# 🗁 Workload Federation Architecture

```mermaid
flowchart TD
    Workload[External Workload]
    IdP[Trusted Identity Provider]
    Token[External OIDC Token]
    Trust[Cloud Federation Trust]
    Exchange[Credential Exchange]
    Role[Cloud Role or Service Identity]
    Resource[Cloud Resource]

    Workload --> IdP
    IdP --> Token
    Token --> Trust
    Trust --> Exchange
    Exchange --> Role
    Role --> Resource
```

The cloud platform should restrict federation using issuer, audience, subject, and other supported claims.

# 🗁 Why Workload Federation Is Better Than Static Credentials

Traditional workload authentication often uses long-lived access keys or service account keys.

These credentials can be exposed through:

* Source repositories.
* Build logs.
* Environment variables.
* Configuration files.
* Container images.
* Developer workstations.
* Backup archives.

Federation can replace static credentials with short-lived credentials obtained through a trusted identity exchange.

Benefits include:

* Reduced secret storage.
* Shorter credential lifetime.
* Better identity attribution.
* Centralized trust management.
* Easier credential revocation.
* Reduced risk of accidental key exposure.

Federation does not eliminate the need for secure token handling or appropriate authorization.

# 🗁 AWS IAM Identity Federation

AWS supports federation through several mechanisms.

Common approaches include:

* SAML 2.0 federation.
* OIDC federation.
* IAM Identity Center.
* Web identity federation.
* IAM role assumption.

AWS IAM roles can be configured to trust an external identity provider.

The role's trust policy controls which principals can assume the role.

# 🗁 AWS OIDC Federation Trust Policy

Example trust policy for an OIDC identity provider:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<account-id>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:organization/repository:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

This example restricts role assumption to a specific repository and branch subject pattern.

The repository and branch values must match the actual workload token claims.

# 🗁 AWS Create an OIDC Provider

For a provider not already configured in the account, create the IAM OIDC provider using the trusted issuer URL and required audience.

Example:

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com
```

Provider configuration and certificate thumbprint handling should follow current AWS requirements.

# 🗁 AWS Create a Federated Role

Create the role using the trust policy:

```bash
aws iam create-role \
  --role-name GitHubActionsDeploymentRole \
  --assume-role-policy-document file://trust-policy.json
```

Attach a narrowly scoped deployment policy:

```bash
aws iam attach-role-policy \
  --role-name GitHubActionsDeploymentRole \
  --policy-arn <deployment-policy-arn>
```

A workload should receive only the permissions needed by its deployment process.

# 🗁 AWS Assume Role with Web Identity

An external workload can obtain temporary credentials through AWS Security Token Service.

Example:

```bash
aws sts assume-role-with-web-identity \
  --role-arn arn:aws:iam::<account-id>:role/GitHubActionsDeploymentRole \
  --role-session-name github-deployment \
  --web-identity-token "$OIDC_TOKEN" \
  --duration-seconds 3600
```

The token must come from the configured trusted identity provider and satisfy the role's trust conditions.

In CI/CD environments, use the platform's supported credential action or SDK integration rather than manually exposing token values in logs.

# 🗁 Azure Identity Federation

Microsoft Entra ID supports federated identity credentials for applications and managed identities in supported scenarios.

Federated identity credentials establish trust between an external identity provider and an Azure application or managed identity.

Common use cases include:

* GitHub Actions.
* Kubernetes workloads.
* External CI/CD platforms.
* Workload authentication across environments.

The configuration typically identifies:

* Issuer.
* Subject.
* Audience.

These values must match the incoming token claims.

# 🗁 Azure Federated Identity Credential Example

An illustrative federated identity credential configuration:

```json
{
  "name": "github-deployment",
  "issuer": "https://token.actions.githubusercontent.com",
  "subject": "repo:organization/repository:ref:refs/heads/main",
  "audiences": [
    "api://AzureADTokenExchange"
  ]
}
```

Create a federated credential using the appropriate Microsoft Graph or Azure CLI workflow for the application or managed identity.

The subject must match the actual external token subject.

# 🗁 Azure Workload Authentication

A GitHub Actions workload can request an OIDC token and exchange it for an Azure access token.

An illustrative workflow configuration:

```yaml
name: Federated Azure Deployment

on:
  push:
    branches:
      - main

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Azure Login
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Verify Identity
        run: az account show
```

The client ID, tenant ID, and subscription ID identify the target Azure context. They are not equivalent to a client secret.

The federated identity credential must trust the workflow's issuer, subject, and audience.

# 🗁 Google Cloud Workload Identity Federation

Google Cloud Workload Identity Federation allows external workloads to access Google Cloud resources without service account key files.

It supports identity providers such as:

* AWS.
* Microsoft Entra ID.
* GitHub Actions.
* GitLab.
* Other OIDC-compatible identity providers.
* SAML-based identity providers in supported configurations.

The external identity is mapped to a Google Cloud principal or used to impersonate a service account.

# 🗁 Google Cloud Federation Architecture

```mermaid
flowchart TD
    External[External Workload]
    Provider[External Identity Provider]
    Token[External Token]
    Pool[Workload Identity Pool]
    ProviderConfig[Provider Configuration]
    Mapping[Attribute Mapping and Conditions]
    Principal[Federated Principal]
    ServiceAccount[Optional Service Account Impersonation]
    Resource[Google Cloud Resource]

    External --> Provider
    Provider --> Token
    Token --> Pool
    Pool --> ProviderConfig
    ProviderConfig --> Mapping
    Mapping --> Principal
    Principal --> Resource
    Principal --> ServiceAccount
    ServiceAccount --> Resource
```

A workload identity pool organizes external identity providers and their trust configuration.

Attribute mappings determine how external token claims are represented in Google Cloud.

# 🗁 Google Cloud Create a Workload Identity Pool

Example:

```bash
gcloud iam workload-identity-pools create github-pool \
  --project=<project-id> \
  --location=global \
  --display-name="GitHub Workload Pool"
```

Create an OIDC provider:

```bash
gcloud iam workload-identity-pools providers create-oidc github-provider \
  --project=<project-id> \
  --location=global \
  --workload-identity-pool=github-pool \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository"
```

Configure an attribute condition to restrict which repositories or workflows can authenticate.

For example, a condition can restrict the accepted repository:

```text
assertion.repository == "organization/repository"
```

# 🗁 Google Cloud Service Account Impersonation

A federated principal can be granted permission to impersonate a dedicated service account.

Example:

```bash
gcloud iam service-accounts add-iam-policy-binding \
  deployment@<project-id>.iam.gserviceaccount.com \
  --project=<project-id> \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/<project-number>/locations/global/workloadIdentityPools/github-pool/attribute.repository/organization/repository"
```

The service account should have only the permissions needed for the workload.

Federated identity trust and service account permissions are separate authorization decisions.

# 🗁 Federation in Multi-Cloud Environments

Organizations may operate workloads across AWS, Azure, and Google Cloud.

Federation can establish trusted identity relationships between these environments.

Example:

```text
Enterprise Identity Provider
          |
          +-- AWS
          |
          +-- Azure
          |
          +-- Google Cloud
          |
          +-- Kubernetes
          |
          +-- SaaS Applications
```

A centralized identity provider can authenticate users and workloads while each cloud provider maintains its own authorization policies.

Multi-cloud federation requires careful management of:

* Issuer trust.
* Audience values.
* Subject mapping.
* Role assignments.
* Token lifetimes.
* Signing keys.
* Access logging.
* Identity lifecycle.
* Emergency revocation.

# 🗁 Federation and Single Sign-On

Federation is a common technical foundation for Single Sign-On.

A user authenticates with a trusted identity provider and can then access multiple applications without repeatedly entering credentials.

However:

* Federation establishes identity trust.
* SSO provides a user authentication experience across applications.
* Authorization determines what the user can do in each application.

Federation can exist without a complete SSO experience, and SSO does not automatically grant access to every application.

# 🗁 Federation and Identity Provisioning

Authentication federation and identity provisioning solve different problems.

| Capability | Purpose |
|---|---|
| Federation | Establishes trust for authentication |
| SSO | Allows access to multiple applications through a shared authentication experience |
| Provisioning | Creates, updates, or disables accounts in connected systems |
| SCIM | Standard protocol for automated identity provisioning |
| Authorization | Determines permitted operations |

For example, an employee can authenticate through a federated identity provider while SCIM provisions the corresponding application account and group memberships.

# 🗁 Federation Security Risks

Federation introduces trust relationships that must be protected.

Common risks include:

* Trusting an unapproved issuer.
* Accepting tokens with an incorrect audience.
* Overly broad subject conditions.
* Weak signature validation.
* Incorrect claim mapping.
* Long-lived tokens.
* Compromised identity provider.
* Stolen signing keys.
* Misconfigured clock synchronization.
* Insecure token storage.
* Excessive permissions assigned to federated principals.

# 🗁 Token Validation Best Practices

A relying party should validate:

* Signature using trusted keys.
* Issuer.
* Audience.
* Subject.
* Expiration.
* Not-before time.
* Issued-at time where relevant.
* Allowed signing algorithm.
* Required claims.
* Nonce where applicable to the OIDC flow.
* Authentication context when required.

Use maintained protocol libraries and provider SDKs rather than implementing token validation manually.

# 🗁 Signing Key Rotation

Federation providers periodically rotate signing keys.

Relying parties should retrieve and cache trusted public keys through supported metadata or JWKS endpoints.

A secure implementation should:

1. Discover the trusted issuer metadata.
2. Retrieve its published signing keys.
3. Cache keys appropriately.
4. Select the key matching the token's key identifier.
5. Support legitimate key rotation.
6. Reject unknown or invalid signing keys.
7. Refresh key material according to provider guidance.

Do not permanently pin a single signing key if the provider supports rotation.

# 🗁 Federation and MFA

Federated authentication can centralize multi-factor authentication requirements.

An identity provider may require:

* Password plus authenticator.
* FIDO2 security key.
* Passkey.
* Certificate-based authentication.
* Device-bound authentication.
* Risk-based authentication.

The relying party may also require specific authentication context or assurance claims.

A federated login does not automatically mean that every required MFA or authentication-strength condition has been satisfied.

# 🗁 Federation Monitoring

Monitor federation-related events such as:

* Successful authentication.
* Failed authentication.
* Token issuance.
* Token exchange.
* Role assumption.
* Federated session creation.
* Trust policy changes.
* Provider configuration changes.
* Signing key rotation.
* Failed claim validation.
* Unusual workload authentication.

Relevant services include:

| Platform | Monitoring Services |
|---|---|
| AWS | CloudTrail, IAM, IAM Identity Center |
| Azure | Microsoft Entra sign-in logs, audit logs |
| Google Cloud | Cloud Audit Logs, IAM |
| Kubernetes | API server audit logs and identity integration logs |

# 🗁 Federation Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| User cannot sign in | IdP authentication failure | Inspect identity provider logs |
| SAML response rejected | Invalid signature or assertion conditions | Verify certificate, issuer, audience, and timestamps |
| OIDC login fails | Incorrect redirect URI or client configuration | Verify client and provider settings |
| Token rejected | Incorrect issuer | Compare `iss` with trusted issuer |
| Token rejected | Incorrect audience | Verify `aud` matches the expected application |
| Role assumption fails | Trust policy does not match token claims | Inspect issuer, subject, audience, and trust conditions |
| AWS workload federation fails | Incorrect OIDC provider or role trust policy | Verify provider configuration and `AssumeRoleWithWebIdentity` permissions |
| Azure workload login fails | Federated credential subject mismatch | Compare credential subject with actual token claims |
| Google Cloud federation fails | Attribute mapping or condition mismatch | Inspect pool, provider, mappings, and conditions |
| Signature validation fails | Unknown or rotated signing key | Refresh trusted key metadata and verify issuer |
| User authenticates but cannot access resources | Missing application or cloud authorization | Review role assignments and resource permissions |
| Group membership is incorrect | Provisioning or claim mapping issue | Inspect directory membership and attribute mapping |

# 🗁 Practical Lab: Inspect an OIDC Token

**Objective**

Understand the structure and claims of an OIDC token.

Tasks:

1. Obtain a test token from a trusted development identity provider.
2. Inspect its header and payload using a local JWT inspection tool.
3. Identify the issuer.
4. Identify the subject.
5. Identify the audience.
6. Inspect expiration and issued-at values.
7. Identify available identity claims.
8. Verify the signature using the provider's trusted public keys.

Expected result:

You can explain the token's identity claims and the validation required before accepting it.

Do not publish real access tokens, ID tokens, or refresh tokens in logs, repositories, or screenshots.

# 🗁 Practical Lab: AWS OIDC Workload Federation

**Objective**

Configure a CI/CD workload to assume an AWS role through OIDC.

Tasks:

1. Create or identify an AWS OIDC provider.
2. Create a narrowly scoped IAM deployment policy.
3. Create a role with an OIDC trust policy.
4. Restrict the audience.
5. Restrict the subject to the intended repository and branch.
6. Configure the CI/CD workflow to request an OIDC token.
7. Obtain temporary role credentials.
8. Verify the assumed role identity.
9. Test an allowed deployment operation.
10. Test a prohibited operation.
11. Inspect CloudTrail events.

Expected result:

The pipeline accesses AWS through temporary credentials without storing long-lived AWS access keys.

# 🗁 Practical Lab: Google Cloud Workload Identity Federation

**Objective**

Allow a trusted external workload to access a Google Cloud resource.

Tasks:

1. Create a workload identity pool.
2. Configure an OIDC provider.
3. Define attribute mappings.
4. Add an attribute condition.
5. Create a dedicated service account.
6. Grant the service account only the required resource permissions.
7. Allow the federated principal to impersonate the service account.
8. Configure the external workload.
9. Obtain temporary credentials.
10. Verify access to the intended resource.
11. Test access to an unauthorized resource.

Expected result:

An external workload accesses Google Cloud without a downloaded service account key file.

# 🗁 Federation Best Practices

* Use established standards such as SAML 2.0 and OIDC.
* Prefer OIDC for modern application and workload integrations when appropriate.
* Use Authorization Code Flow with PKCE for public OIDC clients.
* Validate issuer, audience, subject, signature, and timestamps.
* Restrict federation trust to specific identities and workloads.
* Avoid broad wildcard subject conditions.
* Use short-lived tokens and credentials.
* Rotate and validate signing keys correctly.
* Use dedicated cloud roles or service identities.
* Apply least privilege to federated principals.
* Require appropriate MFA for workforce identities.
* Protect refresh tokens and application sessions.
* Monitor federation and token-exchange activity.
* Review trust relationships regularly.
* Remove obsolete identity providers and credentials.
* Use maintained protocol libraries and SDKs.
* Separate authentication from authorization.
* Test both successful and rejected authentication scenarios.

# 🗁 Federation Implementation Checklist

* [ ] Identify the identity provider.
* [ ] Identify the relying party or service provider.
* [ ] Select an appropriate federation protocol.
* [ ] Configure the issuer and trust relationship.
* [ ] Configure the expected audience.
* [ ] Define subject and claim restrictions.
* [ ] Configure trusted signing keys or certificates.
* [ ] Validate signatures and token timestamps.
* [ ] Configure identity-to-principal mapping.
* [ ] Assign appropriate authorization roles.
* [ ] Use temporary credentials where supported.
* [ ] Configure MFA requirements where appropriate.
* [ ] Enable authentication and federation auditing.
* [ ] Test invalid issuer and audience scenarios.
* [ ] Test expired and invalid tokens.
* [ ] Document key rotation and trust revocation procedures.
* [ ] Review federation configuration periodically.

# 🗁 Knowledge Check

1. What is Federated Identity?
2. What problem does identity federation solve?
3. What is the difference between an Identity Provider and a Service Provider?
4. What is a relying party?
5. How does federation differ from authentication?
6. What is SAML 2.0?
7. What is OpenID Connect?
8. Why is OAuth 2.0 not itself an authentication protocol?
9. What is the purpose of an ID token?
10. What is the purpose of an access token?
11. Why must a relying party validate the issuer?
12. What is the audience claim?
13. What is the subject claim?
14. Why is JWT decoding not sufficient for token validation?
15. What is Workload Identity Federation?
16. Why is workload federation preferable to long-lived static credentials?
17. How does AWS IAM use OIDC federation?
18. What are federated identity credentials in Microsoft Entra ID?
19. What is a Google Cloud Workload Identity Pool?
20. Why are attribute mappings important?
21. How does federation support multi-cloud access?
22. What is the difference between federation and provisioning?
23. Why should federation trust conditions be narrowly scoped?
24. How should a relying party handle signing key rotation?
25. How can federation activity be monitored and audited?

# 🗁 Summary

Federated Identity establishes trust between independent identity domains so that users and workloads can authenticate through a trusted identity provider and access approved external services.

SAML 2.0 and OpenID Connect are important federation standards, while OAuth 2.0 provides delegated authorization capabilities.

AWS IAM, Microsoft Entra ID, and Google Cloud provide federation mechanisms for workforce and workload identities.

Secure federation requires strict issuer, audience, subject, signature, and claim validation, combined with least-privilege authorization, short-lived credentials, monitoring, and regular trust reviews.
