# ECMAScript Modules (ESM)

ECMAScript Modules (ESM) are the standardized JavaScript module system used to organize, share, and reuse code across JavaScript applications.

ESM provides `import` and `export` statements for managing dependencies between modules.

Node.js supports ESM alongside its traditional CommonJS module system.

ESM is the standard module system for modern JavaScript development and is widely used in frontend applications, backend applications, libraries, and development tools.

# 🗁 What Are ECMAScript Modules?

ECMAScript Modules are part of the official JavaScript language specification.

They allow developers to divide an application into independent files and expose selected functionality through exports.

For example:

```text
project/
├── package.json
├── app.js
└── math.js
```

`math.js`:

```javascript
export function add(a, b) {
  return a + b;
}
```

`app.js`:

```javascript
import { add } from "./math.js";

console.log(add(10, 20));
```

Output:

```text
30
```

The `export` keyword makes the function available to other modules, while `import` allows another module to use it.

# 🗁 Why Use ECMAScript Modules?

ESM provides several advantages:

* Standardized JavaScript module syntax.
* Static dependency declarations.
* Named and default exports.
* Better support for static analysis.
* Top-level `await`.
* Clear module boundaries.
* Live bindings between importing and exporting modules.
* Broad support across browsers and modern JavaScript runtimes.

ESM also provides a consistent module system across frontend and backend JavaScript development.

# 🗁 Enabling ESM in Node.js

Node.js supports multiple ways to identify an ECMAScript Module.

**Using package.json**

Add `"type": "module"` to your package configuration.

```json
{
  "name": "node-learning",
  "version": "1.0.0",
  "type": "module"
}
```

With this configuration, `.js` files within the package scope are interpreted as ESM.

Example:

```javascript
// app.js

import path from "node:path";

console.log(path.sep);
```

Execute:

```bash
node app.js
```

**Using the .mjs Extension**

The `.mjs` extension explicitly identifies a file as an ECMAScript Module.

```text
project/
├── app.mjs
└── math.mjs
```

`math.mjs`:

```javascript
export function multiply(a, b) {
  return a * b;
}
```

`app.mjs`:

```javascript
import { multiply } from "./math.mjs";

console.log(multiply(5, 4));
```

Execute:

```bash
node app.mjs
```

Output:

```text
20
```

**Module Type Summary**

| Configuration | Module System |
| --- | --- |
| `.mjs` | ESM |
| `.cjs` | CommonJS |
| `.js` with `"type": "module"` | ESM |
| `.js` with `"type": "commonjs"` | CommonJS |

When the package `"type"` field is absent, Node.js applies its default module interpretation and applicable syntax-detection rules. Explicit configuration makes projects easier to understand and maintain.

# 🗁 Named Exports

Named exports allow a module to expose multiple values using their declared names.

Example:

`math.js`:

```javascript
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export const PI = 3.14159;
```

Import specific exports:

```javascript
import { add, subtract, PI } from "./math.js";

console.log(add(10, 5));
console.log(subtract(10, 5));
console.log(PI);
```

Output:

```text
15
5
3.14159
```

The imported names must match the exported names unless aliases are used.

# 🗁 Default Exports

A module can have one default export.

Default exports are useful when a module has one primary functionality.

Example:

`greet.js`:

```javascript
export default function greet(name) {
  return `Hello, ${name}!`;
}
```

Import it:

```javascript
import greet from "./greet.js";

console.log(greet("Developer"));
```

Output:

```text
Hello, Developer!
```

Unlike named imports, the importing code can choose a different local name for a default export.

```javascript
import greeting from "./greet.js";
```

Both `greet` and `greeting` refer to the same default export.

# 🗁 Named Exports vs Default Exports

| Feature | Named Export | Default Export |
| --- | --- | --- |
| Number per module | Multiple | One |
| Import syntax | Uses braces | No braces |
| Import name | Must match unless aliased | Can be chosen by importer |
| Example | `export const value = 10` | `export default value` |
| Best suited for | Multiple related utilities | Main module functionality |

A module can contain both named exports and a default export.

