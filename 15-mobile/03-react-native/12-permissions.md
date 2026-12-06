# React Native Permissions

Permissions control how React Native applications access protected device features, operating system resources, and user information.

Mobile operating systems restrict access to sensitive capabilities to protect user privacy and device security.

Applications must request permission before accessing certain resources, such as:

* Camera.
* Microphone.
* Location.
* Contacts.
* Photos and media.
* Notifications.
* Bluetooth.
* Calendar.
* Device sensors.
* Background location.
* Nearby devices.

React Native applications interact with the native permission systems provided by Android and iOS.

Understanding permissions is essential for developing secure, privacy-conscious, and platform-compatible mobile applications.

# 🗁 Understanding Mobile Permissions

A permission is an authorization granted by the operating system or user that allows an application to access a protected resource.

For example, an application that scans QR codes needs access to the device camera.

The typical permission workflow:

```mermaid
flowchart TD
    A["Application Needs a Device Feature"] --> B["Check Existing Permission"]
    B --> C{"Permission Granted?"}
    C -->|Yes| D["Access Device Feature"]
    C -->|No| E["Request Permission"]
    E --> F{"User Decision"}
    F -->|Allow| D
    F -->|Deny| G["Handle Permission Denial"]
    G --> H["Continue Without Feature or Explain Requirement"]
```

Permission handling should be implemented before accessing protected device functionality.

# 🗁 Why Permissions Are Important

Permissions provide several benefits:

* Protect user privacy.
* Restrict unauthorized resource access.
* Prevent unnecessary data collection.
* Control access to sensitive device capabilities.
* Improve application security.
* Support operating system privacy policies.
* Give users control over application behavior.

Applications should request only the permissions necessary for their functionality.

# 🗁 Permission Categories

Mobile operating systems classify permissions according to their sensitivity and behavior.

| Permission Category | Description | Examples |
|---|---|---|
| Normal | Lower-risk access | Internet access |
| Dangerous | Sensitive user or device data | Camera, location |
| Runtime | Requested while application runs | Microphone |
| Special | Requires special system authorization | Android overlay access |
| Background | Access while application is not active | Background location |

The exact classification and request workflow depend on the operating system and its version.

# 🗁 Android Permission System

Android provides a permission framework that controls application access to protected resources.

Android permissions are declared in the application manifest.

Some permissions are granted automatically, while sensitive permissions require runtime user approval.

Android permission categories include:

* Normal permissions.
* Dangerous permissions.
* Signature permissions.
* Special permissions.
* Runtime permissions.

# 🗁 Android Manifest Permissions

Android permissions are commonly declared in:

`android/app/src/main/AndroidManifest.xml`

Example:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />

    <uses-permission android:name="android.permission.CAMERA" />

    <uses-permission android:name="android.permission.RECORD_AUDIO" />

    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />

    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

    <application
        android:name=".MainApplication"
        android:label="@string/app_name">

    </application>

</manifest>
```

Declaring a permission does not necessarily grant it. Dangerous permissions must also be requested at runtime.

# 🗁 Android Runtime Permissions

Runtime permissions are requested while the application is running.

Typical workflow:

1. Check whether permission is already granted.
2. Explain why the application needs it when appropriate.
3. Request permission.
4. Handle the user's decision.
5. Access the protected resource only when authorized.

Android provides native APIs for permission requests.

React Native applications can use a library such as `react-native-permissions` to simplify cross-platform permission handling.

# 🗁 iOS Permission System

iOS uses a privacy-oriented permission model.

Applications must provide usage descriptions for protected resources in `Info.plist`.

The operating system displays permission prompts when the application requests access.

Common iOS permissions include:

* Camera.
* Microphone.
* Location.
* Contacts.
* Photos.
* Bluetooth.
* Calendars.
* Notifications.
* Motion and fitness data.

# 🗁 iOS Info.plist Configuration

The iOS application configuration is generally located in:

`ios/MyApp/Info.plist`

Example:

```xml
<key>NSCameraUsageDescription</key>
<string>Camera access is required to scan QR codes.</string>

<key>NSMicrophoneUsageDescription</key>
<string>Microphone access is required to record audio.</string>

<key>NSLocationWhenInUseUsageDescription</key>
<string>Location access is required to show nearby services.</string>

