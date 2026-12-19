# React Native Components

Components are the fundamental building blocks of React Native applications. They define how application interfaces are structured, displayed, and updated in response to user interactions and changing data.

React Native uses React's component-based architecture to create reusable interface elements. Components can represent simple elements such as text and buttons or complex structures such as forms, navigation screens, product cards, and complete application layouts.

Understanding components is essential for developing modular, reusable, maintainable, and scalable mobile applications.

# 🗁 Understanding React Native Components

A React Native component is a JavaScript or TypeScript function that returns React elements describing the interface.

Components can contain:

* UI elements.
* Props.
* State.
* Event handlers.
* Hooks.
* Styling.
* Child components.
* Business logic.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

function Welcome() {
  return (
    <View>
      <Text>Welcome to React Native!</Text>
    </View>
  );
}

export default Welcome;
```

**Component rendering flow:**

```mermaid
flowchart TD
    A["Application"] --> B["Parent Component"]
    B --> C["Child Component"]
    C --> D["React Elements"]
    D --> E["React Native Renderer"]
    E --> F["Native UI"]
```

# 🗁 Types of React Native Components

React Native components can be categorized according to their purpose and implementation.

| Category | Description | Examples |
|---|---|---|
| Core Components | Built-in interface components | `View`, `Text`, `Image` |
| Custom Components | Developer-created reusable components | `Header`, `ProductCard` |
| Layout Components | Organize interface structure | `View`, `ScrollView` |
| Input Components | Accept user input | `TextInput` |
| List Components | Display collections of data | `FlatList`, `SectionList` |
| Interaction Components | Handle user interactions | `Pressable`, `Button` |
| Modal Components | Display temporary interface layers | `Modal` |
| Platform Components | Provide platform-specific functionality | Platform-specific implementations |

# 🗁 Functional Components

Functional components are the standard way to create React Native components.

They are JavaScript or TypeScript functions that return JSX.

**Basic example:**

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

function HomeScreen() {
  return (
    <View>
      <Text>Home Screen</Text>
    </View>
  );
}

export default HomeScreen;
```

**Arrow function component:**

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

const ProfileScreen = () => {
  return (
    <View>
      <Text>Profile Screen</Text>
    </View>
  );
};

export default ProfileScreen;
```

Both approaches are valid. Choose a consistent style across the project.

# 🗁 Core React Native Components

React Native provides built-in components for common mobile interface requirements.

**Important core components:**

| Component | Purpose |
|---|---|
| `View` | General-purpose container |
| `Text` | Displays text |
| `Image` | Displays images |
| `TextInput` | Accepts text input |
| `ScrollView` | Provides scrolling content |
| `FlatList` | Efficiently renders lists |
| `SectionList` | Renders grouped lists |
| `Pressable` | Handles press interactions |
| `Button` | Provides a basic button |
| `Switch` | Provides an on/off control |
| `ActivityIndicator` | Displays a loading indicator |
| `Modal` | Displays modal content |
| `KeyboardAvoidingView` | Adjusts layout around the keyboard |
| `StatusBar` | Controls status bar appearance |
| `RefreshControl` | Provides pull-to-refresh functionality |

# 🗁 View Component

`View` is a fundamental container component used to organize and group other components.

It is commonly used for:

* Screen layouts.
* Component containers.
* Flexbox layouts.
* Background styling.
* Grouping interface elements.
* Creating nested UI structures.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

function UserCard() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>
        User Information
      </Text>

      <Text>
        Name: Muhammad
      </Text>

      <Text>
        Role: Developer
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 20,
    backgroundColor: '#f3f4f6',
    borderRadius: 12
  },

  title: {
    fontSize: 20,
    fontWeight: 'bold',
    marginBottom: 12
  }
});

export default UserCard;
```

# 🗁 Text Component

`Text` displays textual content.

Unlike HTML, React Native requires text content to be placed inside a `Text` component.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

function TextExample() {
  return (
    <View>
      <Text>
        React Native Fundamentals
      </Text>

      <Text>
        Learn mobile application development.
      </Text>
    </View>
  );
}

export default TextExample;
```

**Nested text:**

Text components can be nested to apply different styles to portions of a sentence.

```tsx
import React from 'react';

import {
  Text,
  StyleSheet
} from 'react-native';

function StyledText() {
  return (
    <Text style={styles.normal}>
      Welcome to{' '}
      <Text style={styles.highlight}>
        React Native
      </Text>
    </Text>
  );
}

