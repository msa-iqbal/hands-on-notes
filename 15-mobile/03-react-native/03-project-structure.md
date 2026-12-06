# React Native Project Structure

A well-organized project structure is essential for building maintainable, scalable, and testable React Native applications.

React Native projects contain application source code, assets, configuration files, dependencies, native platform projects, testing utilities, and build-related resources.

Understanding the project structure helps developers locate files, organize components, manage application logic, configure platform-specific behavior, and maintain the application throughout its lifecycle.

The exact structure depends on the development workflow, framework, and project configuration. Expo and React Native Community CLI projects have some differences.

# 🗁 Project Structure Overview

A typical React Native project contains the following categories:

| Category | Responsibility |
|---|---|
| Application Source | Screens, components, hooks, and business logic |
| Assets | Images, fonts, icons, and other static resources |
| Configuration | Application and development settings |
| Dependencies | Third-party libraries and packages |
| Native Android | Android-specific application code and configuration |
| Native iOS | iOS-specific application code and configuration |
| Tests | Unit, integration, and component tests |
| Build Configuration | Build scripts and platform-specific settings |
| Documentation | Project instructions and technical documentation |

**General project architecture:**

```mermaid
flowchart TD
    A["React Native Project"] --> B["Application Source"]
    A --> C["Assets"]
    A --> D["Configuration"]
    A --> E["Dependencies"]
    A --> F["Native Projects"]
    A --> G["Tests"]
    A --> H["Build Resources"]

    B --> I["Screens and Components"]
    B --> J["Hooks and Services"]
    B --> K["Navigation and State"]

    F --> L["Android"]
    F --> M["iOS"]
```

# 🗁 Expo Project Structure

An Expo project commonly starts with a relatively simple structure.

A typical project may look like this:

```text
MyMobileApp/
├── app/
│   ├── _layout.tsx
│   ├── index.tsx
│   └── profile.tsx
│
├── assets/
│   ├── images/
│   └── fonts/
│
├── components/
│   ├── Header.tsx
│   └── Button.tsx
│
├── constants/
│   └── Colors.ts
│
├── hooks/
│   └── useTheme.ts
│
├── app.json
├── package.json
├── tsconfig.json
├── eslint.config.js
└── README.md
```

This example uses Expo Router and TypeScript. A newly created Expo project may include additional directories and configuration files.

**Important directories:**

| Directory | Purpose |
|---|---|
| `app/` | File-based application routes and layouts |
| `assets/` | Static images, fonts, and other resources |
| `components/` | Reusable UI components |
| `constants/` | Shared configuration values |
| `hooks/` | Custom React hooks |

Expo Router uses the `app/` directory to define application routes. Other Expo projects may use a different application entry structure.

# 🗁 React Native Community CLI Project Structure

A Community CLI project provides direct access to Android and iOS native project directories.

Example:

```text
MyMobileApp/
├── android/
│   ├── app/
│   │   ├── src/
│   │   │   └── main/
│   │   └── build.gradle
│   ├── build.gradle
│   ├── gradle/
│   ├── gradlew
│   └── settings.gradle
│
├── ios/
│   ├── MyMobileApp/
│   ├── MyMobileApp.xcodeproj/
│   ├── Podfile
│   └── ...
│
├── src/
│   ├── components/
│   ├── screens/
│   ├── navigation/
│   ├── hooks/
│   ├── services/
│   ├── store/
│   └── utils/
│
├── __tests__/
├── App.tsx
├── index.js
├── package.json
├── tsconfig.json
├── babel.config.js
├── metro.config.js
├── .gitignore
└── README.md
```

The `src/` directory is a common organizational convention rather than a mandatory React Native directory.

**Important directories:**

| Directory | Purpose |
|---|---|
| `android/` | Native Android project |
| `ios/` | Native iOS project |
| `src/` | Application source code |
| `__tests__/` | Automated tests |
| `node_modules/` | Installed JavaScript dependencies |

