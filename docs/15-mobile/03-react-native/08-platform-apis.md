# React Native Platform APIs

React Native Platform APIs provide access to native device capabilities and operating system functionality.

Mobile applications frequently interact with hardware and system services, including:

* Camera.
* Location services.
* Device information.
* Vibration.
* Clipboard.
* Share functionality.
* Linking and external applications.
* Keyboard.
* Accessibility services.
* System appearance.
* Platform-specific behavior.

React Native provides built-in APIs for common platform operations and supports native modules for capabilities that require additional native functionality.

Understanding these APIs allows developers to build applications that integrate effectively with Android and iOS.

# 🗁 Understanding Platform APIs

Platform APIs connect JavaScript application code with native operating system functionality.

React Native uses its native architecture to communicate between JavaScript and native platform components.

A simplified architecture:

```mermaid
flowchart TD
    A["React Native Application"] --> B["JavaScript / TypeScript"]
    B --> C["React Native APIs"]
    C --> D["Native Platform Implementation"]
    D --> E["Android APIs"]
    D --> F["iOS APIs"]
    E --> G["Device Hardware and Services"]
    F --> G
```

Platform APIs may have different implementations or capabilities depending on the operating system.

For example:

* Android and iOS expose different permission systems.
* Camera behavior can vary between devices.
* Location availability depends on device settings.
* Clipboard APIs may have platform-specific restrictions.
* Background execution differs between operating systems.

# 🗁 Platform Detection

React Native provides the `Platform` module for detecting the operating system and adapting application behavior.

Import:

```tsx
import {
  Platform
} from 'react-native';
```

**Platform.OS**

Returns the operating system identifier.

```tsx
if (Platform.OS === 'android') {
  console.log('Running on Android');
}

if (Platform.OS === 'ios') {
  console.log('Running on iOS');
}

if (Platform.OS === 'web') {
  console.log('Running on Web');
}
```

Common values include:

* `android`
* `ios`
* `web`
* `windows`
* `macos`

The actual supported values depend on the React Native runtime and target platform.

**Platform.Version**

Returns the operating system version.

```tsx
console.log(Platform.Version);
```

The returned value can differ in type and format between platforms. Do not assume it is always a semantic version string.

**Platform.select()**

Selects a value based on the current platform.

```tsx
const buttonColor = Platform.select({
  android: '#3DDC84',
  ios: '#007AFF',
  default: '#2563EB'
});
```

This is useful for platform-specific styling and configuration.

# 🗁 Platform-Specific Components

Sometimes Android and iOS require different component implementations.

React Native supports platform-specific file extensions.

Example:

```text
src/
├── components/
│   ├── CustomButton.tsx
│   ├── CustomButton.android.tsx
│   └── CustomButton.ios.tsx
```

React Native resolves the appropriate platform-specific file when importing the component.

**Android implementation:**

```tsx
import React from 'react';

import {
  Pressable,
  Text
} from 'react-native';

export default function CustomButton() {
  return (
    <Pressable>
      <Text>
        Android Button
      </Text>
    </Pressable>
  );
}
```

**iOS implementation:**

```tsx
import React from 'react';

import {
  Pressable,
  Text
} from 'react-native';

export default function CustomButton() {
  return (
    <Pressable>
      <Text>
        iOS Button
      </Text>
    </Pressable>
  );
}
```

Use platform-specific files when behavior or user experience genuinely differs between operating systems.

# 🗁 Platform.select() for Components

Platform-specific implementations can also be selected using `Platform.select()`.

```tsx
import React from 'react';

import {
  Platform,
  Text,
  View
} from 'react-native';

const PlatformMessage = Platform.select({
  android: () => (
    <Text>Android Interface</Text>
  ),

  ios: () => (
    <Text>iOS Interface</Text>
  ),

  default: () => (
    <Text>Default Interface</Text>
  )
});

function App() {
  return (
    <View>
      {PlatformMessage?.()}
    </View>
  );
}

export default App;
```

# 🗁 Device Information

Applications sometimes need information about the device environment.

Examples:

* Device model.
* Operating system version.
* Application version.
* Screen dimensions.
* Device orientation.
* Network connectivity.

React Native core does not provide every device-information capability through a single built-in API.

Common libraries include:

* `react-native-device-info`.
* `expo-device`.
* React Native's `Dimensions` API.

**Expo Device**

Install:

```bash
npx expo install expo-device
```

Example:

```tsx
import * as Device from 'expo-device';

console.log('Brand:', Device.brand);

console.log('Manufacturer:', Device.manufacturer);

console.log('Model:', Device.modelName);

console.log('OS:', Device.osName);

console.log('OS Version:', Device.osVersion);

console.log('Physical Device:', Device.isDevice);
```

Device information can help applications adapt their behavior and assist with diagnostics.

Avoid collecting device identifiers or fingerprinting information unnecessarily.

