# Authentication Best Practices

Authentication is the process of verifying the identity of a user, service, or system. A secure authentication system must protect credentials, prevent unauthorized access, manage authenticated sessions safely, and provide reliable account recovery.

Authentication security is not limited to password verification. It covers the complete identity lifecycle, including enrollment, login, multi-factor authentication, session management, recovery, monitoring, and account deprovisioning.

This document consolidates practical security principles for designing and implementing authentication systems.

# 🗁 Authentication Security Objectives

A well-designed authentication system should:

* Verify identities using appropriate authentication mechanisms.
* Protect credentials against theft, disclosure, and brute-force attacks.
* Prevent credential stuffing and account enumeration.
* Support phishing-resistant authentication where appropriate.
* Secure sessions and authentication tokens.
* Protect account recovery and credential reset workflows.
* Detect suspicious authentication activity.
* Support timely revocation and account deprovisioning.
* Maintain reliable audit records without exposing sensitive data.

# 🗁 Secure Authentication Lifecycle

Authentication security must cover every stage of an account's lifecycle.

```mermaid
flowchart TD
    A["Identity Establishment"] --> B["Account Enrollment"]
    B --> C["Credential Registration"]
    C --> D["Authentication"]
    D --> E["MFA or Additional Verification"]
    E --> F["Session Establishment"]
    F --> G["Session Monitoring"]
    G --> H["Reauthentication When Required"]
    H --> I["Session Revocation or Expiration"]
    I --> J["Account Recovery or Deprovisioning"]
```

Each stage introduces different security requirements. For example, registration requires secure credential creation, authentication requires verification, and recovery requires strong identity verification.

# 🗁 Identity and Account Enrollment

Account enrollment establishes the credentials and authentication methods associated with an account.

Best practices:

* Use a verified identity establishment process appropriate to the application's risk.
* Require unique account identifiers where necessary.
* Avoid exposing whether an email address or username is already registered.
* Verify email addresses or phone numbers before relying on them for account recovery.
* Require secure enrollment for MFA and passkeys.
* Notify users when important authentication methods are added or changed.
* Prevent unauthorized enrollment of additional authentication factors.
* Apply appropriate rate limits to registration and verification endpoints.

Identity proofing and authentication are different processes:

* **Identity proofing:** Establishes or verifies a person's claimed identity.
* **Authentication:** Verifies that the current user controls an enrolled authenticator.

Not every application needs formal identity proofing. The required level depends on the application's risk and regulatory requirements.

# 🗁 Password Security

When passwords are supported, implement secure password handling throughout their lifecycle.

Best practices:

* Require sufficiently long passwords.
* Support long passphrases and password managers.
* Allow password managers to autofill credentials.
* Permit paste operations in password fields.
* Avoid arbitrary composition rules that require specific combinations of character types without considering usability and security.
* Block commonly used, compromised, and easily guessed passwords.
* Avoid arbitrary periodic password changes unless compromise or another risk justifies a change.
* Never store plaintext passwords.
* Never encrypt passwords as a substitute for password hashing.
* Use a dedicated password-hashing algorithm such as Argon2id.
* Generate a unique, cryptographically random salt for every password.
* Tune hashing parameters according to the deployment environment.
* Consider rehashing passwords after successful login when security parameters change.

A password should be transformed using a password-hashing function before storage.

```mermaid
flowchart TD
    A["User Password"] --> B["Password Hashing Function"]
    C["Unique Random Salt"] --> B
    D["Configured Work Factor"] --> B
    B --> E["Password Hash"]
    E --> F["Store Hash and Parameters"]
```

For verification, the application uses the stored salt and hashing parameters to calculate and compare the candidate password hash using the password-hashing library.

# 🗁 Multi-Factor Authentication

Multi-factor authentication (MFA) requires authentication using at least two different factor categories.

The main factor categories are:

| Factor | Description | Examples |
|---|---|---|
| Knowledge | Something the user knows | Password, PIN |
| Possession | Something the user has | Security key, authenticator device |
| Inherence | Something the user is | Fingerprint, facial recognition |

Two passwords do not constitute MFA because both belong to the knowledge category.

Recommended practices:

* Prefer phishing-resistant authentication such as FIDO2/WebAuthn passkeys or security keys.
* Support authenticator applications when appropriate.
* Use number matching and contextual information for push-based authentication.
* Avoid relying exclusively on SMS-based verification for high-risk accounts.
* Protect TOTP shared secrets because they must remain recoverable for code verification.
* Store backup recovery codes securely and make each code single-use.
* Rate-limit verification attempts.
* Prevent replay of previously accepted authentication codes.
* Require reauthentication before changing MFA methods.
* Notify users when authentication factors are added, removed, or replaced.
* Make account recovery at least as secure as the authentication methods it can bypass.

MFA should be enforced according to account sensitivity, application risk, and organizational policy.

# 🗁 Prefer Passkeys and Phishing-Resistant Authentication

Passkeys use public-key cryptography through WebAuthn and related platform capabilities.

Their security advantages include:

* Private keys remain protected by the authenticator.
* The server stores the corresponding public key.
* Authentication is bound to the legitimate relying-party origin.
* Users do not need to enter a reusable password.
* Properly implemented passkeys resist common phishing attacks.

For passkey-based authentication:

* Validate the relying-party identifier.
* Validate the expected origin.
* Verify the challenge and its single-use properties.
* Validate the authenticator response and signature.
* Apply the required user-presence and user-verification policies.
* Protect credential registration and removal workflows.
* Provide secure recovery and credential revocation procedures.

Do not treat a biometric prompt as a separate server-verified factor by itself. Biometrics commonly unlock or authorize use of a local authenticator.

# 🗁 Secure Login Implementation

Login endpoints are frequent targets for brute-force attacks, credential stuffing, and account enumeration.

Best practices:

* Use HTTPS for all authentication traffic.
* Validate submitted credentials on the server.
* Use generic authentication failure messages.
* Apply rate limiting and abuse detection.
* Monitor repeated failed login attempts.
* Detect unusual login locations and device patterns where appropriate.
* Use breached-password detection where supported.
* Prevent timing differences from unnecessarily revealing account existence.
* Avoid logging passwords, authentication codes, or raw tokens.
* Require additional verification for suspicious or high-risk login attempts.
* Return appropriate HTTP status codes.

Example of a generic login response:

```json
{
  "message": "Invalid username or password."
}
```

Avoid responses that reveal whether the username exists, whether the password is incorrect, or whether an account is disabled.

# 🗁 Brute-Force and Credential Stuffing Protection

Brute-force attacks attempt many possible passwords against an account or authentication endpoint.

Credential stuffing uses previously exposed username-password combinations against other services.

Recommended protections:

* Rate-limit login attempts by account and other relevant signals.
* Apply network-level and application-level abuse controls.
* Use progressive delays where appropriate.
* Detect repeated authentication failures across many accounts.
* Use breached-credential checks.
* Require MFA for sensitive accounts.
* Monitor suspicious IP addresses, devices, and automation patterns.
* Avoid permanent account lockouts that attackers can abuse for denial of service.
* Provide secure user notifications for suspicious activity.

Rate limiting should consider multiple dimensions rather than relying exclusively on IP addresses.

# 🗁 Password Reset and Account Recovery

Account recovery is a high-risk authentication workflow because it can bypass normal login requirements.

Best practices:

* Use cryptographically secure random reset tokens.
* Make reset tokens single-use.
* Set a short expiration period.
* Store reset tokens securely, preferably as hashes.
* Bind reset tokens to the intended account and operation.
* Invalidate existing reset tokens after successful use.
* Avoid revealing whether an account exists.
* Do not send passwords through email or other communication channels.
* Require users to establish a new password securely.
* Revoke or invalidate relevant sessions after a password reset.
* Notify users when credentials are changed.
* Require stronger verification before recovering accounts protected by MFA.
* Avoid security questions as the sole recovery mechanism.

A secure recovery process should not become an easier route for attackers to bypass MFA.

# 🗁 Session Management

Authentication establishes identity, while session management maintains the authenticated state across requests.

Recommended practices:

* Generate unpredictable session identifiers using a cryptographically secure random number generator.
* Use server-side session storage where appropriate.
* Rotate session identifiers after successful authentication.
* Rotate or invalidate sessions after privilege changes.
* Set reasonable idle and absolute expiration periods.
* Revoke sessions after logout.
* Provide session revocation after password changes and account compromise.
* Support device and session management for sensitive applications.
* Avoid storing session identifiers in URLs.
* Protect session cookies with appropriate attributes.

Recommended cookie configuration:

```http
Set-Cookie: sessionId=<opaque-session-id>; HttpOnly; Secure; SameSite=Lax; Path=/
```

Cookie attributes:

| Attribute | Purpose |
|---|---|
| `HttpOnly` | Prevents ordinary JavaScript access to the cookie |
| `Secure` | Restricts transmission to HTTPS |
| `SameSite` | Controls cross-site cookie sending behavior |
| `Path` | Limits the cookie's applicable URL paths |
| `Domain` | Controls which hosts receive the cookie |

Prefer host-only cookies by omitting the `Domain` attribute unless broader subdomain sharing is explicitly required.

`SameSite` is a defense-in-depth measure, not a universal replacement for CSRF protection.

# 🗁 Token-Based Authentication

When using access tokens or JWTs:

* Use short-lived access tokens where practical.
* Validate token signatures before trusting claims.
* Restrict accepted signing algorithms.
* Validate issuer, audience, expiration, and other required claims.
* Use appropriate token types and validation rules.
* Protect signing keys and rotate them safely.
* Avoid storing sensitive information in JWT payloads.
* Implement refresh-token rotation or another suitable replay-prevention strategy.
* Revoke refresh tokens when sessions or accounts are compromised.
* Prevent tokens from appearing in URLs, logs, or analytics.
* Apply appropriate storage and transport protections.

A JWT is generally encoded, not encrypted. Its payload must not be treated as confidential.

Token storage requires evaluating the application's threat model:

* Browser storage accessible to JavaScript increases exposure to XSS.
* Cookies with `HttpOnly` reduce direct JavaScript access but introduce CSRF considerations.
* Server-side session architectures can simplify centralized revocation.

No token storage approach eliminates every browser security risk.

# 🗁 Reauthentication for Sensitive Operations

Authentication performed at login should not automatically authorize every high-risk operation indefinitely.

Require recent authentication or step-up verification for sensitive actions, such as:

* Changing passwords.
* Changing MFA methods.
* Changing recovery email addresses.
* Creating or removing API credentials.
* Modifying payment information.
* Transferring funds.
* Changing account ownership.
* Performing administrative operations.
* Exporting highly sensitive data.

Use the authentication assurance appropriate to the operation's risk.

# 🗁 Authentication and Authorization Separation

Authentication answers:

**Who is making this request?**

Authorization answers:

**Is this identity allowed to perform this action on this resource?**

Never assume that an authenticated user is authorized to access every resource.

Use server-side authorization checks for every protected operation.

Typical HTTP response behavior:

| Status | Meaning |
|---|---|
| `401 Unauthorized` | Authentication is missing or invalid |
| `403 Forbidden` | The request is understood, but access is not permitted |

For example, a user may successfully authenticate but still lack permission to access an administrative endpoint.

# 🗁 OAuth 2.0 and OpenID Connect

Use established identity and delegation protocols rather than inventing custom authentication flows.

Understand the distinction:

* **OAuth 2.0:** Delegated authorization framework.
* **OpenID Connect (OIDC):** Authentication layer built on top of OAuth 2.0.

Recommended practices:

* Use Authorization Code Flow with PKCE for suitable user-facing clients.
* Validate exact redirect URIs.
* Validate authorization responses and state parameters.
* Validate OIDC ID tokens, including issuer, audience, signature, expiration, and nonce where applicable.
* Use appropriate scopes and consent.
* Protect refresh tokens.
* Avoid obsolete or unsuitable flows such as the implicit grant for modern applications.
* Never treat an OAuth access token as an identity assertion without a defined validation mechanism.

# 🗁 Secure API Authentication

API authentication should be designed according to the client type and security requirements.

Common approaches include:

* Session-based authentication for browser applications.
* OAuth 2.0 and OIDC for delegated access and user identity.
* Short-lived bearer tokens for suitable API clients.
* Mutual TLS for selected service-to-service environments.
* API keys for identifying applications or controlling access to suitable services.

Best practices:

* Never embed privileged API secrets in public frontend code.
* Apply least-privilege scopes and permissions.
* Validate token audience and issuer.
* Rotate credentials when necessary.
* Revoke compromised credentials.
* Use HTTPS.
* Rate-limit sensitive endpoints.
* Separate user credentials from machine credentials.
* Monitor authentication failures and unusual API activity.

An API key is not automatically equivalent to user authentication. It often identifies an application or integration rather than an individual user.

# 🗁 Service Account Security

Service accounts authenticate applications, background workers, scheduled jobs, and other non-human identities.

Best practices:

* Assign a dedicated identity to each service where practical.
* Avoid sharing service credentials between unrelated systems.
* Grant only the permissions required for the service.
* Prefer workload identity or short-lived credentials over long-lived static secrets.
* Store credentials in an approved secrets manager.
* Rotate credentials according to risk and operational requirements.
* Audit service-account activity.
* Disable unused identities.
* Prevent service accounts from receiving unnecessary interactive login access.

# 🗁 Secure Authentication Logging

Authentication events should be observable without exposing secrets.

Useful events include:

* Successful login.
* Failed login.
* MFA challenge failure.
* Password reset request.
* Password change.
* MFA enrollment or removal.
* Passkey registration or revocation.
* Session creation and revocation.
* Account lock or suspension.
* Recovery workflow completion.
* Privileged authentication.
* Suspicious authentication activity.

Never log:

* Plaintext passwords.
* Password reset tokens.
* Raw session identifiers.
* Access tokens or refresh tokens.
* MFA secrets.
* Backup recovery codes.
* Private cryptographic keys.

Use structured logging, access-controlled log storage, appropriate retention periods, and alerting for suspicious patterns.

# 🗁 User Notifications

Notify users about important authentication-related changes.

Examples:

* New device or unusual login.
* Password changed.
* MFA enabled or disabled.
* Passkey added or removed.
* Recovery information changed.
* New API credential created.
* Account recovery completed.
* Existing sessions revoked.

Notifications should avoid exposing sensitive credentials and should provide a secure way to report unauthorized changes.

# 🗁 Account Lifecycle and Deprovisioning

Authentication security continues after a user stops using an application.

Best practices:

* Disable accounts promptly when access is no longer required.
* Revoke active sessions and refresh tokens.
* Remove or disable associated authentication credentials.
* Revoke API keys and service credentials.
* Remove unnecessary role and permission assignments.
* Preserve audit records according to retention requirements.
* Review inactive accounts.
* Ensure identity-provider deprovisioning is reflected in connected applications.
* Reconcile accounts across integrated systems.

For organizations, automate deprovisioning through established identity lifecycle processes where possible.

# 🗁 Node.js and Express Security Practices

When building authentication in Node.js and Express:

* Use maintained authentication libraries.
* Use a dedicated password-hashing library such as an Argon2 implementation.
* Use a maintained session middleware with a production-ready shared session store.
* Never use the default in-memory session store in production.
* Configure HTTPS and secure cookies correctly.
* Apply CSRF protections when using cookie-based authentication.
* Use maintained OIDC and OAuth client libraries.
* Validate all authentication input on the server.
* Apply rate limiting and abuse detection.
* Centralize authorization checks in middleware or policy enforcement services.
* Keep authentication dependencies updated.
* Avoid writing custom cryptographic algorithms or protocol implementations.

Illustrative Express middleware structure:

```javascript
import express from "express";

const app = express();

app.use(express.json());

// Example authentication middleware.
// The actual implementation must validate credentials
// or a session using a trusted authentication mechanism.
async function requireAuthentication(req, res, next) {
  try {
    const user = await authenticateRequest(req);

    if (!user) {
      return res.status(401).json({
        message: "Authentication required."
      });
    }

    req.user = user;
    next();
  } catch (error) {
    next(error);
  }
}

// Example authorization middleware.
function requireRole(role) {
  return (req, res, next) => {
    if (!req.user?.roles?.includes(role)) {
      return res.status(403).json({
        message: "Access denied."
      });
    }

    next();
  };
}

app.get(
  "/admin",
  requireAuthentication,
  requireRole("admin"),
  (req, res) => {
    res.json({
      message: "Administrative access granted."
    });
  }
);
```

`authenticateRequest` is an application-specific integration point, not a built-in Express function. Its implementation must verify the actual authentication mechanism and must not trust user-supplied identity information.

# 🗁 Authentication Security Testing

Test authentication as a complete system rather than testing only the login endpoint.

| Test Area | What to Verify |
|---|---|
| Registration | Account creation and verification controls |
| Password policy | Length, breached-password checks, and password handling |
| Password storage | Secure hashing, salts, and work factors |
| Login | Credential verification and generic errors |
| Brute-force protection | Rate limits and abuse detection |
| Account enumeration | Consistent responses for invalid accounts |
| MFA | Enrollment, verification, replay prevention, and recovery |
| Passkeys | Challenge, origin, and relying-party validation |
| Password reset | Randomness, expiration, and single-use behavior |
| Session management | Rotation, expiration, logout, and revocation |
| Cookies | Secure, HttpOnly, and appropriate SameSite attributes |
| Authorization | Access control for every protected resource |
| Token validation | Signature, issuer, audience, and expiration |
| Account lifecycle | Deprovisioning and credential revocation |
| Logging | No sensitive credentials or tokens in logs |

