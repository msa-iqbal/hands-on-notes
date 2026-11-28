# Node.js Modules

Modules are one of the fundamental building blocks of Node.js applications. They allow developers to organize code into separate, reusable, and maintainable files.

Instead of writing an entire application in one large file, developers can divide functionality into smaller modules and share functionality between them.

Node.js supports two primary module systems:

* **CommonJS (CJS):** The traditional Node.js module system.
* **ECMAScript Modules (ESM):** The standardized JavaScript module system.

Understanding modules is essential for building scalable backend applications and managing dependencies.

# 🗁 What Is a Module?

A module is an independent unit of code that encapsulates specific functionality and can expose selected functionality to other parts of an application.

For example, an application might contain:

```text
src/
├── app.js
├── controllers/
│   └── user.controller.js
├── services/
│   └── user.service.js
├── repositories/
│   └── user.repository.js
└── utils/
    └── response.js
```

Each file can contain a separate module responsible for a particular task.

This organization provides several benefits:

* Code reusability.
* Separation of concerns.
* Easier maintenance.
* Better testability.
* Improved collaboration.
* Reduced code duplication.
* Clearer application architecture.

# 🗁 Why Do We Need Modules?

Consider an application where all functionality is written inside a single file.

```javascript
function createUser(name, email) {
  // Create user
}

function findUser(id) {
  // Find user
}

function updateUser(id, data) {
  // Update user
}

function deleteUser(id) {
  // Delete user
}

function sendEmail(email, message) {
  // Send email
}

function generateToken(user) {
  // Generate token
}
```

As the application grows, maintaining this file becomes increasingly difficult.

A modular structure separates responsibilities:

```text
src/
├── users/
│   ├── user.controller.js
│   ├── user.service.js
│   └── user.repository.js
├── email/
│   └── email.service.js
├── auth/
│   └── token.service.js
└── app.js
```

Each module focuses on a specific responsibility.

The application can then import and reuse functionality wherever required.

# 🗁 Types of Node.js Modules

Node.js applications commonly work with three categories of modules.

**Built-in Modules**

Built-in modules are provided by Node.js itself.

They do not need to be installed separately.

Examples:

* `node:fs`
* `node:path`
* `node:http`
* `node:crypto`
* `node:events`
* `node:stream`
* `node:os`
* `node:util`

Example:

```javascript
import path from "node:path";

const filePath = path.join("users", "profile.json");

console.log(filePath);
```

**Local Modules**

Local modules are created inside your application.

They allow you to organize application-specific functionality into reusable files.

Example:

```text
src/
├── app.js
└── utils/
    └── greeting.js
```

`utils/greeting.js`:

```javascript
export function greet(name) {
  return `Hello, ${name}!`;
}
```

`app.js`:

```javascript
import { greet } from "./utils/greeting.js";

console.log(greet("Developer"));
```

**Third-Party Modules**

Third-party modules are packages created and maintained by external developers or organizations.

They are commonly installed through npm.

Examples:

* Express.
* Zod.
* Axios.
* Mongoose.
* Prisma.
* Jest.

Install a package:

```bash
npm install express
```

Import it into your application:

```javascript
import express from "express";

const app = express();

app.get("/", (request, response) => {
  response.send("Hello from Express!");
});

app.listen(3000);
```

# 🗁 Module Encapsulation

Modules provide a way to encapsulate implementation details.

Encapsulation means keeping internal functionality private while exposing only the functionality that other modules need.

Example:

`math.js`:

```javascript
function validateNumber(value) {
  return typeof value === "number" && Number.isFinite(value);
}

export function add(a, b) {
  if (!validateNumber(a) || !validateNumber(b)) {
    throw new TypeError("Both arguments must be finite numbers");
  }

  return a + b;
}
```

`app.js`:

```javascript
import { add } from "./math.js";

console.log(add(10, 20));
```

The `add()` function is exported and available to other modules.

