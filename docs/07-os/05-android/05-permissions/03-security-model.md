# Android Security Model

The Android Security Model is a collection of operating system mechanisms designed to protect applications, user data, system resources, and device integrity.

Android combines Linux kernel security, application sandboxing, permission enforcement, application signing, secure inter-process communication, and hardware-backed security features.

Its primary objective is to ensure that applications operate within defined security boundaries and cannot access protected resources without authorization.

# 🗁 Android Security Architecture

Android security is implemented across multiple layers.

Each layer provides specific protections, while the combined architecture establishes a defense-in-depth security model.

### 🖆 Security architecture layers

```mermaid
flowchart TD
    A[Application Security] --> B[Android Framework Security]
    B --> C[Application Sandbox]
    C --> D[Linux Kernel Security]
    D --> E[Hardware Security]
    E --> F[Secure Boot and Hardware Root of Trust]
```

### 🖆 Security layer responsibilities

| Layer | Security responsibility |
|---|---|
| Application | Secure coding, input validation, data protection |
| Android Framework | Permissions, component access, API restrictions |
| Application Sandbox | Isolate application processes and private data |
| Linux Kernel | Enforce process isolation and access control |
| Hardware | Protect cryptographic keys and sensitive operations |
| Boot Chain | Verify system integrity during startup |

# 🗁 Linux Kernel Security

Android uses the Linux kernel as its foundation.

The kernel provides fundamental security mechanisms that isolate processes and restrict access to system resources.

### 🖆 Linux security mechanisms

* Process isolation.
* User and group identities.
* File ownership and permissions.
* Linux capabilities.
* Seccomp system-call filtering.
* SELinux mandatory access control.
* Memory protection.
* Kernel-level resource enforcement.

### 🖆 Process isolation

Each Android application normally runs under a distinct Linux UID.

The kernel uses these identities to restrict access to files and resources owned by other applications.

```mermaid
flowchart TD
    A[Android Linux Kernel] --> B[Application Process A]
    A --> C[Application Process B]
    A --> D[Application Process C]
    B --> E[Private Application Data A]
    C --> F[Private Application Data B]
    D --> G[Private Application Data C]
```

Applications cannot normally access another application's private data directly.

# 🗁 Application Sandbox

Application sandboxing isolates applications from one another.

Android assigns each installed application an application identity and uses operating system security mechanisms to enforce access restrictions.

### 🖆 Sandbox characteristics

* Each application has a separate Linux UID.
* Private application data is protected by filesystem permissions.
* Application processes are isolated from unrelated applications.
* Access to protected system resources requires authorization.
* Applications communicate through controlled interfaces.

### 🖆 Application sandbox structure

```mermaid
flowchart TD
    A[Android Device] --> B[Application Sandbox]
    B --> C[Application A]
    B --> D[Application B]
    B --> E[Application C]
    C --> F[Private Files A]
    D --> G[Private Files B]
    E --> H[Private Files C]
```

### 🖆 Private application storage

An application can store private data in its internal storage directory.

Example:

```kotlin
val file = File(filesDir, "private-data.txt")

file.writeText("Application private information")
```

The file is stored in the application's private data area and is normally inaccessible to other applications.

### 🖆 Sandbox limitations

The sandbox does not eliminate every security risk.

Applications may still expose data through:

* Exported components.
* Insecure content providers.
* Improperly configured file sharing.
* Vulnerable network interfaces.
* Insecure inter-process communication.
* Shared storage.
* Application backups and debugging configurations.

Secure application design must protect these additional access paths.

# 🗁 Android UID and GID Security

Android uses Linux user IDs and group IDs to enforce access control.

### 🖆 UID

A UID identifies a Linux user.

Android normally assigns a unique application UID to each installed application.

### 🖆 GID

A GID identifies a Linux group.

Group membership can provide access to resources shared by authorized processes.

### 🖆 Inspecting application UID

ADB can display package information:

```bash
adb shell dumpsys package com.example.app
```