const styles = StyleSheet.create({
  normal: {
    fontSize: 18
  },

  highlight: {
    color: '#2563eb',
    fontWeight: 'bold'
  }
});

export default StyledText;
```

# 🗁 Image Component

`Image` displays local and remote images.

**Local image:**

```tsx
import React from 'react';

import {
  View,
  Image
} from 'react-native';

function LocalImage() {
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

export default LocalImage;
```

**Remote image:**

```tsx
import React from 'react';

import {
  Image,
  StyleSheet
} from 'react-native';

function RemoteImage() {
  return (
    <Image
      source={{
        uri: 'https://example.com/profile.png'
      }}
      style={styles.image}
    />
  );
}

const styles = StyleSheet.create({
  image: {
    width: 150,
    height: 150,
    borderRadius: 75
  }
});

export default RemoteImage;
```

**Important image properties:**

| Property | Purpose |
|---|---|
| `source` | Defines the image source |
| `style` | Applies image dimensions and styling |
| `resizeMode` | Controls image scaling and cropping |
| `onLoad` | Called when an image loads |
| `onError` | Called when image loading fails |
| `accessibilityLabel` | Provides an accessible image description |

# 🗁 TextInput Component

`TextInput` allows users to enter text.

Common use cases include:

* Login forms.
* Search fields.
* Registration forms.
* Message inputs.
* Profile editing.
* Data entry.

**Example:**

```tsx
import React, { useState } from 'react';

import {
  View,
  Text,
  TextInput,
  StyleSheet
} from 'react-native';

function NameInput() {
  const [name, setName] = useState('');

  return (
    <View style={styles.container}>
      <Text>Name</Text>

      <TextInput
        style={styles.input}
        placeholder="Enter your name"
        value={name}
        onChangeText={setName}
      />

      <Text>
        Your name: {name}
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 20
  },

  input: {
    borderWidth: 1,
    borderColor: '#d1d5db',
    padding: 12,
    borderRadius: 8,
    marginVertical: 10
  }
});

export default NameInput;
```

**Important TextInput properties:**

| Property | Purpose |
|---|---|
| `value` | Controls the input value |
| `defaultValue` | Sets the initial uncontrolled value |
| `placeholder` | Displays hint text |
| `onChangeText` | Handles text changes |
| `secureTextEntry` | Hides sensitive text |
| `keyboardType` | Selects the keyboard type |
| `autoCapitalize` | Controls automatic capitalization |
| `multiline` | Enables multiline input |
| `maxLength` | Limits input length |
| `editable` | Controls whether the field can be edited |
| `onSubmitEditing` | Handles keyboard submission |

# 🗁 Pressable Component

`Pressable` is a flexible component for handling press interactions.

It supports press lifecycle events and dynamic styling based on interaction state.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text,
  Pressable,
  StyleSheet
} from 'react-native';

function CustomButton() {
  return (
    <View style={styles.container}>
      <Pressable
        onPress={() => console.log('Pressed')}
        style={({ pressed }) => [
          styles.button,
          pressed && styles.pressed
        ]}
      >
        <Text style={styles.text}>
          Submit
        </Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 20
  },

  button: {
    backgroundColor: '#2563eb',
    padding: 14,
    borderRadius: 8
  },

  pressed: {
    opacity: 0.7
  },

  text: {
    color: '#ffffff',
    textAlign: 'center',
    fontWeight: 'bold'
  }
});

export default CustomButton;
```

**Important Pressable events:**

| Event | Purpose |
|---|---|
| `onPress` | Handles a completed press |
| `onPressIn` | Called when a press begins |
| `onPressOut` | Called when a press ends |
| `onLongPress` | Handles a long press |
| `disabled` | Disables interaction |

# 🗁 Button Component

`Button` provides a basic platform-rendered button.

It is useful for simple interactions but offers fewer styling options than `Pressable`.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Button,
  Alert
} from 'react-native';

function ButtonExample() {
  return (
    <View>
      <Button
        title="Show Message"
        onPress={() => Alert.alert('Hello!')}
      />
    </View>
  );
}

export default ButtonExample;
```

Use `Pressable` when custom layouts, detailed styling, or complex interaction behavior are required.

# 🗁 ScrollView Component

`ScrollView` provides a scrollable container for content.

It renders its children as part of a scrollable content area.

Common use cases:

* Long forms.
* Settings screens.
* Article content.
* Profile pages.
* Static content sections.

**Example:**

```tsx
import React from 'react';

