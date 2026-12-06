# React Native Performance

Performance optimization is the process of improving an application's speed, responsiveness, resource efficiency, and overall user experience.

React Native applications combine JavaScript execution with native Android and iOS rendering systems. Understanding how these systems communicate is essential for identifying performance bottlenecks and building responsive applications.

Performance optimization should be guided by profiling and measurement rather than assumptions.

# 🗁 Why Performance Matters

A well-optimized React Native application should provide:

* Fast application startup.
* Smooth animations and transitions.
* Responsive user interactions.
* Efficient component rendering.
* Low memory consumption.
* Efficient network communication.
* Reduced battery consumption.
* Smooth scrolling.
* Reliable background processing.
* Consistent performance across devices.

Poor performance can result in dropped frames, frozen interfaces, delayed interactions, excessive memory usage, and application crashes.

# 🗁 React Native Architecture and Performance

React Native uses JavaScript and native platform capabilities to execute application logic and render interfaces.

Modern React Native architecture includes:

* JavaScript Runtime.
* React Renderer.
* Fabric.
* JSI (JavaScript Interface).
* TurboModules.
* Native Platform APIs.

```mermaid
flowchart TD
    A["React Components"] --> B["React Renderer"]
    B --> C["Fabric"]
    C --> D["Native UI Components"]
    A --> E["JavaScript Runtime"]
    E --> F["JSI"]
    F --> G["Native Modules"]
    G --> H["Android / iOS APIs"]
```

The New Architecture reduces reliance on the traditional asynchronous bridge and enables more direct JavaScript-to-native interoperability.

Performance still depends on component design, JavaScript execution, native rendering, and platform resources.

# 🗁 JavaScript Thread

The JavaScript runtime executes application logic.

Typical responsibilities include:

* React component logic.
* State updates.
* Event handlers.
* Business logic.
* API response processing.
* JavaScript animations.
* Data transformation.

Expensive JavaScript operations can delay event processing and cause interactions to become unresponsive.

Examples of expensive operations:

* Processing very large arrays.
* Complex sorting and filtering.
* Parsing large JSON responses.
* Repeated synchronous calculations.
* Inefficient rendering logic.
* Excessive state updates.

Avoid blocking the JavaScript runtime with long-running synchronous operations.

# 🗁 UI Thread

The UI thread is responsible for native interface operations.

Its responsibilities include:

* Processing native UI events.
* Updating native views.
* Managing layout operations.
* Handling native gestures.
* Rendering interface changes.

A responsive application must avoid unnecessary work on both the JavaScript and UI sides.

# 🗁 Understanding Frame Rate

Frame rate describes how frequently an application updates its visual output.

Common display refresh rates include:

| Refresh Rate | Frame Budget |
|---|---:|
| 30 FPS | 33.33 ms |
| 60 FPS | 16.67 ms |
| 90 FPS | 11.11 ms |
| 120 FPS | 8.33 ms |

At 60 FPS, an application has approximately 16.67 milliseconds to produce each frame.

When rendering work exceeds the available frame budget, frames may be dropped.

```mermaid
flowchart TD
    A["Frame Rendering"] --> B{"Within Frame Budget?"}
    B -->|Yes| C["Smooth Animation"]
    B -->|No| D["Dropped Frame"]
    D --> E["Visible Stuttering"]
```

High-refresh-rate devices have smaller frame budgets, making efficient rendering even more important.

# 🗁 Measuring Performance

Optimization should begin with measurement.

Important performance metrics include:

| Metric | Description |
|---|---|
| Startup Time | Time required to launch the application |
| FPS | Frames rendered per second |
| Frame Time | Time required to render a frame |
| Memory Usage | Application memory consumption |
| CPU Usage | Processor utilization |
| JS Execution Time | Time spent executing JavaScript |
| Network Latency | Time required for network operations |
| Bundle Size | Size of JavaScript application assets |
| Interaction Latency | Delay between user input and visible response |

Measure performance in release or production-like builds whenever possible.

Development mode introduces additional overhead that can distort performance measurements.

# 🗁 React Native DevTools

React Native DevTools provides debugging and performance-inspection capabilities.

It can help developers investigate:

* JavaScript execution.
* Component rendering.
* React component hierarchy.
* Console errors.
* Network activity.
* Performance bottlenecks.

Launch the developer tools from the React Native development environment.

Available features depend on the installed React Native version.

# 🗁 React Profiler

