# Android Security

Android security combines operating-system protections, application-level controls, cryptographic mechanisms, secure communication, and secure development practices.

A secure Android application must protect:

* User credentials and personal information.
* Application data stored on the device.
* Communication between the application and backend services.
* Components exposed to other applications.
* Authentication tokens and cryptographic keys.
* Application integrity and release artifacts.

Security must be considered throughout the application lifecycle, from architecture and development to testing, deployment, and maintenance.

### 🖆 Security Objectives

| Objective | Description |
|---|---|
| Confidentiality | Prevent unauthorized access to sensitive information |
| Integrity | Prevent unauthorized modification of data |
| Availability | Keep application services and data accessible |
| Authentication | Verify the identity of a user or system |
| Authorization | Control what an authenticated identity can access |
| Accountability | Record security-relevant activities appropriately |

### 🖆 Security by Design

Important security principles include:

* **Least privilege:** Grant only the permissions and access necessary.
* **Defense in depth:** Use multiple independent security controls.
* **Secure defaults:** Disable unnecessary functionality by default.
* **Fail securely:** Deny access when validation or authorization fails.
* **Minimize attack surface:** Expose as few components and services as possible.
* **Input validation:** Treat external input as untrusted.
* **Data minimization:** Collect and retain only necessary information.

# 🗁 Android Security Architecture

Android provides multiple layers of protection that isolate applications and restrict access to system resources.

### 🖆 Application Sandbox

Every Android application normally runs under its own Linux user ID (UID).

The application sandbox provides process and filesystem isolation between applications.

```mermaid
flowchart TD
    A["Android Operating System"] --> B["Application Sandbox"]
    B --> C["Application A"]
    B --> D["Application B"]
    B --> E["Application C"]
    C --> F["Private Application Data"]
    D --> G["Private Application Data"]
    E --> H["Private Application Data"]
    C -. "Restricted access" .-> G
    D -. "Restricted access" .-> H
```

Applications cannot normally access another application's private data directly.

Cross-application communication must use authorized mechanisms such as:

* Intents.
* Binder IPC.
* Content Providers.
* Shared files through controlled URI permissions.
* Explicitly exposed services.

### 🖆 Linux UID and Process Isolation

Each application receives a unique Linux UID during installation.

The operating system uses this identity to enforce access restrictions on application processes and files.

Important characteristics:

* Applications normally run under separate UIDs.
* Private application directories are protected by filesystem permissions.
* Applications cannot freely inspect other application processes.
* Shared UID functionality is deprecated and should not be used for new applications.

### 🖆 SELinux

Security-Enhanced Linux (SELinux) provides mandatory access control.

It enforces additional security policies beyond traditional Linux user and group permissions.

Even when a process has a particular UID, SELinux can restrict what that process is allowed to access.

### 🖆 Application Signing

Every Android application must be digitally signed before installation or distribution.

Application signing provides:

* Application identity.
* Verification of application updates.
* Protection against unauthorized modification.
* A foundation for signature-level permissions.

Signing does not automatically encrypt application data or make an application immune to reverse engineering.

# 🗁 Android Permissions and Access Control

Android permissions control access to protected resources such as:

* Camera.
* Microphone.
* Location.
* Contacts.
* Notifications.
* Bluetooth.
* Media and files.

Use the least-privilege principle and request permissions only when a feature genuinely needs them.

### 🖆 Permission Categories

| Permission Type | Description |
|---|---|
| Normal | Low-risk access generally granted automatically |
| Dangerous | Access to sensitive resources requiring runtime approval |
| Signature | Granted when applications share an appropriate signing certificate |
| Special app access | Requires a separate system-controlled approval process |

### 🖆 Runtime Permission Example

Declare the required permission in `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

Request permission using the Activity Result API:

```kotlin
private val requestCameraPermission =
    registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->
        if (granted) {
            openCamera()
        } else {
            showPermissionExplanation()
        }
    }

private fun requestCameraAccess() {
    requestCameraPermission.launch(
        android.Manifest.permission.CAMERA
    )
}
```

The application should handle denial gracefully and avoid repeatedly requesting permissions without a valid reason.

### 🖆 Permission Best Practices

* Request permissions when the related feature is used.
* Explain why sensitive permissions are needed.
* Avoid requesting unnecessary permissions.
* Handle revoked permissions.
* Do not assume permission approval remains permanent.
* Prefer system-provided pickers and scoped access APIs where possible.

For a complete permission guide, see [Android Permissions](13-permissions.md).

# 🗁 Secure Android Manifest Configuration

The Android manifest declares application components, permissions, intent filters, and security-related configuration.

An incorrectly configured manifest can expose internal functionality to other applications.

### 🖆 Exported Components

An exported component can be accessed by other applications, subject to applicable permissions and platform restrictions.

Common component types include:

* Activities.
* Services.
* Broadcast Receivers.
* Content Providers.

Use `android:exported="false"` when a component does not need external access.

```xml
<activity
    android:name=".InternalActivity"
    android:exported="false" />

