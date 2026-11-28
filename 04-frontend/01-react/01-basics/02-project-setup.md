# React Project Setup

Setting up a React development environment involves installing the required tools, creating a project, installing dependencies, configuring the development server, and running the application locally.

For learning React fundamentals and building client-side applications, **Vite** provides a lightweight and fast development environment.

React can also be used with full-stack frameworks such as Next.js. The appropriate setup depends on the application's requirements.

# 🗁 Development Environment Requirements

Before creating a React project, install the following tools:

| Tool | Purpose |
| --- | --- |
| Node.js | JavaScript runtime required by development tools |
| npm | Package manager included with Node.js |
| Code editor | Writing and managing application code |
| Web browser | Running and debugging the application |
| Terminal | Executing development commands |
| Git | Version control and source code management |

**Recommended tools:**

* Node.js: Use a currently supported LTS release.
* npm: Use the version included with your Node.js installation.
* VS Code: A popular code editor.
* Chrome or Firefox: Browser development and debugging.

# 🗁 Verify Node.js and npm

After installing Node.js, verify that Node.js and npm are available.

```bash
node --version
npm --version
```

Example output:

```text
v22.x.x
10.x.x
```

The exact versions depend on your installation.

If these commands are not recognized, check your installation and system PATH configuration.

# 🗁 Create a React Project with Vite

Vite is a frontend build tool that provides a development server, fast module replacement, and production build capabilities.

Create a React project using the following command:

```bash
npm create vite@latest my-react-app -- --template react
```

Command explanation:

| Part | Description |
| --- | --- |
| `npm create` | Runs a project creation tool |
| `vite@latest` | Uses the latest Vite scaffolding tool |
| `my-react-app` | Name of the project directory |
| `--` | Passes subsequent arguments to the scaffolding tool |
| `--template react` | Selects the JavaScript React template |

To create a React project with TypeScript instead:

```bash
npm create vite@latest my-react-app -- --template react-ts
```

# 🗁 Install Project Dependencies

Move into the newly created project directory:

```bash
cd my-react-app
```

Install the project dependencies:

```bash
npm install
```

This command reads the `package.json` file and installs the required packages into the `node_modules/` directory.

Important generated files include:

* `package.json`: Project metadata, dependencies, and scripts.
* `package-lock.json`: Records the dependency resolution for npm.
* `node_modules/`: Contains installed packages.
* `vite.config.js`: Vite configuration file.

# 🗁 Understand the Project Structure

A typical Vite React project has the following structure:

```text
my-react-app/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   │   └── react.svg
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

**Important directories and files:**

| File or Directory | Purpose |
| --- | --- |
| `public/` | Static assets served directly |
| `src/` | Main application source code |
| `src/assets/` | Imported application assets |
| `src/App.jsx` | Main application component |
| `src/main.jsx` | Application entry point |
| `src/App.css` | Component-level stylesheet in the starter project |
| `src/index.css` | Global stylesheet |
| `index.html` | HTML document used by Vite |
| `package.json` | Dependencies and project scripts |
| `package-lock.json` | npm dependency lockfile |
| `vite.config.js` | Vite configuration |
| `eslint.config.js` | ESLint configuration |

This is the default starter structure, not a mandatory React architecture. You can organize the application differently as it grows.

# 🗁 Understand package.json

The `package.json` file contains project metadata, dependencies, and scripts.

Example:

```json
{
  "name": "my-react-app",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint .",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  },
  "devDependencies": {
    "vite": "^7.0.0"
  }
}
```

This is an illustrative example. Actual dependency versions and scripts depend on the generated project.

Important fields:

* `name`: Project name.
* `version`: Project version.
* `private`: Prevents accidental publication to npm.
* `type`: Defines the module system used by Node.js for relevant files.
* `scripts`: Defines executable project commands.
* `dependencies`: Packages required by the application.
* `devDependencies`: Packages primarily required during development and building.

# 🗁 Run the Development Server

Start the development server:

```bash
npm run dev
```

Vite starts a local development server and displays a URL in the terminal.

Example:

```text
VITE ready

Local: http://localhost:5173/
```

Open the URL in your browser.

The development server provides:

* Local application preview.
* Fast development builds.
* Hot Module Replacement (HMR).
* Useful error messages.
* Automatic browser updates when supported modules change.

To stop the development server, press:

```text
Ctrl + C
```

# 🗁 Understand the React Entry Point

Open `src/main.jsx`.

A typical entry point looks like this:

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";

import App from "./App.jsx";
import "./index.css";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

Explanation:

* `StrictMode` enables additional development checks for identifying potential problems.
* `createRoot()` creates a React root associated with a DOM element.
* `document.getElementById("root")` selects the mounting element from the HTML document.
* `App` is the root application component.
* `render()` renders the React component tree into the root.

The corresponding `index.html` contains the mounting element:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My React App</title>
  </head>

  <body>
    <div id="root"></div>

    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

The `id="root"` element is where React mounts the application.

# 🗁 Create Your First Component

Open `src/App.jsx` and replace its contents:

```jsx
function App() {
  return (
    <main>
      <h1>Hello, React!</h1>
      <p>My first React application.</p>
    </main>
  );
}

