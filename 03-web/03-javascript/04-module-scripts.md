# Module Scripts

JavaScript modules allow developers to organize code into separate files and share functionality between them using `import` and `export`.

In the browser, module scripts are loaded using the `<script type="module">` attribute.

Modules provide a structured approach to building modern JavaScript applications by supporting:

* Code organization and separation of concerns.
* Reusable functions, classes, and variables.
* Explicit dependencies between files.
* Module-level scope.
* Strict mode by default.
* Static imports and exports.
* Better maintainability for large applications.

# 🗁 Introduction to JavaScript Modules

A JavaScript module is a file that contains code intended to be used independently or shared with other modules.

For example, consider two files:

`math.js`

```javascript
export function add(a, b) {
  return a + b;
}
```

`app.js`

```javascript
import { add } from "./math.js";

console.log(add(10, 20));
```

Output:

```text
30
```

The `math.js` file exports a function, while `app.js` imports and uses it.

# 🗁 Loading Modules in HTML

Use `type="module"` to load a JavaScript file as a browser module.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>JavaScript Modules</title>

  <script type="module" src="./app.js"></script>
</head>
<body>
  <h1>JavaScript Modules</h1>
</body>
</html>
```

The browser recognizes `app.js` as a module and processes its imports and exports.

**Important characteristics:**

* Module scripts are deferred by default.
* They execute after HTML parsing.
* They use strict mode automatically.
* Their top-level variables do not become properties of the global `window` object.
* They support `import` and `export`.
* They are executed once per module identity within a document's module map.

# 🗁 Module Scope

Unlike classic scripts, JavaScript modules have their own top-level scope.

Classic script:

```html
<script>
  const message = "Hello World";
</script>

<script>
  console.log(message);
</script>
```

Output:

```text
Hello World
```

Module script:

```html
<script type="module">
  const message = "Hello World";
</script>

<script>
  console.log(typeof message);
</script>
```

Output:

```text
undefined
```

The variable declared inside the module is not available as a global variable to the classic script.

Modules also do not automatically attach top-level declarations to `window`.

# 🗁 Exporting from Modules

The `export` keyword makes selected declarations available to other modules.

**Named exports**

A module can export multiple declarations by name.

```javascript
// math.js

export const PI = 3.14159;

export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
```

Import named exports using their exported names:

```javascript
import { PI, add, subtract } from "./math.js";

console.log(PI);
console.log(add(10, 5));
console.log(subtract(10, 5));
```

Named imports can also be renamed:

```javascript
import { add as sum } from "./math.js";

console.log(sum(10, 20));
```

**Export declarations together**

You can declare functions and variables first, then export them together.

```javascript
// user.js

const username = "Iqbal";

function getUsername() {
  return username;
}

export { username, getUsername };
```

# 🗁 Default Exports

A module can have one default export.

```javascript
// user.js

export default function getUser() {
  return {
    id: 1,
    name: "Iqbal"
  };
}
```

Import a default export without curly braces:

```javascript
import getUser from "./user.js";

console.log(getUser());
```

The imported name can be different from the original declaration name:

```javascript
import fetchUser from "./user.js";
```

A module can have both a default export and named exports.

```javascript
// user.js

export const role = "Developer";

export default function getUser() {
  return "Iqbal";
}
```

```javascript
import getUser, { role } from "./user.js";

console.log(getUser());
console.log(role);
```

# 🗁 Importing Modules

The `import` statement allows one module to use declarations exported by another module.

**Named import**

```javascript
import { add, subtract } from "./math.js";
```

**Default import**

```javascript
import getUser from "./user.js";
```

**Import everything as a namespace**

```javascript
import * as MathUtils from "./math.js";

console.log(MathUtils.add(10, 20));
console.log(MathUtils.subtract(20, 10));
```

**Import with aliases**

```javascript
import { add as sum } from "./math.js";
```

**Import for side effects**

```javascript
import "./initialize.js";
```

A side-effect import loads and evaluates a module without importing any bindings.

# 🗁 Static Imports and Exports

Static `import` and `export` declarations are processed as part of the module structure.

```javascript
import { add } from "./math.js";

