# React Native Native Modules

Native modules allow React Native applications to access native platform functionality implemented in Java, Kotlin, Objective-C, Swift, C++, or other native languages.

JavaScript and TypeScript provide the application logic, while native modules expose platform capabilities that are not directly available through React Native's built-in APIs.

Native modules are particularly useful when an application needs:

* Hardware integration.
* Custom operating system functionality.
* Third-party native SDKs.
* High-performance operations.
* Existing Android or iOS libraries.
* Platform-specific services.
* Native functionality unavailable through JavaScript packages.

Understanding native modules is essential when developing advanced React Native applications or extending the framework beyond its built-in capabilities.

# 🗁 Understanding Native Modules

A native module is a native implementation exposed to JavaScript through a defined interface.

For example, an Android application might need to access a device-specific service implemented in Kotlin. A native module can expose that functionality so JavaScript can invoke it.

```mermaid
flowchart TD
    A["React Native Application"] --> B["JavaScript / TypeScript"]
    B --> C["Native Module Interface"]
    C --> D["React Native Native Runtime"]
    D --> E["Android Implementation"]
    D --> F["iOS Implementation"]
    E --> G["Android System APIs"]
    F --> H["iOS System APIs"]
```

A native module generally contains:

* A JavaScript-facing API.
* Native implementation code.
* Platform-specific configuration.
* Registration or discovery mechanisms.
* Type definitions where applicable.

# 🗁 Why Native Modules Are Needed

React Native provides many built-in capabilities, but not every operating system feature is available through its core APIs.

Native modules address these limitations.

**Hardware integration**

Access specialized hardware features such as Bluetooth devices, biometric sensors, or custom peripherals.

**Native SDK integration**

Integrate existing Android and iOS SDKs into a React Native application.

**Performance optimization**

Implement computationally expensive operations in native code when JavaScript is not appropriate.

**Platform-specific functionality**

Expose functionality available only through Android or iOS APIs.

**Legacy system integration**

Reuse existing native application code instead of rewriting every feature in JavaScript.

# 🗁 Native Module Architecture

React Native's New Architecture introduces a modern native module system based on TurboModules.

The architecture includes several important components:

| Component | Responsibility |
|---|---|
| JavaScript specification | Defines the module interface |
| Codegen | Generates platform integration code |
| TurboModule | Provides the native module implementation interface |
| JSI | Enables direct interaction between JavaScript and native runtime objects |
| Native implementation | Executes platform-specific functionality |

Simplified architecture:

```mermaid
flowchart TD
    A["TypeScript Specification"] --> B["React Native Codegen"]
    B --> C["Generated Native Interfaces"]
    C --> D["TurboModule Implementation"]
    D --> E["Android Native Code"]
    D --> F["iOS Native Code"]
    G["JavaScript Application"] --> H["TurboModule Registry"]
    H --> D
```

The JavaScript specification describes the expected interface. Codegen generates the necessary integration code for supported native platforms.

# 🗁 React Native Architecture Generations

React Native has evolved through different native integration approaches.

**Legacy Native Modules**

The older architecture uses a bridge-based communication model between JavaScript and native code.

Characteristics:

* Asynchronous communication.
* Serialized messages.
* Native module registration.
* Bridge-based event communication.

**New Architecture**

The New Architecture introduces:

* JSI.
* TurboModules.
* Fabric Renderer.
* Codegen.
* Improved native integration.
* Better support for synchronous native interactions where appropriate.

Comparison:

| Feature | Legacy Architecture | New Architecture |
|---|---|---|
| Native modules | Legacy Native Modules | TurboModules |
| Communication | Asynchronous bridge | JSI-based integration |
| Interface definition | Traditionally manual | Codegen specifications |
| Native rendering | Legacy renderer | Fabric |
| Type integration | Limited generated integration | Generated interfaces |
| Initialization | Commonly eager | Supports lazy module loading |

The New Architecture is the modern direction for React Native development.

# 🗁 JSI Fundamentals

JavaScript Interface (JSI) is a core part of React Native's New Architecture.

It provides an interface for JavaScript runtime interaction with native C++ objects.

Previously, JavaScript and native modules primarily communicated through a serialized asynchronous bridge.

JSI provides a more direct interaction model.

**Legacy communication:**