# 🗁 Screen Dimensions

React Native provides the `Dimensions` API for obtaining screen and window dimensions.

```tsx
import {
  Dimensions
} from 'react-native';

const screen = Dimensions.get('screen');

const window = Dimensions.get('window');

console.log(screen.width);

console.log(screen.height);

console.log(window.width);

console.log(window.height);
```

The difference:

| Property | Description |
|---|---|
| `screen` | Physical screen dimensions available to the application |
| `window` | Application window dimensions available for layout |

The window can differ from the screen because of system UI elements, multi-window behavior, and platform-specific layout constraints.

**Using useWindowDimensions**

`useWindowDimensions()` automatically updates when the available window dimensions change.

```tsx
import React from 'react';

import {
  View,
  Text,
  useWindowDimensions
} from 'react-native';

function ResponsiveScreen() {
  const {
    width,
    height,
    scale,
    fontScale
  } = useWindowDimensions();

  return (
    <View>
      <Text>
        Width: {width}
      </Text>

      <Text>
        Height: {height}
      </Text>

      <Text>
        Scale: {scale}
      </Text>

      <Text>
        Font Scale: {fontScale}
      </Text>
    </View>
  );
}

export default ResponsiveScreen;
```

Prefer `useWindowDimensions()` for responsive component layouts.

# 🗁 Linking API

The Linking API allows an application to open external URLs and interact with operating system URL schemes.

Common use cases:

* Open websites.
* Open email applications.
* Make phone calls.
* Open SMS applications.
* Launch external applications.
* Handle incoming deep links.

Import:

```tsx
import {
  Linking
} from 'react-native';
```

**Open a website:**

```tsx
await Linking.openURL(
  'https://reactnative.dev'
);
```

**Open an email application:**

```tsx
await Linking.openURL(
  'mailto:support@example.com'
);
```

**Open the phone dialer:**

```tsx
await Linking.openURL(
  'tel:+8801700000000'
);
```

**Open an SMS application:**

```tsx
await Linking.openURL(
  'sms:+8801700000000'
);
```

**Check whether a URL can be opened:**

```tsx
const supported = await Linking.canOpenURL(
  'https://reactnative.dev'
);

if (supported) {
  await Linking.openURL(
    'https://reactnative.dev'
  );
}
```

Support for custom URL schemes can depend on platform configuration and operating system restrictions.

# 🗁 Handling Incoming Links

Applications can receive URLs from external sources.

React Native provides:

* `Linking.getInitialURL()`
* `Linking.addEventListener()`

**Example:**

```tsx
import React, {
  useEffect
} from 'react';

import {
  Linking
} from 'react-native';

function DeepLinkHandler() {
  useEffect(() => {
    async function handleInitialURL() {
      const url = await Linking.getInitialURL();

      if (url) {
        console.log('Initial URL:', url);
      }
    }

    handleInitialURL();

    const subscription = Linking.addEventListener(
      'url',
      event => {
        console.log('Received URL:', event.url);
      }
    );

    return () => {
      subscription.remove();
    };
  }, []);

  return null;
}

export default DeepLinkHandler;
```

For full application navigation, React Navigation or Expo Router can manage deep link parsing and route resolution.

# 🗁 Clipboard API

Clipboard functionality allows users to copy and paste information.

React Native core does not provide a general cross-platform clipboard API. A common solution is `@react-native-clipboard/clipboard`.

Install:

```bash
npm install @react-native-clipboard/clipboard
```

For Expo, verify compatibility with the project and install any required native dependencies.

**Copy text:**

```tsx
import Clipboard from '@react-native-clipboard/clipboard';

function copyText() {
  Clipboard.setString('Hello React Native');
}
```

**Read text:**

```tsx
async function readClipboard() {
  const value = await Clipboard.getString();

  console.log(value);
}
```

**Example component:**

```tsx
import React from 'react';

import {
  View,
  Text,
  Pressable
} from 'react-native';

import Clipboard from '@react-native-clipboard/clipboard';

function ClipboardExample() {
  const text = 'React Native Clipboard';

  const copyText = () => {
    Clipboard.setString(text);
  };

  return (
    <View>
      <Text>
        {text}
      </Text>

      <Pressable onPress={copyText}>
        <Text>
          Copy Text
        </Text>
      </Pressable>
    </View>
  );
}

export default ClipboardExample;
```

Clipboard access may be subject to operating system privacy behavior, especially when reading clipboard contents.

# 🗁 Share API

The Share API allows users to share text or URLs through the native sharing interface.

Import:

```tsx
import {
  Share
} from 'react-native';
```

**Basic example:**

