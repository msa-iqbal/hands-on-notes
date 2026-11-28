# Android Filesystem Permissions

Android filesystem permissions control how applications and system processes access files, directories, and storage resources.

Android combines traditional Linux ownership and permission mechanisms with application sandboxing, SELinux policies, runtime permissions, and scoped storage.

Understanding these mechanisms is essential for Android application security, storage management, debugging, and system administration.

# 🗁 Android Permission Architecture

Android uses multiple security layers to control filesystem access.

The most important mechanisms include:

* Linux UID and GID ownership.
* Unix file permissions.
* Linux discretionary access control (DAC).
* SELinux mandatory access control (MAC).
* Android application sandboxing.
* Android runtime permissions.
* Scoped storage.
* Storage Access Framework permissions.

### 🖆 Permission architecture

```mermaid
flowchart TD
    A[Application Requests File Access] --> B[Linux UID and GID]
    B --> C[Unix File Permissions]
    C --> D[SELinux Policy]
    D --> E[Android Storage Restrictions]
    E --> F{Access Permitted?}
    F -->|Yes| G[Filesystem Operation]
    F -->|No| H[Permission Denied]
```

An operation must satisfy all applicable security restrictions. A granted Android runtime permission does not automatically bypass Linux permissions or SELinux policies.

# 🗁 Linux File Ownership

Linux filesystems associate files and directories with user and group ownership.

Each filesystem object normally has:

* Owner UID.
* Group GID.
* Permission bits.
* Additional security attributes where supported.

Android applications generally run under unique Linux UIDs.

This provides an important foundation for application isolation.

### 🖆 File ownership example

```bash
adb shell ls -l /data
```

Example output:

```text
drwxr-xr-x system system 4096 2026-11-28 system
drwx------ root   root   4096 2026-11-28 misc
drwxrwx--x system system 4096 2026-11-28 app
```

The actual ownership and permission values vary by Android version and device configuration.

### 🖆 UID and GID

| Identifier | Meaning |
|---|---|
| UID | User ID |
| GID | Group ID |
| EUID | Effective User ID |
| EGID | Effective Group ID |

The kernel uses process credentials when evaluating access to filesystem objects.

# 🗁 Android Application UID

Android assigns a Linux UID to each installed application.

The UID is used by the Linux kernel to isolate application processes and private files.

### 🖆 Application isolation

```mermaid
flowchart TD
    A[Android Kernel] --> B[Application A]
    A --> C[Application B]
    A --> D[Application C]

    B --> E[UID 10101]
    C --> F[UID 10102]
    D --> G[UID 10103]

    E --> H[Private Data A]
    F --> I[Private Data B]
    G --> J[Private Data C]
```

The UID values are illustrative. Actual application UIDs are assigned by Android.

### 🖆 Inspecting application UID

Using ADB:

```bash
adb shell dumpsys package com.example.app
```

The output includes package metadata and application identity information.

On supported Android versions, package information can also be inspected using:

```bash
adb shell pm list packages -U
```

This displays installed package names alongside their assigned UIDs.

# 🗁 Unix File Permissions

Linux uses permission bits to control access to files and directories.

There are three basic permission categories:

* Owner.
* Group.
* Others.

Each category can have three basic permissions:

| Permission | Symbol | Numeric value | Meaning |
|---|---|---:|---|
| Read | `r` | 4 | Read file contents or list directory entries |
| Write | `w` | 2 | Modify a file or directory entries |
| Execute | `x` | 1 | Execute a file or traverse a directory |

### 🖆 Permission representation

```text
-rwxr-xr--
```

This represents:

* Owner: read, write, execute.
* Group: read, execute.
* Others: read.

### 🖆 Permission structure

```mermaid
flowchart TD
    A[File Permissions] --> B[Owner]
    A --> C[Group]
    A --> D[Others]

    B --> E[Read Write Execute]
    C --> F[Read Write Execute]
    D --> G[Read Write Execute]
```