import {
  ScrollView,
  Text,
  StyleSheet
} from 'react-native';

function ArticleScreen() {
  return (
    <ScrollView contentContainerStyle={styles.container}>
      <Text style={styles.title}>
        React Native
      </Text>

      <Text>
        React Native enables cross-platform mobile
        application development.
      </Text>

      <Text>
        Developers can create reusable components
        using JavaScript and TypeScript.
      </Text>

      <Text>
        Applications can access native platform
        functionality.
      </Text>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 20,
    gap: 16
  },

  title: {
    fontSize: 24,
    fontWeight: 'bold'
  }
});

export default ArticleScreen;
```

**Important properties:**

| Property | Purpose |
|---|---|
| `horizontal` | Enables horizontal scrolling |
| `contentContainerStyle` | Styles the content container |
| `showsVerticalScrollIndicator` | Controls vertical scrollbar visibility |
| `showsHorizontalScrollIndicator` | Controls horizontal scrollbar visibility |
| `refreshControl` | Adds pull-to-refresh functionality |
| `keyboardShouldPersistTaps` | Controls keyboard behavior when tapping content |
| `onScroll` | Handles scrolling events |

For very large datasets, prefer `FlatList` or `SectionList`.

# 🗁 FlatList Component

`FlatList` efficiently renders a list of data.

It supports virtualization, which allows the application to render only the items needed for the visible area and nearby content.

**Example:**

```tsx
import React from 'react';

import {
  FlatList,
  Text,
  View,
  StyleSheet
} from 'react-native';

const users = [
  { id: '1', name: 'Muhammad' },
  { id: '2', name: 'Rahim' },
  { id: '3', name: 'Karim' },
  { id: '4', name: 'Hasan' }
];

function UserList() {
  return (
    <FlatList
      data={users}
      keyExtractor={item => item.id}
      renderItem={({ item }) => (
        <View style={styles.item}>
          <Text>{item.name}</Text>
        </View>
      )}
    />
  );
}

const styles = StyleSheet.create({
  item: {
    padding: 16,
    borderBottomWidth: 1,
    borderBottomColor: '#e5e7eb'
  }
});

export default UserList;
```

**Important FlatList properties:**

| Property | Purpose |
|---|---|
| `data` | Supplies list data |
| `renderItem` | Defines how each item is rendered |
| `keyExtractor` | Provides stable item keys |
| `ListHeaderComponent` | Displays a list header |
| `ListFooterComponent` | Displays a list footer |
| `ItemSeparatorComponent` | Displays separators between items |
| `ListEmptyComponent` | Displays content when the list is empty |
| `onEndReached` | Detects when the user approaches the list end |
| `refreshing` | Controls refresh indicator state |
| `onRefresh` | Handles pull-to-refresh events |
| `numColumns` | Displays items in multiple columns |
| `extraData` | Signals changes in external rendering dependencies |

**Important:** Use stable keys for list items. Avoid using array indexes as keys when the list can be reordered, inserted into, or filtered.

# 🗁 SectionList Component

`SectionList` displays grouped data with section headers.

It is useful for:

* Contacts.
* Grouped settings.
* Categorized products.
* Alphabetical directories.
* Grouped notifications.

**Example:**

```tsx
import React from 'react';

import {
  SectionList,
  Text,
  View,
  StyleSheet
} from 'react-native';

const sections = [
  {
    title: 'Developers',
    data: ['Muhammad', 'Rahim']
  },
  {
    title: 'Designers',
    data: ['Karim', 'Hasan']
  }
];

function TeamList() {
  return (
    <SectionList
      sections={sections}
      keyExtractor={(item, index) => `${item}-${index}`}
      renderSectionHeader={({ section }) => (
        <Text style={styles.header}>
          {section.title}
        </Text>
      )}
      renderItem={({ item }) => (
        <View style={styles.item}>
          <Text>{item}</Text>
        </View>
      )}
    />
  );
}

const styles = StyleSheet.create({
  header: {
    fontSize: 18,
    fontWeight: 'bold',
    padding: 12,
    backgroundColor: '#e5e7eb'
  },

  item: {
    padding: 12
  }
});

export default TeamList;
```

# 🗁 Switch Component

`Switch` provides a binary on/off control.

It is commonly used for:

* Notifications.
* Dark mode.
* Privacy settings.
* Application preferences.
* Feature toggles.

**Example:**

```tsx
import React, { useState } from 'react';