React Profiler helps identify unnecessary or expensive component rendering.

It provides information about:

* Component render duration.
* Number of renders.
* Commit duration.
* Component update patterns.
* Rendering bottlenecks.

Use the Profiler to identify components that render frequently or consume excessive rendering time.

A component rendering frequently is not automatically a performance problem. Optimize only when measurement shows meaningful cost.

# 🗁 Optimizing Component Rendering

React components can re-render when their state, props, or consumed context changes.

Unnecessary rendering can increase CPU usage and reduce responsiveness.

Example of a component:

```tsx
import { Text, View } from 'react-native';

type UserProps = {
  name: string;
};

export function UserCard({ name }: UserProps) {
  return (
    <View>
      <Text>{name}</Text>
    </View>
  );
}
```

Keep components focused and avoid unnecessary state or complex calculations during rendering.

# 🗁 React.memo

`React.memo` can prevent a component from re-rendering when its props have not changed according to its comparison behavior.

Example:

```tsx
import React from 'react';
import { Text, View } from 'react-native';

type UserCardProps = {
  name: string;
};

export const UserCard = React.memo(
  function UserCard({ name }: UserCardProps) {
    return (
      <View>
        <Text>{name}</Text>
      </View>
    );
  }
);
```

React.memo is useful for components that render frequently with unchanged props.

It introduces comparison overhead, so applying it everywhere is not beneficial.

# 🗁 useMemo

`useMemo` caches the result of a calculation between renders when its dependencies remain unchanged.

Example:

```tsx
import { useMemo } from 'react';

function ProductList({
  products,
  category
}: {
  products: Product[];
  category: string;
}) {
  const filteredProducts = useMemo(() => {
    return products.filter(
      product => product.category === category
    );
  }, [products, category]);

  return null;
}
```

Use `useMemo` for expensive calculations when profiling indicates that repeated computation is costly.

Do not use it indiscriminately for simple expressions.

# 🗁 useCallback

`useCallback` caches a function reference between renders while its dependencies remain unchanged.

Example:

```tsx
import { useCallback, useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  const increment = useCallback(() => {
    setCount(current => current + 1);
  }, []);

  return null;
}
```

It is useful when:

* Passing callbacks to memoized children.
* Maintaining stable callback references.
* Avoiding unnecessary effect execution caused by changing function identities.

It does not automatically make every function faster.

# 🗁 Avoiding Unnecessary State Updates

Every state update can trigger additional rendering work.

Avoid updating state when the value has not meaningfully changed.

Example:

```tsx
import { useState } from 'react';

function SearchExample() {
  const [query, setQuery] = useState('');

  function updateQuery(value: string) {
    setQuery(current => {
      if (current === value) {
        return current;
      }

      return value;
    });
  }

  return null;
}
```

Also avoid duplicating state when a value can be derived from existing state or props.

# 🗁 State Management Optimization

Poor state management can cause unnecessary component updates.

Important practices:

* Keep state as local as practical.
* Avoid unnecessarily large global state objects.
* Separate unrelated state.
* Use selectors to subscribe to relevant data.
* Avoid passing frequently changing values through large component trees.
* Avoid unnecessary context updates.
* Keep derived values out of duplicated state.

For Redux applications, use memoized selectors when expensive derived data is repeatedly calculated.

# 🗁 Context API Performance

React Context can cause consumers to re-render when the provider value changes.

Example of a provider:

```tsx
import {
  createContext,
  useMemo,
  useState
} from 'react';

type ThemeContextValue = {
  theme: string;
  setTheme: (theme: string) => void;
};

export const ThemeContext =
  createContext<ThemeContextValue | null>(null);

export function ThemeProvider({
  children
}: {
  children: React.ReactNode;
}) {
  const [theme, setTheme] = useState('light');

  const value = useMemo(
    () => ({
      theme,
      setTheme
    }),
    [theme]
  );

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}
```

Useful techniques:

* Split unrelated contexts.
* Memoize provider values when appropriate.
* Keep frequently changing state out of broad providers.
* Avoid unnecessary consumers.
* Use dedicated state management solutions for complex state.

# 🗁 FlatList Optimization

`FlatList` is designed to render large lists efficiently.

It renders items incrementally rather than creating every item immediately.

Example:

```tsx
import {
  FlatList,
  Text
} from 'react-native';

type User = {
  id: string;
  name: string;
};

const users: User[] = [
  { id: '1', name: 'Alice' },
  { id: '2', name: 'Bob' },
  { id: '3', name: 'Charlie' }
];

export function UserList() {
  return (
    <FlatList
      data={users}
      keyExtractor={item => item.id}
      renderItem={({ item }) => (
        <Text>{item.name}</Text>
      )}
    />
  );
}
```

Important optimization properties:

| Property | Purpose |
|---|---|
| `initialNumToRender` | Controls initial item rendering |
| `maxToRenderPerBatch` | Controls items rendered per batch |
| `windowSize` | Controls the number of visible-area windows retained |
| `updateCellsBatchingPeriod` | Controls the interval between rendering batches |
| `getItemLayout` | Provides item dimensions for fixed-size layouts |
| `removeClippedSubviews` | Detaches offscreen views in supported situations |
| `keyExtractor` | Provides stable item identifiers |

# 🗁 Optimizing FlatList Rendering

Use `getItemLayout` when item dimensions are fixed.

```tsx
<FlatList
  data={users}
  keyExtractor={item => item.id}
  getItemLayout={(_, index) => ({
    length: 60,
    offset: 60 * index,
    index
  })}
  renderItem={({ item }) => (
    <Text>{item.name}</Text>
  )}
/>
```

This allows React Native to calculate item positions without measuring each item.

The supplied dimensions must match the actual item layout, including relevant separators and spacing.

# 🗁 Using ExtraData

`FlatList` is a pure component and may not update when external values used by `renderItem` change.

Use `extraData` when rendering depends on state outside the `data` array.

```tsx
<FlatList
  data={users}
  extraData={selectedUserId}
  keyExtractor={item => item.id}
  renderItem={({ item }) => (
    <UserRow
      user={item}
      selected={item.id === selectedUserId}
    />
  )}
/>
```

# 🗁 FlashList

FlashList is a list-rendering solution from Shopify designed for efficient rendering of large datasets.

It provides recycling-oriented rendering and supports advanced list use cases.

Install:

```bash
npm install @shopify/flash-list
```

Example:

```tsx
import {
  FlashList
} from '@shopify/flash-list';

export function ProductList({ products }: {
  products: Product[];
}) {
  return (
    <FlashList
      data={products}
      renderItem={({ item }) => (
        <ProductCard product={item} />
      )}
      keyExtractor={item => item.id}
    />
  );
}
```

Follow the documentation for the installed FlashList version, including any required item sizing or layout configuration.

# 🗁 Image Optimization

Images can significantly affect memory consumption, network usage, and rendering performance.

Important practices:

* Use appropriately sized images.
* Avoid unnecessarily large image files.
* Prefer efficient formats such as WebP where supported.
* Compress image assets.
* Use thumbnails in lists.
* Load full-resolution images only when needed.
* Cache remote images where appropriate.
* Avoid rendering many large images simultaneously.

Example:

```tsx
import {
  Image
} from 'react-native';

export function ProductImage() {
  return (
    <Image
      source={{
        uri: 'https://example.com/product.webp'
      }}
      style={{
        width: 120,
        height: 120
      }}
      resizeMode="cover"
    />
  );
}
```

The displayed dimensions should reflect the actual layout requirements rather than forcing the device to process unnecessarily large assets.

# 🗁 Image Caching

Image caching reduces repeated network downloads and improves perceived loading speed.

Possible approaches include:

* Native image caching.
* CDN caching.
* HTTP cache headers.
* Image-loading libraries.
* Local image storage.

The appropriate solution depends on image volume, caching requirements, and platform support.

# 🗁 Lazy Loading

Lazy loading delays loading resources until they are needed.

Common examples:

* Loading images when they approach the viewport.
* Importing screens only when needed.
* Fetching additional records during scrolling.
* Loading large modules on demand.

Lazy loading can reduce initial startup work and memory consumption.

# 🗁 Code Splitting and Bundle Optimization

Bundle optimization reduces the amount of JavaScript that must be downloaded, parsed, and executed.

Useful techniques:

* Remove unused dependencies.
* Avoid unnecessarily large libraries.
* Use production builds.
* Reduce duplicate code.
* Optimize assets.
* Use lazy loading where supported.
* Inspect bundle composition.

Metro is the standard JavaScript bundler used by React Native projects.

Example:

```bash
npx react-native bundle \
  --platform android \
  --dev false \
  --entry-file index.js \
  --bundle-output /tmp/index.android.bundle \
  --assets-dest /tmp/assets
```

The exact bundle entry point and build process depend on the project configuration.

