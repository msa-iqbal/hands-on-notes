# React Native Navigation

Navigation is the mechanism that allows users to move between screens and sections of a mobile application.

A typical mobile application contains multiple screens, such as:

* Home screen.
* Login and registration screens.
* User profile.
* Product details.
* Settings.
* Notifications.
* Shopping cart.
* Order history.

React Native does not include a complete built-in navigation solution. Developers commonly use navigation libraries such as React Navigation or Expo Router to manage screen transitions, navigation history, parameters, and nested navigation structures.

Understanding navigation is essential for building scalable applications with predictable navigation behavior.

# 🗁 Understanding Mobile Navigation

Navigation controls how users move through an application's screen hierarchy.

A navigation system typically manages:

* Screen registration.
* Navigation history.
* Screen transitions and animations.
* Navigation parameters.
* Back navigation.
* Nested navigators.
* Deep linking.
* Authentication-based navigation.
* Navigation state persistence.

**Basic navigation flow:**

```mermaid
flowchart TD
    A["Application"] --> B["Home Screen"]
    B --> C["Product List"]
    C --> D["Product Details"]
    D --> E["Shopping Cart"]
    B --> F["Profile"]
    F --> G["Settings"]
```

# 🗁 Navigation Types

Mobile applications commonly use several navigation patterns.

**Stack navigation**

Stack navigation manages screens using a last-in, first-out structure.

When a user opens another screen, it is pushed onto the navigation stack. Going back removes the current screen and reveals the previous one.

Example:

```mermaid
flowchart TD
    A["Home Screen"] --> B["Product List"]
    B --> C["Product Details"]
    C --> D["Checkout"]
    D --> E["Order Confirmation"]
    E --> F["Back Navigation"]
    F --> D
```

Typical use cases:

* Login and registration flows.
* Product details.
* Checkout processes.
* Settings subpages.
* Multi-step forms.

**Tab navigation**

Tab navigation provides access to the main sections of an application through a tab bar.

Example:

```mermaid
flowchart TD
    A["Application"] --> B["Home Tab"]
    A --> C["Search Tab"]
    A --> D["Notifications Tab"]
    A --> E["Profile Tab"]
```

Typical use cases:

* Social applications.
* Shopping applications.
* Banking applications.
* Productivity applications.

**Drawer navigation**

Drawer navigation provides a menu that slides from the side of the screen.

Typical use cases:

* Applications with many sections.
* Administrative dashboards.
* Business applications.
* Applications with secondary navigation options.

**Nested navigation**

Nested navigation combines multiple navigation patterns.

For example, an application may use bottom tabs, with each tab containing its own stack navigator.

```mermaid
flowchart TD
    A["Application"] --> B["Tab Navigator"]
    B --> C["Home Stack"]
    B --> D["Search Stack"]
    B --> E["Profile Stack"]
    C --> F["Home"]
    C --> G["Product Details"]
    D --> H["Search Results"]
    D --> I["Search Details"]
    E --> J["Profile"]
    E --> K["Settings"]
```

# 🗁 React Navigation

React Navigation is a widely used navigation library for React Native applications.

It provides navigators and APIs for managing screen transitions and navigation state.

Common features include:

* Stack navigation.
* Bottom tab navigation.
* Drawer navigation.
* Nested navigators.
* Navigation parameters.
* Deep linking.
* Navigation state management.
* Custom navigation options.
* Screen transition configuration.

Official documentation:

<https://reactnavigation.org/>

# 🗁 Installing React Navigation

The installation process depends on whether the project uses Expo or React Native Community CLI.

**Expo installation**

Install the core package:

```bash
npm install @react-navigation/native
```

Install the required Expo-compatible dependencies:

```bash
npx expo install react-native-screens react-native-safe-area-context
```

Install the stack navigator:

```bash
npm install @react-navigation/native-stack
```

**React Native Community CLI installation**

Install the core package:

```bash
npm install @react-navigation/native
```

Install native dependencies:

```bash
npm install react-native-screens react-native-safe-area-context
```

Install the stack navigator:

```bash
npm install @react-navigation/native-stack
```

For iOS projects using CocoaPods:

```bash
npx pod-install ios
```

Some native dependencies require additional platform configuration. Follow the installation instructions for the specific React Native version and navigation packages in use.

# 🗁 Navigation Project Structure

A maintainable application should separate screens, navigators, and reusable navigation configuration.

Example:

```text
src/
├── navigation/
│   ├── RootNavigator.tsx
│   ├── AuthNavigator.tsx
│   ├── MainNavigator.tsx
│   ├── TabNavigator.tsx
│   └── types.ts
│
├── screens/
│   ├── HomeScreen.tsx
│   ├── LoginScreen.tsx
│   ├── RegisterScreen.tsx
│   ├── ProfileScreen.tsx
│   ├── SettingsScreen.tsx
│   └── ProductDetailsScreen.tsx
│
├── components/
│   └── NavigationButton.tsx
│
└── App.tsx
```

