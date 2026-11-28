# CommonJS Modules

CommonJS (CJS) is the traditional module system used by Node.js. It provides a mechanism for organizing JavaScript code into separate files and sharing functionality between them.

CommonJS uses `require()` to import modules and `module.exports` or `exports` to expose functionality.

Although ECMAScript Modules (ESM) are now the standardized JavaScript module system, CommonJS remains widely used across existing Node.js applications, libraries, and development tools.

Understanding CommonJS is important for maintaining legacy applications and working with packages that use different module systems.

# 🗁 What Is CommonJS?

CommonJS is a module specification originally designed to bring modular programming to JavaScript environments outside browsers.

Node.js adopted CommonJS as its traditional module system.

It allows developers to:

* Split applications into multiple files.
* Export functions, objects, and classes.
* Import functionality from other modules.
* Encapsulate implementation details.
* Reuse code across an application.
* Manage module dependencies.

Every CommonJS file is treated as a separate module with its own module scope.

# 🗁 How CommonJS Works

CommonJS uses two primary mechanisms:

* `require()` loads another module.
* `module.exports` defines the value exposed by a module.

Consider this project structure:

```text
project/
├── app.js
└── math.js
```

`math.js`:

```javascript
function add(a, b) {
  return a + b;
}

module.exports = add;
```

`app.js`:

```javascript
const add = require("./math");

console.log(add(10, 20));
```

Output:

```text
30
```

Explanation:

* `math.js` defines an `add()` function.
* `module.exports` exposes the function.
* `app.js` loads the module using `require()`.
* The imported function is assigned to the `add` variable.
* The application calls the function.

# 🗁 module.exports

`module.exports` determines what a CommonJS module exposes to other modules.

It can export:

* Functions.
* Objects.
* Classes.
* Arrays.
* Strings.
* Numbers.
* Other JavaScript values.

**Exporting a Function**

```javascript
function greet(name) {
  return `Hello, ${name}!`;
}

module.exports = greet;
```

Import it:

```javascript
const greet = require("./greet");

console.log(greet("Developer"));
```

**Exporting an Object**

```javascript
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

module.exports = {
  add,
  subtract,
};
```

Import it:

```javascript
const math = require("./math");

console.log(math.add(10, 5));
console.log(math.subtract(10, 5));
```

Output:

```text
15
5
```

**Exporting a Class**

```javascript
class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  getProfile() {
    return {
      name: this.name,
      email: this.email,
    };
  }
}

module.exports = User;
```

Import it:

```javascript
const User = require("./User");

const user = new User(
  "Alex",
  "alex@example.com"
);

console.log(user.getProfile());
```

# 🗁 exports

Node.js provides an `exports` variable as a convenient reference to `module.exports`.

It can be used to expose multiple properties.

Example:

```javascript
exports.add = (a, b) => a + b;

exports.subtract = (a, b) => a - b;

exports.multiply = (a, b) => a * b;
```

Import the functions:

```javascript
const math = require("./math");

console.log(math.add(5, 3));
console.log(math.subtract(5, 3));
console.log(math.multiply(5, 3));
```

Output:

```text
8
2
15
```

**Important distinction**

Initially, `exports` references the same object as `module.exports`.

Therefore:

```javascript
exports.add = (a, b) => a + b;
```

works because it adds a property to the shared export object.

However:

```javascript
exports = (a, b) => a + b;
```

does not replace the value exported by the module.

It only reassigns the local `exports` variable.

To replace the entire exported value, use:

```javascript
module.exports = (a, b) => a + b;
```

Remember:

* Use `exports.property` to add properties.
* Use `module.exports` to define or replace the complete exported value.

# 🗁 require()

The `require()` function loads a CommonJS module and returns its exported value.

Syntax:

```javascript
const moduleName = require("module-name");
```

Examples:

**Import a Built-in Module**

```javascript
const fs = require("node:fs");

console.log(typeof fs.readFile);
```

**Import a Local Module**

```javascript
const math = require("./math");
```

**Import a Parent Directory Module**

```javascript
const database = require("../database/connection");
```

**Import a Third-Party Package**

```javascript
const express = require("express");
```

For local CommonJS modules, Node.js supports several resolution rules, including directory and package resolution. Explicit file extensions are often preferable for clarity.