Automate these tests where possible and include them in CI/CD security checks.

# 🗁 Common Authentication Security Mistakes

| Mistake | Better Practice |
|---|---|
| Storing plaintext passwords | Use Argon2id or another suitable password-hashing algorithm |
| Using fast hashes for passwords | Use a dedicated password-hashing function |
| Trusting client-side authentication checks | Enforce authentication on the server |
| Treating authentication as authorization | Implement separate authorization checks |
| Revealing account existence | Use generic authentication responses |
| Relying only on IP-based rate limits | Combine account, network, and behavioral signals |
| Using permanent account lockouts carelessly | Apply abuse-resistant throttling and recovery controls |
| Sending passwords by email | Use secure password-reset workflows |
| Allowing weak account recovery | Protect recovery at a level appropriate to account risk |
| Storing tokens in URLs | Use secure headers or appropriate cookie mechanisms |
| Using long-lived access tokens without controls | Apply expiration, rotation, and revocation strategies |
| Ignoring session fixation | Rotate session identifiers after authentication |
| Using homemade authentication protocols | Prefer maintained standards-based libraries |
| Logging authentication secrets | Log security events without sensitive values |
| Forgetting deprovisioning | Revoke credentials and sessions when access ends |

# 🗁 Authentication Security Checklist

Use this checklist during implementation reviews and security audits.

**Identity and enrollment**

* [ ] Account enrollment follows an appropriate identity-verification process.
* [ ] Email or phone verification is implemented where required.
* [ ] Authentication factors cannot be added without appropriate verification.
* [ ] Users receive notifications for important account changes.

**Passwords and credentials**

* [ ] Passwords are never stored in plaintext.
* [ ] A suitable password-hashing algorithm is used.
* [ ] Unique salts are generated automatically.
* [ ] Password policies support long passphrases and password managers.
* [ ] Compromised passwords are checked where appropriate.
* [ ] Password reset tokens are random, single-use, and time-limited.

**Authentication and MFA**

* [ ] Login endpoints use HTTPS.
* [ ] Generic authentication errors prevent account enumeration.
* [ ] Brute-force and credential stuffing protections are implemented.
* [ ] MFA is enabled or enforced according to risk.
* [ ] Phishing-resistant authentication is supported where appropriate.
* [ ] MFA recovery cannot bypass the intended security level.

**Sessions and tokens**

* [ ] Session identifiers are unpredictable.
* [ ] Session identifiers rotate after authentication.
* [ ] Cookies use appropriate security attributes.
* [ ] Sessions expire according to defined policies.
* [ ] Logout and session revocation work correctly.
* [ ] Tokens are validated before their claims are trusted.
* [ ] Refresh tokens have suitable protection and revocation controls.

**Authorization and integrations**

* [ ] Authentication and authorization are separate.
* [ ] Protected endpoints enforce server-side permissions.
* [ ] OAuth and OIDC are used for their intended purposes.
* [ ] API credentials follow least-privilege principles.
* [ ] Service accounts use dedicated and controlled identities.

**Monitoring and lifecycle**

* [ ] Authentication events are logged securely.
* [ ] Logs never contain raw credentials or tokens.
* [ ] Suspicious activity generates appropriate alerts.
* [ ] Account changes generate suitable user notifications.
* [ ] Account deprovisioning revokes sessions and credentials.
* [ ] Authentication security tests run regularly.

# 🗁 Final Recommendations

A secure authentication architecture should combine strong credential protection, phishing-resistant MFA, robust session management, secure recovery, and continuous monitoring.

Prioritize the following:

1. Use Argon2id for password storage when passwords are required.
2. Prefer passkeys or other phishing-resistant authentication for high-value accounts.
3. Protect account recovery as carefully as normal authentication.
4. Use short-lived credentials and reliable revocation mechanisms.
5. Separate authentication from authorization.
6. Apply rate limiting and monitor suspicious activity.
7. Use established standards and maintained libraries.
8. Test the complete authentication lifecycle, including failure and recovery scenarios.

Authentication is not a single login operation. It is a security boundary that must remain reliable throughout the entire lifetime of an identity.
