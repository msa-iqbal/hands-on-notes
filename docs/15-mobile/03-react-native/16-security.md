# React Native Security

Security is a critical aspect of React Native application development. It involves protecting application data, user accounts, communication channels, authentication mechanisms, and native device resources against unauthorized access and malicious activity.

React Native applications operate across JavaScript, native Android and iOS environments, and backend services. Each layer introduces security considerations that must be addressed independently.

A secure application requires multiple layers of protection rather than relying on a single security mechanism.

# 🗁 Why Mobile Application Security Matters

Mobile application security helps protect:

* User credentials.
* Personal information.
* Authentication tokens.
* Financial information.
* Local application databases.
* API communication.
* Application configuration.
* Device permissions.
* Business logic.
* Backend resources.

Security weaknesses can lead to data exposure, account compromise, unauthorized transactions, application tampering, and privacy violations.

# 🗁 Mobile Application Security Architecture

A React Native application's security model involves several components.

```mermaid
flowchart TD
    A["React Native Application"] --> B["JavaScript Layer"]
    A --> C["Native Android / iOS Layer"]
    A --> D["Backend API"]
    B --> E["Application Data"]
    C --> F["Secure Device Storage"]
    D --> G["Authentication and Authorization"]
    D --> H["Database"]
    D --> I["Access Control"]
    E --> J["Security Controls"]
    F --> J
    G --> J
    H --> J
    I --> J
```

Security must be implemented across all these layers.

# 🗁 Security Principles

Important security principles include:

**Confidentiality**

Ensure sensitive information is accessible only to authorized users and systems.

**Integrity**

Prevent unauthorized modification of application data.

**Availability**

Ensure application services remain accessible to legitimate users.

**Authentication**

Verify the identity of users and systems.

**Authorization**

Determine which resources and operations an authenticated user can access.

**Least Privilege**

Grant only the permissions and access required to perform a task.

**Defense in Depth**

Apply multiple independent security controls so that failure of one control does not compromise the entire system.

# 🗁 Common Mobile Security Threats

| Threat | Description |
|---|---|
| Insecure Storage | Sensitive information stored without adequate protection |
| Weak Authentication | Insufficient identity verification |
| Token Theft | Unauthorized access to authentication tokens |
| Insecure Communication | Sensitive information transmitted without adequate protection |
| Reverse Engineering | Inspection of application binaries and code |
| Code Injection | Execution of unauthorized code |
| API Abuse | Unauthorized use of backend endpoints |
| Rooted or Jailbroken Devices | Devices operating with elevated system privileges |
| Dependency Vulnerabilities | Security weaknesses in third-party packages |
| Improper Logging | Sensitive information exposed through logs |
| Application Tampering | Unauthorized modification of application behavior |
| Broken Authorization | Access to resources without appropriate permissions |

# 🗁 OWASP Mobile Application Security

The OWASP Mobile Application Security project provides security guidance and testing resources for mobile applications.

Important areas include:

* Improper credential usage.
* Inadequate supply-chain security.
* Insecure authentication and authorization.
* Insufficient input and output validation.
* Insecure communication.
* Inadequate privacy controls.
* Security misconfiguration.
* Insufficient cryptography.
* Insecure data storage.
* Insufficient resilience against reverse engineering and tampering.

Developers should use the OWASP Mobile Application Security Verification Standard (MASVS) as a reference when defining mobile application security requirements.

# 🗁 Secure Data Storage

Sensitive information should not be stored in ordinary, unprotected storage.

Examples of sensitive information:

* Passwords.
* Access tokens.
* Refresh tokens.
* Authentication credentials.
* Encryption keys.
* Financial information.
* Personal identifiers.

Avoid storing secrets in:

* Plain text files.
* Unprotected local databases.
* Application logs.
* Hardcoded source code.
* Ordinary application preferences.
* Unencrypted backups.

# 🗁 AsyncStorage Security

AsyncStorage is an asynchronous, persistent key-value storage solution.

It is useful for non-sensitive application data, including:

* UI preferences.
* Theme settings.
* Language preferences.
* Non-sensitive cached information.

It should not be used as secure storage for authentication credentials or encryption keys.

Example:

```typescript
import AsyncStorage from '@react-native-async-storage/async-storage';

await AsyncStorage.setItem(
  'theme',
  'dark'
);

const theme = await AsyncStorage.getItem('theme');
```

