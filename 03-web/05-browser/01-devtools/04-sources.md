# Sources Panel

The Sources panel is a browser Developer Tools feature used to inspect, debug, and modify JavaScript source code while a webpage is running.

It provides an interactive debugging environment with support for breakpoints, execution control, variable inspection, call stacks, and source maps.

The Sources panel is particularly useful for investigating complex JavaScript behavior and understanding how application code executes.

Common use cases include:

* Inspecting JavaScript source files.
* Setting and managing breakpoints.
* Debugging functions step by step.
* Inspecting variables and expressions.
* Analyzing call stacks.
* Debugging asynchronous code.
* Working with source maps.
* Investigating runtime errors.

# 🗁 Opening the Sources Panel

To open the Sources panel:

* Open browser Developer Tools.
* Select the **Sources** tab.
* Browse the loaded source files.
* Select a JavaScript file to inspect its contents.

Common shortcuts for opening Developer Tools:

| Browser | Windows / Linux | macOS |
| --- | --- | --- |
| Chrome | `F12` or `Ctrl + Shift + I` | `Cmd + Option + I` |
| Firefox | `F12` or `Ctrl + Shift + I` | `Cmd + Option + I` |
| Edge | `F12` or `Ctrl + Shift + I` | `Cmd + Option + I` |

# 🗁 Sources Panel Interface

The Sources panel commonly contains several areas:

* **File Navigator:** Displays loaded source files and resources.
* **Code Editor:** Displays the selected source code.
* **Breakpoints:** Lists configured breakpoints.
* **Call Stack:** Displays the current function execution path.
* **Scope:** Displays variables available in the current execution context.
* **Watch:** Monitors selected expressions during debugging.
* **Debugger Controls:** Provides controls for stepping through execution.

The exact layout and available features vary between browsers.

# 🗁 Inspecting Source Files

The file navigator displays resources loaded by the current webpage.

Example project:

```text
website/
├── index.html
├── assets/
│   ├── app.js
│   ├── styles.css
│   └── logo.svg
└── modules/
    ├── auth.js
    └── user.js
```

The Sources panel allows developers to:

* Open JavaScript files.
* Navigate through directories.
* Search for source code.
* Inspect loaded resources.
* Examine bundled JavaScript.
* View source files mapped from compiled code.

Depending on the browser and project configuration, source files may be grouped by domain, filesystem, or resource type.

# 🗁 Breakpoints

A breakpoint pauses JavaScript execution at a specified location.

This allows developers to inspect the application's state before execution continues.

Example:

```javascript
function calculateTotal(price, quantity) {
  const subtotal = price * quantity;
  const tax = subtotal * 0.1;
  const total = subtotal + tax;

  return total;
}

calculateTotal(100, 5);
```

To set a breakpoint:

* Open the JavaScript file.
* Locate the desired line.
* Click the line number.
* Execute the function.
* The browser pauses when execution reaches the breakpoint.

When paused, developers can inspect variables, evaluate expressions, and control execution.

# 🗁 Conditional Breakpoints

A conditional breakpoint pauses execution only when a specified expression evaluates to true.

Consider:

```javascript
function processOrder(order) {
  const total = order.price * order.quantity;

  return total;
}
```

Suppose you want to pause only when the order quantity is greater than 10.

Set a conditional breakpoint with:

```javascript
order.quantity > 10
```

This avoids stopping execution for every function call.

Conditional breakpoints are especially useful when debugging loops, event handlers, and frequently executed functions.

# 🗁 Logpoints

A logpoint displays a message in the Console when execution reaches a specific line without pausing the application.

For example, a logpoint expression might be:

```javascript
`Current order quantity: ${order.quantity}`
```

Logpoints are useful when developers need to inspect values without interrupting execution.

They can reduce the need to insert temporary `console.log()` statements into application source code.

# 🗁 Debugger Statement

JavaScript provides the `debugger` statement to trigger a breakpoint when developer tools are available.

Example:

```javascript
function calculateTotal(price, quantity) {
  const subtotal = price * quantity;

  debugger;

  return subtotal;
}

calculateTotal(100, 5);
```

When the browser executes the `debugger` statement, JavaScript execution pauses if debugging is active.

If no debugger is available, the statement has no effect.

Remove temporary `debugger` statements before production deployment.

# 🗁 Stepping Through Code

When execution pauses at a breakpoint, debugger controls allow developers to execute code incrementally.

Common controls include:

| Control | Purpose |
| --- | --- |
| Resume | Continues execution until another breakpoint |
| Step Over | Executes the current statement without entering called functions |
| Step Into | Enters the function called by the current statement |
| Step Out | Continues execution until the current function returns |
| Step | Executes the next statement according to the debugger's stepping behavior |
| Deactivate Breakpoints | Temporarily disables breakpoints |

Example:

```javascript
function calculateTax(amount) {
  return amount * 0.1;
}

function calculateTotal(price, quantity) {
  const subtotal = price * quantity;
  const tax = calculateTax(subtotal);

  return subtotal + tax;
}

calculateTotal(100, 5);
```

Place a breakpoint inside `calculateTotal()`.

* Use **Step Over** to execute the current statement without entering `calculateTax()`.
* Use **Step Into** to enter `calculateTax()`.
* Use **Step Out** to return to the calling function.
* Use **Resume** to continue normal execution.

These controls help trace program execution and identify incorrect calculations or unexpected behavior.

# 🗁 Scope and Variable Inspection

When execution pauses, the Scope panel displays variables available in the current execution context.

Common scopes include:

* **Local:** Variables declared within the current function.
* **Closure:** Variables available through enclosing lexical environments.
* **Global:** Variables accessible from the global execution context.
* **Module:** Module-level bindings where applicable.