```tsx
import React from 'react';

import {
  View,
  Button,
  Share
} from 'react-native';

function ShareExample() {
  const shareContent = async () => {
    try {
      const result = await Share.share({
        message: 'Learn React Native!',
        url: 'https://reactnative.dev'
      });

      console.log(result.action);
    } catch (error) {
      console.error(error);
    }
  };

  return (
    <View>
      <Button
        title="Share"
        onPress={shareContent}
      />
    </View>
  );
}

export default ShareExample;
```

The exact behavior and supported content differ between Android and iOS.

For more advanced sharing workflows involving files or custom payloads, a dedicated native sharing library may be necessary.

# 🗁 Vibration API

The Vibration API provides basic vibration functionality.

Import:

```tsx
import {
  Vibration
} from 'react-native';
```

**Basic vibration:**

```tsx
Vibration.vibrate();
```

**Vibration with a duration:**

```tsx
Vibration.vibrate(500);
```

**Custom vibration pattern:**

```tsx
Vibration.vibrate([
  0,
  300,
  200,
  300
]);
```

The pattern represents alternating vibration and delay intervals, with platform-specific behavior.

**Stop vibration:**

```tsx
Vibration.cancel();
```

Vibration behavior depends on hardware capabilities, operating system settings, and platform implementation.

# 🗁 Haptics

Haptic feedback provides tactile responses to user interactions.

Common use cases:

* Button interactions.
* Successful operations.
* Error feedback.
* Selection changes.
* Navigation interactions.
* Important notifications.

For Expo applications, use Expo Haptics.

Install:

```bash
npx expo install expo-haptics
```

**Example:**

```tsx
import React from 'react';

import {
  View,
  Button
} from 'react-native';

import * as Haptics from 'expo-haptics';

function HapticsExample() {
  const handlePress = async () => {
    await Haptics.impactAsync(
      Haptics.ImpactFeedbackStyle.Medium
    );
  };

  return (
    <View>
      <Button
        title="Haptic Feedback"
        onPress={handlePress}
      />
    </View>
  );
}

export default HapticsExample;
```

**Notification feedback:**

```tsx
await Haptics.notificationAsync(
  Haptics.NotificationFeedbackType.Success
);
```

Haptics should be used selectively so feedback remains meaningful rather than distracting.

# 🗁 StatusBar API

The StatusBar component controls the appearance of the device status bar.

Common configuration options include:

* Text and icon color.
* Background color.
* Hidden state.
* Translucency.
* Network and system indicator behavior where supported.

Import:

```tsx
import {
  StatusBar
} from 'react-native';
```

**Example:**

```tsx
import React from 'react';

import {
  View,
  StatusBar,
  Text
} from 'react-native';

function App() {
  return (
    <View style={{ flex: 1 }}>
      <StatusBar
        barStyle="dark-content"
        backgroundColor="#ffffff"
      />

      <Text>
        Application Content
      </Text>
    </View>
  );
}

export default App;
```

On iOS, `backgroundColor` does not work in the same way as Android. Status bar appearance is generally controlled through foreground style and layout configuration.

# 🗁 Keyboard API

React Native provides keyboard-related components and APIs for managing interactions with the software keyboard.

Common requirements:

* Dismiss the keyboard.
* Detect keyboard visibility.
* Adjust layouts when the keyboard appears.
* Handle text input submission.
* Prevent the keyboard from covering important interface elements.

Import:

```tsx
import {
  Keyboard
} from 'react-native';
```

**Dismiss keyboard:**

```tsx
Keyboard.dismiss();
```

**Listen for keyboard events:**

```tsx
import React, {
  useEffect
} from 'react';

import {
  Keyboard
} from 'react-native';

function KeyboardListener() {
  useEffect(() => {
    const showSubscription = Keyboard.addListener(
      'keyboardDidShow',
      () => {
        console.log('Keyboard opened');
      }
    );

    const hideSubscription = Keyboard.addListener(
      'keyboardDidHide',
      () => {
        console.log('Keyboard closed');
      }
    );

    return () => {
      showSubscription.remove();
      hideSubscription.remove();
    };
  }, []);

  return null;
}

export default KeyboardListener;
```

Available keyboard events and their timing differ across platforms.

# 🗁 KeyboardAvoidingView

`KeyboardAvoidingView` adjusts its layout when the software keyboard appears.

It is commonly used in forms and login screens.

**Example:**

```tsx
import React from 'react';

import {
  View,
  TextInput,
  KeyboardAvoidingView,
  Platform,
  StyleSheet
} from 'react-native';

function LoginScreen() {
  return (
    <KeyboardAvoidingView
      style={styles.container}
      behavior={
        Platform.OS === 'ios'
          ? 'padding'
          : undefined
      }
    >
      <View>
        <TextInput
          placeholder="Email"
          style={styles.input}
        />

        <TextInput
          placeholder="Password"
          secureTextEntry
          style={styles.input}
        />
      </View>
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    padding: 20
  },

  input: {
    borderWidth: 1,
    borderColor: '#cccccc',
    padding: 12,
    marginBottom: 12
  }
});

export default LoginScreen;
```