Sensitive information requires platform-backed secure storage.

# 🗁 Secure Storage

Secure storage uses platform security mechanisms to protect sensitive information.

Android and iOS provide different security technologies.

| Platform | Technology |
|---|---|
| Android | Android Keystore |
| iOS | Keychain Services |

React Native applications can access these mechanisms through compatible native libraries.

Common libraries include:

* `react-native-keychain`
* `expo-secure-store`

# 🗁 React Native Keychain

React Native Keychain provides access to secure credential storage.

Install:

```bash
npm install react-native-keychain
```

Store credentials:

```typescript
import * as Keychain from 'react-native-keychain';

export async function saveCredentials(
  username: string,
  password: string
) {
  await Keychain.setGenericPassword(
    username,
    password
  );
}
```

Retrieve credentials:

```typescript
export async function getCredentials() {
  const credentials =
    await Keychain.getGenericPassword();

  if (!credentials) {
    return null;
  }

  return {
    username: credentials.username,
    password: credentials.password
  };
}
```

Delete credentials:

```typescript
export async function removeCredentials() {
  await Keychain.resetGenericPassword();
}
```

The library uses platform-specific secure storage capabilities. Review its configuration options for accessibility, biometric protection, and device-specific requirements.

# 🗁 Expo SecureStore

Expo SecureStore provides encrypted local storage for small sensitive values.

Install:

```bash
npx expo install expo-secure-store
```

Store a token:

```typescript
import * as SecureStore from 'expo-secure-store';

await SecureStore.setItemAsync(
  'access_token',
  'example-access-token'
);
```

Retrieve a token:

```typescript
const token = await SecureStore.getItemAsync(
  'access_token'
);
```

Delete a token:

```typescript
await SecureStore.deleteItemAsync(
  'access_token'
);
```

SecureStore is suitable for small secrets such as authentication tokens. It should not be treated as a general-purpose database.

# 🗁 Authentication

Authentication verifies the identity of a user.

Common authentication methods include:

* Email and password.
* Phone number and verification code.
* OAuth 2.0.
* OpenID Connect.
* Social login.
* Passkeys.
* Biometric authentication.

Authentication should generally be performed by a trusted backend or identity provider.

A typical authentication workflow:

```mermaid
sequenceDiagram
    participant U as User
    participant A as React Native App
    participant S as Authentication Server
    participant D as Database

    U->>A: Enter credentials
    A->>S: Submit authentication request
    S->>D: Verify user credentials
    D-->>S: User record
    S->>S: Validate credentials
    S-->>A: Authentication result and tokens
    A->>A: Store tokens securely
    A-->>U: Display authenticated screen
```

Never implement password verification solely inside the mobile application.

# 🗁 Password Security

Password security is primarily a backend responsibility.

Important practices:

* Never store plaintext passwords.
* Hash passwords using modern password-hashing algorithms.
* Use unique salts.
* Apply appropriate password policies.
* Implement account lockout or rate limiting where appropriate.
* Support secure password reset workflows.
* Avoid exposing credentials through logs.
* Use secure authentication endpoints.

Recommended password-hashing algorithms include:

* Argon2id.
* bcrypt.
* scrypt.
* PBKDF2.

The backend should validate credentials and enforce authentication policies.

# 🗁 OAuth 2.0 and OpenID Connect

OAuth 2.0 provides an authorization framework for delegated access.

OpenID Connect adds an identity layer on top of OAuth 2.0.

Mobile applications commonly use authorization code flow with Proof Key for Code Exchange (PKCE).

PKCE helps protect authorization flows against interception of authorization codes.

Typical workflow:

```mermaid
sequenceDiagram
    participant U as User
    participant A as Mobile App
    participant I as Identity Provider

    U->>A: Start sign-in
    A->>A: Generate PKCE verifier and challenge
    A->>I: Authorization request with challenge
    I->>U: Display authentication interface
    U->>I: Authenticate
    I-->>A: Return authorization code
    A->>I: Exchange code and verifier
    I-->>A: Return tokens
    A->>A: Store tokens securely
```

Use a maintained authentication SDK or a standards-compliant implementation.

Avoid embedding confidential OAuth client secrets in a mobile application because application binaries can be inspected.

