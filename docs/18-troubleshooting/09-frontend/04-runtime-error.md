# Frontend Runtime Error

A frontend runtime error occurs when JavaScript or TypeScript code fails during application execution.

Unlike build errors, which prevent an application from compiling, runtime errors occur after the application has started executing. They may happen during initial page loading, user interactions, API responses, component rendering, or background operations.

Runtime errors can cause:

* Application crashes.
* Components failing to render.
* Blank or partially rendered pages.
* Broken buttons and interactions.
* Failed form submissions.
* Unexpected application behavior.
* Unhandled promise rejections.
* State inconsistencies.
* Browser console errors.

Common examples include:

```text
Uncaught TypeError: Cannot read properties of undefined
```

```text
ReferenceError: user is not defined
```

```text
RangeError: Maximum call stack size exceeded
```

```text
Uncaught (in promise) Error: Request failed
```

```text
TypeError: Failed to fetch
```

Runtime troubleshooting requires identifying the failing operation, understanding the execution context, and tracing the error to its source.

# 🗁 Common Causes

| Cause | Description |
|---|---|
| Undefined values | Code accesses properties of an undefined variable |
| Null references | Code attempts to use a null object |
| Incorrect data types | An operation receives an unexpected value |
| Missing variables | Code references an undeclared identifier |
| Invalid function calls | Code attempts to call a non-function value |
| Asynchronous failures | Promises reject without proper handling |
| API response problems | Application assumes a response has a particular structure |
| State management issues | Components use invalid or outdated state |
| Event handler errors | User interactions trigger failing code |
| Infinite recursion | Functions repeatedly call themselves |
| Excessive recursion | The call stack limit is exceeded |
| Invalid DOM operations | Code accesses missing or unavailable DOM elements |
| Component lifecycle problems | Code executes at an inappropriate lifecycle stage |
| Browser compatibility | Code depends on unsupported browser features |
| Third-party library failures | External libraries throw exceptions |
| Incorrect environment variables | Runtime configuration contains missing or invalid values |
| Race conditions | Operations complete in an unexpected order |

# 🗁 Understand Frontend Runtime Errors

A frontend application passes through several stages during execution.

```mermaid
flowchart TD
    A["Browser Loads Application"] --> B["JavaScript Execution"]
    B --> C["Component Initialization"]
    C --> D["Application Rendering"]
    D --> E["User Interaction"]
    E --> F["State and API Operations"]
    F --> G["Application Continues"]
    B --> H["Runtime Exception"]
    C --> H
    D --> H
    E --> H
    F --> H
    H --> I["Error Logging and Diagnosis"]
    I --> J["Identify Root Cause"]
    J --> K["Apply Correction"]
    K --> L["Retest Application"]
```

An exception can originate from application code, framework code, browser APIs, or third-party dependencies.

The browser console and stack trace help identify where execution failed.

# 🗁 Initial Diagnosis

Start by reproducing the error and recording the exact circumstances.

Open the affected application in a browser and press:

```text
F12
```

Alternatively:

```text
Ctrl + Shift + I
```

Open the **Console** tab.

Look for:

* Red error messages.
* Unhandled promise rejections.
* Failed network requests.
* Component rendering errors.
* JavaScript exceptions.
* Repeated errors.
* Warnings that indicate incorrect application behavior.

Record the following information:

| Diagnostic information | Purpose |
|---|---|
| Error message | Identifies the failure |
| Error type | Helps classify the problem |
| Stack trace | Identifies the execution path |
| Source file | Locates the relevant code |
| Line and column | Narrows down the failing statement |
| Browser | Helps identify compatibility issues |
| User action | Helps reproduce the error |
| Network activity | Identifies related API failures |
| Application state | Helps understand the execution context |
| Environment | Distinguishes development and production behavior |

Do not immediately modify code based on the first error message. Identify the earliest relevant exception and investigate its source.

# 🗁 Read the Browser Console

The browser console is one of the primary tools for diagnosing frontend runtime problems.

Example:

```text
Uncaught TypeError: Cannot read properties of undefined
    at renderUser (UserProfile.jsx:18:24)
    at UserProfile (UserProfile.jsx:32:12)
```

This indicates that an operation attempted to access a property of an undefined value.

The stack trace provides:

* Function name.
* Source file.
* Line number.
* Column number.
* Execution sequence.

