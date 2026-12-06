# React Native Debugging

Debugging is the process of identifying, analyzing, and fixing errors, unexpected behavior, and performance problems in an application.

React Native applications involve JavaScript or TypeScript code, native Android and iOS components, external services, and platform-specific APIs. Effective debugging requires understanding how these layers interact.

A structured debugging workflow helps developers locate root causes instead of repeatedly applying temporary fixes.

# 🗁 Why Debugging Matters

Debugging helps developers:

* Identify runtime errors.
* Fix application crashes.
* Investigate unexpected UI behavior.
* Diagnose API and network failures.
* Resolve navigation problems.
* Identify memory leaks.
* Investigate performance bottlenecks.
* Debug native module integrations.
* Resolve platform-specific issues.
* Improve application stability.

# 🗁 Types of Errors

React Native applications can encounter several categories of errors.

| Error Type | Description | Example |
|---|---|---|
| Syntax Error | Invalid JavaScript or TypeScript syntax | Missing bracket |
| Runtime Error | Error during application execution | Accessing a property of `undefined` |
| Logic Error | Code executes but produces incorrect results | Incorrect calculation |
| Type Error | Value used with an incompatible type | Calling a number as a function |
| Network Error | Failure during communication | API timeout |
| Native Error | Failure in native Android or iOS code | Native module exception |
| Build Error | Failure during compilation or bundling | Missing dependency |
| Performance Error | Application becomes slow or unresponsive | Excessive component rendering |

# 🗁 React Native Debugging Architecture

A React Native application has multiple layers that may contribute to a problem.

```mermaid
flowchart TD
    A["React Native Application"] --> B["JavaScript / TypeScript"]
    A --> C["React Rendering"]
    A --> D["Native Android / iOS"]
    A --> E["External Services"]
    B --> F["Runtime Errors"]
    C --> G["UI and Rendering Issues"]
    D --> H["Native Exceptions"]
    E --> I["Network and API Errors"]
    F --> J["Debugging and Diagnosis"]
    G --> J
    H --> J
    I --> J
```

Identify the layer responsible for the problem before selecting a debugging technique.

# 🗁 React Native DevTools

React Native DevTools is the integrated debugging environment for modern React Native applications.

It provides tools for inspecting and debugging JavaScript application behavior.

Important capabilities include:

* JavaScript debugging.
* Console inspection.
* Source inspection.
* Breakpoints.
* React component inspection.
* React Profiler.
* Network inspection.
* Performance analysis.

Start the application:

```bash
npm start
```

For a React Native CLI application, launch the Android application separately:

```bash
npm run android
```

Open the developer menu and select the option to open React Native DevTools, or use the supported keyboard shortcut for the installed React Native version.

Available debugging features depend on the React Native version.

# 🗁 Console Debugging

Console methods are useful for inspecting values and application execution.

Common methods:

```typescript
console.log('Application started');

console.info('User authenticated');

console.warn('Unexpected application state');

console.error('Failed to load profile');

console.debug('Debug information');
```

Inspect objects:

```typescript
const user = {
  id: 1,
  name: 'Muhammad',
  role: 'Developer'
};

console.log('User:', user);
```

Use meaningful messages that identify the relevant operation.

Avoid leaving unnecessary debugging logs in production code.

# 🗁 Console Table

`console.table()` displays arrays and objects in a structured table when supported by the debugging environment.

```typescript
const users = [
  { id: 1, name: 'Alice', role: 'Admin' },
  { id: 2, name: 'Bob', role: 'Developer' },
  { id: 3, name: 'Charlie', role: 'Designer' }
];

console.table(users);
```

This is particularly useful when inspecting collections and API response data.

# 🗁 Breakpoints

A breakpoint pauses program execution at a specific line.

It allows developers to inspect:

* Variable values.
* Function arguments.
* Call stacks.
* Application state.
* Execution flow.
* Conditional branches.

Typical debugging workflow:

1. Open the relevant source file.
2. Set a breakpoint.
3. Reproduce the problem.
4. Inspect variable values.
5. Step through the execution.
6. Identify the incorrect operation.
7. Apply a correction.
8. Verify the result.

# 🗁 Stepping Through Code

Debuggers provide several execution controls.

| Control | Purpose |
|---|---|
| Continue | Resume execution |
| Step Over | Execute the current line without entering called functions |
| Step Into | Enter a called function |
| Step Out | Finish the current function and return to its caller |
| Restart | Restart the debugging session |
| Stop | End the debugging session |