```mermaid
flowchart LR
    A["JavaScript"] --> B["Serialized Message"]
    B --> C["Bridge Queue"]
    C --> D["Native Module"]
    D --> E["Native Result"]
    E --> C
    C --> F["JavaScript Callback"]
```

**JSI-based interaction:**

```mermaid
flowchart LR
    A["JavaScript Runtime"] <--> B["JSI Interface"]
    B <--> C["Native C++ Objects"]
    C <--> D["Platform Implementation"]
```

JSI itself is not a replacement for every native module API. It is an underlying interface that enables the New Architecture's native integration capabilities.

# 🗁 TurboModules

TurboModules are the New Architecture's native module system.

They provide a modern way to expose native functionality to JavaScript.

Important characteristics:

* Codegen-based interface generation.
* Lazy module loading.
* JSI integration.
* Stronger interface contracts.
* Platform-specific native implementations.
* Improved integration with the New Architecture.

A TurboModule typically consists of:

1. A typed JavaScript specification.
2. Generated native interfaces.
3. An Android implementation.
4. An iOS implementation.
5. Module registration and configuration.

# 🗁 Codegen

Codegen automatically generates native integration code from JavaScript or TypeScript specifications.

This reduces manually maintained native interface code and helps ensure that JavaScript declarations match native implementations.

A specification typically:

* Defines a module name.
* Declares methods.
* Specifies parameter types.
* Defines return types.
* Declares event interfaces where supported.

For TurboModules, specifications commonly use the `TurboModuleRegistry` interface.

# 🗁 Creating a Native Module Project

The exact setup depends on whether the project uses:

* Bare React Native.
* Expo with Continuous Native Generation.
* An existing native Android and iOS project.

For a bare React Native project, native module development generally requires Android and iOS native project directories.

Example structure:

```text
my-app/
├── android/
│   └── app/
│       └── src/
│           └── main/
│               └── java/
├── ios/
│   └── MyApp/
├── src/
│   └── App.tsx
├── specs/
│   └── NativeCalculator.ts
├── package.json
└── react-native.config.js
```

A reusable native module library may have a different structure from an application-level native module.

# 🗁 Defining a TurboModule Specification

Consider a simple native calculator module that adds two numbers.

Create:

`specs/NativeCalculator.ts`

```tsx
import type {
  TurboModule
} from 'react-native';

import {
  TurboModuleRegistry
} from 'react-native';

export interface Spec extends TurboModule {
  add(a: number, b: number): number;
}

export default TurboModuleRegistry.getEnforcing<Spec>(
  'NativeCalculator'
);
```

The specification defines the JavaScript contract.

The `getEnforcing()` method retrieves the registered native module and throws an error if it cannot be found.

The module name must match the native module registration name.

# 🗁 Configuring Codegen

Add Codegen configuration to `package.json`.

```json
{
  "codegenConfig": {
    "name": "NativeCalculatorSpec",
    "type": "modules",
    "jsSrcsDir": "specs",
    "android": {
      "javaPackageName": "com.myapp.calculator"
    }
  }
}
```

The configuration identifies:

* The generated specification name.
* The module category.
* The directory containing specifications.
* The Android Java package.

The generated iOS and Android integration code depends on the React Native version and project configuration.

# 🗁 Implementing a TurboModule on Android

Android native implementations are commonly written in Kotlin or Java.

The generated specification provides the interface that the native module must implement.

A simplified Kotlin implementation looks like this:

```kotlin
package com.myapp.calculator

import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.module.annotations.ReactModule

import com.facebook.fbreact.specs.NativeCalculatorSpec

@ReactModule(name = NativeCalculatorSpec.NAME)
class NativeCalculatorModule(
    reactContext: ReactApplicationContext
) : NativeCalculatorSpec(reactContext) {

    override fun getName(): String {
        return NativeCalculatorSpec.NAME
    }

    override fun add(a: Double, b: Double): Double {
        return a + b
    }
}
```

The exact generated class names, constructors, method signatures, and package imports depend on the React Native version and generated Codegen output.

The native module must also be discoverable by the application's Android native module registration mechanism.

# 🗁 Implementing a TurboModule on iOS

iOS native implementations commonly use Objective-C++ or Objective-C integration with Swift implementation code where appropriate.

A simplified Objective-C++ implementation may look like this:

```objc
#import "NativeCalculator.h"

@implementation NativeCalculator

RCT_EXPORT_MODULE(NativeCalculator)

- (double)add:(double)a b:(double)b
{
  return a + b;
}

@end
```

This illustrates the native method implementation concept. A complete TurboModule implementation must conform to the generated specification and the registration conventions of the React Native version being used.

For New Architecture modules, follow the generated iOS interface and module registration requirements rather than assuming that a legacy `RCT_EXPORT_MODULE` implementation alone is sufficient.

# 🗁 Calling a Native Module from JavaScript

After implementing and registering the native module, import it from JavaScript.

```tsx
import NativeCalculator from './specs/NativeCalculator';

function calculate() {
  const result = NativeCalculator.add(10, 20);

  console.log(result);
}
```

Expected result:

```text
30
```

The JavaScript API remains independent of whether the underlying implementation uses Kotlin, Java, Objective-C++, or another native language.

# 🗁 Legacy Native Modules

Existing React Native projects and third-party libraries may still use the legacy Native Modules API.

Legacy modules typically use platform-specific native classes and registration mechanisms.

**Android legacy module**

A simplified Java example:

```java
package com.myapp;

import com.facebook.react.bridge.ReactApplicationContext;
import com.facebook.react.bridge.ReactContextBaseJavaModule;
import com.facebook.react.bridge.ReactMethod;

public class CalculatorModule extends ReactContextBaseJavaModule {

    CalculatorModule(ReactApplicationContext context) {
        super(context);
    }

    @Override
    public String getName() {
        return "Calculator";
    }

    @ReactMethod
    public void add(int a, int b) {
        int result = a + b;

        System.out.println(result);
    }
}
```

This example illustrates the legacy module API. It does not return the result to JavaScript.

A production implementation should use an appropriate return mechanism, such as a Promise or callback.

**JavaScript access to a legacy module:**

```tsx
import {
  NativeModules
} from 'react-native';

const {
  Calculator
} = NativeModules;

Calculator.add(10, 20);
```

The module must be registered with the Android React Native package system.

# 🗁 Native Module Registration

Native modules must be discoverable by React Native.

Registration differs between legacy modules and TurboModules.

**Legacy Android registration**

A legacy Android module is generally exposed through a `ReactPackage` implementation.

Simplified example:

```java
public class CalculatorPackage implements ReactPackage {

    @Override
    public List<NativeModule> createNativeModules(
        ReactApplicationContext context
    ) {
        return Arrays.<NativeModule>asList(
            new CalculatorModule(context)
        );
    }

    @Override
    public List<ViewManager> createViewManagers(
        ReactApplicationContext context
    ) {
        return Collections.emptyList();
    }
}
```

The package must be included in the application's native package configuration.

**TurboModule registration**

TurboModules use the New Architecture's generated specifications and module discovery mechanisms.

The exact registration process depends on the project template and React Native version.

# 🗁 Native Module Data Types

Native modules must convert data between JavaScript and native representations.

Common types include:

| JavaScript Type | Native Representation |
|---|---|
| `string` | Java/Kotlin String, Objective-C NSString |
| `number` | Java/Kotlin numeric types, Objective-C numeric types |
| `boolean` | Java/Kotlin Boolean, Objective-C BOOL |
| `object` | Native map or structured object |
| `array` | Native array or collection |
| `null` | Nullable native value |

Type compatibility is important when defining module specifications.

Avoid exposing ambiguous data structures. Use explicit types and validate values at the native boundary.

# 🗁 Promise-Based Native Methods

Many native operations are asynchronous.

Examples:

* Reading device information.
* Accessing hardware.
* Querying native databases.
* Communicating with external services.
* Performing operating system operations.

A Promise-based API allows JavaScript to await the result.

**JavaScript specification:**

```tsx
import type {
  TurboModule
} from 'react-native';

import {
  TurboModuleRegistry
} from 'react-native';

export interface Spec extends TurboModule {
  getDeviceName(): Promise<string>;
}

export default TurboModuleRegistry.getEnforcing<Spec>(
  'NativeDevice'
);
```

**JavaScript usage:**

```tsx
import NativeDevice from './specs/NativeDevice';

async function loadDeviceName() {
  try {
    const name = await NativeDevice.getDeviceName();

    console.log(name);
  } catch (error) {
    console.error(error);
  }
}
```

The native implementation must match the Promise-based method contract generated from the specification.