import {
  View,
  Text,
  Switch
} from 'react-native';

function NotificationSetting() {
  const [enabled, setEnabled] = useState(false);

  return (
    <View>
      <Text>
        Notifications: {enabled ? 'Enabled' : 'Disabled'}
      </Text>

      <Switch
        value={enabled}
        onValueChange={setEnabled}
      />
    </View>
  );
}

export default NotificationSetting;
```

# 🗁 ActivityIndicator Component

`ActivityIndicator` displays a loading indicator.

It is useful when the application performs asynchronous operations.

**Example:**

```tsx
import React from 'react';

import {
  View,
  ActivityIndicator,
  Text
} from 'react-native';

function LoadingScreen() {
  return (
    <View>
      <ActivityIndicator
        size="large"
        color="#2563eb"
      />

      <Text>
        Loading...
      </Text>
    </View>
  );
}

export default LoadingScreen;
```

**Important properties:**

| Property | Purpose |
|---|---|
| `animating` | Controls indicator animation |
| `color` | Sets indicator color |
| `size` | Controls indicator size |
| `hidesWhenStopped` | Controls visibility when stopped on supported platforms |

# 🗁 Modal Component

`Modal` displays content above the current application interface.

Common use cases:

* Confirmation dialogs.
* Login forms.
* Image previews.
* Custom alerts.
* Temporary application workflows.

**Example:**

```tsx
import React, { useState } from 'react';

import {
  View,
  Text,
  Modal,
  Button
} from 'react-native';

function ConfirmationModal() {
  const [visible, setVisible] = useState(false);

  return (
    <View>
      <Button
        title="Open Modal"
        onPress={() => setVisible(true)}
      />

      <Modal
        visible={visible}
        transparent
        animationType="fade"
        onRequestClose={() => setVisible(false)}
      >
        <View
          style={{
            flex: 1,
            justifyContent: 'center',
            alignItems: 'center',
            backgroundColor: '#00000066'
          }}
        >
          <View
            style={{
              backgroundColor: '#ffffff',
              padding: 24,
              borderRadius: 12
            }}
          >
            <Text>
              Are you sure?
            </Text>

            <Button
              title="Close"
              onPress={() => setVisible(false)}
            />
          </View>
        </View>
      </Modal>
    </View>
  );
}

export default ConfirmationModal;
```

# 🗁 KeyboardAvoidingView Component

`KeyboardAvoidingView` helps prevent the software keyboard from covering input fields.

It is useful for login screens, registration forms, and other input-heavy interfaces.

**Example:**

```tsx
import React from 'react';

import {
  KeyboardAvoidingView,
  Platform,
  TextInput,
  View,
  StyleSheet
} from 'react-native';

function LoginForm() {
  return (
    <KeyboardAvoidingView
      style={styles.container}
      behavior={Platform.OS === 'ios' ? 'padding' : undefined}
    >
      <View>
        <TextInput
          placeholder="Email"
          keyboardType="email-address"
        />

        <TextInput
          placeholder="Password"
          secureTextEntry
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
  }
});

export default LoginForm;
```

Keyboard behavior may require additional configuration depending on the operating system and native window settings.

# 🗁 Component Composition

Component composition means building complex interfaces by combining smaller components.

Instead of creating one large component, developers divide the interface into reusable parts.

**Example structure:**

```mermaid
flowchart TD
    A["ProductScreen"] --> B["ScreenHeader"]
    A --> C["ProductDetails"]
    A --> D["ProductActions"]
    C --> E["ProductImage"]
    C --> F["ProductTitle"]
    C --> G["ProductPrice"]
    D --> H["AddToCartButton"]
    D --> I["WishlistButton"]
```

**Example implementation:**

```tsx
import React from 'react';

import {
  View,
  Text,
  Image,
  Pressable,
  StyleSheet
} from 'react-native';

function ProductImage() {
  return (
    <Image
      source={{
        uri: 'https://example.com/product.png'
      }}
      style={styles.image}
    />
  );
}

function ProductDetails() {
  return (
    <View>
      <Text style={styles.title}>
        Wireless Headphones
      </Text>

      <Text style={styles.price}>
        $49.99
      </Text>
    </View>
  );
}

function ProductActions() {
  return (
    <Pressable style={styles.button}>
      <Text style={styles.buttonText}>
        Add to Cart
      </Text>
    </Pressable>
  );
}

