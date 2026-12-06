# VS Code Debugging

Debugging is the systematic process of identifying, analyzing, and fixing defects in software applications.

Visual Studio Code provides an integrated debugging environment that allows developers to inspect program execution, set breakpoints, evaluate expressions, examine variables, analyze call stacks, and control application execution.

VS Code supports debugging through language-specific debug adapters and extensions. Its debugging interface provides a consistent workflow across different programming languages and runtime environments.

### 🖆 Learning Objectives

By the end of this document, you will understand how to:

* Understand debugging concepts and workflows.
* Configure debugging environments in VS Code.
* Create and manage breakpoints.
* Use conditional and logpoints.
* Inspect variables and expressions.
* Understand call stacks and execution contexts.
* Debug JavaScript, TypeScript, Node.js, and browser applications.
* Configure `launch.json` and `tasks.json`.
* Debug applications using source maps.
* Troubleshoot common debugging problems.

# 🗁 Understanding Debugging

Debugging helps developers understand what happens during program execution and identify the root cause of unexpected behavior.

A debugger provides control over program execution and exposes internal application state.

### 🖆 Why Debugging Is Important

Debugging is useful for:

* Identifying logical errors.
* Investigating runtime exceptions.
* Understanding unexpected application behavior.
* Inspecting variable values.
* Tracking execution flow.
* Diagnosing asynchronous operations.
* Investigating API and database integration problems.
* Validating application behavior.

### 🖆 Debugging Workflow

```mermaid
flowchart TD
    A[Application Has a Defect] --> B[Reproduce the Problem]
    B --> C[Set Breakpoints]
    C --> D[Start Debugging]
    D --> E[Inspect Execution]
    E --> F[Analyze Variables and Call Stack]
    F --> G{Root Cause Found?}
    G -->|No| H[Adjust Breakpoints or Conditions]
    H --> D
    G -->|Yes| I[Implement a Fix]
    I --> J[Run Tests]
    J --> K{Problem Resolved?}
    K -->|No| B
    K -->|Yes| L[Complete]
```

# 🗁 VS Code Debugging Architecture

VS Code uses a debugging architecture based on the Debug Adapter Protocol (DAP).

The protocol defines how an editor communicates with a debugger.

### 🖆 Main Components

| Component | Responsibility |
|---|---|
| VS Code Debug UI | Provides debugging controls and panels |
| Debug Service | Coordinates debugging sessions |
| Debug Adapter | Implements communication with a debugger |
| Runtime | Executes the application |
| Debug Configuration | Defines how a debugging session starts |
| Debug Adapter Protocol | Standardizes editor-debugger communication |

### 🖆 Architecture Diagram

```mermaid
flowchart TD
    A[Developer] --> B[VS Code Debug UI]
    B --> C[VS Code Debug Service]
    C --> D[Debug Adapter]
    D <-->|Debug Adapter Protocol| E[Runtime Debugger]
    E --> F[Application Process]
    F --> G[Program Execution]
    D --> H[Breakpoints and Variables]
    H --> B
```

The Debug Adapter Protocol enables different language debuggers to integrate with VS Code through a common communication interface.

### 🖆 Debug Adapter Protocol

The Debug Adapter Protocol defines messages for operations such as:

* Starting and terminating debug sessions.
* Setting breakpoints.
* Continuing execution.
* Stepping through code.
* Inspecting stack frames.
* Reading variable values.
* Evaluating expressions.
* Receiving runtime events.

Documentation: [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/)

# 🗁 Debugging Interface

VS Code provides a dedicated Run and Debug view.

Open it using:

* `Ctrl + Shift + D` on Windows and Linux.
* `Cmd + Shift + D` on macOS.

You can also select the Run and Debug icon in the Activity Bar.

### 🖆 Main Debugging Panels

| Panel | Purpose |
|---|---|
| Variables | Displays local, closure, and global variables |
| Watch | Tracks selected expressions |
| Call Stack | Displays active function calls |
| Breakpoints | Lists configured breakpoints |
| Debug Console | Evaluates expressions and displays debug output |
| Loaded Scripts | Displays scripts loaded by supported debuggers |

The available panels depend on the language debugger and runtime.

### 🖆 Debug Toolbar

When a debugging session starts, VS Code displays a floating debug toolbar.

Common controls include:

| Control | Action |
|---|---|
| Continue | Resumes program execution |
| Step Over | Executes the current line without entering function calls |
| Step Into | Enters the function called by the current statement |
| Step Out | Executes until the current function returns |
| Restart | Restarts the debugging session |
| Stop | Terminates the debugging session |

# 🗁 Installing Debugging Support

VS Code provides debugging support through built-in functionality and extensions.

Some languages have built-in debuggers, while others require additional extensions.

### 🖆 Common Debugging Extensions

| Extension | Purpose |
|---|---|
| JavaScript Debugger | Debugs JavaScript and TypeScript applications |
| Python | Provides Python debugging support |
| C/C++ | Debugs C and C++ applications |
| Java Extension Pack | Provides Java development and debugging tools |
| Go | Provides Go debugging support |
| PHP Debug | Integrates PHP debugging |
| C# Dev Kit | Provides C# development and debugging functionality |

Extension availability and capabilities depend on the language, runtime, and installed tools.

### 🖆 Installing a Debugging Extension

1. Open the Extensions panel.
2. Search for the required language extension.
3. Select the extension.
4. Install it.
5. Reload VS Code if required.
6. Open the Run and Debug view.

For JavaScript and TypeScript, VS Code includes built-in debugging support for Node.js and browser debugging scenarios.

# 🗁 Starting a Debugging Session

VS Code provides several ways to start a debugging session.

### 🖆 Using the Run and Debug View

1. Open the application project.
2. Open the Run and Debug view.
3. Select an available debugging configuration.
4. Press `F5`.
5. Inspect the application execution.

### 🖆 Using the Keyboard Shortcut

| Shortcut | Action |
|---|---|
| `F5` | Start or continue debugging |
| `Shift + F5` | Stop debugging |
| `Ctrl + Shift + F5` | Restart debugging |
| `F9` | Toggle breakpoint |
| `F10` | Step over |
| `F11` | Step into |
| `Shift + F11` | Step out |

On macOS, some shortcuts may require the `Fn` key depending on keyboard settings.

### 🖆 Selecting a Debug Configuration

A project can have multiple debugging configurations.

For example:

* Node.js application.
* Chrome browser application.
* Edge browser application.
* Python application.
* Remote debugging session.

Select the appropriate configuration from the Run and Debug view before starting.

# 🗁 Understanding Breakpoints

A breakpoint is a marker that instructs the debugger to pause program execution when a specific condition is reached.

Breakpoints are among the most important debugging tools.

### 🖆 Setting a Breakpoint

To set a breakpoint:

1. Open a source file.
2. Locate the line where execution should pause.
3. Click the gutter beside the line number.
4. A breakpoint indicator appears.

You can also place the cursor on a line and press `F9`.

### 🖆 Example

Consider the following JavaScript function:

```javascript
function calculateTotal(price, quantity) {
  const subtotal = price * quantity;
  const tax = subtotal * 0.15;
  const total = subtotal + tax;

  return total;
}

const result = calculateTotal(100, 3);

console.log(result);
```

Set a breakpoint on:

```javascript
const subtotal = price * quantity;
```

When execution reaches that line, the debugger pauses and allows you to inspect:

* `price`
* `quantity`
* The current execution position.
* The active call stack.

### 🖆 Breakpoint Types

| Breakpoint Type | Description |
|---|---|
| Line Breakpoint | Pauses execution at a specific line |
| Conditional Breakpoint | Pauses only when a condition evaluates to true |
| Logpoint | Writes a message to the Debug Console without pausing |
| Function Breakpoint | Pauses when a specific function is called, where supported |
| Data Breakpoint | Pauses when a supported variable or data value changes |
| Exception Breakpoint | Pauses when specified exceptions occur |

Support for particular breakpoint types depends on the debugger.

# 🗁 Conditional Breakpoints

Conditional breakpoints pause execution only when a specified expression evaluates to true.

They are especially useful when debugging loops or functions called many times.

### 🖆 Example

```javascript
function processOrders(orders) {
  for (let index = 0; index < orders.length; index++) {
    const order = orders[index];

    console.log(order);
  }
}
```

Suppose you want to pause only when the order has an amount greater than 1000.

Set a conditional breakpoint and enter:

```javascript
order.amount > 1000
```

The debugger pauses only when the condition is satisfied.

### 🖆 Other Conditional Examples

```javascript
user !== null
```

```javascript
count > 100
```

```javascript
status === "failed"
```

