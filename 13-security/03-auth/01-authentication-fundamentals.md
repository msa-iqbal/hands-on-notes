# Authentication Fundamentals

Authentication is the process of verifying the identity of a user, application, device, or service before granting access to protected functionality.

It is a foundational component of application security because systems must establish who is making a request before making identity-dependent access decisions.

Modern applications use different authentication mechanisms, including passwords, multi-factor authentication, passkeys, certificates, and federated identity providers.

Understanding authentication fundamentals helps developers design secure login systems, APIs, session management, and identity integrations.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What authentication is and why applications need it.
* The difference between identification, authentication, and authorization.
* Authentication factors and assurance levels.
* Common authentication mechanisms.
* Authentication workflows and system components.
* Identity providers and federated authentication.
* Authentication sessions and identity context.
* Common authentication attacks and defenses.
* How to design authentication for modern web applications.

# 🗁 Understanding Authentication

### 🖆 What Is Authentication?

Authentication is the process of verifying that an entity is genuinely associated with a claimed identity.

For example, when a user enters an email address and password, the application checks whether the submitted credentials correspond to an existing account.

If verification succeeds, the application establishes an authenticated identity.

```text
User claims an identity
        |
        v
Submits authentication evidence
        |
        v
Application verifies the evidence
        |
        v
Identity is authenticated
        |
        v
Application establishes an authenticated context
```

Authentication does not determine every action that the identity can perform. That responsibility belongs to authorization.

### 🖆 Why Authentication Is Important

Authentication helps applications:

* Protect private user information.
* Restrict access to sensitive functionality.
* Associate actions with identities.
* Maintain personalized user sessions.
* Support auditing and accountability.
* Enforce organization-level access policies.
* Protect administrative interfaces.
* Secure communication between services.

Without reliable authentication, an application cannot confidently associate requests with legitimate users or services.

### 🖆 Authentication in Web Applications

Consider a web application with a private dashboard.

```mermaid
flowchart TD
    A["User Opens Application"] --> B["Login Interface"]
    B --> C["Submit Credentials"]
    C --> D["Authentication Service"]
    D --> E{"Credentials Valid?"}
    E -->|No| F["Reject Authentication"]
    E -->|Yes| G["Establish Session"]
    G --> H["Access Protected Dashboard"]
```

After successful authentication, the browser may receive a session cookie or an access token, depending on the architecture.

Subsequent requests use the established authentication context.

# 🗁 Identification, Authentication, and Authorization

### 🖆 Identification

Identification is the process of claiming an identity.

Examples:

* Entering an email address.
* Providing a username.
* Presenting an employee number.
* Sending a service identity.

Identification answers:

**Which identity are you claiming?**

### 🖆 Authentication

Authentication verifies the identity claim using appropriate evidence.

Examples:

* Password verification.
* Security-key verification.
* Passkey authentication.
* Client certificate verification.
* Multi-factor authentication.

Authentication answers:

**Can you prove control of the claimed identity?**

### 🖆 Authorization

Authorization evaluates whether the authenticated identity is allowed to perform a particular action.

Examples:

* Reading a document.
* Updating a profile.
* Deleting a user.
* Managing application configuration.

Authorization answers:

**What are you permitted to do?**

### 🖆 Complete Comparison

| Concept | Purpose | Example |
|---|---|---|
| Identification | Claim an identity | Enter an email address |
| Authentication | Verify the claim | Verify a password or passkey |
| Authorization | Determine access rights | Allow or deny document deletion |

```mermaid
flowchart TD
    A["Identification"] --> B["Authentication"]
    B --> C{"Identity Verified?"}
    C -->|No| D["Reject Request"]
    C -->|Yes| E["Authorization"]
    E --> F{"Permission Granted?"}
    F -->|No| G["Deny Access"]
    F -->|Yes| H["Allow Operation"]
```

These concepts are separate security responsibilities and should be implemented independently.

# 🗁 Authentication Factors

### 🖆 Something You Know

Knowledge-based authentication uses information that the user knows.

Examples:

* Password.
* PIN.
* Passphrase.

Advantages:

* Familiar to users.
* Relatively inexpensive.
* Easy to integrate into existing systems.

Limitations:

* Can be guessed.
* Can be reused.
* Can be stolen through phishing.
* Can be exposed through data breaches.