# 🗁 Access Tokens and Refresh Tokens

Access tokens authorize requests to protected resources.

Refresh tokens allow clients to obtain new access tokens without repeating the entire authentication process.

| Token | Purpose |
|---|---|
| Access Token | Access protected APIs |
| Refresh Token | Obtain a replacement access token |
| ID Token | Communicate authenticated identity in OpenID Connect |

Important practices:

* Keep access tokens short-lived.
* Store refresh tokens securely.
* Validate tokens on the server.
* Rotate refresh tokens where supported.
* Revoke tokens when necessary.
* Avoid including tokens in URLs.
* Never expose tokens in logs.

# 🗁 Secure API Communication

React Native applications frequently communicate with backend APIs.

All sensitive communication should use HTTPS with modern TLS configurations.

Example:

```typescript
async function fetchProfile(token: string) {
  const response = await fetch(
    'https://api.example.com/profile',
    {
      method: 'GET',
      headers: {
        Authorization: `Bearer ${token}`,
        Accept: 'application/json'
      }
    }
  );

  if (!response.ok) {
    throw new Error('Unable to fetch profile');
  }

  return response.json();
}
```

Important practices:

* Use HTTPS for all sensitive endpoints.
* Validate requests on the backend.
* Apply authorization to protected resources.
* Avoid transmitting credentials through query parameters.
* Handle certificate errors correctly.
* Use appropriate request timeouts.
* Avoid sending unnecessary personal information.

# 🗁 TLS and Certificate Validation

TLS protects communication between applications and servers.

It provides:

* Encryption.
* Server authentication.
* Message integrity.

Certificate validation ensures the application communicates with the intended server.

Never disable certificate validation to bypass network errors.

Certificate pinning can provide additional protection in certain threat models, but it introduces certificate rotation and operational complexity.

Use platform networking security mechanisms and maintain a reliable certificate update strategy.

# 🗁 Certificate Pinning

Certificate pinning restricts accepted server certificates or public keys to predefined trusted values.

It can reduce exposure to certain man-in-the-middle attacks.

However, pinning requires careful maintenance:

* Plan certificate rotation.
* Support backup pins where appropriate.
* Test certificate expiration scenarios.
* Maintain a recovery strategy.
* Avoid permanent application lockout after certificate changes.

Pinning should be implemented through a maintained native networking solution rather than an improvised JavaScript-only check.

# 🗁 Input Validation

Input validation ensures user-provided data conforms to expected rules.

Common validation targets:

* Email addresses.
* Phone numbers.
* Passwords.
* Numeric values.
* File uploads.
* Search queries.
* Form submissions.

Example:

```typescript
export function isValidEmail(
  email: string
): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
```

Client-side validation improves user experience but cannot replace backend validation.

An attacker can bypass client-side checks by modifying requests or using another HTTP client.

# 🗁 Output Encoding

Output encoding helps prevent untrusted data from being interpreted as executable content.

Important practices:

* Render user-provided content safely.
* Avoid executing dynamically generated JavaScript.
* Sanitize rich HTML content.
* Validate external URLs.
* Avoid unsafe WebView configuration.
* Use trusted content sources.

React Native's normal text rendering does not interpret arbitrary strings as HTML, but WebViews and embedded browser content introduce additional risks.

# 🗁 Secure WebView Usage

WebViews allow applications to display web content.

Potential security risks include:

* JavaScript injection.
* Untrusted navigation.
* Unsafe URL handling.
* Insecure communication.
* Exposure of native interfaces.
* Malicious embedded content.

Example:

```tsx
import { WebView } from 'react-native-webview';

export function HelpWebView() {
  return (
    <WebView
      source={{
        uri: 'https://help.example.com'
      }}
      javaScriptEnabled={false}
      mixedContentMode="never"
    />
  );
}
```

Only enable JavaScript when required by trusted content.

Additional precautions:

* Restrict allowed navigation destinations.
* Avoid loading arbitrary URLs.
* Disable unnecessary file access.
* Avoid exposing sensitive native interfaces.
* Use HTTPS.
* Review message-handling implementations.

# 🗁 Environment Variables and Secrets

Environment variables are commonly used for application configuration.

Examples:

* API base URLs.
* Feature flags.
* Public service identifiers.
* Environment names.