```javascript
Array.isArray(items) && items.length === 0
```

Conditional expressions must be valid in the context of the selected debugger and execution scope.

# 🗁 Logpoints

Logpoints allow developers to log information without interrupting program execution.

They are useful when observing application behavior without changing the execution flow.

### 🖆 Creating a Logpoint

1. Right-click the gutter beside a source line.
2. Select `Add Logpoint`.
3. Enter a message.
4. Continue application execution.
5. Inspect the output in the Debug Console.

### 🖆 Example

```javascript
function calculatePrice(product) {
  const total = product.price * product.quantity;

  return total;
}
```

A logpoint message might be:

```text
Product: {product.name}, Total: {total}
```

The debugger evaluates supported expressions and displays their values.

### 🖆 Breakpoints vs Logpoints

| Feature | Breakpoint | Logpoint |
|---|---|---|
| Pauses execution | Yes | No |
| Inspects program state | Yes | Through logged expressions |
| Changes execution flow | Temporarily pauses it | Does not pause |
| Useful for repeated events | Conditional breakpoints | Yes |
| Requires console statements | No | No |

# 🗁 Inspecting Variables

The Variables panel displays values available in the current execution context.

When execution pauses, the debugger exposes variable information for the active stack frame.

### 🖆 Variable Categories

Common variable categories include:

* Local variables.
* Closure variables.
* Global variables.
* Function parameters.
* Object properties.

The exact categories depend on the debugger and runtime.

### 🖆 Example

```javascript
function createUser(name, age) {
  const user = {
    name,
    age,
    active: true
  };

  return user;
}

const result = createUser("Alex", 25);
```

When execution pauses inside `createUser`, inspect:

```javascript
name
age
user
```

The object can be expanded to examine its individual properties.

### 🖆 Modifying Variables

Some debuggers allow variables to be modified while execution is paused.

For example, you may change a local variable from:

```javascript
let count = 5;
```

to:

```javascript
count = 10;
```

This can help test a hypothesis without restarting the application.

Variable modification is debugger-dependent and may not be supported for every expression or runtime.

# 🗁 Watch Expressions

Watch expressions allow developers to monitor selected expressions throughout a debugging session.

Instead of repeatedly searching through variables, you can track important values in one place.

### 🖆 Creating a Watch Expression

1. Open the Run and Debug view.
2. Locate the Watch panel.
3. Select the Add Expression option.
4. Enter an expression.
5. Continue execution and inspect its value.

### 🖆 Example Watch Expressions

```javascript
user.name
```

```javascript
cart.items.length
```

```javascript
totalPrice + tax
```

```javascript
orders.filter(order => order.status === "pending").length
```

Expressions are evaluated using the debugger's current execution context.

### 🖆 When to Use Watch Expressions

Watch expressions are particularly useful for:

* Tracking changing counters.
* Monitoring application state.
* Inspecting object properties.
* Observing calculations.
* Investigating conditional logic.
* Following values across multiple breakpoints.

# 🗁 Call Stack

The call stack represents the sequence of active function calls.

It helps developers understand how execution reached the current location.

### 🖆 Understanding the Call Stack

Consider:

```javascript
function first() {
  second();
}

function second() {
  third();
}

function third() {
  console.log("Debugging");
}

first();
```

When execution pauses inside `third()`, the call stack contains:

```text
third()
second()
first()
Global
```

The stack shows the active chain of function calls.

### 🖆 Call Stack Diagram

```mermaid
flowchart BT
    A[Global Execution Context]
    B[first]
    C[second]
    D[third]
    A --> B
    B --> C
    C --> D
```

### 🖆 Selecting Stack Frames

The Call Stack panel allows you to select different active frames.

Selecting a frame changes the context used to inspect variables and evaluate expressions.

This is useful when a problem originates in a caller function rather than the current function.

# 🗁 Stepping Through Code

Stepping allows developers to control program execution one operation at a time.

### 🖆 Step Over

Shortcut: `F10`

Executes the current line without entering a called function.

Example:

```javascript
const result = calculateTotal(100, 3);
console.log(result);
```

Using Step Over executes `calculateTotal()` and moves to the next statement without entering its internal implementation.

### 🖆 Step Into

Shortcut: `F11`

Enters a function called by the current statement.

For example:

```javascript
const result = calculateTotal(100, 3);
```

Step Into moves execution into `calculateTotal()`.

### 🖆 Step Out

