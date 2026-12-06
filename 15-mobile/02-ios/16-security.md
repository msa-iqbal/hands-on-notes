# iOS Security

iOS security focuses on protecting application data, user privacy, authentication credentials, network communication, and application integrity.

A secure iOS application should protect sensitive information throughout its lifecycle, from data collection and transmission to storage and deletion.

Apple provides several security technologies and frameworks:

* **Keychain Services:** Secure storage for passwords, tokens, certificates, and cryptographic keys.
* **CryptoKit:** Modern cryptographic operations using Swift.
* **LocalAuthentication:** Biometric and device-passcode authentication.
* **App Transport Security (ATS):** Enforces secure network connections.
* **Secure Enclave:** Hardware-backed protection for cryptographic keys.
* **Data Protection:** Protects files using device encryption and access controls.
* **App Sandbox:** Isolates applications and restricts resource access.
* **Code Signing:** Verifies application identity and integrity.

# 🗁 Security Fundamentals

Application security involves protecting information and resources against unauthorized access, modification, disclosure, and misuse.

Important security principles include:

| Principle | Description |
|---|---|
| Confidentiality | Prevents unauthorized information disclosure |
| Integrity | Protects information against unauthorized modification |
| Availability | Ensures authorized users can access required resources |
| Authentication | Verifies the identity of a user or system |
| Authorization | Determines which resources an authenticated entity can access |
| Least privilege | Grants only the permissions necessary for an operation |
| Defense in depth | Uses multiple security layers |
| Privacy by design | Integrates privacy considerations throughout development |

# 🗁 iOS Security Architecture

iOS uses multiple security mechanisms to protect applications and user data.

```mermaid
flowchart TD
    A[iOS Security Architecture] --> B[Application Security]
    A --> C[Data Protection]
    A --> D[Network Security]
    A --> E[Authentication]
    A --> F[Platform Security]
    B --> G[App Sandbox and Code Signing]
    C --> H[Keychain and File Encryption]
    D --> I[TLS and App Transport Security]
    E --> J[Face ID and Touch ID]
    F --> K[Secure Boot and Secure Enclave]
```

Security should be implemented across application architecture rather than relying on a single security feature.

# 🗁 iOS Application Sandbox

The iOS sandbox isolates applications from one another.

Each application receives its own container and operates with restricted access to system resources.

An application generally cannot directly access another application's private files or memory.

The sandbox provides:

* Application-specific file storage.
* Restricted access to system resources.
* Controlled access to user information.
* Permission-based access to protected capabilities.
* Isolation between applications.

A simplified application container structure:

```text
MyApplication/
├── Documents/
├── Library/
│   ├── Application Support/
│   ├── Caches/
│   └── Preferences/
└── tmp/
```

| Directory | Purpose |
|---|---|
| Documents | User-generated documents and files that should persist |
| Library/Application Support | Application-managed persistent data |
| Library/Caches | Re-creatable cached data |
| Library/Preferences | Application preference storage |
| tmp | Temporary files |

The exact container layout is managed by iOS. Applications should use Foundation APIs instead of hardcoding container paths.

# 🗁 File System Protection

iOS provides file protection mechanisms that encrypt files and control when they can be accessed.

UIKit and Foundation expose file protection attributes.

Common protection levels:

| Protection Level | Behavior |
|---|---|
| `complete` | File is accessible only while the device is unlocked |
| `completeUnlessOpen` | Existing open files can remain accessible after locking, but new access is restricted |
| `completeUntilFirstUserAuthentication` | File becomes accessible after the first device unlock following a restart |
| `none` | No additional file protection class is applied through this attribute |

Use the strongest protection compatible with the application's requirements.

# 🗁 Applying File Protection

Example:

```swift
import Foundation

func saveSensitiveFile(
    data: Data,
    to url: URL
) throws {

    try data.write(
        to: url,
        options: [.atomic, .completeFileProtection]
    )
}
```

The `.completeFileProtection` option requests the strongest standard file protection class.

Files protected this way may be inaccessible while the device is locked.

# 🗁 File Protection Attributes

File protection can also be configured through file attributes.

```swift
try FileManager.default.setAttributes(
    [
        .protectionKey: FileProtectionType.complete
    ],
    ofItemAtPath: fileURL.path
)
```

Choose a protection class based on when the application needs to access the file, particularly during background execution.

# 🗁 Keychain Services

Keychain Services provides secure storage for small sensitive values.

