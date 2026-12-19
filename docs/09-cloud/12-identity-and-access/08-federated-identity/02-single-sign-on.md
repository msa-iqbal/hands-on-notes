# Single Sign-On (SSO)

Single Sign-On (SSO) is an authentication mechanism that allows users to access multiple applications and services using one authenticated identity session.

Instead of entering credentials separately into every application, users authenticate through a centralized Identity Provider (IdP). Connected applications trust that provider and accept its authentication assertions or tokens.

SSO is widely used in:

* Enterprise application access.
* Cloud management consoles.
* SaaS platforms.
* Internal business applications.
* Developer portals.
* Multi-cloud environments.
* Corporate identity management.
* Remote workforce access.

SSO improves user experience while allowing organizations to centralize authentication policies, MFA, session management, and identity governance.

# 🗁 What Is Single Sign-On?

Single Sign-On allows a user to authenticate once and access multiple connected applications without repeatedly entering credentials.

Example:

```text
              User
                |
                v
       Identity Provider
                |
        Successful Login
                |
       +--------+--------+
       |        |        |
       v        v        v
    Cloud     Email    Developer
   Console   Platform   Portal
```

Each application establishes trust with the identity provider.

The user does not need a separate authentication process for every application, although individual applications may still require additional authorization or step-up authentication.

# 🗁 Why SSO Is Important

Without SSO, organizations may maintain separate authentication systems for every application.

This creates several problems:

* Password fatigue.
* Repeated authentication prompts.
* Increased password reuse.
* Difficult account management.
* Inconsistent MFA enforcement.
* More complicated employee offboarding.
* Higher support costs.
* Limited centralized authentication visibility.

SSO addresses these problems by centralizing authentication and providing a consistent login experience.

# 🗁 SSO Components

| Component | Description |
|---|---|
| User | Person accessing applications |
| Identity Provider (IdP) | Authenticates users and issues identity information |
| Service Provider (SP) | Application that accepts federated authentication |
| Relying Party (RP) | Application that trusts an identity provider |
| Identity Assertion | Statement describing an authenticated identity |
| Token | Credential containing identity or authorization information |
| Session | State representing an authenticated interaction |
| Federation Protocol | Standard used to exchange authentication information |
| Authentication Policy | Defines authentication requirements |
| Authorization Policy | Determines what an authenticated user can access |

# 🗁 SSO Architecture

```mermaid
flowchart TD
    User[User]
    Browser[Web Browser]
    IdP[Central Identity Provider]
    MFA[Authentication and MFA]
    Assertion[Signed Assertion or Token]
    App1[Application A]
    App2[Application B]
    App3[Application C]

    User --> Browser
    Browser --> App1
    App1 --> IdP
    IdP --> MFA
    MFA --> Assertion
    Assertion --> App1
    Browser --> App2
    App2 --> IdP
    IdP --> App2
    Browser --> App3
    App3 --> IdP
    IdP --> App3
```

The identity provider performs authentication, while each application validates the authentication result and applies its own authorization rules.

# 🗁 How SSO Works

A typical browser-based SSO process follows these steps:

1. A user opens an application.
2. The application checks whether an authenticated session exists.
3. If no valid session exists, the application redirects the user to the identity provider.
4. The identity provider authenticates the user.
5. The identity provider applies required authentication policies.
6. The identity provider issues an assertion or token.
7. The application validates the received authentication information.
8. The application creates its own session.
9. The user accesses the application.
10. The user can access other connected applications without repeating the complete login process while the relevant sessions remain valid.

# 🗁 SSO Authentication Flow

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant AppA as Application A
    participant IdP as Identity Provider
    participant AppB as Application B

    User->>Browser: Open Application A
    Browser->>AppA: Request protected resource
    AppA->>Browser: Redirect to IdP
    Browser->>IdP: Authentication request
    IdP->>User: Request credentials and MFA
    User->>IdP: Complete authentication
    IdP->>Browser: Return authentication response
    Browser->>AppA: Submit assertion or code
    AppA->>AppA: Validate response and create session
    AppA->>Browser: Display application

    User->>Browser: Open Application B
    Browser->>AppB: Request protected resource
    AppB->>Browser: Redirect to IdP
    Browser->>IdP: Check existing IdP session
    IdP->>Browser: Return authentication response
    Browser->>AppB: Submit authentication response
    AppB->>AppB: Validate and create session
    AppB->>Browser: Display application