# 🗁 Hermes JavaScript Engine

Hermes is a JavaScript engine optimized for React Native applications.

It can improve:

* Application startup performance.
* Memory usage.
* JavaScript execution characteristics.
* Production application efficiency.

Hermes is enabled by default in modern React Native project configurations, although project settings and framework versions can differ.

Check the React Native project configuration before changing the JavaScript engine.

# 🗁 Reducing Application Startup Time

Application startup time affects the user's first impression.

Common causes of slow startup include:

* Large JavaScript bundles.
* Expensive initialization.
* Synchronous storage operations.
* Excessive dependency initialization.
* Unnecessary API requests.
* Heavy component trees.
* Large image assets.

Optimization techniques:

* Reduce startup dependencies.
* Defer nonessential work.
* Load critical data first.
* Avoid expensive synchronous operations.
* Optimize the initial screen.
* Use production builds for measurement.

# 🗁 Optimizing Animations

Animations should run smoothly without blocking application interactions.

React Native supports several animation approaches.

**Animated API**

The Animated API provides declarative animation primitives.

```tsx
import {
  Animated
} from 'react-native';

const opacity = new Animated.Value(0);

Animated.timing(opacity, {
  toValue: 1,
  duration: 500,
  useNativeDriver: true
}).start();
```

The native driver can offload supported animation properties from the JavaScript runtime.

It supports properties such as opacity and transforms, but not every style property.

**LayoutAnimation**

LayoutAnimation animates certain layout changes.

```tsx
import {
  LayoutAnimation,
  UIManager,
  Platform
} from 'react-native';

if (
  Platform.OS === 'android' &&
  UIManager.setLayoutAnimationEnabledExperimental
) {
  UIManager.setLayoutAnimationEnabledExperimental(true);
}

LayoutAnimation.configureNext(
  LayoutAnimation.Presets.easeInEaseOut
);
```

Call the configuration method before triggering the layout update.

**React Native Reanimated**

Reanimated provides advanced animation capabilities and worklets for executing animation logic in a separate runtime context.

Install and configure it according to the official documentation for the React Native version in use.

# 🗁 Gesture Performance

Gesture interactions should remain responsive even when the JavaScript runtime is busy.

Useful approaches include:

* Using native gesture handling.
* Keeping gesture calculations lightweight.
* Avoiding expensive work during gesture updates.
* Using Reanimated for complex gesture-driven animations.
* Testing interactions on lower-end devices.

React Native Gesture Handler provides native-driven gesture recognition capabilities.

# 🗁 Network Performance Optimization

Network operations can introduce noticeable delays.

Important practices:

* Reduce unnecessary API requests.
* Use pagination.
* Implement caching.
* Compress responses where appropriate.
* Avoid duplicate requests.
* Use connection timeouts.
* Handle retries carefully.
* Fetch only required data.
* Cancel obsolete requests when possible.

# 🗁 API Pagination

Pagination retrieves data in smaller portions rather than downloading an entire dataset.

Example:

```typescript
async function fetchUsers(page: number) {
  const response = await fetch(
    `https://api.example.com/users?page=${page}`
  );

  if (!response.ok) {
    throw new Error('Unable to fetch users');
  }

  return response.json();
}
```

Pagination improves responsiveness and reduces unnecessary data transfer.

# 🗁 Debouncing and Throttling

Debouncing and throttling reduce how frequently expensive operations execute.

**Debouncing**

Waits until repeated events stop occurring for a specified period.

Useful for:

* Search input.
* Form validation.
* Autocomplete requests.

Example:

```typescript
function debounce<T extends (...args: any[]) => void>(
  callback: T,
  delay: number
) {
  let timeout: ReturnType<typeof setTimeout>;

  return (...args: Parameters<T>) => {
    clearTimeout(timeout);

    timeout = setTimeout(() => {
      callback(...args);
    }, delay);
  };
}
```

**Throttling**

Limits how frequently an operation can execute.

Useful for:

* Scroll events.
* Resize-related calculations.
* Frequent gesture callbacks.

Choose between them according to the behavior required.

# 🗁 Memory Management

Memory management is important for long-running mobile applications.

Common memory problems include:

* Large image collections.
* Unreleased event listeners.
* Retained references.
* Unnecessary state.
* Large cached datasets.
* Timers that continue running.
* Subscriptions that are not cleaned up.

Example cleanup:

```tsx
import {
  useEffect
} from 'react';