# 🗁 Understanding the Root Directory

The project root is the main directory containing application configuration, dependencies, scripts, and platform projects.

**Common root files:**

| File | Purpose |
|---|---|
| `package.json` | Project metadata, dependencies, and scripts |
| `package-lock.json` | npm dependency lockfile |
| `yarn.lock` | Yarn dependency lockfile |
| `pnpm-lock.yaml` | pnpm dependency lockfile |
| `tsconfig.json` | TypeScript configuration |
| `babel.config.js` | Babel transformation configuration |
| `metro.config.js` | Metro bundler configuration |
| `app.json` | Expo application configuration |
| `app.config.js` | Dynamic Expo configuration |
| `app.config.ts` | TypeScript Expo configuration |
| `eslint.config.js` | ESLint configuration |
| `.prettierrc` | Prettier formatting configuration |
| `.gitignore` | Git exclusion rules |
| `README.md` | Project documentation |

Not every project contains all these files. Their presence depends on the framework, tooling, and selected configuration.

# 🗁 package.json

`package.json` is one of the most important files in a JavaScript project.

It defines project metadata, dependencies, development dependencies, and executable scripts.

**Example:**

```json
{
  "name": "my-mobile-app",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "expo start",
    "android": "expo run:android",
    "ios": "expo run:ios",
    "web": "expo start --web",
    "lint": "eslint ."
  },
  "dependencies": {
    "expo": "~54.0.0",
    "expo-status-bar": "~3.0.0",
    "react": "19.1.0",
    "react-native": "0.81.0"
  },
  "devDependencies": {
    "typescript": "~5.9.0",
    "eslint": "^9.0.0"
  }
}
```

The versions are illustrative. Actual versions must be compatible with the project's Expo SDK and React Native release.

**Important properties:**

| Property | Purpose |
|---|---|
| `name` | Project package name |
| `version` | Project version |
| `private` | Prevents accidental npm publishing |
| `scripts` | Defines executable commands |
| `dependencies` | Runtime application dependencies |
| `devDependencies` | Development and build dependencies |

**Run a script:**

```bash
npm run lint
```

Start the application:

```bash
npm start
```

Install dependencies:

```bash
npm install
```

# 🗁 App Entry Point

The application entry point is where the React Native application begins execution.

The entry point depends on the project setup.

**Community CLI entry point:**

The root `index.js` commonly registers the main application component.

```javascript
import { AppRegistry } from 'react-native';

import App from './App';

import { name as appName } from './app.json';

AppRegistry.registerComponent(appName, () => App);
```

**App.tsx:**

The `App.tsx` file commonly contains the root application component.

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

function App() {
  return (
    <View>
      <Text>Hello React Native!</Text>
    </View>
  );
}

export default App;
```

**Application initialization flow:**

```mermaid
flowchart TD
    A["Application Launch"] --> B["index.js"]
    B --> C["AppRegistry"]
    C --> D["App.tsx"]
    D --> E["Root Component"]
    E --> F["Navigation"]
    F --> G["Application Screens"]
```

Expo projects may use a different entry point depending on whether they use Expo Router or a conventional root component.

# 🗁 Organizing the src Directory

The `src/` directory contains the main application source code.

Organizing application code into meaningful folders makes projects easier to understand and maintain.

A recommended structure for a medium-sized application:

```text
src/
├── components/
├── screens/
├── navigation/
├── hooks/
├── services/
├── store/
├── context/
├── utils/
├── constants/
├── types/
├── assets/
└── features/
```

**Directory responsibilities:**

| Directory | Responsibility |
|---|---|
| `components/` | Reusable UI components |
| `screens/` | Application screens |
| `navigation/` | Navigation configuration |
| `hooks/` | Custom React hooks |
| `services/` | API and external service integration |
| `store/` | Global state management |
| `context/` | React Context providers |
| `utils/` | General-purpose helper functions |
| `constants/` | Shared application constants |
| `types/` | Shared TypeScript types |
| `assets/` | Static resources |
| `features/` | Feature-oriented application modules |

This is a recommended convention, not a framework requirement.

# 🗁 Components Directory

The `components/` directory contains reusable interface elements.

Examples include:

* Buttons.
* Headers.
* Input fields.
* Cards.
* Modals.
* Loading indicators.
* Navigation elements.

**Example structure:**

```text
components/
├── common/
│   ├── AppButton.tsx
│   ├── AppInput.tsx
│   └── LoadingIndicator.tsx
│
├── layout/
│   ├── Header.tsx
│   └── ScreenContainer.tsx
│
└── cards/
    ├── ProductCard.tsx
    └── UserCard.tsx