The output includes package metadata and application identity information.

### 🖆 Inspecting process identity

```bash
adb shell ps -A
```

To inspect a particular application process:

```bash
adb shell ps -A | grep com.example.app
```

The process information can include its user identity, process ID, and process name.

# 🗁 SELinux Security

Security-Enhanced Linux (SELinux) provides mandatory access control for Android.

It adds an additional security layer beyond traditional Linux ownership and file permissions.

Android uses SELinux policies to control which processes can access particular resources and perform specific operations.

### 🖆 SELinux enforcement model

SELinux evaluates access based on security contexts and policy rules.

Important concepts include:

* Subject: The process requesting access.
* Object: The resource being accessed.
* Security context: The security identity assigned to a subject or object.
* Policy: Rules determining whether an operation is allowed.

### 🖆 SELinux access flow

```mermaid
flowchart TD
    A[Process Requests Resource] --> B[Linux Kernel]
    B --> C[SELinux Policy Evaluation]
    C --> D{Operation Allowed?}
    D -->|Yes| E[Access Granted]
    D -->|No| F[Access Denied]
```

### 🖆 SELinux operating modes

| Mode | Description |
|---|---|
| Enforcing | Policy violations are blocked and logged |
| Permissive | Violations are logged but not blocked by SELinux |
| Disabled | SELinux protection is disabled; not a normal supported production configuration |

Production Android devices use SELinux enforcement.

### 🖆 Checking SELinux status

```bash
adb shell getenforce
```

Possible output:

```text
Enforcing
```

### 🖆 Inspecting security contexts

```bash
adb shell ls -Z /data
```

Process security contexts can be inspected using:

```bash
adb shell ps -AZ
```

### 🖆 SELinux benefits

* Restricts unauthorized system access.
* Limits the impact of compromised processes.
* Enforces security boundaries between services.
* Protects sensitive system resources.
* Provides defense beyond traditional discretionary access control.

# 🗁 Android Permission Enforcement

Android permissions control access to protected APIs and resources.

The Android framework and system services check whether an application has the required authorization.

### 🖆 Permission enforcement flow

```mermaid
flowchart TD
    A[Application Requests API] --> B[Framework or System Service]
    B --> C[Permission Check]
    C --> D{Permission Granted?}
    D -->|Yes| E[Perform Requested Operation]
    D -->|No| F[Reject Operation]
    F --> G[SecurityException or Error Result]
```

### 🖆 Permission enforcement responsibilities

* Verify application authorization.
* Restrict access to sensitive resources.
* Protect user information.
* Enforce runtime permission decisions.
* Apply special permission requirements.
* Support permission revocation.

Applications should never assume that a manifest declaration alone grants access to a protected resource.

# 🗁 Application Signing

Android applications must be digitally signed before installation.

Application signing establishes the identity of the application publisher and supports application update verification.

### 🖆 Signing purposes

* Identify the application publisher.
* Verify application package integrity.
* Support trusted application updates.
* Establish relationships between applications.
* Enable signature-level permissions.
* Support signing-based security mechanisms.

### 🖆 Application signing process

```mermaid
flowchart TD
    A[Application Source Code] --> B[Build APK or App Bundle]
    B --> C[Generate Signing Certificate]
    C --> D[Sign Application Package]
    D --> E[Verify Package Signature]
    E --> F[Install or Distribute Application]
```

### 🖆 Debug signing

During development, Android Studio normally uses a debug signing key.

Debug signing is intended for development and testing.

### 🖆 Release signing

Production applications should use a controlled release signing configuration.

The signing key must be protected because it is essential for maintaining application update identity.

### 🖆 Inspecting APK signatures

Android SDK Build Tools provide `apksigner`.

```bash
apksigner verify --verbose --print-certs app-release.apk
```

This command verifies the APK signature and displays certificate information.

# 🗁 Android Application Integrity

Application integrity ensures that installed application packages have not been modified in an unauthorized manner.