<key>NSPhotoLibraryUsageDescription</key>
<string>Photo library access is required to select images.</string>
```

Usage descriptions should explain the actual purpose of accessing each resource.

Missing required usage descriptions can cause permission requests to fail or the application to terminate.

# 🗁 React Native Permissions Library

`react-native-permissions` provides a unified API for checking and requesting native permissions.

It supports Android and iOS permission handling.

Install:

```bash
npm install react-native-permissions
```

For iOS:

```bash
cd ios
pod install
cd ..
```

The library requires platform-specific configuration for the permissions used by the application.

Follow its current installation instructions for the React Native version and native project setup.

# 🗁 Configuring iOS Permissions

The library uses a Podfile setup to include selected iOS permission handlers.

Example:

```ruby
setup_permissions([
  'Camera',
  'LocationWhenInUse',
  'Microphone',
  'PhotoLibrary'
])
```

The exact permission identifiers must match the library's supported handler names.

After modifying native configuration, install CocoaPods dependencies and rebuild the application.

# 🗁 Checking Permissions

Use `check()` to inspect the current permission status.

Example:

```tsx
import {
  check,
  PERMISSIONS,
  RESULTS
} from 'react-native-permissions';

async function checkCameraPermission() {
  const status = await check(
    PERMISSIONS.ANDROID.CAMERA
  );

  if (status === RESULTS.GRANTED) {
    console.log('Camera permission granted');
  }
}
```

Permission constants must match the target platform.

# 🗁 Requesting Permissions

Use `request()` to ask the user for permission.

```tsx
import {
  request,
  PERMISSIONS,
  RESULTS
} from 'react-native-permissions';

async function requestCameraPermission() {
  const status = await request(
    PERMISSIONS.ANDROID.CAMERA
  );

  switch (status) {
    case RESULTS.GRANTED:
      console.log('Permission granted');
      break;

    case RESULTS.DENIED:
      console.log('Permission denied');
      break;

    case RESULTS.BLOCKED:
      console.log('Permission blocked');
      break;

    case RESULTS.UNAVAILABLE:
      console.log('Permission unavailable');
      break;

    default:
      console.log('Permission status:', status);
  }
}
```

# 🗁 Permission Statuses

The `react-native-permissions` library provides several permission status values.

| Status | Meaning |
|---|---|
| `UNAVAILABLE` | Feature or permission is unavailable |
| `DENIED` | Permission has not been granted and can generally be requested |
| `GRANTED` | Permission is granted |
| `BLOCKED` | Permission cannot currently be requested through the normal prompt |
| `LIMITED` | Access is granted with restrictions where supported |

Not every status is available for every permission or platform.

# 🗁 Platform-Specific Permission Constants

Permission constants differ between Android and iOS.

Example:

```tsx
import {
  PERMISSIONS,
  Platform
} from 'react-native-permissions';

const cameraPermission =
  Platform.OS === 'ios'
    ? PERMISSIONS.IOS.CAMERA
    : PERMISSIONS.ANDROID.CAMERA;
```

This approach allows shared JavaScript code to select the appropriate native permission.

# 🗁 Camera Permission

Camera permission allows applications to access the device camera.

Common use cases:

* QR code scanning.
* Barcode scanning.
* Profile image capture.
* Document scanning.
* Video recording.
* Augmented reality.

Android manifest:

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

iOS configuration:

```xml
<key>NSCameraUsageDescription</key>
<string>Camera access is required to capture photos.</string>
```

Request permission:

```tsx
import {
  request,
  PERMISSIONS,
  RESULTS,
  Platform
} from 'react-native-permissions';

async function requestCameraAccess() {
  const permission =
    Platform.OS === 'ios'
      ? PERMISSIONS.IOS.CAMERA
      : PERMISSIONS.ANDROID.CAMERA;

  const result = await request(permission);

  return result === RESULTS.GRANTED;
}
```

# 🗁 Microphone Permission

Microphone permission allows applications to record audio.

Common use cases:

* Voice messages.
* Audio recording.
* Video recording with sound.
* Voice communication.
* Speech recognition.

Android manifest:

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

iOS configuration:

```xml
<key>NSMicrophoneUsageDescription</key>
<string>Microphone access is required to record voice messages.</string>
```

# 🗁 Location Permission

Location permissions allow applications to access device location information.

Common use cases:

* Maps.
* Navigation.
* Nearby services.
* Delivery tracking.
* Geolocation-based features.
* Location-aware notifications.

Android permissions:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

iOS usage descriptions:

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>Location is used to display nearby services.</string>

<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>Location is used to support background tracking.</string>
```