```

**Example reusable component:**

```tsx
import React from 'react';

import {
  Pressable,
  Text,
  StyleSheet
} from 'react-native';

type AppButtonProps = {
  title: string;
  onPress: () => void;
};

function AppButton({
  title,
  onPress
}: AppButtonProps) {
  return (
    <Pressable
      style={styles.button}
      onPress={onPress}
    >
      <Text style={styles.text}>
        {title}
      </Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  button: {
    padding: 14,
    backgroundColor: '#2563eb',
    borderRadius: 8
  },

  text: {
    color: '#ffffff',
    textAlign: 'center',
    fontWeight: '600'
  }
});

export default AppButton;
```

# 🗁 Screens Directory

The `screens/` directory contains complete application screens.

A screen typically combines multiple components, application state, and navigation behavior.

**Example structure:**

```text
screens/
├── auth/
│   ├── LoginScreen.tsx
│   └── RegisterScreen.tsx
│
├── home/
│   ├── HomeScreen.tsx
│   └── DashboardScreen.tsx
│
├── profile/
│   └── ProfileScreen.tsx
│
└── settings/
    └── SettingsScreen.tsx
```

**Example screen:**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

import AppButton from '../../components/common/AppButton';

function HomeScreen() {
  function handlePress() {
    console.log('Button pressed');
  }

  return (
    <View style={styles.container}>
      <Text style={styles.title}>
        Home Screen
      </Text>

      <AppButton
        title="Get Started"
        onPress={handlePress}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    padding: 20
  },

  title: {
    fontSize: 24,
    marginBottom: 20
  }
});

export default HomeScreen;
```

# 🗁 Navigation Directory

The `navigation/` directory contains navigation configuration and route definitions.

A project using React Navigation might organize its navigation code as follows:

```text
navigation/
├── RootNavigator.tsx
├── AuthNavigator.tsx
├── MainTabNavigator.tsx
└── types.ts
```

**Responsibilities:**

* Define application navigation structure.
* Configure navigation stacks and tabs.
* Manage authentication-related navigation.
* Define route parameters.
* Organize nested navigators.
* Implement navigation-level configuration.

Navigation libraries are external dependencies and must be installed and configured separately.

# 🗁 Hooks Directory

The `hooks/` directory contains reusable custom React hooks.

Custom hooks help extract stateful logic from components.

**Example structure:**

```text
hooks/
├── useAuth.ts
├── useTheme.ts
├── useDebounce.ts
└── useNetworkStatus.ts
```

**Example custom hook:**

```tsx
import { useState } from 'react';

export function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  function increment() {
    setCount(value => value + 1);
  }

  function decrement() {
    setCount(value => value - 1);
  }

  return {
    count,
    increment,
    decrement
  };
}
```

**Usage:**

```tsx
import React from 'react';

import {
  View,
  Text,
  Button
} from 'react-native';

import { useCounter } from '../hooks/useCounter';

function CounterScreen() {
  const {
    count,
    increment,
    decrement
  } = useCounter();

  return (
    <View>
      <Text>{count}</Text>

      <Button
        title="Increase"
        onPress={increment}
      />

      <Button
        title="Decrease"
        onPress={decrement}
      />
    </View>
  );
}

export default CounterScreen;
```

# 🗁 Services Directory

