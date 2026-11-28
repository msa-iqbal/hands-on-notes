# Android Runtime Permissions

Android Runtime Permissions are permissions that applications must request from users while the application is running.

They provide users with control over access to sensitive device resources and personal information.

Examples include:

* Camera access.
* Microphone access.
* Location access.
* Contacts access.
* Calendar access.
* Nearby devices.
* Notifications.
* Media and selected photos.

Android uses a permission system to protect sensitive resources and restrict unauthorized application access.

# 🗁 Understanding Android Permissions

Android applications run inside an application sandbox.

By default, an application has limited access to system resources and other applications' private data.

Permissions allow applications to request additional capabilities.

### 🖆 Permission architecture

```mermaid
flowchart TD
    A[Android Application] --> B[Request Permission]
    B --> C[Android Permission System]
    C --> D{Permission Required?}
    D -->|Yes| E[Display Permission Request]
    D -->|No| F[Grant Access According to Policy]
    E --> G{User Decision}
    G -->|Allow| H[Application Can Access Resource]
    G -->|Deny| I[Access Restricted]
```

### 🖆 Permission system responsibilities

* Protect sensitive user information.
* Control access to device hardware.
* Restrict access to shared resources.
* Allow users to grant or revoke permissions.
* Enforce application security boundaries.
* Provide permission-related APIs to applications.

# 🗁 Android Permission Categories

Android permissions are classified according to their protection level and the resources they protect.

### 🖆 Normal permissions

Normal permissions provide access to resources that present relatively low risk to user privacy.

They are generally granted automatically when declared in the manifest.

Examples include:

* Internet access.
* Network state information.
* Certain system-level capabilities.

### 🖆 Dangerous permissions

Dangerous permissions protect sensitive information or device capabilities.

They generally require runtime approval from the user.

Examples include:

* Camera.
* Microphone.
* Fine location.
* Contacts.
* Calendar.
* Certain media and sensor access.

### 🖆 Signature permissions

Signature permissions restrict access to applications signed with the same signing certificate as the application or package defining the permission.

They are commonly used for trusted application-to-application communication.

### 🖆 Special permissions

Some capabilities require special user approval through system settings rather than the standard runtime permission dialog.

Examples include:

* Displaying over other applications.
* Accessing all files.
* Managing certain system settings.
* Scheduling exact alarms under applicable platform requirements.

### 🖆 Permission category comparison

| Category | Approval mechanism | Typical use |
|---|---|---|
| Normal | Automatically granted according to platform policy | Basic system capabilities |
| Dangerous | Runtime user approval | Sensitive resources |
| Signature | Matching signing certificate | Trusted application communication |
| Special | Special system authorization | Privileged capabilities |

# 🗁 Declaring Permissions in AndroidManifest.xml

Applications declare required permissions in their manifest.

The declaration informs Android about the capabilities the application intends to use.

### 🖆 Example

```xml
<manifest>

    <uses-permission
        android:name="android.permission.CAMERA" />

    <uses-permission
        android:name="android.permission.RECORD_AUDIO" />

    <uses-permission
        android:name="android.permission.ACCESS_FINE_LOCATION" />

    <application>
        <!-- Application components -->
    </application>

</manifest>
```

Declaring a permission does not automatically grant dangerous permission access.

The application must request applicable runtime permissions from the user.

# 🗁 Runtime Permission Workflow

Runtime permissions follow a request-and-response process.

An application checks whether permission is already granted before requesting access.

### 🖆 Permission request flow

```mermaid
flowchart TD
    A[Application Needs Resource] --> B[Check Permission Status]
    B --> C{Permission Granted?}
    C -->|Yes| D[Access Resource]
    C -->|No| E[Explain Why Permission Is Needed]
    E --> F[Request Permission]
    F --> G[System Permission Dialog]
    G --> H{User Decision}
    H -->|Allow| D
    H -->|Deny| I[Handle Denial]
    I --> J[Continue Without Restricted Feature]
```

### 🖆 Important steps

