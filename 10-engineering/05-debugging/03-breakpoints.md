# Breakpoints

Breakpoints are debugging controls that pause program execution at specific locations or under defined conditions. They allow developers to inspect the program's current state, understand execution flow, and identify the source of unexpected behavior.

Instead of relying entirely on log statements, breakpoints let you examine variables, call stacks, scope, and runtime behavior while the program is paused.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain how breakpoints work.
* Set and manage different types of breakpoints.
* Control execution using debugger stepping commands.
* Inspect variables, scopes, expressions, and call stacks.
* Debug JavaScript and TypeScript applications.
* Configure breakpoints in VS Code and browser DevTools.
* Debug asynchronous code effectively.
* Apply breakpoint-based debugging to practical problems.

# 🗁 Understanding Breakpoints

### 🖆 What Is a Breakpoint?

A breakpoint is a marker placed on an executable line of code where a debugger should pause execution.

When the program reaches an enabled breakpoint, the debugger suspends the relevant execution thread or task and exposes its current runtime state.

Consider this example:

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

You can place a breakpoint on:

```javascript
const tax = subtotal * 0.15;
```

When execution reaches that line, inspect:

* `price`
* `quantity`
* `subtotal`
* The current call stack
* Local and global scope
* The next statement that will execute

This helps determine whether the calculation is receiving correct inputs and producing the expected intermediate values.

### 🖆 How Breakpoints Work

A typical breakpoint debugging session follows this sequence:

```mermaid
flowchart TD
    A["Start program"] --> B["Execute statements"]
    B --> C{"Breakpoint reached?"}
    C -->|No| B
    C -->|Yes| D["Pause execution"]
    D --> E["Inspect runtime state"]
    E --> F{"Need more investigation?"}
    F -->|Yes| G["Step through execution"]
    G --> E
    F -->|No| H["Continue execution"]
    H --> I["Program completes"]
```

### 🖆 Why Use Breakpoints?

Breakpoints are useful when:

* A function returns an unexpected value.
* A variable changes unexpectedly.
* A loop executes too many or too few times.
* A conditional branch behaves incorrectly.
* An API response is processed incorrectly.
* An asynchronous operation produces unexpected results.
* An exception occurs somewhere in a complex execution path.
* A bug depends on a specific runtime state.

# 🗁 Types of Breakpoints

### 🖆 Line Breakpoints

A line breakpoint pauses execution when the debugger reaches a specific executable source-code line.

Example:

```javascript
function createUser(name, email) {
  const normalizedName = name.trim();
  const normalizedEmail = email.toLowerCase();

  return {
    name: normalizedName,
    email: normalizedEmail
  };
}

createUser("  Alice  ", "ALICE@EXAMPLE.COM");
```

Place a line breakpoint on:

```javascript
const normalizedEmail = email.toLowerCase();
```

Inspect the original and normalized values.

**Common uses:**

* Inspecting function inputs.
* Checking intermediate calculations.
* Understanding execution order.
* Investigating unexpected state changes.

### 🖆 Conditional Breakpoints

A conditional breakpoint pauses execution only when a specified expression evaluates to true.

Example:

```javascript
for (let index = 0; index < 100; index++) {
  const result = index * 2;

  console.log(result);
}
```

Suppose you only want to pause when `index` equals `50`.

Set a condition:

```javascript
index === 50
```

The debugger ignores other iterations and pauses only when the condition is satisfied.

Other examples:

```javascript
userId === 100
```

```javascript
order.status === "failed"
```

```javascript
amount > 10000
```

```javascript
items.length === 0
```

**Common uses:**

* Debugging large loops.
* Investigating specific records.
* Finding unusual application states.
* Avoiding repeated manual pauses.

### 🖆 Logpoints

A logpoint produces diagnostic output when execution reaches a particular line without pausing the program.

Example:

```javascript
function processOrder(order) {
  const total = order.items.reduce(
    (sum, item) => sum + item.price,
    0
  );

  return total;
}
```

A logpoint could output:

```text
Order ID: {order.id}, Total: {total}
```

Logpoints are useful when you need runtime information but do not want to interrupt execution.

They are particularly helpful when:

* Debugging frequently executed code.
* Investigating application behavior without stopping execution.
* Observing values across repeated events.
* Avoiding temporary logging statements in source files.

### 🖆 Function Breakpoints

