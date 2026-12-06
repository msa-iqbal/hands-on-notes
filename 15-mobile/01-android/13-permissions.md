# Android Permissions

Android permissions control an application's access to sensitive device features, user information, and protected system resources.

Applications may need permission to access:

* Camera.
* Microphone.
* Location.
* Contacts.
* Calendar.
* Photos and videos.
* Nearby devices.
* Notifications.
* Bluetooth.
* Media and files.

Android uses a permission-based security model to protect user privacy and prevent applications from accessing sensitive resources without appropriate authorization.

This document covers Android permission fundamentals, manifest declarations, runtime permissions, permission requests, permission groups, special permissions, modern Android permission changes, and best practices.

# 🗁 Android Permission Model

Android permissions define which protected resources an application can access.

An application must declare required permissions and, when applicable, request user authorization at runtime.

```mermaid id="p7x9wq"
flowchart TD
    A["Application Needs Resource"] --> B["Declare Permission in Manifest"]
    B --> C{"Permission Type?"}
    C -->|"Normal"| D["Granted Automatically"]
    C -->|"Dangerous"| E["Request at Runtime"]
    C -->|"Special"| F["Direct User Authorization in Settings"]
    E --> G{"User Decision"}
    F --> G
    G -->|"Granted"| H["Access Resource"]
    G -->|"Denied"| I["Handle Denial"]
    D --> H
```

The permission system helps users understand and control how applications access sensitive resources.

# 🗁 Types of Android Permissions

Android permissions are commonly classified into several categories.

| Permission type | Description |
|---|---|
| Normal | Low-risk permissions granted automatically when declared |
| Dangerous | Permissions that protect sensitive data or device functionality |
| Signature | Permissions granted to applications signed with the same certificate as the defining application |
| Special | Access controlled through specific system settings or authorization flows |

The exact behavior depends on the permission and Android version.

# 🗁 Normal Permissions

Normal permissions provide access to resources that present relatively low privacy or security risks.

They are granted automatically when declared in the manifest, subject to platform rules.

Examples include:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.VIBRATE" />
```

Normal permissions do not require a runtime permission dialog.

# 🗁 Dangerous Permissions

Dangerous permissions protect sensitive information or device capabilities.

Examples include:

| Permission | Purpose |
|---|---|
| `CAMERA` | Access the camera |
| `RECORD_AUDIO` | Record audio |
| `ACCESS_FINE_LOCATION` | Access precise location |
| `ACCESS_COARSE_LOCATION` | Access approximate location |
| `READ_CONTACTS` | Read contacts |
| `READ_CALENDAR` | Read calendar events |
| `READ_MEDIA_IMAGES` | Read images created by other applications |
| `READ_MEDIA_VIDEO` | Read videos created by other applications |
| `READ_MEDIA_AUDIO` | Read audio files created by other applications |
| `POST_NOTIFICATIONS` | Post notifications where runtime authorization is required |

These permissions generally require user authorization at runtime.

# 🗁 Manifest Permission Declaration

Permissions are declared in the application's `AndroidManifest.xml`.

Example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />

    <uses-permission android:name="android.permission.CAMERA" />

    <uses-permission android:name="android.permission.RECORD_AUDIO" />

    <application
        android:allowBackup="true"
        android:label="My Application"
        android:theme="@style/Theme.MyApplication">

        ...

    </application>

</manifest>
```

Declaring a dangerous permission does not automatically authorize access to the protected resource. The application must also request runtime authorization where required.

# 🗁 Runtime Permissions

Runtime permissions allow users to decide whether an application can access sensitive resources.

The application should request permission when the related feature is needed.

Examples:

* Request camera permission when the user opens a camera feature.
* Request microphone permission when the user starts audio recording.
* Request location permission when the user activates a location-dependent feature.

Do not request unrelated permissions during application startup.

# 🗁 Checking Permission Status

Use `ContextCompat.checkSelfPermission()` to check whether a permission is granted.

Example:

```kotlin
val permissionStatus = ContextCompat.checkSelfPermission(
    context,
    Manifest.permission.CAMERA
)

if (permissionStatus == PackageManager.PERMISSION_GRANTED) {
    // Camera permission is granted.
} else {
    // Camera permission is not granted.
}
```

Required imports:

```kotlin
import android.Manifest
import android.content.pm.PackageManager
import androidx.core.content.ContextCompat
```

Always check permission status before accessing a protected resource.

# 🗁 Requesting Runtime Permissions

The Activity Result API is the recommended approach for requesting runtime permissions.

It provides lifecycle-aware permission request handling.

For a single permission, use `RequestPermission`.

Example:

```kotlin
class MainActivity : AppCompatActivity() {

    private val requestCameraPermission =
        registerForActivityResult(
            ActivityResultContracts.RequestPermission()
        ) { isGranted ->

            if (isGranted) {
                openCamera()
            } else {
                showPermissionDeniedMessage()
            }
        }

    private fun requestCamera() {
        requestCameraPermission.launch(
            Manifest.permission.CAMERA
        )
    }

    private fun openCamera() {
        // Start camera functionality.
    }

    private fun showPermissionDeniedMessage() {
        // Explain why camera access is unavailable.
    }
}
```

Required imports:

```kotlin
import android.Manifest
import androidx.activity.result.contract.ActivityResultContracts
import androidx.appcompat.app.AppCompatActivity
```

# 🗁 Requesting Multiple Permissions

Some application features require multiple permissions.

Use `RequestMultiplePermissions`.

Example:

```kotlin
class MainActivity : AppCompatActivity() {

    private val requestPermissions =
        registerForActivityResult(
            ActivityResultContracts.RequestMultiplePermissions()
        ) { permissions ->

            val cameraGranted =
                permissions[Manifest.permission.CAMERA] == true

            val audioGranted =
                permissions[Manifest.permission.RECORD_AUDIO] == true

            if (cameraGranted && audioGranted) {
                startRecording()
            } else {
                showPermissionMessage()
            }
        }

    private fun requestMediaPermissions() {
        requestPermissions.launch(
            arrayOf(
                Manifest.permission.CAMERA,
                Manifest.permission.RECORD_AUDIO
            )
        )
    }

    private fun startRecording() {
        // Start camera and audio functionality.
    }

    private fun showPermissionMessage() {
        // Explain which functionality is unavailable.
    }
}
```

Only request permissions that are necessary for the selected feature.

# 🗁 Permission Request Flow

A typical runtime permission workflow follows these steps:

```mermaid id="r7n4q2"
flowchart TD
    A["User Activates Feature"] --> B["Check Permission"]
    B --> C{"Already Granted?"}
    C -->|"Yes"| D["Execute Feature"]
    C -->|"No"| E["Explain Permission Need if Appropriate"]
    E --> F["Launch Permission Request"]
    F --> G{"User Decision"}
    G -->|"Granted"| D
    G -->|"Denied"| H["Provide Alternative or Explanation"]
```

The application should not repeatedly interrupt users with unnecessary permission requests.

# 🗁 Rationale Before Requesting Permission

Android provides `shouldShowRequestPermissionRationale()` to help determine whether an explanatory message should be displayed before requesting a permission again.

Example:

```kotlin
if (
    ActivityCompat.shouldShowRequestPermissionRationale(
        this,
        Manifest.permission.CAMERA
    )
) {
    // Explain why camera permission is needed.
} else {
    // Continue with the permission request flow.
}
```

This method is not a universal indicator of whether a permission has ever been requested.

For example, it may return `false` when:

* The permission has never been requested.
* The system no longer presents the standard permission dialog after repeated denial.
* The permission is unavailable under the current device or policy configuration.

Use permission checks and the actual permission result together.

# 🗁 Permission Denial

Users can deny permission requests.

An application must handle denial without crashing or assuming access is available.

Recommended behavior:

* Explain which feature requires the permission.
* Keep unrelated application functionality available.
* Offer an alternative where possible.
* Avoid repeated permission requests without user interaction.
* Direct users to application settings when appropriate.

A denied permission should not prevent the entire application from functioning unless that permission is essential to the application's core purpose.

# 🗁 Permanent Denial and Settings

After repeated denials, Android may stop displaying the standard permission dialog for a permission.

In that situation, the application can explain how the user can enable the permission manually.

Open application settings:

```kotlin
val intent = Intent(
    Settings.ACTION_APPLICATION_DETAILS_SETTINGS,
    Uri.fromParts("package", packageName, null)
)

startActivity(intent)
```