Android uses package signing and verification mechanisms to establish package authenticity.

### 🖆 Integrity mechanisms

* APK signing.
* Signature verification.
* Package Manager validation.
* Application update verification.
* Play Integrity API for supported integrity signals.

### 🖆 Play Integrity API

The Play Integrity API allows an application backend to obtain integrity-related signals about an application and its execution environment.

It can help evaluate whether:

* A request comes from a recognized application.
* The application installation is associated with an expected distribution channel.
* The device environment meets configured integrity criteria.

The API provides signals for risk assessment. It does not replace server-side authorization or application security controls.

# 🗁 Secure Inter-Process Communication

Android applications and system services communicate through inter-process communication (IPC).

Android Binder is a primary IPC mechanism used by the framework and system services.

### 🖆 Binder security

Binder supports security checks that allow services to identify calling processes and enforce authorization.

Applications should verify caller identity and permissions when exposing sensitive operations.

### 🖆 Binder communication flow

```mermaid
flowchart TD
    A[Application Process] --> B[Binder Proxy]
    B --> C[Binder Driver]
    C --> D[Binder Service]
    D --> E[Permission and Identity Checks]
    E --> F[Service Operation]
```

### 🖆 Secure IPC practices

* Verify caller permissions.
* Avoid unnecessary exported components.
* Validate all incoming data.
* Restrict access to sensitive operations.
* Use explicit intents when appropriate.
* Avoid exposing internal implementation details.

# 🗁 Android Application Components Security

Android applications expose functionality through components.

Each component has security properties that determine whether other applications can interact with it.

### 🖆 Activity security

Activities can be exposed to other applications through intent-based communication.

An Activity that should remain private should not be unnecessarily exported.

Example:

```xml
<activity
    android:name=".InternalActivity"
    android:exported="false" />
```

### 🖆 Service security

Services can perform operations on behalf of other application components.

An internal Service should generally remain private unless external communication is required.

```xml
<service
    android:name=".InternalService"
    android:exported="false" />
```

### 🖆 Broadcast receiver security

Broadcast receivers may receive messages from the system or other applications.

Sensitive receivers should be protected against unauthorized broadcasts.

```xml
<receiver
    android:name=".InternalReceiver"
    android:exported="false" />
```

### 🖆 Content provider security

Content providers expose structured data through a controlled interface.

They should use appropriate export settings and read/write permission restrictions.

```xml
<provider
    android:name=".SecureProvider"
    android:authorities="${applicationId}.provider"
    android:exported="false" />
```

### 🖆 Component security comparison

| Component | Security consideration |
|---|---|
| Activity | Control external launch access |
| Service | Restrict unauthorized service binding and operations |
| Broadcast Receiver | Validate and restrict incoming broadcasts |
| Content Provider | Protect exposed data and URI access |

# 🗁 Exported Components

An exported component can be accessed by other applications, subject to applicable access restrictions.

The `android:exported` attribute controls whether a component is available to external applications.

### 🖆 Exported component

```xml
<activity
    android:name=".PublicActivity"
    android:exported="true" />
```

### 🖆 Non-exported component

```xml
<activity
    android:name=".PrivateActivity"
    android:exported="false" />
```

### 🖆 Intent filters and exported status

For applications targeting Android 12 and later, components declaring intent filters must explicitly specify `android:exported`.

This avoids ambiguous component exposure during installation.

### 🖆 Exported component security risks

* Unauthorized activity launches.
* Unintended service access.
* Malicious broadcast delivery.
* Unauthorized data access.
* Intent injection.
* Privilege misuse.

Applications should expose components only when external access is required.

# 🗁 Secure Data Storage

Android provides multiple storage options with different security characteristics.

### 🖆 Internal storage

Internal application storage is private to the application under normal sandbox enforcement.

```kotlin
val file = File(filesDir, "account-data.json")

file.writeText(
    """{"account":"example"}"""
)
```

Internal storage is appropriate for application-private files.