The correct `behavior` and `keyboardVerticalOffset` depend on the screen layout and navigation header configuration.

# 🗁 Accessibility API

Accessibility APIs make mobile applications usable by people with different abilities.

React Native supports accessibility properties for communicating interface information to assistive technologies.

Important properties include:

* `accessible`
* `accessibilityLabel`
* `accessibilityHint`
* `accessibilityRole`
* `accessibilityState`
* `accessibilityValue`

**Example:**

```tsx
import React from 'react';

import {
  View,
  Pressable,
  Text
} from 'react-native';

function AccessibleButton() {
  return (
    <View>
      <Pressable
        accessible
        accessibilityRole="button"
        accessibilityLabel="Submit form"
        accessibilityHint="Submits the current form"
        onPress={() => {
          console.log('Submitted');
        }}
      >
        <Text>
          Submit
        </Text>
      </Pressable>
    </View>
  );
}

export default AccessibleButton;
```

**Accessibility state:**

```tsx
<Pressable
  accessibilityRole="checkbox"
  accessibilityState={{
    checked: true
  }}
>
  <Text>
    Accept Terms
  </Text>
</Pressable>
```

Accessibility should be considered throughout interface development rather than added as a final step.

# 🗁 AppState API

The AppState API provides information about the application's current foreground or background state.

Common states include:

* `active`
* `background`
* `inactive` on supported platforms

Use cases:

* Pause media playback.
* Refresh application data.
* Stop animations.
* Track foreground activity.
* Manage temporary resources.
* Update application behavior after returning to the foreground.

**Example:**

```tsx
import React, {
  useEffect,
  useState
} from 'react';

import {
  AppState,
  Text
} from 'react-native';

function AppStateExample() {
  const [appState, setAppState] = useState(
    AppState.currentState
  );

  useEffect(() => {
    const subscription = AppState.addEventListener(
      'change',
      nextState => {
        setAppState(nextState);
      }
    );

    return () => {
      subscription.remove();
    };
  }, []);

  return (
    <Text>
      Application State: {appState}
    </Text>
  );
}

export default AppStateExample;
```

**Application state flow:**

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Inactive: System interruption
    Inactive --> Background: App leaves foreground
    Background --> Active: App returns
    Active --> Background: App minimized
```

The exact lifecycle transitions depend on the operating system.

# 🗁 Appearance API

The Appearance API provides information about the system's preferred color scheme.

Common values:

* `light`
* `dark`
* `null`

Import:

```tsx
import {
  Appearance
} from 'react-native';
```

**Read system appearance:**

```tsx
const colorScheme = Appearance.getColorScheme();

console.log(colorScheme);
```

**Subscribe to appearance changes:**

```tsx
const subscription = Appearance.addChangeListener(
  ({ colorScheme }) => {
    console.log('Theme:', colorScheme);
  }
);

subscription.remove();
```

**Using useColorScheme**

The `useColorScheme()` Hook automatically subscribes to appearance changes.

```tsx
import React from 'react';

import {
  View,
  Text,
  useColorScheme
} from 'react-native';

function ThemeExample() {
  const colorScheme = useColorScheme();

  const isDark = colorScheme === 'dark';

  return (
    <View
      style={{
        flex: 1,
        backgroundColor: isDark
          ? '#111827'
          : '#ffffff'
      }}
    >
      <Text
        style={{
          color: isDark
            ? '#ffffff'
            : '#111827'
        }}
      >
        Current Theme: {colorScheme}
      </Text>
    </View>
  );
}

export default ThemeExample;
```

# 🗁 Permissions

Mobile applications often require user permission before accessing protected device capabilities.

Examples:

* Camera.
* Microphone.
* Location.
* Photo library.
* Contacts.
* Notifications.
* Bluetooth.
* Calendar.

Permission handling differs between Android and iOS.

React Native core provides the `PermissionsAndroid` API for certain Android permissions, but it does not provide a universal permission system for every platform.

**Android PermissionsAndroid**

Import:

```tsx
import {
  PermissionsAndroid,
  Platform
} from 'react-native';
```

**Request camera permission:**

```tsx
async function requestCameraPermission() {
  if (Platform.OS !== 'android') {
    return false;
  }

  const result = await PermissionsAndroid.request(
    PermissionsAndroid.PERMISSIONS.CAMERA
  );

  return result === PermissionsAndroid.RESULTS.GRANTED;
}
```

**Check permission:**

```tsx
async function checkCameraPermission() {
  const granted = await PermissionsAndroid.check(
    PermissionsAndroid.PERMISSIONS.CAMERA
  );

  return granted;
}
```

The Android manifest must also declare the relevant permission.

For broader cross-platform permission management, developers commonly use libraries such as `react-native-permissions` or Expo-specific modules.

# 🗁 Location Services

Location services provide information about the device's geographical position.

Common use cases:

* Maps.
* Navigation.
* Delivery tracking.
* Nearby services.
* Geofencing.
* Location-based recommendations.

React Native core does not provide a complete cross-platform geolocation implementation.

For Expo applications, Expo Location is a common solution.

Install:

```bash
npx expo install expo-location
```

**Request foreground permission:**

```tsx
import * as Location from 'expo-location';