Location access should be limited to the level necessary for the application's functionality.

# 🗁 Foreground Location vs Background Location

**Foreground location**

Location access while the application is actively being used or otherwise meets the operating system's foreground-use conditions.

**Background location**

Location access while the application is not actively visible.

Comparison:

| Feature | Foreground Location | Background Location |
|---|---|---|
| Application visible | Usually | Not required |
| Permission complexity | Lower | Higher |
| Battery consumption | Usually lower | Potentially higher |
| Typical use | Nearby services | Continuous tracking |
| Privacy impact | More limited | More significant |

Background location requires additional platform-specific configuration and user authorization.

# 🗁 Photo Library Permission

Applications may need access to photos and videos stored on a device.

Typical use cases:

* Profile image selection.
* Document attachments.
* Image editing.
* Media sharing.

iOS supports limited photo library access, allowing users to select specific items rather than granting access to the entire library.

Android uses version-dependent media permissions and system photo picker functionality.

Android media permissions may include:

```xml
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />

<uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />
```

Android's permission model changes across operating system versions. Applications should use the appropriate media picker and permission approach for their target SDK.

# 🗁 Android Storage Permissions

Older Android versions used broad external storage permissions.

Modern Android versions introduce scoped storage and more restricted media access.

Important concepts:

* Scoped storage.
* App-specific directories.
* Media collections.
* Storage Access Framework.
* System photo picker.
* Runtime media permissions.

Avoid requesting broad storage permissions when application-specific directories or system pickers satisfy the requirement.

# 🗁 Contacts Permission

Contacts permission allows an application to access the user's address book.

Common use cases:

* Contact selection.
* Social connections.
* Communication applications.
* Contact synchronization.

Android manifest:

```xml
<uses-permission android:name="android.permission.READ_CONTACTS" />

<uses-permission android:name="android.permission.WRITE_CONTACTS" />
```

iOS usage description:

```xml
<key>NSContactsUsageDescription</key>
<string>Contacts access is used to help you find people you know.</string>
```

Request access only when the user initiates a feature that requires contacts.

# 🗁 Notification Permission

Notification permissions control whether applications can display notifications.

Android 13 and later introduced the runtime `POST_NOTIFICATIONS` permission for notifications.

Android manifest:

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

iOS does not use the same manifest permission model. Notification authorization is requested through the UserNotifications framework.

Notifications may include:

* Local notifications.
* Remote push notifications.
* Scheduled reminders.
* Background notifications.

Notification permission is covered further in the dedicated notifications documentation.

# 🗁 Bluetooth Permission

Bluetooth permissions allow applications to interact with Bluetooth devices.

Common use cases:

* Wearable devices.
* Wireless accessories.
* Device discovery.
* Bluetooth Low Energy communication.
* Hardware integrations.

Android 12 and later introduced permissions such as:

```xml
<uses-permission android:name="android.permission.BLUETOOTH_SCAN" />

<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />

<uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE" />
```

Older Android versions use additional legacy Bluetooth permissions.

Some Bluetooth operations also involve location-related permissions depending on Android version and use case.

iOS applications must provide appropriate Bluetooth usage descriptions and follow Core Bluetooth authorization requirements.

# 🗁 Calendar Permission

Calendar access allows applications to read or modify calendar events.

Android permissions:

```xml
<uses-permission android:name="android.permission.READ_CALENDAR" />

<uses-permission android:name="android.permission.WRITE_CALENDAR" />
```

iOS usage description keys depend on the required level of calendar access and platform version.

Calendar integrations should request only the required access level.

# 🗁 Biometric Authentication

Biometric authentication uses device-supported biometric mechanisms to verify a user's identity.

Examples:

* Fingerprint.
* Face recognition.
* Other supported biometric authentication mechanisms.

Biometric authentication is different from ordinary application permissions.

It generally uses platform authentication APIs rather than a camera or contacts permission.

