# Multi-Factor Authentication

Multi-Factor Authentication (MFA) is an authentication security mechanism that requires users to provide evidence from at least two independent authentication factor categories before access is granted.

Instead of relying exclusively on a password, MFA combines multiple forms of authentication to make unauthorized account access more difficult.

For example, a user may authenticate using a password and then verify possession of a registered security key.

MFA is an important security control for protecting user accounts, administrative systems, enterprise applications, financial services, and sensitive information.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What multi-factor authentication is.
* The different authentication factor categories.
* The difference between MFA and two-factor authentication.
* Common MFA methods and technologies.
* TOTP, HOTP, push authentication, and security keys.
* WebAuthn and FIDO2 authentication.
* MFA enrollment, verification, and recovery workflows.
* MFA bypass attacks and security risks.
* How to implement MFA in modern web applications.
* MFA security best practices.

# 🗁 Understanding Multi-Factor Authentication

### 🖆 What Is MFA?

Multi-Factor Authentication requires authentication evidence from at least two distinct factor categories.

The three traditional factor categories are:

1. Something you know.
2. Something you have.
3. Something you are.

Example:

```text
Factor 1: Password
           |
           v
    Something You Know

Factor 2: Security Key
           |
           v
    Something You Have

           |
           v
   Both Factors Verified
           |
           v
 Authentication Successful
```

Even if an attacker obtains the password, they may still be unable to authenticate without the additional factor.

### 🖆 Why MFA Is Important

Passwords can be compromised through:

* Phishing.
* Credential stuffing.
* Brute-force attacks.
* Password database exposure.
* Malware.
* Social engineering.
* Password reuse.

MFA reduces dependence on a single credential.

Benefits include:

* Improved account security.
* Reduced impact of stolen passwords.
* Stronger protection for privileged accounts.
* Better protection against unauthorized access.
* Additional authentication assurance.
* Support for enterprise security policies.

### 🖆 MFA vs 2FA

Multi-Factor Authentication and Two-Factor Authentication are related but not identical.

| Feature | MFA | 2FA |
|---|---|---|
| Meaning | Multiple authentication factors | Exactly two authentication factors |
| Minimum factors | At least two | Exactly two |
| Example | Password, security key, biometric | Password and security key |
| Relationship | General category | Specific type of MFA |

Two passwords do not constitute MFA because both belong to the knowledge factor category.

# 🗁 Authentication Factor Categories

### 🖆 Knowledge Factor

A knowledge factor is something the user knows.

Examples:

* Password.
* PIN.
* Passphrase.

Advantages:

* Familiar authentication method.
* Relatively simple to implement.
* Does not require specialized hardware.

Limitations:

* Can be guessed.
* Can be reused.
* Can be stolen through phishing.
* Can be exposed through data breaches.

### 🖆 Possession Factor

A possession factor is something the user controls or possesses.

Examples:

* Hardware security key.
* Smart card.
* Authenticator application on a registered device.
* Cryptographic authentication credential.

Advantages:

* Adds protection beyond passwords.
* Can provide strong cryptographic authentication.
* Some methods provide phishing resistance.

Limitations:

* Devices may be lost or stolen.
* Enrollment and recovery require careful management.
* Device replacement can create operational challenges.

### 🖆 Inherence Factor

An inherence factor uses a biometric characteristic of the user.

Examples:

* Fingerprint.
* Facial recognition.
* Iris recognition.

Advantages:

* Convenient user experience.
* Can simplify local device authentication.
* Difficult to reproduce perfectly under appropriate implementations.

Limitations:

* Biometric information is sensitive.
* Biometric characteristics cannot be changed like passwords.
* Sensors and matching systems may have weaknesses.
* Spoofing and presentation attacks must be considered.

Biometric verification is commonly performed locally by an authenticator or device. A biometric check alone does not automatically provide a separate independent factor from a possession-based device.

# 🗁 MFA Methods

### 🖆 Authenticator Applications

Authenticator applications generate temporary authentication codes or participate in cryptographic authentication protocols.

Examples include applications supporting TOTP.

The user registers an authenticator by securely provisioning a shared secret.

During authentication, the application generates a temporary code based on that secret and the current time.

Advantages:

* Does not require SMS delivery.
* Works without continuous internet connectivity after enrollment.
* Supported by many services.
* Relatively inexpensive.

Limitations:

* Shared secrets can be stolen through phishing or malware.
* Users can enter codes into fake websites.
* Device loss requires recovery procedures.
* TOTP is not inherently phishing-resistant.

### 🖆 SMS-Based Authentication

SMS-based authentication sends a temporary code to a registered mobile number.

Example:

```text
User Login
    |
    v
Password Verified
    |
    v
Generate Verification Code
    |
    v
Send SMS
    |
    v
User Enters Code
    |
    v
Verify Code
    |
    v
Authentication Complete
```

Advantages:

* Easy for users to understand.
* Does not require a dedicated authenticator application.
* Widely available.

Limitations:

* SIM swapping.
* Phone-number reassignment.
* SMS interception.
* Social engineering.
* Mobile network availability.
* Phishing.

SMS-based authentication is generally weaker than phishing-resistant cryptographic methods and should not be the preferred option for high-risk systems.

### 🖆 Email-Based Authentication Codes

Email authentication sends a temporary code or link to a registered email address.

Advantages:

* Easy to implement.
* Uses an existing communication channel.
* Useful for account verification and recovery workflows.

Limitations:

* Email accounts may themselves be compromised.
* Links and codes may be exposed.
* Email delivery can be delayed.
* Email authentication is not automatically an independent factor.

An email code should not be treated as strong MFA when the email account is protected by the same password or compromised authentication context.

### 🖆 Push Authentication

Push authentication sends an approval request to a registered application or device.

Example:

```text
User Enters Password
        |
        v
Server Sends Push Request
        |
        v
Registered Device Receives Request
        |
        v
User Reviews Request
        |
        v
Approve or Reject
```

Advantages:

* Convenient user experience.
* Reduces manual code entry.
* Can provide contextual information.
* Can support cryptographic device binding.

Limitations:

* Push fatigue.
* Accidental approval.
* Social engineering.
* Compromised devices.
* Poorly implemented approval protocols.

Number matching and contextual confirmation help reduce accidental approvals and push-fatigue attacks.

### 🖆 Hardware Security Keys

Hardware security keys are physical authenticators that use cryptographic operations to prove possession of a registered private key.

Examples include FIDO-compatible USB, NFC, and Bluetooth security keys.

Advantages:

* Strong phishing resistance when properly implemented.
* Private keys remain protected by the authenticator.
* Challenge-response authentication.
* Resistant to common credential-replay attacks.

Limitations:

* Hardware must be purchased or distributed.
* Devices can be lost or damaged.
* Backup authenticators and recovery procedures are necessary.

### 🖆 Biometric Authentication

Biometric authentication uses physical characteristics to verify a user.

Examples:

* Fingerprint verification.
* Facial recognition.
* Iris verification.

In modern passkey systems, a biometric check often unlocks a locally protected cryptographic credential.

The biometric generally does not need to be sent to the website.

# 🗁 One-Time Passwords

### 🖆 What Is an OTP?

A One-Time Password (OTP) is a temporary authentication value intended to be used for a limited period or a single authentication operation.

OTP mechanisms are commonly used for:

* MFA verification.
* Account recovery.
* Transaction confirmation.
* Device enrollment.
* Passwordless login.

An OTP should be protected against guessing, replay, and unauthorized reuse.

### 🖆 Time-Based One-Time Password

Time-Based One-Time Password (TOTP) generates codes using a shared secret and the current time.

TOTP is standardized in RFC 6238.

The algorithm uses a time counter derived from the current Unix time and a configured time step.

A simplified representation is:

\[
T = \left\lfloor \frac{CurrentTime - T_0}{X} \right\rfloor
\]

Where:

* \(T\) is the time counter.
* \(T_0\) is the initial reference time.
* \(X\) is the time-step duration.

The counter and shared secret are processed using an HMAC-based algorithm to generate a numeric code.

Typical authenticator configurations use a 30-second time step, although the protocol supports configurable intervals.

### 🖆 TOTP Workflow

