# React Native Testing

Testing is an essential part of React Native development. It helps verify application functionality, detect defects, prevent regressions, and maintain code quality as an application evolves.

React Native applications combine JavaScript or TypeScript code with native Android and iOS functionality. Therefore, a comprehensive testing strategy should cover individual functions, components, application workflows, and platform-specific behavior.

# 🗁 Why Testing Matters

Testing helps development teams:

* Detect bugs before production.
* Verify application requirements.
* Prevent regressions when modifying existing code.
* Validate component behavior.
* Verify API integrations.
* Test navigation and user interactions.
* Improve application reliability.
* Maintain consistent behavior across platforms.
* Support safer refactoring.
* Increase confidence during releases.

# 🗁 Testing Pyramid

The testing pyramid describes different testing levels and their relative scope.

```mermaid
flowchart TD
    A["End-to-End Tests"] --> B["Integration Tests"]
    B --> C["Unit Tests"]
    C --> D["Application Source Code"]
```

| Testing Level | Purpose | Typical Tools |
|---|---|---|
| Unit Testing | Test individual functions and modules | Jest |
| Component Testing | Test React components and interactions | React Native Testing Library |
| Integration Testing | Test interactions between application modules | Jest, Testing Library |
| End-to-End Testing | Test complete application workflows | Maestro, Detox |

A balanced test suite generally contains many focused unit and component tests, fewer integration tests, and a smaller number of comprehensive end-to-end tests.

# 🗁 Types of React Native Testing

**Unit testing**

Tests individual functions, utilities, hooks, and modules independently.

**Component testing**

Tests React components by rendering them and interacting with their visible interface.

**Integration testing**

Tests how multiple application modules work together.

**End-to-end testing**

Tests complete user workflows on an actual device or simulator.

**Snapshot testing**

Compares rendered component output against a previously stored snapshot.

**Visual regression testing**

Detects unintended changes in application appearance.

**Performance testing**

Measures application responsiveness, rendering performance, and resource consumption.

# 🗁 Testing Tools and Frameworks

Important testing tools in the React Native ecosystem include:

| Tool | Purpose |
|---|---|
| Jest | JavaScript and TypeScript testing framework |
| React Native Testing Library | Component and interaction testing |
| Jest Native | Additional DOM-style matchers for React Native Testing Library |
| Detox | End-to-end testing framework |
| Maestro | Mobile UI automation |
| React Native DevTools | Debugging and inspection |
| Flipper | Historically used for React Native debugging and inspection |
| ESLint | Static code analysis |
| TypeScript | Compile-time type checking |

Tool compatibility depends on the React Native version and project architecture.

# 🗁 Jest Fundamentals

Jest is a JavaScript testing framework commonly used in React Native projects.

It provides:

* Test execution.
* Assertions.
* Mock functions.
* Module mocking.
* Code coverage.
* Setup and teardown hooks.
* Snapshot testing.

Install Jest and its React Native preset when they are not already included in the project:

```bash
npm install --save-dev jest
```

Configure Jest in `package.json`:

```json
{
  "scripts": {
    "test": "jest"
  },
  "jest": {
    "preset": "react-native"
  }
}
```

The React Native template or framework may already provide a compatible Jest configuration. Avoid duplicating existing configuration.

# 🗁 Writing Your First Test

Create a utility function:

`src/utils/sum.ts`

```typescript
export function sum(
  a: number,
  b: number
): number {
  return a + b;
}
```

Create a test file:

`src/utils/sum.test.ts`

```typescript
import { sum } from './sum';

describe('sum', () => {
  it('adds two numbers', () => {
    expect(sum(2, 3)).toBe(5);
  });

  it('supports negative numbers', () => {
    expect(sum(-2, 3)).toBe(1);
  });

  it('returns zero when both inputs are zero', () => {
    expect(sum(0, 0)).toBe(0);
  });
});
```

Run the test:

```bash
npm test
```

# 🗁 Jest Test Structure

A Jest test commonly contains three parts:

1. Arrange: Prepare the required inputs and dependencies.
2. Act: Execute the function or interaction.
3. Assert: Verify the expected result.

This pattern is commonly called AAA.

```typescript
test('calculates the total price', () => {
  // Arrange
  const price = 100;
  const quantity = 3;

  // Act
  const total = price * quantity;

  // Assert
  expect(total).toBe(300);
});
```