A function breakpoint pauses execution when a particular function is called, where supported by the debugger.

Example:

```javascript
function authenticateUser(credentials) {
  return validateCredentials(credentials);
}
```

A function breakpoint on `authenticateUser` can help investigate every invocation without manually locating a specific line.

Function breakpoints are useful when:

* A function is called from multiple locations.
* The caller is unknown.
* You want to inspect every invocation.
* You are investigating an unexpected execution path.

Availability and configuration vary across debugging environments.

### 🖆 Exception Breakpoints

Exception breakpoints pause execution when an exception occurs.

Depending on the debugger, they can be configured to pause for:

* Uncaught exceptions.
* Caught exceptions.
* Both caught and uncaught exceptions.

Example:

```javascript
function divide(a, b) {
  if (b === 0) {
    throw new Error("Division by zero");
  }

  return a / b;
}

divide(10, 0);
```

An exception breakpoint can stop execution when the error is thrown, allowing you to inspect the original execution context.

This is especially useful when an exception is caught by a higher-level error handler and its original source is difficult to identify.

### 🖆 Data Breakpoints and Watchpoints

A data breakpoint pauses execution when a particular variable or memory location changes.

Example:

```javascript
let accountBalance = 1000;

function withdraw(amount) {
  accountBalance -= amount;
}

withdraw(200);
```

A data breakpoint on `accountBalance` can help identify the operation that changes its value.

Data breakpoints are supported by certain debuggers and runtime environments. Support for ordinary JavaScript variables is limited and differs from native debugging environments such as C++ or C#.

Do not confuse a debugger's variable watch expression with a data breakpoint:

* A watch expression displays or evaluates a value.
* A data breakpoint pauses execution when a supported memory location changes.

### 🖆 DOM Breakpoints

Browser DevTools provides DOM breakpoints for investigating changes to HTML elements.

Common DOM breakpoint types include:

* Subtree modifications.
* Attribute modifications.
* Node removal.

For example, suppose a JavaScript function unexpectedly removes an element:

```javascript
const element = document.querySelector("#notification");

element.remove();
```

A DOM breakpoint on that element can help identify the code responsible for removing it.

### 🖆 Event Listener Breakpoints

Event listener breakpoints pause execution when selected browser events occur.

Examples include:

* Click events.
* Keyboard events.
* Mouse events.
* Form submissions.
* Focus and blur events.
* Certain network and lifecycle events.

They are useful when you know what interaction triggers a problem but do not know which event handler processes it.

### 🖆 Inline and Hit-Count Breakpoints

Some debuggers support additional breakpoint controls.

**Inline breakpoints** allow a breakpoint to be placed at a specific executable location within a line containing multiple statements, when supported by the debugger.

**Hit-count breakpoints** pause only after a breakpoint has been reached a specified number of times.

For example, a hit-count condition might be:

```text
Pause after 10 hits
```

This is useful for investigating behavior that appears only after repeated execution.

# 🗁 Controlling Program Execution

When a breakpoint pauses execution, the debugger provides commands for controlling how the program proceeds.

### 🖆 Continue

Continue resumes execution until:

* Another breakpoint is reached.
* An exception interrupts execution.
* The program completes.
* Another debugger pause condition occurs.

Use it when you have finished inspecting the current state.

### 🖆 Step Over

Step Over executes the current statement and moves to the next statement without entering function calls.

Example:

```javascript
const result = calculateTotal(100, 3);
console.log(result);
```

When execution is paused on the first line, Step Over executes `calculateTotal()` as one operation from the current debugging perspective.

Use it when you want to inspect the surrounding code without entering every called function.

### 🖆 Step Into

Step Into enters a function call so you can inspect its internal execution.

Example:

```javascript
const result = calculateTotal(100, 3);
```

If execution is paused on this statement, Step Into enters `calculateTotal()`.

Use it when you suspect the problem exists inside a called function.

### 🖆 Step Out

Step Out continues execution until the current function returns to its caller.

Use it when you have finished investigating a function and want to return to the calling context.

### 🖆 Pause and Resume

Pause interrupts execution at the next available debugger pause point, where supported.

Resume continues execution after a pause.

These commands are useful when an application is running and you need to inspect its current execution state without adding a permanent breakpoint.

### 🖆 Execution Commands Comparison