Example:

```javascript
export const version = "1.0.0";

export function initialize() {
  console.log("Initialized");
}

export default function start() {
  console.log("Application started");
}
```

Import them:

```javascript
import start, {
  version,
  initialize,
} from "./application.js";

console.log(version);

initialize();

start();
```

# 🗁 Import Aliases

Aliases allow developers to rename imported values locally.

Example:

```javascript
import {
  add as sum,
  subtract as difference,
} from "./math.js";

console.log(sum(10, 5));
console.log(difference(10, 5));
```

Aliases are useful when:

* Two modules export values with the same name.
* A shorter local name improves readability.
* A name needs clarification within a specific context.

Exports can also be renamed:

```javascript
function calculateTotal(a, b) {
  return a + b;
}

export { calculateTotal as total };
```

Import:

```javascript
import { total } from "./math.js";
```

# 🗁 Importing All Named Exports

The namespace import syntax allows you to import all named exports from a module under one local identifier.

Example:

`math.js`:

```javascript
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export const PI = 3.14159;
```

`app.js`:

```javascript
import * as math from "./math.js";

console.log(math.add(10, 5));
console.log(math.subtract(10, 5));
console.log(math.PI);
```

Output:

```text
15
5
3.14159
```

The imported namespace provides access to the module's named exports.

# 🗁 Re-Exporting Modules

A module can import functionality from another module and expose it again.

This is useful when building a centralized entry point for related modules.

Example structure:

```text
src/
├── math/
│   ├── add.js
│   ├── subtract.js
│   └── index.js
└── app.js
```

`add.js`:

```javascript
export function add(a, b) {
  return a + b;
}
```

`subtract.js`:

```javascript
export function subtract(a, b) {
  return a - b;
}
```

`index.js`:

```javascript
export { add } from "./add.js";

export { subtract } from "./subtract.js";
```

`app.js`:

```javascript
import {
  add,
  subtract,
} from "./math/index.js";

console.log(add(10, 5));
console.log(subtract(10, 5));
```

This pattern is commonly called a barrel file.

It provides a single entry point for importing related functionality.

# 🗁 Dynamic Imports

Static imports are declared at the top level of a module.

Dynamic imports allow modules to be loaded when needed during application execution.

Syntax:

```javascript
const module = await import("./math.js");
```

Dynamic imports return a Promise that resolves to a module namespace object.

Example:

```javascript
async function calculate() {
  const math = await import("./math.js");

  console.log(math.add(10, 20));
}

calculate();
```

Dynamic imports are useful for:

* Loading functionality conditionally.
* Reducing initial application loading.
* Implementing lazy loading.
* Loading optional dependencies.
* Working with modules from asynchronous application flows.

Dynamic imports are supported in both ESM and modern CommonJS environments.

# 🗁 Top-Level Await

Top-level `await` allows asynchronous operations to be awaited directly inside an ECMAScript Module without wrapping them in an async function.

Example:

`data.js`:

```javascript
const response = await fetch(
  "https://jsonplaceholder.typicode.com/users"
);

export const users = await response.json();
```

`app.js`:

```javascript
import { users } from "./data.js";

console.log(users);
```

Node.js supports top-level `await` in ESM.

Important characteristics:

* It is available in ESM, not ordinary CommonJS modules.
* It allows asynchronous module initialization.
* Modules importing a module with top-level `await` must wait for its evaluation to complete.
* Excessive asynchronous initialization can delay application startup.

Use top-level `await` when asynchronous initialization genuinely belongs at the module level.

# 🗁 Module Scope

ESM modules have their own scope.

Variables and functions declared inside one module are not automatically available in other modules.

Example:

`user.js`:

```javascript
const username = "developer";

export function getUsername() {
  return username;
}
```

`app.js`:

```javascript
import { getUsername } from "./user.js";

console.log(getUsername());
```

Output:

```text
developer
```

The `username` variable remains private to `user.js`.

Only explicitly exported functionality can be imported by other modules.

# 🗁 Live Bindings

ESM imports are live bindings rather than independent copies of exported variables.