Responsibilities:

| Directory or File | Responsibility |
|---|---|
| `navigation/` | Navigation configuration |
| `RootNavigator.tsx` | Main application navigator |
| `AuthNavigator.tsx` | Authentication flow |
| `MainNavigator.tsx` | Authenticated application flow |
| `TabNavigator.tsx` | Bottom tab navigation |
| `screens/` | Application screens |
| `components/` | Reusable interface components |
| `types.ts` | Navigation parameter types |

# 🗁 NavigationContainer

`NavigationContainer` is the root component that manages navigation state and connects navigation infrastructure to the application.

A typical application has one root `NavigationContainer`.

**Example:**

```tsx
import React from 'react';

import {
  NavigationContainer
} from '@react-navigation/native';

import {
  createNativeStackNavigator
} from '@react-navigation/native-stack';

import HomeScreen from './screens/HomeScreen';
import ProfileScreen from './screens/ProfileScreen';

const Stack = createNativeStackNavigator();

function RootNavigator() {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen
          name="Home"
          component={HomeScreen}
        />

        <Stack.Screen
          name="Profile"
          component={ProfileScreen}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
}

export default RootNavigator;
```

The `NavigationContainer` manages the navigation tree and navigation state.

# 🗁 Creating a Stack Navigator

A stack navigator manages screens in a navigation stack.

The `createNativeStackNavigator()` function creates a native stack navigator.

**Step 1: Create a Home Screen**

```tsx
import React from 'react';

import {
  View,
  Text,
  Pressable,
  StyleSheet
} from 'react-native';

function HomeScreen({ navigation }: any) {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>
        Home Screen
      </Text>

      <Pressable
        style={styles.button}
        onPress={() => navigation.navigate('Profile')}
      >
        <Text style={styles.buttonText}>
          Open Profile
        </Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center'
  },

  title: {
    fontSize: 24,
    marginBottom: 20
  },

  button: {
    padding: 14,
    backgroundColor: '#2563eb',
    borderRadius: 8
  },

  buttonText: {
    color: '#ffffff',
    fontWeight: 'bold'
  }
});

export default HomeScreen;
```

**Step 2: Create a Profile Screen**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

function ProfileScreen() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>
        Profile Screen
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center'
  },

  title: {
    fontSize: 24
  }
});

export default ProfileScreen;
```

**Step 3: Configure the Stack Navigator**

```tsx
import React from 'react';

import {
  NavigationContainer
} from '@react-navigation/native';

import {
  createNativeStackNavigator
} from '@react-navigation/native-stack';

import HomeScreen from './screens/HomeScreen';
import ProfileScreen from './screens/ProfileScreen';

const Stack = createNativeStackNavigator();