# 🗁 Native Events

Native modules sometimes need to notify JavaScript when something happens.

Examples:

* Bluetooth connection changes.
* Hardware sensor updates.
* Device status changes.
* Native service events.
* Background operation results.

The New Architecture supports event-based module specifications.

A simplified specification:

```tsx
import type {
  TurboModule
} from 'react-native';

import {
  TurboModuleRegistry
} from 'react-native';

import type {
  CodegenTypes
} from 'react-native';

export interface Spec extends TurboModule {
  readonly onDeviceStatusChanged:
    CodegenTypes.EventEmitter<string>;
}

export default TurboModuleRegistry.getEnforcing<Spec>(
  'NativeDevice'
);
```

JavaScript can subscribe to the event:

```tsx
import React, {
  useEffect
} from 'react';

import NativeDevice from './specs/NativeDevice';

function DeviceStatusListener() {
  useEffect(() => {
    const subscription =
      NativeDevice.onDeviceStatusChanged(status => {
        console.log('Device status:', status);
      });

    return () => {
      subscription.remove();
    };
  }, []);

  return null;
}

export default DeviceStatusListener;
```

The native implementation must emit the event using the generated event interface.

Always remove event subscriptions when the component no longer needs them.

# 🗁 Native UI Components

Native modules expose functionality, while native UI components expose actual native interface elements.

React Native's New Architecture uses Fabric for native rendering.

Examples of native UI components:

* Maps.
* Camera previews.
* Video players.
* Native charts.
* Specialized input controls.
* Platform-specific widgets.

The distinction:

| Feature | Native Module | Native UI Component |
|---|---|---|
| Main purpose | Expose native functionality | Render native interface elements |
| Typical usage | Device services and SDKs | Native views and controls |
| New Architecture equivalent | TurboModule | Fabric Native Component |
| Example | Battery information | Native camera preview |

A native module may control a native service without displaying a UI component.

# 🗁 Fabric Native Components

Fabric is React Native's New Architecture renderer.

Fabric Native Components allow React Native applications to integrate native views into the React component hierarchy.

A native component typically requires:

* A JavaScript component specification.
* Codegen configuration.
* Native Android implementation.
* Native iOS implementation.
* View property definitions.
* Event definitions where required.

Use Fabric Native Components when a feature needs to render a native view rather than simply expose native functionality.

# 🗁 Expo Native Modules

Expo provides tools for developing native modules and integrating native functionality into Expo applications.

Expo Modules API provides a structured way to create native modules using Kotlin and Swift.

This is particularly useful when:

* Building Expo applications.
* Creating reusable native functionality.
* Integrating native SDKs.
* Maintaining Android and iOS implementations.
* Supporting Expo development workflows.

Expo native modules are distinct from the React Native TurboModule API, although both integrate native functionality with React Native applications.

# 🗁 Creating an Expo Native Module

Expo provides a module generator.

Run:

```bash
npx create-expo-module@latest
```

The generator creates a native module project with the required configuration and platform-specific implementation structure.

A typical module structure resembles:

```text
my-native-module/
├── android/
│   └── src/
│       └── main/
│           └── java/
├── ios/
│   └── MyNativeModule.podspec
├── src/
│   └── index.ts
├── expo-module.config.json
└── package.json
```

The exact generated structure depends on the Expo module template.

# 🗁 Expo Module JavaScript Interface

The JavaScript interface defines how application code interacts with the module.

Example:

```tsx
import {
  requireNativeModule
} from 'expo-modules-core';

const MyNativeModule =
  requireNativeModule('MyNativeModule');

export function getNativeMessage(): string {
  return MyNativeModule.getNativeMessage();
}
```

The module name must match the native module definition.

# 🗁 Expo Module Android Implementation

Expo Modules API uses Kotlin for Android module implementations.

A simplified implementation:

```kotlin
package expo.modules.mynativemodule

import expo.modules.kotlin.modules.Module
import expo.modules.kotlin.modules.ModuleDefinition

class MyNativeModule : Module() {

    override fun definition() = ModuleDefinition {

        Name("MyNativeModule")

        Function("getNativeMessage") {
            "Hello from Android"
        }
    }
}
```

The `Name` declaration identifies the native module, while `Function` exposes a native function to JavaScript.

# 🗁 Expo Module iOS Implementation

Expo Modules API commonly uses Swift for iOS implementations.

