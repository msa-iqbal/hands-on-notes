# TypeScript Module Configuration

TypeScript module configuration determines how the compiler interprets modules, resolves imports, and generates JavaScript modules.

The `module` and `moduleResolution` options are closely related. They must be configured according to the JavaScript runtime or build tool that will execute the generated code.

For browser applications, the configuration should produce JavaScript that works with browser-native ES modules or the application's bundler.

# 🗁 The `module` Option

The `module` option controls the module system used in emitted JavaScript.

Common values include:

* `ESNext` — Preserves modern ECMAScript module syntax.
* `ES2022` — Uses ECMAScript 2022 module output.
* `CommonJS` — Generates CommonJS module syntax, primarily used in Node.js environments.
* `AMD` — Generates Asynchronous Module Definition modules.
* `System` — Generates SystemJS modules.
* `NodeNext` — Applies Node.js native module semantics.

For modern browser applications, `ESNext` is commonly used because browsers support native ES modules.

Example:

```json
{
  "compilerOptions": {
    "module": "ESNext"
  }
}
```

# 🗁 The `moduleResolution` Option

The `moduleResolution` option controls how TypeScript locates modules referenced by `import` statements.

Common strategies include:

* `Bundler` — Designed for applications using bundlers such as Vite, webpack, and Rollup.
* `NodeNext` — Follows modern Node.js module resolution rules.
* `Node16` — Follows Node.js package resolution rules associated with Node.js 16.
* `Classic` — Legacy TypeScript resolution strategy.

For browser applications using modern build tools, `Bundler` is generally a suitable choice.

Example:

```json
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "Bundler"
  }
}
```

The selected resolution strategy should match the environment that processes and resolves the modules.

# 🗁 Module Configuration for Browser Projects

A typical configuration for a browser-oriented TypeScript project using a bundler looks like this:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "lib": [
      "ES2022",
      "DOM",
      "DOM.Iterable"
    ],
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true
  },
  "include": [
    "src"
  ]
}
```

Explanation:

* `target` controls the JavaScript language version TypeScript emits when it generates JavaScript.
* `module` preserves modern ES module syntax.
* `moduleResolution` supports bundler-oriented import resolution.
* `lib` provides TypeScript declarations for ECMAScript and browser APIs.
* `strict` enables stricter type checking.
* `noEmit` prevents TypeScript from generating JavaScript files.
* `skipLibCheck` skips type checking of declaration files from dependencies.
* `include` specifies which source files belong to the project.

In this configuration, a tool such as Vite handles JavaScript transformation and bundling, while TypeScript can be used separately for type checking.

Run the TypeScript compiler:

```bash
npx tsc --noEmit
```

# 🗁 Import Specifier Resolution

TypeScript must determine which file an import statement refers to.

Consider this project structure:

```text
src/
├── main.ts
├── app.ts
└── utils/
    └── format.ts
```

An import can reference another module using a relative path:

```typescript
import { formatDate } from "./utils/format";
```

With bundler-oriented resolution, the build tool can resolve the extensionless import to the appropriate source file.

For browser-native JavaScript modules, the emitted JavaScript must contain import paths that the browser can resolve.

For example:

```typescript
import { formatDate } from "./utils/format.js";
```

When using TypeScript with suitable module-resolution settings, TypeScript can resolve the `.js` specifier to the corresponding `.ts` source file while preserving the `.js` path in emitted JavaScript.

This is useful when compiling TypeScript into JavaScript that will run directly in browsers.

# 🗁 `paths` and Module Aliases

The `paths` option defines aliases for module resolution during TypeScript compilation.

It can make imports shorter and easier to maintain.

Example:

```text
src/
├── components/
│   └── Header.ts
├── utils/
│   └── format.ts
└── main.ts
```

Configuration:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": [
        "src/*"
      ],
      "@components/*": [
        "src/components/*"
      ],
      "@utils/*": [
        "src/utils/*"
      ]
    }
  }
}
```

Usage:

```typescript
import { Header } from "@components/Header";
import { formatDate } from "@utils/format";
```

Important considerations:

* TypeScript uses these mappings for module resolution and type checking.
* The `paths` option does not rewrite import paths in emitted JavaScript.
* The runtime or bundler must also understand the aliases.
* Configure matching aliases in tools such as Vite, webpack, or other build systems.

For example, Vite can define aliases through its configuration:

```typescript
import { fileURLToPath, URL } from "node:url";
import { defineConfig } from "vite";

export default defineConfig({
  resolve: {
    alias: {
      "@": fileURLToPath(new URL("./src", import.meta.url))
    }
  }
});
```

# 🗁 Import Maps and Browser Modules

Browsers support import maps for resolving bare module specifiers without requiring a bundler.

Example HTML:

```html
<script type="importmap">
{
  "imports": {
    "utils": "./js/utils.js",
    "components/": "./js/components/"
  }
}
</script>

<script type="module" src="./js/main.js"></script>
```

JavaScript:

```javascript
import { formatDate } from "utils";
import { Header } from "components/header.js";
```

Import maps are a browser runtime feature. TypeScript's compiler configuration and type declarations must still be arranged so that TypeScript can understand the corresponding imports.

# 🗁 Common Configuration Mistakes

* **Using incompatible options:** `module` and `moduleResolution` must work together.
* **Assuming paths rewrite imports:** TypeScript aliases do not automatically configure the bundler or browser.
* **Using Node.js settings for every project:** `NodeNext` is intended for Node.js module semantics, not as a universal browser configuration.
* **Ignoring file extensions:** Native browser module imports must resolve to actual JavaScript resources.
* **Expecting module configuration to polyfill APIs:** Module output settings do not automatically provide missing browser APIs.
* **Mixing bundler and native-browser assumptions:** A configuration designed for a bundler may not produce directly executable browser imports without additional build processing.

# 🗁 Best Practices

* Use `ESNext` for modern browser applications when working with a compatible bundler.
* Use `Bundler` for module resolution in bundler-based projects.
* Use `NodeNext` or `Node16` when the project targets the corresponding Node.js module system.
* Configure TypeScript aliases and build-tool aliases consistently.
* Use valid JavaScript import paths when generating modules for direct browser execution.
* Keep module configuration aligned with the actual runtime environment.
* Use `noEmit` when a separate build tool handles TypeScript transformation.

# 🗁 Key Takeaways

* `module` controls the module format used in generated JavaScript.
* `moduleResolution` controls how TypeScript locates imported modules.
* `ESNext` and `Bundler` are common choices for modern browser applications using bundlers.
* TypeScript path aliases require corresponding runtime or bundler configuration.
* Browser-native ES modules must use import paths that resolve to valid JavaScript modules.
* Module configuration should reflect the application's actual execution environment.