### 🖆 Numeric permissions

Numeric permissions are calculated by adding the permission values.

| Permission | Calculation | Numeric value |
|---|---|---:|
| `---` | 0 | 0 |
| `--x` | 1 | 1 |
| `-w-` | 2 | 2 |
| `-wx` | 2 + 1 | 3 |
| `r--` | 4 | 4 |
| `r-x` | 4 + 1 | 5 |
| `rw-` | 4 + 2 | 6 |
| `rwx` | 4 + 2 + 1 | 7 |

For example:

```bash
chmod 755 script.sh
```

This assigns:

* Owner: `rwx`.
* Group: `r-x`.
* Others: `r-x`.

# 🗁 File and Directory Permission Differences

Read, write, and execute permissions have different meanings depending on whether the filesystem object is a file or directory.

### 🖆 File permissions

| Permission | Meaning |
|---|---|
| Read | Read file contents |
| Write | Modify file contents |
| Execute | Execute the file when permitted |

### 🖆 Directory permissions

| Permission | Meaning |
|---|---|
| Read | List directory entries |
| Write | Create, delete, or rename entries, subject to other restrictions |
| Execute | Traverse or access entries within the directory |

A directory usually requires execute permission to access entries by name.

### 🖆 Example

```bash
ls -ld /data
```

This displays the directory's own permission information.

# 🗁 Special Permission Bits

Linux supports additional permission bits that affect file execution and directory behavior.

The three traditional special permission bits are:

* Set-user-ID (SUID).
* Set-group-ID (SGID).
* Sticky bit.

### 🖆 Set-user-ID

SUID causes an executable process to receive the effective UID of the file owner when the operating system honors this permission.

Example:

```bash
-rwsr-xr-x
```

The `s` in the owner's execute position indicates SUID.

### 🖆 Set-group-ID

SGID causes an executable process to receive the effective GID of the file group when applicable.

For directories, SGID commonly causes newly created entries to inherit the directory's group.

Example:

```bash
drwxr-sr-x
```

### 🖆 Sticky bit

The sticky bit on a directory restricts who can remove or rename entries within it.

In a sticky directory, removal or renaming is generally limited to the entry owner, directory owner, or a sufficiently privileged process.

Example:

```bash
drwxrwxrwt
```

The `/tmp` directory commonly uses this permission pattern on Linux systems.

# 🗁 Changing File Permissions

Linux provides several commands for managing filesystem permissions.

### 🖆 chmod

`chmod` changes file or directory permission bits.

Example:

```bash
chmod 644 document.txt
```

Symbolic permissions can also be used:

```bash
chmod u+x script.sh
chmod g-w document.txt
chmod o-r private.txt
```

### 🖆 chown

`chown` changes file ownership.

Example:

```bash
chown username document.txt
```

To change both owner and group:

```bash
chown username:groupname document.txt
```

### 🖆 chgrp

`chgrp` changes group ownership.

Example:

```bash
chgrp developers project.txt
```

These commands may be restricted on production Android devices and normally require sufficient privileges.

# 🗁 Android Application Sandbox

Android application sandboxing isolates application processes and private data.

Each application normally runs with its assigned Linux UID.

The kernel uses UID-based access controls to prevent unauthorized applications from accessing private files.

### 🖆 Sandbox model

```mermaid
flowchart TD
    A[Android Application Process] --> B[Application UID]
    B --> C[Linux Kernel Access Control]
    C --> D{Requested File}
    D -->|Own Private File| E[Access Allowed if Other Checks Pass]
    D -->|Another App Private File| F[Access Denied]
    D -->|Shared Content| G[Android Storage Rules]
```

### 🖆 Private application directory

An application's private storage commonly exists under:

```text
/data/user/0/<package-name>/
```

For example:

```text
/data/user/0/com.example.app/
```

The directory is protected by filesystem ownership and permission settings.

### 🖆 Inspecting application directory permissions

For a debuggable application:

```bash
adb shell run-as com.example.app ls -la
```

The `run-as` command executes the shell operation using the application's identity when the package supports debugging.

# 🗁 Android SELinux Permissions

SELinux stands for Security-Enhanced Linux.

Android uses SELinux to provide mandatory access control across processes and system resources.

Unlike traditional Unix permissions, SELinux policies can restrict operations even when normal UID and filesystem permission checks would otherwise allow them.

### 🖆 SELinux security model

```mermaid
flowchart TD
    A[Application Process] --> B[Process Security Context]
    B --> C[SELinux Policy]
    D[Target File] --> E[File Security Context]
    C --> F{Policy Allows Access?}
    E --> F
    F -->|Yes| G[Operation May Continue]
    F -->|No| H[Access Denied]
```

### 🖆 SELinux security contexts

SELinux labels processes and resources with security contexts.

A context commonly contains:

```text
user:role:type:level
```

For example, an Android application process may use a context resembling:

```text
u:r:untrusted_app:s0:c123,c456
```

The exact context depends on the process domain and Android security configuration.

### 🖆 Inspect SELinux status

```bash
adb shell getenforce
```

Possible results:

```text
Enforcing
```

or:

```text
Permissive
```

Production Android devices normally operate in enforcing mode.

### 🖆 Inspect process security context

```bash
adb shell ps -AZ
```

This displays process information with SELinux security contexts.

### 🖆 Inspect file security context

```bash
adb shell ls -Z /system
```

### 🖆 SELinux modes

| Mode | Behavior |
|---|---|
| Enforcing | Policy violations are blocked and logged |
| Permissive | Policy violations are logged but not blocked |
| Disabled | SELinux is not active; not a normal supported production configuration |

# 🗁 Android Runtime Permissions

Android runtime permissions control access to protected resources such as location, camera, microphone, contacts, and certain shared media.

Some permissions must be requested from the user while the application is running.

These permissions are different from Linux filesystem permission bits.

### 🖆 Permission categories

Android permissions are commonly classified into several protection levels.

| Category | Description |
|---|---|
| Normal | Low-risk access granted automatically during installation |
| Dangerous | Access to sensitive resources that generally requires user approval |
| Signature | Granted to applications signed with an appropriate certificate |
| Special access | Granted through dedicated system settings or approval workflows |

### 🖆 Runtime permission workflow

```mermaid
flowchart TD
    A[Application Needs Protected Resource] --> B[Check Permission]
    B --> C{Permission Granted?}
    C -->|Yes| D[Access Resource]
    C -->|No| E[Request Permission]
    E --> F[User Decision]
    F -->|Grant| D
    F -->|Deny| G[Handle Denied Access]
```

### 🖆 Declaring a permission

For example, an application that uses the camera can declare:

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

### 🖆 Requesting a runtime permission

Using the Activity Result API:

```kotlin
private val requestCameraPermission =
    registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->
        if (granted) {
            openCamera()
        } else {
            println("Camera permission denied")
        }
    }

fun requestCameraAccess() {
    requestCameraPermission.launch(
        Manifest.permission.CAMERA
    )
}
```

The application should explain why access is needed and handle denial without assuming that the permission will always be granted.

# 🗁 Android Storage Permissions

Storage permission requirements depend on the storage location and the Android version.

Modern Android applications should prefer application-specific storage, MediaStore, and the Storage Access Framework rather than unrestricted shared-storage access.

### 🖆 Important storage permissions

| Permission | Purpose |
|---|---|
| `READ_EXTERNAL_STORAGE` | Legacy shared-storage read access |
| `WRITE_EXTERNAL_STORAGE` | Legacy shared-storage write access |
| `READ_MEDIA_IMAGES` | Access images created by other applications |
| `READ_MEDIA_VIDEO` | Access videos created by other applications |
| `READ_MEDIA_AUDIO` | Access audio created by other applications |
| `MANAGE_EXTERNAL_STORAGE` | Special broad access to shared storage |