1. Declare the required permission.
2. Check the current permission status.
3. Explain the feature that requires access.
4. Request permission when appropriate.
5. Handle the user's decision.
6. Provide an alternative when access is denied.

# 🗁 Checking Runtime Permission Status

Android provides `ContextCompat.checkSelfPermission()` through AndroidX Core.

It checks whether the application currently has a particular permission.

### 🖆 Example

```kotlin
val permission = Manifest.permission.CAMERA

val result = ContextCompat.checkSelfPermission(
    this,
    permission
)

if (result == PackageManager.PERMISSION_GRANTED) {

    Log.d("Permissions", "Camera permission granted")

} else {

    Log.d("Permissions", "Camera permission not granted")
}
```

### 🖆 Permission status constants

| Constant | Meaning |
|---|---|
| `PackageManager.PERMISSION_GRANTED` | Permission is granted |
| `PackageManager.PERMISSION_DENIED` | Permission is not granted |

Always check permission status before accessing protected resources.

# 🗁 Requesting Runtime Permissions

AndroidX Activity Result APIs provide a modern approach to requesting runtime permissions.

They replace the older permission callback pattern for new application development.

### 🖆 Single permission request

```kotlin
class MainActivity : AppCompatActivity() {

    private val cameraPermissionLauncher =
        registerForActivityResult(
            ActivityResultContracts.RequestPermission()
        ) { isGranted ->

            if (isGranted) {

                openCamera()

            } else {

                Log.d(
                    "Permissions",
                    "Camera permission denied"
                )
            }
        }

    private fun requestCameraPermission() {

        cameraPermissionLauncher.launch(
            Manifest.permission.CAMERA
        )
    }

    private fun openCamera() {
        Log.d("Camera", "Camera access is available")
    }
}
```

### 🖆 Important elements

| Element | Responsibility |
|---|---|
| `registerForActivityResult()` | Registers a permission result callback |
| `RequestPermission()` | Creates a contract for one permission |
| `launch()` | Starts the permission request |
| `isGranted` | Indicates whether permission was granted |

Register Activity Result launchers unconditionally during Activity or Fragment initialization, before the component reaches its started state.

# 🗁 Requesting Multiple Permissions

An application may need multiple permissions for a particular feature.

Android provides `RequestMultiplePermissions()` to request several permissions together.

### 🖆 Example

```kotlin
class MainActivity : AppCompatActivity() {

    private val permissionsLauncher =
        registerForActivityResult(
            ActivityResultContracts.RequestMultiplePermissions()
        ) { permissions ->

            val cameraGranted =
                permissions[Manifest.permission.CAMERA] == true

            val audioGranted =
                permissions[Manifest.permission.RECORD_AUDIO] == true

            if (cameraGranted && audioGranted) {

                Log.d(
                    "Permissions",
                    "All requested permissions granted"
                )

            } else {

                Log.d(
                    "Permissions",
                    "Some permissions were denied"
                )
            }
        }

    private fun requestPermissions() {

        permissionsLauncher.launch(
            arrayOf(
                Manifest.permission.CAMERA,
                Manifest.permission.RECORD_AUDIO
            )
        )
    }
}
```

### 🖆 Multiple permission flow

```mermaid
flowchart TD
    A[Request Multiple Permissions] --> B[Android Permission System]
    B --> C[User Reviews Request]
    C --> D[Permission Results]
    D --> E[Camera Granted?]
    D --> F[Microphone Granted?]
    E --> G[Evaluate Feature Requirements]
    F --> G
    G --> H[Enable Supported Features]
```

Applications should evaluate each permission independently because users may grant some permissions and deny others.

# 🗁 Explaining Permission Requirements

Applications should explain why a permission is needed when the user may not understand its purpose.

Android provides `shouldShowRequestPermissionRationale()` through the Activity API.

### 🖆 Example

