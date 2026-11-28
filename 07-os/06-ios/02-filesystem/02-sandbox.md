# iOS Application Sandbox

The iOS application sandbox is a security mechanism that isolates applications from one another and restricts their access to system resources, files, and sensitive information.

Each normally installed application operates within its own security boundary. The sandbox limits what an application can access, even when the application contains bugs or potentially malicious code.

The sandbox is a fundamental part of the iOS security architecture and works together with code signing, entitlements, file permissions, privacy authorization, and Data Protection.

# 🗁 What Is Application Sandboxing?

Application sandboxing is an operating system security technique that restricts an application's access to resources.

Instead of allowing every application to access the entire filesystem and system environment, iOS assigns each application a controlled execution environment.

An application can normally:

* Read and write its own container.
* Execute its authorized application code.
* Access public system APIs.
* Communicate through supported networking interfaces.
* Request access to protected resources.
* Share explicitly authorized resources.

An application cannot normally:

* Read another application's private container.
* Modify protected operating system files.
* Access arbitrary system processes.
* Bypass protected-resource authorization.
* Execute unauthorized code outside platform security rules.

### 🖆 Sandbox Architecture

```mermaid
flowchart TD
    A["iOS Device"]
    B["Application A"]
    C["Application B"]
    D["Application A Sandbox"]
    E["Application B Sandbox"]
    F["Protected System Resources"]
    G["System Authorization"]

    A --> B
    A --> C
    B --> D
    C --> E
    B --> G
    C --> G
    G --> F
```

Each application has its own isolated environment. Access to shared resources is controlled by the operating system.

# 🗁 Application Container

An application container is the filesystem area associated with an installed application.

It contains application-specific executable resources and data.

### 🖆 Container Structure

```text
Application Container/
├── Application.app/
├── Documents/
├── Library/
│   ├── Application Support/
│   ├── Caches/
│   └── Preferences/
└── tmp/
```

The container is managed by iOS. Its physical path is implementation-dependent and should not be hardcoded by applications.

### 🖆 Application Bundle

The application bundle contains the executable and resources required to run the application.

Typical contents include:

* Compiled executable.
* Application metadata.
* Frameworks.
* Images and other resources.
* Localization files.
* Interface resources.
* Asset catalogs.

The application bundle is normally treated as read-only at runtime.

### 🖆 Data Container

The data container stores application-generated and application-managed information.

It contains directories such as:

* Documents.
* Library.
* tmp.

Applications should use the appropriate directory for each type of data.

# 🗁 Sandbox Directory Responsibilities

Different directories have different storage purposes and lifecycle expectations.

### 🖆 Documents Directory

The Documents directory stores persistent user-facing documents.

Examples include:

* Created documents.
* Downloaded files intended for continued use.
* User-generated content.
* Files that should remain available between application launches.

Applications should avoid using Documents for temporary or easily recreated data.

### 🖆 Library Directory

The Library directory contains application support information and configuration data.

Common subdirectories include:

| Directory | Purpose |
|---|---|
| Application Support | Internal application data |
| Caches | Re-creatable cached resources |
| Preferences | Application preference storage |

The Library directory is intended primarily for application-managed data rather than ordinary user-facing documents.

### 🖆 Temporary Directory

The temporary directory stores short-lived files.

Examples include:

* Temporary downloads.
* Intermediate processing files.
* Generated previews.
* Temporary exports.

The operating system may remove temporary files when appropriate. Applications should not rely on them for permanent storage.

# 🗁 Sandbox Access Restrictions

The sandbox restricts filesystem operations according to application identity and authorization.

### 🖆 Private Container Access

An application can normally access its own container without additional user permission.

For example:

```swift
import Foundation

let documentsURL = FileManager.default.urls(
    for: .documentDirectory,
    in: .userDomainMask
).first!

print(documentsURL)
```

This returns the application's Documents directory.

### 🖆 Cross-Application Access

Applications cannot directly access another application's private container through ordinary filesystem APIs.

If applications need to exchange data, they must use supported mechanisms such as:

* App Groups.
* Share extensions.
* Document providers.
* Universal Links.
* Pasteboard.
* Other authorized system interfaces.

### 🖆 System Resource Access

Protected system resources are controlled by operating system security mechanisms.

Applications interact with these resources through public APIs and appropriate authorization.

# 🗁 App Groups

App Groups allow explicitly configured applications and extensions from the same development team to share selected data.

They provide a shared container that can be accessed by applications with the appropriate signed entitlements.

### 🖆 App Group Architecture