Shortcut: `Shift + F11`

Continues execution until the current function returns to its caller.

### 🖆 Continue

Shortcut: `F5`

Resumes normal execution until:

* Another breakpoint is reached.
* An exception occurs according to debugger settings.
* The program finishes.
* Another debugger event pauses execution.

### 🖆 Execution Control Comparison

| Operation | Behavior |
|---|---|
| Continue | Resumes execution |
| Step Over | Executes the current statement |
| Step Into | Enters a called function |
| Step Out | Returns from the current function |
| Restart | Restarts the debug session |
| Stop | Terminates the debug session |

# 🗁 Debug Console

The Debug Console provides an interactive environment for evaluating expressions during debugging.

It is different from the integrated terminal.

### 🖆 Debug Console vs Integrated Terminal

| Feature | Debug Console | Integrated Terminal |
|---|---|---|
| Primary purpose | Inspect and evaluate debug expressions | Execute shell commands |
| Runtime context | Debugger execution context | Shell process |
| Variable inspection | Yes, when supported | Not inherently |
| Shell commands | Not its primary purpose | Yes |
| Debugger expressions | Yes | No |

### 🖆 Evaluating Expressions

Suppose execution is paused inside:

```javascript
function calculateTotal(price, quantity) {
  const subtotal = price * quantity;
  const tax = subtotal * 0.15;
  const total = subtotal + tax;

  return total;
}
```

You can evaluate:

```javascript
price
```

```javascript
quantity
```

```javascript
subtotal
```

```javascript
subtotal + tax
```

```javascript
total
```

The debugger evaluates expressions in the selected execution context.

# 🗁 Debugging Node.js Applications

VS Code includes built-in JavaScript debugging support for Node.js applications.

No additional JavaScript debugger extension is normally required for standard Node.js debugging.

### 🖆 Example Project

```text
node-app/
├── src/
│   └── index.js
├── package.json
└── .vscode/
    └── launch.json
```

### 🖆 Example Application

`src/index.js`:

```javascript
function calculateDiscount(price, discount) {
  const discountAmount = price * discount;
  const finalPrice = price - discountAmount;

  return finalPrice;
}

const result = calculateDiscount(1000, 0.2);

console.log(result);
```

### 🖆 Creating a Debug Configuration

Open the Run and Debug view and select the option to create a `launch.json` file.

Choose the Node.js environment when prompted.

Example configuration:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Node.js Application",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/src/index.js",
      "skipFiles": [
        "<node_internals>/**"
      ]
    }
  ]
}
```

### 🖆 Understanding Node.js Configuration

| Property | Description |
|---|---|
| `name` | Name displayed in the debug configuration selector |
| `type` | Debugger type |
| `request` | Defines whether to launch or attach |
| `program` | Entry point of the application |
| `skipFiles` | Defines files skipped during stepping |

### 🖆 Starting Node.js Debugging

1. Open `src/index.js`.
2. Set a breakpoint.
3. Open the Run and Debug view.
4. Select `Debug Node.js Application`.
5. Press `F5`.
6. Inspect the execution state.

# 🗁 Debugging TypeScript Applications

TypeScript is commonly compiled into JavaScript before execution.

To debug TypeScript effectively, the debugger needs source maps that connect generated JavaScript to the original TypeScript source.

### 🖆 Example TypeScript Project

```text
typescript-app/
├── src/
│   └── index.ts
├── dist/
│   └── index.js
├── tsconfig.json
└── package.json
```

### 🖆 TypeScript Source

`src/index.ts`:

```typescript
interface User {
  id: number;
  name: string;
}

function createUser(id: number, name: string): User {
  return {
    id,
    name
  };
}

const user = createUser(1, "Alex");

console.log(user);
```

### 🖆 TypeScript Compiler Configuration

`tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "./src",
    "outDir": "./dist",
    "sourceMap": true,
    "strict": true
  },
  "include": [
    "src/**/*.ts"
  ]
}
```

### 🖆 Build the Application

```bash
npx tsc
```

The compiler generates JavaScript and source map files.

```text
dist/
├── index.js
└── index.js.map
```

### 🖆 TypeScript Debug Configuration

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug TypeScript",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/dist/index.js",
      "preLaunchTask": "npm: build",
      "outFiles": [
        "${workspaceFolder}/dist/**/*.js"
      ],
      "sourceMaps": true,
      "skipFiles": [
        "<node_internals>/**"
      ]
    }
  ]
}
```

