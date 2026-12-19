# Android Application Permissions

Android Application Permissions define how an application requests, receives, manages, and uses access to protected system resources.

The Android permission system enforces security boundaries between applications and the operating system. It controls access to sensitive information, hardware capabilities, shared data, and privileged operations.

Understanding application permissions is essential for developing secure Android applications and diagnosing access-related problems.

# 🗁 Understanding Application Permissions

Android applications operate under a permission-based security model.

Each application runs with its own Linux user ID and application sandbox. Access to protected resources is controlled by the operating system.

An application may need permissions to perform operations such as:

* Accessing the internet.
* Reading contacts.
* Capturing images.
* Recording audio.
* Accessing location.
* Reading shared media.
* Communicating with Bluetooth devices.
* Accessing other applications through protected interfaces.

### 🖆 Permission enforcement architecture

```mermaid
flowchart TD
    A[Android Application] --> B[Request Protected Operation]
    B --> C[Android Framework]
    C --> D[Permission Check]
    D --> E{Access Authorized?}
    E -->|Yes| F[Perform Operation]
    E -->|No| G[Reject Operation]
    G --> H[SecurityException or Error Result]
```

The Android framework and underlying operating system enforce permission requirements. Applications cannot grant themselves protected access simply by declaring a permission.

# 🗁 Android Permission Protection Levels

Android permissions use protection levels to determine how access is granted.

### 🖆 Normal protection level

Normal permissions protect resources that present relatively low risk to users.

They are generally granted automatically when the application is installed, provided the permission is applicable.

Examples include:

| Permission | Purpose |
|---|---|
| `INTERNET` | Access network resources |
| `ACCESS_NETWORK_STATE` | Inspect network connectivity state |
| `ACCESS_WIFI_STATE` | Inspect Wi-Fi state |
| `VIBRATE` | Control device vibration |

### 🖆 Dangerous protection level

Dangerous permissions protect sensitive data or device capabilities.

They generally require runtime approval.

Examples include:

| Permission | Purpose |
|---|---|
| `CAMERA` | Access the camera |
| `RECORD_AUDIO` | Record audio |
| `READ_CONTACTS` | Read contacts |
| `ACCESS_FINE_LOCATION` | Access precise location |
| `READ_CALENDAR` | Read calendar information |

### 🖆 Signature protection level

Signature permissions restrict access to applications signed with the same certificate as the application that defines the permission.

They are useful for trusted application communication.

### 🖆 Special permission access

Some powerful capabilities use dedicated system authorization mechanisms rather than the standard runtime permission dialog.

Examples include:

* Displaying over other applications.
* Managing all files.
* Writing system settings.
* Certain exact-alarm scheduling operations.

These permissions may require the user to enable a specific option through Android Settings.

# 🗁 Declaring Application Permissions

Applications declare required permissions in `AndroidManifest.xml`.

The manifest is read during application installation and package processing.

### 🖆 Basic manifest structure

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission
        android:name="android.permission.INTERNET" />

    <uses-permission
        android:name="android.permission.CAMERA" />

    <uses-permission
        android:name="android.permission.RECORD_AUDIO" />

    <application
        android:label="Permission Demo"
        android:theme="@style/Theme.PermissionDemo">

        <!-- Application components -->

    </application>

</manifest>
```

### 🖆 Manifest permission declaration

The `uses-permission` element declares an application's intention to use a protected capability.

Important attributes include:

| Attribute | Purpose |
|---|---|
| `android:name` | Identifies the permission |
| `android:maxSdkVersion` | Limits the declaration to specified Android versions |
| `android:usesPermissionFlags` | Provides additional permission-related behavior where supported |

### 🖆 Version-limited permission declaration

Some permissions are relevant only to older Android versions.

For example, an application supporting older shared-storage behavior may declare:

```xml
<uses-permission
    android:name="android.permission.READ_EXTERNAL_STORAGE"
    android:maxSdkVersion="32" />