function AppNavigator() {
  return (
    <NavigationContainer>
      <Stack.Navigator
        initialRouteName="Home"
      >
        <Stack.Screen
          name="Home"
          component={HomeScreen}
          options={{
            title: 'Home'
          }}
        />

        <Stack.Screen
          name="Profile"
          component={ProfileScreen}
          options={{
            title: 'My Profile'
          }}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
}

export default AppNavigator;
```

**Step 4: Register the navigator in App.tsx**

```tsx
import React from 'react';

import AppNavigator from './navigation/AppNavigator';

function App() {
  return <AppNavigator />;
}

export default App;
```

# 🗁 Navigation Methods

React Navigation provides several methods for moving between screens.

**navigate()**

Navigates to a named screen.

```tsx
navigation.navigate('Profile');
```

If the target screen is already available in the relevant navigation state, `navigate()` can reuse it according to the navigator's behavior.

**push()**

Adds a new instance of a screen to the stack.

```tsx
navigation.push('ProductDetails');
```

This is useful when users need to open multiple instances of the same screen.

**replace()**

Replaces the current screen with another screen.

```tsx
navigation.replace('Dashboard');
```

This is useful for transitions where returning to the previous screen should not be part of the expected flow.

**goBack()**

Returns to the previous screen when possible.

```tsx
navigation.goBack();
```

**pop()**

Removes screens from the stack.

```tsx
navigation.pop();
```

**popToTop()**

Returns to the first screen in the current stack.

```tsx
navigation.popToTop();
```

**reset()**

Replaces the navigation state with a new state.

```tsx
import {
  CommonActions
} from '@react-navigation/native';

navigation.dispatch(
  CommonActions.reset({
    index: 0,
    routes: [
      {
        name: 'Home'
      }
    ]
  })
);
```

This is useful when an application needs to establish a new navigation history, such as after completing an authentication flow.

# 🗁 Navigation Parameters

Navigation parameters allow data to be passed from one screen to another.

For example, a product list can pass a product identifier to a product details screen.

**Sending parameters:**

```tsx
navigation.navigate('ProductDetails', {
  productId: 101,
  productName: 'Laptop'
});
```

**Receiving parameters:**

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

function ProductDetailsScreen({ route }: any) {
  const {
    productId,
    productName
  } = route.params;

  return (
    <View>
      <Text>
        Product ID: {productId}
      </Text>

      <Text>
        Product Name: {productName}
      </Text>
    </View>
  );
}

export default ProductDetailsScreen;
```

**Parameter flow:**

```mermaid
sequenceDiagram
    participant A as Product List
    participant N as Navigator
    participant B as Product Details

    A->>N: navigate("ProductDetails", params)
    N->>B: Open screen with parameters
    B->>B: Read route.params
    B-->>A: User navigates back
```

Use navigation parameters primarily for serializable screen state, such as identifiers, filters, and selected options.

Avoid passing large objects, sensitive information, or complex application state through navigation parameters when a shared data layer is more appropriate.

# 🗁 Type-Safe Navigation with TypeScript

TypeScript provides type safety for screen names and navigation parameters.

Define a parameter list for the application.

**Navigation types:**

```tsx
export type RootStackParamList = {
  Home: undefined;

  Profile: {
    userId: string;
  };

  ProductDetails: {
    productId: number;
    productName: string;
  };

  Settings: undefined;
};
```

**Create a typed navigator:**

```tsx
import {
  createNativeStackNavigator
} from '@react-navigation/native-stack';

import {
  RootStackParamList
} from './types';

const Stack = createNativeStackNavigator<RootStackParamList>();
```

**Type a screen component:**

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

import type {
  NativeStackScreenProps
} from '@react-navigation/native-stack';

import type {
  RootStackParamList
} from '../navigation/types';

type Props = NativeStackScreenProps<
  RootStackParamList,
  'ProductDetails'
>;

function ProductDetailsScreen({ route, navigation }: Props) {
  const {
    productId,
    productName
  } = route.params;

  return (
    <View>
      <Text>
        {productName}
      </Text>

      <Text>
        Product ID: {productId}
      </Text>
    </View>
  );
}

export default ProductDetailsScreen;
```

**Navigate with type checking:**

```tsx
navigation.navigate('ProductDetails', {
  productId: 101,
  productName: 'Laptop'
});
```

TypeScript helps prevent:

* Invalid screen names.
* Missing required parameters.
* Incorrect parameter types.
* Unexpected navigation arguments.

# 🗁 Navigation Options

Screen options control the appearance and behavior of navigator screens.

Options can be configured at the navigator level or individually for each screen.

**Example:**

```tsx
<Stack.Navigator
  screenOptions={{
    headerStyle: {
      backgroundColor: '#2563eb'
    },

    headerTintColor: '#ffffff',

    headerTitleStyle: {
      fontWeight: 'bold'
    },

    animation: 'slide_from_right'
  }}
>
  <Stack.Screen
    name="Home"
    component={HomeScreen}
    options={{
      title: 'Dashboard'
    }}
  />
</Stack.Navigator>
```

Common native stack options include:

| Option | Purpose |
|---|---|
| `title` | Sets the screen title |
| `headerShown` | Shows or hides the header |
| `headerStyle` | Configures header appearance |
| `headerTintColor` | Sets header text and control color |
| `headerTitleStyle` | Styles the header title |
| `headerBackTitle` | Configures the back title where supported |
| `presentation` | Controls screen presentation style |
| `animation` | Controls transition animation |
| `gestureEnabled` | Enables or disables supported navigation gestures |
| `statusBarStyle` | Configures status bar appearance where supported |

# 🗁 Header Configuration

The header is the navigation bar displayed at the top of a screen.

It can contain:

* Screen title.
* Back button.
* Header left action.
* Header right action.
* Custom title component.

**Example:**

```tsx
<Stack.Screen
  name="Profile"
  component={ProfileScreen}
  options={{
    title: 'My Profile',

    headerShown: true,

    headerStyle: {
      backgroundColor: '#111827'
    },

    headerTintColor: '#ffffff',

    headerTitleAlign: 'center'
  }}
/>
```

**Custom header title:**

```tsx
<Stack.Screen
  name="Home"
  component={HomeScreen}
  options={{
    headerTitle: () => (
      <Text style={{ fontWeight: 'bold' }}>
        My Application
      </Text>
    )
  }}
/>
```

# 🗁 Dynamic Navigation Options

Navigation options can be updated dynamically using `navigation.setOptions()`.

**Example:**

```tsx
import React, {
  useLayoutEffect
} from 'react';

import {
  View,
  Text,
  Pressable
} from 'react-native';

function ProfileScreen({ navigation }: any) {
  useLayoutEffect(() => {
    navigation.setOptions({
      title: 'User Profile',

      headerRight: () => (
        <Pressable
          onPress={() => console.log('Edit profile')}
        >
          <Text>
            Edit
          </Text>
        </Pressable>
      )
    });
  }, [navigation]);

  return (
    <View>
      <Text>
        Profile Information
      </Text>
    </View>
  );
}

export default ProfileScreen;
```

`useLayoutEffect()` is useful when navigation options should be configured before the screen is visually presented.

# 🗁 Bottom Tab Navigation

Bottom tab navigation allows users to switch between the main sections of an application.

Install the bottom tab package:

```bash
npm install @react-navigation/bottom-tabs
```

**Example:**

```tsx
import React from 'react';

import {
  NavigationContainer
} from '@react-navigation/native';

import {
  createBottomTabNavigator
} from '@react-navigation/bottom-tabs';

import HomeScreen from './screens/HomeScreen';
import ProfileScreen from './screens/ProfileScreen';
import SettingsScreen from './screens/SettingsScreen';

const Tab = createBottomTabNavigator();

function TabNavigator() {
  return (
    <Tab.Navigator
      screenOptions={{
        headerShown: true,

        tabBarActiveTintColor: '#2563eb',

        tabBarInactiveTintColor: '#6b7280'
      }}
    >
      <Tab.Screen
        name="Home"
        component={HomeScreen}
      />

      <Tab.Screen
        name="Profile"
        component={ProfileScreen}
      />

      <Tab.Screen
        name="Settings"
        component={SettingsScreen}
      />
    </Tab.Navigator>
  );
}

function App() {
  return (
    <NavigationContainer>
      <TabNavigator />
    </NavigationContainer>
  );
}

export default App;
```

**Custom tab bar icons**

Icons can be integrated using an icon library.

For example, with Expo:

```bash
npx expo install @expo/vector-icons
```

Configure tab icons:

```tsx
import {
  Ionicons
} from '@expo/vector-icons';

<Tab.Screen
  name="Home"
  component={HomeScreen}
  options={{
    tabBarIcon: ({ color, size }) => (
      <Ionicons
        name="home-outline"
        color={color}
        size={size}
      />
    )
  }}
/>
```

# 🗁 Drawer Navigation

Drawer navigation provides a slide-out navigation menu.

Install the drawer package:

```bash
npm install @react-navigation/drawer
```

Install the required dependencies according to the React Navigation installation guide. Drawer navigation may also require gesture handler and Reanimated configuration.

**Example:**

```tsx
import React from 'react';

import {
  NavigationContainer
} from '@react-navigation/native';

import {
  createDrawerNavigator
} from '@react-navigation/drawer';

import HomeScreen from './screens/HomeScreen';
import ProfileScreen from './screens/ProfileScreen';
import SettingsScreen from './screens/SettingsScreen';

const Drawer = createDrawerNavigator();

function DrawerNavigator() {
  return (
    <NavigationContainer>
      <Drawer.Navigator>
        <Drawer.Screen
          name="Home"
          component={HomeScreen}
        />

        <Drawer.Screen
          name="Profile"
          component={ProfileScreen}
        />

        <Drawer.Screen
          name="Settings"
          component={SettingsScreen}
        />
      </Drawer.Navigator>
    </NavigationContainer>
  );
}

export default DrawerNavigator;
```

# 🗁 Nested Navigators

Nested navigators allow multiple navigation systems to work together.

For example:

* Root stack navigator manages authentication and application access.
* Bottom tab navigator manages primary application sections.
* Individual tabs contain their own stack navigators.

**Architecture:**

```mermaid
flowchart TD
    A["Root Stack Navigator"] --> B["Authentication Stack"]
    A --> C["Main Tab Navigator"]
    C --> D["Home Stack"]
    C --> E["Search Stack"]
    C --> F["Profile Stack"]
    D --> G["Home Screen"]
    D --> H["Product Details"]
    E --> I["Search Screen"]
    E --> J["Search Results"]
    F --> K["Profile Screen"]
    F --> L["Settings Screen"]
```

**Example:**

```tsx
import React from 'react';

import {
  NavigationContainer
} from '@react-navigation/native';

import {
  createNativeStackNavigator
} from '@react-navigation/native-stack';

import {
  createBottomTabNavigator
} from '@react-navigation/bottom-tabs';

import HomeScreen from './screens/HomeScreen';
import ProductDetailsScreen from './screens/ProductDetailsScreen';
import SearchScreen from './screens/SearchScreen';
import ProfileScreen from './screens/ProfileScreen';

const RootStack = createNativeStackNavigator();
const HomeStack = createNativeStackNavigator();
const Tab = createBottomTabNavigator();

function HomeStackNavigator() {
  return (
    <HomeStack.Navigator>
      <HomeStack.Screen
        name="Home"
        component={HomeScreen}
      />

      <HomeStack.Screen
        name="ProductDetails"
        component={ProductDetailsScreen}
      />
    </HomeStack.Navigator>
  );
}

function MainTabNavigator() {
  return (
    <Tab.Navigator>
      <Tab.Screen
        name="HomeTab"
        component={HomeStackNavigator}
        options={{
          title: 'Home'
        }}
      />

      <Tab.Screen
        name="Search"
        component={SearchScreen}
      />

      <Tab.Screen
        name="Profile"
        component={ProfileScreen}
      />
    </Tab.Navigator>
  );
}

function RootNavigator() {
  return (
    <NavigationContainer>
      <RootStack.Navigator
        screenOptions={{
          headerShown: false
        }}
      >
        <RootStack.Screen
          name="Main"
          component={MainTabNavigator}
        />
      </RootStack.Navigator>
    </NavigationContainer>
  );
}

export default RootNavigator;
```

When navigators are nested, navigation actions can be handled by the current navigator or passed to parent navigators when appropriate.

Use clear screen and route names to avoid confusion between nested navigation levels.

# 🗁 Authentication-Based Navigation

Most applications have separate navigation flows for authenticated and unauthenticated users.

Typical authentication states include:

* Loading authentication state.
* User not authenticated.
* User authenticated.

A common architecture:

```mermaid
flowchart TD
    A["Application Starts"] --> B["Check Authentication"]
    B --> C{"Authenticated?"}
    C -->|No| D["Authentication Navigator"]
    C -->|Yes| E["Main Application Navigator"]
    D --> F["Login Screen"]
    D --> G["Register Screen"]
    E --> H["Dashboard"]
    E --> I["Profile"]
    E --> J["Settings"]
```

**Example:**

```tsx
import React, {
  useState,
  useEffect
} from 'react';

import {
  NavigationContainer
} from '@react-navigation/native';

import {
  createNativeStackNavigator
} from '@react-navigation/native-stack';

import LoginScreen from './screens/LoginScreen';
import HomeScreen from './screens/HomeScreen';

const Stack = createNativeStackNavigator();

function AppNavigator() {
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    async function checkAuthentication() {
      // Replace with the application's actual session check.
      setIsAuthenticated(false);
      setIsLoading(false);
    }

    checkAuthentication();
  }, []);

  if (isLoading) {
    return null;
  }

  return (
    <NavigationContainer>
      <Stack.Navigator
        screenOptions={{
          headerShown: false
        }}
      >
        {isAuthenticated ? (
          <Stack.Screen
            name="Home"
            component={HomeScreen}
          />
        ) : (
          <Stack.Screen
            name="Login"
            component={LoginScreen}
          />
        )}
      </Stack.Navigator>
    </NavigationContainer>
  );
}