export const result = add(10, 20);
```

Static imports must appear at the top level of a module, not inside functions, loops, or conditional blocks.

Incorrect:

```javascript
if (isAuthenticated) {
  import { login } from "./auth.js";
}
```

Use dynamic imports when a module must be loaded conditionally or on demand.

# 🗁 Dynamic Import

Dynamic import uses the `import()` function to load a module when needed.

Unlike static imports, dynamic imports can be used inside functions and conditional statements.

```javascript
async function loadModule() {
  const module = await import("./math.js");

  console.log(module.add(10, 20));
}

loadModule();
```

Dynamic imports return a Promise that resolves to the module namespace object.

**Conditional loading:**

```javascript
if (isAuthenticated) {
  const authModule = await import("./auth.js");

  authModule.login();
}
```

Dynamic imports are useful for:

* Loading features on demand.
* Reducing initial JavaScript loading.
* Implementing lazy loading.
* Splitting large application code.
* Loading modules based on user interactions.

# 🗁 Module Dependency Graph

Modules can import other modules, creating a dependency graph.

For example:

```text
app.js
 ├── user.js
 │    └── database.js
 │
 └── products.js
      └── database.js
```

The browser follows the dependency graph to load the required modules.

A module can be imported by multiple other modules. Within the same document, the browser generally evaluates a module once for a given module identity and reuses its module instance.

# 🗁 Module Paths and URLs

Browser module imports require valid module specifiers.

**Relative paths**

```javascript
import { add } from "./math.js";
```

**Parent directory**

```javascript
import { add } from "../utils/math.js";
```

**Root-relative paths**

```javascript
import { add } from "/assets/math.js";
```

**Absolute URLs**

```javascript
import { formatDate } from "https://example.com/modules/date.js";
```

Relative module paths are resolved relative to the importing module's URL, not the HTML document's URL.

In browsers, bare specifiers such as `"react"` generally require an import map or a build tool to resolve them.

# 🗁 Import Maps

Import maps allow developers to map bare module specifiers to actual URLs.

```html
<script type="importmap">
{
  "imports": {
    "utils": "/src/utils.js",
    "math": "/src/math.js"
  }
}
</script>

<script type="module">
  import { add } from "math";
  import { formatDate } from "utils";

  console.log(add(10, 20));
</script>
```

The browser uses the import map to resolve the module specifiers.

**Important considerations:**

* Import maps must be declared before the module scripts that use them.
* They help avoid long relative import paths.
* They do not install or bundle dependencies.
* They are supported by modern browsers, but browser compatibility should be checked for older environments.

# 🗁 CORS and Module Scripts

Browser module scripts use CORS-enabled fetching.

This means module files and their dependencies must be served with appropriate cross-origin permissions when loaded from another origin.

For example:

```html
<script
  type="module"
  src="https://cdn.example.com/app.js">
</script>
```

The remote server must provide suitable CORS response headers.

Unlike classic cross-origin scripts, module scripts use CORS mode by default.

# 🗁 MIME Types

JavaScript modules should be served with a valid JavaScript MIME type.

A common MIME type is:

```text
text/javascript
```

If a module is served with an invalid MIME type, the browser may refuse to execute it.

This commonly happens when a development server returns an HTML fallback page instead of the requested JavaScript file.

# 🗁 Module Scripts and Strict Mode

JavaScript modules automatically execute in strict mode.

You do not need to write:

```javascript
"use strict";
```

For example:

```javascript
// Module script

"use strict";

username = "Iqbal";
```

The assignment above throws a `ReferenceError` because `username` has not been declared.

Strict mode helps identify certain programming mistakes and enforces more predictable JavaScript behavior.

# 🗁 Module Scripts and defer / async

Module scripts are deferred by default.

```html
<script type="module" src="./app.js"></script>
```

The browser downloads the module and its dependencies while parsing HTML, then evaluates the module after parsing completes.

Adding `defer` to a module script does not change its default behavior.

```html
<script type="module" src="./app.js" defer></script>
```

Adding `async` changes the execution timing.

```html
<script type="module" src="./app.js" async></script>
```

An async module script executes as soon as its module dependency graph is ready, without waiting for HTML parsing to finish.

# 🗁 Module Scripts and the DOM

Because module scripts are deferred by default, their code can generally access DOM elements after the HTML document has been parsed.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <script type="module" src="./app.js"></script>
</head>
<body>
  <h1 id="heading">Hello World</h1>
</body>
</html>
```

