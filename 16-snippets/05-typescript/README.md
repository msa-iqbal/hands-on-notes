# TypeScript

TypeScript is a strongly typed programming language built on JavaScript. It adds a static type system, modern development features, and improved tooling while retaining JavaScript compatibility.

TypeScript code is compiled into JavaScript, allowing it to run in browsers, Node.js, and other JavaScript environments.

# 🗁 What Is TypeScript?

TypeScript extends JavaScript with optional static typing and additional language features.

Key capabilities include:

* **Static typing:** Detect many programming errors during development.
* **Type inference:** Automatically determine types from assigned values.
* **Interfaces and type aliases:** Define reusable data structures and contracts.
* **Generics:** Build reusable, type-safe functions and components.
* **Modern JavaScript support:** Use current ECMAScript features with configurable compilation targets.
* **Developer tooling:** Improve autocomplete, refactoring, navigation, and error detection.
* **JavaScript compatibility:** Gradually introduce TypeScript into existing JavaScript projects.

# 🗁 TypeScript and JavaScript

| Feature | JavaScript | TypeScript |
|---|---|---|
| Static type checking | No | Yes |
| Type inference | Runtime-oriented | Compile-time |
| Interfaces | No native TypeScript-style interfaces | Yes |
| Type aliases | No | Yes |
| Generics | No native static generics | Yes |
| Compilation | Usually executed directly or bundled | Transpiled or bundled into JavaScript |
| Runtime | JavaScript runtime | JavaScript runtime |
| Browser support | Native | Compiled JavaScript required |

TypeScript does not replace JavaScript at runtime. Its type annotations are removed during compilation.

# 🗁 Why Use TypeScript?

TypeScript is especially useful in medium-sized and large applications.

Benefits include:

* Catching type-related errors before execution.
* Making function parameters and return values explicit.
* Improving maintainability in complex codebases.
* Providing safer refactoring.
* Documenting expected data structures.
* Improving IDE autocomplete and code navigation.
* Supporting reusable and scalable application architecture.

# 🗁 How TypeScript Works

The TypeScript compiler checks source code and produces JavaScript according to the configured compilation options.

```mermaid
flowchart TD
    A["TypeScript Source Files (.ts)"] --> B["TypeScript Compiler (tsc)"]
    B --> C["Type Checking"]
    C --> D["JavaScript Output (.js)"]
    D --> E["JavaScript Runtime"]
    E --> F["Browser / Node.js / Other Runtime"]
```

Type checking happens during development or compilation. It does not automatically add runtime validation to JavaScript output.

# 🗁 Installing TypeScript

TypeScript requires Node.js and npm for the standard npm-based installation workflow.

Check the installed versions:

```bash
node --version
npm --version
```

Install TypeScript globally:

```bash
npm install --global typescript
```

Verify the installation:

```bash
tsc --version
```

Alternatively, install TypeScript locally inside a project:

```bash
npm install --save-dev typescript
```

Use the local compiler through:

```bash
npx tsc --version
```

Local installation is generally preferable for project development because the compiler version is recorded in the project's dependencies.

# 🗁 Creating a TypeScript Project

Create a project directory:

```bash
mkdir typescript-project
cd typescript-project
```

Initialize npm:

```bash
npm init -y
```

Install TypeScript:

```bash
npm install --save-dev typescript
```

Generate a TypeScript configuration file:

```bash
npx tsc --init
```

A typical project structure:

```text
typescript-project/
├── node_modules/
├── src/
│   └── index.ts
├── dist/
├── package.json
├── package-lock.json
└── tsconfig.json
```

* `src/` contains TypeScript source files.
* `dist/` contains compiled JavaScript output.
* `node_modules/` contains installed dependencies.
* `package.json` defines project metadata and scripts.
* `tsconfig.json` configures the TypeScript compiler.

# 🗁 Your First TypeScript Program

Create `src/index.ts`:

```typescript
const message: string = "Hello, TypeScript!";

console.log(message);
```

Compile the file:

```bash
npx tsc src/index.ts
```

The compiler generates:

```text
src/index.js
```

Run the generated JavaScript with Node.js:

```bash
node src/index.js
```

Output:

```text
Hello, TypeScript!
```

# 🗁 TypeScript Compiler

The TypeScript compiler is called `tsc`.

Common commands:

| Command | Description |
|---|---|
| `tsc --version` | Display compiler version |
| `tsc --init` | Generate a TypeScript configuration |
| `tsc` | Compile the configured project |
| `tsc index.ts` | Compile a specific file |
| `tsc --watch` | Watch files and recompile changes |
| `tsc --noEmit` | Check types without generating JavaScript |
| `tsc --project tsconfig.json` | Compile using a specific configuration |
| `tsc --showConfig` | Display the resolved configuration |

# 🗁 TypeScript Configuration

The `tsconfig.json` file controls how TypeScript checks and compiles a project.

Example configuration:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "noEmitOnError": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules"]
}
```

Important compiler options:

| Option | Purpose |
|---|---|
| `target` | Specifies the JavaScript language version to generate |
| `module` | Determines the module format |
| `moduleResolution` | Controls how imported modules are resolved |
| `rootDir` | Defines the root directory of source files |
| `outDir` | Defines the output directory |
| `strict` | Enables strict type-checking options |
| `noEmitOnError` | Prevents output generation when compilation errors occur |
| `esModuleInterop` | Improves compatibility with CommonJS modules |
| `skipLibCheck` | Skips type checking of declaration files |
| `include` | Specifies files to include |
| `exclude` | Specifies files to exclude |

Choose `module` and `moduleResolution` according to the target runtime and project tooling. The example above is suitable for a Node.js project configured for NodeNext module semantics.

# 🗁 TypeScript File Extensions

| Extension | Purpose |
|---|---|
| `.ts` | Standard TypeScript source |
| `.tsx` | TypeScript with JSX syntax |
| `.d.ts` | Type declaration file |
| `.mts` | TypeScript ES module source |
| `.cts` | TypeScript CommonJS module source |
| `.d.mts` | Declaration file for an ES module |
| `.d.cts` | Declaration file for a CommonJS module |

# 🗁 TypeScript Development Workflow

A typical development workflow:

```mermaid
flowchart TD
    A["Create Project"] --> B["Install Dependencies"]
    B --> C["Configure tsconfig.json"]
    C --> D["Write TypeScript Code"]
    D --> E["Run Type Checking"]
    E --> F{"Errors Found?"}
    F -->|Yes| G["Fix Type Errors"]
    G --> E
    F -->|No| H["Compile or Bundle"]
    H --> I["Run JavaScript Application"]
    I --> J["Test and Deploy"]
```

For larger applications, a bundler or framework build tool may handle compilation and bundling instead of invoking `tsc` directly for JavaScript output.

# 🗁 Recommended Learning Order

Follow this sequence to build a solid TypeScript foundation:

* **Types:** Primitive types, arrays, tuples, and type inference.
* **Interfaces:** Define object structures and contracts.
* **Types and Unions:** Use type aliases, union types, intersections, and narrowing.
* **Generics:** Create reusable, type-safe abstractions.
* **Functions:** Type parameters, return values, overloads, and callbacks.
* **Utility Types:** Transform existing types using built-in utilities.
* **Objects:** Work with object types, properties, and modifiers.
* **Arrays:** Type arrays and use array operations safely.
* **Error Handling:** Model errors and handle unknown values.
* **Common Tasks:** Apply TypeScript to everyday development problems.

# 🗁 Folder Structure

This section contains practical TypeScript reference documents.

```text
05-typescript/
├── README.md
├── 01-types.md
├── 02-interfaces.md
├── 03-types-and-unions.md
├── 04-generics.md
├── 05-functions.md
├── 06-utility-types.md
├── 07-objects.md
├── 08-arrays.md
├── 09-error-handling.md
└── 10-common-tasks.md
```

# 🗁 Best Practices

* Enable strict type checking in new projects.
* Prefer explicit types when they improve readability.
* Use type inference when the intended type is obvious.
* Avoid unnecessary use of `any`.
* Prefer `unknown` when a value's type is not yet known.
* Use interfaces and type aliases to express clear data contracts.
* Use generics to build reusable abstractions.
* Keep TypeScript compiler versions consistent across team environments.
* Separate source files from generated output.
* Use runtime validation when handling untrusted external data.
* Do not assume TypeScript types guarantee runtime data correctness.

# 🗁 Official Documentation and Resources

* [TypeScript Official Website](https://www.typescriptlang.org/)
* [TypeScript Documentation](https://www.typescriptlang.org/docs/)
* [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
* [TypeScript Playground](https://www.typescriptlang.org/play/)
* [TypeScript GitHub Repository](https://github.com/microsoft/TypeScript)
* [Node.js Official Website](https://nodejs.org/)
* [npm Documentation](https://docs.npmjs.com/)