<service
    android:name=".InternalService"
    android:exported="false" />

<receiver
    android:name=".InternalReceiver"
    android:exported="false" />
```

### 🖆 Explicit Exported Configuration

For applications targeting Android 12 or higher, components with intent filters must explicitly declare `android:exported`.

An intentionally public deep-link activity might look like this:

```xml
<activity
    android:name=".DeepLinkActivity"
    android:exported="true">

    <intent-filter>
        <action android:name="android.intent.action.VIEW" />

        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />

        <data
            android:scheme="https"
            android:host="example.com" />
    </intent-filter>

</activity>
```

An exported component must validate every incoming intent and must not assume that its caller is trusted.

### 🖆 Component-Level Permissions

A component can require a permission before another application can access it.

```xml
<service
    android:name=".ProtectedService"
    android:exported="true"
    android:permission="com.example.permission.ACCESS_SERVICE" />
```

For custom permissions, consider using an appropriate protection level, such as `signature`, when access should be restricted to applications signed by the same certificate.

### 🖆 Content Provider Security

Content Providers can expose structured application data.

Protect providers by:

* Disabling external access when unnecessary.
* Requiring suitable permissions.
* Restricting accessible paths.
* Validating queries and input.
* Avoiding unrestricted file access.

```xml
<provider
    android:name=".SecureProvider"
    android:authorities="${applicationId}.provider"
    android:exported="false" />
```

### 🖆 Secure File Sharing with FileProvider

Do not expose private files through unrestricted filesystem paths.

Use AndroidX `FileProvider` to generate controlled content URIs.

Manifest configuration:

```xml
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false"
    android:grantUriPermissions="true">

    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/file_paths" />

</provider>
```

Example `res/xml/file_paths.xml`:

```xml
<paths>
    <files-path
        name="shared_files"
        path="shared/" />
</paths>
```

Share a file using a temporary URI permission:

```kotlin
val uri = FileProvider.getUriForFile(
    context,
    "${context.packageName}.fileprovider",
    file
)

val intent = Intent(Intent.ACTION_SEND).apply {
    type = "application/pdf"
    putExtra(Intent.EXTRA_STREAM, uri)
    addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
}

context.startActivity(
    Intent.createChooser(intent, "Share document")
)
```

Expose only the directories and files that recipients actually need.

# 🗁 Secure Inter-Process Communication

Android applications communicate through mechanisms such as Intents, Binder, Services, Broadcast Receivers, and Content Providers.

Every external communication boundary should be treated as untrusted.

### 🖆 Intent Security

Prefer explicit intents when communicating with known internal components.

```kotlin
val intent = Intent(
    this,
    DashboardActivity::class.java
)

startActivity(intent)
```

When receiving external intents:

* Validate action names.
* Validate URI schemes and hosts.
* Validate required extras.
* Reject unexpected values.
* Avoid trusting caller-provided identifiers or authorization claims.

### 🖆 PendingIntent Security

A `PendingIntent` allows another application or system component to execute an operation using the creator application's identity and permissions.

Use immutable PendingIntents by default.

```kotlin
val pendingIntent = PendingIntent.getActivity(
    context,
    100,
    Intent(context, DashboardActivity::class.java),
    PendingIntent.FLAG_IMMUTABLE or
        PendingIntent.FLAG_UPDATE_CURRENT
)
```

Use `FLAG_MUTABLE` only when a legitimate feature requires another party to modify the PendingIntent, such as certain notification reply workflows.

Never make a PendingIntent mutable without understanding the security implications.

### 🖆 Broadcast Receiver Security

For internal broadcasts:

* Prefer non-exported receivers.
* Use explicit broadcasts when possible.
* Validate received data.
* Protect sensitive broadcasts with appropriate permissions.

Registering a receiver dynamically:

```kotlin
ContextCompat.registerReceiver(
    context,
    receiver,
    IntentFilter("com.example.INTERNAL_EVENT"),
    ContextCompat.RECEIVER_NOT_EXPORTED
)
```

Use exported receiver behavior only when external applications genuinely need to communicate with it.

# 🗁 Secure Data Storage

Applications frequently store authentication tokens, preferences, cached responses, user information, and files.

Sensitive information must be stored using appropriate access controls and encryption.

### 🖆 Internal Storage

Internal application storage is private to the application by default.

```kotlin
val file = File(filesDir, "user-data.json")