The `MANAGE_EXTERNAL_STORAGE` permission is a special access permission with significant privacy implications and is intended only for qualifying application use cases.

### 🖆 Android storage access evolution

| Android version | Storage-related development |
|---|---|
| Android 10 | Scoped storage introduced |
| Android 11 | Scoped storage enforcement expanded for applications targeting Android 11 |
| Android 13 | Granular image, video, and audio permissions introduced |
| Android 14 | Selected photo and video access introduced |

Exact behavior depends on target SDK, device version, and the selected storage API.

# 🗁 Scoped Storage Permissions

Scoped storage limits how applications access shared storage.

Applications normally access their own app-specific external files without broad storage permissions.

Access to shared media and documents is controlled through approved APIs and permission mechanisms.

### 🖆 Scoped storage access model

```mermaid
flowchart TD
    A[Android Application] --> B{Storage Requirement}
    B -->|Private Files| C[Internal Storage]
    B -->|App-Specific Files| D[App-Specific External Storage]
    B -->|Shared Media| E[MediaStore]
    B -->|User-Selected Documents| F[Storage Access Framework]

    C --> G[Application Data]
    D --> G
    E --> H[Authorized Media Access]
    F --> I[Selected Document Access]
```

### 🖆 Accessing user-selected files

The Storage Access Framework allows users to select files through a system interface.

The application receives a content URI and access permissions for the selected resource.

Example:

```kotlin
private val openDocument =
    registerForActivityResult(
        ActivityResultContracts.OpenDocument()
    ) { uri ->
        uri?.let {
            contentResolver.openInputStream(it)?.use { stream ->
                val content = stream.bufferedReader().readText()
                println(content)
            }
        }
    }

fun selectTextFile() {
    openDocument.launch(arrayOf("text/plain"))
}
```

This approach avoids requiring broad filesystem access for a user-selected document.

# 🗁 Content URI Permissions

Android uses content URIs to identify resources managed by content providers.

A content URI commonly follows this structure:

```text
content://authority/path/id
```

For example:

```text
content://media/external/images/media/123
```

Applications access content through `ContentResolver`.

### 🖆 Content URI access

```mermaid
flowchart TD
    A[Application] --> B[Content URI]
    B --> C[ContentResolver]
    C --> D[Content Provider]
    D --> E[Requested Resource]
```

### 🖆 Temporary URI permissions

An application may receive temporary read or write permission for a selected URI.

These permissions allow access without granting unrestricted access to the underlying storage.

### 🖆 Persistable URI permissions

Some Storage Access Framework operations allow applications to retain URI permissions across application restarts.

Example:

```kotlin
contentResolver.takePersistableUriPermission(
    uri,
    Intent.FLAG_GRANT_READ_URI_PERMISSION
)
```

The permission must have been granted as persistable by the original system operation.

# 🗁 Android File Access Restrictions

Android restricts access to sensitive filesystem locations.

Ordinary applications generally cannot directly access:

* Another application's private data.
* Protected system files.
* Restricted system configuration.
* Kernel-managed security resources.
* Sensitive application databases.

These restrictions are enforced through application identity, filesystem permissions, SELinux, and Android framework controls.

### 🖆 Access restriction example

```bash
adb shell ls /data/user/0
```

The shell user normally cannot list protected application-private directories on a production device.

For a debuggable application:

```bash
adb shell run-as com.example.app ls
```

This accesses the application directory using its own UID, subject to the package's debugging configuration and device security policy.

# 🗁 Permission Troubleshooting

Permission problems can occur when an application requests an unauthorized resource or attempts to access a protected filesystem location.

### 🖆 Common problems

| Problem | Possible cause |
|---|---|
| `Permission denied` | Insufficient filesystem permissions |
| `EACCES` | Access denied by filesystem or security policy |
| `SecurityException` | Android framework rejected an operation |
| Missing media files | Missing or limited media access |
| File not found | Incorrect path or unavailable storage |
| ADB access denied | Shell user lacks required privileges |
| SELinux denial | SELinux policy blocks the operation |