```

This prevents the permission from being requested on newer versions where a different media-access model is used.

# 🗁 Application Permission Categories

Android applications use several permission categories depending on the resource and operation.

### 🖆 Network permissions

Network-related permissions allow applications to communicate with network resources and inspect connectivity information.

Common permissions:

| Permission | Description |
|---|---|
| `INTERNET` | Open network sockets |
| `ACCESS_NETWORK_STATE` | Inspect network connectivity |
| `ACCESS_WIFI_STATE` | Inspect Wi-Fi connection information |
| `CHANGE_WIFI_STATE` | Request Wi-Fi state changes where permitted |

Example:

```xml
<uses-permission
    android:name="android.permission.INTERNET" />

<uses-permission
    android:name="android.permission.ACCESS_NETWORK_STATE" />
```

The `INTERNET` permission is a normal permission and does not require a runtime permission dialog.

### 🖆 Camera permissions

Camera access requires the `CAMERA` permission when an application directly accesses the camera through protected camera APIs.

```xml
<uses-permission
    android:name="android.permission.CAMERA" />
```

An application using a system camera application through an appropriate intent may not need direct camera access permission.

### 🖆 Microphone permissions

Microphone access requires `RECORD_AUDIO`.

```xml
<uses-permission
    android:name="android.permission.RECORD_AUDIO" />
```

This permission is relevant to:

* Voice recording.
* Audio capture.
* Speech recognition implementations that directly record audio.
* Real-time audio communication.

### 🖆 Location permissions

Location access uses permissions according to the required accuracy and execution context.

```xml
<uses-permission
    android:name="android.permission.ACCESS_COARSE_LOCATION" />

<uses-permission
    android:name="android.permission.ACCESS_FINE_LOCATION" />
```

Background location access has additional requirements:

```xml
<uses-permission
    android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

Background location should be requested only when the application's core functionality genuinely requires it.

### 🖆 Contacts permissions

Contact access uses permissions such as:

```xml
<uses-permission
    android:name="android.permission.READ_CONTACTS" />

<uses-permission
    android:name="android.permission.WRITE_CONTACTS" />
```

Reading and modifying contacts are separate capabilities.

### 🖆 Media permissions

Modern Android versions provide granular permissions for shared media.

```xml
<uses-permission
    android:name="android.permission.READ_MEDIA_IMAGES" />

<uses-permission
    android:name="android.permission.READ_MEDIA_VIDEO" />

<uses-permission
    android:name="android.permission.READ_MEDIA_AUDIO" />
```

Android 14 and later also support selected visual media access through `READ_MEDIA_VISUAL_USER_SELECTED`.

Applications should prefer the Photo Picker when users only need to select specific images or videos.

# 🗁 Permission Groups

Android historically organized dangerous permissions into permission groups.

Permissions in a group protect related resources, such as contacts or location.

However, applications must not assume that granting one permission automatically grants every other permission in the same group.

Permission behavior can change across Android versions.

### 🖆 Examples of permission groups

| Group | Related permissions |
|---|---|
| Camera | `CAMERA` |
| Microphone | `RECORD_AUDIO` |
| Location | `ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION` |
| Contacts | `READ_CONTACTS`, `WRITE_CONTACTS` |
| Calendar | `READ_CALENDAR`, `WRITE_CALENDAR` |
| Nearby devices | Bluetooth-related permissions |

Always check each required permission independently.

# 🗁 Checking Application Permissions

Applications should verify permission status before accessing protected resources.

AndroidX Core provides `ContextCompat.checkSelfPermission()`.

### 🖆 Example

```kotlin
private fun hasCameraPermission(): Boolean {

    return ContextCompat.checkSelfPermission(
        this,
        Manifest.permission.CAMERA
    ) == PackageManager.PERMISSION_GRANTED
}
```

### 🖆 Checking multiple permissions

```kotlin
private fun checkPermissions(): Boolean {

    val cameraGranted =
        ContextCompat.checkSelfPermission(
            this,
            Manifest.permission.CAMERA
        ) == PackageManager.PERMISSION_GRANTED

    val audioGranted =
        ContextCompat.checkSelfPermission(
            this,
            Manifest.permission.RECORD_AUDIO
        ) == PackageManager.PERMISSION_GRANTED

    return cameraGranted && audioGranted
}
```