export default AppNavigator;
```

This example demonstrates conditional navigation structure. A production application should connect authentication state to a proper session-management system and provide loading and error interfaces.

When the authentication state changes, React Navigation can automatically update the available screens. Avoid manually navigating to a screen that is not part of the active navigation tree.

# 🗁 Authentication and Logout Flow

After a successful login, the application should display authenticated screens.

After logout, the authenticated navigation flow should no longer be accessible.

**Example authentication state:**

```tsx
import React, {
  createContext,
  useContext,
  useState,
  ReactNode
} from 'react';

type AuthContextType = {
  isAuthenticated: boolean;
  login: () => void;
  logout: () => void;
};

const AuthContext = createContext<AuthContextType | undefined>(
  undefined
);

export function AuthProvider({
  children
}: {
  children: ReactNode;
}) {
  const [isAuthenticated, setIsAuthenticated] = useState(false);

  const login = () => {
    setIsAuthenticated(true);
  };

  const logout = () => {
    setIsAuthenticated(false);
  };

  return (
    <AuthContext.Provider
      value={{
        isAuthenticated,
        login,
        logout
      }}
    >
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);

  if (!context) {
    throw new Error(
      'useAuth must be used inside AuthProvider'
    );
  }

  return context;
}
```

The authentication provider can be placed above the root navigator.

The example manages only in-memory state. A production application must also handle secure session storage, token expiration, session restoration, and server-side authentication.

# 🗁 Screen Lifecycle and Navigation Events

Navigation screens have lifecycle events that help developers respond to screen transitions.

A screen may remain mounted when another screen becomes active.

This means a component's React mount lifecycle is not always the same as its navigation focus lifecycle.

React Navigation provides focus-related hooks.

**useFocusEffect**

`useFocusEffect()` runs an effect when a screen is focused and cleans it up when the screen loses focus or its dependencies change.

```tsx
import React, {
  useCallback
} from 'react';

