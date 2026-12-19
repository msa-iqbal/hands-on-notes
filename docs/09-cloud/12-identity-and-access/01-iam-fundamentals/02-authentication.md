# Authentication

Authentication is the process of verifying the identity of a person, application, device, or workload before granting access to a system.

It answers one fundamental question:

**Who or what is requesting access?**

In cloud environments, authentication protects management consoles, APIs, databases, virtual machines, applications, and other resources.

For example, when a developer signs in to a cloud provider's management console, the identity system verifies the developer's credentials before establishing an authenticated session.

Authentication is a foundational component of Identity and Access Management (IAM).

# 🗁 Authentication vs Authorization

Authentication and authorization are closely related but perform different functions.

| Authentication | Authorization |
|---|---|
| Verifies identity | Determines permitted actions |
| Uses credentials and authentication factors | Uses permissions, roles, and policies |
| Establishes an authenticated identity or session | Evaluates access to a resource |
| Answers who you are | Answers what you can do |
| Example: Verify a developer's login | Example: Allow the developer to deploy an application |

A successful authentication does not automatically grant permission to every resource.

# 🗁 Authentication Architecture

A typical authentication process involves an identity, authentication mechanism, identity provider, and application or service.

```mermaid
flowchart TD
    User[User or Workload]
    Request[Authentication Request]
    Credential[Credentials or Authentication Factors]
    IdP[Identity Provider]
    Verify{Identity Verified?}
    Token[Issue Authentication Token or Session]
    Application[Application or Cloud Service]
    Deny[Reject Authentication]

    User --> Request
    Request --> Credential
    Credential --> IdP
    IdP --> Verify
    Verify -->|Yes| Token
    Verify -->|No| Deny
    Token --> Application
```

The identity provider validates the authentication evidence and establishes an authenticated identity or session according to its configuration.

# 🗁 Authentication Factors

Authentication factors are categories of evidence used to verify an identity.

The traditional model defines three primary categories.

# 🗁 Something You Know

This factor is based on information known by the user.

Examples:

* Password.
* PIN.
* Passphrase.
* Security answer.

Passwords are widely used but can be exposed through phishing, credential stuffing, malware, weak storage, or reuse across services.

Recommended practices include:

* Use unique passwords.
* Prefer long passphrases.
* Store passwords in a reputable password manager.
* Avoid password reuse.
* Protect password reset mechanisms.
* Monitor suspicious authentication attempts.

# 🗁 Something You Have

This factor relies on possession of a physical or logical object.

Examples:

* Hardware security key.
* Authenticator application.
* Smart card.
* Registered mobile device.
* Client certificate.
* Hardware security token.

A possession factor can provide additional protection even if a password is compromised.

# 🗁 Something You Are

This factor relies on biometric characteristics.

Examples:

* Fingerprint.
* Facial recognition.
* Iris recognition.
* Voice recognition.

Biometric authentication is commonly used to unlock devices or approve authentication locally.

Biometric systems require careful handling of biometric templates and device security.

# 🗁 Multi-Factor Authentication

Multi-Factor Authentication (MFA) requires evidence from at least two different authentication factor categories.

Example:

1. Enter a password.
2. Verify possession of a registered security key.

Another example:

1. Enter a password.
2. Approve a challenge using a registered authenticator application.

Using two passwords does not constitute MFA because both are knowledge factors.

MFA reduces the risk of unauthorized access when one authentication factor is compromised.

# 🗁 MFA Authentication Flow

```mermaid
sequenceDiagram
    actor User
    participant IdP as Identity Provider
    participant MFA as MFA Service
    participant App as Application

    User->>IdP: Submit username and password
    IdP->>IdP: Validate credentials
    IdP->>MFA: Request additional verification
    MFA->>User: Request second factor
    User->>MFA: Submit security key or authenticator proof
    MFA->>MFA: Verify second factor
    MFA-->>IdP: Authentication successful
    IdP-->>App: Establish authenticated session
```

# 🗁 Types of MFA Methods

| Method | Description | Security Characteristics |
|---|---|---|
| SMS OTP | Code delivered through text message | Vulnerable to SIM swapping and interception |
| Email OTP | Code delivered through email | Depends on the security of the email account |
| Authenticator app | Time-based or challenge-based code | Stronger than password-only authentication |
| Push notification | Approval request sent to a registered device | Number matching and contextual details improve protection |
| Hardware security key | Physical cryptographic authentication device | Phishing-resistant when properly configured |
| Passkey | Public-key credential used for authentication | Phishing-resistant when correctly implemented |
| Smart card | Certificate-based authentication device | Supports strong enterprise authentication |