```

The second application may reuse the existing identity provider session, avoiding another credential prompt.

# 🗁 SSO vs Federation

SSO and identity federation are related but different concepts.

| Feature | Single Sign-On | Identity Federation |
|---|---|---|
| Primary purpose | Simplifies access to multiple applications | Establishes trust between identity domains |
| Main focus | Authentication experience | Cross-domain identity trust |
| Identity provider | Commonly centralized | May be external or organizational |
| Protocols | SAML, OIDC | SAML, OIDC, and other federation mechanisms |
| User experience | One login across applications | May enable SSO across organizations |
| Authorization | Application-specific | Application or resource-specific |

Federation is often the technical foundation that enables SSO across separate applications and organizations.

# 🗁 SSO vs Password Manager

SSO should not be confused with a password manager.

| Feature | SSO | Password Manager |
|---|---|---|
| Authentication | Central identity provider | Stored credentials used for individual services |
| Application integration | Requires supported trust or integration | Often works with ordinary login forms |
| Credential handling | Applications receive trusted identity information | Credentials are retrieved and submitted |
| Session management | Uses identity and application sessions | Usually relies on each application's session |
| Central policy | Centralized authentication policies | Centralized password storage and security controls |

A password manager helps users manage credentials, while SSO provides an integrated authentication mechanism.

# 🗁 SSO Protocols

Common SSO protocols include:

| Protocol | Description | Common Usage |
|---|---|---|
| SAML 2.0 | XML-based federation protocol | Enterprise browser-based SSO |
| OpenID Connect | Authentication layer built on OAuth 2.0 | Modern web and mobile applications |
| OAuth 2.0 | Delegated authorization framework | API and resource access |
| Kerberos | Ticket-based network authentication | Enterprise directory environments |
| WS-Federation | Web identity federation protocol | Legacy enterprise applications |

SAML 2.0 and OpenID Connect are common choices for modern enterprise SSO.

OAuth 2.0 provides authorization capabilities; OpenID Connect adds standardized authentication and identity claims.

# 🗁 SAML-Based SSO

SAML 2.0 is commonly used for enterprise application SSO.

The identity provider issues a signed SAML assertion after authenticating the user.

The service provider validates the assertion and establishes an application session.

Important SAML concepts include:

* Identity Provider (IdP).
* Service Provider (SP).
* SAML Request.
* SAML Response.
* Assertion.
* NameID.
* Attributes.
* Entity ID.
* Assertion Consumer Service (ACS).
* Single Logout (SLO).

# 🗁 SAML Service Provider-Initiated Login

In Service Provider-Initiated SSO, the user begins by opening the application.

The application redirects the user to the identity provider with an authentication request.

```mermaid
sequenceDiagram
    actor User
    participant SP as Service Provider
    participant IdP as Identity Provider
    participant Browser

    User->>SP: Open application
    SP->>Browser: Redirect with SAML AuthnRequest
    Browser->>IdP: Submit authentication request
    IdP->>User: Authenticate
    User->>IdP: Credentials and MFA
    IdP->>Browser: Signed SAML Response
    Browser->>SP: Submit response to ACS endpoint
    SP->>SP: Validate response and assertion
    SP->>Browser: Create session
    Browser->>User: Display application
```

SP-initiated login is widely used because the user starts with the application they intend to access.

# 🗁 SAML Identity Provider-Initiated Login

In Identity Provider-Initiated SSO, the user begins at an identity provider portal.

The identity provider authenticates the user and provides an assertion to the selected application.

```mermaid
sequenceDiagram
    actor User
    participant IdP as Identity Provider
    participant Browser
    participant SP as Service Provider

    User->>IdP: Open application portal
    IdP->>User: Authenticate if necessary
    User->>IdP: Complete authentication
    User->>IdP: Select application
    IdP->>Browser: Generate SAML response
    Browser->>SP: Submit SAML response
    SP->>SP: Validate assertion
    SP->>Browser: Create application session
    Browser->>User: Display application
