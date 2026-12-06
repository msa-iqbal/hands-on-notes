# React Native

React Native is an open-source framework for building native mobile applications using JavaScript or TypeScript and React. It allows developers to create Android and iOS applications using a shared codebase while rendering native platform components.

React Native combines React's component-based architecture with native mobile capabilities. Developers can build cross-platform applications, integrate platform-specific functionality, and extend applications using native Android and iOS modules.

# 🗁 Overview

React Native provides a development approach that combines reusable components, declarative UI development, and access to native device capabilities.

**Key characteristics:**

* **Cross-platform development:** Build Android and iOS applications from a shared codebase.
* **React architecture:** Use components, props, state, and hooks.
* **Native rendering:** Render platform-native UI components rather than displaying the application inside a WebView.
* **JavaScript and TypeScript:** Develop application logic using either language.
* **Native integration:** Access device capabilities through native APIs and modules.
* **Code sharing:** Reuse business logic, application state, networking, and many UI components.
* **Platform customization:** Implement platform-specific behavior when necessary.

# 🗁 Core Architecture

React Native applications consist of JavaScript or TypeScript code, a rendering system, and native platform functionality.

**Major architectural components:**

| Component | Responsibility |
|---|---|
| React | Component model and application logic |
| JavaScript / TypeScript | Application programming language |
| React Native | Connects React applications with native mobile functionality |
| Hermes | JavaScript engine commonly used by React Native |
| Fabric | Modern rendering system |
| TurboModules | Modern native module system |
| Codegen | Generates type-safe interfaces between JavaScript and native code |
| Android / iOS | Native application platforms |

**Simplified architecture:**

```mermaid
flowchart TD
    A["React Native Application"] --> B["React Components"]
    B --> C["JavaScript / TypeScript"]
    C --> D["React Native Runtime"]
    D --> E["Fabric Renderer"]
    D --> F["TurboModules"]
    E --> G["Native UI Components"]
    F --> H["Native Platform APIs"]
    G --> I["Android / iOS"]
    H --> I
```

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Understand React Native fundamentals and architecture.
* Configure a React Native development environment.
* Create and organize React Native projects.
* Build reusable mobile application components.
* Style interfaces for different screen sizes.
* Implement application navigation.
* Manage application state.
* Integrate native platform APIs.
* Communicate with remote APIs and backend services.
* Store application data locally.
* Handle permissions and device capabilities.
* Write tests and debug application behavior.
* Optimize performance and application reliability.
* Apply mobile application security practices.
* Build and publish Android and iOS applications.

# 🗁 Curriculum Structure

The React Native learning path is organized into the following topics.

|#|Topic|What You'll Learn|
|---|---|---|
|01|React Native Fundamentals|React Native concepts, architecture, rendering model, components, platform integration, and essential development workflows|
|02|Environment Setup|Node.js, package managers, React Native tooling, Android and iOS environments, emulators, simulators, and development setup|
|03|Project Structure|React Native project files, source organization, configuration, dependencies, native projects, and project organization|
|04|Components|Core components, custom components, props, composition, component lifecycle, and reusable UI development|
|05|Styling|StyleSheet, layout, Flexbox, dimensions, responsive design, platform-specific styles, and UI customization|
|06|Navigation|Navigation patterns, stacks, tabs, drawers, deep links, parameters, and navigation state|
|07|State Management|Component state, hooks, context, global state, state libraries, data flow, and state organization|
|08|Platform APIs|Device capabilities, platform-specific APIs, permissions, sensors, storage, and native platform features|
|09|Native Modules|Native modules, native components, platform-specific code, JavaScript-to-native communication, and native integration|
|10|Networking|HTTP communication, API clients, requests, JSON, authentication, connectivity, and network error handling|
|11|Storage|Async storage, secure storage, local databases, caching, data persistence, and storage management|
|12|Permissions|Android and iOS permission models, runtime permissions, protected resources, user consent, and secure handling|
|13|Testing|Unit testing, component testing, integration testing, end-to-end testing, test structure, and application verification|
|14|Performance|Rendering performance, memory, JavaScript execution, startup time, lists, profiling, and optimization|
|15|Debugging|Debugging tools, logs, breakpoints, error handling, native debugging, common issues, and troubleshooting workflows|
|16|Security|Secure storage, authentication, network security, secrets, permissions, data protection, and secure development|
|17|Publishing|Production builds, app signing, release configuration, versioning, store preparation, distribution, and publishing|