| Command | Behavior | Typical use |
|---|---|---|
| Continue | Runs until another pause condition | Resume normal execution |
| Step Over | Executes current statement without entering called functions | Inspect surrounding logic |
| Step Into | Enters a called function | Investigate function internals |
| Step Out | Runs until the current function returns | Return to caller |
| Pause | Interrupts running execution at an available pause point | Inspect current execution |
| Resume | Continues after a pause | Continue application execution |

# 🗁 Inspecting Runtime State

### 🖆 Local Variables

Local variables are declared within a function or block and are available according to their lexical scope.

Example:

```javascript
function calculateDiscount(price, discountRate) {
  const discount = price * discountRate;
  const finalPrice = price - discount;

  return finalPrice;
}
```

When execution pauses inside this function, inspect:

```text
price
discountRate
discount
finalPrice
```

Verify that each value matches the expected calculation.

### 🖆 Watch Expressions

Watch expressions allow you to monitor specific variables or evaluate expressions while execution is paused.

Examples:

```javascript
price
```

```javascript
price * discountRate
```

```javascript
users.length
```

```javascript
order.items.reduce((sum, item) => sum + item.price, 0)
```

Watch expressions are useful for checking derived values without modifying application code.

Be aware that evaluating an expression can invoke getters or other code with side effects. Prefer simple, side-effect-free expressions.

### 🖆 Scope Inspection

A debugger can expose different variable scopes.

Common scopes include:

* Local scope.
* Block scope.
* Closure scope.
* Module scope.
* Global scope.

Example:

```javascript
const taxRate = 0.15;

function calculateTotal(price) {
  const discount = 10;

  return function () {
    const subtotal = price - discount;
    return subtotal + subtotal * taxRate;
  };
}
```

Inside the returned function, inspect:

* `subtotal` in the local scope.
* `price` and `discount` through the closure.
* `taxRate` through the outer module or global scope, depending on the execution environment.

### 🖆 Call Stack Inspection

The call stack represents the active sequence of function calls.

Example:

```javascript
function startApplication() {
  processOrder();
}

function processOrder() {
  calculateTotal();
}

function calculateTotal() {
  debugger;
}

startApplication();
```

At the `debugger` statement, the call stack conceptually contains:

```text
calculateTotal
processOrder
startApplication
global execution context
```

The call stack helps identify:

* Which function called the current function.
* Where execution originated.
* How the program reached the current line.
* Whether an unexpected caller is involved.

### 🖆 Async Call Stacks

Modern debuggers can preserve asynchronous call-stack information for supported operations.

Consider:

```javascript
async function loadUser(userId) {
  const response = await fetch(`/api/users/${userId}`);
  const user = await response.json();

  return user;
}

async function initialize() {
  const user = await loadUser(42);
  console.log(user);
}

initialize();
```

When debugging this code, inspect:

* The current asynchronous function.
* The `await` expression.
* The promise's fulfilled or rejected state.
* The originating asynchronous call chain when available.

Async stack visibility depends on the runtime and debugger configuration.

# 🗁 Debugging JavaScript and TypeScript

### 🖆 Using Breakpoints in VS Code

Visual Studio Code provides an integrated debugger for JavaScript and TypeScript.

Typical workflow:

1. Open the project in VS Code.
2. Open the source file.
3. Click beside the line number to add a breakpoint.
4. Open the Run and Debug panel.
5. Start an appropriate debugging configuration.
6. Wait for execution to reach the breakpoint.
7. Inspect variables, watch expressions, and the call stack.
8. Use the stepping controls to investigate execution.

Useful keyboard shortcuts can vary by operating system and customized keybindings. Check the VS Code keyboard shortcut reference for the current configuration.

### 🖆 Node.js Debug Configuration

A Node.js application can be debugged through VS Code using a `launch.json` configuration.

Example project:

```text
my-project/
├── src/
│   └── index.js
└── .vscode/
    └── launch.json
```

Example `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Node.js Application",
      "program": "${workspaceFolder}/src/index.js",
      "skipFiles": [
        "<node_internals>/**"
      ]
    }
  ]
}
```

This configuration launches the Node.js application and skips Node.js internal files during stepping.

For TypeScript projects, configure the compiled JavaScript entry point and ensure source maps are generated and available.

### 🖆 Using Chrome DevTools

Chrome DevTools provides breakpoint-based debugging for browser applications.