### 🖆 Something You Have

Possession-based authentication verifies control of a physical or logical object.

Examples:

* Hardware security key.
* Authenticator device.
* Smart card.
* Client certificate with a protected private key.

Advantages:

* Adds a separate possession factor.
* Can provide strong cryptographic authentication.
* Hardware security keys can provide phishing-resistant authentication.

Limitations:

* Devices can be lost or stolen.
* Recovery procedures are necessary.
* Device enrollment and lifecycle management require care.

### 🖆 Something You Are

Inherence-based authentication uses biometric characteristics.

Examples:

* Fingerprint.
* Facial recognition.
* Iris recognition.

Biometric authentication generally requires specialized sensors and secure matching mechanisms.

Biometric information is particularly sensitive because it cannot be changed as easily as a password.

### 🖆 Multi-Factor Authentication

Multi-Factor Authentication (MFA) requires evidence from at least two independent authentication factor categories.

Example:

```text
Password
  |
  v
Knowledge Factor

Security Key
  |
  v
Possession Factor

Both Verified
  |
  v
Authentication Successful
```

Two passwords do not provide MFA because they belong to the same factor category.

### 🖆 Two-Factor Authentication

Two-Factor Authentication (2FA) is a specific form of MFA that requires exactly two factor categories.

Examples:

* Password and hardware security key.
* Password and authenticator application.
* PIN and smart card.

### 🖆 Authentication Factor Comparison

| Factor | Examples | Main security concern |
|---|---|---|
| Knowledge | Password, PIN | Guessing, phishing, reuse |
| Possession | Security key, smart card | Theft, loss, recovery |
| Inherence | Fingerprint, face | Biometric privacy and spoofing |

# 🗁 Authentication Assurance

### 🖆 Authentication Assurance

Authentication assurance describes how confidently a system can establish that an entity controls a claimed identity.

Assurance depends on multiple factors, including:

* Credential strength.
* Authentication method.
* Enrollment process.
* Resistance to phishing.
* Protection against replay.
* Session management.
* Recovery procedures.

A successful login does not necessarily mean that the authentication method provides strong assurance.

### 🖆 NIST Authentication Assurance Levels

NIST Special Publication 800-63B defines three Authentication Assurance Levels (AALs).

| Level | General meaning |
|---|---|
| AAL1 | Basic confidence in authentication |
| AAL2 | High confidence; requires two distinct authentication factors |
| AAL3 | Very high confidence; requires phishing-resistant authentication using approved cryptographic authenticators and additional security requirements |

The appropriate assurance level depends on the application's risk and the current applicable NIST requirements.

### 🖆 Selecting an Assurance Level

Examples:

| Application | Typical security consideration |
|---|---|
| Public information website | Authentication may not be necessary |
| Personal dashboard | Protect account credentials and sessions |
| Financial application | Strong authentication and transaction protection |
| Enterprise administration | Strong MFA and privileged access controls |
| Highly sensitive systems | Phishing-resistant authentication and tightly controlled recovery |

Do not select authentication methods solely based on convenience. Consider the consequences of account compromise.

# 🗁 Authentication Methods

### 🖆 Password Authentication

Password authentication verifies a secret known to the user.

Typical workflow:

1. User submits an account identifier.
2. User submits a password.
3. Server retrieves the stored password verifier.
4. Password verification is performed.
5. Server accepts or rejects the authentication attempt.

Passwords must be stored using dedicated password-hashing algorithms such as Argon2id, bcrypt, or scrypt.

### 🖆 One-Time Password Authentication

A One-Time Password (OTP) is a temporary authentication code.

Common OTP mechanisms include:

* Time-Based One-Time Password (TOTP).
* HMAC-Based One-Time Password (HOTP).

TOTP generates codes based on a shared secret and time interval.

Authenticator applications commonly support TOTP.

### 🖆 Security Key Authentication

Security keys use cryptographic operations to prove possession of a registered authenticator.

WebAuthn supports public-key-based authentication between websites and authenticators.

A properly implemented WebAuthn flow can provide strong phishing resistance through origin and relying-party binding.

### 🖆 Passkey Authentication

Passkeys are cryptographic credentials used for passwordless authentication.

They typically use a public-private key pair:

* The private key remains protected by the authenticator.
* The public key is registered with the service.
* The authenticator signs a challenge during authentication.

Passkeys can be synchronized across supported devices or bound to a particular device, depending on the implementation.

### 🖆 Certificate-Based Authentication

Certificate-based authentication uses digital certificates to establish an identity.

For example, mutual TLS allows a client and server to authenticate each other using certificates.

This approach is commonly used in enterprise networks and service-to-service communication.

### 🖆 Federated Authentication

Federated authentication allows an application to rely on an external identity provider.

For example:

```text
User
  |
  v
Web Application
  |
  v
Identity Provider
  |
  v
User Authentication
  |
  v
Identity Assertion
  |
  v
Web Application
```

Common technologies include:

* OpenID Connect.
* SAML 2.0.

OAuth 2.0 provides authorization delegation. OpenID Connect adds standardized identity authentication and identity information.

# 🗁 Authentication System Components

### 🖆 User or Subject

The user or subject is the entity attempting to authenticate.

It may represent:

* A human user.
* An application.
* A backend service.
* A device.
* An automated workload.

### 🖆 Client

The client collects authentication information and communicates with the authentication system.

Examples:

* Web browser.
* Mobile application.
* Desktop application.
* Command-line client.
* Backend service.

The client should not be trusted to independently establish the user's identity.

### 🖆 Authentication Endpoint

An authentication endpoint receives authentication requests.

Example:

```http
POST /api/auth/login
Content-Type: application/json
```

Illustrative request:

```json
{
  "email": "user@example.com",
  "password": "example-password"
}
```

The endpoint must validate the request and delegate credential verification to trusted server-side components.

### 🖆 Credential Store

A credential store maintains information required to verify identities.

Examples:

* Password hashes.
* Public keys.
* Credential identifiers.
* Certificate records.
* Account status.
* MFA enrollment information.

It should not store plaintext passwords or expose credential material to unauthorized components.

### 🖆 Authentication Service

The authentication service verifies credentials and coordinates authentication workflows.

Responsibilities may include:

* Credential verification.
* MFA challenges.
* Authentication policy enforcement.
* Account status checks.
* Session creation.
* Token issuance.
* Authentication event logging.

### 🖆 Session Manager

The session manager maintains authenticated sessions.

It may manage:

* Session identifiers.
* Session expiration.
* Session revocation.
* Session rotation.
* Concurrent sessions.
* Authentication context.

### 🖆 Identity Provider

An Identity Provider (IdP) is a trusted system that authenticates identities and provides identity information to relying applications.

It can support Single Sign-On and federated authentication.

# 🗁 Authentication Workflow

### 🖆 Basic Login Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant A as Authentication API
    participant D as Database
    participant S as Session Manager

    U->>B: Enter email and password
    B->>A: Submit credentials
    A->>D: Retrieve account and password hash
    D-->>A: Return account information
    A->>A: Verify password
    alt Valid credentials
        A->>S: Create session
        S-->>A: Session identifier
        A-->>B: Set secure session cookie
        B-->>U: Login successful
    else Invalid credentials
        A-->>B: Generic authentication failure
        B-->>U: Display error
    end
```

### 🖆 Multi-Factor Authentication Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant A as Authentication API
    participant M as MFA Service
    participant S as Session Manager

    U->>A: Submit primary credentials
    A->>A: Verify primary factor
    A->>M: Initiate MFA challenge
    M-->>U: Request additional proof
    U->>M: Submit MFA response
    M->>M: Verify additional factor
    alt MFA successful
        M-->>A: Authentication approved
        A->>S: Create authenticated session
        S-->>A: Session created
        A-->>U: Authentication successful
    else MFA failed
        M-->>A: Authentication rejected
        A-->>U: Authentication failure
    end
```

### 🖆 Authentication State

Authentication systems should explicitly manage authentication states.

Example:

```text
ANONYMOUS
    |
    v
PRIMARY_AUTHENTICATION_PENDING
    |
    v
MFA_REQUIRED
    |
    v
AUTHENTICATED
    |
    v
SESSION_EXPIRED or REVOKED
```

The application must not treat a partially completed authentication process as a fully authenticated session.

# 🗁 Identity and User Representation

### 🖆 User Identity

A user identity represents an account within an application or identity provider.