These controls help trace complex execution paths.

# 🗁 Conditional Breakpoints

A conditional breakpoint pauses execution only when a specified condition is true.

For example:

```typescript
for (let index = 0; index < users.length; index++) {
  processUser(users[index]);
}
```

A conditional breakpoint can pause when:

```typescript
index === 10
```

This is useful when debugging loops, large datasets, or problems that occur only for particular values.

# 🗁 Watch Expressions

Watch expressions allow developers to monitor variables and expressions while execution is paused.

Examples:

```typescript
user.name
```

```typescript
products.length
```

```typescript
totalPrice * quantity
```

Watch expressions help track values without repeatedly adding console statements.

# 🗁 Call Stack Inspection

The call stack shows the sequence of function calls leading to the current execution point.

Example:

```mermaid
flowchart TD
    A["Application Entry"] --> B["Dashboard Screen"]
    B --> C["loadProfile()"]
    C --> D["fetchUser()"]
    D --> E["API Request"]
    E --> F["Error Occurs"]
```

Inspecting the call stack helps identify which function initiated the failing operation.

# 🗁 React Component Inspection

React component inspection helps developers understand the component hierarchy and state.

Useful information includes:

* Component names.
* Component hierarchy.
* Props.
* State.
* Render behavior.
* Component updates.

Example component hierarchy:

```mermaid
flowchart TD
    A["App"] --> B["NavigationContainer"]
    B --> C["DashboardScreen"]
    C --> D["Header"]
    C --> E["UserProfile"]
    C --> F["ProductList"]
    F --> G["ProductCard"]
```

Inspect the component responsible for the unexpected behavior rather than changing unrelated components.

# 🗁 React Profiler

React Profiler helps investigate unnecessary or expensive component rendering.

It can reveal:

* Components that render frequently.
* Rendering duration.
* Component update patterns.
* Expensive commits.
* Changes that trigger rendering.

Use profiling to determine whether a performance problem originates in React rendering or another application layer.

# 🗁 Debugging Network Requests

Network debugging is essential when an application communicates with backend services.

Common problems include:

* Incorrect API URL.
* Invalid request method.
* Missing headers.
* Invalid authentication token.
* Incorrect request payload.
* Server errors.
* Network timeout.
* Unexpected response format.

Example API request:

```typescript
async function getUser(id: number) {
  try {
    const response = await fetch(
      `https://api.example.com/users/${id}`
    );

    if (!response.ok) {
      throw new Error(
        `HTTP Error: ${response.status}`
      );
    }

    return await response.json();
  } catch (error) {
    console.error('User request failed:', error);
    throw error;
  }
}
```

Inspect the following information:

| Field | What to Check |
|---|---|
| URL | Correct endpoint |
| Method | GET, POST, PUT, PATCH, DELETE |
| Headers | Authorization and content type |
| Payload | Expected request data |
| Status | HTTP response status |
| Response | Returned data structure |
| Duration | Request completion time |

Never log passwords, access tokens, or sensitive personal information.

# 🗁 Debugging Axios Requests

Axios supports request and response interceptors that help inspect API communication.

```typescript
import axios from 'axios';

const api = axios.create({
  baseURL: 'https://api.example.com',
  timeout: 10000
});

api.interceptors.request.use(
  config => {
    console.log(
      'API Request:',
      config.method,
      config.url
    );

    return config;
  },
  error => {
    console.error('Request Error:', error);
    return Promise.reject(error);
  }
);

api.interceptors.response.use(
  response => {
    console.log(
      'API Response:',
      response.status,
      response.config.url
    );

    return response;
  },
  error => {
    console.error(
      'API Response Error:',
      error.response?.status,
      error.message
    );

    return Promise.reject(error);
  }
);
```

Use sanitized logging and disable verbose diagnostic output in production.

# 🗁 Debugging Async Operations

Asynchronous operations can fail because of:

* Rejected promises.
* Unexpected response values.
* Race conditions.
* Missing error handling.
* Component unmounting.
* Incorrect dependency arrays.

Example:

```typescript
async function loadData() {
  try {
    const response = await fetch(
      'https://api.example.com/data'
    );

    if (!response.ok) {
      throw new Error('Request failed');
    }

    const data = await response.json();

    console.log('Loaded data:', data);
  } catch (error) {
    console.error('Loading failed:', error);
  }
}
```

Always inspect both successful and unsuccessful execution paths.

# 🗁 Debugging React Hooks

Hooks can introduce problems when used incorrectly.

Common issues:

* Incorrect dependency arrays.
* Conditional hook calls.
* Stale closures.
* Infinite rendering loops.
* Unnecessary effects.
* Missing cleanup operations.

Example of an infinite update problem:

```tsx
import { useEffect, useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    setCount(count + 1);
  }, [count]);

  return null;
}
```

The effect changes a dependency that causes the effect to run again.

A corrected implementation might use an event handler:

```tsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount(current => current + 1);
  }

  return null;
}
```

Use effects for synchronization with external systems rather than ordinary state calculations.

# 🗁 Debugging State Management

State management issues can produce unexpected application behavior.

Common problems:

* State not updating as expected.
* Mutating objects directly.
* Incorrect reducer logic.
* Stale state values.
* Unnecessary global state updates.
* Incorrect selector results.

Incorrect state mutation:

```typescript
const user = {
  name: 'Alice'
};