Typical workflow:

1. Open the application in Chrome.
2. Open DevTools.
3. Select the Sources panel.
4. Locate the JavaScript or TypeScript source.
5. Click beside an executable line number.
6. Reload the application or trigger the relevant interaction.
7. Inspect the paused execution state.

The Sources panel provides:

* Line breakpoints.
* Conditional breakpoints.
* Logpoints.
* Event listener breakpoints.
* DOM breakpoints.
* Exception breakpoints.
* Scope inspection.
* Call stack inspection.
* Watch expressions.

### 🖆 Debugging TypeScript Source Maps

TypeScript is commonly compiled into JavaScript before execution.

Source maps connect generated JavaScript back to its original TypeScript source.

Example `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "sourceMap": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true
  },
  "include": [
    "src/**/*.ts"
  ]
}
```

With source maps enabled, supported debuggers can map breakpoints and runtime execution back to the original TypeScript files.

If breakpoints appear unbound or do not trigger, investigate:

* Whether source maps were generated.
* Whether the generated JavaScript is current.
* Whether the debugger points to the correct output directory.
* Whether source-map paths match the project structure.
* Whether the application is executing the expected build.

### 🖆 Debugging Minified and Transpiled Code

Production JavaScript may be minified or transformed by build tools.

This can make debugging difficult because:

* Variable names may be shortened.
* Multiple statements may be combined.
* Source locations may not match original files.
* Function names may be difficult to recognize.

Use source maps when available and ensure the deployed artifacts correspond to the correct build.

# 🗁 Practical Examples

### 🖆 Example: Finding an Incorrect Calculation

Consider this implementation:

```javascript
function calculateAverage(numbers) {
  let total = 0;

  for (let index = 0; index <= numbers.length; index++) {
    total += numbers[index];
  }

  return total / numbers.length;
}

const average = calculateAverage([10, 20, 30]);

console.log(average);
```

The function produces an unexpected result because the loop uses:

```javascript
index <= numbers.length
```

The final iteration accesses an array index that does not exist.

Place a breakpoint inside the loop:

```javascript
for (let index = 0; index <= numbers.length; index++) {
  total += numbers[index];
}
```

Inspect the values:

| Iteration | `index` | `numbers[index]` | `total` |
|---|---:|---:|---:|
| 1 | 0 | 10 | 10 |
| 2 | 1 | 20 | 30 |
| 3 | 2 | 30 | 60 |
| 4 | 3 | undefined | NaN |

The problem becomes clear when the debugger reaches the final iteration.

Correct implementation:

```javascript
function calculateAverage(numbers) {
  if (numbers.length === 0) {
    throw new Error("Cannot calculate average of an empty array");
  }

  let total = 0;

  for (let index = 0; index < numbers.length; index++) {
    total += numbers[index];
  }

  return total / numbers.length;
}
```

### 🖆 Example: Conditional Breakpoint in a Loop

Suppose an order-processing function handles hundreds of orders, but only one order produces an incorrect result.

```javascript
function processOrders(orders) {
  for (const order of orders) {
    const total = order.items.reduce(
      (sum, item) => sum + item.price,
      0
    );

    console.log(order.id, total);
  }
}
```

Set a breakpoint on the calculation and use this condition:

```javascript
order.id === "ORD-500"
```

The debugger will pause only for the matching order.

### 🖆 Example: Investigating an Unexpected Function Call

```javascript
function submitForm(data) {
  validateForm(data);
  saveForm(data);
  notifyUser();
}

function validateForm(data) {
  if (!data.email) {
    throw new Error("Email is required");
  }
}

function saveForm(data) {
  console.log("Saving form", data);
}

function notifyUser() {
  console.log("Form submitted");
}

submitForm({ name: "Alice" });
```

Set a breakpoint inside `validateForm()`.

Inspect the call stack to identify how the function was reached and inspect `data` to determine why validation fails.

# 🗁 Breakpoints in Asynchronous Applications

### 🖆 Debugging Promises

```javascript
function loadData() {
  return fetch("/api/data")
    .then(response => response.json())
    .then(data => {
      return data;
    })
    .catch(error => {
      console.error(error);
    });
}
```

Useful breakpoint locations include:

* Before the network request.
* Inside the first `.then()` callback.
* Inside the second `.then()` callback.
* Inside the `.catch()` callback.