Phishing-resistant authentication methods, particularly FIDO2 security keys and passkeys, are preferable for privileged accounts.

# 🗁 Password-Based Authentication

Password-based authentication verifies a user through a username or account identifier and a password.

A simplified flow:

```mermaid
flowchart TD
    User[User]
    Login[Submit Username and Password]
    Lookup[Retrieve Account Record]
    Verify[Verify Password Hash]
    Result{Valid Credentials?}
    Session[Create Authenticated Session]
    Reject[Reject Login]

    User --> Login
    Login --> Lookup
    Lookup --> Verify
    Verify --> Result
    Result -->|Yes| Session
    Result -->|No| Reject
```

Secure systems should never store plaintext passwords.

Instead, passwords should be processed using an appropriate password-hashing algorithm with unique salts and suitable work factors.

Common password-hashing algorithms include:

* Argon2id.
* bcrypt.
* scrypt.
* PBKDF2.

Fast general-purpose hashes such as SHA-256 alone are not suitable password-storage mechanisms.

# 🗁 One-Time Passwords

A One-Time Password (OTP) is a temporary code used for authentication or verification.

OTP systems commonly use:

* Time-Based One-Time Password (TOTP).
* HMAC-Based One-Time Password (HOTP).
* SMS-delivered codes.
* Email-delivered codes.

# 🗁 TOTP

TOTP generates a temporary authentication code using a shared secret and the current time.

Authenticator applications commonly implement TOTP.

The code changes after a configured time interval.

```mermaid
flowchart TD
    Secret[Shared Secret]
    Time[Current Time]
    HMAC[HMAC Calculation]
    Generate[Generate Temporary Code]
    User[Authenticator Application]
    Verify[Server Validates Code]

    Secret --> HMAC
    Time --> HMAC
    HMAC --> Generate
    Generate --> User
    User --> Verify
```

TOTP is useful for MFA but is not inherently phishing-resistant because a user can be tricked into entering a valid code into a fraudulent website.

# 🗁 HOTP

HOTP generates one-time codes using a shared secret and an incrementing counter.

Unlike TOTP, its generation depends on a counter rather than the current time.

The verifier must maintain counter synchronization.

# 🗁 Certificate-Based Authentication

Certificate-based authentication uses digital certificates to establish identity.

Certificates bind an identity to a public key and are commonly issued by a Certificate Authority (CA).

The authentication system verifies the certificate chain, validity period, intended usage, and associated cryptographic proof.

Common applications include:

* Mutual TLS.
* Enterprise device authentication.
* Service-to-service authentication.
* Smart card authentication.
* API client authentication.

# 🗁 Public Key Authentication

Public-key authentication uses a cryptographic key pair:

* Public key.
* Private key.

The private key remains protected by its owner, while the public key can be distributed to verification systems.

A simplified authentication process:

1. The server or identity provider sends a challenge.
2. The client signs the challenge using its private key.
3. The verifier validates the signature using the corresponding public key.
4. Successful verification establishes proof of possession.

Private keys must be protected against unauthorized access and extraction.

# 🗁 Token-Based Authentication

Token-based authentication uses digitally represented tokens to establish or communicate authentication state.

Tokens are commonly used in modern web applications, APIs, and cloud workloads.

Examples include:

* JSON Web Tokens (JWT).
* OAuth access tokens.
* OpenID Connect ID tokens.
* SAML assertions.
* Cloud-provider-issued temporary credentials.

A token may contain claims such as:

* Issuer.
* Subject.
* Audience.
* Expiration.
* Issued-at time.
* Authentication information.
* Authorization scopes or other claims, depending on token type.

Not all tokens serve the same purpose.

# 🗁 Access Tokens

An access token represents authorization to access a protected API or resource.

An API validates the token and determines whether the requested operation is permitted.

Access tokens may be opaque or structured.

A JWT is one possible access-token format, but not all access tokens are JWTs.

# 🗁 ID Tokens

An ID token is defined by OpenID Connect.

It communicates authentication information about the authenticated user to the client application.

An ID token commonly contains:

* Issuer.
* Subject.
* Audience.
* Expiration.
* Issued-at time.
* Authentication-related claims.