However, values bundled into a mobile application can generally be extracted.

Therefore:

* Never store private API keys in client bundles.
* Never embed database passwords.
* Never embed private signing keys.
* Never include server-side credentials.
* Keep privileged secrets on backend infrastructure.

A public API identifier is not equivalent to a secret credential.

# 🗁 API Security

Backend APIs must enforce security independently of the mobile application.

Important controls:

* Authentication.
* Authorization.
* Input validation.
* Rate limiting.
* Request size limits.
* Secure session management.
* Audit logging.
* Abuse detection.
* Secure error responses.

Never trust the client to determine whether a user is authorized to perform a sensitive operation.

For example, hiding an administrator button in React Native does not prevent an unauthorized user from directly calling an administrator API endpoint.

# 🗁 Authorization and Role-Based Access Control

Role-Based Access Control (RBAC) assigns permissions according to user roles.

Example roles:

| Role | Permissions |
|---|---|
| Guest | View public information |
| User | Manage personal information |
| Moderator | Review user-generated content |
| Administrator | Manage application resources |

The backend must enforce permissions for every protected operation.

Example authorization model:

```mermaid
flowchart TD
    A["Incoming API Request"] --> B["Authenticate User"]
    B --> C{"Authenticated?"}
    C -->|No| D["Reject Request"]
    C -->|Yes| E["Check Permissions"]
    E --> F{"Authorized?"}
    F -->|No| G["Return Forbidden"]
    F -->|Yes| H["Execute Operation"]
```

# 🗁 Biometric Authentication

Biometric authentication uses physical characteristics to verify a user.

Examples:

* Fingerprint.
* Face recognition.
* Other supported biometric mechanisms.

Biometric authentication can improve convenience and strengthen access control when integrated with secure platform mechanisms.

It should not be implemented by storing biometric images or templates inside ordinary application storage.

# 🗁 React Native Biometrics

Libraries such as `react-native-biometrics` provide access to native biometric functionality.

Install:

```bash
npm install react-native-biometrics
```

Example:

```typescript
import ReactNativeBiometrics from 'react-native-biometrics';

const biometrics = new ReactNativeBiometrics();

export async function checkBiometricSupport() {
  const result = await biometrics.isSensorAvailable();

  return {
    available: result.available,
    biometryType: result.biometryType
  };
}
```

Biometric authentication can also use cryptographic key operations rather than treating a local biometric success result as sufficient authorization for sensitive backend operations.

# 🗁 Device Security

Mobile devices may operate under different security conditions.

Examples:

* Standard devices.
* Rooted Android devices.
* Jailbroken iOS devices.
* Devices with outdated operating systems.
* Devices with modified system configurations.

Device integrity checks can help identify elevated-risk environments.

However, root or jailbreak detection is not a reliable security boundary by itself.

Sensitive operations must still be protected by backend authorization and risk controls.

# 🗁 Android Security

Android provides several security mechanisms relevant to React Native applications.

Important technologies:

* Android Keystore.
* Application sandboxing.
* Runtime permissions.
* Network Security Configuration.
* Android App Signing.
* Play Integrity API.

Important practices:

* Protect sensitive local data.
* Avoid unnecessary permissions.
* Configure secure network communication.
* Keep dependencies updated.
* Use appropriate application signing.
* Validate sensitive operations on the backend.

# 🗁 Android Network Security Configuration

Android Network Security Configuration allows applications to define network security policies.

Example:

`android/app/src/main/res/xml/network_security_config.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="false" />
</network-security-config>
```

Reference the configuration from the Android manifest:

```xml
<application
    android:networkSecurityConfig="@xml/network_security_config"
    android:usesCleartextTraffic="false">
</application>
```

This example disables cleartext HTTP traffic. Adjust the configuration for legitimate development or networking requirements without weakening production security.

# 🗁 iOS Security

iOS provides platform-level security mechanisms.

Important technologies:

* Keychain Services.
* App Sandbox.
* Data Protection.
* App Transport Security.
* Face ID and Touch ID.
* Code Signing.
* App Attest.

Important practices:

* Store credentials in Keychain.
* Use secure networking.
* Apply appropriate data protection.
* Request only necessary permissions.
* Protect sensitive application resources.
* Keep signing and provisioning configuration secure.

# 🗁 iOS App Transport Security