Typical use cases include:

* Authentication tokens.
* Passwords.
* API credentials.
* Cryptographic keys.
* Certificates.
* Identity information.

Keychain data is protected by system-managed security mechanisms and access-control policies.

Do not use UserDefaults or ordinary application files to store sensitive authentication credentials.

# 🗁 Keychain vs UserDefaults

| Feature | Keychain | UserDefaults |
|---|---|---|
| Intended purpose | Sensitive information | Application preferences |
| Security | Protected by Keychain security mechanisms | Not designed for secret storage |
| Typical data | Tokens, passwords, keys | Theme, language, settings |
| Access control | Supports access-control policies | No equivalent secret access-control mechanism |
| Persistence | Can persist beyond application removal depending on circumstances | Application preference storage |

# 🗁 Saving Data in Keychain

Keychain operations use Security framework APIs.

```swift
import Foundation
import Security

enum KeychainError: Error {
    case unexpectedStatus(OSStatus)
    case invalidData
}

final class KeychainManager {

    func save(
        _ value: Data,
        forKey key: String
    ) throws {

        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
            kSecValueData as String: value,
            kSecAttrAccessible as String:
                kSecAttrAccessibleWhenUnlockedThisDeviceOnly
        ]

        let status = SecItemAdd(
            query as CFDictionary,
            nil
        )

        guard status == errSecSuccess else {
            throw KeychainError.unexpectedStatus(status)
        }
    }
}
```

This example inserts a new Keychain item. It does not overwrite an existing item.

# 🗁 Retrieving Data from Keychain

```swift
extension KeychainManager {

    func read(forKey key: String) throws -> Data? {

        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
            kSecReturnData as String: true,
            kSecMatchLimit as String: kSecMatchLimitOne
        ]

        var result: CFTypeRef?

        let status = SecItemCopyMatching(
            query as CFDictionary,
            &result
        )

        if status == errSecItemNotFound {
            return nil
        }

        guard status == errSecSuccess else {
            throw KeychainError.unexpectedStatus(status)
        }

        guard let data = result as? Data else {
            throw KeychainError.invalidData
        }

        return data
    }
}
```

The method returns `nil` when no matching item exists.

# 🗁 Updating Keychain Data

Use `SecItemUpdate` to update an existing item.

```swift
extension KeychainManager {

    func update(
        _ value: Data,
        forKey key: String
    ) throws {

        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key
        ]

        let attributes: [String: Any] = [
            kSecValueData as String: value
        ]

        let status = SecItemUpdate(
            query as CFDictionary,
            attributes as CFDictionary
        )

        guard status == errSecSuccess else {
            throw KeychainError.unexpectedStatus(status)
        }
    }
}
```

The update operation fails if the matching item does not exist.

# 🗁 Deleting Keychain Data

```swift
extension KeychainManager {

    func delete(forKey key: String) throws {

        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key
        ]

        let status = SecItemDelete(
            query as CFDictionary
        )

        guard
            status == errSecSuccess ||
            status == errSecItemNotFound
        else {
            throw KeychainError.unexpectedStatus(status)
        }
    }
}
```

Delete credentials when they are no longer needed, such as after a successful logout.

# 🗁 Keychain Accessibility

Keychain items support different accessibility classes.

| Accessibility | Behavior |
|---|---|
| `kSecAttrAccessibleWhenUnlocked` | Accessible while the device is unlocked |
| `kSecAttrAccessibleAfterFirstUnlock` | Accessible after the first unlock following restart |
| `kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly` | Requires a device passcode and does not migrate to another device |
| `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` | Accessible while unlocked and restricted to the current device |
| `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` | Accessible after first unlock and restricted to the current device |

Choose the accessibility class according to the application's security and background-access requirements.

# 🗁 Keychain Access Control

Keychain items can require user authentication before access.

The `SecAccessControl` API supports access-control policies.

Example:

```swift
import Security

var error: Unmanaged<CFError>?

guard let accessControl = SecAccessControlCreateWithFlags(
    nil,
    kSecAttrAccessibleWhenUnlockedThisDeviceOnly,
    [.biometryCurrentSet],
    &error
) else {
    throw error!.takeRetainedValue() as Error
}
```

The `.biometryCurrentSet` flag ties access to the currently enrolled biometric configuration.

Changes to biometric enrollment can invalidate access to protected items.

# 🗁 Face ID and Touch ID

iOS provides biometric authentication through the LocalAuthentication framework.