async function requestLocationPermission() {
  const {
    status
  } = await Location.requestForegroundPermissionsAsync();

  return status === 'granted';
}
```

**Get current location:**

```tsx
async function getCurrentLocation() {
  const hasPermission = await requestLocationPermission();

  if (!hasPermission) {
    throw new Error('Location permission denied');
  }

  const location = await Location.getCurrentPositionAsync({});

  return {
    latitude: location.coords.latitude,
    longitude: location.coords.longitude
  };
}
```

**Example component:**

```tsx
import React, {
  useState
} from 'react';

import {
  View,
  Text,
  Button
} from 'react-native';

import * as Location from 'expo-location';

function LocationScreen() {
  const [coordinates, setCoordinates] = useState<string | null>(
    null
  );

  const loadLocation = async () => {
    const permission =
      await Location.requestForegroundPermissionsAsync();

    if (permission.status !== 'granted') {
      return;
    }

    const result = await Location.getCurrentPositionAsync({});

    setCoordinates(
      `${result.coords.latitude}, ${result.coords.longitude}`
    );
  };

  return (
    <View>
      <Button
        title="Get Location"
        onPress={loadLocation}
      />

      <Text>
        {coordinates ?? 'Location not loaded'}
      </Text>
    </View>
  );
}

export default LocationScreen;
```

# 🗁 Camera and Media Access

Camera and media access allow users to capture or select images and videos.

Common use cases:

* Profile pictures.
* Document scanning.
* Product photography.
* QR code scanning.
* Video recording.
* Image uploads.

For Expo applications, common modules include:

* `expo-camera`
* `expo-image-picker`

**Install Image Picker:**

```bash
npx expo install expo-image-picker
```

**Request media library access and select an image:**

```tsx
import * as ImagePicker from 'expo-image-picker';

async function selectImage() {
  const permission =
    await ImagePicker.requestMediaLibraryPermissionsAsync();

  if (!permission.granted) {
    throw new Error('Media permission denied');
  }

  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ['images'],
    allowsEditing: true,
    quality: 0.8
  });

  if (!result.canceled) {
    return result.assets[0].uri;
  }

  return null;
}
```

**Display selected image:**

```tsx
import React, {
  useState
} from 'react';

import {
  View,
  Image,
  Button
} from 'react-native';

import * as ImagePicker from 'expo-image-picker';

function ImagePickerExample() {
  const [imageUri, setImageUri] = useState<string | null>(null);

  const chooseImage = async () => {
    const permission =
      await ImagePicker.requestMediaLibraryPermissionsAsync();

    if (!permission.granted) {
      return;
    }

    const result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ['images'],
      quality: 0.8
    });

    if (!result.canceled) {
      setImageUri(result.assets[0].uri);
    }
  };

  return (
    <View>
      <Button
        title="Choose Image"
        onPress={chooseImage}
      />

      {imageUri && (
        <Image
          source={{ uri: imageUri }}
          style={{
            width: 200,
            height: 200
          }}
        />
      )}
    </View>
  );
}

export default ImagePickerExample;
```

For direct camera capture, use `expo-camera` and follow its camera permission and configuration requirements.

# 🗁 Network Connectivity

Network connectivity information helps applications understand whether a network connection is available.

React Native core does not include a complete network connectivity monitoring API.

A commonly used library is NetInfo.

Install:

```bash
npm install @react-native-community/netinfo
```

**Check network state:**

```tsx
import NetInfo from '@react-native-community/netinfo';

async function checkNetwork() {
  const state = await NetInfo.fetch();

  console.log('Connected:', state.isConnected);

  console.log('Internet reachable:', state.isInternetReachable);

  console.log('Connection type:', state.type);
}
```

**Listen for network changes:**

```tsx
import React, {
  useEffect,
  useState
} from 'react';

import {
  Text
} from 'react-native';

import NetInfo from '@react-native-community/netinfo';

function NetworkStatus() {
  const [connected, setConnected] = useState<boolean | null>(null);

  useEffect(() => {
    const unsubscribe = NetInfo.addEventListener(state => {
      setConnected(state.isConnected);
    });

    return unsubscribe;
  }, []);

  return (
    <Text>
      {connected === null
        ? 'Checking connection...'
        : connected
          ? 'Connected'
          : 'Disconnected'}
    </Text>
  );
}