Example:

```json
{
  "id": "usr_1042",
  "email": "user@example.com",
  "displayName": "Example User",
  "status": "active"
}
```

An internal immutable identifier is generally preferable to using an email address as the permanent identity key.

Email addresses can change and may be reassigned.

### 🖆 Subject Identifier

A subject identifier uniquely identifies an authenticated entity within a defined identity system.

In federated identity systems, a subject identifier may be represented by the `sub` claim.

Applications should use a stable identifier from a trusted issuer rather than assuming that an email address is globally unique or permanently assigned.

### 🖆 Identity Claims

Claims are statements about an authenticated identity.

Examples:

* Subject identifier.
* Email address.
* Display name.
* Authentication time.
* Authentication method.
* Organization identifier.

Claims must be obtained from a trusted source and validated according to the protocol.

A claim does not automatically grant permission. Authorization policies determine how claims are used.

### 🖆 Authentication Context

Authentication context describes information about the authentication event.

Example:

```json
{
  "subject": "usr_1042",
  "authenticatedAt": "2026-12-03T06:00:00Z",
  "authenticationMethods": [
    "password",
    "security-key"
  ],
  "assuranceLevel": "high"
}
```

Applications may use authentication context to require recent or stronger authentication for sensitive operations.

# 🗁 Authentication Sessions

### 🖆 What Is an Authentication Session?

An authentication session represents an established authenticated interaction between a client and an application.

The session allows the application to recognize subsequent requests without requiring the user to repeat the entire authentication process.

Common session mechanisms include:

* Server-side sessions.
* Signed session cookies.
* Access tokens.
* Federated identity sessions.

### 🖆 Server-Side Session Authentication

In a server-side session architecture:

1. The user authenticates.
2. The server creates a session record.
3. The server sends an opaque session identifier.
4. The browser sends that identifier with subsequent requests.
5. The server validates the session and retrieves its associated identity.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Application
    participant S as Session Store

    B->>A: Request with session cookie
    A->>S: Validate session identifier
    S-->>A: Session and user identity
    A->>A: Evaluate request authorization
    A-->>B: Protected resource response