# 🗁 Jest Matchers

Matchers verify whether a value meets an expected condition.

Common matchers:

```typescript
expect(value).toBe(10);

expect(value).toEqual({
  name: 'React Native'
});

expect(value).toBeTruthy();

expect(value).toBeFalsy();

expect(value).toBeNull();

expect(value).toBeDefined();

expect(array).toContain('Android');

expect(array).toHaveLength(3);

expect(value).toBeGreaterThan(5);

expect(value).toBeLessThan(20);
```

For object and array comparisons, `toEqual()` checks structural equality, while `toBe()` checks identity or primitive equality.

# 🗁 Testing Asynchronous Functions

React Native applications frequently use asynchronous operations.

Examples include:

* API requests.
* Database queries.
* File operations.
* Secure storage.
* Authentication.
* Background operations.

Jest supports asynchronous tests through `async` and `await`.

```typescript
async function getUserName() {
  return 'Muhammad';
}

test('returns a username', async () => {
  const result = await getUserName();

  expect(result).toBe('Muhammad');
});
```

For rejected promises:

```typescript
async function fetchData() {
  throw new Error('Network failure');
}

test('handles rejected promises', async () => {
  await expect(fetchData()).rejects.toThrow(
    'Network failure'
  );
});
```

# 🗁 Testing React Native Components

React Native Testing Library helps test components through their rendered interface.

Install:

```bash
npm install --save-dev \
  @testing-library/react-native \
  @testing-library/jest-native
```

Use versions compatible with the installed React Native Testing Library and Jest configuration. In newer versions, many commonly used matchers are already included or provided through the library's recommended setup.

Create a component:

`src/components/Greeting.tsx`

```tsx
import { Text } from 'react-native';

type GreetingProps = {
  name: string;
};

export function Greeting({
  name
}: GreetingProps) {
  return (
    <Text>
      Hello, {name}!
    </Text>
  );
}
```

Create its test:

`src/components/Greeting.test.tsx`

```tsx
import {
  render,
  screen
} from '@testing-library/react-native';

import { Greeting } from './Greeting';

describe('Greeting', () => {
  it('displays the provided name', () => {
    render(
      <Greeting name="Muhammad" />
    );

    expect(
      screen.getByText('Hello, Muhammad!')
    ).toBeTruthy();
  });
});
```

# 🗁 Querying Components

React Native Testing Library provides several query methods.

| Query | Purpose |
|---|---|
| `getByText()` | Finds an element by visible text |
| `getByRole()` | Finds an element by accessibility role |
| `getByLabelText()` | Finds an element by accessibility label |
| `getByTestId()` | Finds an element by test identifier |
| `queryByText()` | Returns null when no matching element exists |
| `findByText()` | Waits for an element to appear |
| `getAllByText()` | Finds multiple matching elements |

Prefer queries based on visible text, roles, and accessibility labels.

Use test identifiers when an element cannot be reliably located through user-facing properties.

# 🗁 Testing User Interactions

Components often respond to:

* Button presses.
* Text input.
* Form submissions.
* Switch changes.
* List selections.
* Navigation actions.

Example component:

```tsx
import {
  useState
} from 'react';

import {
  Button,
  Text,
  View
} from 'react-native';

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>Count: {count}</Text>

      <Button
        title="Increment"
        onPress={() => {
          setCount(current => current + 1);
        }}
      />
    </View>
  );
}
```

Test:

```tsx
import {
  fireEvent,
  render,
  screen
} from '@testing-library/react-native';

import { Counter } from './Counter';

test('increments the counter', () => {
  render(<Counter />);

  fireEvent.press(
    screen.getByText('Increment')
  );

  expect(
    screen.getByText('Count: 1')
  ).toBeTruthy();
});
```

# 🗁 Testing Text Inputs

Example component:

```tsx
import {
  useState
} from 'react';

import {
  Text,
  TextInput,
  View
} from 'react-native';

export function UsernameInput() {
  const [username, setUsername] = useState('');

  return (
    <View>
      <TextInput
        placeholder="Enter username"
        value={username}
        onChangeText={setUsername}
      />

      <Text>
        Username: {username}
      </Text>
    </View>
  );
}
```

Test:

```tsx
import {
  fireEvent,
  render,
  screen
} from '@testing-library/react-native';

import { UsernameInput } from './UsernameInput';

test('updates username when text changes', () => {
  render(<UsernameInput />);

  fireEvent.changeText(
    screen.getByPlaceholderText('Enter username'),
    'Muhammad'
  );

  expect(
    screen.getByText('Username: Muhammad')
  ).toBeTruthy();
});
```

# 🗁 Testing Conditional Rendering

Applications frequently display different interfaces depending on application state.

Example:

```tsx
import {
  useState
} from 'react';

import {
  Button,
  Text,
  View
} from 'react-native';

export function LoginStatus() {
  const [loggedIn, setLoggedIn] = useState(false);

  return (
    <View>
      {loggedIn ? (
        <Text>Welcome back!</Text>
      ) : (
        <Text>Please log in</Text>
      )}

      <Button
        title="Log in"
        onPress={() => setLoggedIn(true)}
      />
    </View>
  );
}
```

Test:

```tsx
import {
  fireEvent,
  render,
  screen
} from '@testing-library/react-native';

import { LoginStatus } from './LoginStatus';

test('displays authenticated content', () => {
  render(<LoginStatus />);

  fireEvent.press(
    screen.getByText('Log in')
  );

  expect(
    screen.getByText('Welcome back!')
  ).toBeTruthy();
});
```

# 🗁 Testing React Hooks

Custom hooks encapsulate reusable application logic.

They should be tested independently when their behavior is sufficiently complex.

Example:

`src/hooks/useCounter.ts`

```typescript
import {
  useState
} from 'react';

export function useCounter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount(current => current + 1);
  }

  function decrement() {
    setCount(current => current - 1);
  }

  return {
    count,
    increment,
    decrement
  };
}
```

Test:

```tsx
import {
  act,
  renderHook
} from '@testing-library/react-native';

import { useCounter } from './useCounter';

test('increments counter state', () => {
  const { result } = renderHook(() => useCounter());

  act(() => {
    result.current.increment();
  });

  expect(result.current.count).toBe(1);
});
```

# 🗁 Mocking Dependencies

Mocking replaces a real dependency with a controlled implementation.

It is useful for testing code that depends on:

* APIs.
* Databases.
* Secure storage.
* File systems.
* Native modules.
* External services.

Example:

```typescript
import { getUser } from './userService';
import { fetchUser } from './api';

jest.mock('./api', () => ({
  fetchUser: jest.fn()
}));

test('returns user information', async () => {
  (fetchUser as jest.Mock).mockResolvedValue({
    id: 1,
    name: 'Muhammad'
  });

  const user = await getUser(1);

  expect(user.name).toBe('Muhammad');
  expect(fetchUser).toHaveBeenCalledWith(1);
});
```

Mock only the dependencies that are relevant to the test. Excessive mocking can hide integration problems.

# 🗁 Testing API Requests

API requests should be tested for successful responses, failures, and unexpected data.

Example service:

```typescript
export async function fetchProfile(
  userId: number
) {
  const response = await fetch(
    `https://api.example.com/users/${userId}`
  );

  if (!response.ok) {
    throw new Error('Unable to fetch profile');
  }

  return response.json();
}
```

Test:

```typescript
import { fetchProfile } from './profileService';

global.fetch = jest.fn();

test('returns profile information', async () => {
  (global.fetch as jest.Mock).mockResolvedValue({
    ok: true,
    json: async () => ({
      id: 1,
      name: 'Muhammad'
    })
  });

  const profile = await fetchProfile(1);

  expect(profile).toEqual({
    id: 1,
    name: 'Muhammad'
  });
});
```

Also test HTTP failures, rejected network requests, and malformed responses.

# 🗁 Testing Error Handling

Applications should handle failures predictably.

Important scenarios include:

* Network unavailable.
* Authentication failure.
* Invalid API response.
* Database operation failure.
* Invalid form input.
* Missing configuration.
* Unexpected application state.

Example:

```typescript
async function divide(
  a: number,
  b: number
): Promise<number> {
  if (b === 0) {
    throw new Error('Division by zero');
  }

  return a / b;
}