App Transport Security (ATS) enforces secure networking requirements for applications using Apple's networking APIs.

It encourages secure TLS connections and restricts insecure communication.

Avoid adding broad ATS exceptions to production applications.

If an exception is genuinely required, restrict it to the specific destination and security requirements.

# 🗁 Application Permissions

Permissions allow applications to access sensitive device capabilities.

Examples:

* Camera.
* Microphone.
* Location.
* Contacts.
* Photos.
* Notifications.
* Bluetooth.

Security practices:

* Request permissions only when necessary.
* Explain why access is required.
* Handle denied permissions correctly.
* Respect restricted permission states.
* Avoid requesting excessive permissions.
* Provide alternative functionality where possible.

Permission handling should follow the platform-specific requirements of Android and iOS.

# 🗁 Data Privacy

Data privacy concerns how applications collect, process, store, and share personal information.

Important practices:

* Collect only necessary information.
* Explain data collection clearly.
* Obtain appropriate consent.
* Limit data retention.
* Protect sensitive information.
* Provide account deletion where required.
* Avoid unnecessary third-party data sharing.
* Respect applicable privacy regulations.

# 🗁 Secure Logging

Logs can unintentionally expose sensitive application information.

Never log:

* Passwords.
* Authentication tokens.
* Session identifiers.
* Private encryption keys.
* Full payment information.
* Sensitive personal records.

Instead of:

```typescript
console.log('Access token:', accessToken);
```

Use:

```typescript
console.log('Authentication completed');
```

Production applications should use controlled logging and appropriate data filtering.

# 🗁 Cryptography

Cryptography protects sensitive information through mathematical algorithms.

Common applications include:

* Data encryption.
* Message authentication.
* Digital signatures.
* Secure key exchange.
* Password hashing.

Important concepts:

| Concept | Purpose |
|---|---|
| Encryption | Protects information confidentiality |
| Decryption | Recovers encrypted information |
| Hashing | Produces a fixed-length digest |
| Digital Signature | Verifies authenticity and integrity |
| Key Exchange | Establishes shared cryptographic secrets |
| Message Authentication Code | Verifies message integrity and authenticity |

Use established cryptographic libraries and platform APIs.

Do not implement custom cryptographic algorithms.

# 🗁 Encryption at Rest

Encryption at rest protects stored information.

Examples:

* Encrypted local databases.
* Secure credential storage.
* Encrypted files.
* Platform-protected application data.

Encryption keys should be protected separately from the encrypted data.

Storing both an encryption key and encrypted information in the same unprotected location defeats much of the protection.

# 🗁 Dependency Security

React Native applications rely on third-party JavaScript packages and native dependencies.

Vulnerable dependencies can introduce security problems.

Useful commands:

```bash
npm audit
```

Inspect outdated packages:

```bash
npm outdated
```

Check dependency details:

```bash
npm ls
```

Important practices:

* Update dependencies regularly.
* Review security advisories.
* Remove unused packages.
* Prefer maintained libraries.
* Review package ownership and release history.
* Lock dependency versions.
* Test native compatibility after upgrades.

Automated dependency scanning can help identify known vulnerabilities.

# 🗁 Supply Chain Security

Supply chain security protects the software development and distribution process.

Important practices:

* Use trusted package registries.
* Review package changes.
* Protect repository access.
* Secure CI/CD credentials.
* Verify release artifacts.
* Protect signing keys.
* Review dependency updates.
* Restrict build permissions.

A compromised build pipeline can undermine otherwise strong application security.

# 🗁 Code Obfuscation

Code obfuscation makes application code harder to understand through reverse engineering.

Android production builds commonly support R8 optimization and obfuscation.

iOS applications use native compilation and platform code-signing mechanisms, but bundled JavaScript can still be inspected.

Obfuscation can increase the effort required to analyze application code, but it does not guarantee secrecy.

Never depend on obfuscation to protect credentials or enforce authorization.

# 🗁 Application Integrity

Application integrity mechanisms help detect modified or untrusted application environments.

Examples include:

* Android Play Integrity API.
* Apple App Attest.
* Code signing.
* Build artifact verification.

These mechanisms can provide additional signals to backend services when evaluating sensitive operations.

They should be combined with authentication, authorization, and server-side risk controls.

# 🗁 Deep Link Security

