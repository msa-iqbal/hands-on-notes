# TypeScript Source Maps

Source maps are files that connect generated JavaScript code to its original source code.

When TypeScript is compiled into JavaScript, the generated output may differ significantly from the original source. Variable names, line numbers, file structures, and code organization can change during compilation and bundling.

Source maps help developers debug the original TypeScript source instead of working directly with generated JavaScript.

They are particularly useful when:

* Debugging compiled TypeScript.
* Investigating production errors.
* Debugging minified JavaScript.
* Working with bundled applications.
* Inspecting code in browser developer tools.

# 🗁 Why Source Maps Are Needed

Consider a TypeScript file:

```typescript
function calculateTotal(price: number, quantity: number): number {
  const total = price * quantity;

  return total;
}

console.log(calculateTotal(100, 5));
```

After compilation, TypeScript generates JavaScript:

```javascript
function calculateTotal(price, quantity) {
    const total = price * quantity;
    return total;
}
console.log(calculateTotal(100, 5));
```

The generated JavaScript no longer contains TypeScript type annotations.

For larger applications, the generated output may also contain transformed, bundled, or minified code.

Without source maps, debugging tools primarily display the generated JavaScript.

With source maps, browser developer tools can map generated code locations back to the original TypeScript files.

# 🗁 How Source Maps Work

A source map describes relationships between positions in generated code and positions in original source files.

A typical source map contains:

* Original source file paths.
* Generated code mappings.
* Original line and column positions.
* Optional original source content.
* Optional symbol names.

The mapping information allows debugging tools to translate generated-code locations into original-source locations.

Example workflow:

```text
TypeScript Source
       |
       v
TypeScript Compiler
       |
       v
Generated JavaScript
       |
       +------> JavaScript Source Map
       |
       v
Browser Execution
       |
       v
Browser Developer Tools
       |
       v
Original TypeScript Debugging
```

The browser does not execute source maps. Developer tools consume them to provide a better debugging experience.

# 🗁 Enabling Source Maps in TypeScript

The TypeScript compiler provides the `sourceMap` option.

Enable it in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "sourceMap": true,
    "rootDir": "./src",
    "outDir": "./dist"
  },
  "include": [
    "src"
  ]
}
```

Compile the project:

```bash
npx tsc
```

Example source structure:

```text
project/
├── src/
│   └── main.ts
├── dist/
│   ├── main.js
│   └── main.js.map
└── tsconfig.json
```

The compiler generates two files:

* `main.js` — Generated JavaScript.
* `main.js.map` — Mapping information connecting generated JavaScript to the original TypeScript.

# 🗁 Source Map Reference

When TypeScript generates a JavaScript file with source maps, it typically adds a reference comment at the end.

Example:

```javascript
function greet(name) {
    console.log(`Hello, ${name}`);
}

//# sourceMappingURL=main.js.map
```

The reference tells compatible developer tools where to locate the corresponding source map.

The source map file can then be loaded by browser developer tools.

# 🗁 Inline Source Maps

TypeScript also supports inline source maps through the `inlineSourceMap` option.

Instead of generating a separate `.map` file, the mapping information is embedded directly into the generated JavaScript as a data URL.

Configuration:

```json
{
  "compilerOptions": {
    "sourceMap": false,
    "inlineSourceMap": true
  }
}
```

Characteristics:

* No separate `.map` file is generated.
* Mapping information is embedded in the JavaScript output.
* JavaScript files become larger.
* Useful in environments where separate source map files are inconvenient.

Do not enable `sourceMap` and `inlineSourceMap` together. They represent alternative output strategies.

# 🗁 Inline Sources

The `inlineSources` option controls whether original source content is embedded in the source map.

Example:

```json
{
  "compilerOptions": {
    "sourceMap": true,
    "inlineSources": true
  }
}
```

When enabled, the source map can contain the original TypeScript source through its `sourcesContent` property.

Benefits:

* Developer tools can display original source files without retrieving them separately.
* Debugging can work even when original source files are not deployed alongside the generated JavaScript.

Considerations:

* Source map files become larger.
* Original source code may be exposed through the generated source maps.
* Avoid embedding sensitive information in source files.

# 🗁 Debugging with Browser Developer Tools

Modern browsers support source maps through their developer tools.

A typical debugging workflow:

* Open the application in a browser.
* Open Developer Tools.
* Navigate to the Sources panel.
* Locate the original TypeScript source.
* Set breakpoints.
* Execute the application.
* Inspect variables and execution flow.

When source maps are available and correctly configured, developer tools can display the original TypeScript source and map breakpoints to generated JavaScript.

<text>Source maps are also useful when debugging exceptions because stack traces can be mapped back to original source locations.</text>

# 🗁 Source Maps with Vite

Vite supports source maps during development and production builds.

For production builds, enable source maps in `vite.config.ts`:

```typescript
import { defineConfig } from "vite";

export default defineConfig({
  build: {
    sourcemap: true
  }
});
```

Generate the production build:

```bash
npm run build
```

Depending on the build configuration, the output may include JavaScript source map files.

Vite supports different source map modes:

| Value | Description |
| --- | --- |
| `false` | Does not generate production source maps |
| `true` | Generates separate source map files |
| `"inline"` | Embeds source maps in generated JavaScript as data URLs |
| `"hidden"` | Generates source map files without adding source map reference comments to generated bundles |

The `hidden` option does not make source maps private. If the files are publicly accessible, users can still retrieve them.

# 🗁 Source Maps and Production Security

Production source maps can reveal information about an application's original source code.

Potentially exposed information includes:

* Original file names and directory structures.
* Function and variable names.
* Application implementation details.
* Embedded source content when `sourcesContent` is included.

For public applications, consider whether production source maps should be publicly accessible.

A common strategy is to generate hidden source maps and upload them to an error-monitoring platform without deploying them to public static hosting.

This allows production error analysis while reducing direct public exposure of the source maps.

Source maps should never contain credentials, passwords, private keys, or other secrets.

# 🗁 Common Source Map Problems

* **Source files are not displayed:** The source map reference may be missing or the map file may be inaccessible.
* **Incorrect file paths:** The `sourceRoot` or source paths may not match the deployed environment.
* **Breakpoints do not work correctly:** Generated code and source map mappings may not correspond.
* **Production debugging fails:** Source maps may not have been generated or uploaded.
* **Source maps are too large:** Embedded source content can significantly increase file size.
* **Maps expose source code:** Publicly deployed source maps may reveal original implementation details.
* **Bundler mappings are incorrect:** Multiple transformation stages may produce incomplete or inaccurate mappings.

# 🗁 Best Practices

* Enable source maps during development.
* Use separate source map files when appropriate.
* Use `inlineSources` only when embedding original source content is necessary.
* Evaluate the security implications before publishing production source maps.
* Consider hidden source maps for private error-monitoring workflows.
* Upload production source maps to error-monitoring platforms when required.
* Verify source map paths after deployment.
* Never include secrets in source files or source maps.

# 🗁 Key Takeaways

* Source maps connect generated JavaScript to original TypeScript source code.
* They make debugging compiled and bundled applications easier.
* TypeScript supports `sourceMap`, `inlineSourceMap`, and `inlineSources`.
* Browser developer tools use source maps to display original source locations.
* Vite supports production source maps through its build configuration.
* Source maps can expose original source code, so production deployment requires careful consideration.