The `services/` directory contains modules responsible for communicating with external systems.

Common services include:

* REST API clients.
* Authentication services.
* Payment integrations.
* Analytics.
* Push notification services.
* File upload and download operations.

**Example structure:**

```text
services/
├── api/
│   ├── client.ts
│   └── endpoints.ts
│
├── auth/
│   └── authService.ts
│
└── notification/
    └── notificationService.ts
```

**Example API service:**

```tsx
const API_BASE_URL = 'https://api.example.com';

export async function getUsers() {
  const response = await fetch(
    `${API_BASE_URL}/users`
  );

  if (!response.ok) {
    throw new Error('Failed to fetch users');
  }

  return response.json();
}
```

The service layer separates network communication from presentation components.

# 🗁 State Management Directory

The `store/` directory contains global state management logic.

It is commonly used when application state must be shared across multiple screens or components.

Possible implementations include:

* Redux Toolkit.
* Zustand.
* MobX.
* Other state management libraries.

**Example structure:**

```text
store/
├── index.ts
├── authSlice.ts
├── userSlice.ts
└── settingsSlice.ts
```

Not every application requires a global state management library. Local component state and React Context may be sufficient for smaller applications.

# 🗁 Context Directory

The `context/` directory contains React Context definitions and providers.

Context can be used to share values across component trees without passing props through every intermediate component.

Common examples:

* Authentication context.
* Theme context.
* Language context.
* User preferences context.

**Example structure:**

```text
context/
├── AuthContext.tsx
├── ThemeContext.tsx
└── LanguageContext.tsx
```

# 🗁 Utils Directory

The `utils/` directory contains reusable helper functions that are not tied to a specific screen or feature.

Examples:

```text
utils/
├── formatDate.ts
├── formatCurrency.ts
├── validation.ts
├── storage.ts
└── stringHelpers.ts
```

**Example utility:**

```typescript
export function formatCurrency(amount: number): string {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD'
  }).format(amount);
}
```

Utility functions should have clear responsibilities and predictable behavior.

# 🗁 Constants Directory

The `constants/` directory stores shared application values.

Examples:

```text
constants/
├── colors.ts
├── spacing.ts
├── typography.ts
├── api.ts
└── appConfig.ts
```

**Example:**

```typescript
export const COLORS = {
  primary: '#2563eb',
  secondary: '#64748b',
  background: '#ffffff',
  text: '#111827',
  danger: '#dc2626'
};
```

Centralizing shared values helps maintain consistent application behavior and styling.

# 🗁 Types Directory

The `types/` directory contains reusable TypeScript type definitions and interfaces.

Example:

```text
types/
├── user.ts
├── product.ts
├── navigation.ts
└── api.ts
```

**Example:**

```typescript
export interface User {
  id: number;
  name: string;
  email: string;
  isActive: boolean;
}
```

Shared types improve consistency and help prevent incompatible data structures.

# 🗁 Assets Directory

The `assets/` directory contains static resources used by the application.

Typical resources include:

* Images.
* Icons.
* Fonts.
* Illustrations.
* Animations.
* Audio files.

**Example structure:**

```text
assets/
├── images/
│   ├── logo.png
│   ├── banner.png
│   └── profile-placeholder.png
│
├── icons/
│   ├── home.png
│   └── settings.png
│
├── fonts/
│   ├── Inter-Regular.ttf
│   └── Inter-Bold.ttf
│
└── animations/
    └── loading.json
```

**Importing a local image:**

```tsx
import React from 'react';

import {
  View,
  Image
} from 'react-native';

function Logo() {
  return (
    <View>
      <Image
        source={require('../assets/images/logo.png')}
        style={{
          width: 120,
          height: 120
        }}
        resizeMode="contain"
      />
    </View>
  );
}

export default Logo;
```

Static resources should be organized consistently and optimized for mobile devices.

# 🗁 Feature-Based Project Structure

As an application grows, organizing everything by technical category can become difficult.