```kotlin
private fun explainCameraPermission() {

    if (
        shouldShowRequestPermissionRationale(
            Manifest.permission.CAMERA
        )
    ) {

        AlertDialog.Builder(this)
            .setTitle("Camera Permission")
            .setMessage(
                "Camera access is required to capture photos."
            )
            .setPositiveButton("Continue") { _, _ ->
                requestCameraPermission()
            }
            .setNegativeButton("Cancel", null)
            .show()

    } else {

        requestCameraPermission()
    }
}
```

### 🖆 Rationale behavior

| Situation | Typical behavior |
|---|---|
| First request | Rationale is generally not required |
| User previously denied | Rationale may be appropriate |
| Permission restricted by policy | Normal request may not be sufficient |
| Permission permanently unavailable through normal prompting | Guide the user to application settings when appropriate |

A `false` result from `shouldShowRequestPermissionRationale()` does not prove that the permission has never been requested. It can also indicate that the system will no longer show the standard permission dialog.

# 🗁 Handling Permission Denial

Users can deny permission requests.

Applications must handle denial without crashing or assuming that access is available.

### 🖆 Example

```kotlin
private fun handleCameraPermission(isGranted: Boolean) {

    if (isGranted) {

        openCamera()

    } else {

        Toast.makeText(
            this,
            "Camera permission is required for this feature",
            Toast.LENGTH_SHORT
        ).show()
    }
}
```

### 🖆 Recommended denial handling

* Keep the application usable when possible.
* Explain the unavailable feature.
* Provide alternative functionality.
* Avoid repeatedly requesting denied permissions.
* Respect the user's decision.
* Direct users to settings when manual permission changes are necessary.

# 🗁 Opening Application Permission Settings

Users can manually manage application permissions through Android Settings.

Applications can open their application details page.

### 🖆 Example

```kotlin
private fun openAppSettings() {

    val intent = Intent(
        Settings.ACTION_APPLICATION_DETAILS_SETTINGS,
        Uri.fromParts("package", packageName, null)
    )

    startActivity(intent)
}
```

The user can review and change available permissions from the application information screen.

Applications should recheck permission status when returning from Settings because the user may have changed it.

# 🗁 Camera Runtime Permission

Camera access is protected by the `CAMERA` permission.

### 🖆 Manifest declaration

```xml
<uses-permission
    android:name="android.permission.CAMERA" />
```

### 🖆 Requesting camera access

```kotlin
private val cameraLauncher =
    registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->

        if (granted) {
            Log.d("Camera", "Permission granted")
        } else {
            Log.d("Camera", "Permission denied")
        }
    }

private fun requestCamera() {

    cameraLauncher.launch(
        Manifest.permission.CAMERA
    )
}
```

The application should access the camera only after verifying that permission is granted.

# 🗁 Location Runtime Permissions

Android provides several location permission options.

| Permission | Description |
|---|---|
| `ACCESS_COARSE_LOCATION` | Approximate location |
| `ACCESS_FINE_LOCATION` | Precise location |
| `ACCESS_BACKGROUND_LOCATION` | Location access while the application is in the background, subject to platform rules |

### 🖆 Manifest declaration

```xml
<uses-permission
    android:name="android.permission.ACCESS_COARSE_LOCATION" />

<uses-permission
    android:name="android.permission.ACCESS_FINE_LOCATION" />
```

### 🖆 Requesting location permissions

```kotlin
private val locationLauncher =
    registerForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { permissions ->

        val approximateGranted =
            permissions[
                Manifest.permission.ACCESS_COARSE_LOCATION
            ] == true

        val preciseGranted =
            permissions[
                Manifest.permission.ACCESS_FINE_LOCATION
            ] == true

        when {
            preciseGranted -> {
                Log.d("Location", "Precise location available")
            }

            approximateGranted -> {
                Log.d("Location", "Approximate location available")
            }

            else -> {
                Log.d("Location", "Location permission denied")
            }
        }
    }
```

### 🖆 Important location considerations

* Users may grant approximate location without precise location.
* Applications should work with approximate location when it satisfies the feature requirements.
* Background location requires additional consideration and a separate permission flow on applicable Android versions.
* Location access should be requested only when necessary.

# 🗁 Microphone Runtime Permission