import {
  View,
  Text
} from 'react-native';

import {
  useFocusEffect
} from '@react-navigation/native';

function HomeScreen() {
  useFocusEffect(
    useCallback(() => {
      console.log('Home screen focused');

      return () => {
        console.log('Home screen unfocused');
      };
    }, [])
  );

  return (
    <View>
      <Text>
        Home Screen
      </Text>
    </View>
  );
}

export default HomeScreen;
```

Use `useFocusEffect()` for tasks such as:

* Refreshing screen data.
* Subscribing to screen-specific events.
* Starting and stopping screen-specific resources.
* Updating information when a screen becomes active.

**useIsFocused**

`useIsFocused()` returns whether the current screen is focused.

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

import {
  useIsFocused
} from '@react-navigation/native';

function ProfileScreen() {
  const isFocused = useIsFocused();

  return (
    <View>
      <Text>
        {isFocused ? 'Screen Active' : 'Screen Inactive'}
      </Text>
    </View>
  );
}

export default ProfileScreen;
```

# 🗁 Deep Linking

Deep linking allows users to open a specific screen in an application through an external URL.

For example:

```text
myapp://products/101
```

A deep link can be opened from:

* A web page.
* An email.
* A notification.
* Another application.
* A QR code.
* A shared message.

**Deep linking flow:**