user.name = 'Bob';
```

React state should be updated immutably.

Correct approach:

```typescript
setUser(current => ({
  ...current,
  name: 'Bob'
}));
```

For arrays:

```typescript
setUsers(current => [
  ...current,
  newUser
]);
```

Immutable updates make state changes easier to track and debug.

# 🗁 Debugging Navigation

Navigation problems may originate from:

* Incorrect route names.
* Missing navigation containers.
* Invalid route parameters.
* Nested navigator configuration.
* Authentication conditions.
* Deep linking configuration.

Example:

```tsx
navigation.navigate('Profile', {
  userId: 10
});
```

Verify that:

* The route exists.
* The parameter name is correct.
* The destination screen receives the expected value.
* The navigation action is executed from a valid navigation context.

React Navigation provides debugging guidance for common navigation issues.

# 🗁 Debugging Application Crashes

Application crashes may occur in JavaScript or native code.

Possible causes:

* Unhandled JavaScript exceptions.
* Native module failures.
* Invalid native configuration.
* Out-of-memory conditions.
* Unsupported platform operations.
* Dependency incompatibilities.
* Incorrect application lifecycle handling.

A crash investigation should include:

1. Reproducing the crash.
2. Recording the affected platform and version.
3. Inspecting application logs.
4. Reviewing the stack trace.
5. Identifying the failing component or native module.
6. Applying a correction.
7. Retesting the affected workflow.

# 🗁 Debugging Android Applications

Android debugging commonly uses Android Studio and Android Debug Bridge (ADB).

ADB communicates with Android devices and emulators.

Check connected devices:

```bash
adb devices
```

Open an interactive shell:

```bash
adb shell
```

Display application logs:

```bash
adb logcat
```

Filter logs by severity:

```bash
adb logcat *:E
```

Clear existing logs:

```bash
adb logcat -c
```

Filter logs for a specific application process:

```bash
adb logcat --pid=$(adb shell pidof -s com.example.app)
```

Replace `com.example.app` with the actual application ID.

# 🗁 Android Studio Debugger

Android Studio provides tools for investigating native Android behavior.

Important features:

* Java and Kotlin breakpoints.
* Variable inspection.
* Call stack inspection.
* CPU profiling.
* Memory profiling.
* Network inspection.
* Layout inspection.

Use Android Studio when the issue involves native modules, Android lifecycle behavior, or platform-specific code.

# 🗁 Debugging iOS Applications

Xcode provides native debugging capabilities for iOS applications.

Important tools:

* Xcode Debugger.
* LLDB.
* Console logs.
* Breakpoints.
* Memory Graph Debugger.
* Instruments.
* Crash reports.

Developers can inspect native Swift and Objective-C code when debugging platform-specific failures.

# 🗁 LLDB Debugging

LLDB is the debugger used by Xcode for native application debugging.

Common LLDB commands:

```bash
breakpoint set --name functionName
```

```bash
frame variable
```

```bash
bt
```

```bash
continue
```

```bash
next
```

```bash
step
```

These commands support breakpoint management, variable inspection, stack tracing, and execution control.

# 🗁 Debugging Build Errors

Build errors may originate from:

* Missing dependencies.
* Incorrect package versions.
* Invalid Gradle configuration.
* Incorrect CocoaPods configuration.
* Native compilation failures.
* Environment configuration.
* Unsupported SDK versions.

Start by reading the complete error message.

Useful commands:

```bash
npm install
```

```bash
npx react-native doctor
```

For Android:

```bash
cd android
./gradlew clean
cd ..
```

For iOS:

```bash
cd ios
pod install
cd ..
```

Cleaning build outputs can resolve stale build artifacts, but it does not fix incorrect configuration or incompatible dependencies.

# 🗁 Debugging Metro Bundler

Metro is the JavaScript bundler used by React Native.

Common Metro problems include:

* Port conflicts.
* Stale cache.
* Missing modules.
* Invalid imports.
* Syntax errors.
* Incorrect entry files.

Start Metro:

```bash
npm start
```

Reset its cache:

```bash
npx react-native start --reset-cache
```

Check whether the default Metro port is already occupied:

```bash
lsof -i :8081
```

Terminate a conflicting process only after confirming that it is safe to stop.

# 🗁 Debugging TypeScript Errors

TypeScript catches many problems before application execution.

Example:

```typescript
type User = {
  id: number;
  name: string;
};