Open the referenced source location in Developer Tools.

Inspect the variables involved in the failing statement.

For example:

```javascript
function renderUser(user) {
    return user.profile.name;
}
```

If `user.profile` is undefined, accessing `name` causes a runtime error.

Correct the implementation according to the expected data contract:

```javascript
function renderUser(user) {
    if (!user || !user.profile) {
        return "Profile unavailable";
    }

    return user.profile.name;
}
```

A defensive check should reflect the application's actual requirements rather than silently hiding invalid data.

# 🗁 Fix Undefined and Null References

JavaScript distinguishes between `undefined` and `null`.

* `undefined` commonly represents a missing or uninitialized value.
* `null` represents an intentional absence of an object value.

Example:

```javascript
const user = undefined;

console.log(user.name);
```

Result:

```text
TypeError: Cannot read properties of undefined
```

Another example:

```javascript
const user = null;

console.log(user.name);
```

Result:

```text
TypeError: Cannot read properties of null
```

Use appropriate validation.

```javascript
function getUserName(user) {
    if (!user) {
        return "Unknown";
    }

    return user.name;
}
```

Optional chaining can safely access nested properties:

```javascript
const userName = user?.profile?.name;
```

Nullish coalescing can provide a fallback:

```javascript
const userName = user?.profile?.name ?? "Unknown";
```

Understand the difference between logical OR and nullish coalescing.

```javascript
const count = 0;

console.log(count || 10);
console.log(count ?? 10);
```

Output:

```text
10
0
```

Use `??` when valid values such as `0`, `false`, or an empty string should not trigger the fallback.

# 🗁 Fix ReferenceError

A `ReferenceError` occurs when JavaScript references an identifier that cannot be resolved in the current execution context.

Example:

```javascript
function calculateTotal() {
    return price * quantity;
}

console.log(calculateTotal());
```

If `price` and `quantity` are not declared in an accessible scope, the function throws a `ReferenceError`.

Correct implementation:

```javascript
function calculateTotal(price, quantity) {
    return price * quantity;
}

console.log(calculateTotal(100, 5));
```

Check:

* Variable declarations.
* Function parameters.
* Variable scope.
* Import statements.
* Spelling and capitalization.
* Module boundaries.
* Temporal dead zone behavior.

Example of temporal dead zone:

```javascript
console.log(userName);

const userName = "Alice";
```

The variable exists in the lexical scope but cannot be accessed before its initialization.

Correct:

```javascript
const userName = "Alice";

console.log(userName);
```

# 🗁 Fix TypeError

A `TypeError` occurs when an operation is performed on a value that does not support that operation.

Example:

```javascript
const user = {
    name: "Alice"
};

user.getName();
```

The `getName` property does not exist as a function.

Correct:

```javascript
const user = {
    name: "Alice",

    getName() {
        return this.name;
    }
};

console.log(user.getName());
```

Other common TypeError situations include:

```javascript
const value = 10;

value.map(item => item);
```

A number does not provide an array's `map()` method.

Check the actual value:

```javascript
console.log(typeof value);
console.log(value);
```

For arrays:

```javascript
if (Array.isArray(items)) {
    items.forEach(item => {
        console.log(item);
    });
}
```

For functions:

```javascript
if (typeof callback === "function") {
    callback();
}
```

Do not use type checks as a substitute for understanding why the unexpected value was supplied.

# 🗁 Fix RangeError

A `RangeError` occurs when an operation receives a value outside its valid range or exceeds a runtime limit.

Example:

```javascript
function process() {
    process();
}

process();
```

This creates infinite recursion and eventually causes:

```text
RangeError: Maximum call stack size exceeded
```

Correct the recursion with a termination condition:

```javascript
function process(count) {
    if (count <= 0) {
        return;
    }

    console.log(count);

    process(count - 1);
}

process(5);
```

Other possible causes include:

* Excessively deep recursion.
* Invalid array lengths.
* Invalid numeric ranges.
* Repeated recursive component rendering.
* Circular function calls.

When processing large datasets, consider iterative algorithms instead of deep recursion.

# 🗁 Fix Unhandled Promise Rejections

Asynchronous JavaScript operations can fail after the initial function has returned.

Example:

```javascript
async function loadUser() {
    const response = await fetch("/api/user");

    const user = await response.json();

    return user;
}

loadUser();
```

If the request fails or JSON parsing throws an error, the promise can reject without being handled.

Use `try...catch`:

```javascript
async function loadUser() {
    try {
        const response = await fetch("/api/user");

        if (!response.ok) {
            throw new Error(
                `Request failed: ${response.status}`
            );
        }

        const user = await response.json();

        return user;
    } catch (error) {
        console.error("Unable to load user:", error);

        throw error;
    }
}
```

Handle the rejection at the calling location when appropriate:

```javascript
loadUser().catch(error => {
    console.error("User loading failed:", error);
});
```

For multiple asynchronous operations, use appropriate promise handling.

```javascript
async function loadDashboard() {
    try {
        const [users, reports] = await Promise.all([
            fetch("/api/users"),
            fetch("/api/reports")
        ]);

        if (!users.ok || !reports.ok) {
            throw new Error("Dashboard request failed");
        }

        return {
            users: await users.json(),
            reports: await reports.json()
        };
    } catch (error) {
        console.error("Dashboard error:", error);

        throw error;
    }
}
```

Remember that `fetch()` normally resolves for HTTP error responses such as `404` and `500`. Check `response.ok` or the status code explicitly.

# 🗁 Debug API Response Errors

Frontend code frequently assumes that API responses always contain valid data.

Example:

```javascript
const response = await fetch("/api/users");

const data = await response.json();

console.log(data.users.length);
```

This can fail when:

* The API returns an error response.
* The response body is empty.
* The response is not valid JSON.
* The `users` property is missing.
* The API returns a different data structure.
* The server returns an unexpected content type.

Inspect the request in the browser's **Network** tab.

Check:

* Request URL.
* HTTP method.
* Status code.
* Request headers.
* Response headers.
* Response body.
* Request payload.
* Timing.
* Redirect behavior.

Use explicit response validation:

```javascript
async function fetchUsers() {
    const response = await fetch("/api/users");

    if (!response.ok) {
        throw new Error(
            `HTTP error: ${response.status}`
        );
    }

    const contentType = response.headers.get("content-type");

    if (!contentType?.includes("application/json")) {
        throw new Error("Expected a JSON response");
    }

    const data = await response.json();

    if (!Array.isArray(data.users)) {
        throw new Error("Invalid users response");
    }

    return data.users;
}
```

Validate data at application boundaries instead of assuming external data always matches internal types.

# 🗁 Debug Asynchronous Race Conditions

A race condition occurs when the result of an operation depends on the timing or ordering of concurrent operations.

Consider a search interface:

1. The user searches for `app`.
2. A request starts.
3. The user changes the search to `apple`.
4. Another request starts.
5. The `apple` response arrives first.
6. The older `app` response arrives afterward.

The older response may overwrite the newer result.

One solution is to cancel the previous request:

```javascript
let controller;

async function searchProducts(query) {
    controller?.abort();

    controller = new AbortController();

    try {
        const response = await fetch(
            `/api/products?q=${encodeURIComponent(query)}`,
            {
                signal: controller.signal
            }
        );

        if (!response.ok) {
            throw new Error(
                `Search failed: ${response.status}`
            );
        }

        return await response.json();
    } catch (error) {
        if (error.name === "AbortError") {
            return null;
        }

        throw error;
    }
}
```

In a component, manage the request lifecycle according to the framework's effect or cleanup mechanism.

Avoid allowing outdated asynchronous operations to update current component state.

# 🗁 Debug React Runtime Errors

React applications can encounter runtime errors during rendering, state updates, effects, event handling, and component lifecycle operations.

Example:

```jsx
function UserProfile({ user }) {
    return <h1>{user.profile.name}</h1>;
}
```

If `user` or `user.profile` is unavailable, rendering can fail.

Use an appropriate loading or fallback state:

```jsx
function UserProfile({ user }) {
    if (!user?.profile) {
        return <p>Profile unavailable</p>;
    }

    return <h1>{user.profile.name}</h1>;
}
```

Inspect:

* Component props.
* Component state.
* Hook dependencies.
* Conditional rendering.
* Event handlers.
* Effect cleanup.
* Context providers.
* Asynchronous state updates.
* Third-party component integrations.

React Hooks must follow the Rules of Hooks.