### 🖆 Shared preferences

Shared preferences store small key-value datasets.

```kotlin
val preferences = getSharedPreferences(
    "application_settings",
    MODE_PRIVATE
)

preferences.edit()
    .putBoolean("enabled", true)
    .apply()
```

For sensitive data, use an appropriate cryptographic design rather than relying on private storage alone.

### 🖆 DataStore

Jetpack DataStore provides a modern approach to storing application preferences and structured data.

It does not automatically encrypt sensitive information.

### 🖆 Encrypted storage

Sensitive application data may require encryption using Android cryptographic APIs and securely managed keys.

Android Keystore can help protect cryptographic keys.

# 🗁 Android Keystore System

Android Keystore provides a system for generating and storing cryptographic keys.

Applications can use Keystore-backed keys without directly accessing the key material.

### 🖆 Keystore capabilities

* Generate cryptographic keys.
* Protect private key material.
* Perform cryptographic operations.
* Restrict key usage.
* Support hardware-backed key storage when available.
* Integrate with authentication requirements.

### 🖆 Keystore architecture

```mermaid
flowchart TD
    A[Android Application] --> B[Android Keystore API]
    B --> C[Keystore System Service]
    C --> D[Key Management]
    D --> E[Hardware-Backed Security When Available]
    E --> F[Cryptographic Operation]
    F --> G[Result Returned to Application]
```

### 🖆 Example: Generating an AES key

```kotlin
val keyGenerator = KeyGenerator.getInstance(
    KeyProperties.KEY_ALGORITHM_AES,
    "AndroidKeyStore"
)

val keyProperties = KeyGenParameterSpec.Builder(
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

keyGenerator.init(keyProperties)

val secretKey = keyGenerator.generateKey()
```

The generated key is managed by Android Keystore.

Applications should use authenticated encryption modes and follow current cryptographic recommendations.

# 🗁 Hardware-Backed Security

Android devices may include dedicated hardware security components.

Examples include:

* Trusted Execution Environment (TEE).
* StrongBox KeyMint implementations.
* Hardware-backed cryptographic key storage.
* Secure authentication hardware.

### 🖆 Trusted Execution Environment

A TEE is an isolated execution environment designed to protect sensitive operations from the normal operating system environment.

It can support cryptographic operations and other security-sensitive functionality.

### 🖆 StrongBox

StrongBox provides an isolated hardware security module implementation on supported devices.

It offers stronger isolation for certain cryptographic operations than software-only implementations.

### 🖆 Hardware security architecture

```mermaid
flowchart TD
    A[Android Application] --> B[Android Keystore]
    B --> C[KeyMint Interface]
    C --> D{Hardware Support Available?}
    D -->|Yes| E[TEE or StrongBox]
    D -->|No| F[Software-Backed Implementation]
    E --> G[Cryptographic Operation]
    F --> G
```

Hardware-backed security availability depends on the device and supported algorithms.

# 🗁 Secure Boot and Verified Boot

Android Verified Boot protects the integrity of the operating system during the boot process.

It establishes a chain of trust from a hardware-protected root of trust through the bootloader and verified system partitions.

### 🖆 Verified Boot process

```mermaid
flowchart TD
    A[Hardware Root of Trust] --> B[Bootloader Verification]
    B --> C[Boot Partition Verification]
    C --> D[System Partition Verification]
    D --> E[Verified Android Startup]
    B --> F[Verification Failure]
    C --> F
    D --> F
    F --> G[Device Integrity Handling]
```

### 🖆 Verified Boot responsibilities

* Verify bootloader stages.
* Validate signed boot images.
* Verify protected system partitions.
* Detect unauthorized system modifications.
* Support rollback protection.
* Establish system integrity before normal operation.

### 🖆 Bootloader locking

A locked bootloader generally enforces the device's verified boot chain.

Unlocking the bootloader may reduce device integrity guarantees and can trigger a data wipe.