The `preLaunchTask` property references a task that must be available in the project or VS Code task configuration.

# 🗁 Debugging Browser Applications

VS Code supports browser debugging through its JavaScript debugger.

This allows developers to debug client-side JavaScript and TypeScript applications running in supported browsers.

### 🖆 Common Browser Debugging Features

* Set breakpoints in browser application source files.
* Inspect variables and execution contexts.
* Step through JavaScript functions.
* Debug asynchronous code.
* Inspect call stacks.
* Debug supported browser targets.

### 🖆 Example Browser Debug Configuration

For a local application running on port `5173`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Application in Chrome",
      "type": "chrome",
      "request": "launch",
      "url": "http://localhost:5173",
      "webRoot": "${workspaceFolder}"
    }
  ]
}
```

The exact browser debugger type and configuration properties depend on the installed debugger support. For current JavaScript debugging configurations, consult the VS Code JavaScript debugging documentation.

### 🖆 Debugging Frontend Applications

A typical workflow:

1. Start the frontend development server.
2. Configure a browser debugging session.
3. Launch the browser from VS Code.
4. Open the relevant source file.
5. Set breakpoints.
6. Trigger the relevant application behavior.
7. Inspect the debugger state.

### 🖆 Browser Debugging Flow

```mermaid
flowchart TD
    A[Start Frontend Server] --> B[Launch Browser Debug Session]
    B --> C[Load Web Application]
    C --> D[Execute JavaScript]
    D --> E{Breakpoint Reached?}
    E -->|No| D
    E -->|Yes| F[Pause Execution]
    F --> G[Inspect Variables]
    G --> H[Step Through Code]
    H --> I[Resume Execution]
```

# 🗁 Debugging Asynchronous JavaScript

Asynchronous JavaScript introduces execution behavior that is not always straightforward to understand.

VS Code can help inspect asynchronous operations through breakpoints, call stacks, and runtime-specific debugging capabilities.

### 🖆 Debugging Promises

```javascript
function fetchUser() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve({
        id: 1,
        name: "Alex"
      });
    }, 1000);
  });
}

async function main() {
  const user = await fetchUser();

  console.log(user);
}

main();
```

Set breakpoints at:

* The `setTimeout()` callback.
* The `resolve()` call.
* The `await` statement.
* The `console.log()` statement.

Observe how execution pauses and resumes across asynchronous operations.

### 🖆 Debugging Async/Await

```javascript
async function getData() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users/1");

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const data = await response.json();

    return data;
  } catch (error) {
    console.error(error);
    throw error;
  }
}

getData();
```

Useful inspection points include:

* The HTTP response.
* The response status.
* The parsed JSON data.
* The caught exception.
* The function's return value.

### 🖆 Debugging Asynchronous Problems

Common issues include:

* Unexpected execution order.
* Unhandled promise rejections.
* Missing `await`.
* Race conditions.
* Incorrect error propagation.
* Unexpected shared-state changes.

Use breakpoints and call-stack inspection to understand the execution path rather than relying only on console output.

# 🗁 Debugging Configuration with launch.json

The `launch.json` file stores debugging configurations for a workspace.

It is normally located inside:

```text
.vscode/launch.json
```

### 🖆 Basic Structure

```json
{
  "version": "0.2.0",
  "configurations": []
}
```

### 🖆 Important Properties

| Property | Purpose |
|---|---|
| `name` | Configuration display name |
| `type` | Debug adapter type |
| `request` | `launch` or `attach` |
| `program` | Application entry point |
| `args` | Application command-line arguments |
| `cwd` | Working directory |
| `env` | Environment variables |
| `envFile` | Environment variable file |
| `preLaunchTask` | Task executed before debugging |
| `postDebugTask` | Task executed after debugging |
| `console` | Supported console selection |
| `skipFiles` | Files excluded during stepping |
| `sourceMaps` | Enables source map support |
| `outFiles` | Generated JavaScript files used for source mapping |

Supported properties depend on the selected debugger.

### 🖆 Passing Command-Line Arguments

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug with Arguments",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/src/index.js",
      "args": [
        "--port",
        "3000",
        "--environment",
        "development"
      ]
    }
  ]
}
```

