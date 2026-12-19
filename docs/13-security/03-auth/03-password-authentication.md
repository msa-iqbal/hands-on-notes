# Password Authentication

Password authentication is an authentication mechanism in which a user proves control of an account by providing a secret password associated with that account.

It remains one of the most widely used authentication methods in web applications, enterprise systems, APIs, and operating systems.

Although password authentication is straightforward to implement conceptually, secure implementation requires careful handling of credential enrollment, verification, account recovery, brute-force protection, and authentication sessions.

This document focuses on password-based authentication workflows and security considerations. Password storage algorithms and their implementation are covered separately in the password hashing document.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* How password authentication works.
* Account registration and login workflows.
* Password verification responsibilities.
* Password policy design.
* Secure password reset and recovery.
* Brute-force and credential-stuffing defenses.
* Password authentication in web applications and APIs.
* Common password-related vulnerabilities.
* Practical implementation considerations.

# 🗁 Understanding Password Authentication

### 🖆 What Is Password Authentication?

Password authentication verifies a user's identity by checking a submitted password against the password verifier associated with an account.

A password is a knowledge-based authentication factor because it is something the user knows.

Example:

```text
User
 |
 | Email: user@example.com
 | Password: ********
 |
 v
Authentication Endpoint
 |
 v
Credential Verification
 |
 +---- Valid ------> Authentication Successful
 |
 +---- Invalid ----> Authentication Rejected
```

The server must verify the password without exposing or retrieving a plaintext password from storage.

### 🖆 Password Authentication Components

A typical password authentication system contains:

| Component | Responsibility |
|---|---|
| User interface | Collects credentials |
| Authentication endpoint | Receives login requests |
| Account service | Retrieves account information |
| Credential verifier | Verifies the submitted password |
| Credential database | Stores password verifiers |
| Rate limiter | Restricts excessive attempts |
| Session manager | Establishes authenticated sessions |
| Security logger | Records relevant authentication events |

### 🖆 Password Authentication Lifecycle

Password authentication involves more than checking a password.

Its lifecycle includes:

1. Account enrollment.
2. Password creation.
3. Credential storage.
4. Login attempt.
5. Credential verification.
6. Authentication decision.
7. Session establishment.
8. Password changes or recovery.
9. Credential revocation or account deactivation.

```mermaid
flowchart TD
    A["Account Enrollment"] --> B["Create Password"]
    B --> C["Store Password Verifier"]
    C --> D["User Login"]
    D --> E["Verify Submitted Password"]
    E --> F{"Valid?"}
    F -->|No| G["Reject Authentication"]
    F -->|Yes| H["Establish Session"]
    H --> I["Authenticated Requests"]
    I --> J["Password Change or Recovery"]
```

# 🗁 Password Registration

### 🖆 Account Registration

Account registration establishes an account and associates an initial password with it.

A typical registration process includes:

1. Collect the required account information.
2. Validate the submitted data.
3. Verify that the account identifier is available.
4. Apply password policy requirements.
5. Store the password using a suitable password-hashing algorithm.
6. Create the account.
7. Complete any required email or identity verification.
8. Notify the user about successful registration.

### 🖆 Registration Request

Example:

```http
POST /api/auth/register
Content-Type: application/json
```

```json
{
  "name": "Example User",
  "email": "user@example.com",
  "password": "a-long-unique-passphrase"
}
```

The application should validate the request on the server, regardless of any validation performed by the frontend.

### 🖆 Registration Security

Important considerations:

* Validate email addresses and other account identifiers.
* Apply a consistent password policy.
* Avoid exposing whether sensitive accounts exist.
* Prevent automated account creation abuse.
* Use email verification where appropriate.
* Never store plaintext passwords.
* Protect registration endpoints with rate limiting and abuse controls.
* Avoid logging submitted credentials.

### 🖆 Account Verification

Email verification can help establish control over an email address.

A typical verification process:

```mermaid
sequenceDiagram
    participant U as User
    participant A as Application
    participant M as Email Service

    U->>A: Register account
    A->>A: Create pending account
    A->>M: Send verification link
    M-->>U: Verification email
    U->>A: Submit verification token
    A->>A: Validate token
    A->>A: Activate account
    A-->>U: Verification successful
```