# 🗁 Android File-Based Encryption

Android uses file-based encryption (FBE) to protect user data stored on supported devices.

FBE allows different files and directories to be encrypted using separate keys.

### 🖆 Encryption categories

| Category | Description |
|---|---|
| Device Encrypted (DE) | Data available during Direct Boot under applicable conditions |
| Credential Encrypted (CE) | Data protected until the user unlocks the device |

### 🖆 File-based encryption workflow

```mermaid
flowchart TD
    A[Device Startup] --> B[Device Encrypted Storage Available]
    B --> C[User Authentication]
    C --> D[Credential Encrypted Keys Available]
    D --> E[Protected User Data Accessible]
```

File-based encryption helps protect stored information when the device is powered off or has not been unlocked.

# 🗁 Network Security

Android applications frequently communicate with remote servers.

Network communication must protect sensitive data from interception and unauthorized modification.

### 🖆 Network security requirements

* Use HTTPS for sensitive network communication.
* Validate server certificates.
* Avoid transmitting credentials through insecure channels.
* Protect authentication tokens.
* Validate server responses.
* Avoid hardcoded secrets.
* Use appropriate network security configuration.

### 🖆 Network Security Configuration

Android supports XML-based network security configuration.

Example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>

    <base-config cleartextTrafficPermitted="false">

        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>

    </base-config>

</network-security-config>
```

Reference it from the application manifest:

```xml
<application
    android:networkSecurityConfig="@xml/network_security_config">

</application>
```

This configuration disables cleartext traffic for the defined base configuration and trusts system certificate authorities.

# 🗁 Application Data Protection

Applications frequently process sensitive information.

Examples include:

* Authentication credentials.
* Access tokens.
* Personal information.
* Financial information.
* Private documents.
* Communication records.

### 🖆 Data protection principles

* Store only necessary information.
* Encrypt sensitive data where appropriate.
* Protect cryptographic keys.
* Avoid logging secrets.
* Clear temporary sensitive data when no longer required.
* Restrict access to application files.
* Use secure communication protocols.
* Apply server-side access controls.

### 🖆 Sensitive data lifecycle

```mermaid
flowchart TD
    A[Collect Data] --> B[Validate Data]
    B --> C[Process Data]
    C --> D[Protect and Store]
    D --> E[Use When Authorized]
    E --> F[Delete When No Longer Needed]
```

# 🗁 Android Biometric Security

Android provides biometric authentication APIs for supported biometric hardware.

Biometric authentication can include:

* Fingerprint.
* Face recognition.
* Iris recognition on supported devices.

The AndroidX Biometric library provides a consistent application interface.

### 🖆 Biometric authentication flow

```mermaid
flowchart TD
    A[Application Requests Authentication] --> B[BiometricPrompt]
    B --> C[Device Authentication System]
    C --> D[User Authentication]
    D --> E{Authentication Result}
    E -->|Success| F[Authorized Operation]
    E -->|Failure| G[Reject Operation]
```

### 🖆 Example

```kotlin
val executor = ContextCompat.getMainExecutor(this)

val biometricPrompt = BiometricPrompt(
    this,
    executor,
    object : BiometricPrompt.AuthenticationCallback() {

        override fun onAuthenticationSucceeded(
            result: BiometricPrompt.AuthenticationResult
        ) {
            super.onAuthenticationSucceeded(result)

            Log.d(
                "Biometric",
                "Authentication successful"
            )
        }

        override fun onAuthenticationFailed() {
            super.onAuthenticationFailed()

            Log.d(
                "Biometric",
                "Authentication failed"
            )
        }
    }
)

val promptInfo = BiometricPrompt.PromptInfo.Builder()
    .setTitle("Authenticate")
    .setSubtitle("Verify your identity")
    .setAllowedAuthenticators(
        BiometricManager.Authenticators.BIOMETRIC_STRONG
    )
    .build()