```mermaid
flowchart TD
    A["Main Application"]
    B["Shared App Group Container"]
    C["Share Extension"]
    D["Widget Extension"]
    E["Other Authorized Application"]

    A --> B
    C --> B
    D --> B
    E --> B
```

Only applications configured with the appropriate App Group entitlement can access that shared container.

### 🖆 App Group Configuration

In Xcode:

1. Open the project.
2. Select the application target.
3. Open Signing & Capabilities.
4. Add the App Groups capability.
5. Create or select an App Group identifier.
6. Enable the same group for each authorized target.

The group identifier commonly follows a reverse-domain naming convention.

Example:

```text
group.com.example.myapp
```

### 🖆 Accessing an App Group Container

Swift can obtain a shared container URL using `FileManager`.

```swift
import Foundation

if let sharedURL = FileManager.default.containerURL(
    forSecurityApplicationGroupIdentifier: "group.com.example.myapp"
) {
    print("Shared container:", sharedURL)
} else {
    print("Shared container unavailable")
}
```

The identifier must correspond to an App Group entitlement configured for the application.

# 🗁 Security-Scoped Resources

iOS supports controlled access to files outside an application's private container.

When a user selects an external document through a supported system interface, the application may receive a security-scoped URL.

This URL represents access granted by the system rather than unrestricted filesystem access.

### 🖆 Security-Scoped Access Lifecycle

```mermaid
flowchart TD
    A["User Selects External Document"]
    B["Application Receives URL"]
    C["Start Security-Scoped Access"]
    D{"Access Granted?"}
    E["Read or Modify Document"]
    F["Stop Security-Scoped Access"]
    G["Handle Access Failure"]

    A --> B
    B --> C
    C --> D
    D -->|"Yes"| E
    E --> F
    D -->|"No"| G
```

### 🖆 Starting Security-Scoped Access

```swift
import Foundation

func readDocument(at url: URL) throws -> String {
    let didStartAccessing =
        url.startAccessingSecurityScopedResource()

    defer {
        if didStartAccessing {
            url.stopAccessingSecurityScopedResource()
        }
    }

    return try String(
        contentsOf: url,
        encoding: .utf8
    )
}
```

The application should:

* Start access before using a security-scoped resource.
* Stop access when the operation is complete.
* Handle access failures.
* Avoid retaining access unnecessarily.

For long-term access to selected documents, applications may need to use security-scoped bookmarks where supported.

# 🗁 Document Provider Integration

Document providers allow applications to work with documents managed by external file providers.

The Files app can expose documents from supported locations, including cloud storage providers.

### 🖆 Document Access Flow

```mermaid
flowchart TD
    A["iOS Application"]
    B["Document Picker"]
    C["User Selects Document"]
    D["File Provider"]
    E["Authorized Document URL"]
    F["Application Reads or Modifies Document"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

Document providers allow applications to work with external files without requiring direct access to another application's private container.

# 🗁 Sandbox and Entitlements

Entitlements define capabilities that an application is authorized to use.

They are included in the signed application and help the operating system determine whether specific operations are permitted.

### 🖆 Common Sandbox-Related Capabilities

| Capability | Purpose |
|---|---|
| App Groups | Shared container access |
| Keychain Sharing | Shared Keychain access |
| Associated Domains | Approved application and website association |
| iCloud | Supported cloud storage capabilities |
| Network Extensions | Authorized network functionality |
| File Access | Access through supported file and document APIs |

An entitlement does not provide unrestricted filesystem access. The application remains subject to sandbox and other system security policies.

# 🗁 Sandbox and File Permissions

iOS uses filesystem permissions alongside sandbox restrictions.

Unix-style permissions describe access for:

* File owner.
* Group.
* Other users.

The main permission types are:

| Permission | Meaning |
|---|---|
| Read | Read file contents or list a directory |
| Write | Modify a file or directory |
| Execute | Execute a file or traverse a directory |

However, satisfying Unix permissions alone does not guarantee access. The application's sandbox identity and other security controls must also authorize the operation.

# 🗁 Sandbox and Data Protection

Sandboxing controls which resources an application can access. Data Protection controls the availability of protected file contents under different device lock conditions.

These mechanisms work together but solve different security problems.

### 🖆 Security Mechanism Comparison

| Mechanism | Main Responsibility |
|---|---|
| Sandbox | Restricts application resource access |
| File permissions | Controls filesystem operations |
| Data Protection | Protects file contents using cryptographic access controls |
| Keychain | Stores sensitive credentials and cryptographic material |
| Entitlements | Declares authorized application capabilities |
| Code Signing | Establishes code integrity and signing identity |

# 🗁 Inspecting Sandbox Behavior

Developers can examine application containers through supported Xcode development workflows.

### 🖆 Downloading an Application Container

For a development-installed application:

1. Connect an iOS device to the Mac.
2. Open Xcode.
3. Open the Devices and Simulators window.
4. Select the connected device.
5. Locate the installed application.
6. Use the supported container download option.

The downloaded container can be inspected on the development machine.

Availability depends on application installation type, device configuration, and Xcode capabilities.

### 🖆 Inspecting Container Contents

A downloaded application container may contain:

```text
Container/
├── App/
│   └── Application.app/
└── Data/
    ├── Documents/
    ├── Library/
    │   ├── Application Support/
    │   ├── Caches/
    │   └── Preferences/
    └── tmp/
