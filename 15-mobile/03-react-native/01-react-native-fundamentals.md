# React Native Fundamentals

React Native is an open-source framework for developing native mobile applications using React, JavaScript, and TypeScript. It allows developers to build applications for Android and iOS using a shared programming model while rendering native platform components.

React Native combines React's declarative UI approach with native mobile functionality. Instead of building separate application interfaces entirely in Kotlin or Swift, developers can reuse components, application logic, and business functionality across supported platforms.

Understanding React Native fundamentals is essential before working with project configuration, components, styling, navigation, state management, native APIs, and application publishing.

# 🗁 Introduction to React Native

React Native was introduced by Meta to make cross-platform mobile development possible using React concepts.

It uses JavaScript or TypeScript to describe application behavior and user interfaces. React Native then coordinates those descriptions with native Android and iOS components.

**Key characteristics:**

* Cross-platform application development.
* Reusable component-based architecture.
* Declarative user interface development.
* Native platform rendering.
* JavaScript and TypeScript support.
* React hooks and state management.
* Access to native device functionality.
* Integration with existing native applications.
* Large ecosystem of libraries and development tools.

**Example use cases:**

* E-commerce applications.
* Social networking applications.
* Banking and financial applications.
* Messaging applications.
* Business and productivity applications.
* Educational applications.
* Delivery and transportation applications.

# 🗁 React Native vs React vs React Web

React and React Native share the same component-based programming concepts, but they target different rendering environments.

| Feature | React | React Native |
|---|---|---|
| Primary Purpose | Building user interfaces | Building native mobile applications |
| Rendering Target | Web DOM | Native platform components |
| Main Components | `div`, `button`, `input` | `View`, `Text`, `TextInput` |
| Styling | CSS | JavaScript-based StyleSheet |
| Navigation | Browser routing libraries | Mobile navigation libraries |
| Platform | Web browsers | Android and iOS |
| Programming Language | JavaScript / TypeScript | JavaScript / TypeScript |

**Important distinction:**

React is a UI library. React Native is a framework that uses React concepts to build native mobile applications.

React Native does not render the entire application inside a WebView. It uses native platform components for its interface.

# 🗁 React Native Development Architecture

React Native applications combine several layers that work together to execute application code and render interfaces.

**Architectural layers:**

| Layer | Responsibility |
|---|---|
| Application Layer | Contains screens, components, and business logic |
| React Layer | Manages components, props, state, and rendering |
| JavaScript Runtime | Executes JavaScript application code |
| React Native Layer | Coordinates application logic with native functionality |
| Rendering Layer | Converts React UI descriptions into native UI updates |
| Native Platform Layer | Provides Android and iOS system functionality |

**Simplified architecture:**

```mermaid id="g0j4mx"
flowchart TD
    A["React Native Application"] --> B["React Components"]
    B --> C["JavaScript / TypeScript"]
    C --> D["JavaScript Runtime"]
    D --> E["React Native Runtime"]
    E --> F["Fabric Renderer"]
    E --> G["Native Modules"]
    F --> H["Native UI Components"]
    G --> I["Platform APIs"]
    H --> J["Android / iOS"]
    I --> J
```

# 🗁 React Native's New Architecture

React Native's New Architecture modernizes communication between JavaScript and native code and improves rendering integration.

It introduces important technologies that replace or improve parts of the older architecture.

**Major components:**

| Component | Responsibility |
|---|---|
| Fabric | Modern rendering system |
| TurboModules | Modern native module system |
| Codegen | Generates native interfaces from specifications |
| JSI | JavaScript Interface for communication between JavaScript and native code |
| Hermes | JavaScript engine commonly used by React Native |

**Fabric:**

Fabric is React Native's modern rendering system. It coordinates React rendering with native UI components and supports integration with modern React features.

**TurboModules:**

TurboModules provide a modern architecture for accessing native functionality from JavaScript.

They support improved module initialization and integration with native platform code.

**Codegen:**

Codegen generates platform-specific interfaces from typed specifications, helping maintain consistency between JavaScript and native implementations.

**JSI:**

JavaScript Interface provides a mechanism for JavaScript and native code to communicate through a common interface.

**Architecture overview:**