biometricPrompt.authenticate(promptInfo)
```

For cryptographic operations, applications should consider authentication-bound Keystore keys rather than treating a successful biometric prompt as a universal authorization mechanism.

# 🗁 Android Security Updates

Android security updates address vulnerabilities in the operating system and supported components.

Security updates may be delivered through:

* Android platform updates.
* Android Security Bulletins.
* Google Play system updates.
* Google Play services updates.
* Manufacturer-specific firmware updates.

### 🖆 Security patch level

Android exposes the device security patch level.

ADB can inspect the value:

```bash
adb shell getprop ro.build.version.security_patch
```

Example output:

```text
2026-10-01
```

The value indicates the security patch level reported by the device.

# 🗁 Common Android Security Threats

### 🖆 Insecure data storage

Sensitive information is stored without appropriate protection.

Possible consequences:

* Credential exposure.
* Personal information leakage.
* Session theft.
* Unauthorized data access.

Mitigation:

* Use private storage.
* Encrypt sensitive data when appropriate.
* Protect cryptographic keys.
* Avoid storing unnecessary secrets.

### 🖆 Insecure communication

Applications transmit sensitive information through inadequately protected network channels.

Possible consequences:

* Traffic interception.
* Credential theft.
* Data manipulation.
* Session hijacking.

Mitigation:

* Use HTTPS.
* Validate certificates.
* Disable unnecessary cleartext traffic.
* Protect authentication tokens.

### 🖆 Component exposure

Applications expose internal components unnecessarily.

Possible consequences:

* Unauthorized operations.
* Data leakage.
* Intent injection.
* Privilege misuse.

Mitigation:

* Set `android:exported` explicitly.
* Validate incoming intents.
* Restrict sensitive component operations.
* Apply permission checks.

### 🖆 Improper permission handling

Applications access protected resources without checking current authorization.

Possible consequences:

* Application crashes.
* Unauthorized access attempts.
* Unexpected feature behavior.

Mitigation:

* Check permission status.
* Handle permission denial.
* Recheck permissions after returning from Settings.
* Follow least privilege.

### 🖆 Rooted-device risks

A rooted device may have a modified security environment.

Potential consequences include:

* Weakened sandbox enforcement.
* Modified system files.
* Exposure of application data.
* Altered operating system behavior.

Applications should not rely exclusively on root detection as a security control. Sensitive operations should also be protected through server-side validation and other independent mechanisms.

# 🗁 Android Security Testing

Security testing evaluates whether an application correctly implements security controls.

### 🖆 Static analysis

Static analysis examines source code and application configuration without executing the application.

Common inspection targets:

* Manifest declarations.
* Exported components.
* Hardcoded secrets.
* Insecure network configurations.
* Debug settings.
* Dependencies.
* Data storage patterns.

### 🖆 Dynamic analysis

Dynamic analysis evaluates application behavior while it is running.

Common inspection targets:

* Runtime permissions.
* Network requests.
* File access.
* IPC behavior.
* Authentication flows.
* Error handling.
* Sensitive data exposure.

### 🖆 Useful Android security tools

| Tool | Purpose |
|---|---|
| Android Studio | Development and debugging |
| ADB | Device inspection and testing |
| Logcat | Runtime log analysis |
| apksigner | APK signature verification |
| MobSF | Mobile application security analysis |
| JADX | APK and DEX code inspection |
| Frida | Dynamic instrumentation |
| Burp Suite | Authorized network security testing |

### 🖆 Security testing workflow

```mermaid
flowchart TD
    A[Obtain Application Package] --> B[Inspect Manifest]
    B --> C[Perform Static Analysis]
    C --> D[Install on Test Device]
    D --> E[Perform Dynamic Analysis]
    E --> F[Review Network and Storage]
    F --> G[Identify Vulnerabilities]
    G --> H[Fix and Retest]