const user: User = {
  id: 1,
  name: 'Muhammad'
};
```

An incorrect assignment:

```typescript
const user: User = {
  id: '1',
  name: 'Muhammad'
};
```

The `id` property expects a number, not a string.

Run the TypeScript compiler:

```bash
npx tsc --noEmit
```

TypeScript errors should be resolved rather than suppressed without a clear reason.

# 🗁 Debugging Native Modules

Native modules connect JavaScript code with Android and iOS functionality.

Potential problems include:

* Missing native dependencies.
* Incorrect module registration.
* Invalid native method arguments.
* Platform-specific implementation differences.
* Native crashes.
* Incompatible architecture support.

Debugging techniques:

* Inspect JavaScript exceptions.
* Review Android Logcat output.
* Review Xcode console output.
* Set native breakpoints.
* Verify native module registration.
* Check dependency compatibility.
* Test on physical devices.

# 🗁 Debugging Permissions

Permission-related problems often appear differently across platforms.

Examples:

* Camera permission denied.
* Location permission restricted.
* Notification authorization disabled.
* Missing Android manifest declarations.
* Missing iOS usage descriptions.

Check:

* Declared permissions.
* Runtime authorization status.
* Platform-specific permission behavior.
* User denial and restricted states.
* Permission changes made in system settings.

Never assume that a permission remains granted indefinitely.

# 🗁 Debugging Release Builds

An application may work in development mode but fail in a release build.

Common causes:

* Missing environment variables.
* Production API configuration.
* Code minification.
* Incorrect asset references.
* Native build configuration.
* Different JavaScript engine settings.
* Debug-only dependencies.
* Unhandled production exceptions.

Always test release builds before publishing.

Android release build:

```bash
cd android
./gradlew assembleRelease
```

iOS release builds are configured and generated through Xcode or the project's automated build pipeline.

# 🗁 Error Boundaries

React Error Boundaries catch errors that occur during rendering and lifecycle methods of descendant components.

They help prevent certain component failures from crashing the entire React component tree.

Example:

```tsx
import React from 'react';
import { Text, View } from 'react-native';

type Props = {
  children: React.ReactNode;
};

type State = {
  hasError: boolean;
};

export class ErrorBoundary extends React.Component<
  Props,
  State
> {
  state: State = {
    hasError: false
  };

  static getDerivedStateFromError(): State {
    return {
      hasError: true
    };
  }

  componentDidCatch(
    error: Error,
    info: React.ErrorInfo
  ) {
    console.error('Component error:', error, info);
  }

  render() {
    if (this.state.hasError) {
      return (
        <View>
          <Text>
            Something went wrong.
          </Text>
        </View>
      );
    }

    return this.props.children;
  }
}
```

Usage:

```tsx
<ErrorBoundary>
  <DashboardScreen />
</ErrorBoundary>
```

Error Boundaries do not catch every error. For example, they do not automatically catch errors in event handlers, asynchronous callbacks, or errors thrown inside the boundary itself.

# 🗁 Global Error Handling

Global error handling provides a centralized way to collect certain unhandled errors.

React Native exposes an `ErrorUtils` mechanism in its JavaScript runtime.

Example:

```typescript
const previousHandler =
  ErrorUtils.getGlobalHandler();

ErrorUtils.setGlobalHandler(
  (error, isFatal) => {
    console.error(
      'Global application error:',
      error,
      'Fatal:',
      isFatal
    );

    previousHandler(error, isFatal);
  }
);
```

Global error handlers should be configured carefully and should preserve the platform's default error handling behavior.

# 🗁 Logging Strategies

Logging provides visibility into application execution.

Common log levels:

| Level | Purpose |
|---|---|
| DEBUG | Detailed diagnostic information |
| INFO | Normal application events |
| WARN | Unexpected but recoverable conditions |
| ERROR | Application failures |

A structured logging function:

```typescript
type LogLevel =
  | 'DEBUG'
  | 'INFO'
  | 'WARN'
  | 'ERROR';