export default App;
```

When you save the file, Vite updates the development application.

This example introduces:

* A functional React component.
* JSX syntax.
* HTML-like markup inside JavaScript.
* Component export and import.

These concepts will be explored in detail in subsequent topics.

# 🗁 Install Additional Dependencies

React projects commonly require additional packages.

Use npm to install a package:

```bash
npm install package-name
```

For example, install React Router:

```bash
npm install react-router
```

Install a development-only dependency:

```bash
npm install -D package-name
```

The `-D` option adds the package to `devDependencies`.

Remove an installed package:

```bash
npm uninstall package-name
```

# 🗁 Run a Production Build

When development is complete, generate an optimized production build:

```bash
npm run build
```

Vite generates production files inside:

```text
dist/
```

The production build generally includes:

* Optimized JavaScript bundles.
* Processed CSS files.
* Static assets.
* Minified output.
* Asset references suitable for deployment.

To preview the production build locally:

```bash
npm run preview
```

The preview server lets you inspect the generated production output before deployment. It is not intended to replace a production hosting server.

# 🗁 Development vs Production

| Development | Production |
| --- | --- |
| Runs through `npm run dev` | Generated through `npm run build` |
| Optimized for development experience | Optimized for deployment |
| Includes development diagnostics | Uses production optimizations |
| Supports HMR | Serves generated static assets |
| Uses the Vite development server | Requires a suitable hosting environment |

# 🗁 Environment Variables

Vite supports environment variables through `.env` files.

Example `.env`:

```env
VITE_API_BASE_URL=https://api.example.com
VITE_APP_NAME=My React App
```

Access these variables in application code:

```javascript
const apiUrl = import.meta.env.VITE_API_BASE_URL;

console.log(apiUrl);
```

Important considerations:

* Vite exposes variables prefixed with `VITE_` to client-side application code.
* Client-exposed environment variables are not secret.
* Never place private API keys, database passwords, or server credentials in client-exposed variables.
* Environment variables are generally loaded when the development server or build process starts.
* Use environment-specific files such as `.env.development` and `.env.production` when needed.

# 🗁 Create a React Project with a Framework

Vite is useful for learning React and building client-side applications.

However, React's official documentation recommends starting new applications with a framework when its capabilities match the project requirements.

Examples include:

| Framework | Creation Command |
| --- | --- |
| Next.js | `npx create-next-app@latest` |
| React Router | `npx create-react-router@latest` |
| Expo | `npx create-expo-app@latest` |

These frameworks provide additional capabilities beyond a basic React and Vite setup.

Create React App (CRA) is deprecated for new applications. Avoid choosing it for new projects.

# 🗁 Common Setup Problems

| Problem | Possible Solution |
| --- | --- |
| `node` command not found | Install Node.js and verify PATH |
| `npm` command not found | Verify Node.js and npm installation |
| Port already in use | Stop the conflicting process or use another port |
| Dependencies missing | Run `npm install` |
| Module not found | Verify import paths and package installation |
| Development server fails | Check Node.js compatibility and terminal errors |
| Changes are not reflected | Check HMR connection and restart the server if necessary |
| Build fails | Review the terminal output and fix compilation errors |

# 🗁 Practical Exercise

Create a React application named `react-practice`.

Complete the following tasks:

* Create a new React project using Vite.
* Install all project dependencies.
* Run the development server.
* Open the application in your browser.
* Replace the default starter component with your own `App` component.
* Display a heading, paragraph, and button.
* Change the heading and observe the browser update.
* Generate a production build.
* Preview the production build.

# 🗁 Key Takeaways

* Node.js and npm provide the foundation for React development tooling.
* Vite offers a fast setup for client-side React applications.
* `npm create vite@latest` scaffolds a new project.
* `npm install` installs project dependencies.
* `npm run dev` starts the development server.
* `main.jsx` is the typical React entry point in a Vite starter project.
* `App.jsx` contains the root application component.
* `npm run build` generates production assets.
* React frameworks provide additional application capabilities when needed.
* Create React App is deprecated for new projects.

# 🗁 Official Documentation

* [React Documentation](https://react.dev/learn/installation)
* [Creating a React App](https://react.dev/learn/creating-a-react-app)
* [Vite Documentation](https://vite.dev/guide/)
* [Node.js Documentation](https://nodejs.org/en/docs/)