Common use cases:

* Unlocking an application.
* Confirming sensitive actions.
* Reauthorizing access.
* Protecting locally stored credentials.

React Native applications can integrate biometric functionality using platform-specific libraries or Expo LocalAuthentication.

# 🗁 Expo Permissions

Expo provides APIs and modules for managing permissions across supported native capabilities.

Many Expo modules include their own permission APIs.

Examples:

* Expo Camera.
* Expo Location.
* Expo ImagePicker.
* Expo Notifications.
* Expo MediaLibrary.
* Expo Contacts.

Install the required package using:

```bash
npx expo install expo-camera
```

Permission handling is generally performed through the installed module's API.

# 🗁 Expo Camera Permission

Example:

```tsx
import {
  CameraView,
  useCameraPermissions
} from 'expo-camera';

function CameraScreen() {
  const [
    permission,
    requestPermission
  ] = useCameraPermissions();

  if (!permission) {
    return null;
  }

  if (!permission.granted) {
    return null;
  }

  return <CameraView style={{ flex: 1 }} />;
}
```

A complete screen should provide an interface that explains the permission requirement and invokes `requestPermission()` when the user chooses to continue.

# 🗁 Expo Location Permission

Install:

```bash
npx expo install expo-location
```

Request foreground location:

```tsx
import * as Location from 'expo-location';

async function requestLocation() {
  const {
    status
  } = await Location.requestForegroundPermissionsAsync();

  if (status !== 'granted') {
    return null;
  }

  const location = await Location.getCurrentPositionAsync({});

  return location.coords;
}
```

The application should handle denied permissions and location-service availability separately.

# 🗁 Expo ImagePicker Permission

Install:

```bash
npx expo install expo-image-picker
```

Example:

```tsx
import * as ImagePicker from 'expo-image-picker';

async function selectImage() {
  const permission =
    await ImagePicker.requestMediaLibraryPermissionsAsync();

  if (!permission.granted) {
    return null;
  }

  const result =
    await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ['images'],
      allowsEditing: true,
      quality: 0.8
    });

  if (result.canceled) {
    return null;
  }

  return result.assets[0];
}
```

A system photo picker may provide selected media without requiring broad access to the user's entire photo library.

# 🗁 Permission Request Timing

Permission requests should happen when the user needs the associated functionality.

Poor approach:

* Request every possible permission during application startup.
* Request permissions unrelated to the current screen.
* Display multiple permission prompts without context.

Better approach:

* Explain the feature.
* Request permission when the user initiates it.
* Handle denial gracefully.
* Continue supporting unrelated application features.

Example workflow:

```mermaid id="1l74kb"
flowchart TD
    A["User Opens Camera Feature"] --> B["Explain Camera Requirement"]
    B --> C["User Selects Continue"]
    C --> D["Check Permission"]
    D --> E{"Granted?"}
    E -->|Yes| F["Open Camera"]
    E -->|No| G["Request Permission"]
    G --> H{"Decision"}
    H -->|Allowed| F
    H -->|Denied| I["Show Alternative or Help"]
```

# 🗁 Permission Denial Handling

Users may deny a permission request.

Applications should not assume that every permission will be granted.

Possible responses:

* Disable the dependent feature.
* Explain the permission requirement.
* Offer an alternative workflow.
* Allow the user to continue using unrelated features.
* Provide access to application settings when necessary.

Example:

```tsx
import {
  RESULTS,
  request,
  openSettings,
  PERMISSIONS,
  Platform
} from 'react-native-permissions';

async function handleCameraPermission() {
  const permission =
    Platform.OS === 'ios'
      ? PERMISSIONS.IOS.CAMERA
      : PERMISSIONS.ANDROID.CAMERA;

  const status = await request(permission);

  if (status === RESULTS.GRANTED) {
    return true;
  }

  if (status === RESULTS.BLOCKED) {
    await openSettings();
  }

  return false;
}
```

Opening application settings should generally be offered after explaining why the user may need to change the permission.

# 🗁 Checking Permission Before Access

A common design mistake is accessing a protected resource without checking authorization.

A reusable permission function can help.