export default NetworkStatus;
```

A connected network interface does not necessarily mean the internet is reachable. Applications should handle request failures independently.

# 🗁 Device Orientation

Device orientation determines whether an application is displayed in portrait or landscape mode.

Orientation can affect:

* Layout dimensions.
* Navigation behavior.
* Media playback.
* Camera interfaces.
* Games.
* Tablet interfaces.

For Expo applications, Expo Screen Orientation provides orientation management.

Install:

```bash
npx expo install expo-screen-orientation
```

**Read orientation:**

```tsx
import * as ScreenOrientation from 'expo-screen-orientation';

async function getOrientation() {
  const orientation =
    await ScreenOrientation.getOrientationAsync();

  console.log(orientation);
}
```

**Lock portrait orientation:**

```tsx
await ScreenOrientation.lockAsync(
  ScreenOrientation.OrientationLock.PORTRAIT
);
```

**Allow all supported orientations:**

```tsx
await ScreenOrientation.unlockAsync();
```

Orientation behavior may also be controlled through native application configuration.

# 🗁 Notifications

Notifications allow applications to communicate with users through system notification interfaces.

There are two major categories:

**Local notifications**

Generated by the application on the device.

Examples:

* Reminders.
* Scheduled alerts.
* Task notifications.
* Calendar events.

**Push notifications**

Delivered through a remote notification service.

Examples:

* New messages.
* Order updates.
* Security alerts.
* Promotional notifications.

For Expo applications, Expo Notifications provides notification functionality.

Install:

```bash
npx expo install expo-notifications
```

Notification configuration and permissions depend on the operating system and application environment.

**Request notification permissions:**

```tsx
import * as Notifications from 'expo-notifications';

async function requestNotificationPermission() {
  const permission =
    await Notifications.requestPermissionsAsync();

  return permission.granted;
}
```

**Schedule a local notification:**

```tsx
async function scheduleNotification() {
  await Notifications.scheduleNotificationAsync({
    content: {
      title: 'Reminder',
      body: 'Complete your daily task.'
    },

    trigger: {
      type: Notifications.SchedulableTriggerInputTypes.TIME_INTERVAL,
      seconds: 10
    }
  });
}
```

Push notifications require additional configuration, credentials, and integration with the relevant notification delivery service.

# 🗁 File System Access

Applications often need to read, write, and manage local files.

Common use cases:

* Downloaded documents.
* Exported reports.
* Image processing.
* Offline content.
* Temporary files.
* Application-generated files.

React Native core does not provide a complete cross-platform file system API.

For Expo applications, Expo FileSystem provides file management capabilities.

Install:

```bash
npx expo install expo-file-system
```

**Using the modern FileSystem API:**

```tsx
import {
  File,
  Paths
} from 'expo-file-system';

const file = new File(
  Paths.document,
  'notes.txt'
);

file.create({
  intermediates: true,
  overwrite: true
});

file.write('React Native File System');

const content = file.textSync();

console.log(content);
```

File system APIs and synchronous or asynchronous operations vary by API version. Use the current Expo FileSystem documentation when implementing production file workflows.

# 🗁 Local Database Access

Applications sometimes need structured local storage rather than simple key-value persistence.

Common use cases:

* Offline-first applications.
* Product catalogs.
* Transaction records.
* Cached documents.
* Local search.
* Structured application data.

Popular options include:

* Expo SQLite.
* WatermelonDB.
* Realm.
* Other SQLite-based solutions.

**Expo SQLite**

Install:

```bash
npx expo install expo-sqlite
```

**Open a database:**

```tsx
import * as SQLite from 'expo-sqlite';

const db = await SQLite.openDatabaseAsync('app.db');
```

**Create a table:**

```tsx
await db.execAsync(`
  CREATE TABLE IF NOT EXISTS tasks (
    id INTEGER PRIMARY KEY NOT NULL,
    title TEXT NOT NULL,
    completed INTEGER NOT NULL DEFAULT 0
  );
`);
```

**Insert a record:**

```tsx
await db.runAsync(
  'INSERT INTO tasks (title, completed) VALUES (?, ?)',
  'Learn React Native',
  0
);
```

**Read records:**

```tsx
const tasks = await db.getAllAsync(
  'SELECT * FROM tasks'
);

console.log(tasks);
```

Use parameterized queries rather than concatenating untrusted values into SQL statements.

# 🗁 Safe Area Handling

Safe areas prevent application content from overlapping system interface elements.

Examples include:

* Status bar.
* Notch.
* Dynamic Island.
* Rounded screen corners.
* Home indicator.

A common solution is `react-native-safe-area-context`.

Install:

```bash
npm install react-native-safe-area-context
```

**Configure the provider:**

```tsx
import React from 'react';

import {
  SafeAreaProvider
} from 'react-native-safe-area-context';

import AppNavigator from './AppNavigator';