function ProductScreen() {
  return (
    <View style={styles.container}>
      <ProductImage />
      <ProductDetails />
      <ProductActions />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 20,
    gap: 16
  },

  image: {
    width: '100%',
    height: 200
  },

  title: {
    fontSize: 22,
    fontWeight: 'bold'
  },

  price: {
    fontSize: 18,
    color: '#16a34a'
  },

  button: {
    padding: 14,
    backgroundColor: '#2563eb',
    borderRadius: 8
  },

  buttonText: {
    color: '#ffffff',
    textAlign: 'center'
  }
});

export default ProductScreen;
```

# 🗁 Props and Component Reusability

Props allow a parent component to pass data and configuration to a child component.

They make components reusable across different screens and application features.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

type UserCardProps = {
  name: string;
  role: string;
};

function UserCard({
  name,
  role
}: UserCardProps) {
  return (
    <View>
      <Text>{name}</Text>
      <Text>{role}</Text>
    </View>
  );
}

function TeamScreen() {
  return (
    <View>
      <UserCard
        name="Muhammad"
        role="Software Engineer"
      />

      <UserCard
        name="Rahim"
        role="UI Designer"
      />
    </View>
  );
}

export default TeamScreen;
```

**Benefits of reusable components:**

* Reduced code duplication.
* Consistent user interfaces.
* Easier maintenance.
* Better testability.
* Improved separation of concerns.
* Faster feature development.

# 🗁 Children Props

The `children` prop allows a component to receive nested elements from its parent.

It is useful for creating reusable layout components and wrappers.

**Example:**

```tsx
import React, { ReactNode } from 'react';

import {
  View,
  StyleSheet
} from 'react-native';

type CardProps = {
  children: ReactNode;
};

function Card({ children }: CardProps) {
  return (
    <View style={styles.card}>
      {children}
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: 20,
    backgroundColor: '#f3f4f6',
    borderRadius: 12
  }
});

export default Card;
```

**Usage:**

```tsx
import React from 'react';

import {
  Text
} from 'react-native';

import Card from './Card';

function Profile() {
  return (
    <Card>
      <Text>
        Muhammad
      </Text>

      <Text>
        Software Engineer
      </Text>
    </Card>
  );
}

export default Profile;
```

# 🗁 Component State

Components can manage internal data using React state.

State changes trigger React rendering so the interface can reflect updated values.

**Example:**

```tsx
import React, { useState } from 'react';

import {
  View,
  Text,
  Pressable
} from 'react-native';

function ToggleMessage() {
  const [visible, setVisible] = useState(false);

  return (
    <View>
      <Pressable
        onPress={() => setVisible(value => !value)}
      >
        <Text>
          Toggle Message
        </Text>
      </Pressable>

      {visible && (
        <Text>
          Welcome to React Native!
        </Text>
      )}
    </View>
  );
}

export default ToggleMessage;
```

# 🗁 Conditional Rendering

Conditional rendering displays different UI elements depending on application data or state.

**Using a ternary operator:**

```tsx
function AuthStatus({ loggedIn }: { loggedIn: boolean }) {
  return (
    <Text>
      {loggedIn ? 'Welcome Back' : 'Please Login'}
    </Text>
  );
}
```

**Using logical AND:**

```tsx
function Notification({
  unreadCount
}: {
  unreadCount: number;
}) {
  return (
    <View>
      {unreadCount > 0 && (
        <Text>
          You have {unreadCount} unread messages.
        </Text>
      )}
    </View>
  );
}
```

**Using early returns:**

```tsx
function UserProfile({
  user
}: {
  user: { name: string } | null;
}) {
  if (!user) {
    return (
      <Text>
        User not found
      </Text>
    );
  }

  return (
    <Text>
      {user.name}
    </Text>
  );
}
```

# 🗁 Component Lifecycle and Hooks

Functional components use hooks to manage state and synchronize with external systems.

Important hooks include:

| Hook | Purpose |
|---|---|
| `useState` | Manages component state |
| `useEffect` | Synchronizes with external systems |
| `useRef` | Stores mutable references |
| `useMemo` | Caches calculated values |
| `useCallback` | Caches function references |
| `useContext` | Reads context values |
| `useReducer` | Manages state transitions |

**Example using useEffect:**