```

### 🖆 Session Security Requirements

Secure sessions should:

* Use unpredictable identifiers.
* Be transmitted over HTTPS.
* Use appropriate cookie attributes.
* Expire according to application policy.
* Rotate after authentication where appropriate.
* Support revocation.
* Avoid storing unnecessary sensitive information in client-readable state.

### 🖆 Session vs Authentication

Authentication establishes identity.

A session maintains the authenticated state across requests.

A valid session does not eliminate the need for authorization checks on protected resources.

# 🗁 Single Sign-On and Federated Identity

### 🖆 What Is Single Sign-On?

Single Sign-On (SSO) allows users to authenticate through a centralized identity system and access multiple applications without separately entering credentials into each application.

Example:

```text
                  Identity Provider
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          App A        App B       App C
```

The applications trust the identity provider according to an established federation protocol.

### 🖆 Benefits of SSO

* Centralized identity management.
* Reduced password repetition.
* Consistent authentication policies.
* Simplified account lifecycle management.
* Centralized MFA enforcement.
* Improved auditing.

### 🖆 Risks of SSO

A compromised identity provider or primary account may affect multiple connected applications.

Protect SSO infrastructure with:

* Strong authentication.
* Phishing-resistant MFA.
* Secure federation configuration.
* Strict redirect URI validation.
* Signing-key protection.
* Session monitoring.
* Account recovery controls.

### 🖆 Federated Identity Protocols

| Protocol | Primary purpose |
|---|---|
| OpenID Connect | Authentication and identity information |
| OAuth 2.0 | Delegated authorization |
| SAML 2.0 | Federated identity assertions and SSO |

Use each protocol for its intended purpose.

# 🗁 Common Authentication Attacks

### 🖆 Brute-Force Attacks

A brute-force attack repeatedly attempts to guess authentication credentials.

Defenses:

* Rate limiting.
* MFA.
* Monitoring.
* Password screening.
* Risk-based authentication controls.

### 🖆 Credential Stuffing

Credential stuffing uses previously exposed username and password combinations against other services.

Defenses:

* MFA.
* Passkeys.
* Compromised-password detection.
* Login anomaly monitoring.
* Rate limiting.
* User education.

### 🖆 Phishing

Phishing attempts to trick users into revealing authentication credentials or approving malicious authentication requests.

Defenses:

* Phishing-resistant authentication.
* Passkeys and security keys.
* Secure authentication origins.
* User awareness.
* Appropriate domain protection.

### 🖆 Replay Attacks

Replay attacks reuse previously captured authentication information.

Defenses depend on the authentication protocol and may include:

* Nonces.
* Challenge-response authentication.
* Short-lived credentials.
* Timestamp validation.
* Cryptographic channel binding where supported.
* Protocol-specific replay protection.

### 🖆 Session Hijacking

Session hijacking occurs when an attacker obtains control of a valid authenticated session.

Defenses:

* HTTPS.
* Secure cookies.
* XSS prevention.
* Session rotation.
* Session revocation.
* Secure device and browser practices.

### 🖆 Account Enumeration

Account enumeration allows an attacker to discover valid account identifiers through application behavior.

Defenses:

* Generic authentication error messages.
* Consistent response behavior.
* Rate limiting.
* Monitoring unusual account discovery patterns.

# 🗁 Authentication Best Practices

### 🖆 Credential Security

* Never store plaintext passwords.
* Use established password-hashing algorithms.
* Support long passwords and passphrases.
* Avoid weak recovery mechanisms.
* Screen against compromised passwords.
* Protect MFA enrollment and recovery.
* Prefer phishing-resistant authenticators.

### 🖆 Authentication Endpoint Security

* Validate request structure.
* Use HTTPS.
* Apply rate limits.
* Avoid account enumeration.
* Protect against automated abuse.
* Use generic failure messages.
* Log relevant security events.
* Avoid logging credentials or authentication tokens.

### 🖆 Session Security

* Generate unpredictable session identifiers.
* Configure Secure, HttpOnly, and appropriate SameSite cookie attributes.
* Rotate sessions after login.
* Expire inactive sessions.
* Support session revocation.
* Reauthenticate for sensitive operations where appropriate.

### 🖆 Identity Management

* Use stable subject identifiers.
* Maintain account lifecycle controls.
* Disable or revoke inactive accounts appropriately.
* Separate user identity from application permissions.
* Validate identity-provider information.
* Protect federation configuration.

# 🗁 Practical Exercises

### 🖆 Exercise: Design an Authentication Workflow

Design a login system for a web application.

Include:

* User identification.
* Password verification.
* MFA challenge.
* Authentication result.
* Session creation.
* Logout.
* Session expiration.

Draw the workflow using Mermaid sequence diagrams.

### 🖆 Exercise: Build a Secure Login API

Implement an Express API with:

* Input validation.
* Secure password verification.
* Rate limiting.
* Generic failure messages.
* Session creation.
* Security event logging.

Use a maintained session or authentication library for production-oriented implementations.

### 🖆 Exercise: Add Passkey Authentication

Study WebAuthn and implement a registration and authentication flow.

Understand:

* Relying party.
* Authenticator.
* Challenge.
* Credential ID.
* Public key.
* Signature verification.
* Origin validation.

### 🖆 Exercise: Analyze Authentication Threats

Evaluate an authentication system against:

* Brute-force attacks.
* Credential stuffing.
* Phishing.
* Replay attacks.
* Session hijacking.
* Account enumeration.
* Weak recovery procedures.

Document the controls required to reduce each risk.

# 🗁 Key Takeaways

* Authentication verifies the identity of a user, application, device, or service.
* Identification is an identity claim; authentication verifies that claim.
* Authorization independently determines which operations are permitted.
* Authentication factors include knowledge, possession, and inherence.
* MFA combines independent factor categories.
* Passwords, OTPs, passkeys, security keys, and certificates provide different authentication mechanisms.
* Identity providers support centralized and federated authentication.
* Authentication context can help enforce stronger requirements for sensitive operations.
* Sessions maintain authenticated state across requests.
* Authentication systems must protect against brute force, credential stuffing, phishing, replay, and session hijacking.
* Secure authentication requires careful credential storage, recovery, session management, and continuous monitoring.

**The central principle:** Establish identity using trustworthy authentication evidence, maintain authenticated state securely, and never confuse successful authentication with permission to access every resource.