```

This representation illustrates the common separation between application resources and writable application data.

### 🖆 Simulator Inspection

The iOS Simulator provides a convenient environment for inspecting application behavior during development.

Developers can use Xcode debugging tools and simulator filesystem locations to investigate application storage.

Simulator paths are implementation details and should not be embedded into application code.

# 🗁 Sandbox Security Best Practices

* Store application data inside the appropriate container directory.
* Keep sensitive credentials in Keychain.
* Apply suitable file protection classes.
* Use App Groups only when shared access is required.
* Use document providers for external documents.
* Handle security-scoped URLs correctly.
* Avoid hardcoding container paths.
* Do not assume temporary files will remain available.
* Validate data received from external documents.
* Avoid unnecessary shared storage.
* Use the least-privilege approach when designing application capabilities.

# 🗁 Common Sandbox Problems

| Problem | Possible Cause | Resolution |
|---|---|---|
| Cannot access another application's file | Sandbox restriction | Use a supported sharing mechanism |
| Shared container unavailable | Missing or incorrect App Group entitlement | Verify target capabilities |
| External document access fails | Security-scoped access not started | Start authorized access |
| File disappears | Data stored in temporary or cache directory | Use persistent storage |
| Permission denied | Resource authorization or access restriction | Verify access rights and authorization |
| Document becomes unavailable | External provider or file moved | Handle provider errors |
| Shared data is missing | Different App Group identifiers | Verify identifiers across targets |

### 🖆 Troubleshooting Workflow

```mermaid
flowchart TD
    A["Sandbox Access Failure"]
    B["Identify Requested Resource"]
    C["Determine Resource Ownership"]
    D["Check Application Container"]
    E["Verify Entitlements and Authorization"]
    F["Check Security-Scoped Access"]
    G["Inspect File Protection"]
    H["Correct Access Strategy"]
    I["Retest Application"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
```

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Application Container

Create an iOS application that prints its Documents, Library, Caches, and temporary directory URLs.

Create a file in each suitable directory and observe how the files behave after application termination and relaunch.

### 🖆 Exercise: Implement App Group Storage

Configure an App Group for an application and a widget extension.

Write a small text value from the main application and read it from the extension.

### 🖆 Exercise: External Document Access

Implement a document picker that allows users to select a text file.

Read the selected file using the authorized URL and handle access failures.

### 🖆 Exercise: Compare Storage Locations

Store sample data in:

* Documents.
* Application Support.
* Caches.
* tmp.
* Keychain.

Document the purpose, persistence expectations, and security characteristics of each storage mechanism.

# 🗁 Summary

The iOS application sandbox provides isolation between applications and restricts access to protected resources.

Important concepts include:

* Application containers.
* Application bundles and data containers.
* Documents, Library, Caches, and temporary directories.
* Filesystem access restrictions.
* App Groups.
* Security-scoped resources.
* Document provider integration.
* Entitlements.
* File permissions and Data Protection.
* Sandbox inspection and troubleshooting.

Understanding sandboxing helps developers build applications that follow iOS security boundaries while supporting controlled data sharing and external document access.

# 🗁 Further Learning

* Apple Platform Security: <https://support.apple.com/guide/security/welcome/web>
* App Sandbox: <https://developer.apple.com/documentation/security/app_sandbox>
* FileManager: <https://developer.apple.com/documentation/foundation/filemanager>
* App Groups: <https://developer.apple.com/documentation/xcode/configuring-app-groups>
* Document Picker: <https://developer.apple.com/documentation/uikit/uidocumentpicker>
* Security-Scoped Resources: <https://developer.apple.com/documentation/foundation/url>
* File Coordination: <https://developer.apple.com/documentation/foundation/nsfilecoordinator>