Feature-based architecture groups related application code by business functionality.

**Example:**

```text
src/
├── features/
│   ├── auth/
│   │   ├── components/
│   │   ├── screens/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── types/
│   │
│   ├── products/
│   │   ├── components/
│   │   ├── screens/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── types/
│   │
│   └── profile/
│       ├── components/
│       ├── screens/
│       ├── hooks/
│       ├── services/
│       └── types/
│
├── shared/
│   ├── components/
│   ├── hooks/
│   ├── services/
│   ├── utils/
│   └── constants/
│
└── app/
    ├── navigation/
    └── providers/
```

**Feature-based architecture:**

```mermaid
flowchart TD
    A["Application"] --> B["Feature Modules"]
    A --> C["Shared Resources"]
    B --> D["Authentication"]
    B --> E["Products"]
    B --> F["Profile"]
    D --> G["Components, Hooks, Services"]
    E --> H["Components, Hooks, Services"]
    F --> I["Components, Hooks, Services"]
    C --> J["Common UI and Utilities"]
    G --> J
    H --> J
    I --> J
```

**Advantages:**

* Related functionality stays together.
* Features can be developed independently.
* Easier code ownership.
* Better maintainability as applications grow.
* Reduced coupling between unrelated modules.
* Easier testing and refactoring.

# 🗁 Android Native Project Directory

The `android/` directory contains native Android project files in projects that maintain an Android native project.

A typical structure:

```text
android/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   ├── res/
│   │   │   └── AndroidManifest.xml
│   │   │
│   │   ├── debug/
│   │   └── release/
│   │
│   └── build.gradle
│
├── gradle/
├── build.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
└── settings.gradle
```

**Important files and directories:**

| File or Directory | Purpose |
|---|---|
| `android/app/` | Main Android application module |
| `src/main/java/` | Native Java or Kotlin source code |
| `src/main/res/` | Android resources |
| `AndroidManifest.xml` | Application components and permissions |
| `build.gradle` | Gradle build configuration |
| `gradle.properties` | Gradle project properties |
| `gradlew` | Gradle wrapper for Unix-like systems |
| `gradlew.bat` | Gradle wrapper for Windows |
| `settings.gradle` | Gradle project module configuration |
| `gradle/` | Gradle wrapper configuration |

The native Android directory is covered in greater detail in the Android development curriculum.

# 🗁 iOS Native Project Directory

The `ios/` directory contains native iOS project files.

A typical structure:

```text
ios/
├── MyMobileApp/
│   ├── AppDelegate.swift
│   ├── Info.plist
│   ├── Images.xcassets/
│   └── ...
│
├── MyMobileApp.xcodeproj/
├── MyMobileApp.xcworkspace/
├── Podfile
└── ...
```

**Important files and directories:**

| File or Directory | Purpose |
|---|---|
| `AppDelegate.swift` | Application lifecycle and initialization |
| `Info.plist` | Application configuration |
| `Images.xcassets/` | Image and icon assets |
| `.xcodeproj` | Xcode project configuration |
| `.xcworkspace` | Xcode workspace, commonly used with CocoaPods |
| `Podfile` | CocoaPods dependency configuration |

The actual native project structure depends on the React Native version and selected iOS architecture.

# 🗁 Configuration Files

Configuration files control application behavior, tooling, builds, and development environments.

**TypeScript configuration:**

`tsconfig.json` defines TypeScript compiler settings.

Example:

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true,
    "paths": {
      "@/*": [
        "./src/*"
      ]
    }
  }
}
```

This is an illustrative Expo configuration. Community CLI projects may use a different base configuration.

**Babel configuration:**

`babel.config.js` defines JavaScript transformation settings.

Example:

```javascript
module.exports = function (api) {
  api.cache(true);

  return {
    presets: ['babel-preset-expo']
  };
};
```

The preset depends on the selected project workflow.

**Metro configuration:**

`metro.config.js` customizes the Metro bundler.

Example:

```javascript
const {
  getDefaultConfig
} = require('expo/metro-config');