```mermaid id="v1e5pa"
sequenceDiagram
    participant U as User
    participant A as Application
    participant T as Authenticator App

    U->>A: Begin MFA enrollment
    A->>A: Generate shared secret
    A-->>T: Provision secret through QR code
    T->>T: Generate time-based code
    T-->>U: Display OTP
    U->>A: Submit OTP
    A->>A: Verify OTP
    A-->>U: Enrollment or authentication result
```

The shared secret must be securely provisioned and protected by both the application and authenticator.

### 🖆 TOTP Security Considerations

* Generate secrets using cryptographically secure randomness.
* Protect secrets at rest.
* Never expose enrollment secrets in application logs.
* Limit verification attempts.
* Accept only a narrow time window.
* Prevent reuse of successfully accepted codes where required by the security design.
* Protect the enrollment process.
* Require reauthentication before changing MFA settings.

TOTP is susceptible to real-time phishing because users can be tricked into entering a valid code into an attacker-controlled website.

### 🖆 HMAC-Based One-Time Password

HMAC-Based One-Time Password (HOTP) generates OTP values using a shared secret and an event counter.

HOTP is standardized in RFC 4226.

Unlike TOTP, HOTP does not depend on the current time.

A simplified representation is:

\[
OTP = Truncate(HMAC(K, C))
\]

Where:

* \(K\) is the shared secret.
* \(C\) is the event counter.
* `Truncate` extracts a numeric value from the HMAC result.

The server and authenticator must maintain compatible counter state.

### 🖆 TOTP vs HOTP

| Feature | TOTP | HOTP |
|---|---|---|
| Main input | Time counter | Event counter |
| Expiration | Based on time window | No inherent time expiration |
| Synchronization | Time synchronization | Counter synchronization |
| Standard | RFC 6238 | RFC 4226 |
| Common use | Authenticator applications | Counter-based OTP devices |

# 🗁 WebAuthn and FIDO2

### 🖆 What Is FIDO2?

FIDO2 is a set of standards that enables strong public-key-based authentication.

It includes:

* Web Authentication (WebAuthn).
* Client to Authenticator Protocol (CTAP).

FIDO2 supports passwordless authentication and strong multi-factor authentication experiences.

### 🖆 What Is WebAuthn?

Web Authentication is a web standard that allows websites to register and authenticate users using public-key credentials.

It is designed to support strong authentication without transmitting passwords or private keys to the website.

### 🖆 WebAuthn Components

| Component | Responsibility |
|---|---|
| Relying Party | Website or application requesting authentication |
| Client | Browser or platform environment |
| Authenticator | Device or security key performing cryptographic operations |
| Credential ID | Identifies a registered credential |
| Public key | Stored by the relying party |
| Private key | Protected by the authenticator |
| Challenge | Fresh server-generated value |
| Origin | Identifies the website context |

### 🖆 WebAuthn Registration

During registration:

1. The server creates a fresh challenge.
2. The browser invokes the WebAuthn API.
3. The authenticator creates a public-private key pair.
4. The authenticator returns an attestation response.
5. The server validates the response.
6. The server stores the credential ID and public key.

```mermaid id="32x0ew"
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Server
    participant A as Authenticator

    U->>B: Start security-key registration
    B->>S: Request registration options
    S-->>B: Challenge and relying-party options
    B->>A: Create credential
    A-->>B: Credential response
    B->>S: Submit registration response
    S->>S: Validate challenge, origin and response
    S->>S: Store public key and credential ID
    S-->>U: Registration successful
```

### 🖆 WebAuthn Authentication

During authentication:

1. The server generates a fresh challenge.
2. The browser requests an assertion from the authenticator.
3. The authenticator signs the challenge using the private key.
4. The browser sends the assertion to the server.
5. The server validates the signature and associated data.
6. Authentication succeeds if all checks pass.

```mermaid id="t2kn8q"
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Server
    participant A as Authenticator

    U->>B: Start authentication
    B->>S: Request authentication options
    S-->>B: Fresh challenge
    B->>A: Request assertion
    A->>A: Sign challenge
    A-->>B: Signed assertion
    B->>S: Submit assertion
    S->>S: Verify signature and challenge
    S->>S: Validate origin and relying party
    S-->>U: Authentication result
```

### 🖆 Why WebAuthn Is Phishing-Resistant

WebAuthn credentials are scoped to a relying party.

The browser and authenticator enforce origin and relying-party restrictions.