```tsx
import {
  check,
  request,
  RESULTS,
  Permission
} from 'react-native-permissions';

export async function ensurePermission(
  permission: Permission
): Promise<boolean> {
  let status = await check(permission);

  if (status === RESULTS.GRANTED) {
    return true;
  }

  if (status === RESULTS.DENIED) {
    status = await request(permission);
  }

  return status === RESULTS.GRANTED ||
    status === RESULTS.LIMITED;
}
```

The handling of `LIMITED` should depend on whether the application can operate correctly with restricted access.

# 🗁 Permission State Management

Permission status can change outside the application.

For example:

1. The user denies camera permission.
2. The application displays a permission explanation.
3. The user opens system settings.
4. The user enables camera access.
5. The user returns to the application.

The application should refresh permission status when it becomes active again.

React Native's `AppState` API can help detect foreground transitions.

Example:

```tsx
import {
  AppState
} from 'react-native';

const subscription = AppState.addEventListener(
  'change',
  nextState => {
    if (nextState === 'active') {
      console.log('Application became active');
      // Recheck relevant permissions.
    }
  }
);

// Remove when no longer needed.
subscription.remove();
```

# 🗁 Special Android Permissions

Some Android capabilities require special system authorization rather than ordinary runtime permission requests.

Examples:

* Display over other apps.
* Modify system settings.
* Usage access.
* All-files access.
* Exact alarm scheduling in applicable cases.

These permissions often require the user to visit a dedicated system settings screen.

Do not treat special permissions as ordinary dangerous permissions.

Request them only when the application's core functionality genuinely requires them.

# 🗁 Permission Revocation

Users can revoke permissions after granting them.

Applications should handle permission changes gracefully.

Possible consequences:

* Camera access stops working.
* Location updates become unavailable.
* Contacts cannot be retrieved.
* Notifications are disabled.
* Media access becomes limited.

Recheck permission status before important protected operations and when returning from system settings.

# 🗁 Privacy and Data Minimization

Permission authorization does not automatically justify collecting or retaining all accessible information.

Applications should follow data minimization principles.

Best practices:

* Request only necessary permissions.
* Explain the purpose of each request.
* Avoid collecting unnecessary personal information.
* Process data locally where practical.
* Protect transmitted data.
* Avoid retaining information longer than necessary.
* Provide meaningful privacy controls.
* Respect permission changes.
* Avoid accessing protected resources without a user-facing feature.

# 🗁 Testing Permissions

Permission behavior should be tested across multiple device states.

Important test cases:

| Test Case | Expected Behavior |
|---|---|
| Permission granted | Feature works |
| Permission denied | Feature handles denial |
| Permission blocked | Application explains settings workflow |
| Permission limited | Feature supports restricted access |
| Permission revoked | Application detects unavailable access |
| Feature unavailable | Application provides an alternative |
| Application restarted | Permission status is checked again |
| OS upgraded | Application handles changed permission rules |

Testing should include supported Android and iOS versions.

# 🗁 Android Permission Testing

Android provides tools for inspecting and changing application permissions.

Using ADB:

Check permissions:

```bash
adb shell dumpsys package com.example.app
```

Grant a permission:

```bash
adb shell pm grant com.example.app android.permission.CAMERA
```

Revoke a permission:

```bash
adb shell pm revoke com.example.app android.permission.CAMERA
```

Reset permission-related application state where supported:

```bash
adb shell pm reset-permissions
```

ADB commands depend on the device, Android version, and permission type. Some permissions cannot be granted through ordinary `pm grant` commands.

# 🗁 iOS Permission Testing

iOS provides privacy controls through application settings and system prompts.

Testing approaches include:

* Resetting location and privacy settings.
* Changing application-specific permissions.
* Testing fresh application installations.
* Testing limited photo library access.
* Testing permission revocation.
* Verifying usage descriptions.

Use Xcode and the iOS Simulator to inspect application behavior.

# 🗁 Common Permission Errors

**Permission request does not appear**

Possible causes:

* Permission was already requested and denied.
* Permission is blocked.
* Required native configuration is missing.
* Permission handler is not configured.
* The operating system does not support the requested capability.

**Camera access fails**

Possible causes:

* Camera permission denied.
* Missing Android manifest declaration.
* Missing iOS usage description.
* Camera hardware unavailable.
* Another application is using the camera.

**Location is unavailable**

Possible causes:

* Location permission denied.
* Device location services disabled.
* Background location not configured.
* Location provider unavailable.
* Application requests an unsupported permission level.

**Photo selection fails**

Possible causes:

* Missing native configuration.
* Restricted photo library access.
* Unsupported media type.
* User cancelled the picker.
* Selected asset is no longer accessible.

**Permission works on Android but not iOS**

Possible causes:

* Missing `Info.plist` usage description.
* Incorrect iOS permission handler.
* Different platform permission behavior.
* Unsupported iOS API configuration.

# 🗁 Permission Best Practices

* Request permissions only when necessary.
* Explain why each permission is required.
* Declare required Android manifest permissions.
* Configure iOS usage descriptions.
* Check permission status before accessing protected features.
* Handle denied and blocked states.
* Support limited permissions where possible.
* Recheck permission status after returning from settings.
* Avoid requesting background access without a strong functional requirement.
* Use system pickers when they eliminate unnecessary broad access.
* Test on multiple operating system versions.
* Respect user privacy decisions.
* Keep native permission configuration synchronized with application functionality.

# 🗁 Practical Exercises

**Exercise 1: Camera Permission**

Build a camera application.

Requirements:

* Check camera permission.
* Request access.
* Display the camera interface when authorized.
* Handle permission denial.
* Provide an alternative screen when access is unavailable.

**Exercise 2: Location Permission**

Build a nearby services application.

Requirements:

* Request foreground location.
* Retrieve device coordinates.
* Display location information.
* Handle denied permission.
* Handle disabled location services.

**Exercise 3: Photo Library Access**

Build a profile image selector.

Requirements:

* Request or use the appropriate media picker access.
* Select an image.
* Preview the selected image.
* Handle cancellation.
* Support limited photo library access where applicable.

**Exercise 4: Microphone Permission**

Build a voice recording interface.

Requirements:

* Request microphone access.
* Start recording when authorized.
* Handle denial.
* Stop recording.
* Save the recording.

**Exercise 5: Permission Settings Workflow**

Build a permission management screen.

Requirements:

* Display current permission status.
* Request permissions.
* Handle blocked permissions.
* Open application settings when appropriate.
* Refresh permission status when returning.

**Exercise 6: Cross-Platform Permission Manager**

Create a reusable permission utility.

Requirements:

* Support Android and iOS.
* Check permission status.
* Request permissions.
* Handle denied and blocked states.
* Provide consistent results to application components.

# 🗁 Official Documentation and Resources

* [React Native Permissions Library](https://github.com/zoontek/react-native-permissions)
* [React Native AppState](https://reactnative.dev/docs/appstate)
* [Android Permissions Overview](https://developer.android.com/guide/topics/permissions/overview)
* [Android Runtime Permissions](https://developer.android.com/training/permissions/requesting)
* [Android Permission Best Practices](https://developer.android.com/privacy-and-security/minimize-permission-requests)
* [Apple Privacy and Data Use](https://developer.apple.com/documentation/uikit/protecting_the_user_s_privacy)
* [Apple Requesting Access to Protected Resources](https://developer.apple.com/documentation/bundleresources/information-property-list/protected_resources)
* [Expo Camera](https://docs.expo.dev/versions/latest/sdk/camera/)
* [Expo Location](https://docs.expo.dev/versions/latest/sdk/location/)
* [Expo ImagePicker](https://docs.expo.dev/versions/latest/sdk/imagepicker/)
* [Expo Notifications](https://docs.expo.dev/versions/latest/sdk/notifications/)
* [Expo LocalAuthentication](https://docs.expo.dev/versions/latest/sdk/local-authentication/)

# 🗁 Key Takeaways

* Permissions control access to protected device resources.
* Android uses manifest declarations and runtime permission requests.
* iOS requires appropriate usage descriptions for protected resources.
* `react-native-permissions` provides a unified permission API.
* Expo modules provide permission APIs for their respective device capabilities.
* Permission statuses include granted, denied, blocked, unavailable, and limited where supported.
* Foreground and background location access have different authorization requirements.
* Users can revoke permissions after granting them.
* Applications should handle permission denial without breaking unrelated features.
* Privacy and data minimization should guide permission decisions.
* Native permission configuration must be tested across Android and iOS.
* Permissions should be requested only when the associated functionality is needed.