test('throws an error for division by zero', async () => {
  await expect(
    divide(10, 0)
  ).rejects.toThrow('Division by zero');
});
```

# 🗁 Testing Navigation

Navigation testing verifies movement between application screens.

Typical scenarios:

* Opening a screen.
* Navigating backward.
* Passing route parameters.
* Navigating between nested navigators.
* Handling authentication-dependent navigation.
* Deep linking.

React Navigation applications may require a navigation container and test-specific configuration.

A practical approach is to render the relevant navigator and verify the screen content after user interactions.

Avoid testing the internal implementation of the navigation library itself.

# 🗁 Testing Forms

Form testing should verify both valid and invalid input.

Important scenarios:

* Required field validation.
* Email validation.
* Password rules.
* Input length restrictions.
* Submission state.
* Server-side validation errors.
* Successful submission.

Example:

```tsx
import {
  useState
} from 'react';

import {
  Button,
  Text,
  TextInput,
  View
} from 'react-native';

export function EmailForm() {
  const [email, setEmail] = useState('');
  const [error, setError] = useState('');

  function submit() {
    if (!email.includes('@')) {
      setError('Enter a valid email address');
      return;
    }

    setError('');
  }

  return (
    <View>
      <TextInput
        placeholder="Email"
        value={email}
        onChangeText={setEmail}
      />

      {error ? <Text>{error}</Text> : null}

      <Button
        title="Submit"
        onPress={submit}
      />
    </View>
  );
}
```

A test should verify that invalid input displays the error and valid input clears it.

# 🗁 Snapshot Testing

Snapshot testing records a serialized representation of rendered output.

Example:

```tsx
import {
  render
} from '@testing-library/react-native';

import { Greeting } from './Greeting';

test('matches snapshot', () => {
  const tree = render(
    <Greeting name="Muhammad" />
  ).toJSON();

  expect(tree).toMatchSnapshot();
});
```

Update snapshots when changes are intentional:

```bash
npm test -- -u
```

Snapshots can detect unexpected structural changes, but they do not replace behavioral tests.

Large snapshots are difficult to review and maintain. Prefer focused snapshots.

# 🗁 Code Coverage

Code coverage measures how much source code is executed during tests.

Jest supports several coverage metrics:

| Metric | Description |
|---|---|
| Statements | Executed statements |
| Branches | Executed conditional branches |
| Functions | Executed functions |
| Lines | Executed source lines |

Run coverage:

```bash
npm test -- --coverage
```

Example Jest configuration:

```json
{
  "jest": {
    "preset": "react-native",
    "collectCoverage": true,
    "collectCoverageFrom": [
      "src/**/*.{ts,tsx}",
      "!src/**/*.test.{ts,tsx}"
    ]
  }
}
```

Coverage thresholds can help maintain quality:

```json
{
  "jest": {
    "coverageThreshold": {
      "global": {
        "branches": 70,
        "functions": 80,
        "lines": 80,
        "statements": 80
      }
    }
  }
}
```

Coverage percentages are indicators, not proof that an application is correct.

# 🗁 End-to-End Testing

End-to-end testing verifies complete application workflows.

A typical workflow:

```mermaid
flowchart TD
    A["Launch Application"] --> B["Display Login Screen"]
    B --> C["Enter Credentials"]
    C --> D["Submit Login Form"]
    D --> E["Authenticate User"]
    E --> F{"Authentication Successful?"}
    F -->|Yes| G["Display Dashboard"]
    F -->|No| H["Display Error"]