### 🖆 Setting Environment Variables

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug with Environment",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/src/index.js",
      "env": {
        "NODE_ENV": "development",
        "APP_PORT": "3000"
      }
    }
  ]
}
```

Avoid storing private credentials directly in a committed `launch.json` file.

### 🖆 Using an Environment File

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug with Environment File",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/src/index.js",
      "envFile": "${workspaceFolder}/.env"
    }
  ]
}
```

Keep sensitive environment files out of version control when appropriate.

# 🗁 Debugging Configuration with tasks.json

VS Code Tasks automate commands such as compilation, testing, and building.

The `tasks.json` file is normally located inside:

```text
.vscode/tasks.json
```

### 🖆 Basic Task Configuration

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build",
      "type": "shell",
      "command": "npm",
      "args": [
        "run",
        "build"
      ],
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": []
    }
  ]
}
```

### 🖆 Connecting Tasks to Debugging

A debugging configuration can execute a task before launching the debugger.

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug After Build",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/dist/index.js",
      "preLaunchTask": "build"
    }
  ]
}
```

The value of `preLaunchTask` must match the task's `label`.

### 🖆 Debugging Workflow with Tasks

```mermaid
flowchart TD
    A[Start Debugging] --> B[Run Pre-Launch Task]
    B --> C{Build Successful?}
    C -->|No| D[Display Build Errors]
    C -->|Yes| E[Launch Application]
    E --> F[Attach Debugger]
    F --> G[Execute Program]
    G --> H[Inspect Application]
```

# 🗁 Debugging Remote Applications

Remote debugging allows developers to inspect an application running in a separate process, container, virtual machine, or remote environment.

Instead of launching the application directly through VS Code, the debugger attaches to an existing process.

### 🖆 Launch vs Attach

| Mode | Description |
|---|---|
| Launch | VS Code starts the application and debugger session |
| Attach | VS Code connects to an already running application |

### 🖆 Example Node.js Remote Debugging

Start a Node.js application with an inspector endpoint:

```bash
node --inspect=127.0.0.1:9229 src/index.js
```

Then configure an attach session:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Attach to Node.js",
      "type": "node",
      "request": "attach",
      "address": "127.0.0.1",
      "port": 9229
    }
  ]
}
```

The debugger connects to the application using the configured inspector endpoint.

### 🖆 Remote Debugging Considerations

* Ensure the debugger can reach the target process.
* Verify that the correct debugging port is configured.
* Configure network access appropriately.
* Use source maps when debugging transpiled code.
* Avoid exposing debugging endpoints to untrusted networks.
* Use secure tunneling or port forwarding where appropriate.

# 🗁 Exception Debugging

Exception debugging helps identify errors that occur during application execution.

VS Code supports exception breakpoints through the debugging interface.

### 🖆 Common JavaScript Exceptions

Examples include:

```javascript
throw new Error("Something went wrong");
```

```javascript
const user = null;

console.log(user.name);
```

```javascript
JSON.parse("{ invalid json }");
```

These examples produce different runtime errors.

### 🖆 Exception Breakpoint Options

Depending on the debugger, you may configure the debugger to pause when:

* An exception is thrown.
* An exception remains uncaught.
* An exception matches a configured category.

### 🖆 Example Error Investigation

```javascript
function getUserName(user) {
  return user.profile.name;
}

const user = {
  id: 1
};

console.log(getUserName(user));
```

To investigate:

1. Set a breakpoint before the function call.
2. Start debugging.
3. Inspect the `user` object.
4. Step into the function.
5. Inspect the `profile` property.
6. Identify the missing object property.
7. Implement the appropriate validation or data-handling logic.

# 🗁 Debugging Source Maps

Source maps connect generated code to its original source files.

They are essential when debugging applications that use:

* TypeScript.
* Babel.
* Webpack.
* Vite.
* Minification.
* Other compilation or transformation tools.

### 🖆 Why Source Maps Matter

Consider this development workflow:

```text
TypeScript Source
      |
      v
TypeScript Compiler
      |
      v
Generated JavaScript
      |
      v
Node.js Runtime
      |
      v
Debugger
```

Without source maps, debugging may expose generated JavaScript instead of the original TypeScript source.

### 🖆 Source Map Configuration

In TypeScript:

```json
{
  "compilerOptions": {
    "sourceMap": true
  }
}
```

For a Node.js debugging configuration:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Compiled TypeScript",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/dist/index.js",
      "sourceMaps": true,
      "outFiles": [
        "${workspaceFolder}/dist/**/*.js"
      ]
    }
  ]
}
```