Email verification establishes control over an email channel at a particular time. It does not independently prove a person's real-world identity.

# 🗁 Password Login Workflow

### 🖆 Standard Login Process

A standard password login workflow follows these steps:

1. The user enters an account identifier.
2. The user submits a password.
3. The server validates the request.
4. The account service retrieves the account.
5. The credential verifier checks the submitted password.
6. The authentication service evaluates account status and applicable policies.
7. The application establishes an authenticated session if verification succeeds.
8. The client receives the appropriate authentication response.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant A as Auth API
    participant D as Database
    participant S as Session Manager

    U->>B: Enter email and password
    B->>A: Submit credentials
    A->>A: Validate request
    A->>D: Retrieve account and password verifier
    D-->>A: Account information
    A->>A: Verify password
    alt Credentials valid
        A->>A: Check account status and policies
        A->>S: Create authenticated session
        S-->>A: Session identifier
        A-->>B: Set session cookie
        B-->>U: Login successful
    else Credentials invalid
        A-->>B: Generic authentication failure
        B-->>U: Login unsuccessful
    end
```

### 🖆 Account Lookup

The application identifies the account using an approved identifier, such as:

* Email address.
* Username.
* Employee ID.
* Customer account number.

An internal immutable user ID should generally be used as the account's primary identity reference.

Email addresses and usernames may change over time.

### 🖆 Password Verification

The submitted password must be verified against the stored password verifier.

Conceptually:

```text
Submitted Password
        |
        v
Password Verification Function
        |
        v
Stored Password Verifier
        |
        v
Verification Result
        |
    +---+---+
    |       |
  Valid   Invalid
    |       |
    v       v
 Continue  Reject