### 🖆 Inspect permission errors

Use Logcat:

```bash
adb logcat
```

Filter for access-related messages:

```bash
adb logcat | grep -i permission
```

Inspect SELinux-related messages:

```bash
adb logcat | grep -i avc
```

Inspect application package permissions:

```bash
adb shell dumpsys package com.example.app
```

### 🖆 Troubleshooting workflow

```mermaid
flowchart TD
    A[File Access Failure] --> B[Check File Path]
    B --> C[Inspect UID and GID]
    C --> D[Inspect Unix Permissions]
    D --> E[Check Android Runtime Permission]
    E --> F[Inspect SELinux Context]
    F --> G[Review Logcat]
    G --> H[Identify Root Cause]
    H --> I[Apply Correct Fix]
```

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect filesystem permissions

1. Connect an Android device or emulator.
2. Open an ADB shell.
3. Inspect permissions of `/system`, `/data`, and `/storage`.
4. Identify owner and group information.
5. Compare the permission bits.

```bash
adb shell
ls -ld /system
ls -ld /data
ls -ld /storage
```

### 🖆 Exercise: Inspect application UID

1. Install a test application.
2. Inspect its package information.
3. Find its assigned UID.
4. Compare the UID with another installed application.
5. Explain how UID isolation protects private data.

```bash
adb shell pm list packages -U
adb shell dumpsys package com.example.app
```

### 🖆 Exercise: Inspect SELinux contexts

1. Connect to an Android device.
2. Check SELinux mode.
3. Inspect process security contexts.
4. Inspect file security labels.
5. Compare the results.

```bash
adb shell getenforce
adb shell ps -AZ
adb shell ls -Z /system
```

### 🖆 Exercise: Implement runtime permission handling

1. Create an Android application.
2. Declare the camera permission.
3. Request the permission using the Activity Result API.
4. Handle granted and denied results.
5. Test the application with both outcomes.

### 🖆 Exercise: Test scoped storage

1. Create an application-specific file.
2. Create a shared image using MediaStore.
3. Open a document using the Storage Access Framework.
4. Compare the access mechanisms.
5. Identify which permissions are required for each operation.

### 🖆 Exercise: Troubleshoot permission errors

1. Attempt to access a protected directory using ADB.
2. Observe the permission error.
3. Inspect filesystem permissions.
4. Inspect SELinux status.
5. Review Logcat.
6. Explain why the operation was rejected.

# 🗁 Key Takeaways

* Android filesystem security builds on Linux ownership and permissions.
* UID and GID identify the user and group associated with filesystem operations.
* Unix permissions control read, write, and execute access.
* SUID, SGID, and sticky bits provide additional permission behavior.
* Android application sandboxing isolates private application data.
* SELinux provides mandatory access control.
* Runtime permissions control access to protected Android resources.
* Scoped storage restricts broad access to shared storage.
* MediaStore and the Storage Access Framework provide controlled content access.
* Content URIs identify resources managed by content providers.
* ADB, Logcat, and SELinux inspection commands help troubleshoot permission failures.

# 🗁 Knowledge Check

1. What is the difference between UID and GID?
2. What do read, write, and execute permissions mean?
3. How are numeric Linux permissions calculated?
4. What is the purpose of SUID?
5. What is the sticky bit?
6. How does Android application sandboxing work?
7. What is the difference between DAC and MAC?
8. What is SELinux?
9. What is the difference between normal and dangerous Android permissions?
10. What is scoped storage?
11. What is the purpose of a content URI?
12. How can ADB inspect an application's UID?
13. Which commands can inspect SELinux status and security contexts?
14. What is the difference between runtime permissions and filesystem permissions?

**You are ready to move on when:** you can explain Android's filesystem security model, inspect ownership and permission bits, understand SELinux enforcement, implement runtime permission handling, and troubleshoot storage access failures.