```mermaid
flowchart TD
    A["External URL"] --> B["Operating System"]
    B --> C["Open Mobile Application"]
    C --> D["Parse Deep Link"]
    D --> E["Resolve Navigation Route"]
    E --> F["Open Target Screen"]
```

**React Navigation linking configuration:**

```tsx
const linking = {
  prefixes: [
    'myapp://',
    'https://example.com'
  ],

  config: {
    screens: {
      Home: '',

      ProductDetails: 'products/:productId',

      Profile: 'profile'
    }
  }
};
```

**Apply linking configuration:**

```tsx
<NavigationContainer linking={linking}>
  <Stack.Navigator>
    <Stack.Screen
      name="Home"
      component={HomeScreen}
    />

    <Stack.Screen
      name="ProductDetails"
      component={ProductDetailsScreen}
    />

    <Stack.Screen
      name="Profile"
      component={ProfileScreen}
    />
  </Stack.Navigator>
</NavigationContainer>
```

The corresponding product details route can receive `productId` from the URL.

Native URL scheme configuration and universal link or Android App Link configuration must also be completed for production deep linking.

# 🗁 Navigation State

Navigation state represents the current navigation structure and active screen.

It generally includes:

* Active route index.
* Available routes.
* Route parameters.
* Nested navigation state.
* Navigation history information maintained by navigators.

**Example navigation state concept:**

```json
{
  "index": 1,
  "routes": [
    {
      "name": "Home"
    },
    {
      "name": "Profile"
    }
  ]
}
```

This is an illustrative representation of navigation state, not a complete serialized state for every navigator.

**Listening to navigation state changes:**

```tsx
<NavigationContainer
  onStateChange={state => {
    console.log('Navigation state changed:', state);
  }}
>
  <AppNavigator />
</NavigationContainer>
```

Navigation state can be used for:

* Analytics.
* Navigation debugging.
* State restoration.
* Tracking user journeys.

Avoid logging sensitive route parameters or private user information.

# 🗁 Persisting Navigation State

Some applications need to restore navigation state after being restarted.

React Navigation supports initial state and state change handling through `NavigationContainer`.

A simplified example:

```tsx
import React, {
  useEffect,
  useState
} from 'react';

import {
  NavigationContainer
} from '@react-navigation/native';

function App() {
  const [initialState, setInitialState] = useState<any>();
  const [isReady, setIsReady] = useState(false);

  useEffect(() => {
    async function restoreNavigationState() {
      try {
        // Load serialized state from application storage.
        const savedState = null;

        if (savedState) {
          setInitialState(JSON.parse(savedState));
        }
      } finally {
        setIsReady(true);
      }
    }

    restoreNavigationState();
  }, []);

  if (!isReady) {
    return null;
  }

  return (
    <NavigationContainer
      initialState={initialState}
      onStateChange={state => {
        // Persist the serialized navigation state.
      }}
    >
      <AppNavigator />
    </NavigationContainer>
  );
}

export default App;
```

For production use, choose an appropriate storage mechanism and handle invalid, outdated, or incompatible saved navigation state.

Navigation state persistence is not always necessary. It should be implemented according to the application's user experience requirements.

# 🗁 Expo Router

Expo Router is a file-based routing system for Expo applications.

Instead of manually registering every screen in a navigator, developers create files and directories that represent application routes.

Expo Router is built on top of React Navigation and provides conventions for layouts, nested routes, and navigation.

Official documentation:

<https://docs.expo.dev/router/introduction/>

**Install Expo Router**

For an existing Expo project, follow the current Expo Router installation guide. A typical installation uses:

```bash
npx expo install expo-router
```

The project also requires the appropriate entry point and configuration described in the documentation.

**File-based routing structure:**

```text
app/
├── _layout.tsx
├── index.tsx
├── login.tsx
├── profile.tsx
│
├── products/
│   ├── index.tsx
│   └── [id].tsx
│
└── settings/
    ├── _layout.tsx
    └── index.tsx
```

Routes:

| File | Route |
|---|---|
| `app/index.tsx` | `/` |
| `app/login.tsx` | `/login` |
| `app/profile.tsx` | `/profile` |
| `app/products/index.tsx` | `/products` |
| `app/products/[id].tsx` | `/products/:id` |
| `app/settings/index.tsx` | `/settings` |

**Root layout**

The root layout defines the application's navigation structure.

```tsx
import React from 'react';

import {
  Stack
} from 'expo-router';

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen
        name="index"
        options={{
          title: 'Home'
        }}
      />

      <Stack.Screen
        name="profile"
        options={{
          title: 'Profile'
        }}
      />
    </Stack>
  );
}
```