### 🖆 Source Map Troubleshooting

If breakpoints do not bind correctly:

* Verify that source maps are generated.
* Verify that `.map` files are available.
* Check the `outFiles` pattern.
* Ensure generated files correspond to the current source.
* Check the debugger's source map resolution.
* Rebuild the application.

# 🗁 Debugging React Applications

React applications can be debugged using browser debugging and React-specific developer tools.

VS Code can debug JavaScript and TypeScript execution, while React Developer Tools provides additional inspection of the component tree and React state.

### 🖆 Example React Component

```tsx
import { useState } from "react";

interface CounterProps {
  initialValue?: number;
}

export function Counter({
  initialValue = 0
}: CounterProps) {
  const [count, setCount] = useState(initialValue);

  function increment() {
    setCount((previous) => previous + 1);
  }

  return (
    <button onClick={increment}>
      Count: {count}
    </button>
  );
}
```

### 🖆 Debugging React Execution

Set breakpoints inside:

* The component function.
* Event handlers.
* Helper functions.
* API request functions.
* Error-handling logic.

Use React Developer Tools when you need to inspect:

* Component hierarchy.
* Props.
* State.
* Hooks.
* Component rendering behavior.

### 🖆 React Debugging Considerations

React development behavior may include additional renders, especially when Strict Mode is enabled.

Do not assume that every component invocation represents a user-visible production render.

Use the debugger and React Developer Tools together to distinguish component execution, state changes, and rendered output.

# 🗁 Debugging Best Practices

### 🖆 Reproduce the Problem First

Before changing code, reproduce the issue consistently.

A reliable reproduction makes it easier to determine whether a change actually fixes the underlying defect.

### 🖆 Use Targeted Breakpoints

Avoid placing breakpoints on every line.

Focus on:

* Function entry points.
* Conditional branches.
* Data transformations.
* API responses.
* Error-handling paths.
* State transitions.

### 🖆 Prefer Conditional Breakpoints for Repeated Execution

Conditional breakpoints are useful when a function executes many times.

They help isolate a specific input or state without manually continuing through every execution.

### 🖆 Use Watch Expressions for Important Values

Track relevant values instead of repeatedly expanding complex objects.

This is especially useful when investigating calculations, loops, and state changes.

### 🖆 Understand the Call Stack

Inspect the caller functions when a defect appears inside a deeply nested function.

The current function may only expose the symptom rather than the root cause.

### 🖆 Debug the Actual Runtime

Make sure the debugger connects to the correct process and environment.

A development server, test runner, browser, and production process may execute different versions of the application.

### 🖆 Combine Debugging with Automated Tests

Once a defect is fixed:

1. Add or update a regression test.
2. Execute the relevant test suite.
3. Verify expected behavior.
4. Confirm that unrelated functionality still works.

### 🖆 Avoid Debugging Through Excessive Console Output

Console logging is useful for simple diagnostics, but excessive logging can obscure the execution flow.

Use breakpoints, watch expressions, and the call stack when deeper inspection is necessary.

# 🗁 Common Debugging Problems

### 🖆 Breakpoint Is Not Being Hit

Possible causes:

* Incorrect source file.
* Application has not loaded the file.
* Wrong debugging configuration.
* Source map mismatch.
* Breakpoint is on an unreachable line.
* Debugger is attached to the wrong process.

Solutions:

1. Verify the active debug configuration.
2. Confirm the application is executing the expected file.
3. Check source map configuration.
4. Restart the application.
5. Rebuild generated files.
6. Verify the breakpoint is enabled.

### 🖆 Debugger Cannot Connect

Possible causes:

* Incorrect host or port.
* Target process is not running.
* Debugging endpoint is unavailable.
* Network restrictions.
* Incorrect attach configuration.

Solutions:

* Verify the target process.
* Check the debugger endpoint.
* Confirm the configured address and port.
* Inspect terminal output.
* Review network and port-forwarding configuration.

### 🖆 Variables Are Not Visible

Possible causes:

* Incorrect stack frame selected.
* Variable is outside the current scope.
* Variable was optimized or transformed.
* Debugger does not expose the requested runtime value.

Solutions:

* Select the correct call-stack frame.
* Inspect the variable inside its scope.
* Verify source maps.
* Evaluate the expression in the Debug Console.