Required imports:

```kotlin
import android.content.Intent
import android.net.Uri
import android.provider.Settings
```

Check permission status again when the application resumes because the user may have changed the setting.

# 🗁 Camera Permission

Camera access requires:

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

Check authorization:

```kotlin
val cameraGranted =
    ContextCompat.checkSelfPermission(
        this,
        Manifest.permission.CAMERA
    ) == PackageManager.PERMISSION_GRANTED
```

Request camera permission using the Activity Result API.

Camera permission is needed when directly accessing the camera through APIs such as CameraX or Camera2.

If an application only launches an external camera application using an appropriate intent, it may not need its own camera permission.

# 🗁 Microphone Permission

Microphone access requires:

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

Common use cases:

* Voice recording.
* Audio messages.
* Video recording with audio.
* Voice communication.
* Speech recognition workflows that directly capture audio.

Before recording, check and request microphone permission.

Applications must also handle audio restrictions and recording behavior imposed by Android.

# 🗁 Location Permissions

Android provides different levels of location access.

| Permission | Access |
|---|---|
| `ACCESS_COARSE_LOCATION` | Approximate location |
| `ACCESS_FINE_LOCATION` | Precise location |
| `ACCESS_BACKGROUND_LOCATION` | Location access while the application is in the background, subject to platform rules |

Manifest example:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

Applications should request only the location precision necessary for their functionality.

On modern Android versions, users can grant approximate location even when an application requests precise location.

When precise location is essential, handle approximate-only authorization as a separate state.

# 🗁 Background Location

Background location is more restricted than foreground location.

Manifest declaration:

```xml
<uses-permission
    android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

Background location requirements depend on the Android version and target SDK.

Applications should:

* Explain the background location use case.
* Request foreground location first where required.
* Follow the platform's separate background authorization flow.
* Provide clear user-facing information.
* Respect system location settings.

Do not request background location when foreground location is sufficient.

# 🗁 Photo and Video Permissions

Modern Android versions provide granular media permissions.

Examples:

```xml
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />

<uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />

<uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />
```

These permissions are relevant when an application needs broad access to media created by other applications.

For Android 14 and later, selected-photo access introduces additional considerations. Users may grant access to only selected photos and videos instead of the entire media collection.

Applications should handle partial media access correctly.

# 🗁 Android Photo Picker

The Android Photo Picker allows users to select photos or videos without granting broad media-library access.

This is generally preferable when the application only needs files explicitly selected by the user.

Example:

```kotlin
private val photoPicker =
    registerForActivityResult(
        ActivityResultContracts.PickVisualMedia()
    ) { uri ->

        if (uri != null) {
            // Use the selected image URI.
        }
    }

private fun selectImage() {
    photoPicker.launch(
        PickVisualMediaRequest(
            ActivityResultContracts.PickVisualMedia.ImageOnly
        )
    )
}
```

Required imports:

```kotlin
import androidx.activity.result.PickVisualMediaRequest
import androidx.activity.result.contract.ActivityResultContracts
```

The returned URI can be used to read the selected content through the appropriate content resolver APIs.

# 🗁 Storage and File Permissions

Modern Android uses scoped storage to restrict broad filesystem access.

Applications should prefer:

* App-specific storage.
* MediaStore.
* Storage Access Framework.
* Photo Picker.
* Content URIs.

For example, the Storage Access Framework allows users to select documents through the system file picker without requiring broad storage permissions.

Avoid requesting broad storage access when a user-selected file or app-specific storage is sufficient.

# 🗁 Contacts Permission

Reading contacts requires:

```xml
<uses-permission android:name="android.permission.READ_CONTACTS" />
```

Writing contacts requires:

```xml
<uses-permission android:name="android.permission.WRITE_CONTACTS" />
```

These are dangerous permissions and require runtime authorization when applicable.

Request access only when the user activates a feature that needs contact information.

# 🗁 Calendar Permission

Calendar access can involve reading or modifying calendar data.

Manifest declarations:

```xml
<uses-permission android:name="android.permission.READ_CALENDAR" />