**Home screen**

```tsx
import React from 'react';

import {
  View,
  Text,
  Pressable
} from 'react-native';

import {
  Link
} from 'expo-router';

export default function HomeScreen() {
  return (
    <View>
      <Text>
        Home Screen
      </Text>

      <Link
        href="/profile"
        asChild
      >
        <Pressable>
          <Text>
            Open Profile
          </Text>
        </Pressable>
      </Link>
    </View>
  );
}
```

**Dynamic route**

File:

```text
app/products/[id].tsx
```

Example:

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

import {
  useLocalSearchParams
} from 'expo-router';

export default function ProductDetailsScreen() {
  const {
    id
  } = useLocalSearchParams<{
    id: string;
  }>();

  return (
    <View>
      <Text>
        Product ID: {id}
      </Text>
    </View>
  );
}
```

**Programmatic navigation**

```tsx
import {
  router
} from 'expo-router';

router.push('/profile');
```

Other common router methods include:

```tsx
router.back();

router.replace('/login');

router.navigate('/settings');
```

Expo Router is particularly useful when an Expo application benefits from file-based route organization and integrated deep linking.

# 🗁 React Navigation vs Expo Router

Both solutions support navigation in React Native applications, but they use different approaches.

| Feature | React Navigation | Expo Router |
|---|---|---|
| Routing approach | Configuration-based | File-based |
| Screen registration | Explicit navigator configuration | File and directory structure |
| Stack navigation | Supported | Supported |
| Tab navigation | Supported | Supported |
| Drawer navigation | Supported | Supported |
| Deep linking | Supported | Integrated routing conventions |
| Nested navigation | Supported | Layout-based nesting |
| Expo integration | Supported | Designed for Expo |
| Route organization | Navigator definitions | Filesystem routes |
| Custom navigation logic | Flexible | Flexible through React Navigation APIs |

**Choosing between them**

Choose React Navigation when:

* You need explicit control over navigator configuration.
* You are building a React Native Community CLI application.
* Your project has an existing React Navigation architecture.
* You prefer manually defining screen relationships.

Choose Expo Router when:

* You are building an Expo application.
* You prefer file-based routing.
* You want route organization based on directories.
* You need filesystem-based dynamic routes.
* You want Expo's integrated routing conventions.

Expo Router uses React Navigation internally, so these approaches are related rather than completely separate navigation technologies.

# 🗁 Navigation Performance

Navigation performance affects how quickly screens open and how smoothly transitions run.

Important considerations include:

**Use native stack navigation**

Native stack navigation uses native platform navigation primitives and can provide platform-consistent transitions.

**Avoid unnecessary screen rendering**

Keep expensive rendering operations out of frequently changing navigation components.

**Optimize screen data loading**

Load data according to screen requirements and avoid unnecessary repeated requests.

**Manage screen-specific effects**

Use focus-aware hooks when work should run only while a screen is active.

**Use appropriate lazy loading**

Some navigators support lazy screen initialization. Configure it according to application requirements.

**Avoid unnecessary navigation nesting**

Excessive navigator nesting makes navigation behavior more complicated and can increase maintenance overhead.

**Profile real devices**

Test screen transitions and rendering on representative Android and iOS devices.

# 🗁 Navigation Security

Navigation configuration should support the application's security model.

Important practices include:

* Protect authenticated screens using application authentication state.
* Validate route parameters before using them.
* Never treat navigation parameters as trusted authorization data.
* Verify access permissions on the backend.
* Avoid placing passwords, access tokens, or sensitive personal data in URLs.
* Handle unauthorized deep links.
* Prevent authenticated screens from remaining accessible after logout.
* Validate deep link input before loading application resources.
* Avoid exposing sensitive information in navigation logs.

Client-side navigation restrictions improve user experience, but authorization must always be enforced by the backend for protected resources.

# 🗁 Common Navigation Mistakes

**Using navigation outside a navigator**

A screen must be registered in an appropriate navigation tree before it can be targeted by navigation actions.

**Incorrect screen names**

The route name used in `navigate()` must match the registered screen name.

**Missing navigation parameters**

A screen may fail when it expects parameters that were not supplied.

Use TypeScript route definitions to reduce this problem.

**Creating multiple root containers**

A typical application should use one root `NavigationContainer`. Nested navigation should normally use nested navigators rather than additional root containers.

**Using navigation state for application data**

Navigation state should represent screen and route state, not replace a proper global state or server-data management solution.

**Ignoring back behavior**

Test hardware back buttons, navigation headers, gestures, and nested navigator behavior.

**Confusing mounting with screen focus**

A screen can remain mounted while another screen is active. Use focus-aware hooks for work that depends on screen visibility.

**Overcomplicating navigation structure**

Use the simplest navigator hierarchy that supports the application's requirements.

**Passing large objects through route parameters**

Pass identifiers or small serializable values and retrieve application data from an appropriate data layer.

# 🗁 Navigation Best Practices

* Choose a navigation architecture before implementing application screens.
* Use a single root navigation container.
* Separate navigation configuration from screen components.
* Use descriptive route names.
* Define navigation parameter types with TypeScript.
* Prefer identifiers over large objects in navigation parameters.
* Use stack navigation for hierarchical screen flows.
* Use tab navigation for primary application sections.
* Use drawer navigation when a larger menu structure is appropriate.
* Keep nested navigation structures understandable.
* Handle authentication transitions through application state.
* Implement deep linking carefully.
* Test back navigation on Android and iOS.
* Use focus-aware hooks for screen-specific effects.
* Avoid storing sensitive data in navigation parameters.
* Keep navigation logic separate from business logic.
* Test navigation flows on physical devices.
* Use Expo Router when file-based routing suits an Expo project.

# 🗁 Practical Exercises

**Exercise 1: Create a Basic Stack Navigator**

Requirements:

* Create a Home screen.
* Create a Profile screen.
* Register both screens in a stack navigator.
* Navigate from Home to Profile.
* Return using back navigation.

**Exercise 2: Pass Navigation Parameters**

Requirements:

* Create a Product List screen.
* Display several products.
* Navigate to Product Details.
* Pass the selected product ID and name.
* Display the received values.

**Exercise 3: Build Bottom Tab Navigation**

Requirements:

* Create Home, Search, and Profile screens.
* Configure a bottom tab navigator.
* Add icons to each tab.
* Customize active and inactive colors.

**Exercise 4: Implement Drawer Navigation**

Requirements:

* Create a drawer navigator.
* Add Dashboard, Profile, and Settings screens.
* Configure drawer labels.
* Add a custom drawer header.

**Exercise 5: Build Nested Navigation**

Requirements:

* Create a root stack navigator.
* Add a bottom tab navigator.
* Create a separate stack for the Home tab.
* Add Product Details inside the Home stack.
* Test navigation between tabs and nested screens.

**Exercise 6: Implement Authentication Navigation**

Requirements:

* Create Login and Register screens.
* Create a Dashboard screen.
* Implement authentication state.
* Show authentication screens when logged out.
* Show the main application when logged in.
* Implement logout behavior.

**Exercise 7: Implement Deep Linking**

Requirements:

* Configure a custom URL scheme.
* Create a Product Details route.
* Pass a product ID through the URL.
* Open the corresponding screen from a deep link.
* Test the link on Android and iOS.

**Exercise 8: Build an Expo Router Application**

Requirements:

* Create an Expo application with Expo Router.
* Implement a root layout.
* Create Home and Profile routes.
* Create a dynamic Product Details route.
* Navigate using `Link` and `router`.

**Exercise 9: Create a Complete Navigation Architecture**

Requirements:

* Implement authentication navigation.
* Implement bottom tabs.
* Add nested stack navigation.
* Pass typed route parameters.
* Configure screen headers.
* Implement logout.
* Add deep linking.
* Test Android back behavior.

# 🗁 Official Documentation and Resources

* [React Native](https://reactnative.dev/)
* [React Navigation](https://reactnavigation.org/)
* [React Navigation Getting Started](https://reactnavigation.org/docs/getting-started/)
* [React Navigation Native Stack](https://reactnavigation.org/docs/native-stack-navigator/)
* [React Navigation Bottom Tabs](https://reactnavigation.org/docs/bottom-tab-navigator/)
* [React Navigation Drawer](https://reactnavigation.org/docs/drawer-navigator/)
* [React Navigation TypeScript](https://reactnavigation.org/docs/typescript/)
* [React Navigation Parameters](https://reactnavigation.org/docs/params/)
* [React Navigation Deep Linking](https://reactnavigation.org/docs/deep-linking/)
* [React Navigation Navigation Lifecycle](https://reactnavigation.org/docs/navigation-lifecycle/)
* [Expo Router](https://docs.expo.dev/router/introduction/)
* [Expo Router Navigation](https://docs.expo.dev/router/basics/navigation/)

# 🗁 Key Takeaways

* Navigation controls how users move between application screens.
* React Native does not provide a complete built-in navigation solution.
* React Navigation is a widely used navigation library.
* Stack navigation manages hierarchical screen transitions.
* Tab navigation provides access to primary application sections.
* Drawer navigation provides a slide-out menu.
* Nested navigators combine different navigation patterns.
* `NavigationContainer` manages the root navigation state.
* Navigation methods include `navigate()`, `push()`, `replace()`, `goBack()`, and `reset()`.
* Route parameters allow screens to exchange small pieces of navigation data.
* TypeScript provides type-safe screen names and navigation parameters.
* Authentication state determines which navigation flow should be available.
* Focus-aware hooks support screen-specific lifecycle behavior.
* Deep linking opens application screens through external URLs.
* Navigation state can support analytics and state restoration.
* Expo Router provides filesystem-based routing for Expo applications.
* Navigation security must be supported by proper backend authorization.