Microphone access is protected by the `RECORD_AUDIO` permission.

### 🖆 Manifest declaration

```xml
<uses-permission
    android:name="android.permission.RECORD_AUDIO" />
```

### 🖆 Requesting microphone permission

```kotlin
private val microphoneLauncher =
    registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->

        if (granted) {

            Log.d(
                "Microphone",
                "Microphone access granted"
            )

        } else {

            Log.d(
                "Microphone",
                "Microphone access denied"
            )
        }
    }

private fun requestMicrophone() {

    microphoneLauncher.launch(
        Manifest.permission.RECORD_AUDIO
    )
}
```

Microphone access should be checked again before beginning an audio-recording operation.

# 🗁 Contacts Runtime Permission

Contact information is protected by runtime permissions.

Common permissions include:

* `READ_CONTACTS`
* `WRITE_CONTACTS`

### 🖆 Manifest declaration

```xml
<uses-permission
    android:name="android.permission.READ_CONTACTS" />

<uses-permission
    android:name="android.permission.WRITE_CONTACTS" />
```

### 🖆 Requesting contact access

```kotlin
private val contactsLauncher =
    registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->

        if (granted) {

            Log.d(
                "Contacts",
                "Contact access granted"
            )

        } else {

            Log.d(
                "Contacts",
                "Contact access denied"
            )
        }
    }

private fun requestContacts() {

    contactsLauncher.launch(
        Manifest.permission.READ_CONTACTS
    )
}
```

For selecting individual contacts, prefer the appropriate system contact-selection contract when broad contact access is unnecessary.

# 🗁 Media Runtime Permissions

Android provides media-related permissions for accessing shared media files.

Modern Android versions use more granular media permissions.

### 🖆 Common media permissions

| Permission | Resource |
|---|---|
| `READ_MEDIA_IMAGES` | Images |
| `READ_MEDIA_VIDEO` | Videos |
| `READ_MEDIA_AUDIO` | Audio files |
| `READ_MEDIA_VISUAL_USER_SELECTED` | User-selected visual media access on supported Android versions |

### 🖆 Manifest declaration

```xml
<uses-permission
    android:name="android.permission.READ_MEDIA_IMAGES" />

<uses-permission
    android:name="android.permission.READ_MEDIA_VIDEO" />

<uses-permission
    android:name="android.permission.READ_MEDIA_AUDIO" />
```

### 🖆 Android version differences

| Android version | Media access approach |
|---|---|
| Android 12 and earlier | `READ_EXTERNAL_STORAGE` for applicable shared media access |
| Android 13 | Granular image, video, and audio permissions |
| Android 14 and later | Supports selected-photo access and additional granular media access behavior |

Applications should declare only the permissions required by their supported Android versions and features.

For one-time or user-directed media selection, prefer the Android Photo Picker when possible. It can provide access to selected media without requesting broad library permissions.

# 🗁 Notification Runtime Permission

Android 13 introduced the `POST_NOTIFICATIONS` runtime permission for non-exempt notifications.

Applications targeting Android 13 or later should request this permission when notification functionality is needed.

### 🖆 Manifest declaration

```xml
<uses-permission
    android:name="android.permission.POST_NOTIFICATIONS" />
```

### 🖆 Requesting notification permission

```kotlin
private val notificationLauncher =
    registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->

        if (granted) {

            Log.d(
                "Notifications",
                "Notification permission granted"
            )

        } else {

            Log.d(
                "Notifications",
                "Notification permission denied"
            )
        }
    }

private fun requestNotificationPermission() {

    if (Build.VERSION.SDK_INT >= 33) {

        notificationLauncher.launch(
            Manifest.permission.POST_NOTIFICATIONS
        )
    }
}
```

Notification permission is distinct from creating notification channels.

# 🗁 Nearby Devices Permissions

Android uses nearby-device permissions for certain Bluetooth and wireless operations.

For Android 12 and later, Bluetooth operations may require permissions such as:

* `BLUETOOTH_SCAN`
* `BLUETOOTH_CONNECT`
* `BLUETOOTH_ADVERTISE`