```mermaid id="h5b8kd"
flowchart TD
    A["JavaScript / TypeScript"] --> B["Hermes or Supported JS Runtime"]
    B --> C["JSI"]
    C --> D["Fabric"]
    C --> E["TurboModules"]
    D --> F["Native UI"]
    E --> G["Native Platform Functionality"]
    F --> H["Android / iOS"]
    G --> H
```

# 🗁 React Native's Legacy Architecture

The older React Native architecture used several mechanisms to coordinate JavaScript and native functionality.

Its major components included:

* JavaScript thread.
* Native UI thread.
* Native modules.
* Bridge communication.
* Shadow Tree.
* Layout calculation.

The legacy architecture relied on an asynchronous Bridge for communication between JavaScript and native code.

**Simplified legacy architecture:**

```mermaid id="u8c6nq"
flowchart TD
    A["JavaScript Thread"] --> B["Bridge"]
    B --> C["Native Modules"]
    B --> D["UI Manager"]
    D --> E["Shadow Tree"]
    E --> F["Native UI Thread"]
    F --> G["Android / iOS Interface"]
```

**Legacy architecture characteristics:**

* JavaScript and native code communicated through the Bridge.
* Messages were serialized for communication.
* Native module interactions could introduce overhead.
* UI updates required coordination between execution environments.
* The architecture had limitations for some synchronous interactions.

The New Architecture addresses many of these limitations through JSI, Fabric, TurboModules, and Codegen.

# 🗁 JavaScript Runtime and Hermes

A JavaScript runtime executes application JavaScript code.

React Native commonly uses Hermes, a JavaScript engine designed to work efficiently with React Native applications.

**Hermes characteristics:**

* Optimized for React Native workloads.
* Supports JavaScript execution.
* Uses bytecode compilation.
* Can improve application startup characteristics.
* Supports debugging through compatible development tools.
* Helps reduce certain runtime resource costs.

**Runtime execution flow:**

```mermaid id="2hmq3g"
flowchart TD
    A["JavaScript / TypeScript Source"] --> B["Build Transformation"]
    B --> C["JavaScript Bundle"]
    C --> D["Hermes Runtime"]
    D --> E["Application Logic"]
    E --> F["React Native APIs"]
    F --> G["Native Platform"]
```

TypeScript is generally transformed into JavaScript during the development or build process. The JavaScript runtime executes the resulting JavaScript or Hermes bytecode.

# 🗁 JavaScript Thread and UI Thread

React Native uses different execution environments for application logic and native interface operations.

**JavaScript thread:**

The JavaScript thread executes application JavaScript code, including:

* React component logic.
* Event handlers.
* State updates.
* Application business logic.
* JavaScript-based API processing.

**UI thread:**

The native UI thread handles native interface operations and user interface interactions.

It is responsible for tasks such as:

* Native view updates.
* Platform UI events.
* Native interface rendering coordination.
* User interaction processing.

**Simplified execution model:**

```mermaid id="9o8y8x"
flowchart TD
    A["User Interaction"] --> B["Native UI Thread"]
    B --> C["Application Event"]
    C --> D["JavaScript Thread"]
    D --> E["React State Update"]
    E --> F["React Rendering"]
    F --> G["Native UI Update"]
    G --> H["Updated Interface"]
```

Long-running JavaScript operations can affect responsiveness. Developers should avoid unnecessary synchronous computation and optimize expensive application logic.

# 🗁 Component-Based Architecture

React Native applications are built using reusable components.

A component represents a part of the user interface and can contain its own properties, state, logic, and child components.

**Example component hierarchy:**

```mermaid id="30z5do"
flowchart TD
    A["Application"] --> B["Home Screen"]
    A --> C["Profile Screen"]
    B --> D["Header"]
    B --> E["Product List"]
    E --> F["Product Card"]
    E --> G["Product Card"]
    C --> H["Profile Information"]
    C --> I["Settings"]
```

**Benefits of component-based development:**

* Reusability.
* Separation of concerns.
* Easier maintenance.
* Consistent interfaces.
* Improved testability.
* Better application organization.
* Simplified collaboration.

# 🗁 JSX and TSX

JSX is a syntax extension that allows developers to describe UI structures using XML-like syntax inside JavaScript.