Incorrect:

```jsx
function Dashboard({ enabled }) {
    if (enabled) {
        const [count, setCount] = useState(0);
    }

    return <div>Dashboard</div>;
}
```

Correct:

```jsx
function Dashboard({ enabled }) {
    const [count, setCount] = useState(0);

    if (!enabled) {
        return <p>Dashboard disabled</p>;
    }

    return (
        <button onClick={() => setCount(count + 1)}>
            Count: {count}
        </button>
    );
}
```

Hooks must be called at the top level of React function components or custom Hooks.

# 🗁 Use React Error Boundaries

React Error Boundaries catch certain errors thrown during rendering and lifecycle execution in their descendant component tree.

They provide a fallback interface instead of allowing the affected component subtree to break the entire application.

Example:

```jsx
import React from "react";

class ErrorBoundary extends React.Component {
    constructor(props) {
        super(props);

        this.state = {
            hasError: false
        };
    }

    static getDerivedStateFromError() {
        return {
            hasError: true
        };
    }

    componentDidCatch(error, errorInfo) {
        console.error("Component error:", error);
        console.error("Component details:", errorInfo);
    }

    render() {
        if (this.state.hasError) {
            return (
                <div role="alert">
                    Something went wrong.
                </div>
            );
        }

        return this.props.children;
    }
}

export default ErrorBoundary;
```

Usage:

```jsx
import ErrorBoundary from "./ErrorBoundary";
import Dashboard from "./Dashboard";

function App() {
    return (
        <ErrorBoundary>
            <Dashboard />
        </ErrorBoundary>
    );
}

export default App;
```

Important limitations:

* Error Boundaries do not catch ordinary event handler errors.
* They do not automatically catch errors in asynchronous callbacks.
* They do not catch server-side rendering errors in the same way as client rendering.
* They do not catch errors thrown by the boundary itself.
* They do not replace proper promise rejection handling.

Use framework-specific error handling where available.

# 🗁 Debug Vue Runtime Errors

Vue applications can encounter runtime errors in component rendering, lifecycle hooks, watchers, event handlers, and asynchronous operations.

Example:

```vue
<script setup>
import { ref } from "vue";

const user = ref(null);

function showUser() {
    return user.value.profile.name;
}
</script>
```

This fails if `user.value` is null or `profile` is missing.

Use appropriate validation:

```vue
<script setup>
import { ref } from "vue";

const user = ref(null);

function showUser() {
    return user.value?.profile?.name ?? "Unknown";
}
</script>
```

Inspect:

* Vue DevTools.
* Component props.
* Reactive references.
* Computed properties.
* Watchers.
* Lifecycle hooks.
* Template expressions.
* Plugin integrations.

Vue provides an application-level error handler:

```javascript
import { createApp } from "vue";
import App from "./App.vue";

const app = createApp(App);

app.config.errorHandler = (error, instance, info) => {
    console.error("Vue runtime error:", error);
    console.error("Component:", instance);
    console.error("Error information:", info);
};

app.mount("#app");
```

Use this handler for centralized reporting while retaining appropriate local error handling.

# 🗁 Debug Angular Runtime Errors

Angular runtime errors can originate from components, services, dependency injection, templates, observables, and change detection.

Inspect:

* Browser console.
* Angular error messages.
* Component lifecycle hooks.
* Dependency injection configuration.
* Template expressions.
* Observable subscriptions.
* Route configuration.
* Change detection behavior.

Angular provides an `ErrorHandler` abstraction for centralized error handling.

Example:

```typescript
import { ErrorHandler, Injectable } from "@angular/core";

@Injectable()
export class GlobalErrorHandler implements ErrorHandler {
    handleError(error: unknown): void {
        console.error("Angular runtime error:", error);
    }
}
```

Register it in the application providers:

```typescript
import { ApplicationConfig, ErrorHandler } from "@angular/core";
import { GlobalErrorHandler } from "./global-error-handler";

export const appConfig: ApplicationConfig = {
    providers: [
        {
            provide: ErrorHandler,
            useClass: GlobalErrorHandler
        }
    ]
};
```

For an NgModule-based application, register the provider in the appropriate module instead.

Do not ignore observable errors or assume every runtime problem is caused by change detection.

# 🗁 Debug DOM Manipulation Errors