# 🗁 CommonJS Module Wrapper

Node.js internally wraps CommonJS module code in a function.

Conceptually, a CommonJS file is executed inside a wrapper similar to:

```javascript
(function (
  exports,
  require,
  module,
  __filename,
  __dirname
) {
  // Module code
});
```

This wrapper provides each CommonJS module with its own scope and access to useful module-related variables.

The actual Node.js implementation includes additional internal machinery.

**exports**

References the module's initial export object.

**require**

Loads other CommonJS modules.

**module**

Represents the current module.

**__filename**

Contains the absolute path of the current CommonJS file.

**__dirname**

Contains the absolute path of the directory containing the current CommonJS file.

Example:

```javascript
console.log(__filename);
console.log(__dirname);
```

These variables are available in CommonJS modules, but not as native global variables in ECMAScript Modules.

# 🗁 Module Scope

CommonJS modules have their own scope.

Variables declared inside one module are not automatically available in another module.

`user.js`:

```javascript
const username = "developer";

function getUsername() {
  return username;
}

module.exports = {
  getUsername,
};
```

`app.js`:

```javascript
const user = require("./user");

console.log(user.getUsername());
```

Output:

```text
developer
```

The `username` variable remains private to `user.js`.

Only the functionality explicitly exported by the module is available to importing modules.

# 🗁 Module Caching

Node.js caches successfully loaded CommonJS modules.

When a module is loaded for the first time, Node.js evaluates it and stores its module instance in the cache.

When the same resolved module is required again, Node.js generally returns the cached exports instead of executing the module again.

Example:

`counter.js`:

```javascript
console.log("Counter module executed");

let count = 0;

count++;

module.exports = count;
```

`app.js`:

```javascript
const first = require("./counter");
const second = require("./counter");

console.log("First:", first);
console.log("Second:", second);
```

Output:

```text
Counter module executed
First: 1
Second: 1
```

The module executes once because the second `require()` uses the cached module.

**Inspecting the Module Cache**

Node.js exposes the CommonJS module cache through `require.cache`.

```javascript
require("./counter");

console.log(require.cache);
```

You can also inspect a specific module:

```javascript
const resolvedPath = require.resolve("./counter");

console.log(require.cache[resolvedPath]);
```

**Deleting a Cached Module**

```javascript
const resolvedPath = require.resolve("./counter");

delete require.cache[resolvedPath];

const counter = require("./counter");
```

Deleting a cache entry allows the module to be evaluated again when it is next required.

This is mainly useful for testing and specialized development scenarios.

# 🗁 require.resolve()

`require.resolve()` determines the absolute path Node.js would use to resolve a module without loading the module itself.

Example:

```javascript
const resolvedPath = require.resolve("./math");

console.log(resolvedPath);
```

It is useful for:

* Inspecting module resolution.
* Debugging dependency paths.
* Working with module caching.
* Understanding where a package is located.

# 🗁 require.main

`require.main` refers to the main CommonJS module when the application is started directly through Node.js.

It can help determine whether a file is being executed directly or imported by another module.

Example:

`app.js`:

```javascript
function startApplication() {
  console.log("Application started");
}

if (require.main === module) {
  startApplication();
}

module.exports = {
  startApplication,
};
```

When executed directly:

```bash
node app.js
```

Output:

```text
Application started
```

When imported by another CommonJS module, the condition is false.

This pattern is useful when a module should work both as an executable script and as a reusable module.

# 🗁 Circular Dependencies in CommonJS

A circular dependency occurs when modules depend on each other.

Example:

```text
module-a.js
    |
    v
module-b.js
    |
    v
module-a.js
```

CommonJS can handle circular dependencies by returning partially initialized exports during module loading.

Consider:

`a.js`:

```javascript
console.log("Loading A");

exports.name = "Module A";

const b = require("./b");

console.log("A received:", b.name);
```

`b.js`:

```javascript
console.log("Loading B");

exports.name = "Module B";

const a = require("./a");

console.log("B received:", a.name);
```

`app.js`:

```javascript
require("./a");
```

Possible output:

```text
Loading A
Loading B
B received: Module A
A received: Module B
```