```

Security testing should be performed on applications and devices for which testing is authorized.

# 🗁 Android Security Best Practices

### 🖆 Application development

* Validate all external input.
* Keep dependencies updated.
* Minimize exported components.
* Avoid unnecessary permissions.
* Use secure IPC patterns.
* Handle exceptions safely.
* Protect sensitive application data.

### 🖆 Data protection

* Use private application storage.
* Encrypt sensitive information where appropriate.
* Protect encryption keys with Android Keystore.
* Avoid logging credentials and tokens.
* Remove unnecessary sensitive data.

### 🖆 Network security

* Use HTTPS.
* Validate certificates.
* Disable cleartext traffic where possible.
* Protect session tokens.
* Enforce server-side authorization.

### 🖆 Device security

* Keep Android security updates current.
* Use secure screen-lock authentication.
* Protect the boot chain.
* Use hardware-backed security when available.
* Maintain verified boot integrity.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Application Sandbox

1. Create an Android application.
2. Store a file inside `filesDir`.
3. Inspect the application package using ADB.
4. Observe the application UID.
5. Examine the private storage structure on an authorized development device.
6. Compare the application sandbox with another installed application.

### 🖆 Exercise: Inspect SELinux

1. Connect an Android device through ADB.
2. Run `getenforce`.
3. Inspect file security contexts.
4. Inspect process security contexts.
5. Review available SELinux-related logs.
6. Explain the difference between discretionary and mandatory access control.

### 🖆 Exercise: Verify APK Signing

1. Generate a release APK.
2. Run `apksigner verify`.
3. Display certificate information.
4. Compare debug and release signing certificates.
5. Verify the package after rebuilding.
6. Document the signing process.

### 🖆 Exercise: Secure Application Storage

1. Store application-private information.
2. Generate a cryptographic key using Android Keystore.
3. Encrypt sensitive data.
4. Decrypt the data when needed.
5. Avoid writing plaintext secrets to logs.
6. Test behavior after application data is cleared.

### 🖆 Exercise: Inspect Exported Components

1. Create an Activity, Service, Receiver, and Provider.
2. Configure their exported properties.
3. Inspect the manifest.
4. Test access from another application.
5. Add appropriate access restrictions.
6. Verify that unauthorized access is rejected.

### 🖆 Exercise: Inspect Verified Boot

1. Connect an Android device through ADB.
2. Inspect boot-related device properties.
3. Check the device boot state.
4. Inspect the security patch level.
5. Review the relationship between bootloader state and verified boot.
6. Document the security properties of the device.

# 🗁 Key Takeaways

* Android security uses multiple layers of protection.
* Linux kernel security provides process isolation and access control.
* Application sandboxing separates application identities and private data.
* SELinux enforces mandatory access control.
* Android permissions restrict access to protected resources.
* Application signing establishes package identity and update trust.
* Binder IPC supports controlled communication between processes.
* Exported components must be configured carefully.
* Android Keystore protects cryptographic key material.
* Verified Boot helps protect operating system integrity.
* File-based encryption protects user data.
* Network security protects communication with remote services.
* Biometric APIs provide authentication capabilities.
* Security updates address vulnerabilities.
* Security testing identifies weaknesses before release.

# 🗁 Knowledge Check

1. What is the Android Security Model?
2. Why does Android use application sandboxing?
3. What is the purpose of Linux UID and GID?
4. What is SELinux?
5. What is the difference between DAC and MAC?
6. What are Android permission protection levels?
7. Why must applications be digitally signed?
8. What is the purpose of the Binder security model?
9. What does `android:exported` control?
10. What is Android Keystore?
11. What is the difference between TEE and StrongBox?
12. What is Android Verified Boot?
13. How does file-based encryption protect user data?
14. What is the purpose of Network Security Configuration?
15. How does BiometricPrompt work?
16. What is the difference between static and dynamic security analysis?
17. Why should applications not rely exclusively on root detection?
18. What is defense in depth?

**You are ready to move on when:** you can explain Android's layered security architecture, understand sandboxing and SELinux, protect application components and data, use Android Keystore, and identify common Android application security weaknesses.