This means an importing module observes updates made to an exported binding.

Example:

`counter.js`:

```javascript
export let count = 0;

export function increment() {
  count++;
}
```

`app.js`:

```javascript
import {
  count,
  increment,
} from "./counter.js";

console.log(count);

increment();

console.log(count);

increment();

console.log(count);
```

Output:

```text
0
1
2
```

The imported `count` binding reflects updates made by the exporting module.

Importers cannot directly reassign imported bindings.

# 🗁 ESM Module Resolution

Node.js must locate a module when it encounters an import statement.

For relative and absolute ESM imports, explicit file extensions are generally required.

Example:

```javascript
import { add } from "./math.js";
```

This differs from common CommonJS usage, where extensionless local imports are often supported.

Other examples:

```javascript
// Built-in module
import fs from "node:fs";

// Relative module
import { add } from "./math.js";

// Parent directory
import { connect } from "../database/connection.js";

// Third-party package
import express from "express";
```

Node.js also supports package resolution through `node_modules` and package configuration such as the `exports` field.

Avoid assuming that every CommonJS resolution behavior works identically with ESM.

# 🗁 Importing JSON Modules

Node.js supports importing JSON modules through ESM.

Example:

`config.json`:

```json
{
  "application": "Hands-on-Notes",
  "environment": "development",
  "port": 3000
}
```

`app.js`:

```javascript
import config from "./config.json" with {
  type: "json",
};

console.log(config.application);
console.log(config.port);
```

The `with { type: "json" }` import attribute identifies the imported resource as JSON.

Use a Node.js version that supports this syntax.

For ordinary application configuration, reading and parsing a JSON file through `node:fs` is also an option.

# 🗁 CommonJS vs ECMAScript Modules

Both module systems are supported by Node.js, but they have different syntax and execution models.

| Feature | CommonJS | ECMAScript Modules |
| --- | --- | --- |
| Module extension | `.cjs` | `.mjs` |
| Package configuration | `"type": "commonjs"` | `"type": "module"` |
| Import | `require()` | `import` |
| Export | `module.exports` | `export` |
| Default export | No native default-export syntax | `export default` |
| Named exports | Object properties | Named exports |
| Top-level await | Not natively supported | Supported |
| Static dependency analysis | Limited by dynamic `require()` | Supported by static imports |
| Live bindings | Not provided in the ESM sense | Supported |
| Dynamic loading | `require()` | `import()` |

**Which Should You Use?**

For new Node.js projects, ESM is generally a good default because it uses the standardized JavaScript module system.

CommonJS remains relevant when:

* Maintaining existing Node.js applications.
* Working with CommonJS-only dependencies.
* Supporting tools that require CommonJS.
* Integrating with older JavaScript ecosystems.

Choose a module system deliberately and configure the project consistently.

# 🗁 CommonJS and ESM Interoperability

Node.js provides mechanisms for using CommonJS and ESM together.

**Importing CommonJS from ESM**

An ESM module can import a CommonJS module.

`math.cjs`:

```javascript
function add(a, b) {
  return a + b;
}

module.exports = {
  add,
};
```

`app.js`:

```javascript
import math from "./math.cjs";

console.log(math.add(10, 20));
```

The CommonJS `module.exports` value is exposed as the default import in this interoperability pattern.

Node.js may also provide named exports for certain CommonJS modules through static analysis, but this is not guaranteed for every export pattern.

**Importing ESM from CommonJS**

CommonJS can use dynamic `import()` to load ESM.

`math.mjs`:

```javascript
export function add(a, b) {
  return a + b;
}
```

`app.cjs`:

```javascript
async function main() {
  const math = await import("./math.mjs");

  console.log(math.add(10, 20));
}

main();
```

Dynamic import returns a Promise, so asynchronous handling is required.

Modern Node.js versions also provide additional interoperability features. Their availability depends on the Node.js version and module configuration.

# 🗁 Common ESM Errors

**Missing File Extension**

Incorrect:

```javascript
import { add } from "./math";
```

Correct:

```javascript
import { add } from "./math.js";
```