const config = getDefaultConfig(__dirname);

module.exports = config;
```

A Community CLI project normally uses the React Native Metro configuration package instead.

**ESLint configuration:**

`eslint.config.js` defines source-code linting rules.

Its configuration depends on the installed ESLint version and selected plugins.

# 🗁 Expo Configuration

Expo projects commonly use `app.json`, `app.config.js`, or `app.config.ts`.

These files define application metadata and native configuration.

**Example `app.json`:**

```json
{
  "expo": {
    "name": "MyMobileApp",
    "slug": "my-mobile-app",
    "version": "1.0.0",
    "orientation": "portrait",
    "userInterfaceStyle": "automatic",
    "ios": {
      "supportsTablet": true
    },
    "android": {
      "package": "com.example.mymobileapp"
    }
  }
}
```

**Common configuration properties:**

| Property | Purpose |
|---|---|
| `name` | Application display name |
| `slug` | Expo project identifier |
| `version` | Application version |
| `orientation` | Screen orientation preference |
| `userInterfaceStyle` | Light, dark, or automatic appearance |
| `ios` | iOS-specific configuration |
| `android` | Android-specific configuration |
| `plugins` | Expo config plugins |
| `icon` | Application icon resource |

Dynamic configuration can be implemented using `app.config.js` or `app.config.ts` when configuration needs to depend on environment variables or other runtime configuration inputs.

# 🗁 Testing Directory

Tests verify application functionality and help prevent regressions.

A project may organize tests using a dedicated `__tests__/` directory or colocate tests with the code they cover.

**Example structure:**

```text
src/
├── components/
│   ├── Button.tsx
│   └── Button.test.tsx
│
├── services/
│   ├── userService.ts
│   └── userService.test.ts
│
└── screens/
    ├── HomeScreen.tsx
    └── HomeScreen.test.tsx

__tests__/
└── App.test.tsx
```

**Common testing categories:**

| Test Type | Purpose |
|---|---|
| Unit Tests | Test individual functions and modules |
| Component Tests | Verify component rendering and interactions |
| Integration Tests | Verify interactions between application modules |
| End-to-End Tests | Test complete application workflows |

# 🗁 Build and Generated Directories

React Native projects generate additional files and directories during dependency installation, compilation, and application builds.

**Common generated directories:**

| Directory | Purpose |
|---|---|
| `node_modules/` | Installed JavaScript dependencies |
| `android/app/build/` | Generated Android build outputs |
| `android/.gradle/` | Gradle project cache |
| `ios/build/` | Generated iOS build outputs |
| `.expo/` | Local Expo development state |
| `dist/` | Generated distribution files in projects configured to use it |

These directories are generally generated and should not be committed unless a specific project requirement says otherwise.

**Important distinction:**

* `node_modules/` contains installed dependencies.
* Lockfiles describe resolved dependency versions.
* Build directories contain generated artifacts.
* Native project source directories contain important application configuration and code.

# 🗁 Environment Variables and Secrets

Applications frequently require environment-specific configuration.

Examples include:

* API base URLs.
* Application environment names.
* Feature flags.
* Public service identifiers.

Sensitive credentials must be handled separately from ordinary application configuration.

**Example environment configuration:**

```text
.env.development
.env.production
```

An environment variable may be exposed to JavaScript through a supported configuration mechanism.

**Important security principles:**

* Never commit private API secrets.
* Never embed database passwords in mobile application bundles.
* Do not assume client-side environment variables are confidential.
* Keep signing credentials outside source control.
* Use secure backend services for privileged operations.
* Add local environment files to `.gitignore` when appropriate.

A mobile application bundle can be inspected, so values included in client-side code should be treated as potentially public.

# 🗁 Git and Project Files

Git helps maintain the project's source code and configuration history.

A React Native project should include an appropriate `.gitignore` file.

**Example `.gitignore`:**

```gitignore
node_modules/
.expo/
dist/
web-build/