### 🖆 Permission checking principles

* Check permissions before accessing protected resources.
* Do not assume permissions remain granted indefinitely.
* Check each permission independently.
* Account for Android version differences.
* Handle access failures gracefully.

# 🗁 Requesting Application Permissions

Dangerous permissions must be requested through the appropriate runtime permission flow.

The Activity Result API is the recommended approach for modern applications.

### 🖆 Single permission request

```kotlin
private val cameraPermissionLauncher =
    registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->

        if (granted) {
            startCamera()
        } else {
            handleCameraPermissionDenied()
        }
    }

private fun requestCameraPermission() {

    cameraPermissionLauncher.launch(
        Manifest.permission.CAMERA
    )
}
```

### 🖆 Multiple permission request

```kotlin
private val permissionLauncher =
    registerForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { permissions ->

        val cameraGranted =
            permissions[Manifest.permission.CAMERA] == true

        val audioGranted =
            permissions[Manifest.permission.RECORD_AUDIO] == true

        if (cameraGranted) {
            startCamera()
        }

        if (audioGranted) {
            startAudioRecording()
        }
    }

private fun requestApplicationPermissions() {

    permissionLauncher.launch(
        arrayOf(
            Manifest.permission.CAMERA,
            Manifest.permission.RECORD_AUDIO
        )
    )
}
```

Register Activity Result launchers unconditionally during component initialization, before the Activity or Fragment reaches its started state.

# 🗁 Handling Permission Results

The application receives the user's permission decision through the registered callback.

Possible outcomes include:

* Permission granted.
* Permission denied.
* Partial approval of multiple permissions.
* Permission restricted by system or device policy.

### 🖆 Permission result handling

```mermaid
flowchart TD
    A[Permission Request] --> B[Android System]
    B --> C[User Decision]
    C --> D{Permission Result}
    D -->|Granted| E[Enable Protected Feature]
    D -->|Denied| F[Disable or Limit Feature]
    F --> G[Explain Alternative]
    E --> H[Continue Application]
    G --> H
```

### 🖆 Handling denial

```kotlin
private fun handleCameraPermissionDenied() {

    Toast.makeText(
        this,
        "Camera access is unavailable",
        Toast.LENGTH_SHORT
    ).show()
}
```

Applications should remain usable when possible, even when users deny optional permissions.

# 🗁 Special Application Permissions

Special permissions provide access to capabilities that require additional user authorization.

They are different from ordinary dangerous permissions.

### 🖆 Display over other applications

The `SYSTEM_ALERT_WINDOW` capability allows an application to display certain windows over other applications.

Manifest declaration:

```xml
<uses-permission
    android:name="android.permission.SYSTEM_ALERT_WINDOW" />
```

Check authorization:

```kotlin
if (Settings.canDrawOverlays(this)) {

    Log.d("Overlay", "Overlay access granted")

} else {

    val intent = Intent(
        Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
        Uri.parse("package:$packageName")
    )

    startActivity(intent)
}
```

The user must enable the relevant setting.

### 🖆 Manage all files

The `MANAGE_EXTERNAL_STORAGE` permission provides broad shared-storage access for eligible applications.

Manifest declaration:

```xml
<uses-permission
    android:name="android.permission.MANAGE_EXTERNAL_STORAGE" />
```

Check authorization:

```kotlin
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {

    if (Environment.isExternalStorageManager()) {

        Log.d("Storage", "All-files access granted")

    } else {

        val intent = Intent(
            Settings.ACTION_MANAGE_APP_ALL_FILES_ACCESS_PERMISSION,
            Uri.parse("package:$packageName")
        )

        startActivity(intent)
    }
}
```

This capability is subject to platform restrictions and distribution policies. Applications should prefer scoped storage and system file-selection APIs when possible.

### 🖆 Write system settings

The `WRITE_SETTINGS` capability allows eligible applications to modify certain system settings.

Manifest declaration:

```xml
<uses-permission
    android:name="android.permission.WRITE_SETTINGS" />
```

Check authorization:

```kotlin
if (Settings.System.canWrite(this)) {

    Log.d("Settings", "Write settings access granted")

} else {

    val intent = Intent(
        Settings.ACTION_MANAGE_WRITE_SETTINGS,
        Uri.parse("package:$packageName")
    )

    startActivity(intent)
}
```

The user manages this authorization through system settings.

# 🗁 Permission Revocation and Reset

Android allows users and system policies to change permission access after installation.

A permission that was previously granted may later become unavailable.

### 🖆 Common revocation scenarios

* User revokes a permission through application settings.
* User changes a permission from precise to approximate location.
* Android resets permissions for unused applications.
* Application data or installation state changes.
* Device management policy restricts access.

### 🖆 Rechecking permission after Settings

```kotlin
override fun onResume() {
    super.onResume()

    val cameraGranted =
        ContextCompat.checkSelfPermission(
            this,
            Manifest.permission.CAMERA
        ) == PackageManager.PERMISSION_GRANTED

    if (cameraGranted) {
        enableCameraFeature()
    } else {
        disableCameraFeature()
    }
}
```

The application should refresh permission-dependent functionality when it returns to the foreground.

# 🗁 Permission Compatibility Across Android Versions

Permission requirements evolve as Android introduces new privacy and security features.

Applications must account for both the device's Android version and their target SDK version.

### 🖆 Important permission changes

| Android version | Permission-related change |
|---|---|
| Android 6.0 | Runtime permissions introduced for dangerous permissions |
| Android 10 | Scoped storage introduced |
| Android 11 | One-time permissions and automatic permission reset introduced |
| Android 12 | Approximate location choice and Bluetooth permission changes |
| Android 13 | Notification runtime permission and granular media permissions |
| Android 14 | Selected-photo access and additional permission behavior |
| Android 15 | Additional platform restrictions and permission-related changes |

### 🖆 API-level checks

```kotlin
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {

    // Android 13 and later behavior

} else {

    // Earlier Android behavior
}
```

Use version checks only where behavior genuinely differs. Keep permission declarations and runtime logic consistent with the application's supported Android versions.

# 🗁 Least-Privilege Permission Design

The principle of least privilege means an application should receive only the access necessary to perform its intended functionality.

For example:

| Application feature | Preferred access |
|---|---|
| Displaying a website | `INTERNET` |
| Selecting one photo | Android Photo Picker |
| Selecting a document | Storage Access Framework |
| Scanning a QR code | Camera access when directly using the camera |
| Showing notifications | Notification permission where applicable |
| Selecting a contact | Contact picker instead of broad contact access |

### 🖆 Least-privilege workflow

```mermaid
flowchart TD
    A[Identify Application Feature] --> B[Identify Required Resource]
    B --> C{System API Available?}
    C -->|Yes| D[Use Restricted System API]
    C -->|No| E[Identify Minimum Permission]
    E --> F[Declare Permission]
    F --> G[Request When Needed]
    G --> H[Verify Authorization]
    H --> I[Perform Required Operation]
```

This approach reduces unnecessary access and improves user trust.

# 🗁 Testing Application Permissions

Permission behavior should be tested under different authorization states.

### 🖆 Test scenarios

| Scenario | Expected behavior |
|---|---|
| Permission not requested | Application requests it when needed |
| Permission granted | Protected feature works |
| Permission denied | Application handles missing access |
| Partial approval | Only authorized features are enabled |
| Permission revoked | Application detects the change |
| Approximate location selected | Application supports reduced accuracy |
| Special permission disabled | Application guides the user appropriately |

### 🖆 Testing with ADB

Inspect package information:

```bash
adb shell dumpsys package com.example.app
```

Grant a permission:

```bash
adb shell pm grant \
    com.example.app \
    android.permission.CAMERA
```

Revoke a permission:

```bash
adb shell pm revoke \
    com.example.app \
    android.permission.CAMERA
```

Inspect application permission operations:

```bash
adb shell appops get com.example.app
```

Reset runtime permission decisions:

```bash
adb shell pm reset-permissions
```

ADB commands are useful for development and testing. Their availability and behavior depend on Android version and device policy.