```

IdP-initiated SSO requires careful protection against unsolicited or replayed assertions. Where supported, SP-initiated flows with request correlation provide stronger request-binding protections.

# 🗁 OpenID Connect SSO

OpenID Connect is commonly used for modern web and mobile application SSO.

An OIDC application redirects the user to an OpenID Provider.

After authentication, the application receives an authorization code and exchanges it for tokens.

The application validates the ID token and creates its local session.

Important OIDC concepts include:

* OpenID Provider (OP).
* Relying Party (RP).
* Client ID.
* Redirect URI.
* Authorization Code.
* ID Token.
* Access Token.
* Refresh Token.
* Discovery Endpoint.
* JWKS Endpoint.
* Session Management.

# 🗁 OIDC SSO Flow

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant App as OIDC Application
    participant OP as OpenID Provider

    User->>Browser: Open application
    Browser->>App: Request protected page
    App->>Browser: Redirect to authorization endpoint
    Browser->>OP: Authorization request
    OP->>User: Authenticate
    User->>OP: Complete authentication
    OP->>Browser: Authorization code
    Browser->>App: Return authorization code
    App->>OP: Exchange code using PKCE
    OP->>App: ID token and access token
    App->>App: Validate ID token
    App->>Browser: Create application session
    Browser->>User: Display application
```

Use Authorization Code Flow with PKCE for modern public clients and browser-based applications.

# 🗁 Enterprise SSO Architecture

A centralized enterprise SSO environment can connect employees to multiple applications.

```mermaid
flowchart TD
    Employee[Employee]
    IdP[Enterprise Identity Provider]
    MFA[Central MFA and Authentication Policies]
    Apps[Enterprise Applications]
    Cloud[Cloud Platforms]
    SaaS[SaaS Applications]
    Internal[Internal Systems]

    Employee --> IdP
    IdP --> MFA
    MFA --> Apps
    MFA --> Cloud
    MFA --> SaaS
    MFA --> Internal
```

The organization centrally manages authentication while application owners maintain resource-level authorization.

# 🗁 Microsoft Entra ID SSO

Microsoft Entra ID provides enterprise SSO capabilities for cloud and on-premises applications.

Supported integration approaches include:

* SAML-based SSO.
* OpenID Connect.
* OAuth 2.0.
* Password-based SSO for supported applications.
* Integrated Windows authentication in supported environments.
* Application proxy for supported on-premises access scenarios.

Common enterprise features include:

* Conditional Access.
* Multi-factor authentication.
* Enterprise applications.
* Application registrations.
* Group assignments.
* Identity Protection.
* Sign-in logs.
* Access reviews.

# 🗁 Configure SAML SSO in Microsoft Entra ID

A typical configuration process:

1. Open the Microsoft Entra admin center.
2. Navigate to Enterprise applications.
3. Create or select an application.
4. Open Single sign-on.
5. Select SAML.
6. Configure the Identifier (Entity ID).
7. Configure the Reply URL (ACS URL).
8. Configure the sign-on URL if required.
9. Download the federation metadata or certificate information.
10. Configure the corresponding values in the service provider.
11. Map required user attributes and claims.
12. Assign test users or groups.
13. Test authentication.
14. Inspect sign-in logs.

The exact configuration depends on the application and its supported SAML integration.

# 🗁 Microsoft Entra Application Configuration

Important SAML configuration values:

| Setting | Purpose |
|---|---|
| Identifier (Entity ID) | Identifies the service provider |
| Reply URL | Receives the SAML response |
| Sign-on URL | Application login entry point |
| Logout URL | Optional application logout endpoint |
| User Attributes and Claims | Defines information sent to the application |
| Signing Certificate | Allows the service provider to validate signed responses |

Incorrect Entity ID, Reply URL, or certificate configuration commonly causes SAML authentication failures.

# 🗁 AWS SSO with IAM Identity Center

AWS IAM Identity Center provides centralized workforce access to multiple AWS accounts and supported applications.

It can integrate with an external identity provider using supported federation and provisioning configurations.

Important capabilities include:

* Centralized user access.
* Multi-account access.
* Permission sets.
* Group-based access.
* Application assignments.
* External identity provider integration.
* Centralized access management.

# 🗁 AWS IAM Identity Center Architecture

```mermaid
flowchart TD
    User[Workforce User]
    IdP[External Identity Provider]
    IdentityCenter[AWS IAM Identity Center]
    PermissionSet[Permission Set]
    AccountA[AWS Account A]
    AccountB[AWS Account B]
    AccountC[AWS Account C]

    User --> IdP
    IdP --> IdentityCenter
    IdentityCenter --> PermissionSet
    PermissionSet --> AccountA
    PermissionSet --> AccountB
    PermissionSet --> AccountC
```