`app.js`:

```javascript
const heading = document.querySelector("#heading");

heading.textContent = "Loaded with Modules";
```

The element exists when the module executes because the document has already been parsed.

# 🗁 Top-Level await

JavaScript modules support top-level `await`.

This allows asynchronous operations to be awaited directly inside a module without wrapping them in an async function.

```javascript
// config.js

const response = await fetch("./config.json");

export const config = await response.json();
```

Another module can import the resulting value:

```javascript
// app.js

import { config } from "./config.js";

console.log(config);
```

A module containing top-level `await` is an asynchronous module. Its dependent modules wait for its evaluation to complete.

# 🗁 Common Errors

**Incorrect file path**

```javascript
import { add } from "./math";
```

In browser-native modules, the file extension should generally be included.

Correct:

```javascript
import { add } from "./math.js";
```

**Missing export**

```javascript
// math.js

function add(a, b) {
  return a + b;
}
```

```javascript
// app.js

import { add } from "./math.js";
```

This fails because `add` is not exported.

Correct:

```javascript
export function add(a, b) {
  return a + b;
}
```

**Incorrect default import syntax**

```javascript
import { getUser } from "./user.js";
```

If `getUser` is a default export, import it without curly braces.

```javascript
import getUser from "./user.js";
```

**Using modules with file:// URLs**

Opening an HTML file directly from the filesystem can cause module loading and CORS-related errors.

Use a local development server instead.

Examples include:

* VS Code Live Server.
* Vite development server.
* Python HTTP server.
* Node.js development servers.

# 🗁 Practical Project Structure

A simple browser-based JavaScript application can use the following structure:

```text
project/
│
├── index.html
│
└── src/
    ├── app.js
    ├── math.js
    ├── user.js
    └── utils/
        └── format.js
```

`index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Module Example</title>

  <script type="module" src="./src/app.js"></script>
</head>
<body>
  <h1 id="heading">JavaScript Modules</h1>
</body>
</html>
```

`src/math.js`

```javascript
export function add(a, b) {
  return a + b;
}
```

`src/user.js`

```javascript
export const user = {
  name: "Iqbal",
  role: "Developer"
};
```

`src/utils/format.js`

```javascript
export function uppercase(value) {
  return value.toUpperCase();
}
```

`src/app.js`

```javascript
import { add } from "./math.js";
import { user } from "./user.js";
import { uppercase } from "./utils/format.js";

const heading = document.querySelector("#heading");

heading.textContent = uppercase(user.name);

console.log("Addition:", add(10, 20));
console.log("User:", user);
```

# 🗁 Best Practices

* Use ES modules to organize application code into reusable files.
* Prefer named exports when a module provides multiple related features.
* Use default exports when a module has one primary responsibility or value.
* Keep module responsibilities focused.
* Use explicit file extensions in browser module imports.
* Avoid unnecessary global variables.
* Use dynamic imports for features that do not need to load immediately.
* Serve module files through an HTTP development server.
* Configure CORS correctly when loading modules across origins.
* Use import maps or a build tool when working with bare module specifiers.
* Avoid circular dependencies where possible because they can make initialization behavior harder to understand.

# 🗁 Key Takeaways

* Browser modules are loaded using `type="module"`.
* Modules support `import` and `export`.
* Each module has its own scope.
* Modules execute in strict mode automatically.
* Module scripts are deferred by default.
* Static imports define dependencies before module evaluation.
* Dynamic imports allow modules to be loaded on demand.
* Import maps help resolve bare module specifiers.
* Browser modules require appropriate MIME types and CORS permissions.
* Top-level `await` allows asynchronous operations directly inside modules.