Supported authentication methods depend on device hardware and system configuration.

* Face ID.
* Touch ID.
* Device passcode fallback.

Use biometrics to authenticate a user locally before allowing access to protected application functionality.

# 🗁 LocalAuthentication Framework

Import the framework:

```swift
import LocalAuthentication
```

Create an authentication context:

```swift
let context = LAContext()
```

Check biometric availability:

```swift
var error: NSError?

let canEvaluate = context.canEvaluatePolicy(
    .deviceOwnerAuthenticationWithBiometrics,
    error: &error
)

if canEvaluate {
    print("Biometric authentication is available")
} else {
    print("Biometric authentication is unavailable")
}
```

Availability depends on device capabilities, enrollment, and security settings.

# 🗁 Face ID Authentication

```swift
import LocalAuthentication

func authenticateUser() async throws -> Bool {

    let context = LAContext()

    let reason = "Authenticate to access your account"

    return try await context.evaluatePolicy(
        .deviceOwnerAuthentication,
        localizedReason: reason
    )
}
```

The `.deviceOwnerAuthentication` policy allows the system to use available device-owner authentication, including the passcode when appropriate.

For biometric-only authentication, use `.deviceOwnerAuthenticationWithBiometrics`.

# 🗁 Biometric Authentication Policies

| Policy | Description |
|---|---|
| `.deviceOwnerAuthentication` | Uses available device-owner authentication methods |
| `.deviceOwnerAuthenticationWithBiometrics` | Requires biometric authentication |

Do not assume biometric authentication is always available.

Applications should handle:

* No biometric hardware.
* No enrolled biometrics.
* Authentication cancellation.
* Lockout.
* User fallback.
* System cancellation.
* Authentication failure.

# 🗁 Face ID Usage Description

Applications that access Face ID must provide the appropriate usage description in `Info.plist`.

```xml
<key>NSFaceIDUsageDescription</key>
<string>Face ID is used to authenticate access to your account.</string>
```

This is an `Info.plist` configuration example, not Swift source code.

# 🗁 Secure Enclave

The Secure Enclave is a dedicated security subsystem available on supported Apple devices.

It provides hardware-backed protection for sensitive cryptographic operations and keys.

Security capabilities include:

* Protected key generation.
* Cryptographic operations.
* Biometric-related security integration.
* Hardware-backed key protection.
* Isolation from the main application processor.

The Secure Enclave is not general-purpose storage for arbitrary application files.

# 🗁 Secure Enclave Key Generation

CryptoKit provides APIs for working with Secure Enclave-backed private keys on supported devices.

Example using a Secure Enclave P-256 signing key:

```swift
import CryptoKit

let privateKey = try SecureEnclave.P256.Signing.PrivateKey()

let publicKey = privateKey.publicKey
```

The private key is protected by the Secure Enclave and is not exposed as ordinary application data.

Secure Enclave support depends on the device and the cryptographic operation.

# 🗁 Cryptography with CryptoKit

CryptoKit provides modern cryptographic APIs for Swift.

It supports:

* Hashing.
* Message authentication codes.
* Symmetric encryption.
* Public-key cryptography.
* Digital signatures.
* Key derivation.

Import CryptoKit:

```swift
import CryptoKit
```

# 🗁 Cryptographic Hashing

Hashing converts input data into a fixed-size digest.

SHA-256 example:

```swift
import CryptoKit
import Foundation

let message = "Hello iOS Security"

let data = Data(message.utf8)

let digest = SHA256.hash(data: data)

let hash = digest
    .map { String(format: "%02x", $0) }
    .joined()

print(hash)
```

Hash functions are useful for integrity verification and cryptographic protocols.

A plain hash is not suitable for password storage because attackers can perform offline guessing attacks.

Use an appropriate password hashing algorithm on the authentication backend.

# 🗁 Message Authentication Codes

A Message Authentication Code (MAC) verifies message integrity and authenticity using a shared secret key.

CryptoKit provides HMAC.

```swift
import CryptoKit
import Foundation

let key = SymmetricKey(size: .bits256)

let message = Data("Important message".utf8)

let authenticationCode = HMAC<SHA256>.authenticationCode(
    for: message,
    using: key
)
```

Verify the message:

```swift
let isValid = HMAC<SHA256>.isValidAuthenticationCode(
    authenticationCode,
    authenticating: message,
    using: key
)
```

HMAC requires both parties to possess the same secret key.