Permission sets define the access granted to users or groups in assigned AWS accounts.

# 🗁 Configure AWS IAM Identity Center

A typical implementation process:

1. Enable IAM Identity Center.
2. Choose the identity source.
3. Configure the external identity provider if required.
4. Configure SAML federation metadata and certificates.
5. Configure identity provisioning where supported.
6. Synchronize or create users and groups.
7. Create permission sets.
8. Assign users or groups to AWS accounts.
9. Test access through the AWS access portal.
10. Review CloudTrail and Identity Center audit events.

Example CLI command to list configured instances:

```bash
aws sso-admin list-instances
```

List permission sets for an instance:

```bash
aws sso-admin list-permission-sets \
  --instance-arn <instance-arn>
```

# 🗁 Google Cloud Workforce Identity Federation

Google Cloud supports workforce identity federation for users authenticated by external identity providers.

Workforce identity federation allows employees to access Google Cloud using external enterprise identities.

A workforce identity pool represents a group of external workforce identities.

A provider configuration establishes trust with an external identity provider.

Access can be granted to federated principals using IAM policies.

Important concepts include:

* Workforce identity pool.
* Workforce identity provider.
* External identity provider.
* Attribute mapping.
* Attribute condition.
* Federated principal.
* IAM role binding.

# 🗁 Google Cloud Workforce Federation Architecture

```mermaid
flowchart TD
    User[Enterprise User]
    IdP[External Identity Provider]
    Pool[Workforce Identity Pool]
    Provider[Workforce Provider]
    Mapping[Attribute Mapping]
    Principal[Federated Principal]
    IAM[Google Cloud IAM]
    Resource[Cloud Resource]

    User --> IdP
    IdP --> Pool
    Pool --> Provider
    Provider --> Mapping
    Mapping --> Principal
    Principal --> IAM
    IAM --> Resource
```

Attribute mapping determines how external identity claims are represented in Google Cloud.

# 🗁 SSO Session Management

SSO relies on multiple related sessions.

Common session types include:

**Identity Provider Session**

Represents the user's authenticated session with the central identity provider.

**Application Session**

Represents the user's authenticated session within an individual application.

**Browser Session**

Represents browser-managed cookies and other session state.

**API Token Session**

Represents access through issued tokens with defined lifetimes and permissions.

These sessions have separate lifecycles.

Logging out of one application does not necessarily terminate every other application session.

# 🗁 Session Cookies

Web applications commonly maintain authenticated sessions using cookies.

Important cookie attributes include:

| Attribute | Purpose |
|---|---|
| `Secure` | Restricts transmission to secure connections |
| `HttpOnly` | Prevents JavaScript access to the cookie |
| `SameSite` | Controls cross-site cookie behavior |
| `Path` | Restricts the cookie to a URL path |
| `Domain` | Defines applicable host scope |
| `Max-Age` | Defines cookie lifetime |
| `Expires` | Defines an expiration time |

For sensitive applications, use secure session cookie configuration and appropriate CSRF protections.

# 🗁 SSO Logout

SSO logout can involve several separate operations:

* Application logout.
* Identity provider logout.
* Other connected application logout.
* Token revocation.
* Session invalidation.
* Browser cookie removal.

Two important concepts are:

**Local Logout**

Terminates the session in one application.

**Single Logout (SLO)**

Attempts to terminate sessions across participating applications and the identity provider.

SLO support and behavior vary by protocol and application.

A successful local logout does not automatically guarantee that all other sessions have ended.

# 🗁 Session Lifetime and Expiration

SSO implementations should define appropriate session lifetimes.

Important settings include:

* Identity provider session duration.
* Application session duration.
* Access token lifetime.
* Refresh token lifetime.
* Idle timeout.
* Absolute timeout.
* Reauthentication interval.
* Maximum authentication age.

Long-lived sessions improve convenience but increase the period during which a stolen session can be misused.

Session lifetime should reflect application sensitivity and organizational policy.

# 🗁 Multi-Factor Authentication with SSO

SSO centralizes authentication, making it easier to enforce MFA across connected applications.