A credential registered for a legitimate website cannot normally be used to authenticate to an unrelated phishing domain.

This makes properly implemented WebAuthn substantially more resistant to phishing than manually entered OTP codes.

### 🖆 Passkeys

Passkeys are FIDO-based discoverable credentials designed to simplify passwordless authentication.

They can support:

* Device-bound credentials.
* Synchronized credentials.
* Biometric device unlocking.
* PIN-based authenticator unlocking.
* Cross-device authentication.

Passkeys use public-key cryptography and do not require the website to store a reusable shared password.

A biometric unlock is generally a local authenticator operation, not the transmission of biometric information to the website.

# 🗁 MFA Enrollment

### 🖆 Enrollment Process

MFA enrollment registers an additional authenticator for an existing account.

A secure enrollment process should:

1. Require an authenticated account.
2. Verify the user's identity using an appropriate existing authentication method.
3. Generate or register the new authenticator.
4. Display provisioning information securely.
5. Require proof that the authenticator is configured correctly.
6. Store the authenticator information securely.
7. Generate recovery codes where applicable.
8. Notify the user of the enrollment event.

### 🖆 TOTP Enrollment Example

A typical TOTP enrollment process:

```text
Authenticated User
       |
       v
Request MFA Enrollment
       |
       v
Generate Random Secret
       |
       v
Display Provisioning QR Code
       |
       v
Authenticator Scans QR Code
       |
       v
User Enters Generated Code
       |
       v
Server Verifies Code
       |
       v
Store Enrolled MFA Credential
```

Do not activate the authenticator until the user successfully completes the verification step.

### 🖆 Multiple Authenticators

Allowing users to register more than one authenticator improves account recovery and availability.

For example:

* Primary security key.
* Backup security key.
* Authenticator application.
* Recovery codes.

Each authenticator should have an independent lifecycle and revocation mechanism.

# 🗁 MFA Recovery

### 🖆 Why Recovery Matters

Users may lose access to their MFA devices because of:

* Device theft.
* Hardware failure.
* Lost security keys.
* Phone replacement.
* Authenticator application removal.
* Account compromise.

A secure recovery process should restore access without allowing attackers to bypass the MFA requirement easily.

### 🖆 Recovery Codes

Recovery codes are pre-generated backup values that allow users to regain access when their primary authenticator is unavailable.

Good recovery-code practices:

* Generate codes using secure randomness.
* Display them only during secure enrollment or regeneration.
* Store protected representations.
* Make each code single-use.
* Invalidate used codes.
* Allow regeneration after reauthentication.
* Notify users when recovery codes are regenerated.

### 🖆 MFA Reset

Resetting MFA is a sensitive account operation.

Possible controls include:

* Recent authentication.
* Another registered authenticator.
* Strong account recovery verification.
* Administrator approval for managed accounts.
* Security notifications.
* Temporary restrictions on sensitive actions.

Avoid relying solely on easily discovered personal information or security questions.

# 🗁 MFA Authentication Workflow

### 🖆 Standard MFA Login

A typical MFA login process:

```mermaid id="79pzpp"
sequenceDiagram
    participant U as User
    participant B as Browser
    participant A as Auth API
    participant M as MFA Service
    participant S as Session Manager

    U->>B: Enter username and password
    B->>A: Submit primary credentials
    A->>A: Verify password
    A->>M: Request second-factor verification
    M-->>B: MFA challenge
    B-->>U: Request additional authentication
    U->>B: Submit authenticator proof
    B->>A: Submit MFA response
    A->>M: Verify second factor
    M-->>A: Verification result
    alt Valid MFA response
        A->>S: Create authenticated session
        S-->>A: Session established
        A-->>B: Authentication successful
    else Invalid MFA response
        A-->>B: Authentication rejected
    end
```

### 🖆 Partial Authentication State

An application should distinguish between primary authentication and completed MFA.

Example:

```text
ANONYMOUS
    |
    v
PRIMARY_FACTOR_VERIFIED
    |
    v
MFA_PENDING
    |
    v
MFA_VERIFIED
    |
    v
AUTHENTICATED
```

Do not grant ordinary protected access while the user is still in the MFA-pending state.

The server must maintain this state securely and prevent clients from modifying it.