```

End-to-end tests interact with the application through its user interface.

They can validate:

* Application startup.
* Authentication.
* Navigation.
* API integration.
* Form submission.
* Device permissions.
* Critical business workflows.

# 🗁 Detox

Detox is an end-to-end testing framework designed for React Native applications.

It supports automated interaction with native application interfaces.

Install:

```bash
npm install --save-dev detox
```

Detox requires additional platform-specific configuration, build configurations, and simulator or emulator setup.

A simplified test example:

```typescript
describe('Login Flow', () => {
  beforeAll(async () => {
    await device.launchApp();
  });

  it('opens the login screen', async () => {
    await expect(
      element(by.text('Login'))
    ).toBeVisible();
  });
});
```

Run Detox using the build and test commands configured for the project.

# 🗁 Maestro

Maestro provides a declarative approach to mobile UI automation.

Tests are written using YAML-based flow definitions.

Install and configure Maestro according to its official documentation.

Example flow:

```yaml
appId: com.example.app
---
- launchApp
- assertVisible: "Login"
- tapOn: "Email"
- inputText: "user@example.com"
- tapOn: "Password"
- inputText: "password123"
- tapOn: "Sign in"
- assertVisible: "Dashboard"
```

Maestro is useful for:

* User workflow automation.
* Cross-platform UI testing.
* Smoke testing.
* Regression testing.
* Automated release verification.

Test identifiers and accessibility labels make UI automation more reliable.

# 🗁 Testing on Android

Android applications should be tested using:

* Android Emulator.
* Physical Android devices.
* Different Android versions.
* Different screen sizes.
* Different hardware capabilities.
* Different permission states.

Important scenarios:

* Back button behavior.
* Keyboard handling.
* Status bar appearance.
* Navigation gestures.
* App backgrounding and restoration.
* Network transitions.
* Permission changes.
* Deep links.

Android-specific behavior should be verified on actual devices when hardware or manufacturer-specific behavior matters.

# 🗁 Testing on iOS

iOS applications should be tested using:

* iOS Simulator.
* Physical iPhones and iPads.
* Supported iOS versions.
* Different screen sizes.
* Different accessibility settings.

Important scenarios:

* Safe area handling.
* Keyboard behavior.
* Navigation gestures.
* Permission prompts.
* Application lifecycle.
* Background and foreground transitions.
* Face ID or Touch ID integration.
* Dynamic Type.
* VoiceOver accessibility.

# 🗁 Cross-Platform Testing

React Native shares much of its application logic between Android and iOS, but platform behavior is not identical.

Cross-platform testing should verify:

| Area | Android | iOS |
|---|---|---|
| Navigation | Android back behavior | iOS navigation gestures |
| Permissions | Manifest and runtime requests | Usage descriptions and authorization APIs |
| Notifications | Android notification channels | Apple notification authorization |
| Storage | Android filesystem behavior | iOS sandbox behavior |
| Keyboard | Android input behavior | iOS keyboard behavior |
| UI | Material and platform conventions | Apple platform conventions |
| Background work | Android background restrictions | iOS background execution policies |

A passing test suite on one platform does not guarantee that the other platform works correctly.

# 🗁 Accessibility Testing

Accessibility testing verifies that applications are usable by people with different abilities.

Important areas:

* Accessible labels.
* Accessibility roles.
* Screen reader support.
* Text scaling.
* Color contrast.
* Touch target sizes.
* Focus order.
* Keyboard navigation where applicable.

Example:

```tsx
import {
  Pressable,
  Text
} from 'react-native';

export function SaveButton() {
  return (
    <Pressable
      accessibilityRole="button"
      accessibilityLabel="Save changes"
      onPress={() => {}}
    >
      <Text>Save</Text>
    </Pressable>
  );
}
```

Accessibility properties should describe the actual purpose and state of each interactive element.

# 🗁 Performance Testing

Performance testing helps identify slow or resource-intensive application behavior.

Important metrics include:

* Application startup time.
* JavaScript execution time.
* UI responsiveness.
* Frame rendering performance.
* Memory consumption.
* Network latency.
* Battery consumption.
* List rendering performance.

Useful techniques:

* Profile component rendering.
* Inspect JavaScript and native performance.
* Test large lists.
* Measure API response times.
* Monitor memory usage.
* Test on lower-end devices.
* Compare release and development builds.

# 🗁 Testing Native Modules

React Native applications frequently use native modules for device functionality.

Examples:

* Camera.
* Bluetooth.
* GPS.
* Biometrics.
* File systems.
* Secure storage.

Native module tests should verify:

* Correct native configuration.
* JavaScript-to-native communication.
* Successful operation.
* Error handling.
* Permission handling.
* Platform compatibility.

Jest can mock native modules for JavaScript-level tests, but real native functionality must also be tested on devices or simulators.

# 🗁 Testing Async Storage

Applications commonly use AsyncStorage for persistent data.

Example:

```typescript
import AsyncStorage from '@react-native-async-storage/async-storage';

export async function saveTheme(theme: string) {
  await AsyncStorage.setItem('theme', theme);
}

export async function getTheme() {
  return AsyncStorage.getItem('theme');
}
```

Mock the storage module:

```typescript
jest.mock(
  '@react-native-async-storage/async-storage',
  () => require(
    '@react-native-async-storage/async-storage/jest/async-storage-mock'
  )
);
```

Test:

```typescript
import {
  getTheme,
  saveTheme
} from './themeStorage';