Deep links allow applications to open specific screens through external URLs.

Potential risks:

* Unauthorized access to application screens.
* Malicious URL parameters.
* Account takeover through unsafe workflows.
* Untrusted navigation destinations.
* Improper authentication handling.

Security practices:

* Validate incoming URLs.
* Validate route parameters.
* Require authentication for protected screens.
* Avoid placing sensitive tokens in URLs.
* Use verified Android App Links and iOS Universal Links.
* Apply authorization on the backend.

# 🗁 Secure File Handling

Applications may import, export, or share files.

Important practices:

* Validate file types.
* Validate file sizes.
* Avoid trusting file extensions alone.
* Store sensitive files in protected locations.
* Restrict file access.
* Avoid exposing private files through public URLs.
* Validate uploaded files on the backend.

# 🗁 Backup Security

Application data may be included in operating-system backups.

Sensitive information should be protected according to platform backup policies.

Review:

* Android backup configuration.
* Android data extraction rules.
* iOS backup behavior.
* Keychain accessibility.
* Sensitive file storage.
* Application data retention.

Do not assume that deleting a local application record automatically removes all backup copies.

# 🗁 Screenshot and Screen Recording Protection

Some applications need to reduce the exposure of sensitive screens.

Android provides `FLAG_SECURE` for restricting screenshots and certain screen-capture operations.

iOS requires a different platform-specific approach for detecting or responding to screen capture and recording.

These controls have platform limitations and should not be treated as complete protection against information disclosure.

# 🗁 Security Testing

Security testing evaluates whether application controls work as intended.

Important testing areas:

* Authentication.
* Authorization.
* Secure storage.
* Network communication.
* Input validation.
* Dependency vulnerabilities.
* Deep links.
* WebViews.
* File handling.
* Data privacy.
* Native configuration.

Useful testing resources:

* OWASP MASVS.
* OWASP MASTG.
* Mobile application penetration testing.
* Static analysis.
* Dependency scanning.
* API security testing.

# 🗁 Static and Dynamic Analysis

**Static Application Security Testing (SAST)**

Analyzes source code without executing the application.

It can identify:

* Insecure coding patterns.
* Hardcoded secrets.
* Vulnerable dependencies.
* Potential data exposure.

**Dynamic Application Security Testing (DAST)**

Tests an application while it is running.

It can identify:

* Authentication weaknesses.
* Authorization failures.
* Insecure communication.
* Runtime vulnerabilities.
* Improper input handling.

Both approaches provide complementary security coverage.

# 🗁 Security Headers and Backend Protection

Backend security controls are essential even when the mobile application itself is secure.

Important HTTP security mechanisms include:

* HTTPS.
* Secure authentication cookies where applicable.
* Appropriate CORS policies for web-facing services.
* Rate limiting.
* Request validation.
* Content Security Policy for relevant web content.
* Secure error responses.

CORS is primarily a browser-enforced security mechanism. It should not be treated as an authorization control for native mobile applications.

# 🗁 Security Incident Handling

Security incidents may include:

* Exposed authentication tokens.
* Unauthorized account access.
* Leaked application credentials.
* Backend data exposure.
* Vulnerable third-party dependencies.
* Compromised signing credentials.

A response process should include:

1. Identify the incident.
2. Determine affected systems and users.
3. Contain the exposure.
4. Revoke compromised credentials.
5. Patch affected components.
6. Notify relevant stakeholders where required.
7. Investigate the root cause.
8. Verify remediation.
9. Document the incident.

# 🗁 Common Security Mistakes

**Storing tokens in AsyncStorage**

Ordinary AsyncStorage is not designed to provide secure credential storage.

**Hardcoding private API keys**

Values included in application bundles can be extracted.

**Trusting client-side authorization**

Users can modify application behavior and send requests independently.

**Disabling TLS verification**

This removes important protections against interception.

**Logging sensitive information**

Logs may expose credentials and personal information.

**Overusing permissions**

Unnecessary permissions increase privacy and security risks.

**Using outdated dependencies**

Known vulnerabilities may remain exploitable.

**Relying only on obfuscation**

Obfuscation does not protect secrets or replace server-side security.

**Ignoring native security**

JavaScript-level protections cannot replace Android and iOS security controls.

**Trusting device integrity checks completely**