```

The verification function should use the same password-hashing algorithm and stored parameters used during enrollment.

Do not compare plaintext passwords or use a fast general-purpose hash such as SHA-256 as a password-storage mechanism.

Detailed algorithms and storage requirements belong to the password hashing document.

### 🖆 Account Status Verification

Valid credentials do not automatically mean that an account should be allowed to authenticate.

The application may need to check:

* Whether the account is active.
* Whether the account is suspended.
* Whether the account is disabled.
* Whether verification is required.
* Whether a security restriction applies.
* Whether additional authentication is required.

Account status checks should be performed consistently and should not expose unnecessary information to unauthenticated users.

# 🗁 Password Policy

### 🖆 Password Length

Password length is an important factor in password security.

Long passwords and passphrases generally provide more resistance to guessing than short, predictable passwords.

A practical password policy should:

* Support long passwords.
* Permit passphrases.
* Avoid unnecessarily restrictive composition rules.
* Avoid silently truncating passwords.
* Set a reasonable maximum length to prevent resource exhaustion.

For modern systems following NIST SP 800-63B guidance, passwords used as a single authentication factor should have a minimum length of 15 characters. Systems that require passwords as part of MFA may permit shorter minimums, subject to the applicable requirements.

### 🖆 Password Complexity

Traditional password policies often require combinations of:

* Uppercase letters.
* Lowercase letters.
* Numbers.
* Special characters.

However, forcing arbitrary composition rules can encourage predictable patterns.

A better approach emphasizes:

* Adequate length.
* Blocklisting common passwords.
* Blocking known compromised passwords.
* Preventing password reuse where required.
* Supporting password managers.
* Avoiding predictable password patterns.

### 🖆 Password Blocklists

A password blocklist prevents users from choosing passwords known to be weak or compromised.

Examples include:

* Common passwords.
* Frequently guessed passwords.
* Passwords exposed in known breaches.
* Context-specific passwords containing the application or username.

The application should compare passwords against an appropriately protected blocklist without exposing submitted passwords to third parties.

### 🖆 Password Expiration

Forced periodic password changes are not universally recommended as a default security practice.

Password changes should be required when:

* A password is known or suspected to be compromised.
* A user requests a change.
* An administrator or security policy requires it for a specific reason.
* An applicable regulatory or organizational requirement mandates it.

Users should not be forced to change strong passwords on an arbitrary schedule without a security justification.

### 🖆 Password Policy Comparison

| Policy | Recommendation |
|---|---|
| Minimum length | Use an appropriate length based on authentication context |
| Maximum length | Support long passwords without silent truncation |
| Complexity rules | Avoid arbitrary composition requirements |
| Common-password blocklist | Recommended |
| Compromised-password screening | Recommended |
| Password reuse prevention | Apply according to risk and policy |
| Periodic expiration | Avoid arbitrary forced rotation |
| Password managers | Support their use |
| Password visibility | Provide an optional reveal control |

# 🗁 Password Authentication Attacks

### 🖆 Brute-Force Attack

A brute-force attack attempts many possible passwords until one succeeds.

Attackers may target:

* Individual accounts.
* Administrative accounts.
* Login endpoints.
* Password reset endpoints.

Defenses:

* Rate limiting.
* Progressive delays.
* MFA.
* Monitoring.
* Compromised-password screening.
* Additional verification for suspicious activity.

Rate limits should account for multiple dimensions, including account identifiers, IP addresses, device signals, and system-wide request volume.

### 🖆 Dictionary Attack

A dictionary attack uses lists of common words, passwords, and predictable combinations.

Defenses:

* Block common and compromised passwords.
* Encourage long passphrases.
* Support password managers.
* Require additional authentication where appropriate.

### 🖆 Credential Stuffing

Credential stuffing uses previously leaked credentials against other services.

It exploits password reuse.

Defenses:

* MFA.
* Passkeys.
* Compromised-credential screening.
* Risk-based login controls.
* Anomaly detection.
* Rate limiting.
* User notifications for suspicious authentication events.

### 🖆 Password Spraying

Password spraying attempts a small number of commonly used passwords against many accounts.

Unlike brute-force attacks focused on one account, password spraying distributes attempts across multiple accounts.

Defenses:

* Monitor authentication patterns across accounts.
* Detect distributed failures.
* Apply IP and network reputation controls.
* Block weak passwords.
* Require MFA for sensitive accounts.

### 🖆 Phishing

Phishing tricks users into submitting credentials to an attacker-controlled interface.

Defenses:

* Phishing-resistant passkeys or security keys.
* User education.
* Domain protection.
* Secure authentication workflows.
* Avoiding unexpected credential requests.
* Monitoring suspicious authentication events.

### 🖆 Password Database Exposure

A compromised credential database may expose password verifiers.

Attackers may attempt offline password guessing against the exposed data.

Defenses:

* Use dedicated password-hashing algorithms.
* Use unique salts.
* Configure appropriate work factors.
* Protect database access.
* Apply least privilege.
* Monitor credential-store access.
* Plan secure credential resets following exposure.

# 🗁 Brute-Force Protection

### 🖆 Rate Limiting

Rate limiting restricts how frequently a client or account can attempt authentication.

Example policy:

```text
Authentication Policy:

- Limit repeated failures per account.
- Limit requests from suspicious sources.
- Apply progressive delays.
- Monitor distributed attempts.
- Trigger additional verification when necessary.
```

A single IP-based rate limit is insufficient because attackers can distribute requests across many addresses.

Similarly, a permanent account lockout can be abused to deny legitimate users access.

### 🖆 Progressive Delays

Progressive delays increase the waiting period after repeated failed attempts.

Example:

```text
Failed attempt 1: No delay
Failed attempt 2: Short delay
Failed attempt 3: Longer delay
Failed attempt 4: Additional verification
```

Actual thresholds should be based on application risk and operational requirements.

### 🖆 Account Lockout

Account lockout temporarily restricts authentication after suspicious activity.

Lockout policies should avoid allowing attackers to permanently lock out legitimate users.

Consider:

* Temporary restrictions.
* Recovery options.
* Additional verification.
* Monitoring.
* Administrative intervention for high-risk accounts.

### 🖆 Generic Authentication Errors

Avoid revealing whether the account identifier or password was incorrect.

Prefer:

```json
{
  "error": "Invalid email or password."
}
```

Avoid responses such as:

```text
Email address does not exist.
```

Generic messages reduce account enumeration opportunities.

The application should also consider response timing and other observable differences that could reveal account existence.

# 🗁 Password Reset and Recovery

### 🖆 Why Password Recovery Matters

Users may forget their passwords or lose access to their accounts.

Password recovery provides a controlled process for regaining account access.

However, password recovery can become an alternative attack path if its security is weaker than normal authentication.

### 🖆 Password Reset Workflow

A typical password reset process:

1. User requests a password reset.
2. Application returns a generic response.
3. Application generates a cryptographically secure reset token.
4. Application stores a protected representation of the token.
5. Application sends a reset link through a verified recovery channel.
6. User submits the token and a new password.
7. Application validates the token.
8. Application updates the password verifier.
9. Application invalidates the reset token.
10. Application revokes or reviews existing sessions according to policy.
11. Application notifies the user.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Application
    participant D as Database
    participant M as Email Service

    U->>A: Request password reset
    A->>D: Create reset token record
    A->>M: Send reset link
    M-->>U: Reset link
    U->>A: Submit reset token and new password
    A->>D: Validate token
    D-->>A: Token status
    A->>A: Validate password policy
    A->>D: Update password verifier
    A->>D: Invalidate reset token
    A->>D: Apply session revocation policy
    A-->>U: Password reset successful
```

### 🖆 Reset Token Requirements

Reset tokens should be:

* Cryptographically unpredictable.
* Sufficiently long.
* Single-use.
* Short-lived.
* Bound to the intended account.
* Protected against unauthorized access.
* Invalidated after successful use.

Store a hash or otherwise protected representation of reset tokens where practical.

Do not place passwords or sensitive account information directly in reset URLs.

### 🖆 Reset Token Validation

The server should verify:

* Token existence.
* Token validity.
* Token expiration.
* Token account association.
* Token usage status.

The application should also protect reset endpoints against brute-force attempts and automated abuse.

### 🖆 Password Reset Notifications

After a password change, notify the account owner through an established communication channel.

The notification should provide relevant information without including the new password.

For high-risk accounts, consider requiring reauthentication or additional identity verification before sensitive recovery actions.

# 🗁 Password Change

### 🖆 Authenticated Password Change

An authenticated user may change their password from account settings.

A secure process commonly requires:

1. An authenticated session.
2. Recent authentication or reauthentication.
3. The current password, where appropriate.
4. A new password.
5. Password policy validation.
6. Secure password-verifier replacement.
7. Session revocation or rotation according to policy.
8. A security notification.

### 🖆 Password Change API

Example request:

```http
POST /api/auth/change-password
Content-Type: application/json
```

```json
{
  "currentPassword": "current-passphrase",
  "newPassword": "new-unique-passphrase"
}
```

The endpoint must not trust the client to determine the authenticated user.

The user identity should come from the verified authentication context.

### 🖆 Session Handling After Password Changes

Applications should consider:

* Revoking existing sessions.
* Invalidating refresh tokens.
* Rotating the current session.
* Requiring authentication again on other devices.
* Sending a password-change notification.

The appropriate behavior depends on application risk, session architecture, and user experience requirements.

# 🗁 Password Authentication in APIs

### 🖆 Login Endpoint

A password login endpoint commonly accepts an account identifier and password.

Example:

```http
POST /api/auth/login
Content-Type: application/json
```

```json
{
  "email": "user@example.com",
  "password": "user-supplied-secret"
}
```

The API should:

* Validate request structure.
* Enforce request-size limits.
* Use HTTPS.
* Apply authentication rate limits.
* Verify credentials securely.
* Check account status.
* Apply MFA requirements.
* Establish an appropriate session or issue tokens.
* Avoid exposing internal errors.

### 🖆 Successful Login Response

For a browser-based session architecture, the server can set an appropriately configured session cookie.

Illustrative response:

```http
HTTP/1.1 200 OK
Set-Cookie: session=opaque-session-id; Path=/; HttpOnly; Secure; SameSite=Lax
Content-Type: application/json
```

```json
{
  "message": "Authentication successful",
  "user": {
    "id": "usr_1042",
    "displayName": "Example User"
  }
}
```