# 🗁 Symmetric Encryption

Symmetric encryption uses the same secret key for encryption and decryption.

CryptoKit provides AES-GCM.

```swift
import CryptoKit
import Foundation

let key = SymmetricKey(size: .bits256)

let message = Data("Sensitive information".utf8)

let sealedBox = try AES.GCM.seal(
    message,
    using: key
)

let encryptedData = sealedBox.combined!
```

Decrypt the data:

```swift
let encryptedBox = try AES.GCM.SealedBox(
    combined: encryptedData
)

let decryptedData = try AES.GCM.open(
    encryptedBox,
    using: key
)

let originalMessage = String(
    data: decryptedData,
    encoding: .utf8
)
```

AES-GCM provides authenticated encryption, protecting both confidentiality and integrity.

The example uses a force unwrap for brevity. Production code should handle a missing combined representation safely.

# 🗁 Encryption Key Management

Encryption is only as secure as its key-management strategy.

Recommended practices:

* Generate cryptographically secure keys.
* Never hardcode secret keys in application source code.
* Store sensitive keys in Keychain where appropriate.
* Use Secure Enclave-backed keys when supported and suitable.
* Rotate keys when required.
* Restrict key access.
* Avoid logging key material.
* Separate encryption keys from encrypted data where possible.

# 🗁 Password Security

Applications should avoid storing plaintext passwords.

For applications using a backend authentication system:

* Send credentials over secure TLS connections.
* Authenticate against the backend.
* Store short-lived or refresh credentials securely.
* Use appropriate token rotation.
* Revoke sessions after logout.
* Avoid exposing passwords in logs or analytics.

Password hashing should generally be performed by the authentication backend using a password-specific algorithm such as Argon2id, scrypt, or bcrypt with suitable parameters.

Fast general-purpose hashes such as SHA-256 are not substitutes for password hashing.

# 🗁 Authentication and Authorization

Authentication verifies who a user is.

Authorization determines what an authenticated user can access.

Example:

```mermaid
flowchart TD
    A[User Opens Application] --> B[Authentication]
    B --> C{Identity Verified?}
    C -->|No| D[Reject Access]
    C -->|Yes| E[Authorization]
    E --> F{Permission Granted?}
    F -->|No| G[Access Denied]
    F -->|Yes| H[Allow Requested Operation]
```

Applications should enforce authorization on the backend for protected resources.

Hiding a button in the interface does not prevent a user from calling an API directly.

# 🗁 OAuth 2.0 and OpenID Connect

OAuth 2.0 is an authorization framework.

OpenID Connect (OIDC) adds an identity layer on top of OAuth 2.0.

Common concepts:

| Concept | Description |
|---|---|
| Authorization Server | Issues authorization tokens |
| Resource Server | Hosts protected APIs |
| Client | Application requesting access |
| Access Token | Authorizes access to protected resources |
| Refresh Token | Obtains new access tokens |
| ID Token | Communicates authenticated identity in OIDC |

For native applications, use the Authorization Code Flow with Proof Key for Code Exchange (PKCE).

Prefer an external user-agent such as the system browser for OAuth authorization rather than embedding credentials in a custom web view.

# 🗁 Secure Token Storage

Store authentication tokens in Keychain.

A typical authentication flow:

```mermaid
sequenceDiagram
    participant U as User
    participant A as iOS App
    participant S as Authorization Server
    participant K as Keychain

    U->>A: Sign In
    A->>S: Authorization Request
    S->>U: Authentication
    U->>S: Credentials
    S->>A: Authorization Response
    A->>S: Token Exchange with PKCE
    S->>A: Access and Refresh Tokens
    A->>K: Store Tokens
    A->>S: Authorized API Request
    S-->>A: Protected Resource
```

Use an established OAuth/OIDC library where possible to reduce implementation errors.

# 🗁 API Security

Applications frequently communicate with backend APIs.

Important security considerations include:

* HTTPS-only communication.
* Secure authentication.
* Authorization checks.
* Token expiration.
* Request validation.
* Rate limiting.
* Replay protection where needed.
* Secure error handling.
* Sensitive data minimization.

Never trust client-side validation alone.

The backend must independently validate requests and enforce business rules.

# 🗁 App Transport Security

App Transport Security (ATS) enforces secure networking requirements for standard URL Loading System connections.

ATS generally requires:

* HTTPS.
* Trusted certificates.
* Secure TLS configuration.
* Appropriate cipher suites.