When `b.js` requires `a.js`, Node.js finds that `a.js` is already being evaluated and returns its current exports.

This behavior can produce unexpected results if modules access properties before they have been initialized.

Avoid circular dependencies when possible by extracting shared functionality into separate modules.

# 🗁 CommonJS Module Resolution

When `require()` receives a module identifier, Node.js follows module resolution rules to locate the requested module.

Common module identifiers include:

**Core Module**

```javascript
const path = require("node:path");
```

Node.js loads the built-in module.

**Relative Path**

```javascript
const user = require("./user");
```

Node.js resolves the path relative to the current module.

**Parent Directory**

```javascript
const database = require("../database");
```

Node.js resolves the path from the parent directory.

**Package Name**

```javascript
const express = require("express");
```

Node.js searches for the package through the applicable `node_modules` directories and package resolution rules.

**Package Subpath**

```javascript
const helper = require("some-package/helpers");
```

Package exports configuration can control which subpaths are available.

# 🗁 CommonJS and package.json

The `package.json` file controls important aspects of Node.js package behavior.

For example:

```json
{
  "name": "node-learning",
  "version": "1.0.0",
  "main": "app.js",
  "type": "commonjs",
  "scripts": {
    "start": "node app.js"
  }
}
```

The `"type": "commonjs"` field explicitly identifies `.js` files in that package scope as CommonJS.

The `.cjs` extension also explicitly identifies a CommonJS file regardless of the package's `"type"` setting.

If `"type"` is omitted, Node.js uses its applicable default module interpretation and module detection rules. For predictable behavior, explicitly configuring the module type is recommended.

The `"main"` field identifies the package entry point used by relevant package resolution mechanisms.

# 🗁 Mixing CommonJS and ECMAScript Modules

Node.js supports interoperability between CommonJS and ECMAScript Modules, but they do not use identical loading mechanisms.

CommonJS can load certain ESM modules through dynamic `import()`.

Example:

```javascript
async function loadModule() {
  const math = await import("./math.mjs");

  console.log(math.add(10, 20));
}

loadModule();
```

Dynamic `import()` returns a Promise.

Modern Node.js also supports additional interoperability capabilities, but their availability and behavior depend on the Node.js version and module configuration.

When designing an application, prefer a consistent module system unless interoperability is specifically required.

# 🗁 CommonJS Best Practices

* Use `module.exports` when replacing the complete exported value.
* Use `exports.property` when adding named properties.
* Avoid assigning a new value directly to `exports`.
* Keep modules focused on specific responsibilities.
* Prefer explicit relative paths.
* Avoid unnecessary circular dependencies.
* Use module caching carefully when writing tests or development tools.
* Avoid mixing CommonJS and ESM without understanding their interoperability.
* Configure package module behavior explicitly.
* Use `node:` prefixes when importing built-in modules.
* Keep internal implementation details private.

# 🗁 Practical Exercises

Complete these exercises to understand CommonJS:

* Create a module that exports a greeting function.
* Export multiple mathematical functions using `module.exports`.
* Export an object containing application configuration.
* Export a class and import it into another file.
* Use `exports.property` to expose multiple functions.
* Experiment with reassigning `exports` and `module.exports`.
* Import built-in modules using `require()`.
* Install and import a third-party package.
* Inspect `__filename` and `__dirname`.
* Use `require.resolve()` to inspect module paths.
* Observe CommonJS module caching.
* Experiment with `require.cache`.
* Create a circular dependency and inspect its behavior.
* Use `require.main === module` to detect direct execution.

# 🗁 Key Takeaways

* CommonJS is the traditional Node.js module system.
* `require()` loads CommonJS modules.
* `module.exports` defines the value exposed by a module.
* `exports` is initially a reference to `module.exports`.
* Reassigning `exports` does not replace `module.exports`.
* CommonJS modules have their own scope.
* Node.js caches successfully loaded CommonJS modules.
* `require.resolve()` helps inspect module resolution.
* `__filename` and `__dirname` provide file and directory information.
* Circular dependencies can expose partially initialized exports.
* `.cjs` explicitly identifies a CommonJS file.
* The `"type": "commonjs"` package configuration identifies `.js` files as CommonJS.
* Understanding CommonJS is important when maintaining existing Node.js applications and working with dependencies.