<uses-permission android:name="android.permission.WRITE_CALENDAR" />
```

Calendar permissions should be requested only when the application directly accesses calendar data through the relevant APIs.

For simpler event creation workflows, consider using an appropriate calendar intent instead.

# 🗁 Bluetooth Permissions

Bluetooth permissions changed significantly in Android 12.

For applications targeting Android 12 or later, common permissions include:

```xml
<uses-permission
    android:name="android.permission.BLUETOOTH_SCAN" />

<uses-permission
    android:name="android.permission.BLUETOOTH_CONNECT" />

<uses-permission
    android:name="android.permission.BLUETOOTH_ADVERTISE" />
```

These permissions are runtime permissions.

Their purposes include:

| Permission | Purpose |
|---|---|
| `BLUETOOTH_SCAN` | Discover nearby Bluetooth devices |
| `BLUETOOTH_CONNECT` | Communicate with paired or connected devices |
| `BLUETOOTH_ADVERTISE` | Make the device discoverable to nearby devices |

For older Android versions, legacy Bluetooth permissions may be required.

Example compatibility declarations:

```xml
<uses-permission
    android:name="android.permission.BLUETOOTH"
    android:maxSdkVersion="30" />

<uses-permission
    android:name="android.permission.BLUETOOTH_ADMIN"
    android:maxSdkVersion="30" />
```

Bluetooth scanning may also interact with location requirements depending on the Android version, target SDK, and scanning use case.

# 🗁 Nearby Wi-Fi Devices

Android provides nearby Wi-Fi permissions for certain Wi-Fi operations.

Examples include:

```xml
<uses-permission android:name="android.permission.NEARBY_WIFI_DEVICES" />
```

This permission applies to supported nearby Wi-Fi operations on Android 13 and later.

Some operations may still require location permissions depending on the operation and platform behavior.

# 🗁 Notification Permission

Android 13 introduced the runtime notification permission for applications targeting Android 13 or later.

Manifest declaration:

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

Request:

```kotlin
private val requestNotificationPermission =
    registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { isGranted ->

        if (isGranted) {
            // Notifications are authorized.
        } else {
            // Handle notification denial.
        }
    }
```

Launch the request when the application has a meaningful reason to send notifications.

The permission is not required in the same way on earlier Android versions.

# 🗁 Special Permissions

Some Android capabilities are controlled through dedicated system settings rather than the standard runtime permission dialog.

Examples include:

* Display over other apps.
* Modify system settings.
* Manage all files access.
* Install unknown applications.
* Exact alarm access.
* Notification listener access.
* Accessibility service access.

These capabilities often require users to enable access through a dedicated Settings screen.

# 🗁 Display Over Other Apps

Applications that need to draw over other applications may require the overlay capability.

Manifest declaration:

```xml
<uses-permission
    android:name="android.permission.SYSTEM_ALERT_WINDOW" />
```

Check authorization:

```kotlin
if (Settings.canDrawOverlays(this)) {
    // Overlay access is available.
} else {
    val intent = Intent(
        Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
        Uri.parse("package:$packageName")
    )

    startActivity(intent)
}
```

The user must authorize this access through system settings.

# 🗁 Manage All Files Access

Some file-management applications require broad access to shared storage.

Manifest declaration:

```xml
<uses-permission
    android:name="android.permission.MANAGE_EXTERNAL_STORAGE" />
```

Check access:

```kotlin
if (Environment.isExternalStorageManager()) {
    // Broad storage access is available.
}
```

This capability is highly restricted and is intended for applications whose core functionality genuinely requires broad file-management access.

Most applications should use scoped storage, MediaStore, or the Storage Access Framework instead.

# 🗁 Modify System Settings

Applications that need to modify certain system settings may require:

```xml
<uses-permission
    android:name="android.permission.WRITE_SETTINGS" />
```

Check authorization:

```kotlin
if (Settings.System.canWrite(this)) {
    // Application can modify permitted system settings.
}
```

Request access through the appropriate system settings screen when necessary.

# 🗁 Exact Alarm Permission

Some applications need precise alarm scheduling.

Android provides special access mechanisms for exact alarms.

Relevant manifest declarations include:

```xml
<uses-permission
    android:name="android.permission.SCHEDULE_EXACT_ALARM" />
```

Another permission is:

```xml
<uses-permission
    android:name="android.permission.USE_EXACT_ALARM" />
```

These permissions have different eligibility and policy requirements.

Check exact alarm authorization using:

```kotlin
val alarmManager =
    getSystemService(AlarmManager::class.java)