Direct DOM manipulation can fail when an element does not exist or is accessed before it has been created.

Example:

```javascript
const element = document.getElementById("username");

element.textContent = "Alice";
```

If the element does not exist, `element` is null.

Check the element:

```javascript
const element = document.getElementById("username");

if (element) {
    element.textContent = "Alice";
}
```

Inspect:

* Element ID and selector.
* DOM loading order.
* Conditional rendering.
* Component mounting.
* Event timing.
* Element removal.
* Framework rendering lifecycle.

In framework applications, prefer framework-managed rendering and state updates over unnecessary direct DOM manipulation.

# 🗁 Debug Event Handler Errors

Event handlers execute when users interact with an application.

Example:

```javascript
const button = document.getElementById("submit");

button.addEventListener("click", submitForm);
```

If the button does not exist, registering the event listener fails.

Verify the element:

```javascript
const button = document.getElementById("submit");

if (button) {
    button.addEventListener("click", submitForm);
}
```

Inspect:

* Event target.
* Event type.
* Handler arguments.
* Event propagation.
* Component state.
* Form validation.
* Duplicate event registration.
* Event listener cleanup.

For asynchronous event handlers, handle rejected promises explicitly:

```javascript
async function submitForm() {
    try {
        await saveForm();
    } catch (error) {
        console.error("Form submission failed:", error);
    }
}
```

# 🗁 Debug Infinite Loops and Repeated Rendering

Unexpected loops can freeze a browser tab or cause excessive CPU usage.

Example:

```javascript
while (true) {
    console.log("Running");
}
```

This blocks the main JavaScript thread.

React can also enter repeated rendering cycles when state updates are triggered continuously.

Example:

```jsx
function Counter() {
    const [count, setCount] = useState(0);

    setCount(count + 1);

    return <p>{count}</p>;
}
```

This updates state during rendering and causes repeated renders.

Move state updates into an appropriate event handler or effect:

```jsx
function Counter() {
    const [count, setCount] = useState(0);

    return (
        <button onClick={() => setCount(value => value + 1)}>
            Count: {count}
        </button>
    );
}
```

For effects, carefully define dependencies:

```jsx
useEffect(() => {
    document.title = `Count: ${count}`;
}, [count]);
```

Inspect repeated component renders using React Developer Tools or the framework's equivalent.

# 🗁 Debug Circular Dependencies

Circular dependencies occur when modules directly or indirectly depend on one another.

Example:

```text
A.js imports B.js
B.js imports C.js
C.js imports A.js
```

```mermaid
flowchart TD
    A["A.js"] --> B["B.js"]
    B --> C["C.js"]
    C --> A
```

Circular dependencies can produce:

* Partially initialized exports.
* Undefined imported values.
* Unexpected initialization order.
* Runtime exceptions.
* Difficult-to-debug behavior.

Identify the dependency cycle:

```bash
npm ls
```

For source-level analysis, use a dependency graph tool or static analysis utility.

Resolve unnecessary cycles by:

* Extracting shared logic into a separate module.
* Reorganizing module responsibilities.
* Reducing cross-layer dependencies.
* Using dependency injection where appropriate.
* Avoiding bidirectional module relationships.

# 🗁 Debug Browser Compatibility Errors

A frontend application may work in one browser but fail in another.

Possible causes include:

* Unsupported JavaScript syntax.
* Missing Web APIs.
* Different browser behavior.
* Incompatible third-party libraries.
* Missing polyfills.
* Incorrect feature detection.
* Browser-specific CSS behavior.

Check the failing feature:

```javascript
if ("IntersectionObserver" in window) {
    const observer = new IntersectionObserver(() => {
        console.log("Observed");
    });
} else {
    console.log("IntersectionObserver is unavailable");
}
```

Verify the browser versions supported by the application.

Use feature detection rather than relying only on browser identification.

For older browsers, configure the project's transpilation and polyfill strategy according to its support requirements.

# 🗁 Debug Production Runtime Errors

A production-only runtime error may not appear during development.

Common causes include:

* Minification-related debugging difficulty.
* Environment-specific configuration.
* Missing production API endpoints.
* Incorrect asset paths.
* Different browser behavior.
* Production-only code paths.
* Race conditions.
* Incorrect deployment configuration.
* Missing source maps.
* Dependency differences.

Compare development and production settings.