The session identifier must be generated securely and validated server-side.

Do not expose password verifiers or other sensitive authentication information in the response.

### 🖆 Failed Login Response

An invalid login attempt may return:

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json
```

```json
{
  "error": "Invalid email or password."
}
```

The response should avoid revealing whether an account exists.

### 🖆 Authentication and API Tokens

Some applications issue access tokens after successful password authentication.

The login process and subsequent API authentication are separate operations:

```text
Password Authentication
        |
        v
Identity Verification
        |
        v
Token Issuance
        |
        v
Subsequent API Requests
        |
        v
Token Validation
```

Token issuance must follow an appropriate protocol and security architecture.

Password authentication should not be confused with OAuth authorization or OpenID Connect federation.

# 🗁 Password Authentication Best Practices

### 🖆 Credential Handling

* Never store plaintext passwords.
* Never log submitted passwords.
* Never send passwords over unencrypted connections.
* Use dedicated password-hashing algorithms.
* Avoid hardcoded credentials.
* Protect credential database access.
* Use secure secret-management practices for application credentials.

### 🖆 Login Security

* Use HTTPS throughout authentication.
* Apply rate limiting and abuse detection.
* Return generic authentication failures.
* Screen against common and compromised passwords.
* Support MFA.
* Prefer phishing-resistant authentication for high-risk accounts.
* Monitor suspicious login activity.
* Avoid permanent lockouts that enable denial of service.

### 🖆 Recovery Security

* Use cryptographically secure reset tokens.
* Expire reset tokens.
* Make reset tokens single-use.
* Protect recovery channels.
* Notify users of credential changes.
* Review or revoke existing sessions.
* Avoid knowledge-based security questions as the sole recovery mechanism.

### 🖆 Operational Security

* Monitor unusual authentication patterns.
* Record relevant security events.
* Protect audit logs.
* Review privileged account activity.
* Establish account recovery procedures.
* Test authentication controls regularly.
* Use maintained authentication libraries and frameworks.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Registration Endpoint

Create an Express registration endpoint.

Requirements:

* Accept an email address and password.
* Validate input.
* Check account identifier availability.
* Apply password policy.
* Store a password verifier.
* Return an appropriate response.
* Prevent duplicate account creation.
* Avoid logging sensitive credentials.

### 🖆 Exercise: Build a Login Endpoint

Implement password-based authentication.

Requirements:

* Retrieve the account.
* Verify the submitted password.
* Check account status.
* Return generic failure messages.
* Apply rate limiting.
* Establish a secure session.
* Record authentication events.

### 🖆 Exercise: Implement Password Recovery

Build a password reset workflow.

Requirements:

* Generate secure reset tokens.
* Associate tokens with accounts.
* Apply token expiration.
* Prevent token reuse.
* Validate new passwords.
* Update the password verifier.
* Apply session revocation.
* Notify the account owner.

### 🖆 Exercise: Test Authentication Abuse Controls

Test the application against:

* Repeated failed login attempts.
* Distributed login attempts.
* Credential stuffing scenarios using controlled test accounts.
* Account enumeration.
* Reset-token reuse.
* Expired reset tokens.
* Password reset abuse.
* Concurrent password changes.

Document the results and improve the controls.

# 🗁 Key Takeaways

* Password authentication verifies identity using a knowledge-based secret.
* Registration, login, recovery, and password changes are all part of the password authentication lifecycle.
* Passwords must be verified against secure password verifiers rather than stored or compared in plaintext.
* Password policies should prioritize adequate length and block common or compromised passwords.
* Brute-force, dictionary, spraying, and credential-stuffing attacks require layered defenses.
* Generic login errors help reduce account enumeration.
* Password reset workflows must use secure, short-lived, single-use tokens.
* Session handling is an essential part of secure password authentication.
* Rate limiting, MFA, monitoring, and secure recovery procedures strengthen password-based systems.
* Password authentication should be implemented using established libraries and carefully reviewed security controls.

**The central principle:** A password login system is only as secure as its entire credential lifecycle, including enrollment, verification, recovery, session management, and account protection.