For relative ESM imports, use the actual file extension.

**Missing Export**

Incorrect:

```javascript
import { multiply } from "./math.js";
```

If `math.js` does not export `multiply`, the import fails.

Correct:

```javascript
export function multiply(a, b) {
  return a * b;
}
```

**Using require() in ESM**

Incorrect:

```javascript
const fs = require("node:fs");
```

Correct:

```javascript
import fs from "node:fs";
```

If a CommonJS `require` function is specifically needed inside ESM, Node.js provides `createRequire()` from `node:module`.

**Using __dirname in ESM**

`__dirname` is not available as a native CommonJS-style variable in ESM.

Use `import.meta.url` and the URL and path utilities instead.

```javascript
import path from "node:path";
import { fileURLToPath } from "node:url";

const __filename = fileURLToPath(import.meta.url);

const __dirname = path.dirname(__filename);

console.log(__filename);
console.log(__dirname);
```

# 🗁 Practical ESM Project Structure

A small backend project can use ESM consistently.

```text
backend/
|
├── package.json
|
└── src/
    |
    ├── app.js
    |
    ├── config/
    |   └── database.js
    |
    ├── controllers/
    |   └── user.controller.js
    |
    ├── services/
    |   └── user.service.js
    |
    ├── routes/
    |   └── user.routes.js
    |
    └── utils/
        └── response.js
```

`package.json`:

```json
{
  "name": "backend",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node src/app.js",
    "dev": "node --watch src/app.js"
  }
}
```

`src/utils/response.js`:

```javascript
export function successResponse(data) {
  return {
    success: true,
    data,
  };
}

export function errorResponse(message) {
  return {
    success: false,
    message,
  };
}
```

`src/app.js`:

```javascript
import {
  successResponse,
  errorResponse,
} from "./utils/response.js";

console.log(successResponse({
  message: "Application started",
}));

console.log(errorResponse("Example error"));
```

This structure demonstrates how ESM helps organize application functionality into reusable modules.

# 🗁 ESM Best Practices

* Use `"type": "module"` for projects that consistently use ESM.
* Use `.mjs` when an explicit ESM extension is needed.
* Use explicit file extensions in relative imports.
* Prefer named exports for modules with multiple related functions.
* Use default exports when a module has one clear primary functionality.
* Use aliases when imported names would otherwise conflict.
* Keep modules focused on a single responsibility.
* Avoid unnecessary circular dependencies.
* Use dynamic imports for conditional or lazy loading.
* Use top-level `await` selectively.
* Use `node:` prefixes for built-in module imports.
* Avoid mixing CommonJS and ESM without understanding interoperability.
* Keep module boundaries clear and dependencies manageable.

# 🗁 Practical Exercises

Complete these exercises to understand ECMAScript Modules:

* Configure a Node.js project using `"type": "module"`.
* Create a module that exports a greeting function.
* Export multiple named functions from one module.
* Create a module with a default export.
* Combine named and default exports.
* Rename imported functions using aliases.
* Import all named exports using namespace imports.
* Create a barrel file that re-exports multiple modules.
* Load a module dynamically using `import()`.
* Use top-level `await` in an ESM file.
* Create a JSON module and import it using import attributes.
* Recreate `__filename` and `__dirname` using `import.meta.url`.
* Import a CommonJS module into an ESM application.
* Import an ESM module from CommonJS using dynamic `import()`.

# 🗁 Key Takeaways

* ECMAScript Modules are the standardized JavaScript module system.
* ESM uses `import` and `export`.
* Node.js supports ESM through `.mjs` files or package configuration.
* Named exports allow a module to expose multiple values.
* Default exports provide one primary exported value.
* Import aliases allow local names to differ from exported names.
* Dynamic imports load modules asynchronously.
* Top-level `await` is supported in ESM.
* ESM imports use live bindings.
* Relative ESM imports generally require explicit file extensions.
* `import.meta.url` provides the current module's URL.
* Node.js supports interoperability between CommonJS and ESM.
* ESM is a strong default for modern JavaScript projects.