The `validateNumber()` function is not exported, so other modules cannot import it directly through the module's public interface.

This keeps implementation details separate from the public API.

# 🗁 Exporting and Importing Modules

Modules need a mechanism to share functionality.

The two major Node.js module systems use different syntax.

| Module System | Export Syntax | Import Syntax |
| --- | --- | --- |
| CommonJS | `module.exports`, `exports` | `require()` |
| ECMAScript Modules | `export`, `export default` | `import` |

CommonJS example:

```javascript
// math.js

function add(a, b) {
  return a + b;
}

module.exports = { add };
```

```javascript
// app.js

const { add } = require("./math");

console.log(add(10, 20));
```

ECMAScript Modules example:

```javascript
// math.js

export function add(a, b) {
  return a + b;
}
```

```javascript
// app.js

import { add } from "./math.js";

console.log(add(10, 20));
```

The syntax and execution behavior of these systems differ. They are explained separately in the upcoming CommonJS and ECMAScript Modules documents.

# 🗁 Module Scope

Each module has its own scope.

Variables and functions declared inside a module are not automatically available in other modules.

Example:

`user.js`:

```javascript
const username = "developer";

function getUsername() {
  return username;
}

export { getUsername };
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

The `username` variable is not directly accessible from `app.js`.

It is accessible through the exported `getUsername()` function.

This helps prevent accidental variable conflicts and keeps application code organized.

# 🗁 Module Loading and Resolution

When a module imports another module, Node.js must locate and load the requested dependency.

The process is known as module resolution.

For example:

```javascript
import { add } from "./utils/math.js";
```

Node.js needs to resolve the relative path to the actual module.

Common module sources include:

* Built-in Node.js modules.
* Relative file paths.
* Absolute file paths.
* Package dependencies.
* Packages available through the `node_modules` directory.

Examples:

```javascript
// Built-in module
import fs from "node:fs";

// Relative module
import { add } from "./utils/math.js";

// Parent directory module
import { connectDatabase } from "../database/connection.js";

// Third-party package
import express from "express";
```

Module resolution rules depend on whether the application uses CommonJS or ECMAScript Modules.

For example, ECMAScript Modules generally require explicit file extensions for relative imports.

# 🗁 Module Caching

Node.js caches successfully loaded CommonJS modules.

When a CommonJS module is loaded for the first time, Node.js evaluates it and stores its exported value in the module cache.

Subsequent requests for the same resolved module generally reuse the cached module rather than executing it again.

Example:

`counter.js`:

```javascript
let count = 0;

count++;

console.log("Counter module executed");

module.exports = count;
```

`app.js`:

```javascript
const first = require("./counter");
const second = require("./counter");

console.log(first);
console.log(second);
```

Output:

```text
Counter module executed
1
1
```

The module is evaluated once and its cached export is reused.

CommonJS caching is based on resolved module identity. Different resolved paths can result in separate module instances.

ECMAScript Modules also have module caching and a module map, although their loading and linking mechanisms differ from CommonJS.

# 🗁 Module Dependencies

A dependency is another module or package that an application needs to use.

For example:

```javascript
import express from "express";
import { connectDatabase } from "./database.js";
import { createUser } from "./users.js";
```

This module depends on:

* Express, a third-party package.
* `database.js`, a local module.
* `users.js`, another local module.

Dependencies form a relationship between different parts of an application.

A simple dependency structure:

```text
app.js
  |
  +----> express
  |
  +----> database.js
  |
  +----> users.js
            |
            +----> validation.js
```

Understanding dependency relationships helps developers manage application complexity and avoid unnecessary coupling.

# 🗁 Circular Dependencies

A circular dependency occurs when two or more modules depend on each other.

For example:

```text
module-a.js
     |
     v
module-b.js
     |
     v
module-a.js
```

Example:

`module-a.js`:

```javascript
import { functionB } from "./module-b.js";

export function functionA() {
  console.log("Function A");

  functionB();
}
```

`module-b.js`:

```javascript
import { functionA } from "./module-a.js";