test('saves and retrieves theme', async () => {
  await saveTheme('dark');

  const theme = await getTheme();

  expect(theme).toBe('dark');
});
```

# 🗁 Testing Redux State

Redux applications should test reducers and asynchronous logic independently.

Example reducer:

```typescript
type CounterState = {
  count: number;
};

const initialState: CounterState = {
  count: 0
};

export function counterReducer(
  state = initialState,
  action: { type: string }
): CounterState {
  switch (action.type) {
    case 'increment':
      return {
        ...state,
        count: state.count + 1
      };

    default:
      return state;
  }
}
```

Test:

```typescript
import { counterReducer } from './counterReducer';

test('increments the counter', () => {
  const result = counterReducer(
    { count: 2 },
    { type: 'increment' }
  );

  expect(result.count).toBe(3);
});
```

For Redux Toolkit applications, also test reducers, selectors, and asynchronous thunks.

# 🗁 Testing TanStack Query

TanStack Query manages asynchronous server state.

Tests should use an isolated `QueryClient` to avoid sharing cache state between test cases.

Example:

```tsx
import {
  QueryClient,
  QueryClientProvider
} from '@tanstack/react-query';

import {
  render
} from '@testing-library/react-native';

function createTestWrapper() {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: {
        retry: false
      }
    }
  });

  return function Wrapper({
    children
  }: {
    children: React.ReactNode;
  }) {
    return (
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    );
  };
}
```

Use this wrapper when rendering components that depend on TanStack Query.

# 🗁 Testing Environment Configuration

Applications often have multiple environments.

Examples:

* Development.
* Testing.
* Staging.
* Production.

Testing should verify that environment-specific configuration is loaded correctly.

Important settings include:

* API base URLs.
* Feature flags.
* Application identifiers.
* Authentication configuration.
* Logging behavior.
* Build-time variables.

Never use production credentials in test environments.

# 🗁 Continuous Integration Testing

Continuous Integration automatically runs tests when developers submit code changes.

A typical workflow:

```mermaid
flowchart TD
    A["Developer Pushes Changes"] --> B["CI Pipeline Starts"]
    B --> C["Install Dependencies"]
    C --> D["Run Linting"]
    D --> E["Run Type Checking"]
    E --> F["Run Unit Tests"]
    F --> G["Run Component Tests"]
    G --> H{"All Checks Pass?"}
    H -->|Yes| I["Build Application"]
    H -->|No| J["Report Failure"]
    I --> K["Publish Build Artifact"]
```

Common CI platforms:

* GitHub Actions.
* GitLab CI.
* Bitbucket Pipelines.
* Jenkins.
* CircleCI.

# 🗁 GitHub Actions Example

Create:

`.github/workflows/test.yml`

```yaml
name: React Native Tests

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: Run TypeScript checks
        run: npx tsc --noEmit

      - name: Run tests
        run: npm test -- --coverage --ci
```

The project must define compatible `lint`, TypeScript, and test scripts.

This workflow performs JavaScript-side checks. Native Android and iOS builds require additional platform-specific CI configuration.

# 🗁 Test-Driven Development

Test-Driven Development (TDD) is a development approach in which tests guide implementation.

The process follows three stages:

1. Red: Write a test that initially fails.
2. Green: Implement the minimum code required to pass.
3. Refactor: Improve the implementation while keeping tests passing.

```mermaid
flowchart TD
    A["Write Failing Test"] --> B["Red"]
    B --> C["Implement Minimum Solution"]
    C --> D["Green"]
    D --> E["Refactor Code"]
    E --> F["Run Tests Again"]
    F --> A
```

TDD encourages small changes, clear requirements, and continuously verified behavior.

# 🗁 Test Organization

A well-organized project keeps tests close to their related source code or in a dedicated test directory.

Example structure:

```text
src/
├── components/
│   ├── Button.tsx
│   └── Button.test.tsx
├── hooks/
│   ├── useCounter.ts
│   └── useCounter.test.ts
├── services/
│   ├── api.ts
│   └── api.test.ts
├── utils/
│   ├── formatDate.ts
│   └── formatDate.test.ts
└── screens/
    ├── LoginScreen.tsx
    └── LoginScreen.test.tsx