file.writeText(
    """{"theme":"dark"}"""
)
```

Use internal storage for application-private files.

However, private storage alone does not protect data against every threat, such as a compromised device or an application-level vulnerability.

### 🖆 External Storage

External storage may have different access characteristics depending on the Android version and storage API.

Use scoped storage and the Storage Access Framework where appropriate.

Avoid storing sensitive application information in publicly accessible directories.

### 🖆 SharedPreferences and DataStore

Use DataStore for modern application preference storage.

Do not assume that ordinary preferences provide encryption.

For sensitive values, use an appropriate encryption design with keys protected by Android Keystore.

### 🖆 Android Keystore

Android Keystore allows applications to create and use cryptographic keys without directly exposing key material to application code.

Depending on device capabilities, keys may be protected by hardware-backed security.

Common use cases include:

* Encrypting sensitive local data.
* Protecting authentication credentials.
* Signing application-specific data.
* Requiring user authentication before key usage.

Conceptual key-generation example:

```kotlin
val keyGenerator = KeyGenerator.getInstance(
    KeyProperties.KEY_ALGORITHM_AES,
    "AndroidKeyStore"
)

val properties = KeyGenParameterSpec.Builder(
    "application_data_key",
    KeyProperties.PURPOSE_ENCRYPT or
        KeyProperties.PURPOSE_DECRYPT
)
    .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
    .setEncryptionPaddings(
        KeyProperties.ENCRYPTION_PADDING_NONE
    )
    .setKeySize(256)
    .build()

keyGenerator.init(properties)

val secretKey = keyGenerator.generateKey()
```

This creates a key in Android Keystore. A production implementation must also define key lifecycle, authentication requirements, ciphertext storage, error handling, and recovery behavior.

### 🖆 Encryption with AES-GCM

AES-GCM provides authenticated encryption.

It protects confidentiality and detects unauthorized ciphertext modification.

Important requirements:

* Generate a fresh, unpredictable 12-byte IV for each encryption operation.
* Never reuse an IV with the same key.
* Use a suitable authentication tag, commonly 128 bits.
* Store the IV alongside the ciphertext.
* Protect the encryption key using Android Keystore.
* Do not implement your own cryptographic algorithm.

Example encryption operation using a Keystore-backed key:

```kotlin
val cipher = Cipher.getInstance("AES/GCM/NoPadding")

cipher.init(
    Cipher.ENCRYPT_MODE,
    secretKey
)

val iv = cipher.iv

val encryptedData = cipher.doFinal(
    "Sensitive information".toByteArray()
)
```

The generated IV must be saved with the encrypted data so it can be supplied during decryption.

### 🖆 Backup and Sensitive Data

Review Android backup behavior before storing sensitive data.

Consider excluding:

* Authentication tokens.
* Private cryptographic material.
* Sensitive databases.
* Confidential user documents.

Use backup configuration rules appropriate to the application's supported Android versions.

Never assume that application-private files are automatically excluded from backup.

### 🖆 Secure Storage Best Practices

* Avoid storing passwords.
* Encrypt sensitive local data.
* Keep cryptographic keys out of source code.
* Use Android Keystore for key protection.
* Exclude sensitive data from inappropriate backups.
* Remove tokens and credentials during logout.
* Avoid unnecessary local copies of sensitive information.
* Prefer short-lived credentials when possible.

# 🗁 Secure Network Communication

Android applications commonly communicate with REST APIs, GraphQL services, authentication providers, and other backend systems.

Network communication must protect data against interception, modification, and impersonation.

### 🖆 HTTPS and TLS

Use HTTPS for all sensitive communication.

HTTPS provides encrypted communication and server authentication through TLS certificate validation.

Example:

```kotlin
val url = URL(
    "https://api.example.com/users"
)

val connection =
    url.openConnection() as HttpsURLConnection

connection.requestMethod = "GET"
connection.connectTimeout = 10000
connection.readTimeout = 10000

val responseCode = connection.responseCode
```

Use a maintained HTTP client such as OkHttp or Retrofit for production applications where appropriate.

### 🖆 Network Security Configuration

Create `res/xml/network_security_config.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>