Applications should avoid disabling ATS globally.

# 🗁 HTTPS Networking

Example:

```swift
import Foundation

func fetchData() async throws -> Data {

    let url = URL(
        string: "https://api.example.com/data"
    )!

    let (data, response) = try await URLSession.shared.data(
        from: url
    )

    guard let httpResponse = response as? HTTPURLResponse else {
        throw URLError(.badServerResponse)
    }

    guard (200...299).contains(httpResponse.statusCode) else {
        throw URLError(.badServerResponse)
    }

    return data
}
```

Use HTTPS for all sensitive application communication.

# 🗁 ATS Configuration

ATS exceptions can be configured through `Info.plist`.

Example of a domain-specific exception:

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSExceptionDomains</key>
    <dict>
        <key>legacy.example.com</key>
        <dict>
            <key>NSExceptionAllowsInsecureHTTPLoads</key>
            <true/>
        </dict>
    </dict>
</dict>
```

This example weakens transport security for the specified domain.

Avoid adding exceptions unless there is a documented technical requirement and a suitable remediation plan.

# 🗁 Certificate Validation

TLS certificate validation helps verify the identity of a remote server.

`URLSession` performs standard server-trust evaluation automatically.

Custom trust evaluation should only be implemented when necessary and should preserve proper certificate-chain and hostname validation.

Incorrect custom certificate validation can expose the application to man-in-the-middle attacks.

# 🗁 Certificate Pinning

Certificate or public-key pinning restricts which server certificates or public keys an application accepts.

It can provide additional protection in specific threat models.

However, pinning introduces operational complexity:

* Certificate rotation.
* Public-key changes.
* Backup pin management.
* Expiration handling.
* Emergency recovery.
* App update requirements.

Pinning should not replace normal TLS validation.

If implemented incorrectly, it can break connectivity or create security weaknesses.

# 🗁 Sensitive Data Protection

Sensitive data should be handled carefully throughout the application.

Examples include:

* Passwords.
* Authentication tokens.
* Personal information.
* Financial information.
* Health information.
* Private documents.
* Location data.

Recommended practices:

* Collect only necessary data.
* Minimize retention.
* Encrypt sensitive local files.
* Use Keychain for credentials.
* Avoid sensitive information in logs.
* Secure network communication.
* Delete data when no longer required.
* Apply appropriate access controls.

# 🗁 Preventing Sensitive Data Leakage

Avoid including secrets in:

* Application logs.
* Crash reports.
* Analytics events.
* URLs and query parameters.
* Clipboard contents.
* Debug output.
* Push notification payloads.
* Screenshots or previews where inappropriate.

Example of unsafe logging:

```swift
print("Access token: \(accessToken)")
```

Safer logging:

```swift
print("Authentication completed")
```

Production logging should avoid exposing personal or authentication information.

# 🗁 Secure Application Logging

Use structured logging with appropriate privacy controls.

```swift
import OSLog

let logger = Logger(
    subsystem: "com.example.myapp",
    category: "authentication"
)

logger.info("Authentication attempt started")

logger.error("Authentication failed")
```

Avoid logging credentials, session identifiers, private keys, or sensitive user information.

# 🗁 Privacy Permissions

iOS protects sensitive resources through permission controls.

Common permissions include:

| Capability | Usage Description Key |
|---|---|
| Camera | `NSCameraUsageDescription` |
| Microphone | `NSMicrophoneUsageDescription` |
| Location | `NSLocationWhenInUseUsageDescription` |
| Photo Library | `NSPhotoLibraryUsageDescription` |
| Contacts | `NSContactsUsageDescription` |
| Bluetooth | `NSBluetoothAlwaysUsageDescription` |
| Face ID | `NSFaceIDUsageDescription` |
| Calendars | `NSCalendarsUsageDescription` |

The exact required permission keys depend on the APIs and operating system versions used.

# 🗁 Requesting Permissions

Use the appropriate framework API to request authorization.

For location:

```swift
import CoreLocation

final class LocationManager: NSObject, CLLocationManagerDelegate {

    private let manager = CLLocationManager()

    override init() {
        super.init()

        manager.delegate = self
    }