e2e/
└── login.test.ts
```

Common naming conventions:

* `Button.test.tsx`
* `Button.spec.tsx`
* `useCounter.test.ts`
* `api.test.ts`

Choose one convention and apply it consistently.

# 🗁 Common Testing Mistakes

**Testing implementation details**

Tests that depend on internal component state or private implementation details become fragile.

Prefer verifying visible behavior.

**Excessive mocking**

Mocking every dependency can hide integration failures.

Mock only boundaries that need isolation.

**Ignoring asynchronous operations**

Tests may pass before asynchronous updates complete.

Use `async`/`await`, `findBy...`, and appropriate asynchronous utilities.

**Testing only successful scenarios**

Failure handling is part of application behavior.

Test denied permissions, network failures, invalid inputs, and unexpected responses.

**Overusing snapshots**

Large snapshots can become difficult to maintain and may not verify meaningful user behavior.

**Ignoring platform differences**

A test running successfully on Android does not establish that iOS behavior is correct.

**Treating coverage as correctness**

High code coverage does not guarantee correct business logic or good user experience.

# 🗁 Testing Best Practices

* Write tests for important business logic.
* Prefer small, isolated unit tests.
* Test components through user-facing behavior.
* Use meaningful test descriptions.
* Follow the Arrange-Act-Assert pattern.
* Test successful and unsuccessful scenarios.
* Mock external services selectively.
* Isolate test state and application caches.
* Avoid unnecessary snapshot tests.
* Include accessibility checks.
* Test Android and iOS separately where behavior differs.
* Run tests automatically through CI.
* Keep test data predictable.
* Avoid dependencies on execution order.
* Maintain tests as application behavior evolves.

# 🗁 Practical Exercises

**Exercise 1: Utility Testing**

Create utility functions for:

* Currency formatting.
* Date formatting.
* Input validation.
* Percentage calculation.

Write unit tests for valid and invalid inputs.

**Exercise 2: Component Testing**

Build a reusable button component.

Test:

* Button text.
* Press interaction.
* Disabled state.
* Loading state.
* Accessibility role.

**Exercise 3: Form Testing**

Build a registration form.

Test:

* Required fields.
* Email validation.
* Password validation.
* Successful submission.
* API failure handling.

**Exercise 4: API Testing**

Create a user service.

Test:

* Successful API responses.
* HTTP errors.
* Network failures.
* Invalid response data.

**Exercise 5: Navigation Testing**

Build an application with:

* Login screen.
* Dashboard.
* Profile screen.
* Settings screen.

Test navigation between screens and route parameter handling.

**Exercise 6: End-to-End Testing**

Automate a complete login workflow using Maestro or Detox.

Verify:

* Application startup.
* Login form visibility.
* Credential input.
* Successful authentication.
* Dashboard visibility.
* Logout behavior.

**Exercise 7: CI Pipeline**

Configure GitHub Actions to run:

* ESLint.
* TypeScript checks.
* Jest tests.
* Coverage reporting.

**Exercise 8: Cross-Platform Testing**

Test the same application on Android and iOS.

Compare:

* Navigation.
* Permissions.
* Keyboard behavior.
* Safe areas.
* Notifications.
* Accessibility.

# 🗁 Official Documentation and Resources

* [React Native Testing Overview](https://reactnative.dev/docs/testing-overview)
* [Jest Documentation](https://jestjs.io/docs/getting-started)
* [React Native Testing Library](https://callstack.github.io/react-native-testing-library/)
* [Testing Library Guiding Principles](https://testing-library.com/docs/guiding-principles/)
* [Detox Documentation](https://wix.github.io/Detox/)
* [Maestro Documentation](https://docs.maestro.dev/)
* [React Navigation Testing](https://reactnavigation.org/docs/testing/)
* [GitHub Actions Documentation](https://docs.github.com/en/actions)
* [TypeScript Documentation](https://www.typescriptlang.org/docs/)

# 🗁 Key Takeaways

* Testing verifies application correctness and prevents regressions.
* Unit tests validate individual functions and modules.
* Component tests verify rendered interfaces and user interactions.
* Jest provides the primary testing framework for many React Native projects.
* React Native Testing Library encourages behavior-focused component testing.
* Mocking isolates external dependencies during tests.
* End-to-end testing verifies complete application workflows.
* Detox and Maestro support mobile UI automation.
* Android and iOS require platform-aware testing.
* Accessibility and performance should be included in testing strategies.
* Code coverage measures execution, not correctness.
* CI pipelines automate quality checks during development.
* A balanced testing strategy improves application reliability and maintainability.