function App() {
  return (
    <SafeAreaProvider>
      <AppNavigator />
    </SafeAreaProvider>
  );
}

export default App;
```

**Use safe area insets:**

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

import {
  useSafeAreaInsets
} from 'react-native-safe-area-context';

function Screen() {
  const insets = useSafeAreaInsets();

  return (
    <View
      style={{
        flex: 1,
        paddingTop: insets.top,
        paddingBottom: insets.bottom
      }}
    >
      <Text>
        Safe Area Content
      </Text>
    </View>
  );
}

export default Screen;
```

Safe area handling should be coordinated with navigation headers and screen layouts to avoid applying the same inset twice.

# 🗁 System UI Integration

Mobile applications interact with system-level interface elements.

Examples:

* Status bar.
* Navigation bar.
* Keyboard.
* Notification shade.
* System dialogs.
* Permission prompts.
* Share sheets.

Some functionality is available through React Native core, while other functionality requires native modules or platform-specific configuration.

When implementing system UI integration, consider:

* Operating system differences.
* Screen insets.
* Theme compatibility.
* Accessibility.
* Permission requirements.
* Platform version support.

# 🗁 Native Module Dependencies

Many advanced device capabilities are provided by third-party native modules.

Examples:

| Capability | Common Library |
|---|---|
| Device information | `expo-device`, `react-native-device-info` |
| Camera | `expo-camera` |
| Image selection | `expo-image-picker` |
| Location | `expo-location` |
| Notifications | `expo-notifications` |
| File system | `expo-file-system` |
| SQLite database | `expo-sqlite` |
| Clipboard | `@react-native-clipboard/clipboard` |
| Network status | `@react-native-community/netinfo` |
| Haptics | `expo-haptics` |
| Screen orientation | `expo-screen-orientation` |
| Secure storage | `expo-secure-store` |
| Permissions | `react-native-permissions` |

Before installing a native dependency, verify:

* React Native compatibility.
* Expo compatibility, if applicable.
* Android support.
* iOS support.
* Required native configuration.
* Minimum operating system versions.
* Maintenance status.
* New Architecture compatibility.

# 🗁 Handling Platform Differences

Android and iOS may behave differently even when the same React Native API is used.

Common differences include:

| Area | Android | iOS |
|---|---|---|
| Permissions | Android runtime permission model | iOS authorization model |
| Status bar | Supports background color configuration | Uses different appearance controls |
| Back navigation | System back behavior is common | Navigation gestures are common |
| Clipboard | Platform-specific access behavior | Platform-specific privacy restrictions |
| Background execution | Android service and scheduling models | iOS background execution policies |
| Notifications | Android notification channels | iOS notification authorization |
| File access | Android storage model | iOS sandbox model |
| Location | Android location permissions | iOS location authorization levels |

Applications should provide consistent functionality while respecting platform conventions.

# 🗁 Error Handling

Platform APIs can fail for several reasons:

* Permission denied.
* Hardware unavailable.
* Unsupported platform.
* Network failure.
* Operating system restrictions.
* Invalid configuration.
* Application lifecycle changes.

Use `try...catch` around asynchronous operations.

**Example:**

```tsx
async function loadDeviceLocation() {
  try {
    const location = await getCurrentLocation();

    console.log(location);
  } catch (error) {
    console.error(
      'Unable to load location:',
      error
    );
  }
}
```

A production application should distinguish between expected failures, permission denial, unsupported features, and unexpected errors.

# 🗁 Platform API Best Practices

* Use built-in React Native APIs when they satisfy the requirement.
* Prefer maintained libraries for capabilities not available in core.
* Use platform-specific implementations when necessary.
* Request permissions only when a feature needs them.
* Explain why sensitive permissions are needed.
* Handle denied and restricted permission states.
* Test native behavior on physical devices.
* Avoid assuming Android and iOS behave identically.
* Use `Platform.select()` for small platform-specific differences.
* Use platform-specific files for substantially different implementations.
* Handle unavailable hardware and unsupported APIs.
* Clean up event subscriptions.
* Avoid unnecessary device information collection.
* Use secure storage for sensitive credentials.
* Keep native dependency versions compatible with the project.
* Test application lifecycle transitions.
* Provide accessible feedback for native interactions.

# 🗁 Common Platform API Mistakes

**Assuming every API exists in React Native core**

Many capabilities require separate packages or native modules.

**Ignoring platform differences**

An implementation that works on Android may behave differently on iOS.

**Requesting permissions too early**

Permissions should be requested in the context of a feature that needs them.

**Ignoring denied permissions**

Applications should provide a usable experience when users decline optional permissions.

**Not cleaning up event listeners**

Unremoved subscriptions can cause memory leaks or duplicate event handling.

**Using sensitive data in ordinary storage**

Use appropriate secure storage mechanisms for sensitive credentials.

**Testing only on simulators**

Some hardware capabilities require physical devices.