val canScheduleExactAlarms =
    alarmManager.canScheduleExactAlarms()
```

Use exact alarms only when the application's core functionality requires precise timing. For deferrable work, consider WorkManager.

# 🗁 Permission Groups

Android organizes related dangerous permissions into permission groups for system presentation and management.

Examples include:

* Camera.
* Location.
* Microphone.
* Contacts.
* Calendar.
* Nearby devices.

Permission groups should not be treated as a permanent authorization contract.

Applications must check each permission they need individually rather than assuming that authorization for one permission automatically grants every related permission.

# 🗁 Permission Compatibility Across Android Versions

Permission behavior changes across Android releases.

Applications must consider:

* Device API level.
* Application target SDK.
* Permission introduction version.
* Runtime permission behavior.
* Partial media access.
* One-time permissions.
* Background access restrictions.
* System settings changes.

Example version overview:

| Android version | Permission-related change |
|---|---|
| Android 6.0 | Runtime permissions introduced |
| Android 10 | Scoped storage introduced |
| Android 11 | One-time permissions and additional storage restrictions |
| Android 12 | Approximate location choice and Bluetooth permission changes |
| Android 13 | Notification runtime permission and granular media permissions |
| Android 14 | Selected-photo access and additional permission behavior |
| Android 15 | Further privacy and background-access restrictions |

Always consult the official documentation for the specific API level and target SDK.

# 🗁 One-Time Permissions

Android supports one-time authorization for certain sensitive permissions.

Depending on the Android version and permission, users may grant temporary access to:

* Camera.
* Microphone.
* Location.

The application should not assume that a previously granted permission remains available indefinitely.

Check permission status whenever the protected feature is activated.

# 🗁 Permission Auto-Reset

Android may reset unused application permissions automatically.

This behavior helps protect user privacy.

Applications should not assume that permissions granted during an earlier session are still granted.

Check permissions before using protected functionality.

# 🗁 Requesting Permissions in Jetpack Compose

Jetpack Compose applications can request runtime permissions using Activity Result APIs.

For a simple permission workflow, `rememberLauncherForActivityResult` can be used.

Example:

```kotlin
@Composable
fun CameraPermissionScreen() {

    val context = LocalContext.current

    var permissionGranted by remember {
        mutableStateOf(
            ContextCompat.checkSelfPermission(
                context,
                Manifest.permission.CAMERA
            ) == PackageManager.PERMISSION_GRANTED
        )
    }

    val permissionLauncher =
        rememberLauncherForActivityResult(
            ActivityResultContracts.RequestPermission()
        ) { granted ->

            permissionGranted = granted
        }

    Column {

        if (permissionGranted) {
            Text("Camera permission granted")
        } else {
            Button(
                onClick = {
                    permissionLauncher.launch(
                        Manifest.permission.CAMERA
                    )
                }
            ) {
                Text("Request Camera Permission")
            }
        }
    }
}
```

This example checks the permission when the composable is initialized and updates state after the permission request.

For production applications, also recheck permission when returning from system settings or when the screen resumes.

# 🗁 Permission Handling Architecture

Permission logic should be separated from unrelated application functionality.

A possible structure:

```text
app/
├── data/
│   └── repository/
├── domain/
│   └── usecase/
├── permissions/
│   ├── PermissionManager.kt
│   └── PermissionState.kt
├── ui/
│   ├── camera/
│   └── settings/
└── MainActivity.kt
```

A permission manager can centralize permission checks and related application logic.

However, the Activity or Compose UI should own the actual permission launcher because permission requests are tied to the Android activity-result lifecycle.

# 🗁 Permission Best Practices

* Request permissions only when required.
* Explain the purpose before requesting sensitive access when appropriate.
* Prefer system pickers and intents over broad permissions.
* Check permission status before accessing protected resources.
* Handle denied permissions gracefully.
* Support approximate location when precise location is unnecessary.
* Respect partial media access.
* Follow background location restrictions.
* Use the Activity Result API.
* Recheck permissions after returning from Settings.
* Avoid repeatedly requesting denied permissions.
* Do not assume permission groups grant related permissions automatically.
* Test behavior across Android versions.
* Keep permission declarations limited to genuine application requirements.

# 🗁 Common Permission Mistakes

**Mistake: Declaring a Permission but Not Requesting It**

Dangerous permissions generally require runtime authorization.

**Better approach:** Check and request permission before accessing the protected resource.

**Mistake: Requesting Every Permission at Startup**

Unnecessary permission dialogs reduce user trust.

**Better approach:** Request permissions in context when users activate the relevant feature.

**Mistake: Assuming Permission Is Permanently Granted**

Users can revoke permissions or Android can reset unused permissions.

**Better approach:** Recheck authorization whenever protected functionality is used.

**Mistake: Requesting Broad Storage Access for a Single File**

This exposes more user data than the feature requires.

**Better approach:** Use the Storage Access Framework or Photo Picker.

**Mistake: Ignoring Approximate Location**

Users may grant approximate location even when precise location was requested.

**Better approach:** Handle approximate and precise location states separately.

**Mistake: Ignoring Permission Denial**

An application may crash or become unusable when permission is denied.

**Better approach:** Provide a clear explanation and an alternative workflow.

**Mistake: Treating Special Permissions Like Runtime Permissions**

Some capabilities require dedicated Settings authorization.

**Better approach:** Use the appropriate system settings intent and verify the authorization afterward.

# 🗁 Practical Exercises

**Exercise 1: Camera Permission**

* Create an Android application.
* Declare the camera permission.
* Check permission status.
* Request camera authorization.
* Handle permission denial.

**Exercise 2: Microphone Permission**

* Declare microphone permission.
* Request access when recording begins.
* Handle denial.
* Verify that recording is unavailable without authorization.

**Exercise 3: Location Permission**

* Request approximate location.
* Request precise location when genuinely necessary.
* Handle approximate-only access.
* Display the appropriate location state.

**Exercise 4: Photo Picker**

* Implement the Android Photo Picker.
* Allow users to select an image.
* Display the selected image.
* Read the selected content using its URI.

**Exercise 5: Notification Permission**

* Declare notification permission.
* Request authorization on supported Android versions.
* Create a notification channel.
* Display a notification when authorized.

**Exercise 6: Bluetooth Permission**

* Declare the appropriate Bluetooth permissions.
* Request nearby-device authorization.
* Discover supported devices.
* Handle permission denial.

**Exercise 7: Permission Settings**

* Request a dangerous permission.
* Handle repeated denial.
* Open application settings.
* Recheck authorization when the application resumes.

**Exercise 8: Compose Permission Handling**

* Create a Compose screen.
* Request camera permission.
* Display permission status.
* Update the UI when authorization changes.

**Exercise 9: Android Version Compatibility**

* Test permissions on multiple Android API levels.
* Compare media permissions.
* Test notification authorization.
* Observe approximate and precise location behavior.

**Exercise 10: Permission Architecture**

* Create a reusable permission-state model.
* Separate permission-related logic from business logic.
* Implement lifecycle-aware permission checks.
* Test granted, denied, and unavailable states.

# 🗁 Official Documentation

* [Request App Permissions](https://developer.android.com/training/permissions/requesting)
* [Android Permissions Overview](https://developer.android.com/guide/topics/permissions/overview)
* [Declare App Permissions](https://developer.android.com/guide/topics/permissions/overview#declare)
* [Runtime Permissions](https://developer.android.com/training/permissions/requesting)
* [Activity Result APIs](https://developer.android.com/training/basics/intents/result)
* [Location Permissions](https://developer.android.com/develop/sensors-and-location/location/permissions)
* [Photo Picker](https://developer.android.com/training/data-storage/shared/photopicker)
* [Android Storage](https://developer.android.com/training/data-storage)
* [Notification Runtime Permission](https://developer.android.com/develop/ui/views/notifications/notification-permission)
* [Bluetooth Permissions](https://developer.android.com/develop/connectivity/bluetooth/bt-permissions)
* [Network Security Configuration](https://developer.android.com/privacy-and-security/security-config)

# 🗁 Final Notes

Android permissions are a fundamental part of application security and user privacy.

A well-designed application requests only the access it needs, explains why that access is required, and continues to function gracefully when users decline.

Modern Android development should favor system-provided pickers and narrowly scoped access over broad permissions.

The next topic is Android Background Work, covering background execution, WorkManager, services, foreground services, scheduling, and reliable background processing.