An ID token is not a substitute for an API access token.

# 🗁 Refresh Tokens

A refresh token is used by an authorized client to obtain new access tokens from an authorization server.

Refresh tokens typically have longer lifetimes than access tokens and require secure storage.

Security controls may include:

* Rotation.
* Reuse detection.
* Revocation.
* Client binding where supported.
* Restricted scopes.
* Secure storage.

# 🗁 Token Types Comparison

| Token | Purpose | Typical Consumer |
|---|---|---|
| Access token | Authorize API access | Resource server or API |
| ID token | Communicate authentication claims | OIDC client |
| Refresh token | Obtain new access tokens | Authorization server |
| SAML assertion | Communicate authentication and authorization-related statements | SAML service provider |
| Temporary cloud credentials | Provide time-limited cloud access | Cloud service or SDK |

# 🗁 JSON Web Token

A JSON Web Token (JWT) is a compact token format commonly used to represent claims.

A JWT typically consists of three Base64URL-encoded parts:

1. Header.
2. Payload.
3. Signature.

The structure is:

```text
header.payload.signature
```

Example decoded JWT header:

```json
{
  "alg": "RS256",
  "typ": "JWT"
}
```

Example decoded payload:

```json
{
  "iss": "https://identity.example.com",
  "sub": "user-123",
  "aud": "application-api",
  "iat": 1796100000,
  "exp": 1796103600
}
```

The example represents an illustrative token payload.

Important JWT security considerations:

* Validate the signature.
* Validate the issuer.
* Validate the audience.
* Validate expiration.
* Restrict accepted algorithms.
* Validate required claims.
* Avoid placing secrets in the payload.
* Protect signing keys.
* Prevent token leakage.

Base64URL encoding is not encryption. Anyone holding an ordinary signed JWT can generally decode its header and payload.

# 🗁 Session-Based Authentication

Session-based authentication maintains authentication state through a server-managed session.

A typical process:

1. User submits credentials.
2. Server verifies credentials.
3. Server creates a session.
4. Server sends a session identifier to the client.
5. Client includes the session identifier in subsequent requests.
6. Server validates the session identifier.

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Server

    User->>Browser: Submit credentials
    Browser->>Server: Login request
    Server->>Server: Verify credentials
    Server->>Server: Create session
    Server-->>Browser: Set secure session cookie
    Browser-->>User: Authenticated
    Browser->>Server: Request with session cookie
    Server->>Server: Validate session
    Server-->>Browser: Return authorized response