**Ignoring application lifecycle**

Backgrounding and resuming an application can affect ongoing operations.

# 🗁 Practical Exercises

**Exercise 1: Platform Detection**

Requirements:

* Detect Android and iOS.
* Display the current platform.
* Display the operating system version.
* Use `Platform.select()` to change interface colors.

**Exercise 2: Device Information Screen**

Requirements:

* Display device manufacturer.
* Display model name.
* Display operating system.
* Display whether the application runs on a physical device.

**Exercise 3: External Linking**

Requirements:

* Open a website.
* Open an email application.
* Open the phone dialer.
* Check URL support before opening.

**Exercise 4: Clipboard Application**

Requirements:

* Enter text.
* Copy the text.
* Read clipboard content.
* Display the copied value.

**Exercise 5: Share Application**

Requirements:

* Create a share button.
* Share text and a website URL.
* Display the sharing result where supported.

**Exercise 6: Location Application**

Requirements:

* Request foreground location permission.
* Read the current coordinates.
* Display latitude and longitude.
* Handle denied permission.
* Add a location refresh button.

**Exercise 7: Image Picker**

Requirements:

* Request media library permission.
* Select an image.
* Display the selected image.
* Allow the user to select another image.

**Exercise 8: Network Monitoring**

Requirements:

* Monitor network connectivity.
* Display online or offline status.
* Detect connectivity changes.
* Handle API failures independently.

**Exercise 9: Theme Detection**

Requirements:

* Read the system color scheme.
* Support light and dark interfaces.
* Respond to system appearance changes.
* Add a manual theme preference.

**Exercise 10: Integrated Device Utility Application**

Build an application containing:

* Device information.
* Network status.
* Location.
* Clipboard.
* Share functionality.
* Haptic feedback.
* Theme detection.
* External linking.

# 🗁 Official Documentation and Resources

* [React Native Platform](https://reactnative.dev/docs/platform)
* [React Native Linking](https://reactnative.dev/docs/linking)
* [React Native AppState](https://reactnative.dev/docs/appstate)
* [React Native Dimensions](https://reactnative.dev/docs/dimensions)
* [React Native useWindowDimensions](https://reactnative.dev/docs/usewindowdimensions)
* [React Native Share](https://reactnative.dev/docs/share)
* [React Native Vibration](https://reactnative.dev/docs/vibration)
* [React Native StatusBar](https://reactnative.dev/docs/statusbar)
* [React Native Keyboard](https://reactnative.dev/docs/keyboard)
* [React Native KeyboardAvoidingView](https://reactnative.dev/docs/keyboardavoidingview)
* [React Native Accessibility](https://reactnative.dev/docs/accessibility)
* [React Native Appearance](https://reactnative.dev/docs/appearance)
* [React Native PermissionsAndroid](https://reactnative.dev/docs/permissionsandroid)
* [Expo Device](https://docs.expo.dev/versions/latest/sdk/device/)
* [Expo Location](https://docs.expo.dev/versions/latest/sdk/location/)
* [Expo Camera](https://docs.expo.dev/versions/latest/sdk/camera/)
* [Expo Image Picker](https://docs.expo.dev/versions/latest/sdk/imagepicker/)
* [Expo Notifications](https://docs.expo.dev/versions/latest/sdk/notifications/)
* [Expo Haptics](https://docs.expo.dev/versions/latest/sdk/haptics/)
* [Expo FileSystem](https://docs.expo.dev/versions/latest/sdk/filesystem/)
* [Expo SQLite](https://docs.expo.dev/versions/latest/sdk/sqlite/)
* [Expo SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)
* [NetInfo](https://github.com/react-native-netinfo/react-native-netinfo)
* [React Native Safe Area Context](https://github.com/AppAndFlow/react-native-safe-area-context)

# 🗁 Key Takeaways

* Platform APIs connect React Native applications with native device functionality.
* `Platform` identifies the operating system and supports platform-specific behavior.
* Platform-specific files provide separate implementations for Android and iOS.
* `Dimensions` and `useWindowDimensions()` provide layout dimensions.
* `Linking` opens external URLs and supports incoming links.
* Clipboard and Share APIs support content exchange.
* Vibration and haptics provide tactile feedback.
* `StatusBar` controls status bar appearance.
* Keyboard APIs manage software keyboard interactions.
* Accessibility properties improve usability with assistive technologies.
* `AppState` tracks application foreground and background states.
* `Appearance` provides system theme information.
* Device permissions control access to protected capabilities.
* Location, camera, media, notifications, and file access commonly require additional packages.
* NetInfo monitors network connectivity.
* Expo SQLite supports structured local database operations.
* Safe area handling protects content from overlapping system interface elements.
* Native dependencies must be compatible with the project's platform and React Native version.
* Production applications should handle platform differences, permissions, lifecycle events, and API failures.