# 🗁 Development Tools

The React Native development environment commonly includes:

| Tool | Purpose |
|---|---|
| Node.js | JavaScript runtime for development tools |
| npm / Yarn | Package management |
| React Native CLI | Native React Native project tooling |
| Expo | Framework and tooling for streamlined React Native development |
| Visual Studio Code | Code editor |
| Android Studio | Android SDK, emulator, and native development tools |
| Xcode | iOS SDK, simulator, and native development tools |
| Git | Version control |
| Flipper / React Native DevTools | Application debugging and inspection, depending on the React Native version and setup |

**Development platform requirements:**

* Android development can be performed on Windows, Linux, or macOS.
* Native iOS builds require macOS and Xcode.
* Expo can simplify development workflows, but projects that require custom native code may need native development tooling.

# 🗁 Development Approaches

React Native supports different development workflows.

**Expo workflow:**

* Provides tools and services for React Native development.
* Simplifies project creation and configuration.
* Supports development builds, device testing, and application distribution.
* Provides access to native functionality through supported modules and configuration.

**React Native Community CLI workflow:**

* Provides direct access to native Android and iOS project files.
* Supports custom native integrations.
* Offers greater control over native build configuration.
* Requires more direct management of platform-specific development tools.

Choose an approach based on application requirements, native integration needs, and development experience.

# 🗁 Prerequisites

Before starting this section, you should understand:

* JavaScript fundamentals.
* ES6+ syntax and modern JavaScript features.
* HTML and CSS fundamentals.
* React components, props, state, and hooks.
* Basic TypeScript concepts.
* REST APIs and JSON.
* Git and command-line operations.
* Basic Android and iOS development concepts.

# 🗁 Recommended Learning Path

Follow the curriculum in its defined order:

```mermaid
flowchart TD
    A["React Native Fundamentals"] --> B["Environment Setup"]
    B --> C["Project Structure"]
    C --> D["Components"]
    D --> E["Styling"]
    E --> F["Navigation"]
    F --> G["State Management"]
    G --> H["Platform APIs"]
    H --> I["Native Modules"]
    I --> J["Networking"]
    J --> K["Storage"]
    K --> L["Permissions"]
    L --> M["Testing"]
    M --> N["Performance"]
    N --> O["Debugging"]
    O --> P["Security"]
    P --> Q["Publishing"]
```

# 🗁 Practical Projects

Build progressively more complex applications while studying the topics.

| Project | Concepts Practiced |
|---|---|
| Counter Application | Components, props, and state |
| Calculator | Event handling, state, and reusable components |
| Todo Application | Lists, forms, and local storage |
| Weather Application | API integration and asynchronous operations |
| Expense Tracker | State management, navigation, and persistence |
| Authentication Application | Forms, authentication, and secure storage |
| E-commerce Application | Navigation, API integration, product lists, and cart management |
| Chat Application | Real-time communication, notifications, and application state |

# 🗁 Best Practices

* Prefer reusable, focused components.
* Use TypeScript for maintainable and type-safe applications.
* Separate UI components, business logic, and data access.
* Use appropriate state management instead of unnecessary global state.
* Follow platform-specific design conventions.
* Handle loading states, errors, and network failures.
* Avoid unnecessary component re-renders.
* Secure authentication credentials and sensitive application data.
* Request device permissions only when necessary.
* Test applications on physical devices and emulators.
* Keep dependencies updated and review their security implications.
* Follow official React Native and platform documentation.

# 🗁 Official Documentation and Resources

* [React Native Documentation](https://reactnative.dev/docs/getting-started)
* [React Documentation](https://react.dev/learn)
* [Expo Documentation](https://docs.expo.dev/)
* [TypeScript Documentation](https://www.typescriptlang.org/docs/)
* [Android Developers](https://developer.android.com/)
* [Apple Developer Documentation](https://developer.apple.com/documentation/)
* [React Navigation Documentation](https://reactnavigation.org/docs/getting-started/)

# 🗁 Expected Outcome

After completing the React Native curriculum, you should be able to design, develop, test, optimize, secure, and publish production-oriented cross-platform mobile applications using React Native, JavaScript or TypeScript, and native platform capabilities.