# 🗁 MFA Attacks and Vulnerabilities

### 🖆 MFA Fatigue

MFA fatigue occurs when an attacker repeatedly triggers push approval requests in the hope that the user eventually accepts one.

Prevention:

* Number matching.
* Contextual approval details.
* Request throttling.
* Suspicious request detection.
* User notifications.
* Phishing-resistant authentication.

### 🖆 OTP Phishing

Attackers may create fake login pages that capture passwords and temporary OTP codes.

The attacker can attempt to use the captured credentials immediately.

Prevention:

* Prefer WebAuthn and passkeys.
* Validate authentication origins.
* Educate users.
* Monitor suspicious authentication patterns.

TOTP provides an additional factor but does not inherently prevent real-time phishing.

### 🖆 SIM Swapping

SIM swapping occurs when an attacker fraudulently takes control of a victim's mobile number.

This may allow the attacker to receive SMS authentication codes.

Prevention:

* Prefer security keys or passkeys.
* Use stronger mobile-account protection.
* Avoid SMS as the primary high-assurance authentication method.
* Provide secure account recovery.

### 🖆 MFA Bypass

MFA bypass occurs when an attacker finds a way to access protected functionality without completing the required second-factor verification.

Common implementation weaknesses include:

* Issuing a full session after password verification.
* Trusting client-controlled MFA state.
* Failing to protect sensitive API endpoints.
* Allowing recovery without sufficient verification.
* Reusing MFA challenges.
* Weakly validating OTP expiration.

Prevention:

* Enforce MFA on the server.
* Maintain explicit authentication states.
* Use short-lived challenges.
* Validate every authentication response.
* Protect recovery and enrollment operations.
* Test all protected routes and workflows.

### 🖆 Session Theft After MFA

MFA does not prevent an attacker from stealing an already authenticated session.

An attacker who obtains a valid session may be able to access the application without repeating MFA.

Prevention:

* Secure session cookies.
* Prevent XSS.
* Use session revocation.
* Apply session expiration policies.
* Require step-up authentication for sensitive operations.
* Monitor unusual session activity.

# 🗁 Implementing MFA in Web Applications

### 🖆 Backend Architecture

A web application may separate MFA responsibilities into dedicated components:

```mermaid id="qf3zrg"
flowchart TD
    A["Login Endpoint"] --> B["Primary Credential Verification"]
    B --> C["MFA Policy Evaluation"]
    C --> D["MFA Challenge Service"]
    D --> E["Authenticator Verification"]
    E --> F{"Valid?"}
    F -->|No| G["Reject Authentication"]
    F -->|Yes| H["Session Manager"]
    H --> I["Authenticated Application"]
```

Responsibilities should remain separated:

* Authentication service verifies primary credentials.
* MFA service verifies additional factors.
* Session manager establishes authenticated sessions.
* Authorization layer evaluates access permissions.

### 🖆 TOTP Library Integration

For Node.js applications, maintained libraries such as `otplib` can support TOTP workflows.

Install:

```bash
npm install otplib
```

Illustrative generation:

```javascript
import { generateSecret, generateURI } from "otplib";

const secret = generateSecret();

const uri = generateURI({
  issuer: "Example Application",
  label: "user@example.com",
  secret
});
```

The URI can be encoded into a QR code for authenticator enrollment.

The secret must be protected because anyone who obtains it may generate valid TOTP codes.

### 🖆 TOTP Verification

An illustrative verification flow:

```javascript
import { verify } from "otplib";

async function verifyTotp(secret, token) {
  const result = await verify({
    secret,
    token
  });

  return result.valid;
}
```

The exact API may vary by installed library version. Consult the package documentation for version-specific configuration, time-window handling, and verification behavior.

Production implementations must also:

* Protect the secret at rest.
* Limit verification attempts.
* Prevent replay where required.
* Enforce enrollment state.
* Protect challenge expiration.
* Validate the account and authentication context.

### 🖆 MFA Database Design

A simplified table for registered authenticators:

```sql
CREATE TABLE user_authenticators (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    authenticator_type VARCHAR(50) NOT NULL,
    secret_ciphertext TEXT,
    credential_id TEXT,
    public_key TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_used_at TIMESTAMPTZ,
    revoked_at TIMESTAMPTZ
);
```