<network-security-config>

    <base-config cleartextTrafficPermitted="false">

        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>

    </base-config>

    <debug-overrides>

        <trust-anchors>
            <certificates src="user" />
        </trust-anchors>

    </debug-overrides>

</network-security-config>
```

Configure it in `AndroidManifest.xml`:

```xml
<application
    android:networkSecurityConfig="@xml/network_security_config"
    android:usesCleartextTraffic="false">

</application>
```

The debug overrides allow user-installed certificates to be trusted in debuggable builds. They do not establish a production trust policy.

Production applications should use appropriate system trust anchors and should not broadly trust user-installed certificates unless there is a specific, justified requirement.

### 🖆 Certificate Validation

Never disable TLS certificate validation.

Avoid insecure implementations such as:

* Trust-all certificate managers.
* Hostname verifiers that always return `true`.
* Accepting invalid certificates.
* Ignoring SSL errors.
* Sending credentials over HTTP.

### 🖆 Certificate Pinning

Certificate or public-key pinning restricts which certificates or public keys an application accepts for a particular server.

It can reduce certain interception risks, but it introduces operational challenges:

* Certificate rotation.
* Key rotation.
* Backup pin management.
* Expiration and recovery.
* Service availability.

Do not apply pinning indiscriminately. Use it only with a maintained rotation and recovery strategy.

# 🗁 Authentication and Authorization

Authentication verifies identity. Authorization determines what an authenticated identity can access.

These controls must be implemented in the correct layer.

### 🖆 Secure Authentication

A typical authentication workflow:

```mermaid
sequenceDiagram
    participant U as User
    participant A as Android App
    participant B as Backend API
    participant D as Database

    U->>A: Submit credentials
    A->>B: Send credentials over HTTPS
    B->>D: Verify password hash
    D-->>B: Authentication result
    B-->>A: Access and refresh tokens
    A->>B: Request protected resource
    B->>B: Validate token and permissions
    B->>D: Retrieve authorized data
    B-->>A: Return response
```

### 🖆 Password Security

Do not store user passwords directly in the Android application.

Password verification should normally happen on the backend using an appropriate password-hashing algorithm.

Recommended password-hashing approaches include:

* Argon2id.
* scrypt.
* PBKDF2.

Use a unique salt for each password and appropriate parameters for the selected algorithm.

Fast general-purpose hashes such as SHA-256 should not be used alone for password storage.

### 🖆 OAuth 2.0 and OpenID Connect

For modern authentication integrations, use established identity protocols.

* **OAuth 2.0:** Delegated authorization.
* **OpenID Connect:** Authentication built on OAuth 2.0.
* **Authorization Code Flow with PKCE:** Recommended for native public clients.

Avoid embedding confidential OAuth client secrets in mobile application binaries.

### 🖆 Access and Refresh Tokens

Access tokens should generally have limited lifetimes.

Refresh tokens should be protected and handled according to the backend's rotation and revocation policy.

Best practices:

* Store tokens securely.
* Use HTTPS exclusively.
* Avoid logging tokens.
* Revoke or invalidate sessions during logout where supported.
* Handle token expiration.
* Implement refresh-token rotation where appropriate.
* Never trust a client-side role or permission claim without backend verification.

### 🖆 Backend Authorization

The backend must independently verify access to protected resources.

For example, hiding an administrative screen in Android does not prevent a user from directly calling an administrative API.

Every protected backend operation should validate the authenticated identity and its authorization to perform that operation.

### 🖆 Biometric Authentication

Use Android's BiometricPrompt for supported biometric authentication workflows.

Biometrics can be used to authorize access to cryptographic keys or sensitive application features.

Biometric approval on a device should not automatically be treated as proof of identity to a remote server.

# 🗁 WebView Security

WebView allows Android applications to display web content inside an application interface.

It introduces additional security considerations because it combines native application functionality with web technologies.

### 🖆 Secure WebView Configuration

```kotlin
webView.settings.apply {
    javaScriptEnabled = false
    allowFileAccess = false
    allowContentAccess = false
    mixedContentMode =
        WebSettings.MIXED_CONTENT_NEVER_ALLOW
}
```

Enable JavaScript only when required by trusted content.

### 🖆 Restrict Navigation

Restrict WebView navigation to expected domains and validate URLs before loading them.

```kotlin
override fun shouldOverrideUrlLoading(
    view: WebView,
    request: WebResourceRequest
): Boolean {

    val uri = request.url

    val trusted =
        uri.scheme == "https" &&
        uri.host == "example.com"

    return !trusted
}
```

A production implementation should also handle approved subdomains and redirects carefully.

### 🖆 JavaScript Interface Security

Avoid exposing native Java methods to untrusted web content through `addJavascriptInterface`.

A malicious page may attempt to invoke exposed functionality.

If a JavaScript bridge is required:

* Restrict content to trusted origins.
* Expose the smallest possible interface.
* Validate every argument.
* Avoid exposing sensitive operations.
* Do not load arbitrary external pages in the same WebView.

### 🖆 SSL Error Handling

Never allow an SSL certificate error to proceed simply to make a page load.

Reject invalid SSL connections and handle the failure appropriately.

### 🖆 WebView Best Practices

* Disable unnecessary JavaScript.
* Disable unnecessary file access.
* Prevent mixed-content loading.
* Restrict navigation to trusted domains.
* Use HTTPS.
* Avoid exposing sensitive native interfaces.
* Keep WebView and Android dependencies updated.
* Use Safe Browsing where supported.

# 🗁 Deep Links and App Links Security

Deep links allow external URLs to open specific application screens.

They can also introduce vulnerabilities when external input is trusted without validation.

### 🖆 Deep Link Validation

Validate:

* URI scheme.
* Host.
* Path.
* Query parameters.
* User identifiers.
* Resource identifiers.
* Redirect destinations.

Do not allow untrusted deep-link parameters to trigger privileged operations without authorization.

### 🖆 Android App Links

Android App Links use verified HTTPS domains to establish a trusted association between a website and an application.

Example manifest configuration:

```xml
<intent-filter android:autoVerify="true">

    <action android:name="android.intent.action.VIEW" />

    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />

    <data
        android:scheme="https"
        android:host="example.com" />