```tsx
import React, { useEffect, useState } from 'react';

import {
  View,
  Text
} from 'react-native';

function UserStatus() {
  const [status, setStatus] = useState('Loading');

  useEffect(() => {
    const timer = setTimeout(() => {
      setStatus('Online');
    }, 1000);

    return () => clearTimeout(timer);
  }, []);

  return (
    <View>
      <Text>
        Status: {status}
      </Text>
    </View>
  );
}

export default UserStatus;
```

The cleanup function prevents the timer from remaining active after the component is removed.

# 🗁 Custom Components

Custom components are components created by developers to satisfy application-specific requirements.

Examples include:

* Search bars.
* Product cards.
* Navigation headers.
* Profile cards.
* Custom buttons.
* Form fields.
* Loading overlays.
* Empty-state views.

**Example custom search component:**

```tsx
import React from 'react';

import {
  View,
  TextInput,
  StyleSheet
} from 'react-native';

type SearchBarProps = {
  value: string;
  onChangeText: (text: string) => void;
};

function SearchBar({
  value,
  onChangeText
}: SearchBarProps) {
  return (
    <View style={styles.container}>
      <TextInput
        placeholder="Search..."
        value={value}
        onChangeText={onChangeText}
        style={styles.input}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    borderWidth: 1,
    borderColor: '#d1d5db',
    borderRadius: 10,
    paddingHorizontal: 12
  },

  input: {
    height: 44
  }
});

export default SearchBar;
```

# 🗁 Controlled and Uncontrolled Components

Input components can be controlled or uncontrolled.

**Controlled component:**

A controlled component receives its current value from React state.

```tsx
import React, { useState } from 'react';

import {
  TextInput
} from 'react-native';

function ControlledInput() {
  const [email, setEmail] = useState('');

  return (
    <TextInput
      value={email}
      onChangeText={setEmail}
      placeholder="Email address"
    />
  );
}
```

**Uncontrolled component:**

An uncontrolled component manages its input value internally. Its initial value can be set using `defaultValue`.

```tsx
import React from 'react';

import {
  TextInput
} from 'react-native';

function UncontrolledInput() {
  return (
    <TextInput
      defaultValue="Initial value"
      placeholder="Enter text"
    />
  );
}
```

**Comparison:**

| Feature | Controlled | Uncontrolled |
|---|---|---|
| Value Management | React state | Component internal state |
| Current Value | Available through state | Usually accessed through a ref when needed |
| Validation | Easy to perform during updates | Requires additional handling |
| Predictability | Explicit | Less centralized |
| Common Usage | Forms and interactive inputs | Simple input scenarios |

# 🗁 Component Re-rendering

React re-renders components when relevant state, props, or consumed context values change.

Re-rendering is part of React's normal update process.

**Common causes:**

* State updates.
* Parent component re-rendering.
* Changed props.
* Changed context values.

**Example:**

```tsx
import React, { useState } from 'react';

import {
  View,
  Text,
  Button
} from 'react-native';

function Counter() {
  const [count, setCount] = useState(0);

  console.log('Counter rendered');

  return (
    <View>
      <Text>
        Count: {count}
      </Text>

      <Button
        title="Increase"
        onPress={() => setCount(value => value + 1)}
      />
    </View>
  );
}

export default Counter;
```

Every update that changes the state value causes React to render the component again.

# 🗁 Component Optimization

Component optimization helps reduce unnecessary work and improve application responsiveness.

**React.memo:**

`React.memo` can prevent a component from re-rendering when its props remain unchanged according to its comparison behavior.

```tsx
import React from 'react';

import {
  Text
} from 'react-native';

type UserNameProps = {
  name: string;
};

const UserName = React.memo(function UserName({
  name
}: UserNameProps) {
  return (
    <Text>
      {name}
    </Text>
  );
});

export default UserName;
```

**useMemo:**

`useMemo` caches the result of a calculation between renders when its dependencies have not changed.

```tsx
import React, { useMemo } from 'react';

function ProductSummary({
  products
}: {
  products: { price: number }[];
}) {
  const total = useMemo(() => {
    return products.reduce(
      (sum, product) => sum + product.price,
      0
    );
  }, [products]);

  return (
    <Text>
      Total: {total}
    </Text>
  );
}
```

**useCallback:**

`useCallback` caches a function reference between renders when its dependencies have not changed.