Inspect the response, parsed data, and error state.

### 🖆 Debugging Async and Await

```javascript
async function getUser(userId) {
  try {
    const response = await fetch(`/api/users/${userId}`);

    const user = await response.json();

    return user;
  } catch (error) {
    console.error(error);
    throw error;
  }
}
```

Place breakpoints:

* Before `fetch()`.
* After the first `await`.
* After parsing the response.
* Inside the `catch` block.

This helps distinguish network failures, HTTP response problems, JSON parsing errors, and application-level issues.

### 🖆 Debugging Event Handlers

```javascript
const button = document.querySelector("#submit");

button.addEventListener("click", event => {
  console.log("Button clicked", event);

  submitForm();
});
```

Place a breakpoint inside the event handler to inspect:

* The event object.
* The target element.
* Event propagation.
* Form state.
* Function execution order.

### 🖆 Debugging Race Conditions

A race condition occurs when program behavior depends on the timing or ordering of concurrent operations.

Example:

```javascript
let currentRequest = 0;

async function search(query) {
  const requestId = ++currentRequest;

  const response = await fetch(
    `/api/search?q=${encodeURIComponent(query)}`
  );

  const results = await response.json();

  console.log(requestId, results);
}
```

Use breakpoints to inspect request IDs and completion order.

Be aware that pausing execution changes timing. Some race conditions may disappear or behave differently while debugging. Use logging, tracing, and concurrency-aware tests alongside breakpoints.

# 🗁 Breakpoint Best Practices

### 🖆 Place Breakpoints Strategically

Prefer lines that reveal meaningful state transitions:

* Before a complex calculation.
* After external data is received.
* Before a database operation.
* Inside an unexpected conditional branch.
* At the beginning of a suspicious function.
* Immediately before an incorrect value is returned.

Avoid placing breakpoints randomly throughout large files.

### 🖆 Use Conditional Breakpoints for Repeated Execution

Use conditions to narrow down specific cases instead of pausing on every iteration or function invocation.

This reduces debugging time and makes the investigation more focused.

### 🖆 Inspect Values at Different Execution Points

Compare values before and after an operation.

For example:

```javascript
const originalPrice = 100;
const discount = 20;

const finalPrice = originalPrice - discount;
```

Inspect:

* `originalPrice` before calculation.
* `discount` before calculation.
* `finalPrice` after calculation.

This helps identify exactly where the result becomes incorrect.

### 🖆 Avoid Leaving Debugging Statements in Production

Temporary debugging statements such as:

```javascript
debugger;
```

can interrupt execution when developer tools are attached.

Remove unnecessary debugger statements before committing or deploying code.

### 🖆 Avoid Exposing Sensitive Information

Do not copy passwords, access tokens, session identifiers, personal information, or confidential production data into logs, screenshots, or shared debugging sessions.

Use sanitized test data whenever possible.

### 🖆 Understand Debugger Side Effects

Debugging can change execution timing and may affect:

* Race conditions.
* Timeouts.
* Real-time interactions.
* Concurrent operations.
* Performance-sensitive code.

Use other diagnostic techniques when pausing execution changes the behavior being investigated.

# 🗁 Common Breakpoint Problems

### 🖆 Breakpoint Does Not Trigger

Possible causes:

* The relevant code path never executes.
* The breakpoint is disabled.
* The source file is not the one being executed.
* Source maps are incorrect or missing.
* The application is running an outdated build.
* The breakpoint is placed on a non-executable line.
* The condition evaluates to false.

### 🖆 Breakpoint Appears Unbound

An unbound breakpoint means the debugger cannot currently associate the breakpoint with an executable location.

Investigate:

* Source-map configuration.
* Build output.
* File paths.
* Runtime attachment.
* Whether the source has been loaded.

### 🖆 Debugger Pauses Too Frequently

Possible causes:

* Too many breakpoints are enabled.
* A breakpoint is inside a frequently executed loop.
* A function breakpoint catches repeated calls.
* Exception breakpoints pause on expected exceptions.

Use conditional breakpoints, disable unnecessary breakpoints, or replace them with logpoints.

### 🖆 Debugger Shows Unexpected Values

Possible causes:

* The value has changed since the expected operation.
* The debugger is showing a different scope.
* A closure retains an earlier value.
* An asynchronous operation completed in an unexpected order.
* The application is executing a different build.
* A watch expression invokes code with side effects.