function log(
  level: LogLevel,
  message: string,
  metadata?: Record<string, unknown>
) {
  console.log({
    timestamp: new Date().toISOString(),
    level,
    message,
    metadata
  });
}
```

Production logging should avoid sensitive data and excessive diagnostic output.

# 🗁 Crash Reporting

Crash reporting tools collect information about application failures.

They help developers investigate issues that occur outside their development environments.

Common solutions include:

* Sentry.
* Firebase Crashlytics.
* Bugsnag.

Useful diagnostic information:

* Error message.
* Stack trace.
* Application version.
* Operating system version.
* Device model.
* Release identifier.
* Relevant application context.

Crash reporting should be configured with appropriate privacy controls and data filtering.

# 🗁 Sentry Integration

Sentry provides error monitoring and performance monitoring.

Install the React Native SDK:

```bash
npm install @sentry/react-native
```

Configure the SDK according to the official setup instructions for the project's build system and React Native version.

A simplified initialization example:

```typescript
import * as Sentry from '@sentry/react-native';

Sentry.init({
  dsn: 'YOUR_SENTRY_DSN',
  enabled: !__DEV__
});
```

Capture an exception:

```typescript
try {
  throw new Error('Example application error');
} catch (error) {
  Sentry.captureException(error);
}
```

The DSN should be obtained from the project's Sentry configuration. Sensitive values and user information should be filtered before sending events.

# 🗁 Firebase Crashlytics

Firebase Crashlytics provides crash reporting for Android and iOS applications.

It can help identify:

* Fatal crashes.
* Non-fatal errors.
* Crash trends.
* Affected application versions.
* Device-specific failures.

For React Native, use a compatible React Native Firebase integration and follow its native setup requirements.

# 🗁 Debugging Memory Issues

Memory problems can cause slow performance or application termination.

Common causes:

* Large images.
* Unreleased listeners.
* Retained references.
* Large cached objects.
* Repeated resource allocation.
* Native resource leaks.

Useful tools:

* React Native DevTools.
* Android Studio Memory Profiler.
* Xcode Instruments.
* Xcode Memory Graph Debugger.

Investigate memory usage over time rather than relying on a single measurement.

# 🗁 Debugging Performance Problems

When an application becomes slow, investigate:

* JavaScript execution time.
* Component rendering frequency.
* Large list rendering.
* Image processing.
* Native UI operations.
* Network delays.
* Memory pressure.

A practical process:

```mermaid
flowchart TD
    A["Performance Problem"] --> B["Reproduce Issue"]
    B --> C["Collect Measurements"]
    C --> D["Identify Bottleneck"]
    D --> E["Apply Targeted Fix"]
    E --> F["Measure Again"]
    F --> G{"Issue Resolved?"}
    G -->|Yes| H["Verify Other Workflows"]
    G -->|No| D