### 🖆 Debugging Shows Generated JavaScript

Possible causes:

* Source maps are disabled.
* Generated source map files are missing.
* Incorrect output file configuration.
* Source map paths do not match the project structure.

Solutions:

* Enable source map generation.
* Rebuild the project.
* Verify generated `.map` files.
* Review debugger source map settings.

### 🖆 Application Starts but Debugging Does Not Begin

Possible causes:

* Incorrect `launch.json`.
* Invalid `preLaunchTask`.
* Unsupported debugger type.
* Incorrect application entry point.

Solutions:

* Validate the debug configuration.
* Verify the task label.
* Confirm the debugger extension is installed.
* Check the Debug Console and terminal output.

# 🗁 Practical Exercises

### 🖆 Exercise: Debug a JavaScript Function

Create `debug.js`:

```javascript
function calculateOrder(price, quantity, discount) {
  const subtotal = price * quantity;
  const discountAmount = subtotal * discount;
  const total = subtotal - discountAmount;

  return total;
}

const result = calculateOrder(250, 4, 0.1);

console.log("Final Total:", result);
```

Tasks:

1. Set a breakpoint on `subtotal`.
2. Start debugging.
3. Inspect `price` and `quantity`.
4. Step through each calculation.
5. Add `subtotal` and `total` to Watch.
6. Verify the final result.

### 🖆 Exercise: Use a Conditional Breakpoint

Create:

```javascript
const users = [
  { id: 1, active: true },
  { id: 2, active: false },
  { id: 3, active: true },
  { id: 4, active: false }
];

for (const user of users) {
  console.log(user);
}
```

Tasks:

1. Set a breakpoint inside the loop.
2. Configure the condition `user.active === false`.
3. Start debugging.
4. Observe when execution pauses.
5. Inspect the matching user.

### 🖆 Exercise: Debug an Asynchronous Function

Create:

```javascript
async function getProduct(id) {
  const response = await fetch(
    `https://jsonplaceholder.typicode.com/posts/${id}`
  );

  if (!response.ok) {
    throw new Error("Request failed");
  }

  const product = await response.json();

  return product;
}

getProduct(1)
  .then(console.log)
  .catch(console.error);
```

Tasks:

1. Set a breakpoint before `fetch()`.
2. Step through the asynchronous function.
3. Inspect the response.
4. Inspect the parsed JSON.
5. Investigate the error-handling path.

### 🖆 Exercise: Configure Node.js Debugging

Create a `.vscode/launch.json` configuration for a Node.js application.

Requirements:

* Use a launch configuration.
* Set the application entry point.
* Configure the working directory.
* Pass command-line arguments.
* Set an environment variable.
* Add a breakpoint.
* Start the debugging session.

# 🗁 Quick Reference

| Task | Shortcut / Location |
|---|---|
| Open Run and Debug | `Ctrl + Shift + D` |
| Start / Continue | `F5` |
| Stop | `Shift + F5` |
| Restart | `Ctrl + Shift + F5` |
| Toggle Breakpoint | `F9` |
| Step Over | `F10` |
| Step Into | `F11` |
| Step Out | `Shift + F11` |
| Debug Console | Run and Debug panel |
| Breakpoint Configuration | Source editor gutter |
| Watch Expressions | Watch panel |
| Call Stack | Call Stack panel |
| Debug Configuration | `.vscode/launch.json` |
| Task Configuration | `.vscode/tasks.json` |

# 🗁 Summary

VS Code debugging provides a structured environment for investigating application behavior.

Its major capabilities include:

* Breakpoints and conditional breakpoints.
* Logpoints and exception debugging.
* Variable and expression inspection.
* Call-stack analysis.
* Step-by-step execution control.
* Node.js and browser debugging.
* TypeScript source map debugging.
* Remote debugging and process attachment.
* Automated build integration through VS Code Tasks.

Effective debugging requires understanding program execution, runtime state, and the relationship between source code and the executing process.

# 🗁 Further Learning

* [VS Code Debugging Documentation](https://code.visualstudio.com/docs/debugtest/debugging)
* [VS Code JavaScript Debugging](https://code.visualstudio.com/docs/nodejs/nodejs-debugging)
* [VS Code Debug Configuration](https://code.visualstudio.com/docs/debugtest/debugging-configuration)
* [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/)
* [Node.js Debugging Guide](https://nodejs.org/en/learn/getting-started/debugging)