</intent-filter>
```

The associated website must publish:

`https://example.com/.well-known/assetlinks.json`

The file identifies the Android application and its signing certificate fingerprint.

Domain verification helps establish link ownership, but the application must still validate incoming paths and parameters.

# 🗁 Cryptography and Data Protection

Cryptography protects sensitive information when correctly implemented.

The most important requirement is to use established cryptographic libraries and algorithms rather than designing custom cryptographic systems.

### 🖆 Encryption vs Hashing

| Technique | Purpose | Reversible |
|---|---|---|
| Symmetric encryption | Protect confidential data | Yes, with the key |
| Asymmetric encryption | Public/private key operations | Depends on operation |
| Hashing | Verify data integrity or derive fingerprints | No |
| Password hashing | Secure password verification | No |
| Digital signatures | Verify authenticity and integrity | Verification only |

### 🖆 Cryptographic Best Practices

* Use AES-GCM for authenticated symmetric encryption.
* Use Android Keystore to protect cryptographic keys.
* Use secure random number generation.
* Never reuse a GCM nonce with the same key.
* Never hardcode private keys.
* Avoid custom encryption algorithms.
* Use modern TLS configurations.
* Separate encryption keys from encrypted data when practical.

### 🖆 Hardcoded Secrets

Never assume that a secret embedded in an APK or AAB is safe.

An attacker can inspect application binaries and extract:

* API keys.
* Private credentials.
* Database passwords.
* OAuth client secrets.
* Encryption keys.
* Internal service endpoints.

Obfuscation can make reverse engineering more difficult, but it does not turn a client-side secret into a secure secret.

Keep confidential credentials on trusted backend systems.

# 🗁 Device Integrity and Application Tampering

Android applications may run on rooted devices, modified operating systems, emulators, or compromised environments.

These environments can change the application's security assumptions.

### 🖆 Root Detection

Root detection can identify certain indicators of a modified device environment.

However:

* Detection methods can be bypassed.
* Root indicators can produce false positives.
* Device configurations vary.
* Root detection is not a reliable authorization boundary.

Do not depend exclusively on client-side root detection to protect sensitive backend operations.

### 🖆 Play Integrity API

Google Play Integrity API provides signals that help a backend evaluate application and device integrity.

A typical workflow:

```mermaid
sequenceDiagram
    participant A as Android App
    participant P as Play Integrity
    participant B as Backend
    participant G as Google Verification

    A->>P: Request integrity token
    P-->>A: Integrity token
    A->>B: Send token with request
    B->>G: Verify token
    G-->>B: Verified integrity information
    B->>B: Evaluate risk signals
    B-->>A: Allow or reject operation
```

Important considerations:

* Verify integrity tokens on the backend.
* Bind tokens to the relevant request using an appropriate request hash or nonce.
* Prevent replay attacks.
* Treat integrity results as risk signals rather than absolute proof.
* Define server-side policies for different integrity outcomes.

# 🗁 Application Signing and Release Security

Application signing establishes the identity of an Android application and allows the system to verify updates.

### 🖆 Signing Keys

Protect signing credentials carefully.

Never commit these files or secrets to source control:

* Keystore files.
* Signing passwords.
* Private signing keys.
* Production credential files.

Use a secure credential-management system for release automation.

### 🖆 Play App Signing

Google Play App Signing separates the upload key from the app signing key.

The developer signs uploaded application bundles with the upload key, while Google Play manages the app signing key used to distribute applications.

This arrangement helps protect the app signing key and supports managed signing-key operations.

### 🖆 Release Build Security

Before releasing an application:

* Use production signing credentials.
* Disable debugging.
* Remove test endpoints.
* Remove development credentials.
* Review exported components.
* Review application permissions.
* Enable appropriate code shrinking and obfuscation.
* Inspect dependencies.
* Verify network security configuration.
* Test the final release artifact.

# 🗁 Code Obfuscation and Dependency Security

Code obfuscation makes application code harder to inspect, while dependency security reduces exposure to known vulnerabilities.

### 🖆 R8 and Code Shrinking

R8 can:

* Remove unused code.
* Optimize application code.
* Obfuscate class and method names.
* Reduce application size.

Example Gradle configuration:

```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true

            proguardFiles(
                getDefaultProguardFile(
                    "proguard-android-optimize.txt"
                ),
                "proguard-rules.pro"
            )
        }
    }
}
```

Test release builds carefully because reflection, serialization, dependency injection, and native integrations may require appropriate keep rules.

### 🖆 Dependency Management

Third-party libraries can introduce vulnerabilities and supply-chain risks.

Recommended practices:

* Prefer maintained dependencies.
* Update vulnerable packages.
* Review dependency permissions and behavior.
* Remove unused dependencies.
* Monitor security advisories.
* Pin and verify dependency versions through appropriate build tooling.
* Use dependency vulnerability scanning.
* Maintain a Software Bill of Materials (SBOM) when required by the project.

# 🗁 Logging and Privacy Protection

Application logs and crash reports can unintentionally expose sensitive information.

Never log:

* Passwords.
* Access tokens.
* Refresh tokens.
* Session identifiers.
* Private keys.
* Full payment details.
* Sensitive personal information.

### 🖆 Logging Example

Avoid:

```kotlin
Log.d("Auth", "Access token: $accessToken")
```

Prefer:

```kotlin
Log.d("Auth", "Authentication completed")
```

### 🖆 Privacy Best Practices

* Collect only necessary personal data.
* Explain data collection clearly.
* Avoid sensitive information in notifications.
* Avoid exposing private information in screenshots.
* Handle clipboard data carefully.
* Restrict access to diagnostic information.
* Define appropriate retention and deletion policies.
* Protect analytics and crash-reporting integrations.

# 🗁 Threat Modeling

Threat modeling helps identify security risks before attackers discover them.

It involves identifying assets, entry points, trust boundaries, attackers, and potential attack paths.

### 🖆 STRIDE Model

| Threat | Meaning | Example |
|---|---|---|
| Spoofing | Pretending to be another identity | Forged authentication |
| Tampering | Unauthorized modification | Modified application data |
| Repudiation | Denying an action | Missing audit records |
| Information Disclosure | Exposing confidential data | Leaked access token |
| Denial of Service | Disrupting availability | API resource exhaustion |
| Elevation of Privilege | Gaining unauthorized access | Exploiting an exported service |

### 🖆 Threat Modeling Workflow

```mermaid
flowchart TD
    A["Identify Assets"] --> B["Identify Entry Points"]
    B --> C["Map Trust Boundaries"]
    C --> D["Identify Threats"]
    D --> E["Assess Risk"]
    E --> F["Design Security Controls"]
    F --> G["Test Mitigations"]
    G --> H["Review and Update"]
```

Perform threat modeling when:

* Designing authentication.
* Adding external integrations.
* Exposing application components.
* Introducing payment functionality.
* Handling sensitive user data.
* Changing the backend authorization model.

# 🗁 Android Security Testing

Security testing identifies weaknesses before attackers discover them.

Use a combination of static analysis, dynamic testing, dependency analysis, and manual review.