Build the application:

```bash
npm run build
```

Run the production preview when supported:

```bash
npm run preview
```

For other frameworks, use their documented production-start command.

Verify:

* Environment variables.
* API base URLs.
* Deployment base paths.
* Static asset paths.
* Authentication configuration.
* Browser console output.
* Network requests.
* Production dependencies.

Do not expose private credentials or sensitive environment values while collecting diagnostic information.

# 🗁 Use Source Maps for Production Debugging

Minified JavaScript can make stack traces difficult to understand.

A source map connects generated code to the original source files.

Example production error:

```text
Uncaught TypeError: Cannot read properties of undefined
    at a (assets/index-Bx12abc.js:1:45231)
```

With a valid source map, browser Developer Tools can display the original source location.

Source maps can be enabled through the relevant build tool.

For Vite:

```javascript
import { defineConfig } from "vite";

export default defineConfig({
    build: {
        sourcemap: true
    }
});
```

For Webpack:

```javascript
module.exports = {
    mode: "production",
    devtool: "source-map"
};
```

Production source maps should be handled according to the application's security and deployment requirements.

They may expose source structure and implementation details if publicly accessible.

Consider uploading source maps privately to an error-monitoring service rather than serving them publicly.

# 🗁 Use Browser Debugging Tools

Browser Developer Tools provide several features for runtime troubleshooting.

| Tool | Purpose |
|---|---|
| Console | Displays errors and debugging output |
| Sources | Inspects JavaScript source files |
| Breakpoints | Pauses execution at selected statements |
| Watch expressions | Tracks variable values |
| Call stack | Shows the current execution path |
| Network | Inspects HTTP requests and responses |
| Performance | Identifies execution bottlenecks |
| Memory | Investigates memory allocation and leaks |
| Application | Inspects storage, cookies, and service workers |
| React DevTools | Inspects React components and state |
| Vue DevTools | Inspects Vue components and reactive state |

Useful debugging techniques:

**Set a breakpoint**

Open the source file and click the line number where execution should pause.

**Inspect variables**

Use the Scope panel to inspect local variables, closures, and global values.

**Step through execution**

* Step over: execute the current statement.
* Step into: enter the called function.
* Step out: return from the current function.
* Resume: continue execution.

**Pause on exceptions**

Enable exception breakpoints to stop execution when JavaScript throws an exception.

This is especially useful when the error is caught elsewhere and does not appear as an uncaught exception.

# 🗁 Add Structured Runtime Logging

Logging helps identify runtime failures across development and production environments.

Example:

```javascript
function logError(error, context = {}) {
    console.error({
        message: error?.message ?? "Unknown error",
        name: error?.name ?? "Error",
        stack: error?.stack ?? null,
        context,
        timestamp: new Date().toISOString()
    });
}
```

Usage:

```javascript
try {
    await loadDashboard();
} catch (error) {
    logError(error, {
        operation: "loadDashboard",
        page: "/dashboard"
    });
}
```

A production logging system should capture useful diagnostic context without exposing:

* Passwords.
* Authentication tokens.
* Session secrets.
* Sensitive personal information.
* Private API response data.

Use appropriate error severity levels and avoid excessive duplicate logging.

# 🗁 Centralize Error Monitoring

Production applications benefit from centralized error monitoring.

Useful monitoring capabilities include:

* Exception tracking.
* Stack trace collection.
* Source map support.
* Browser and operating system information.
* Release identification.
* User interaction context.
* Error frequency.
* Affected application versions.
* Performance correlation.
* Alerting.

Popular monitoring platforms include:

* Sentry.
* Datadog.
* New Relic.
* Rollbar.
* Application Insights.

Choose a monitoring platform that matches the application's architecture and operational requirements.

A useful error record should include:

```json
{
  "error": "Cannot read properties of undefined",
  "type": "TypeError",
  "component": "UserProfile",
  "operation": "render",
  "release": "1.4.0",
  "environment": "production",
  "timestamp": "2026-12-06T05:00:00.000Z"
}
```

The example is illustrative. Production records should use actual event data and appropriate privacy controls.

# 🗁 Common Runtime Error Types