This is an illustrative schema supporting different authenticator types.

In a production design:

* Encrypt TOTP shared secrets at rest.
* Protect encryption keys separately.
* Store WebAuthn public keys and credential metadata.
* Avoid storing unnecessary sensitive information.
* Enforce unique credential identifiers where appropriate.
* Track authenticator revocation.
* Add database constraints and indexes.

WebAuthn private keys should remain protected by the authenticator and should not be stored by the application.

# 🗁 MFA Security Best Practices

### 🖆 Authentication Method Selection

* Prefer phishing-resistant security keys and passkeys.
* Use authenticator applications where stronger methods are unavailable.
* Treat SMS as a weaker fallback.
* Avoid relying on email codes as strong MFA without an independent security basis.
* Use number matching for push-based authentication where supported.

### 🖆 Enrollment Security

* Require an authenticated account.
* Reauthenticate before sensitive enrollment changes.
* Verify the new authenticator before activation.
* Notify users of enrollment changes.
* Support multiple registered authenticators.
* Protect shared secrets and credential metadata.

### 🖆 Verification Security

* Use cryptographically secure challenges.
* Apply rate limiting.
* Enforce expiration.
* Prevent replay.
* Validate authentication state server-side.
* Avoid trusting client-controlled verification results.
* Protect against MFA fatigue.

### 🖆 Recovery Security

* Generate single-use recovery codes.
* Protect recovery channels.
* Require sufficient verification for MFA resets.
* Notify users about recovery events.
* Revoke lost authenticators.
* Monitor suspicious recovery attempts.

### 🖆 Administrative Security

* Require strong MFA for administrators.
* Protect privileged account recovery.
* Review registered authenticators periodically.
* Audit enrollment, removal, and recovery events.
* Require step-up authentication for critical operations.

# 🗁 Practical Exercises

### 🖆 Exercise: Implement TOTP Enrollment

Build a TOTP enrollment workflow.

Requirements:

* Generate a secure shared secret.
* Create a provisioning URI.
* Display a QR code.
* Verify an initial OTP.
* Store the secret securely.
* Activate MFA only after successful verification.

### 🖆 Exercise: Implement MFA Login

Extend a password authentication system.

Requirements:

* Verify the primary password.
* Create a temporary MFA-pending state.
* Request an additional authentication factor.
* Verify the submitted OTP.
* Establish a session only after successful MFA.
* Apply rate limits.

### 🖆 Exercise: Implement Recovery Codes

Build a recovery-code system.

Requirements:

* Generate cryptographically secure codes.
* Store protected representations.
* Validate single-use codes.
* Invalidate used codes.
* Support regeneration.
* Notify users about recovery operations.

### 🖆 Exercise: Implement WebAuthn

Study and implement a WebAuthn registration and authentication workflow.

Understand:

* Challenges.
* Relying-party IDs.
* Origins.
* Credential IDs.
* Public keys.
* Authenticator assertions.
* Signature verification.
* User verification flags.

### 🖆 Exercise: Test MFA Security

Evaluate the application against:

* Repeated OTP guesses.
* Expired OTP submission.
* OTP replay.
* Push fatigue.
* MFA enrollment abuse.
* Recovery-code reuse.
* Session access before MFA completion.
* MFA bypass through direct API requests.

Document the findings and implement appropriate controls.

# 🗁 Key Takeaways

* MFA requires evidence from at least two independent authentication factor categories.
* Knowledge, possession, and inherence are the traditional authentication factor categories.
* Two passwords do not constitute MFA.
* TOTP and HOTP generate temporary authentication codes using different mechanisms.
* SMS and email codes are generally weaker than phishing-resistant cryptographic authentication.
* WebAuthn and FIDO2 provide strong public-key-based authentication.
* Passkeys support convenient passwordless authentication.
* MFA enrollment and recovery are critical parts of the security lifecycle.
* Authentication must remain incomplete until every required factor has been verified.
* MFA does not eliminate session theft or the need for authorization.
* Security keys and passkeys should be preferred for high-risk accounts.

**The central principle:** Do not rely on a single authentication factor to protect valuable accounts. Combine independent factors, prefer phishing-resistant methods, and secure the complete enrollment, verification, recovery, and session lifecycle.