### 🖆 Static Analysis

Static analysis examines source code or application artifacts without executing the application.

Useful tools include:

* Android Lint.
* Android Studio inspections.
* MobSF static analysis.
* Semgrep.
* SonarQube.

### 🖆 Dynamic Analysis

Dynamic testing examines application behavior during execution.

Test areas include:

* Authentication and authorization.
* Network communication.
* Storage protection.
* Exported components.
* Intent handling.
* Deep links.
* WebView behavior.
* Session management.
* Runtime permissions.

### 🖆 Security Testing Tools

| Tool | Purpose |
|---|---|
| MobSF | Mobile application security assessment |
| OWASP ZAP | Web and API security testing |
| Burp Suite | HTTP traffic inspection and security testing |
| Android Lint | Android source and configuration analysis |
| Semgrep | Static code analysis |
| JADX | APK decompilation and inspection |
| adb | Android debugging and device interaction |
| OWASP MASVS | Mobile application security verification standard |
| OWASP MASTG | Mobile application security testing guide |

Use testing tools only against applications, devices, and systems you are authorized to assess.

### 🖆 OWASP Mobile Security

The OWASP Mobile Application Security Verification Standard (MASVS) provides security requirements for mobile applications.

The Mobile Application Security Testing Guide (MASTG) provides practical testing guidance.

Use the current OWASP documentation to select appropriate verification requirements for the application's risk profile.

# 🗁 Common Android Security Mistakes

| Mistake | Security Impact | Recommended Approach |
|---|---|---|
| Hardcoded API secrets | Credential extraction | Keep confidential secrets on backend |
| HTTP communication | Data interception | Use HTTPS and TLS |
| Exporting unnecessary components | Unauthorized access | Set `exported="false"` |
| Trusting external intents | Malicious input | Validate every incoming value |
| Storing plaintext credentials | Credential exposure | Use secure token and key storage |
| Logging authentication tokens | Session compromise | Redact sensitive data |
| Trust-all certificate manager | Man-in-the-middle attacks | Preserve certificate validation |
| Mutable PendingIntent without need | Intent manipulation | Prefer immutable PendingIntent |
| Unrestricted WebView | Web-based attacks | Restrict navigation and native bridges |
| Client-only authorization | Privilege escalation | Enforce authorization on backend |
| Ignoring dependency updates | Known vulnerabilities | Monitor and update dependencies |
| Relying only on root detection | Bypassable protection | Use layered, server-side controls |

# 🗁 Android Security Best Practices

### 🖆 Architecture

* Apply least privilege.
* Minimize exported components.
* Separate sensitive functionality.
* Validate every external input.
* Enforce authorization on the backend.
* Use defense in depth.
* Perform threat modeling.

### 🖆 Data Protection

* Protect sensitive files.
* Use Android Keystore.
* Encrypt sensitive local data.
* Avoid storing passwords.
* Secure authentication tokens.
* Review backup behavior.
* Remove sensitive information when no longer required.

### 🖆 Network Security

* Use HTTPS everywhere.
* Preserve TLS certificate validation.
* Disable unnecessary cleartext traffic.
* Avoid insecure certificate overrides.
* Protect API credentials.
* Validate backend authorization.

### 🖆 Application Security

* Keep dependencies updated.
* Enable appropriate R8 configuration.
* Protect signing credentials.
* Disable debugging in production.
* Review manifest configuration.
* Test the release artifact.
* Monitor security advisories.

### 🖆 Privacy

* Minimize data collection.
* Avoid sensitive logs.
* Protect notification content.
* Handle clipboard data carefully.
* Define retention policies.
* Provide appropriate data deletion mechanisms.

# 🗁 Secure Android Release Checklist

Use this checklist before publishing an application.

### 🖆 Manifest and Components

* [ ] All components have intentional exported settings.
* [ ] Internal services and receivers are not unnecessarily exported.
* [ ] Content Providers are appropriately protected.
* [ ] External intents are validated.
* [ ] File sharing uses controlled content URIs.
* [ ] Custom permissions use appropriate protection levels.

### 🖆 Storage and Cryptography

* [ ] Sensitive data is not stored in plaintext.
* [ ] Cryptographic keys are protected.
* [ ] No hardcoded private keys or passwords exist.
* [ ] AES-GCM IVs are never reused with the same key.
* [ ] Backup rules have been reviewed.
* [ ] Logout removes or invalidates relevant credentials.

### 🖆 Network and Authentication