| Error type | Typical cause | Troubleshooting approach |
|---|---|---|
| `TypeError` | Invalid operation on a value | Inspect value and expected type |
| `ReferenceError` | Unavailable identifier | Check declarations and scope |
| `SyntaxError` | Invalid JavaScript syntax or parsing | Inspect source and JSON parsing |
| `RangeError` | Value outside an accepted range | Validate inputs and recursion |
| `URIError` | Invalid URI encoding or decoding | Validate URI data |
| `EvalError` | Legacy or unusual eval-related failure | Inspect dynamic evaluation usage |
| `AggregateError` | Multiple errors grouped together | Inspect individual contained errors |
| `DOMException` | Failed browser API operation | Inspect API requirements and state |

An error's name alone does not identify the complete root cause. Always inspect its message, stack trace, and execution context.

# 🗁 Runtime Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Frontend Runtime Error"] --> B["Reproduce the Error"]
    B --> C["Inspect Browser Console"]
    C --> D["Read Error and Stack Trace"]
    D --> E{"Error Category"}
    E -->|TypeError| F["Inspect Values and Data Types"]
    E -->|ReferenceError| G["Check Scope and Declarations"]
    E -->|Promise Rejection| H["Inspect Async Operations"]
    E -->|Rendering Error| I["Inspect Component State and Props"]
    E -->|API Related| J["Inspect Network Response"]
    E -->|Other| K["Inspect Browser APIs and Dependencies"]
    F --> L["Identify Root Cause"]
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L
    L --> M["Apply Corrective Change"]
    M --> N["Retest in Development"]
    N --> O["Verify Production Behavior"]
```

# 🗁 Common Troubleshooting Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Ignoring the stack trace | Root cause remains unclear | Inspect the first relevant application frame |
| Adding optional chaining everywhere | Hides unexpected data problems | Validate data according to its contract |
| Using `try...catch` around everything | Makes failures harder to diagnose | Catch errors at meaningful boundaries |
| Ignoring rejected promises | Produces unhandled asynchronous failures | Handle promise rejections explicitly |
| Suppressing console errors | Hides application defects | Fix the underlying cause |
| Updating state during rendering | Causes repeated rendering | Use events or effects |
| Ignoring API response status | Treats failed requests as successful | Validate HTTP status and response data |
| Testing only in development | Misses production-specific failures | Test production builds |
| Exposing source maps publicly without review | May disclose source details | Apply controlled source-map deployment |
| Logging sensitive information | Creates unnecessary data exposure | Sanitize diagnostic context |

# 🗁 Prevention Best Practices

* Use TypeScript or another suitable static type-checking strategy.
* Validate external API data.
* Define clear function contracts.
* Handle asynchronous failures.
* Use appropriate error boundaries.
* Keep component state predictable.
* Avoid unnecessary direct DOM manipulation.
* Prevent infinite loops and recursive calls.
* Follow framework lifecycle rules.
* Avoid circular module dependencies.
* Use consistent error logging.
* Test browser compatibility.
* Enable useful source-map support.
* Monitor production exceptions.
* Keep dependencies updated and compatible.
* Include runtime checks in automated testing.
* Test critical user interactions.
* Review errors after every production release.

# 🗁 Final Verification Checklist

After resolving a frontend runtime error:

* [ ] Error reproduced successfully.
* [ ] Complete error message recorded.
* [ ] Error type identified.
* [ ] Stack trace inspected.
* [ ] Failing source file identified.
* [ ] Relevant variables inspected.
* [ ] Undefined and null values handled correctly.
* [ ] Data types validated.
* [ ] Asynchronous failures handled.
* [ ] API responses validated.
* [ ] Component state and props checked.
* [ ] Event handlers verified.
* [ ] Browser compatibility checked.
* [ ] Error boundaries or framework error handlers configured where appropriate.
* [ ] Logging reviewed.
* [ ] Sensitive data excluded from logs.
* [ ] Development tests passed.
* [ ] Production build completed successfully.
* [ ] Production behavior verified.
* [ ] Root cause documented.

# 🗁 Summary

Frontend runtime errors occur when application code fails during execution rather than during compilation.

The most effective troubleshooting process starts with reproducing the problem, inspecting the browser console, reading the stack trace, and identifying the failing operation.

Common causes include invalid values, missing variables, asynchronous failures, API response problems, component state issues, and browser compatibility.

Correct the underlying cause, introduce appropriate error handling, and verify the application in both development and production environments.