Common MFA methods include:

* Passkeys.
* FIDO2 security keys.
* Authenticator applications.
* Hardware security tokens.
* Certificate-based authentication.
* Biometric authentication supported by the device.

MFA requirements can be applied through identity provider policies.

For sensitive applications, use step-up authentication when a user performs a high-risk operation.

# 🗁 Conditional Access

Conditional Access evaluates contextual information before granting access.

Possible conditions include:

* User identity.
* Group membership.
* Device compliance.
* Device platform.
* Network location.
* Application sensitivity.
* Sign-in risk.
* Authentication strength.
* Session risk.

Example:

```text
IF user accesses a privileged application
AND device is not compliant
THEN require additional authentication or deny access
```

Conditional Access can improve security by adapting authentication requirements to the context of each request.

# 🗁 SSO Security Risks

Centralized authentication improves consistency but also creates a high-value security target.

Common risks include:

* Compromised identity provider.
* Account takeover.
* Stolen session cookies.
* Token theft.
* Weak MFA policies.
* Misconfigured redirect URIs.
* Incorrect SAML audience.
* Unvalidated assertions.
* Insecure application sessions.
* Excessive application permissions.
* Incomplete logout behavior.
* Phishing attacks.
* Weak account recovery procedures.

A compromise of the central identity provider may affect multiple connected applications.

# 🗁 SSO Security Best Practices

* Protect the identity provider as a critical security system.
* Enforce MFA for workforce identities.
* Prefer phishing-resistant authentication for privileged access.
* Use SAML or OIDC integrations supported by the application.
* Validate all assertions and tokens.
* Use exact redirect URI allowlists.
* Protect signing keys and certificates.
* Configure secure session cookies.
* Apply appropriate session expiration.
* Use step-up authentication for sensitive operations.
* Separate authentication from application authorization.
* Monitor sign-in activity.
* Review enterprise application assignments.
* Remove access when employment or business relationships end.
* Test local logout and SSO logout behavior.
* Maintain emergency access procedures.
* Review identity provider configuration changes.

# 🗁 SSO Monitoring and Auditing

Monitor authentication and session events across the identity provider and connected applications.

Important events include:

* Successful sign-ins.
* Failed sign-ins.
* MFA challenges.
* MFA failures.
* Risky sign-ins.
* New device registrations.
* Session creation.
* Session revocation.
* Application assignments.
* SAML assertion failures.
* OIDC token exchange failures.
* Identity provider configuration changes.
* Privileged account activity.

Useful monitoring platforms include:

| Platform | Monitoring Capability |
|---|---|
| Microsoft Entra ID | Sign-in logs and audit logs |
| AWS IAM Identity Center | Identity Center and CloudTrail events |
| Google Cloud | Cloud Audit Logs |
| Okta | System Log |
| Keycloak | Authentication and administrative events |

# 🗁 SSO Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| Login redirects repeatedly | Invalid session or callback configuration | Inspect redirect URI and cookie settings |
| SAML response rejected | Invalid signature or certificate | Verify signing certificate |
| SAML audience mismatch | Incorrect Entity ID or audience | Compare SP and IdP configuration |
| Reply URL error | Incorrect ACS endpoint | Verify Reply URL |
| OIDC callback fails | Redirect URI mismatch | Register the exact callback URI |
| Invalid state error | State mismatch or lost session | Inspect state handling and browser cookies |
| Invalid nonce | Nonce mismatch or replay | Verify nonce generation and validation |
| User authenticates but application denies access | Missing application role or assignment | Review application authorization |
| SSO works for some users only | Group assignment or identity mapping issue | Review user attributes and group membership |
| Logout does not terminate other sessions | SLO unsupported or incomplete | Inspect logout configuration and session lifecycle |
| MFA is not requested | Identity provider policy does not require it | Review authentication and Conditional Access policies |
| Session expires unexpectedly | Token or cookie lifetime mismatch | Review IdP and application session settings |

# 🗁 Practical Lab: Configure SAML SSO

**Objective**

Connect a test application to an enterprise identity provider using SAML 2.0.

Tasks:

1. Create a test application.
2. Register it with a test identity provider.
3. Configure the service provider Entity ID.
4. Configure the Assertion Consumer Service URL.
5. Exchange SAML metadata.
6. Configure signing certificates.
7. Map user identity attributes.
8. Assign a test user.
9. Complete SP-initiated login.
10. Inspect the SAML response.
11. Test an invalid audience.
12. Review identity provider logs.