```

Session security controls include:

* Secure cookies.
* HttpOnly cookies.
* Appropriate SameSite settings.
* Session expiration.
* Session rotation after authentication.
* Session invalidation after logout.
* Protection against session fixation.
* Protection against cross-site request forgery where applicable.

# 🗁 Stateless Authentication

Stateless authentication does not require the application to maintain an individual server-side session record for every authenticated client.

A signed token may carry authentication claims that the receiving service validates.

Advantages:

* Easier horizontal scaling in some architectures.
* Reduced dependence on centralized session storage.
* Convenient API integration.

Limitations:

* Immediate revocation can be difficult without additional mechanisms.
* Tokens may remain usable until expiration.
* Token validation and signing-key management require careful implementation.
* Large tokens increase request overhead.

Stateless authentication does not eliminate the need for authorization checks.

# 🗁 Session-Based vs Token-Based Authentication

| Feature | Session-Based | Token-Based |
|---|---|---|
| Authentication state | Commonly stored server-side | Represented by token |
| Client storage | Session cookie | Token storage mechanism |
| Revocation | Server can invalidate session | Depends on token design and revocation mechanisms |
| Scaling | Often needs shared session storage | Can support distributed validation |
| Common usage | Traditional web applications | APIs, distributed services, mobile applications |
| Security concern | Session theft and fixation | Token theft and replay |

The correct choice depends on application architecture, security requirements, and operational capabilities.

# 🗁 Single Sign-On Authentication

Single Sign-On (SSO) allows a user to authenticate through a central identity provider and access multiple integrated applications without separately entering credentials for every application.

SSO commonly uses:

* OpenID Connect.
* SAML 2.0.
* Enterprise identity federation.

SSO improves user experience and centralized identity governance.

However, SSO does not automatically grant authorization inside every connected application. Each application must still enforce its own access permissions.

# 🗁 Federated Authentication

Federated authentication allows an application or service to trust authentication performed by an external identity provider.

For example, an organization may use its workforce identity provider to authenticate employees accessing cloud resources.

Common federation protocols include:

* OpenID Connect.
* SAML 2.0.

Federation requires trust configuration and validation of issuer, audience, subject, signing keys, and relevant claims.

# 🗁 OpenID Connect

OpenID Connect (OIDC) is an authentication layer built on top of OAuth 2.0.

It enables clients to authenticate users and receive identity information through ID tokens.

OIDC commonly uses:

* Authorization Code Flow.
* PKCE.
* ID tokens.
* UserInfo endpoint.
* Discovery metadata.
* JSON Web Key Sets.

For browser-based and mobile applications, Authorization Code Flow with PKCE is generally preferred.

# 🗁 OAuth 2.0

OAuth 2.0 is an authorization framework that allows clients to obtain limited access to protected resources.

It is not, by itself, an authentication protocol.

Important OAuth 2.0 concepts include:

* Resource owner.
* Client.
* Authorization server.
* Resource server.
* Access token.
* Scope.
* Grant type.

OpenID Connect builds authentication functionality on top of OAuth 2.0.

# 🗁 SAML 2.0

Security Assertion Markup Language (SAML) 2.0 is an XML-based standard commonly used for enterprise identity federation and web SSO.

Its main participants include:

* Identity Provider (IdP).
* Service Provider (SP).
* SAML assertion.
* Authentication request.
* Authentication response.

SAML assertions must be validated for signature, issuer, audience, time conditions, and other relevant security requirements.

# 🗁 Authentication Protocol Comparison

| Protocol | Primary Purpose | Common Use |
|---|---|---|
| OAuth 2.0 | Authorization | API access delegation |
| OpenID Connect | Authentication | Modern application login |
| SAML 2.0 | Identity federation and SSO | Enterprise application integration |
| Kerberos | Network authentication | Enterprise domain environments |
| LDAP | Directory access protocol | Querying and managing directory information |
| Mutual TLS | Certificate-based client and server authentication | Service-to-service communication |

LDAP is primarily a directory access protocol, not a modern federated authentication protocol by itself.

# 🗁 Passwordless Authentication

Passwordless authentication allows users to authenticate without entering a traditional password.

Common approaches include:

* Passkeys.
* FIDO2 security keys.
* Platform authenticators.
* Certificate-based authentication.
* Secure device-bound credentials.

Passwordless authentication can reduce risks associated with password reuse, phishing, and credential stuffing.

# 🗁 FIDO2 and WebAuthn

FIDO2 is a passwordless authentication standard family based on public-key cryptography.

Its main components include:

* WebAuthn.
* CTAP.

WebAuthn enables web applications to register and authenticate public-key credentials through supported browsers and authenticators.

A simplified registration process:

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Server
    participant Authenticator

    User->>Browser: Register security credential
    Browser->>Server: Request registration challenge
    Server-->>Browser: Registration challenge
    Browser->>Authenticator: Create credential
    Authenticator-->>Browser: Public key and attestation data
    Browser->>Server: Submit registration response
    Server->>Server: Validate and store public key
```

During authentication, the authenticator signs a server-provided challenge using the private key associated with the registered credential.

# 🗁 Conditional Access

Conditional access evaluates contextual information before permitting access.

Possible conditions include:

* User identity.
* Group membership.
* Device compliance.
* Authentication strength.
* Geographic location.
* Network characteristics.
* Application sensitivity.
* Risk signals.
* Session context.

Example policy:

Allow access to a sensitive administration application only when:

* The user belongs to the approved administrator group.
* MFA requirements are satisfied.
* The device meets organizational security requirements.
* The authentication risk is acceptable.

Conditional access policies are provider-specific and should be designed to avoid unintended lockouts.

# 🗁 Risk-Based Authentication

Risk-based authentication evaluates signals to determine whether an authentication request is suspicious.

Signals may include:

* Unusual login location.
* Impossible travel.
* Unrecognized device.
* Suspicious IP address.
* Repeated failed login attempts.
* Anomalous authentication behavior.
* Previously compromised credentials.

A system may respond by requesting additional verification, restricting the session, or denying authentication.

# 🗁 Authentication in Cloud Providers

# 🗁 AWS Authentication

AWS supports several authentication mechanisms.

Important options include:

* IAM user credentials.
* IAM Identity Center.
* Federated access.
* IAM roles.
* Temporary security credentials.
* AWS STS.
* MFA.
* Workload identity mechanisms.

For human access, centralized federation and temporary role-based credentials are generally preferable to distributing long-lived access keys.

Example: inspect the current AWS identity.

```bash
aws sts get-caller-identity
```

Example: obtain temporary credentials by assuming an authorized role.

```bash
aws sts assume-role \
  --role-arn <role-arn> \
  --role-session-name <session-name>
```

The caller must already have permission to assume the role, and the target role must trust the caller.

# 🗁 Microsoft Azure Authentication

Microsoft Entra ID provides identity and authentication capabilities for Azure and integrated applications.

Common mechanisms include:

* Password authentication.
* MFA.
* Passkeys and security keys.
* Conditional Access.
* Federated authentication.
* Managed identities.
* Service principals.
* OAuth 2.0 and OpenID Connect.

Example: sign in using Azure CLI.

```bash
az login
```

Inspect the current account context:

```bash
az account show
```

List available subscriptions:

```bash
az account list --output table
```

For applications hosted on supported Azure services, managed identities can provide access to Azure resources without requiring developers to manage application passwords or long-lived secrets.

# 🗁 Google Cloud Authentication

Google Cloud supports:

* Google user authentication.
* Cloud Identity.
* Workforce Identity Federation.
* Workload Identity Federation.
* Service account authentication.
* OAuth 2.0 access tokens.
* Application Default Credentials.

Example: authenticate with Google Cloud CLI.

```bash
gcloud auth login
```

Inspect the active account:

```bash
gcloud auth list
```

Inspect the active project:

```bash
gcloud config get-value project
```

For applications running outside Google Cloud, Workload Identity Federation can allow external workloads to obtain short-lived Google Cloud credentials without distributing long-lived service account keys.

# 🗁 Authentication Security Best Practices

**Use MFA**

Require strong MFA for privileged and sensitive accounts.

**Prefer phishing-resistant authentication**

Use FIDO2 security keys and passkeys where supported.

**Protect credentials**

Never store passwords, private keys, or access tokens in source code.

**Use short-lived credentials**

Prefer temporary credentials and short token lifetimes appropriate to the application.

**Validate tokens correctly**

Verify signatures, issuer, audience, expiration, and relevant claims.

**Secure authentication endpoints**

Apply rate limiting, monitoring, and protections against credential stuffing and brute-force attacks.

**Protect recovery mechanisms**

Secure password resets, recovery codes, and account recovery workflows.

**Manage sessions**

Use appropriate expiration, rotation, revocation, and secure cookie settings.

**Monitor authentication events**

Record successful and failed authentication attempts and investigate suspicious patterns.

**Avoid unnecessary long-lived secrets**

Use managed identities, workload identity federation, and other platform-supported credential mechanisms.

# 🗁 Common Authentication Attacks

| Attack | Description | Mitigation |
|---|---|---|
| Brute force | Repeatedly guessing credentials | Rate limiting and MFA |
| Credential stuffing | Reusing leaked username-password pairs | Unique passwords and MFA |
| Phishing | Tricking users into disclosing credentials | Phishing-resistant authentication |
| Password spraying | Trying common passwords across many accounts | Detection and authentication controls |
| Session hijacking | Stealing an authenticated session | Secure cookies and session protection |
| Token theft | Obtaining and reusing authentication tokens | Secure token storage and short lifetimes |
| SIM swapping | Taking control of a victim's phone number | Avoid SMS as the primary strong factor |
| Man-in-the-middle | Intercepting or manipulating communication | TLS and proper certificate validation |
| Replay attack | Reusing previously captured authentication data | Nonces, timestamps, and replay protection |

# 🗁 Authentication Monitoring

Authentication events should be collected and analyzed for suspicious activity.

Important events include:

* Successful login.
* Failed login.
* MFA challenge failure.
* MFA enrollment.
* Password reset.
* Account recovery.
* Token issuance.
* Token revocation.
* Session creation.
* Session termination.
* Certificate expiration.
* Privileged account authentication.

Useful monitoring metrics include:

| Metric | Purpose |
|---|---|
| Failed login rate | Detect credential attacks |
| MFA adoption | Measure strong authentication coverage |
| Privileged login activity | Monitor sensitive access |
| Unusual login locations | Identify suspicious access patterns |
| Token issuance volume | Detect abnormal authentication behavior |
| Inactive accounts | Identify unnecessary identities |
| Authentication latency | Monitor login performance |