Root and jailbreak detection can be bypassed and should not replace backend security.

# 🗁 React Native Security Checklist

* [ ] Store sensitive credentials using platform-backed secure storage.
* [ ] Never store plaintext passwords.
* [ ] Use secure authentication protocols.
* [ ] Protect refresh tokens.
* [ ] Use HTTPS for sensitive communication.
* [ ] Never disable TLS certificate validation.
* [ ] Enforce authorization on the backend.
* [ ] Validate all user input on the server.
* [ ] Avoid hardcoded private secrets.
* [ ] Restrict WebView navigation.
* [ ] Request only necessary permissions.
* [ ] Avoid sensitive information in logs.
* [ ] Keep dependencies updated.
* [ ] Review Android and iOS security configuration.
* [ ] Protect local databases and files.
* [ ] Validate deep links.
* [ ] Review backup behavior.
* [ ] Test release builds.
* [ ] Perform security testing.
* [ ] Monitor production security incidents.

# 🗁 Practical Exercises

**Exercise 1: Secure Token Storage**

Implement authentication token storage using `react-native-keychain` or Expo SecureStore.

Test storing, retrieving, and deleting tokens.

**Exercise 2: Authentication Workflow**

Build a login workflow using an authentication backend.

Implement secure token handling and logout.

**Exercise 3: API Authorization**

Create protected API endpoints.

Verify that users cannot access resources belonging to other users.

**Exercise 4: Input Validation**

Build a registration form.

Implement client-side validation and independent backend validation.

**Exercise 5: Secure WebView**

Create a WebView that accepts only approved HTTPS destinations.

Test invalid URLs and unexpected navigation attempts.

**Exercise 6: Dependency Audit**

Run dependency security checks.

Review vulnerable packages and apply appropriate updates.

**Exercise 7: Deep Link Validation**

Create a deep link workflow.

Validate incoming URLs and prevent unauthorized access to protected screens.

**Exercise 8: Secure Storage Review**

Inspect application storage.

Identify sensitive information that should be moved to platform-backed secure storage.

**Exercise 9: Android Security**

Review Android manifest permissions, network security configuration, and backup settings.

**Exercise 10: iOS Security**

Review Keychain usage, App Transport Security, data protection, and permission descriptions.

# 🗁 Official Documentation and Resources

* [React Native Security](https://reactnative.dev/docs/security)
* [OWASP Mobile Application Security](https://mas.owasp.org/)
* [OWASP Mobile Application Security Verification Standard](https://mas.owasp.org/MASVS/)
* [OWASP Mobile Application Security Testing Guide](https://mas.owasp.org/MASTG/)
* [React Native Keychain](https://github.com/oblador/react-native-keychain)
* [Expo SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)
* [Android Security](https://developer.android.com/privacy-and-security)
* [Android Keystore](https://developer.android.com/privacy-and-security/keystore)
* [Android Network Security Configuration](https://developer.android.com/privacy-and-security/security-config)
* [Apple Keychain Services](https://developer.apple.com/documentation/security/keychain_services)
* [Apple App Transport Security](https://developer.apple.com/documentation/bundleresources/information-property-list/nsapptransportsecurity)
* [Apple Platform Security](https://support.apple.com/guide/security/welcome/web)
* [OAuth 2.0](https://oauth.net/2/)
* [OpenID Connect](https://openid.net/developers/how-connect-works/)
* [Sentry React Native](https://docs.sentry.io/platforms/react-native/)

# 🗁 Key Takeaways

* Security must be implemented across JavaScript, native platforms, and backend services.
* Secure storage protects sensitive local credentials.
* AsyncStorage should not be used for authentication secrets.
* Android Keystore and iOS Keychain provide platform-backed security mechanisms.
* Authentication verifies identity, while authorization controls access.
* OAuth 2.0 with PKCE is an important mobile authentication pattern.
* HTTPS and TLS protect network communication.
* Client-side validation must be supported by backend validation.
* Private credentials should never be embedded in application bundles.
* WebViews and deep links require careful security controls.
* Biometric authentication should use platform security mechanisms.
* Dependency management and supply-chain security are essential.
* OWASP MASVS and MASTG provide valuable mobile security guidance.
* Obfuscation and device integrity checks are additional controls, not complete security solutions.
* Regular security testing and monitoring help maintain application security.