# 🗁 Practical Exercises

### 🖆 Exercise: Find the Incorrect Loop

Debug this function using a line breakpoint:

```javascript
function findMaximum(numbers) {
  let maximum = 0;

  for (let index = 0; index < numbers.length; index++) {
    if (numbers[index] > maximum) {
      maximum = numbers[index];
    }
  }

  return maximum;
}

console.log(findMaximum([-10, -5, -20]));
```

Tasks:

* Place a breakpoint inside the loop.
* Inspect `maximum` and `numbers[index]`.
* Identify why the result is incorrect.
* Correct the initial value.
* Test with positive, negative, and empty arrays.

### 🖆 Exercise: Use a Conditional Breakpoint

```javascript
const users = [
  { id: 1, name: "Alice", active: true },
  { id: 2, name: "Bob", active: false },
  { id: 3, name: "Charlie", active: true },
  { id: 4, name: "David", active: false }
];

for (const user of users) {
  console.log(user.name, user.active);
}
```

Tasks:

* Set a breakpoint inside the loop.
* Add a condition that pauses only for inactive users.
* Inspect the matching user.
* Continue execution to the next matching user.

### 🖆 Exercise: Debug an Async Function

```javascript
async function loadProducts() {
  const response = await fetch("/api/products");

  const products = await response.json();

  return products.filter(product => product.active);
}
```

Tasks:

* Set a breakpoint before the request.
* Set another breakpoint after the response.
* Inspect the response status.
* Inspect the parsed products.
* Step through the filtering operation.
* Investigate the error path.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a breakpoint?
2. What is the difference between a line breakpoint and a conditional breakpoint?
3. When should you use a logpoint?
4. What does Step Into do?
5. What does Step Over do?
6. What does Step Out do?
7. What information does the call stack provide?
8. What is the purpose of a watch expression?
9. Why are source maps important when debugging TypeScript?
10. Why can breakpoints make race conditions difficult to reproduce?

### 🖆 Answers

1. A breakpoint pauses program execution at a specified location or condition.
2. A line breakpoint pauses whenever execution reaches its location; a conditional breakpoint pauses only when its condition is satisfied.
3. Use a logpoint when you need diagnostic output without interrupting execution.
4. Step Into enters a called function.
5. Step Over executes the current statement without entering called functions.
6. Step Out continues until the current function returns.
7. The call stack shows the active function-call sequence and how execution reached the current location.
8. A watch expression monitors or evaluates selected runtime values.
9. Source maps connect generated JavaScript to original TypeScript source locations.
10. Pausing changes execution timing and may alter the behavior of timing-sensitive operations.

# 🗁 Breakpoint Debugging Checklist

### 🖆 Before Debugging

* [ ] Reproduce the issue consistently.
* [ ] Identify the relevant source file.
* [ ] Find the suspected execution path.
* [ ] Set a breakpoint at a meaningful location.
* [ ] Configure conditions when necessary.

### 🖆 During Debugging

* [ ] Inspect local variables.
* [ ] Inspect closure and global scopes where relevant.
* [ ] Review the call stack.
* [ ] Evaluate useful watch expressions.
* [ ] Step through suspicious statements.
* [ ] Inspect asynchronous execution where relevant.
* [ ] Verify assumptions against actual runtime values.

### 🖆 After Debugging

* [ ] Identify the root cause.
* [ ] Correct the underlying problem.
* [ ] Add or update automated tests.
* [ ] Remove temporary debugger statements.
* [ ] Remove unnecessary breakpoints.
* [ ] Verify the fix in the relevant environment.
* [ ] Review the final changes before committing.

# 🗁 Key Takeaways

* Breakpoints pause execution so developers can inspect runtime behavior.
* Line, conditional, exception, function, and logpoint controls support different debugging scenarios.
* Step Over, Step Into, and Step Out provide precise execution control.
* Variables, scopes, watch expressions, and call stacks reveal the current program state.
* VS Code and browser DevTools provide integrated breakpoint debugging.
* Source maps make debugging TypeScript and transformed JavaScript easier.
* Asynchronous applications require careful inspection of promises, events, and execution order.
* Strategic breakpoint placement makes debugging faster and more effective.
* Debugging should lead to a verified root cause and a tested correction.