    func requestLocationPermission() {
        manager.requestWhenInUseAuthorization()
    }
}
```

Request permissions only when the user needs the associated functionality.

Explain why the permission is necessary before presenting the system prompt.

# 🗁 Privacy Manifests

Privacy manifests allow developers to describe certain privacy-related practices associated with their applications and dependencies.

They can declare:

* Required-reason API usage.
* Collected data types.
* Tracking-related information.
* Privacy practices for supported software components.

Privacy manifests are not a substitute for proper permission handling or privacy policy disclosures.

Review Apple's current requirements when integrating third-party SDKs.

# 🗁 App Tracking Transparency

App Tracking Transparency (ATT) provides a system permission mechanism for tracking users across apps and websites owned by other companies.

Framework:

```swift
import AppTrackingTransparency
```

Request authorization:

```swift
ATTrackingManager.requestTrackingAuthorization { status in

    switch status {
    case .authorized:
        print("Tracking authorized")

    case .denied:
        print("Tracking denied")

    case .restricted:
        print("Tracking restricted")

    case .notDetermined:
        print("Authorization not determined")

    @unknown default:
        print("Unknown authorization status")
    }
}
```

Request ATT authorization when the application performs tracking that requires the user's permission.

Do not use alternative identifiers or techniques to circumvent the user's tracking choice.

# 🗁 Secure Data Storage

Choose storage mechanisms according to the sensitivity and purpose of the data.

| Data | Recommended Storage |
|---|---|
| Application preferences | UserDefaults |
| Authentication tokens | Keychain |
| Passwords | Avoid local plaintext storage; use secure authentication systems |
| Sensitive encryption keys | Keychain or Secure Enclave-backed mechanisms |
| Large private documents | Protected application files |
| Structured application records | Core Data or SwiftData with appropriate protection |
| Temporary files | Temporary storage with suitable lifecycle and protection |

# 🗁 UserDefaults Security

UserDefaults is designed for application preferences, not secret storage.

Example:

```swift
UserDefaults.standard.set(
    true,
    forKey: "darkModeEnabled"
)
```

Suitable values include:

* Theme preferences.
* Language selection.
* Interface configuration.
* Non-sensitive feature settings.

Do not store passwords, refresh tokens, or private cryptographic keys in UserDefaults.

# 🗁 Clipboard Security

The system pasteboard can expose copied information to other applications under applicable platform behaviors and permissions.

Avoid copying sensitive information unnecessarily.

For sensitive clipboard content, consider limiting its lifetime and using the pasteboard APIs' expiration options where supported.

# 🗁 Screenshot and App Switcher Privacy

Applications may need to prevent sensitive information from appearing in screenshots or the app switcher preview.

UIKit provides lifecycle notifications such as:

* `UIApplication.willResignActiveNotification`
* `UIApplication.didBecomeActiveNotification`

A sensitive interface can respond to these events by displaying a privacy overlay while the application is inactive.

Example:

```swift
import UIKit

final class PrivacyViewController: UIViewController {

    private let privacyOverlay = UIView()

    override func viewDidLoad() {
        super.viewDidLoad()

        privacyOverlay.backgroundColor = .systemBackground
        privacyOverlay.isHidden = true

        view.addSubview(privacyOverlay)

        privacyOverlay.translatesAutoresizingMaskIntoConstraints = false

        NSLayoutConstraint.activate([
            privacyOverlay.leadingAnchor.constraint(
                equalTo: view.leadingAnchor
            ),
            privacyOverlay.trailingAnchor.constraint(
                equalTo: view.trailingAnchor
            ),
            privacyOverlay.topAnchor.constraint(
                equalTo: view.topAnchor
            ),
            privacyOverlay.bottomAnchor.constraint(
                equalTo: view.bottomAnchor
            )
        ])

        NotificationCenter.default.addObserver(
            self,
            selector: #selector(applicationWillResignActive),
            name: UIApplication.willResignActiveNotification,
            object: nil
        )

        NotificationCenter.default.addObserver(
            self,
            selector: #selector(applicationDidBecomeActive),
            name: UIApplication.didBecomeActiveNotification,
            object: nil
        )
    }

    @objc private func applicationWillResignActive() {
        privacyOverlay.isHidden = false
    }

    @objc private func applicationDidBecomeActive() {
        privacyOverlay.isHidden = true
    }