Example:

```javascript
const taxRate = 0.1;

function calculateTotal(price, quantity) {
  const subtotal = price * quantity;
  const tax = subtotal * taxRate;

  return subtotal + tax;
}

calculateTotal(100, 5);
```

At a breakpoint inside `calculateTotal()`, you can inspect:

```text
price = 100
quantity = 5
subtotal = 500
taxRate = 0.1
tax = 50
```

This helps identify unexpected variable values and incorrect program state.

# 🗁 Watch Expressions

Watch expressions allow developers to monitor selected expressions while debugging.

Example:

```javascript
price * quantity
```

Other useful expressions:

```javascript
subtotal
```

```javascript
subtotal * taxRate
```

```javascript
user.name
```

The debugger evaluates watch expressions in the current execution context when possible.

Watch expressions are useful for monitoring calculations and object properties without repeatedly typing expressions into the Console.

# 🗁 Call Stack

The Call Stack displays the sequence of active function calls that led to the current execution point.

Example:

```javascript
function first() {
  second();
}

function second() {
  third();
}

function third() {
  debugger;
}

first();
```

When execution pauses, the call stack resembles:

```text
third()
second()
first()
Global
```

The stack helps developers understand how a function was reached.

Selecting a different stack frame allows inspection of the variables and execution context associated with that frame.

# 🗁 Event Listener Breakpoints

Event listener breakpoints pause execution when specific browser events occur.

Common categories include:

* Mouse events.
* Keyboard events.
* Form events.
* Clipboard events.
* Touch events.
* Animation events.
* Timer events.

For example, selecting a mouse click event breakpoint can help locate the JavaScript handler responsible for a particular interaction.

This is useful when debugging event delegation, complex interfaces, and unexpected event behavior.

Available event categories and controls vary between browsers.

# 🗁 Exception Breakpoints

Exception breakpoints pause execution when JavaScript throws an exception.

Common options include:

* Pause on uncaught exceptions.
* Pause on caught exceptions.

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

Enabling exception breakpoints helps locate the exact source location where an error originates.

Pausing on caught exceptions can also help investigate errors that application code handles internally.

# 🗁 Source Maps

Source maps connect generated JavaScript to original source files.

For example, TypeScript may be transformed into JavaScript during a build process.

Without source maps, developers may need to debug generated JavaScript.

With source maps, compatible developer tools can display the original TypeScript source.

Example:

```text
src/
└── main.ts

dist/
├── main.js
└── main.js.map
```

The source map allows the debugger to associate generated JavaScript positions with their original TypeScript locations.

Source maps are particularly important when debugging:

* TypeScript applications.
* Bundled JavaScript.
* Minified production code.
* Transformed JavaScript.
* Complex build pipelines.

# 🗁 Pretty Printing

Minified JavaScript is difficult to inspect because code is compressed into fewer lines and unnecessary whitespace is removed.

Pretty printing formats the code to make it easier to read.

Minified example:

```javascript
function add(a,b){return a+b}console.log(add(5,10));
```

Formatted example:

```javascript
function add(a, b) {
  return a + b;
}

console.log(add(5, 10));
```

Browser Developer Tools provide a pretty-print option for supported source files.

Pretty printing improves readability but does not restore original variable names, comments, or source structure.

Source maps are needed to recover mappings to the original source when available.

# 🗁 Local Overrides and Workspaces

Some browser developer tools provide features for modifying and testing local copies of resources.

**Local Overrides**

Local Overrides allow supported browsers to save modified network resources locally and use those modified versions during subsequent page loads.

This is useful for testing changes without modifying the original server resources.

**Workspaces**

Workspaces can associate browser-loaded source files with local project files.

Depending on browser support and configuration, edits made in Developer Tools can be synchronized with local files.

These features are useful for testing CSS and JavaScript changes directly against a running website.

They are not a replacement for normal source control and project development workflows.

# 🗁 Practical Debugging Example

Consider a shopping application that calculates an incorrect order total.

```javascript
function calculateOrder(price, quantity, discount) {
  const subtotal = price * quantity;

  const discountAmount = subtotal * discount;

  const total = subtotal - discountAmount;

  return total;
}

const result = calculateOrder(100, 5, 10);

console.log(result);
```

The expected discount is 10%, but the function receives `10` instead of `0.1`.

Debugging workflow:

* Open the Sources panel.
* Locate the JavaScript file.
* Set a breakpoint inside `calculateOrder()`.
* Execute the function.
* Inspect `price`, `quantity`, and `discount`.
* Evaluate `discountAmount`.
* Identify the incorrect discount value.
* Correct the function call.

Corrected code:

```javascript
const result = calculateOrder(100, 5, 0.1);
```

Expected result:

```text
450
```

# 🗁 Best Practices

* Use breakpoints instead of relying exclusively on Console logging.
* Use conditional breakpoints for frequently executed functions.
* Use logpoints when you need diagnostic output without pausing execution.
* Inspect Scope and Call Stack to understand program state.
* Use exception breakpoints to investigate runtime errors.
* Enable source maps for TypeScript and bundled applications.
* Use pretty printing when inspecting minified JavaScript.
* Remove temporary `debugger` statements before production deployment.
* Use Local Overrides carefully when testing changes against remote resources.

# 🗁 Key Takeaways

* The Sources panel provides a JavaScript debugging environment.
* Breakpoints pause execution at specific locations.
* Conditional breakpoints pause only when their expressions are satisfied.
* Stepping controls allow developers to execute code incrementally.
* Scope and Watch help inspect variables and expressions.
* Call Stack reveals the sequence of active function calls.
* Source maps make compiled and bundled code easier to debug.
* Exception and event listener breakpoints help investigate complex runtime behavior.