React Native uses JSX to define application interfaces.

**Example:**

```jsx
import React from 'react';
import { View, Text } from 'react-native';

function WelcomeScreen() {
  return (
    <View>
      <Text>Welcome to React Native!</Text>
    </View>
  );
}

export default WelcomeScreen;
```

**TSX:**

TSX is JSX with TypeScript support.

It allows developers to define component properties and other application data using static types.

```tsx
import React from 'react';
import { View, Text } from 'react-native';

type WelcomeProps = {
  name: string;
};

function WelcomeScreen({ name }: WelcomeProps) {
  return (
    <View>
      <Text>Welcome, {name}!</Text>
    </View>
  );
}

export default WelcomeScreen;
```

# 🗁 Core React Native Components

React Native provides built-in components for creating mobile application interfaces.

| Component | Purpose |
|---|---|
| `View` | Container for organizing interface elements |
| `Text` | Displays text |
| `Image` | Displays images |
| `TextInput` | Accepts user input |
| `ScrollView` | Provides scrolling for content |
| `FlatList` | Efficiently renders lists |
| `SectionList` | Renders grouped lists |
| `Pressable` | Handles press interactions |
| `Button` | Provides a basic button |
| `ActivityIndicator` | Displays a loading indicator |
| `Modal` | Displays modal content |
| `SafeAreaView` | Provides safe-area layout support where applicable |

**Example:**

```jsx
import React from 'react';

import {
  View,
  Text,
  Image,
  Pressable,
  StyleSheet
} from 'react-native';

function ProfileCard() {
  return (
    <View style={styles.container}>
      <Image
        source={{ uri: 'https://example.com/profile.png' }}
        style={styles.image}
      />

      <Text style={styles.name}>
        Muhammad
      </Text>

      <Pressable onPress={() => console.log('Profile opened')}>
        <Text>View Profile</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 16,
    alignItems: 'center'
  },

  image: {
    width: 80,
    height: 80,
    borderRadius: 40
  },

  name: {
    fontSize: 20,
    fontWeight: 'bold',
    marginVertical: 12
  }
});

export default ProfileCard;
```

# 🗁 Props and State

Props and state are fundamental concepts in React Native application development.

**Props:**

Props are inputs passed from a parent component to a child component.

They allow components to receive data and configuration.

```jsx
function Greeting({ name }) {
  return (
    <Text>Hello, {name}!</Text>
  );
}

function App() {
  return (
    <Greeting name="Muhammad" />
  );
}
```

**State:**

State represents data managed by a component that can change over time.

React re-renders the relevant component when state updates.

```jsx
import React, { useState } from 'react';

import {
  View,
  Text,
  Button
} from 'react-native';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>Count: {count}</Text>

      <Button
        title="Increase"
        onPress={() => setCount(count + 1)}
      />
    </View>
  );
}

export default Counter;
```

**Props vs State:**

| Feature | Props | State |
|---|---|---|
| Purpose | Pass data to components | Manage changing component data |
| Ownership | Parent component | Component managing the state |
| Mutability | Read-only from the receiving component | Updated through state setters |
| Updates | Parent provides new values | Component updates its state |
| Usage | Configuration and data passing | Interactive and dynamic interfaces |

# 🗁 React Hooks

React hooks allow functional components to use state and other React features.

**Important hooks:**

| Hook | Purpose |
|---|---|
| `useState` | Manages component state |
| `useEffect` | Synchronizes with external systems |
| `useContext` | Reads context values |
| `useRef` | Stores mutable references |
| `useMemo` | Memoizes calculated values |
| `useCallback` | Memoizes function references |
| `useReducer` | Manages complex state transitions |

**Example using `useEffect`:**

```jsx
import React, { useEffect, useState } from 'react';

import {
  View,
  Text
} from 'react-native';

function UserScreen() {
  const [message, setMessage] = useState('Loading...');

  useEffect(() => {
    setMessage('Welcome to React Native');
  }, []);

  return (
    <View>
      <Text>{message}</Text>
    </View>
  );
}

export default UserScreen;
```

Hooks must be called at the top level of React function components or custom hooks, not inside loops, conditions, or nested functions.

# 🗁 Declarative UI Development