    deinit {
        NotificationCenter.default.removeObserver(self)
    }
}
```

A production implementation should manage observer registration and privacy overlays according to the application's scene lifecycle.

# 🗁 Deep Link Security

Deep links allow applications to navigate to specific screens or resources.

They can also introduce security risks when untrusted input is accepted without validation.

Potential problems include:

* Unauthorized actions.
* Access to protected resources.
* Open redirects.
* Malformed URL handling.
* Exposure of sensitive parameters.
* Unsafe navigation.

Validate incoming URLs and enforce authorization before performing protected operations.

Example:

```swift
func handleDeepLink(_ url: URL) {

    guard url.scheme == "myapp" else {
        return
    }

    guard url.host == "profile" else {
        return
    }

    // Validate the remaining path and parameters.
    // Check authorization before displaying protected content.
}
```

A valid URL structure does not prove that the user is authorized to access the requested resource.

# 🗁 Universal Links

Universal Links associate a website domain with an iOS application.

They use an `apple-app-site-association` file hosted by the website.

Benefits include:

* Verified domain association.
* Direct application navigation.
* Web fallback behavior.
* Reduced dependence on custom URL schemes.

Universal Links should still validate incoming parameters and authorization requirements.

# 🗁 Application Integrity

Application integrity protects the application against unauthorized modification and misuse.

Relevant platform protections include:

* Code signing.
* Provisioning profiles.
* App sandboxing.
* Runtime security mechanisms.
* App Store distribution controls.

# 🗁 Code Signing

Code signing verifies the identity of the developer and helps ensure that application code has not been modified after signing.

Xcode manages signing through development certificates and provisioning profiles.

A provisioning profile associates:

* An application identifier.
* Signing certificates.
* Authorized devices where applicable.
* Entitlements.
* Distribution permissions.

# 🗁 Entitlements

Entitlements define capabilities granted to an application.

Examples include:

* Push Notifications.
* App Groups.
* Associated Domains.
* iCloud.
* Keychain Sharing.
* Background Modes.

Entitlements are part of the application's signed configuration.

Only request capabilities that the application actually needs.

# 🗁 App Attestation

App Attest is an Apple service that helps a backend assess whether requests originate from a legitimate instance of an application running on an Apple device.

It can help protect sensitive backend operations against certain forms of automated abuse and application impersonation.

A typical flow:

```mermaid
sequenceDiagram
    participant A as iOS Application
    participant D as DeviceCheck
    participant B as Backend

    A->>D: Generate App Attest Key
    D-->>A: Key Identifier
    A->>D: Generate Attestation
    D-->>A: Attestation Object
    A->>B: Send Key ID and Attestation
    B->>D: Validate Attestation
    D-->>B: Validation Result
    B-->>A: Register Trusted Application Instance
```

The backend must verify the attestation using Apple's documented process.

App Attest does not replace authentication, authorization, or normal API security.

# 🗁 DeviceCheck

DeviceCheck provides a mechanism for maintaining limited device-related state through Apple's service.

It can help applications identify certain device-level conditions without relying on invasive device fingerprinting.

Use DeviceCheck only for appropriate fraud-prevention or abuse-mitigation purposes.

# 🗁 Jailbreak and Runtime Integrity Considerations

A modified or compromised device may have a different security posture from a standard iOS device.

Applications sometimes perform runtime integrity checks to identify suspicious environments.

However:

* Jailbreak detection is not guaranteed.
* Checks can be bypassed.
* False positives can occur.
* Device modification does not automatically prove malicious behavior.

Do not treat client-side jailbreak detection as a reliable authorization mechanism.

Critical security decisions must be enforced by the backend.

# 🗁 Secure Coding Practices

Secure coding reduces the likelihood of common vulnerabilities.

Recommended practices:

* Validate all external input.
* Use parameterized database queries.
* Avoid unsafe deserialization.
* Handle errors without exposing sensitive details.
* Keep dependencies updated.
* Avoid hardcoded credentials.
* Use secure random number generation.
* Apply least privilege.
* Review third-party SDK permissions.
* Protect secrets in source control.
* Perform security testing before release.

# 🗁 Secure Random Number Generation

Use cryptographically secure random number generation for security-sensitive values.

CryptoKit provides secure random generation through `SymmetricKey`.

```swift
import CryptoKit