Expected result:

The test user authenticates through the identity provider and receives access to the application.

# 🗁 Practical Lab: Configure OIDC SSO

**Objective**

Implement an OIDC login flow in a development application.

Tasks:

1. Register an application with a test identity provider.
2. Configure the client ID.
3. Register an exact redirect URI.
4. Configure Authorization Code Flow.
5. Enable PKCE.
6. Generate and validate state.
7. Generate and validate nonce.
8. Exchange the authorization code.
9. Validate the ID token.
10. Create an application session.
11. Test an invalid redirect URI.
12. Test an expired token.

Expected result:

The application authenticates users through OIDC and validates the resulting identity information.

# 🗁 Practical Lab: Test SSO Session Behavior

**Objective**

Understand how identity provider and application sessions interact.

Tasks:

1. Sign in to a test identity provider.
2. Open Application A.
3. Open Application B.
4. Observe whether another credential prompt appears.
5. Log out from Application A.
6. Open Application B again.
7. Log out from the identity provider.
8. Test the existing application sessions.
9. Revoke or expire test sessions.
10. Document the logout behavior.

Expected result:

You can distinguish identity provider sessions, application sessions, and global logout behavior.

# 🗁 Practical Lab: Implement SSO Access Governance

**Objective**

Review how centralized authentication interacts with application authorization.

Tasks:

1. Create test users and groups.
2. Assign users to selected applications.
3. Configure role-based access inside each application.
4. Test access with different groups.
5. Remove a user from an application assignment.
6. Test the user's access again.
7. Review identity and application audit logs.
8. Document the deprovisioning behavior.

Expected result:

You understand why successful SSO authentication does not automatically grant access to every application.

# 🗁 SSO Implementation Checklist

* [ ] Identify the central identity provider.
* [ ] Identify all applications requiring SSO.
* [ ] Select SAML or OIDC for each integration.
* [ ] Register applications and configure identifiers.
* [ ] Configure redirect URIs or ACS endpoints.
* [ ] Exchange metadata and trusted signing keys.
* [ ] Configure identity attributes and claims.
* [ ] Define group and application assignments.
* [ ] Configure MFA and Conditional Access.
* [ ] Establish session and token lifetimes.
* [ ] Configure logout behavior.
* [ ] Apply secure cookie settings.
* [ ] Test successful and failed authentication.
* [ ] Test authorization separately from authentication.
* [ ] Enable sign-in and audit logging.
* [ ] Document emergency access procedures.
* [ ] Review application assignments periodically.

# 🗁 Knowledge Check

1. What is Single Sign-On?
2. What problem does SSO solve?
3. What is the role of an Identity Provider?
4. What is the difference between an IdP and an SP?
5. How does SSO use identity federation?
6. What is the difference between SSO and a password manager?
7. How does SAML-based SSO work?
8. What is an Assertion Consumer Service URL?
9. What is an Entity ID?
10. What is the difference between SP-initiated and IdP-initiated SSO?
11. How does OIDC support SSO?
12. What is the purpose of an ID token?
13. Why should modern public clients use PKCE?
14. What is the difference between an identity provider session and an application session?
15. What is Single Logout?
16. Why does local logout not necessarily terminate every application session?
17. How does MFA improve SSO security?
18. What is Conditional Access?
19. Why is the identity provider a high-value security target?
20. How does Microsoft Entra ID support SSO?
21. What is AWS IAM Identity Center?
22. How does Google Cloud Workforce Identity Federation support enterprise access?
23. Why should applications maintain their own authorization policies?
24. What should be monitored in an SSO environment?
25. How would you troubleshoot a SAML audience mismatch?

# 🗁 Summary

Single Sign-On allows users to access multiple applications through a centralized authentication experience.

SAML 2.0 and OpenID Connect are widely used to establish trust between identity providers and connected applications.

Enterprise identity platforms such as Microsoft Entra ID, AWS IAM Identity Center, and Google Cloud workforce identity federation support centralized workforce access.

A secure SSO implementation requires strong authentication, correct protocol configuration, strict token and assertion validation, secure session management, application-level authorization, and continuous monitoring.