export function EventExample() {
  useEffect(() => {
    const subscription = someEventSource.subscribe(
      handleEvent
    );

    return () => {
      subscription.unsubscribe();
    };
  }, []);

  return null;
}
```

Always clean up resources when components no longer need them.

# 🗁 Avoiding Memory Leaks

A memory leak occurs when resources remain allocated even though the application no longer needs them.

Potential sources:

* Event subscriptions.
* Timers.
* WebSocket connections.
* Native listeners.
* Retained closures.
* Long-lived references.

Use cleanup functions and appropriate resource ownership.

Example:

```tsx
import {
  useEffect
} from 'react';

export function TimerExample() {
  useEffect(() => {
    const timer = setInterval(() => {
      console.log('Running');
    }, 1000);

    return () => {
      clearInterval(timer);
    };
  }, []);

  return null;
}
```

# 🗁 Database Performance

Local databases can become performance bottlenecks when queries are inefficient.

Useful techniques:

* Add indexes to frequently queried columns.
* Avoid loading entire tables unnecessarily.
* Use pagination.
* Minimize repeated database operations.
* Use transactions for related writes.
* Avoid expensive work on the UI thread.
* Review query execution plans where supported.

Database-specific optimization depends on whether the application uses SQLite, Realm, WatermelonDB, or another storage solution.

# 🗁 Background Task Optimization

Background work should be designed around platform execution policies.

Important considerations:

* Avoid unnecessary background tasks.
* Batch network operations.
* Minimize repeated wakeups.
* Respect Android background execution restrictions.
* Respect iOS background execution limitations.
* Use platform-supported scheduling mechanisms.

Long-running background work should not be assumed to execute continuously on mobile operating systems.

# 🗁 Native Module Performance

Native modules provide access to platform-specific capabilities.

Performance considerations include:

* Avoid excessive JavaScript-to-native communication.
* Batch related operations.
* Keep native methods efficient.
* Avoid expensive synchronous operations.
* Release native resources.
* Profile native code when performance issues occur.

TurboModules and JSI provide modern interoperability mechanisms in the React Native New Architecture.

# 🗁 Application Size Optimization

Application size affects installation time, storage consumption, and distribution.

Optimization techniques:

* Remove unused dependencies.
* Remove unused assets.
* Compress images.
* Optimize fonts.
* Enable production build optimizations.
* Configure Android resource shrinking where appropriate.
* Review iOS asset catalogs.
* Inspect native dependencies.

Android App Bundles and iOS distribution mechanisms can deliver platform-appropriate application resources.

# 🗁 Android Performance Optimization

Android performance can vary significantly across devices.

Important areas:

* Memory usage.
* CPU consumption.
* Startup time.
* UI rendering.
* Background execution.
* Native library size.
* Battery consumption.

Useful tools include:

* Android Studio Profiler.
* Android CPU Profiler.
* Android Memory Profiler.
* Android Energy Profiler.
* Android Studio System Trace.

Test on lower-end Android devices as well as emulators.

# 🗁 iOS Performance Optimization

iOS performance optimization focuses on efficient application execution and native rendering.

Important areas:

* Main-thread responsiveness.
* Memory consumption.
* Startup time.
* Image decoding.
* Animation smoothness.
* Background processing.
* Battery usage.

Useful tools include:

* Xcode Instruments.
* Time Profiler.
* Allocations.
* Leaks.
* Core Animation instruments.
* Network instruments.

Use physical devices when evaluating hardware-dependent performance.

# 🗁 Performance Testing Strategy

A practical performance testing strategy includes:

1. Establish baseline measurements.
2. Identify the most expensive operations.
3. Profile the relevant components.
4. Optimize the highest-impact bottleneck.
5. Repeat the same measurements.
6. Verify that functionality remains correct.
7. Test on representative devices.
8. Monitor production performance.

```mermaid
flowchart TD
    A["Establish Baseline"] --> B["Profile Application"]
    B --> C["Identify Bottleneck"]
    C --> D["Apply Optimization"]
    D --> E["Measure Again"]
    E --> F{"Performance Improved?"}
    F -->|Yes| G["Verify Correctness"]
    F -->|No| C
    G --> H["Test on Target Devices"]