React Native uses a declarative programming model.

Developers describe what the interface should display for a particular application state rather than manually updating every native view.

**Declarative approach:**

```jsx
function Greeting({ loggedIn }) {
  return (
    <View>
      {loggedIn ? (
        <Text>Welcome Back!</Text>
      ) : (
        <Text>Please Sign In</Text>
      )}
    </View>
  );
}
```

The interface changes automatically when the input state or props change.

**Declarative vs Imperative:**

| Declarative | Imperative |
|---|---|
| Describes the desired UI | Describes individual UI operations |
| Driven by state and props | Driven by explicit instructions |
| Uses React rendering | Uses direct update commands |
| Easier to reason about component output | Requires manual coordination of changes |

# 🗁 Styling Fundamentals

React Native provides a JavaScript-based styling system.

Styles are commonly created using `StyleSheet.create()` and applied through the `style` prop.

**Example:**

```jsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

function WelcomeCard() {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>
        Welcome
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: 20,
    backgroundColor: '#f2f2f2',
    borderRadius: 12
  },

  title: {
    fontSize: 22,
    fontWeight: 'bold'
  }
});

export default WelcomeCard;
```

**Important styling characteristics:**

* Styles are JavaScript objects.
* Property names generally use camelCase.
* Numeric dimensions are commonly expressed in density-independent units.
* Flexbox is used for layout.
* Platform-specific styling can be implemented when required.
* React Native does not use standard browser CSS files or the DOM.

Detailed styling concepts are covered in `05-styling.md`.

# 🗁 Platform-Specific Development

React Native supports shared application code while allowing platform-specific implementations.

**Platform API:**

The `Platform` module provides information about the current operating system.

```jsx
import React from 'react';

import {
  View,
  Text,
  Platform
} from 'react-native';

function PlatformInfo() {
  return (
    <View>
      <Text>
        Running on {Platform.OS}
      </Text>
    </View>
  );
}

export default PlatformInfo;
```

**Platform-specific file extensions:**

React Native supports platform-specific source files.

```text
components/
├── Header.js
├── Header.android.js
└── Header.ios.js
```

The platform-specific files allow developers to implement different behavior for Android and iOS while preserving a common component interface.

**Platform-specific considerations:**

* Navigation conventions.
* Status bar behavior.
* Safe areas.
* Permissions.
* Native UI behavior.
* Keyboard interactions.
* Background execution.
* Device hardware integration.

# 🗁 Asynchronous Programming

Mobile applications frequently communicate with remote services and perform operations that should not block the user interface.

JavaScript provides Promises and `async`/`await` for handling asynchronous operations.

**Example:**

```jsx
import React, { useEffect, useState } from 'react';

import {
  View,
  Text
} from 'react-native';

function DataScreen() {
  const [data, setData] = useState(null);

  useEffect(() => {
    async function loadData() {
      try {
        const response = await fetch(
          'https://jsonplaceholder.typicode.com/users/1'
        );

        if (!response.ok) {
          throw new Error('Request failed');
        }

        const result = await response.json();

        setData(result);
      } catch (error) {
        console.error(error);
      }
    }

    loadData();
  }, []);

  return (
    <View>
      <Text>
        {data ? data.name : 'Loading...'}
      </Text>
    </View>
  );
}

export default DataScreen;
```

**Common asynchronous operations:**

* HTTP requests.
* Local database operations.
* File access.
* Authentication.
* Device API interactions.
* Background data synchronization.

# 🗁 Navigation Fundamentals

Navigation allows users to move between screens in a mobile application.

React Native does not provide a complete built-in application navigation solution. Libraries such as React Navigation are commonly used.

**Common navigation patterns:**

| Navigation Type | Purpose |
|---|---|
| Stack Navigation | Navigate between screens using a stack |
| Tab Navigation | Switch between major application sections |
| Drawer Navigation | Open a navigation menu |
| Nested Navigation | Combine multiple navigation structures |
| Deep Linking | Open specific screens from external URLs |

**Example navigation structure:**

```mermaid id="a5mh8p"
flowchart TD
    A["Application"] --> B["Authentication"]
    B --> C["Main Navigation"]
    C --> D["Home"]
    C --> E["Profile"]
    C --> F["Settings"]
    D --> G["Product Details"]
```