### 🖆 Manifest declaration

```xml
<uses-permission
    android:name="android.permission.BLUETOOTH_SCAN" />

<uses-permission
    android:name="android.permission.BLUETOOTH_CONNECT" />

<uses-permission
    android:name="android.permission.BLUETOOTH_ADVERTISE" />
```

The required permissions depend on the Bluetooth operation and target Android version.

Legacy Bluetooth permissions may also need version-specific declarations using `android:maxSdkVersion`.

# 🗁 Permission Revocation

Android allows users to revoke permissions after granting them.

Permission access can change while an application is installed.

Examples include:

* User manually revokes permission.
* Application permission is reset.
* Unused application permissions are automatically reset.
* Device policy changes access.
* Application is updated and permission requirements change.

### 🖆 Permission lifecycle

```mermaid
flowchart TD
    A[Permission Requested] --> B[User Grants Permission]
    B --> C[Application Uses Resource]
    C --> D[Permission Revoked]
    D --> E[Application Checks Permission Again]
    E --> F{Permission Available?}
    F -->|Yes| G[Continue Operation]
    F -->|No| H[Handle Missing Permission]
```

Applications should verify permission status before performing sensitive operations rather than assuming that a previously granted permission remains available.

# 🗁 Permission Best Practices

Effective permission management improves application security and user experience.

### 🖆 Request permissions when needed

Request permissions in context, close to the feature that requires them.

Avoid requesting every possible permission when the application first launches.

### 🖆 Follow the principle of least privilege

Request only the permissions necessary for the requested functionality.

### 🖆 Provide meaningful explanations

Explain why access is needed and what functionality depends on it.

### 🖆 Support permission denial

Design alternative workflows for users who do not grant optional permissions.

### 🖆 Recheck permission status

Permissions can be revoked or changed through system settings.

### 🖆 Use system pickers where appropriate

Prefer system-provided selection interfaces when they avoid unnecessary broad access.

### 🖆 Handle Android version differences

Permission behavior changes across Android versions. Check API levels and implement version-aware permission handling.

# 🗁 Runtime Permissions vs Install-Time Permissions

Android distinguishes between permissions granted during installation and permissions requiring user approval at runtime.

| Feature | Install-time permission | Runtime permission |
|---|---|---|
| User interaction | Generally no separate runtime dialog | User approval required |
| Typical category | Normal | Dangerous |
| Declaration | Manifest | Manifest and runtime request |
| Revocation | Depends on permission and platform policy | User can revoke through Settings |
| Example | `INTERNET` | `CAMERA` |

Declaring a permission in the manifest does not mean that every permission requires a runtime dialog.

# 🗁 Debugging Runtime Permissions

ADB provides commands for inspecting and changing application permission state during development.

### 🖆 Inspect application permissions

```bash
adb shell dumpsys package com.example.app
```

### 🖆 Grant a permission

```bash
adb shell pm grant \
  com.example.app \
  android.permission.CAMERA
```

### 🖆 Revoke a permission

```bash
adb shell pm revoke \
  com.example.app \
  android.permission.CAMERA
```

### 🖆 Inspect permission-related information

```bash
adb shell dumpsys package permissions
```

### 🖆 Reset application permissions

```bash
adb shell pm reset-permissions
```

Permission reset behavior is subject to Android version and system policy.

These commands are useful for testing permission-granted and permission-denied application states.

# 🗁 Common Runtime Permission Problems

### 🖆 Permission request does not appear

Possible causes:

* Permission is already granted.
* Permission is not applicable to the device or Android version.
* User has denied repeated requests.
* Permission is restricted by system policy.
* Permission is declared incorrectly.

Recommended approach:

* Check the current permission status.
* Verify the manifest declaration.
* Inspect the target SDK version.
* Review the permission rationale state.
* Test with a clean application permission state.

### 🖆 Application crashes when accessing a resource

Possible causes:

* Permission was never granted.
* Permission was revoked.
* Application did not check the permission before accessing the resource.
* Required permissions were not requested together.