android/.gradle/
android/app/build/
ios/build/

.env
.env.*
!.env.example

.DS_Store
*.log
```

Review ignore rules before using them. Some environment templates, generated files, or native resources may need to be tracked depending on project requirements.

**Typical Git workflow:**

```bash
git init

git add .

git commit -m "Initial React Native project"
```

For an existing repository:

```bash
git status
git add .
git commit -m "Organize project structure"
```

# 🗁 Choosing a Project Structure

The ideal project structure depends on application size and complexity.

| Project Size | Recommended Organization |
|---|---|
| Small | Simple components, screens, and assets folders |
| Medium | Technical folders such as hooks, services, navigation, and store |
| Large | Feature-based architecture with shared modules |
| Enterprise | Feature modules, domain boundaries, shared infrastructure, and clear ownership |

Avoid creating unnecessary folders and abstractions in small applications. Introduce additional structure when the application genuinely requires it.

# 🗁 Project Organization Best Practices

* Keep components small and focused.
* Use consistent naming conventions.
* Separate screens from reusable components.
* Keep API communication inside service modules.
* Organize related functionality by feature when appropriate.
* Keep shared TypeScript types in accessible locations.
* Centralize common constants and configuration.
* Separate native code from JavaScript application logic.
* Avoid deeply nested folder structures.
* Keep configuration files understandable.
* Use path aliases consistently when configured.
* Maintain meaningful test organization.
* Keep secrets out of source control.
* Document important architectural decisions.
* Avoid unnecessary dependencies and abstractions.

# 🗁 Practical Exercises

**Exercise 1: Inspect an Existing Project**

Create a React Native project and identify:

* Application entry point.
* Package configuration.
* Application source directory.
* Asset directory.
* Android native directory.
* iOS native directory.

**Exercise 2: Organize Application Components**

Create the following structure:

```text
src/
├── components/
│   ├── Button.tsx
│   └── Header.tsx
│
├── screens/
│   └── HomeScreen.tsx
│
└── utils/
    └── formatDate.ts
```

Move the relevant application code into these files.

**Exercise 3: Create a Feature Module**

Build a simple authentication feature containing:

* Login screen.
* Login form component.
* Authentication service.
* Authentication hook.
* User type definitions.

**Exercise 4: Configure TypeScript**

Review `tsconfig.json` and configure strict type checking and a suitable import path alias.

**Exercise 5: Configure Git**

Create a `.gitignore` file and commit the initial project structure.

**Exercise 6: Document the Architecture**

Create a project README containing:

* Application overview.
* Technology stack.
* Installation instructions.
* Project structure.
* Development commands.
* Build instructions.

# 🗁 Official Documentation and Resources

* [React Native Documentation](https://reactnative.dev/docs/getting-started)
* [Expo Project Structure](https://docs.expo.dev/develop/project-structure/)
* [Expo Configuration](https://docs.expo.dev/workflow/configuration/)
* [Expo Router](https://docs.expo.dev/router/introduction/)
* [React Native TypeScript](https://reactnative.dev/docs/typescript)
* [Metro Configuration](https://metrobundler.dev/docs/configuration)
* [TypeScript Documentation](https://www.typescriptlang.org/docs/)
* [Git Documentation](https://git-scm.com/doc)

# 🗁 Key Takeaways

* React Native projects contain application code, assets, configuration, dependencies, and native platform resources.
* Expo and Community CLI projects have different default structures.
* `package.json` manages project metadata, dependencies, and scripts.
* Application entry points initialize the root React Native component.
* The `src/` directory is a common convention for organizing application code.
* Components, screens, hooks, services, and utilities should have clear responsibilities.
* Feature-based organization helps manage larger applications.
* Android and iOS directories contain native platform-specific implementation.
* Configuration files control application behavior and development tooling.
* Generated build artifacts should be distinguished from important source files.
* A consistent project structure improves maintainability, collaboration, and scalability.