export function functionB() {
  console.log("Function B");
}
```

Circular dependencies can create confusing initialization behavior and make applications difficult to maintain.

The exact behavior depends on the module system.

* CommonJS can expose partially initialized exports during circular loading.
* ECMAScript Modules use live bindings and can produce errors when a binding is accessed before initialization.

To avoid unnecessary circular dependencies:

* Separate shared functionality into another module.
* Reduce unnecessary dependencies between layers.
* Keep module responsibilities focused.
* Prefer dependency direction that follows application architecture.

# 🗁 CommonJS vs ECMAScript Modules

Node.js supports both CommonJS and ECMAScript Modules.

| Feature | CommonJS | ECMAScript Modules |
| --- | --- | --- |
| Abbreviation | CJS | ESM |
| Export | `module.exports` | `export` |
| Import | `require()` | `import` |
| Standard | Traditional Node.js system | JavaScript language standard |
| Loading model | Primarily synchronous loading | Static linking with asynchronous-capable loading |
| Top-level await | Not supported as a native module feature | Supported |
| Module scope | Private module scope | Private module scope |
| Typical file extension | `.cjs` | `.mjs` |
| Package configuration | `"type": "commonjs"` or default behavior for `.js` | `"type": "module"` |

Node.js determines how `.js` files are interpreted using package configuration and applicable module detection rules.

Explicit extensions:

* `.cjs` identifies a CommonJS file.
* `.mjs` identifies an ECMAScript Module file.

The following topics explain both systems in detail:

* `04-commonjs.md`
* `05-es-modules.md`

# 🗁 Organizing a Node.js Application with Modules

A practical backend project can separate functionality into modules according to responsibility.

Example:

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
    ├── repositories/
    |   └── user.repository.js
    |
    ├── routes/
    |   └── user.routes.js
    |
    └── utils/
        └── response.js
```

Each directory contains modules with related responsibilities.

For example:

* `controllers/` handles incoming requests and outgoing responses.
* `services/` contains application or business logic.
* `repositories/` handles data access.
* `routes/` defines application endpoints.
* `config/` contains application configuration.
* `utils/` contains reusable utility functions.

This is one possible organization, not a mandatory Node.js project structure.

# 🗁 Best Practices for Node.js Modules

* Keep each module focused on a clear responsibility.
* Export only functionality that other modules need.
* Avoid unnecessarily large modules.
* Prefer clear and meaningful module names.
* Avoid circular dependencies.
* Separate business logic from HTTP request handling.
* Keep configuration separate from application logic.
* Avoid importing internal implementation details unnecessarily.
* Use explicit module extensions where required by ESM.
* Understand the module system used by your project.
* Avoid mixing CommonJS and ESM without understanding interoperability.
* Keep third-party dependencies under control.

# 🗁 Practical Exercises

Complete these exercises to understand Node.js modules:

* Create a module that exports a greeting function.
* Import the greeting function into another file.
* Create a calculator module with multiple exported functions.
* Create a module containing private helper functions.
* Build an application using built-in Node.js modules.
* Install a third-party package and import it.
* Organize a small application into controllers, services, and utilities.
* Observe how CommonJS module caching works.
* Create two modules with a circular dependency and inspect their behavior.
* Compare CommonJS and ECMAScript Module syntax.

# 🗁 Key Takeaways

* Modules divide an application into independent and reusable units.
* Node.js supports CommonJS and ECMAScript Modules.
* Built-in modules are provided by Node.js.
* Local modules are created within an application.
* Third-party modules are installed through package managers such as npm.
* Exports expose selected functionality to other modules.
* Imports allow modules to reuse external functionality.
* Each module has its own scope.
* Node.js resolves dependencies according to module resolution rules.
* Modules are cached after loading, with behavior depending on the module system.
* Circular dependencies can introduce initialization and maintenance problems.
* Good module organization improves maintainability, testability, and application architecture.