let key = SymmetricKey(size: .bits256)
```

Do not use predictable random-number generators for passwords, session tokens, cryptographic keys, or authentication challenges.

# 🗁 Third-Party Dependency Security

External libraries can introduce vulnerabilities or privacy risks.

Review dependencies for:

* Maintenance status.
* Security advisories.
* Permission requirements.
* Data collection practices.
* Network communication.
* Source availability.
* Dependency update history.

Use trusted package sources and regularly review dependency versions.

# 🗁 Security Testing

Security testing evaluates whether application protections work as intended.

Important testing areas include:

| Area | Test |
|---|---|
| Authentication | Invalid credentials and expired sessions |
| Authorization | Access to restricted resources |
| Keychain | Credential storage and deletion |
| Network | TLS configuration and certificate validation |
| Storage | Sensitive file protection |
| Input validation | Malformed and unexpected input |
| Deep links | Untrusted URL handling |
| Privacy | Permission and data collection behavior |
| Dependencies | Known vulnerabilities |
| Application integrity | Backend verification and attestation |

# 🗁 Security Threat Modeling

Threat modeling identifies assets, threats, attack surfaces, and suitable mitigations.

Example:

| Asset | Threat | Mitigation |
|---|---|---|
| Authentication token | Unauthorized extraction | Keychain storage |
| User records | Unauthorized API access | Backend authorization |
| Network requests | Interception | TLS and correct trust validation |
| Local documents | Unauthorized access | File protection |
| Cryptographic keys | Key extraction | Secure Enclave where appropriate |
| Deep links | Malicious navigation | Input validation and authorization |
| Application APIs | Automated abuse | Rate limiting and App Attest where suitable |

# 🗁 Security Development Lifecycle

Security should be integrated into every development phase.

```mermaid
flowchart TD
    A[Requirements] --> B[Threat Modeling]
    B --> C[Secure Architecture]
    C --> D[Secure Implementation]
    D --> E[Security Testing]
    E --> F[Release Review]
    F --> G[Production Monitoring]
    G --> H[Security Updates]
    H --> B
```

# 🗁 iOS Security Checklist

**Application Security**

* [ ] Understand iOS sandbox restrictions.
* [ ] Use appropriate application entitlements.
* [ ] Protect application files.
* [ ] Keep dependencies updated.
* [ ] Avoid hardcoded credentials.
* [ ] Validate all external input.

**Authentication**

* [ ] Use secure authentication protocols.
* [ ] Store tokens in Keychain.
* [ ] Implement appropriate token expiration.
* [ ] Support secure logout and token revocation.
* [ ] Use LocalAuthentication when appropriate.
* [ ] Enforce authorization on the backend.

**Data Protection**

* [ ] Encrypt sensitive local files.
* [ ] Use appropriate Keychain accessibility.
* [ ] Protect cryptographic keys.
* [ ] Avoid plaintext password storage.
* [ ] Avoid logging sensitive data.
* [ ] Delete unnecessary sensitive information.

**Network Security**

* [ ] Use HTTPS.
* [ ] Preserve App Transport Security.
* [ ] Validate server certificates correctly.
* [ ] Protect API credentials.
* [ ] Handle authentication failures.
* [ ] Apply backend authorization and rate limiting.

**Privacy**

* [ ] Request permissions only when necessary.
* [ ] Provide accurate usage descriptions.
* [ ] Minimize data collection.
* [ ] Review privacy manifests.
* [ ] Follow applicable ATT requirements.
* [ ] Protect sensitive information in notifications and logs.

**Testing and Release**

* [ ] Perform security testing.
* [ ] Review third-party dependencies.
* [ ] Validate deep links.
* [ ] Review application entitlements.
* [ ] Test Keychain behavior.
* [ ] Review crash and diagnostic logs for data leakage.
* [ ] Monitor security issues after release.

# 🗁 Official Documentation

* [Apple Platform Security](https://support.apple.com/guide/security/welcome/web)
* [Security Framework](https://developer.apple.com/documentation/security)
* [Keychain Services](https://developer.apple.com/documentation/security/keychain_services)
* [CryptoKit](https://developer.apple.com/documentation/cryptokit)
* [LocalAuthentication](https://developer.apple.com/documentation/localauthentication)
* [Secure Enclave](https://developer.apple.com/documentation/cryptokit/secure_enclave)
* [App Transport Security](https://developer.apple.com/documentation/bundleresources/information-property-list/nsapptransportsecurity)
* [Data Protection](https://developer.apple.com/documentation/uikit/protecting_the_user_s_privacy)
* [App Attest](https://developer.apple.com/documentation/devicecheck/establishing_your_app_s_integrity)
* [DeviceCheck](https://developer.apple.com/documentation/devicecheck)
* [App Tracking Transparency](https://developer.apple.com/documentation/apptrackingtransparency)
* [Universal Links](https://developer.apple.com/documentation/xcode/allowing_apps_and_websites_to_link_to_your_content)