Detailed navigation implementation is covered in `06-navigation.md`.

# 🗁 Application Development Ecosystem

React Native has an extensive ecosystem of tools and libraries.

| Technology | Purpose |
|---|---|
| Expo | React Native development framework and tooling |
| React Navigation | Application navigation |
| Redux Toolkit | Global state management |
| Zustand | Lightweight state management |
| TanStack Query | Server-state management |
| Axios | HTTP client |
| React Hook Form | Form state management |
| Jest | JavaScript testing |
| React Native Testing Library | Component testing |
| Maestro | Mobile UI automation |
| TypeScript | Static type checking |

Choose libraries according to application requirements. Avoid adding dependencies when built-in functionality is sufficient.

# 🗁 Advantages and Limitations

**Advantages:**

* Shared development model for Android and iOS.
* Reusable components and business logic.
* Faster development for many cross-platform applications.
* Large JavaScript and React ecosystem.
* Access to native platform functionality.
* TypeScript support.
* Integration with existing native applications.
* Active community and development ecosystem.

**Limitations:**

* Some features require native platform implementation.
* Platform-specific behavior still needs testing.
* Native dependencies can complicate build configuration.
* Third-party library compatibility must be evaluated.
* Performance depends on application architecture and implementation.
* Some advanced platform capabilities require native development knowledge.
* Cross-platform code does not eliminate all Android and iOS differences.

# 🗁 Best Practices

* Use TypeScript for larger and maintainable projects.
* Build small, reusable components.
* Keep business logic separate from UI rendering.
* Use stable and meaningful component names.
* Manage state at the appropriate component or application level.
* Avoid unnecessary re-renders.
* Use `FlatList` or `SectionList` for large collections.
* Handle asynchronous operations and errors correctly.
* Keep platform-specific logic isolated.
* Avoid unnecessary dependencies.
* Follow accessibility guidelines.
* Test on both Android and iOS.
* Keep React Native and library versions compatible.
* Review official documentation before adopting new APIs.

# 🗁 Practical Exercises

Practice the fundamental concepts before moving to advanced topics.

**Exercise 1: Create a Welcome Screen**

Requirements:

* Display a welcome message.
* Add a profile image.
* Display a user name.
* Use a reusable component.

**Exercise 2: Build a Counter**

Requirements:

* Display a numeric value.
* Add an increment button.
* Add a decrement button.
* Add a reset button.
* Manage the value using `useState`.

**Exercise 3: Build a Profile Card**

Requirements:

* Create a reusable profile component.
* Pass user information through props.
* Display a profile image and user details.
* Apply styles using `StyleSheet`.

**Exercise 4: Create a Platform Information Screen**

Requirements:

* Detect the current operating system.
* Display the platform name.
* Implement a platform-specific message.
* Test on Android and iOS.

**Exercise 5: Fetch Remote Data**

Requirements:

* Fetch data from a public REST API.
* Display a loading state.
* Handle request errors.
* Display the returned information.

# 🗁 Official Documentation and Resources

* [React Native Documentation](https://reactnative.dev/docs/getting-started)
* [React Native Architecture](https://reactnative.dev/architecture/landing-page)
* [React Native Components and APIs](https://reactnative.dev/docs/components-and-apis)
* [React Native JavaScript Environment](https://reactnative.dev/docs/javascript-environment)
* [React Documentation](https://react.dev/learn)
* [React Hooks](https://react.dev/reference/react)
* [TypeScript Documentation](https://www.typescriptlang.org/docs/)
* [Expo Documentation](https://docs.expo.dev/)

# 🗁 Key Takeaways

* React Native enables cross-platform mobile application development using React.
* Applications are built from reusable components.
* JSX and TSX describe application interfaces.
* Props pass data between components, while state manages changing data.
* React hooks provide access to state and other React functionality.
* Fabric and TurboModules are important parts of the New Architecture.
* Hermes is a JavaScript engine commonly used by React Native.
* Native platform APIs provide access to device functionality.
* Platform-specific code can be used when Android and iOS require different implementations.
* Understanding the architecture and component model provides the foundation for building maintainable mobile applications.