```

# 🗁 Debugging with React Native CLI

Useful commands for React Native CLI projects:

| Command | Purpose |
|---|---|
| `npx react-native doctor` | Checks development environment |
| `npm start` | Starts Metro |
| `npm run android` | Runs Android application |
| `npm run ios` | Runs iOS application |
| `npx react-native log-android` | Displays Android application logs |
| `npx react-native log-ios` | Displays iOS application logs |
| `npx react-native start --reset-cache` | Starts Metro with a reset cache |
| `npx tsc --noEmit` | Runs TypeScript checks |

Some commands depend on the operating system, project scripts, installed tooling, and React Native version.

# 🗁 Debugging with Expo

Expo provides development tools for debugging applications built with Expo.

Useful capabilities include:

* Expo CLI.
* Expo development server.
* React Native DevTools.
* Device logs.
* Development builds.
* EAS Build diagnostics.

Start the development server:

```bash
npx expo start
```

Clear the bundler cache:

```bash
npx expo start --clear
```

Run on Android:

```bash
npx expo start --android
```

Run on iOS:

```bash
npx expo start --ios
```

For native functionality unavailable in Expo Go, use an appropriately configured development build.

# 🗁 Common Debugging Mistakes

**Changing multiple things simultaneously**

This makes it difficult to identify which change resolved the issue.

**Ignoring the original error**

The first error in a stack trace may provide more useful information than subsequent errors.

**Using console.log everywhere**

Excessive logs create noise and can affect performance.

**Debugging only on simulators**

Physical devices may expose hardware-specific and operating-system-specific problems.

**Ignoring platform differences**

Android and iOS may behave differently even when sharing the same JavaScript code.

**Using outdated debugging tools**

Legacy remote JavaScript debugging workflows may not accurately represent modern React Native runtime behavior.

**Fixing symptoms instead of root causes**

A temporary workaround may hide the underlying defect.

**Ignoring release builds**

Development success does not guarantee production reliability.

# 🗁 Debugging Best Practices

* Reproduce the problem consistently.
* Read complete error messages and stack traces.
* Identify the affected platform and application version.
* Use breakpoints for complex execution paths.
* Inspect values before changing code.
* Debug one issue at a time.
* Use React Native DevTools for JavaScript-level problems.
* Use Android Studio for Android-native problems.
* Use Xcode for iOS-native problems.
* Verify API requests and responses.
* Use structured and sanitized logging.
* Test both development and release builds.
* Add regression tests after fixing important bugs.
* Monitor production crashes.
* Document recurring problems and their solutions.

# 🗁 Practical Exercises

**Exercise 1: Runtime Error**

Create a component that accesses a missing object property.

Use breakpoints and console inspection to identify the cause and correct the implementation.

**Exercise 2: API Debugging**

Build a screen that retrieves user information.

Investigate:

* Invalid endpoint.
* HTTP error.
* Network failure.
* Unexpected response data.

**Exercise 3: State Debugging**

Create a counter with multiple state updates.

Investigate stale state and compare direct state updates with functional state updates.

**Exercise 4: Navigation Debugging**

Build a multi-screen application.

Introduce an invalid route name and investigate the navigation error.

**Exercise 5: Android Debugging**

Run an application on an Android emulator.

Use ADB and Logcat to inspect runtime messages and investigate a controlled failure.

**Exercise 6: iOS Debugging**

Run an application on an iOS simulator.

Use Xcode breakpoints and the debugger to inspect native execution.

**Exercise 7: Error Boundary**

Create an Error Boundary around a component tree.

Trigger a rendering error and verify that the fallback interface appears.

**Exercise 8: Crash Reporting**

Integrate Sentry or Firebase Crashlytics.

Generate a controlled non-sensitive test error and verify that the diagnostic event is received.

**Exercise 9: Memory Debugging**

Create and remove event subscriptions.

Use profiling tools to verify that resources are released correctly.

**Exercise 10: Release Debugging**

Build a production-style application.

Investigate differences between development and release behavior.

# 🗁 Official Documentation and Resources

* [React Native DevTools](https://reactnative.dev/docs/react-native-devtools)
* [React Native Debugging](https://reactnative.dev/docs/debugging)
* [React Native LogBox](https://reactnative.dev/docs/debugging#logbox)
* [React Native Error Handling](https://reactnative.dev/docs/global-error-handler)
* [React Documentation: Error Boundaries](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)
* [React Native CLI](https://github.com/react-native-community/cli)
* [Android Debug Bridge](https://developer.android.com/tools/adb)
* [Android Logcat](https://developer.android.com/tools/logcat)
* [Android Studio Debugger](https://developer.android.com/studio/debug)
* [Apple Xcode Debugging](https://developer.apple.com/documentation/xcode/debugging)
* [LLDB Documentation](https://lldb.llvm.org/)
* [Sentry React Native](https://docs.sentry.io/platforms/react-native/)
* [Firebase Crashlytics](https://firebase.google.com/docs/crashlytics)
* [Expo Debugging](https://docs.expo.dev/debugging/runtime-issues/)

# 🗁 Key Takeaways

* Debugging identifies and resolves application defects.
* React Native applications have JavaScript, rendering, native, and network layers.
* React Native DevTools supports JavaScript and React debugging.
* Breakpoints, watch expressions, and call stacks help investigate execution.
* React Profiler identifies rendering bottlenecks.
* Network debugging helps diagnose API communication failures.
* Android Studio and Xcode provide native debugging capabilities.
* ADB and Logcat are essential Android diagnostic tools.
* Error Boundaries handle certain React component rendering failures.
* Global error handlers and crash reporting improve production diagnostics.
* Memory profiling helps identify resource leaks.
* Development and release builds may behave differently.
* Regression tests help prevent previously fixed defects from returning.
* Effective debugging focuses on identifying root causes rather than hiding symptoms.