Recommended approach:

* Check permission status before access.
* Handle `SecurityException` where appropriate.
* Provide a fallback workflow.
* Recheck permissions after returning from Settings.

### 🖆 Permission denied repeatedly

Possible causes:

* User repeatedly denies the request.
* The system no longer presents the standard permission dialog.
* The permission is restricted.

Recommended approach:

* Avoid repeatedly launching the request.
* Explain the required functionality.
* Offer a Settings shortcut when appropriate.
* Respect the user's choice.

### 🖆 Application requests unnecessary permissions

Possible causes:

* Broad permission declarations.
* Outdated application architecture.
* Use of direct storage access instead of system pickers.
* Unnecessary background access requirements.

Recommended approach:

* Apply least privilege.
* Use Photo Picker or document-selection APIs.
* Remove unused permissions.
* Request access only when needed.

# 🗁 Practical Exercises

### 🖆 Exercise: Implement Camera Permission

1. Create an Android application.
2. Declare the camera permission.
3. Register a `RequestPermission()` launcher.
4. Check the existing permission status.
5. Request permission from a button.
6. Handle granted and denied results.
7. Test both outcomes.

### 🖆 Exercise: Implement Multiple Permissions

1. Declare camera and microphone permissions.
2. Register `RequestMultiplePermissions()`.
3. Request both permissions.
4. Handle each result independently.
5. Display the available application features.
6. Test partial permission approval.

### 🖆 Exercise: Implement Location Permission

1. Declare approximate and precise location permissions.
2. Request location access.
3. Handle approximate location.
4. Handle precise location.
5. Handle complete denial.
6. Test the different permission choices.

### 🖆 Exercise: Implement Notification Permission

1. Create a notification channel.
2. Declare `POST_NOTIFICATIONS`.
3. Check the Android API level.
4. Request notification permission where applicable.
5. Display a notification when permitted.
6. Test denied and granted states.

### 🖆 Exercise: Test Permission Revocation

1. Grant a permission to the application.
2. Open Android application settings.
3. Revoke the permission.
4. Return to the application.
5. Attempt to use the protected feature.
6. Verify that the application handles the missing permission correctly.

### 🖆 Exercise: Inspect Permissions with ADB

1. Install the application.
2. Inspect its package permissions.
3. Grant the camera permission using ADB.
4. Revoke the permission.
5. Run the application in both states.
6. Inspect Logcat for permission-related exceptions.

# 🗁 Key Takeaways

* Runtime Permissions protect sensitive Android resources.
* Dangerous permissions generally require user approval at runtime.
* Permissions must be declared in the manifest when required.
* `checkSelfPermission()` checks current permission status.
* Activity Result APIs provide a modern permission request mechanism.
* `RequestPermission()` requests one permission.
* `RequestMultiplePermissions()` requests multiple permissions.
* `shouldShowRequestPermissionRationale()` helps determine whether an explanation is appropriate.
* Users can revoke permissions at any time.
* Android permission requirements vary across platform versions.
* Applications should request only the permissions they actually need.
* System pickers can reduce the need for broad storage and media permissions.

# 🗁 Knowledge Check

1. What are Android Runtime Permissions?
2. What is the difference between normal and dangerous permissions?
3. Why must some permissions be requested at runtime?
4. What is the purpose of `checkSelfPermission()`?
5. What does `RequestPermission()` do?
6. How does `RequestMultiplePermissions()` work?
7. What is the purpose of `shouldShowRequestPermissionRationale()`?
8. How should an application handle permission denial?
9. What is the difference between approximate and precise location?
10. Which permission controls camera access?
11. Which permission was introduced for notifications in Android 13?
12. What is the purpose of `READ_MEDIA_IMAGES`?
13. Why should an application recheck permissions?
14. What is the principle of least privilege?
15. How can ADB grant or revoke a permission?

**You are ready to move on when:** you can declare, check, request, and handle Android runtime permissions, support different Android versions, and design application features that remain functional when users deny or revoke access.