Example:

```swift
import ExpoModulesCore

public class MyNativeModule: Module {

  public func definition() -> ModuleDefinition {
    Name("MyNativeModule")

    Function("getNativeMessage") {
      return "Hello from iOS"
    }
  }
}
```

The JavaScript-facing API can remain consistent across Android and iOS while the native implementations differ.

# 🗁 Expo Modules Configuration

Expo modules use configuration metadata to identify native platform implementations.

Example:

```json
{
  "platforms": [
    "apple",
    "android"
  ],
  "apple": {
    "modules": [
      "MyNativeModule"
    ]
  },
  "android": {
    "modules": [
      "expo.modules.mynativemodule.MyNativeModule"
    ]
  }
}
```

The actual configuration should follow the structure generated by the Expo module tooling.

# 🗁 Native Module Development with Expo

Expo applications can use native modules in different environments.

**Expo Go**

Expo Go includes a predefined set of native modules.

It cannot automatically load arbitrary custom native code added to an application.

**Development builds**

Development builds include the native dependencies configured for the application.

They support custom native modules that are not included in Expo Go.

**Continuous Native Generation**

Expo Continuous Native Generation can generate native Android and iOS projects from application configuration and installed native dependencies.

When native configuration changes, regenerate or rebuild the native application as required.

# 🗁 Native Module Testing

Native modules should be tested at multiple levels.

**JavaScript unit testing**

Test the JavaScript-facing API using mocks.

Example:

```tsx
jest.mock('./specs/NativeCalculator', () => ({
  __esModule: true,
  default: {
    add: jest.fn((a, b) => a + b)
  }
}));

import NativeCalculator from './specs/NativeCalculator';

describe('NativeCalculator', () => {
  it('adds two numbers', () => {
    expect(
      NativeCalculator.add(10, 20)
    ).toBe(30);
  });
});
```

**Native implementation testing**

Test platform-specific code using the relevant native testing frameworks.

Examples:

* JUnit for Android.
* XCTest for iOS.

**Integration testing**

Verify that JavaScript can communicate with the compiled native implementation.

**Physical device testing**

Test hardware-dependent functionality on actual devices.

# 🗁 Debugging Native Modules

Native module errors can originate from either the JavaScript or native side.

Common debugging tools:

| Platform | Tools |
|---|---|
| Android | Android Studio, Logcat |
| iOS | Xcode, Console |
| JavaScript | React Native DevTools |
| Build system | Gradle, Xcode Build System |
| Expo | Expo CLI and development builds |

Useful debugging practices:

* Check native build logs.
* Verify module registration.
* Confirm module names match.
* Inspect generated Codegen interfaces.
* Verify platform-specific dependencies.
* Check permission configuration.
* Rebuild after native changes.
* Test both Android and iOS implementations.

# 🗁 Common Native Module Errors

**Native module not found**

Possible causes:

* Incorrect module name.
* Missing registration.
* Native dependency not installed.
* Application not rebuilt after installation.

**Codegen errors**

Possible causes:

* Invalid specification.
* Unsupported type.
* Incorrect Codegen configuration.
* Mismatch between generated and implemented interfaces.

**Android compilation errors**

Possible causes:

* Incorrect package declarations.
* Missing dependencies.
* Gradle incompatibility.
* Incorrect generated interface implementation.

**iOS compilation errors**

Possible causes:

* Missing CocoaPods dependencies.
* Incorrect module configuration.
* Swift or Objective-C++ integration problems.
* Incompatible native SDK versions.

**Works on one platform only**

Possible causes:

* Missing platform implementation.
* Different native API behavior.
* Platform-specific permission configuration.
* Inconsistent module registration.

# 🗁 Native Module Security

Native modules often interact with sensitive operating system functionality.

Security considerations include:

* Validate all JavaScript inputs.
* Enforce permission checks in native code where necessary.
* Avoid exposing unnecessary system capabilities.
* Protect sensitive data.
* Avoid logging credentials or personal information.
* Validate data received from external native SDKs.
* Handle unexpected native exceptions.
* Use secure storage for credentials.
* Apply appropriate access restrictions.
* Keep native dependencies updated.

Never assume JavaScript validation alone provides sufficient security for sensitive native operations.

# 🗁 Performance Considerations

Native modules can improve performance, but they should be designed carefully.

Important considerations:

**Minimize unnecessary communication**

Avoid excessive JavaScript-to-native calls.

**Use appropriate asynchronous operations**

Long-running operations should not block critical application execution.

**Avoid unnecessary data transfer**

Transfer only the data required by JavaScript.

**Manage native resources**

Release resources, listeners, and hardware sessions when no longer needed.

**Avoid blocking the UI thread**

Expensive native operations should execute on appropriate background threads.

**Profile before optimizing**

Measure actual performance instead of assuming native code is always faster.

# 🗁 Native Module Best Practices

* Prefer React Native core APIs when they satisfy the requirement.
* Check existing maintained libraries before writing custom native code.
* Use TurboModules for new React Native New Architecture integrations.
* Use Expo Modules API when it fits the Expo development environment.
* Define clear and strongly typed interfaces.
* Keep Android and iOS APIs consistent where practical.
* Use asynchronous operations for long-running tasks.
* Handle errors explicitly.
* Validate data at the native boundary.
* Manage event subscriptions and native resources.
* Test each platform independently.
* Keep native dependencies compatible with the React Native version.
* Document installation and configuration requirements.
* Rebuild the application after native code changes.
* Avoid exposing unnecessary native functionality.

# 🗁 Practical Exercises

**Exercise 1: Native Calculator**

Create a native calculator module.

Requirements:

* Define an interface in TypeScript.
* Implement addition on Android.
* Implement addition on iOS.
* Call the module from JavaScript.
* Test the result on both platforms.

**Exercise 2: Native Device Information**

Create a module that exposes:

* Device name.
* Manufacturer.
* Operating system.
* Operating system version.

Return the information through an asynchronous API.

**Exercise 3: Native Vibration Module**

Create a module that exposes:

* Basic vibration.
* Vibration duration.
* Stop vibration.

Implement the functionality separately for Android and iOS.

**Exercise 4: Native Event Emitter**

Create a module that emits device status updates.

Requirements:

* Define a native event.
* Subscribe from JavaScript.
* Display incoming values.
* Remove listeners when the component unmounts.

**Exercise 5: Expo Native Module**

Generate an Expo native module.

Requirements:

* Implement a Kotlin function.
* Implement a Swift function.
* Expose a shared JavaScript interface.
* Test using a development build.

**Exercise 6: Native SDK Integration**

Integrate an existing native SDK.

Requirements:

* Add Android dependencies.
* Configure iOS dependencies.
* Expose SDK functionality to JavaScript.
* Handle initialization errors.
* Test both platforms.

# 🗁 Official Documentation and Resources

* [React Native New Architecture](https://reactnative.dev/architecture/landing-page)
* [React Native Native Platform](https://reactnative.dev/docs/native-platform)
* [React Native Turbo Native Modules](https://reactnative.dev/docs/turbo-native-modules-introduction)
* [React Native JSI](https://reactnative.dev/architecture/landing-page#javascript-interface-jsi)
* [React Native Codegen](https://reactnative.dev/docs/the-new-architecture/what-is-codegen)
* [React Native Fabric](https://reactnative.dev/architecture/fabric-renderer)
* [React Native Native Modules Introduction](https://reactnative.dev/docs/native-modules-intro)
* [Expo Modules API](https://docs.expo.dev/modules/overview/)
* [Expo Module API Reference](https://docs.expo.dev/modules/module-api/)
* [Expo Native Module Tutorial](https://docs.expo.dev/modules/get-started/)
* [Android Developer Documentation](https://developer.android.com/docs)
* [Apple Developer Documentation](https://developer.apple.com/documentation/)

# 🗁 Key Takeaways

* Native modules expose platform functionality to React Native applications.
* Native implementations can be written in Kotlin, Java, Swift, Objective-C, or C++.
* JSI enables direct interaction between JavaScript and native runtime objects.
* TurboModules are the New Architecture's native module system.
* Codegen generates native integration code from typed specifications.
* Legacy Native Modules remain relevant to existing projects and libraries.
* Fabric Native Components integrate native views into React Native interfaces.
* Expo Modules API provides an alternative approach for building native functionality in Expo projects.
* Native modules can expose synchronous operations, asynchronous methods, and events where supported.
* Android and iOS implementations may require different native code.
* Native module development requires native build configuration and platform testing.
* Performance, security, resource management, and error handling are essential considerations.