```tsx
import React, { useCallback, useState } from 'react';

import {
  View,
  Button,
  Text
} from 'react-native';

function Counter() {
  const [count, setCount] = useState(0);

  const increment = useCallback(() => {
    setCount(value => value + 1);
  }, []);

  return (
    <View>
      <Text>{count}</Text>

      <Button
        title="Increase"
        onPress={increment}
      />
    </View>
  );
}

export default Counter;
```

**Optimization guidelines:**

* Avoid unnecessary state updates.
* Keep component responsibilities focused.
* Use stable list keys.
* Avoid expensive calculations during every render.
* Use memoization when profiling identifies a meaningful benefit.
* Avoid unnecessary context updates.
* Optimize large lists.
* Avoid premature optimization.

# 🗁 Component Naming Conventions

Use consistent naming conventions for component files and identifiers.

**Recommended conventions:**

| Element | Convention | Example |
|---|---|---|
| Component Files | PascalCase | `UserCard.tsx` |
| Component Names | PascalCase | `UserCard` |
| Hooks | camelCase with `use` prefix | `useAuth.ts` |
| Utility Files | camelCase | `formatDate.ts` |
| Constants | UPPER_SNAKE_CASE for constant identifiers | `API_BASE_URL` |
| Props Types | PascalCase with descriptive suffix | `UserCardProps` |

**Recommended component structure:**

```text
components/
├── common/
│   ├── AppButton/
│   │   ├── AppButton.tsx
│   │   └── index.ts
│   │
│   └── AppInput/
│       ├── AppInput.tsx
│       └── index.ts
│
└── user/
    └── UserCard/
        ├── UserCard.tsx
        └── index.ts
```

For smaller projects, a separate directory for every component may be unnecessary.

# 🗁 Accessibility in Components

Accessibility ensures that application components can be used by people with different abilities and assistive technologies.

React Native provides accessibility-related properties for many core components.

**Important properties:**

| Property | Purpose |
|---|---|
| `accessible` | Marks an element as an accessibility element |
| `accessibilityLabel` | Provides a descriptive accessible name |
| `accessibilityHint` | Explains the result of an interaction |
| `accessibilityRole` | Identifies the semantic role |
| `accessibilityState` | Describes the current state |
| `accessibilityValue` | Exposes a value for assistive technologies |
| `accessibilityActions` | Defines supported accessibility actions |

**Example:**

```tsx
import React from 'react';

import {
  Pressable,
  Text
} from 'react-native';

function SaveButton() {
  return (
    <Pressable
      accessible
      accessibilityRole="button"
      accessibilityLabel="Save changes"
      accessibilityHint="Saves your updated profile"
      onPress={() => console.log('Saved')}
    >
      <Text>
        Save
      </Text>
    </Pressable>
  );
}

export default SaveButton;
```

**Accessibility best practices:**

* Provide meaningful accessibility labels.
* Use appropriate accessibility roles.
* Ensure interactive elements are reachable.
* Support sufficient color contrast.
* Do not communicate information through color alone.
* Provide meaningful feedback for actions.
* Test with platform screen readers.

# 🗁 Platform-Specific Components

Some interface elements require different behavior or implementation on Android and iOS.

React Native provides the `Platform` module for identifying the current platform.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text,
  Platform
} from 'react-native';

function PlatformMessage() {
  return (
    <View>
      {Platform.OS === 'ios' ? (
        <Text>
          Running on iOS
        </Text>
      ) : (
        <Text>
          Running on Android
        </Text>
      )}
    </View>
  );
}

export default PlatformMessage;
```

**Platform-specific files:**

```text
components/
├── DatePicker.tsx
├── DatePicker.android.tsx
└── DatePicker.ios.tsx
```

Platform-specific file resolution allows the bundler to select the appropriate implementation.

# 🗁 Component Testing

Components should be tested to verify their rendering and interactions.

React Native Testing Library is commonly used for component testing.

**Example test:**

```tsx
import React from 'react';

import {
  render,
  screen,
  fireEvent
} from '@testing-library/react-native';

import Counter from '../Counter';

describe('Counter', () => {
  it('increments the counter', () => {
    render(<Counter />);

    fireEvent.press(
      screen.getByText('Increase')
    );

    expect(
      screen.getByText('1')
    ).toBeTruthy();
  });
});
```

This example assumes the Counter component displays the button label `Increase` and renders the numeric count.

**Testing considerations:**

* Verify initial component rendering.
* Test user interactions.
* Test conditional rendering.
* Test input behavior.
* Test loading and error states.
* Verify accessibility properties.
* Mock external dependencies when appropriate.

# 🗁 Common Component Development Mistakes

**Using View for text without Text**

Incorrect:

```tsx
<View>
  Hello World