```

# 🗁 Common Performance Mistakes

**Premature optimization**

Optimizing code without evidence can increase complexity without improving performance.

**Excessive memoization**

Using `useMemo`, `useCallback`, and `React.memo` everywhere introduces unnecessary complexity and comparison overhead.

**Rendering large lists**

Using ordinary `ScrollView` for thousands of items can consume excessive memory.

**Oversized images**

Loading full-resolution images for small thumbnails wastes memory and network bandwidth.

**Blocking JavaScript execution**

Large synchronous calculations can delay interactions and animations.

**Excessive API requests**

Repeated requests increase latency, server load, and data consumption.

**Ignoring memory cleanup**

Unreleased listeners, timers, and subscriptions can cause memory growth.

**Measuring only in development mode**

Development mode adds overhead and can produce misleading performance results.

**Optimizing without profiling**

Assumptions can lead to changes that do not address the actual bottleneck.

# 🗁 Performance Optimization Checklist

* [ ] Measure startup time.
* [ ] Profile component rendering.
* [ ] Investigate unnecessary re-renders.
* [ ] Optimize large lists.
* [ ] Use appropriately sized images.
* [ ] Reduce unnecessary API requests.
* [ ] Implement pagination where appropriate.
* [ ] Avoid blocking JavaScript execution.
* [ ] Clean up timers and subscriptions.
* [ ] Optimize animation execution.
* [ ] Review memory consumption.
* [ ] Remove unused dependencies.
* [ ] Inspect application bundle size.
* [ ] Test on lower-end devices.
* [ ] Measure release-build performance.
* [ ] Verify Android and iOS behavior independently.

# 🗁 Practical Exercises

**Exercise 1: Component Rendering**

Create a dashboard with multiple components.

Use React Profiler to identify unnecessary rendering and optimize only the components that need it.

**Exercise 2: Large List Optimization**

Create a list containing several thousand records.

Compare:

* ScrollView.
* FlatList.
* FlashList.

Measure scrolling smoothness and memory usage.

**Exercise 3: Image Optimization**

Create a product gallery.

Compare large original images with compressed thumbnails and measure loading performance.

**Exercise 4: Search Optimization**

Implement a search interface with debouncing.

Measure the number of API requests generated while typing.

**Exercise 5: Animation Optimization**

Create an animated card interface.

Compare JavaScript-driven animations with native-driver-supported animations and Reanimated.

**Exercise 6: Memory Management**

Create a component that subscribes to an event source.

Verify that subscriptions are released when the component unmounts.

**Exercise 7: Bundle Optimization**

Inspect the production JavaScript bundle.

Identify large dependencies and remove unnecessary packages.

**Exercise 8: Cross-Platform Profiling**

Profile the same application on Android and iOS.

Compare startup time, memory consumption, and animation responsiveness.

# 🗁 Official Documentation and Resources

* [React Native Performance Overview](https://reactnative.dev/docs/performance)
* [React Native Architecture](https://reactnative.dev/architecture/landing-page)
* [React Native DevTools](https://reactnative.dev/docs/react-native-devtools)
* [React Documentation: React.memo](https://react.dev/reference/react/memo)
* [React Documentation: useMemo](https://react.dev/reference/react/useMemo)
* [React Documentation: useCallback](https://react.dev/reference/react/useCallback)
* [React Native FlatList](https://reactnative.dev/docs/flatlist)
* [Shopify FlashList](https://shopify.github.io/flash-list/)
* [Hermes JavaScript Engine](https://reactnative.dev/docs/hermes)
* [React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/)
* [React Native Gesture Handler](https://docs.swmansion.com/react-native-gesture-handler/)
* [Android Performance](https://developer.android.com/topic/performance)
* [Apple Instruments](https://developer.apple.com/xcode/features/)

# 🗁 Key Takeaways

* Performance optimization improves application responsiveness and resource efficiency.
* React Native applications depend on JavaScript execution and native rendering.
* JavaScript and UI thread bottlenecks can affect responsiveness.
* Frame budgets determine how much time is available to render each frame.
* React Profiler helps identify expensive component rendering.
* `React.memo`, `useMemo`, and `useCallback` should be applied selectively.
* FlatList and FlashList support efficient large-list rendering.
* Image compression and caching reduce unnecessary resource consumption.
* Hermes provides an optimized JavaScript runtime for React Native.
* Efficient animations improve perceived responsiveness.
* Network optimization reduces latency and unnecessary data transfer.
* Proper cleanup prevents resource retention and memory leaks.
* Android Studio Profiler and Xcode Instruments help identify native performance problems.
* Always measure before and after optimization.
* Test performance using release builds and representative physical devices.