# 🗁 Common Application Permission Problems

### 🖆 Missing permission declaration

**Problem:** The application attempts to access a protected resource without declaring the required permission.

**Solution:**

* Verify `AndroidManifest.xml`.
* Confirm the correct permission name.
* Rebuild and reinstall the application when necessary.

### 🖆 Permission denied at runtime

**Problem:** The application requests a protected operation without receiving user approval.

**Solution:**

* Check permission status.
* Request access when appropriate.
* Handle denial without crashing.

### 🖆 Permission behavior differs by Android version

**Problem:** The same permission implementation behaves differently across devices.

**Solution:**

* Check the device API level.
* Review target SDK requirements.
* Implement version-specific behavior.
* Test on multiple Android versions.

### 🖆 Special permission is unavailable

**Problem:** The application assumes a special capability is granted through a normal runtime permission request.

**Solution:**

* Use the corresponding Settings authorization flow.
* Check the special permission state.
* Recheck access after returning to the application.

### 🖆 Excessive permission requests

**Problem:** The application requests more permissions than its features require.

**Solution:**

* Review every manifest declaration.
* Remove unused permissions.
* Prefer system pickers.
* Request permissions only when needed.

# 🗁 Application Permission Best Practices

* Follow the principle of least privilege.
* Declare only necessary permissions.
* Request dangerous permissions at the point of use.
* Explain permission requirements clearly.
* Handle denied and revoked permissions.
* Support partial approval.
* Avoid repeatedly requesting denied permissions.
* Prefer system-provided selection interfaces.
* Check permissions before protected operations.
* Test across supported Android versions.
* Keep permission behavior consistent with target SDK requirements.
* Never assume that a previously granted permission remains available.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Permission Inspector

1. Create an Android application.
2. Add camera, microphone, and location permission declarations.
3. Implement permission status checks.
4. Display each permission's current state.
5. Add buttons to request individual permissions.
6. Test granted and denied states.

### 🖆 Exercise: Implement Special Permission Checks

1. Create an application that checks overlay authorization.
2. Open the relevant Android Settings screen.
3. Return to the application.
4. Recheck authorization.
5. Display the updated status.

### 🖆 Exercise: Test Permission Revocation

1. Grant camera permission.
2. Start the camera-dependent feature.
3. Revoke permission through Android Settings.
4. Return to the application.
5. Verify that the feature becomes unavailable.
6. Request permission again when appropriate.

### 🖆 Exercise: Implement Least-Privilege Media Access

1. Create a photo-selection feature.
2. Use Android Photo Picker.
3. Select individual images.
4. Process the selected media.
5. Compare this approach with broad media-library access.
6. Identify which permissions can be eliminated.

# 🗁 Key Takeaways

* Android application permissions control access to protected resources.
* Permissions have different protection levels.
* Manifest declarations identify required capabilities.
* Dangerous permissions generally require runtime approval.
* Special permissions use dedicated authorization mechanisms.
* Permission groups do not guarantee automatic access to every related permission.
* Permission status can change after installation.
* Android version and target SDK influence permission behavior.
* Least privilege reduces unnecessary application access.
* ADB can help inspect and test permission states.

# 🗁 Knowledge Check

1. What is the purpose of Android application permissions?
2. What are the main permission protection levels?
3. What does `uses-permission` declare?
4. How do normal permissions differ from dangerous permissions?
5. What are signature permissions?
6. Why should each permission be checked independently?
7. What is the difference between runtime and special permissions?
8. How does `SYSTEM_ALERT_WINDOW` authorization work?
9. What is the purpose of `MANAGE_EXTERNAL_STORAGE`?
10. Why should an application recheck permissions in `onResume()`?
11. How do Android version changes affect permission behavior?
12. What is the principle of least privilege?
13. When should an application use the Android Photo Picker?
14. How can ADB help test application permissions?
15. Why should applications handle partial permission approval?

**You are ready to move on when:** you can declare and classify application permissions, implement permission checks, understand special authorization mechanisms, test permission states, and design an application that follows the principle of least privilege.