# 🗁 Practical Lab: Implement MFA

**Objective**

Understand how MFA protects an account.

Tasks:

1. Create a test account in a supported identity provider.
2. Configure a password.
3. Register an authenticator application or security key.
4. Enable MFA.
5. Sign out.
6. Sign in again.
7. Verify that the additional factor is required.
8. Test the account recovery process.
9. Review authentication logs.
10. Document the result.

Expected result:

The account requires the configured additional authentication factor according to the identity provider's authentication policy.

# 🗁 Practical Lab: Inspect JWT Claims

**Objective**

Understand the structure and security properties of a JWT.

Use this illustrative decoded payload:

```json
{
  "iss": "https://identity.example.com",
  "sub": "user-123",
  "aud": "orders-api",
  "iat": 1796100000,
  "exp": 1796103600,
  "scope": "orders:read"
}
```

Tasks:

1. Identify the issuer.
2. Identify the subject.
3. Identify the intended audience.
4. Identify the issued-at timestamp.
5. Identify the expiration timestamp.
6. Explain the purpose of the scope.
7. Describe why the token signature must be validated.
8. Explain why the payload should not contain passwords or secrets.

Expected result:

You can identify the major JWT claims and explain the validation required before trusting a token.

# 🗁 Practical Lab: Compare Cloud Authentication

**Objective**

Compare authentication mechanisms across AWS, Azure, and Google Cloud.

Tasks:

1. Authenticate using AWS CLI.
2. Inspect the current AWS identity.
3. Authenticate using Azure CLI.
4. Inspect the active Azure account.
5. Authenticate using Google Cloud CLI.
6. Inspect the active Google Cloud account.
7. Identify the authentication mechanism used by each CLI.
8. Compare interactive authentication with workload authentication.
9. Document how temporary credentials are obtained.

Expected result:

A comparison of human authentication and workload authentication across the three cloud providers.

# 🗁 Troubleshooting Authentication

| Problem | Possible Cause | Resolution |
|---|---|---|
| Invalid credentials | Incorrect username or password | Verify account and credentials |
| MFA verification fails | Incorrect code or device clock | Check authenticator configuration and time synchronization |
| Account locked | Repeated failed login attempts | Follow the approved account recovery process |
| JWT rejected | Invalid signature or claims | Validate issuer, audience, expiration, and signing keys |
| SSO login fails | Incorrect federation configuration | Inspect identity provider and application configuration |
| Certificate authentication fails | Expired or untrusted certificate | Validate certificate chain and expiration |
| Session expires unexpectedly | Session lifetime or policy configuration | Inspect session and conditional access policies |
| Application cannot authenticate | Incorrect client configuration | Verify client registration and authentication flow |
| API returns unauthorized | Missing, expired, or invalid access token | Obtain and validate an appropriate access token |
| Workload authentication fails | Incorrect workload identity trust | Verify identity binding and federation configuration |

# 🗁 Knowledge Check

1. What is authentication?
2. How does authentication differ from authorization?
3. What are the three traditional authentication factor categories?
4. What makes authentication multi-factor?
5. Why is SMS OTP weaker than phishing-resistant authentication?
6. What is TOTP?
7. How does certificate-based authentication work?
8. What is the difference between an access token and an ID token?
9. What is the purpose of a refresh token?
10. What are the three parts of a JWT?
11. Why is Base64URL encoding not encryption?
12. What is the difference between session-based and stateless authentication?
13. What is OpenID Connect?
14. How does OAuth 2.0 differ from OpenID Connect?
15. What is SAML 2.0 commonly used for?
16. What is passwordless authentication?
17. What is FIDO2?
18. What is conditional access?
19. Why should authentication events be monitored?
20. Why are short-lived workload credentials preferable to long-lived access keys?

# 🗁 Summary

Authentication verifies the identity of users, applications, devices, and workloads before access is established.

Modern authentication uses multiple techniques, including passwords, MFA, certificates, cryptographic keys, sessions, tokens, federation, and passwordless credentials.

Secure cloud authentication depends on strong identity verification, phishing-resistant methods, proper token validation, protected sessions, short-lived credentials, and continuous monitoring.

The next document explores authorization, including permissions, access decisions, policy evaluation, and resource protection.