* [ ] HTTPS is used for sensitive communication.
* [ ] Certificate validation is enabled.
* [ ] Cleartext traffic is disabled.
* [ ] Tokens are protected.
* [ ] Backend authorization is enforced.
* [ ] Authentication errors are handled safely.
* [ ] WebView navigation is restricted.

### 🖆 Build and Release

* [ ] Debugging is disabled in production.
* [ ] Production signing credentials are protected.
* [ ] Test endpoints and credentials are removed.
* [ ] R8 configuration has been tested.
* [ ] Dependencies have been reviewed.
* [ ] Security testing has been completed.
* [ ] Crash reporting does not expose sensitive data.

# 🗁 Practical Exercises

### 🖆 Exercise: Secure Manifest Configuration

Create an Android application containing:

* One internal Activity.
* One internal Service.
* One internal Broadcast Receiver.
* One public Deep Link Activity.

Configure exported properties correctly.

Verify that internal components cannot be accessed by unauthorized external applications.

### 🖆 Exercise: Secure File Sharing

Implement a FileProvider-based document-sharing feature.

Requirements:

* Store documents in internal application storage.
* Configure FileProvider paths.
* Generate content URIs.
* Grant temporary read permissions.
* Avoid exposing unrestricted filesystem paths.

### 🖆 Exercise: Network Security Configuration

Implement Network Security Configuration.

Requirements:

* Disable cleartext traffic.
* Use system certificate authorities.
* Allow user-installed certificates only in debuggable builds.
* Test HTTPS communication.
* Verify that invalid certificates are rejected.

### 🖆 Exercise: Secure Local Data

Implement secure storage for a sensitive application value.

Requirements:

* Generate a key using Android Keystore.
* Encrypt data using AES-GCM.
* Generate a fresh IV for each encryption.
* Store the IV and ciphertext.
* Decrypt and verify the original value.
* Handle key invalidation and decryption failures.

### 🖆 Exercise: Authentication Security

Implement a sample authentication workflow.

Requirements:

* Communicate with a backend over HTTPS.
* Use short-lived access tokens.
* Protect refresh tokens.
* Handle expired sessions.
* Enforce authorization on backend endpoints.
* Implement logout and token invalidation.

### 🖆 Exercise: WebView Security

Create a WebView screen that loads a trusted website.

Requirements:

* Restrict navigation to approved HTTPS domains.
* Disable unnecessary JavaScript.
* Disable unnecessary file access.
* Block mixed content.
* Reject SSL errors.
* Avoid exposing sensitive native methods.

### 🖆 Exercise: Security Assessment

Use MobSF and Android Lint to assess a test application.

Document:

* Exported components.
* Dangerous permissions.
* Hardcoded secrets.
* Insecure network configuration.
* Dependency vulnerabilities.
* Sensitive logging.
* Storage weaknesses.

Create a remediation report describing each finding, its risk, and the corrective action.

# 🗁 Official Documentation and References

### 🖆 Android Documentation

* [Android Security Best Practices](https://developer.android.com/privacy-and-security/security-best-practices)
* [Android Security](https://source.android.com/docs/security)
* [Application Sandbox](https://source.android.com/docs/security/app-sandbox)
* [Android Keystore System](https://developer.android.com/privacy-and-security/keystore)
* [Network Security Configuration](https://developer.android.com/privacy-and-security/security-config)
* [FileProvider](https://developer.android.com/reference/androidx/core/content/FileProvider)
* [App Links](https://developer.android.com/training/app-links)
* [Biometric Authentication](https://developer.android.com/identity/sign-in/biometric-auth)
* [Play Integrity API](https://developer.android.com/google/play/integrity)
* [App Signing](https://developer.android.com/studio/publish/app-signing)

### 🖆 Security Standards and Testing

* [OWASP MASVS](https://mas.owasp.org/MASVS/)
* [OWASP MASTG](https://mas.owasp.org/MASTG/)
* [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/)
* [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF)
* [Android Lint](https://developer.android.com/studio/write/lint)

# 🗁 Summary

Android provides a strong security foundation through application sandboxing, Linux permissions, SELinux, application signing, and platform security APIs.

However, platform protections cannot compensate for insecure application design.

A secure Android application should:

* Minimize its attack surface.
* Protect sensitive information.
* Validate external input.
* Use secure communication.
* Enforce authorization on the backend.
* Protect cryptographic keys.
* Secure application components.
* Test application behavior continuously.
* Maintain dependencies and security controls.

Security is an ongoing engineering responsibility, not a one-time release task.