</View>
```

Correct:

```tsx
<View>
  <Text>
    Hello World
  </Text>
</View>
```

**Mutating props**

Props should be treated as read-only inputs.

Instead of modifying a prop, pass updated data through the appropriate parent state or callback.

**Using array indexes as unstable keys**

Avoid index keys when list items can change order or be inserted or removed.

Prefer stable identifiers:

```tsx
keyExtractor={item => item.id}
```

**Creating unnecessarily large components**

Break complex interfaces into smaller components with clear responsibilities.

**Using ScrollView for very large datasets**

Use `FlatList` or `SectionList` when displaying large collections.

**Calling hooks conditionally**

Incorrect:

```tsx
if (enabled) {
  const [value, setValue] = useState('');
}
```

Correct:

```tsx
const [value, setValue] = useState('');

if (!enabled) {
  return null;
}
```

Hooks must be called at the top level of a function component or custom hook.

# 🗁 Best Practices

* Prefer functional components.
* Use TypeScript for explicit component contracts.
* Create reusable components for repeated interface patterns.
* Keep components focused on a single responsibility.
* Pass data through props.
* Use state only when data needs to change over time.
* Use `children` for flexible composition.
* Keep API calls outside presentation components where practical.
* Use controlled inputs for forms requiring centralized state.
* Use `FlatList` for large datasets.
* Provide stable keys for list items.
* Apply accessibility properties to interactive elements.
* Use platform-specific implementations only when necessary.
* Optimize components based on profiling evidence.
* Test important component behavior.
* Follow consistent naming and file organization.

# 🗁 Practical Exercises

**Exercise 1: Create a Reusable Button**

Requirements:

* Create a custom button component.
* Accept a title through props.
* Accept an `onPress` callback.
* Support a disabled state.
* Apply custom styling.

**Exercise 2: Build a Profile Card**

Requirements:

* Display a profile image.
* Display a name and job title.
* Use props to pass user information.
* Create reusable styling.

**Exercise 3: Build a Search Input**

Requirements:

* Use `TextInput`.
* Manage its value using `useState`.
* Display the entered text.
* Add a clear-input action.

**Exercise 4: Build a Product List**

Requirements:

* Create product data.
* Display products using `FlatList`.
* Create a reusable ProductCard component.
* Use stable product identifiers.

**Exercise 5: Build a Settings Screen**

Requirements:

* Create multiple settings rows.
* Use `Switch` for preferences.
* Use reusable setting components.
* Maintain individual setting states.

**Exercise 6: Build a Modal Dialog**

Requirements:

* Open a modal using a button.
* Display a confirmation message.
* Add confirm and cancel actions.
* Close the modal after interaction.

**Exercise 7: Component Composition**

Build a product details screen using separate components for:

* Header.
* Product image.
* Product information.
* Price.
* Add-to-cart button.
* Wishlist button.

# 🗁 Official Documentation and Resources

* [React Native Components and APIs](https://reactnative.dev/docs/components-and-apis)
* [React Native Core Components](https://reactnative.dev/docs/components-and-apis)
* [React Native View](https://reactnative.dev/docs/view)
* [React Native Text](https://reactnative.dev/docs/text)
* [React Native Image](https://reactnative.dev/docs/image)
* [React Native TextInput](https://reactnative.dev/docs/textinput)
* [React Native Pressable](https://reactnative.dev/docs/pressable)
* [React Native FlatList](https://reactnative.dev/docs/flatlist)
* [React Native SectionList](https://reactnative.dev/docs/sectionlist)
* [React Hooks](https://react.dev/reference/react)
* [React Native Testing Library](https://callstack.github.io/react-native-testing-library/)

# 🗁 Key Takeaways

* Components are the fundamental building blocks of React Native applications.
* Functional components are the standard approach to component development.
* Core components provide common mobile interface functionality.
* Props allow components to receive data and configuration.
* State manages data that changes over time.
* Component composition enables complex interfaces to be built from smaller elements.
* Custom hooks help reuse stateful logic.
* Conditional rendering creates dynamic interfaces.
* `FlatList` and `SectionList` efficiently display collections.
* `Pressable` provides flexible interaction handling.
* Accessibility properties improve usability.
* Component optimization should be based on actual performance needs.
* Reusable, focused components improve application maintainability and scalability.
