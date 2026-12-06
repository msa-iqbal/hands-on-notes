# Set Up a React Project with Vite and TypeScript

React is a JavaScript library for building component-based user interfaces. Vite is a modern frontend build tool that provides a fast development server, dependency optimization, and production build capabilities.

This recipe explains how to create a React application with TypeScript and Vite, organize its project structure, configure development tools, build reusable components, and prepare the application for production.

# 🗁 Prerequisites

Before starting, ensure that the following tools are installed:

* Node.js (use a supported LTS release).
* npm, pnpm, or yarn.
* Git.
* Visual Studio Code or another code editor.
* Basic knowledge of JavaScript, TypeScript, HTML, and CSS.

Verify your Node.js and npm installations:

```bash
node --version
npm --version
```

Check that Git is available:

```bash
git --version
```

If these commands return version numbers, the required command-line tools are available.

# 🗁 Create a React Application

### 🖆 Create the Project with Vite

Vite provides a React TypeScript starter template.

Create a new project:

```bash
npm create vite@latest my-react-app -- --template react-ts
```

Navigate into the project directory:

```bash
cd my-react-app
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Vite displays a local development URL, commonly:

```text
http://localhost:5173
```

Open this address in a browser to view the application.

### 🖆 Available Vite Templates

Vite provides several templates for different frontend stacks.

| Template | Description |
|---|---|
| `vanilla` | Plain JavaScript |
| `vanilla-ts` | TypeScript without a UI framework |
| `react` | React with JavaScript |
| `react-ts` | React with TypeScript |
| `vue` | Vue with JavaScript |
| `vue-ts` | Vue with TypeScript |
| `svelte` | Svelte with JavaScript |
| `svelte-ts` | Svelte with TypeScript |

For this recipe, use `react-ts`.

# 🗁 Understand the Project Structure

A newly created React and Vite application typically contains the following files:

```text
my-react-app/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   │   └── react.svg
│   ├── App.css
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
└── vite.config.ts
```

### 🖆 Important Directories and Files

| Path | Purpose |
|---|---|
| `public/` | Static files served directly without module processing |
| `src/` | Main application source code |
| `src/assets/` | Assets imported into application modules |
| `src/App.tsx` | Root application component |
| `src/main.tsx` | Application entry point |
| `src/index.css` | Global styles |
| `src/App.css` | Root component styles |
| `index.html` | HTML document used by Vite |
| `package.json` | Dependencies and npm scripts |
| `tsconfig.json` | TypeScript project configuration |
| `vite.config.ts` | Vite configuration |
| `eslint.config.js` | ESLint configuration |

The `public/` directory is suitable for files that need stable public URLs. Files imported from `src/` can participate in the build pipeline, including asset processing and hashed production filenames.

# 🗁 Understand the Application Entry Point

### 🖆 The HTML Entry Point

Vite uses the root `index.html` file as the application entry document.

A simplified example:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My React Application</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

The `root` element is the DOM container where React mounts the application.

### 🖆 The React Entry Point

Open `src/main.tsx`:

```tsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App'

const rootElement = document.getElementById('root')

if (!rootElement) {
  throw new Error('Root element not found')
}

createRoot(rootElement).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

Important concepts:

* `createRoot()` creates a React root for the application.
* `render()` renders the React component tree.
* `StrictMode` enables additional development-time checks.
* `index.css` loads global application styles.
* `App` is the root application component.

`StrictMode` can intentionally run certain development checks more than once. This helps identify unsafe side effects and other potential problems. These development checks do not mean that production rendering behaves identically.

### 🖆 The Root Component

Open `src/App.tsx`:

```tsx
function App() {
  return (
    <main>
      <h1>Welcome to React</h1>
      <p>My first React application using Vite and TypeScript.</p>
    </main>
  )
}

export default App
```

React components are JavaScript or TypeScript functions that return React elements, commonly written using JSX.

# 🗁 Organize the Application Architecture

A small starter project can keep its components in `src/`. As the application grows, separating components, pages, hooks, services, and types improves maintainability.

A practical structure:

```text
src/
├── app/
│   ├── App.tsx
│   └── providers.tsx
├── assets/
├── components/
│   ├── common/
│   │   ├── Button.tsx
│   │   └── Header.tsx
│   └── layout/
│       └── MainLayout.tsx
├── features/
│   └── dashboard/
│       ├── components/
│       ├── hooks/
│       ├── services/
│       └── types/
├── hooks/
├── lib/
├── pages/
│   └── HomePage.tsx
├── services/
├── types/
├── utils/
├── App.tsx
├── index.css
└── main.tsx
```

### 🖆 Directory Responsibilities

| Directory | Responsibility |
|---|---|
| `app/` | Application-level configuration and providers |
| `assets/` | Images, fonts, icons, and other imported assets |
| `components/` | Reusable UI components |
| `features/` | Feature-specific components, logic, and services |
| `hooks/` | Shared custom React hooks |
| `lib/` | Configured libraries and integrations |
| `pages/` | Page-level components |
| `services/` | Shared API and external service integrations |
| `types/` | Shared TypeScript types and interfaces |
| `utils/` | General-purpose utility functions |

This is a suggested architecture, not a mandatory React convention. Keep the structure proportional to application complexity. Avoid creating empty directories or unnecessary abstraction layers in small projects.

# 🗁 Create Reusable Components

### 🖆 Create a Button Component

Create `src/components/common/Button.tsx`:

```tsx
import type { ButtonHTMLAttributes, ReactNode } from 'react'

type ButtonProps = ButtonHTMLAttributes<HTMLButtonElement> & {
  children: ReactNode
  variant?: 'primary' | 'secondary'
}

function Button({
  children,
  variant = 'primary',
  className = '',
  ...props
}: ButtonProps) {
  return (
    <button
      className={`button button--${variant} ${className}`.trim()}
      {...props}
    >
      {children}
    </button>
  )
}

export default Button
```

This component:

* Reuses the native HTML button attributes.
* Accepts arbitrary React children.
* Supports primary and secondary variants.
* Allows callers to pass event handlers and accessibility attributes.
* Uses TypeScript to validate component props.

### 🖆 Add Button Styles

Add the following styles to `src/index.css`:

```css
:root {
  font-family: Inter, system-ui, sans-serif;
  color: #1f2937;
  background: #f9fafb;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-width: 320px;
  min-height: 100vh;
}

.button {
  border: 0;
  border-radius: 6px;
  padding: 10px 16px;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
}

.button--primary {
  color: #ffffff;
  background: #2563eb;
}

.button--secondary {
  color: #1f2937;
  background: #e5e7eb;
}

.button:disabled {
  cursor: not-allowed;
  opacity: 0.6;
}
```

### 🖆 Use the Reusable Component

Update `src/App.tsx`:

```tsx
import Button from './components/common/Button'

function App() {
  return (
    <main>
      <h1>React Application</h1>

      <Button onClick={() => alert('Primary button clicked')}>
        Get Started
      </Button>

      <Button variant="secondary" onClick={() => alert('Secondary clicked')}>
        Learn More
      </Button>
    </main>
  )
}

export default App
```

For production applications, replace demonstration alerts with actual application behavior.

# 🗁 Work with TypeScript

TypeScript provides static type checking for JavaScript applications.

### 🖆 Define Component Props

Create `src/types/user.ts`:

```ts
export interface User {
  id: string
  name: string
  email: string
  isActive: boolean
}
```

Create `src/components/UserCard.tsx`:

```tsx
import type { User } from '../types/user'

interface UserCardProps {
  user: User
}

function UserCard({ user }: UserCardProps) {
  return (
    <article>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
      <p>Status: {user.isActive ? 'Active' : 'Inactive'}</p>
    </article>
  )
}

export default UserCard
```

Use the component in `App.tsx`:

```tsx
import UserCard from './components/UserCard'
import type { User } from './types/user'

const user: User = {
  id: 'user-001',
  name: 'John Doe',
  email: 'john@example.com',
  isActive: true,
}

function App() {
  return (
    <main>
      <h1>User Profile</h1>
      <UserCard user={user} />
    </main>
  )
}

export default App
```

### 🖆 Use Type Inference

TypeScript can infer many types automatically:

```tsx
const username = 'John'
const age = 30
const isActive = true
```

Explicit types are useful when defining component contracts, API responses, function boundaries, and complex data structures.

Avoid using `any` unnecessarily because it disables important type checking.

### 🖆 TypeScript Configuration

Review the generated TypeScript configuration files.

A typical application configuration includes strict checking:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "useDefineForClassFields": true,
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "Bundler",
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "moduleDetection": "force",
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "erasableSyntaxOnly": true
  }
}
```

Vite's generated templates may use multiple TypeScript configuration files for browser application code and Node-based tooling. Preserve the generated project references and configuration structure when modifying the project.

# 🗁 Manage Component State

React state allows components to store information and update the interface when that information changes.

### 🖆 Use the useState Hook

Example counter component:

```tsx
import { useState } from 'react'

function Counter() {
  const [count, setCount] = useState(0)

  return (
    <section>
      <h2>Counter</h2>

      <p>Current value: {count}</p>

      <button onClick={() => setCount((current) => current + 1)}>
        Increase
      </button>

      <button onClick={() => setCount((current) => current - 1)}>
        Decrease
      </button>

      <button onClick={() => setCount(0)}>
        Reset
      </button>
    </section>
  )
}

export default Counter
```

### 🖆 Understand State Updates

The `useState` hook returns:

* The current state value.
* A setter function used to schedule an update.

Use functional updates when the next state depends on the previous state:

```tsx
setCount((previousCount) => previousCount + 1)
```

Avoid directly modifying state objects or arrays. Create new objects or arrays instead.

# 🗁 Handle User Input

React supports controlled form inputs, where component state determines the displayed input value.

Example:

```tsx
import { useState } from 'react'

function NameForm() {
  const [name, setName] = useState('')

  function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault()

    console.log('Submitted name:', name)
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="name">Name</label>

      <input
        id="name"
        value={name}
        onChange={(event) => setName(event.target.value)}
        required
      />

      <button type="submit">Submit</button>
    </form>
  )
}

export default NameForm
```

Controlled inputs are useful when an application needs immediate validation, conditional fields, or synchronized UI state.

For large forms, consider a dedicated form-management library rather than manually managing every field.

# 🗁 Configure Path Aliases

Path aliases make imports easier to read and maintain.

Instead of:

```tsx
import Button from '../../../components/common/Button'
```

You can use:

```tsx
import Button from '@/components/common/Button'
```

### 🖆 Configure TypeScript

In the relevant application TypeScript configuration file, add:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

Merge these properties into the existing `compilerOptions`; do not replace the entire generated configuration.

### 🖆 Configure Vite

Install the official path-resolution plugin:

```bash
npm install -D vite-tsconfig-paths
```

Update `vite.config.ts`:

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tsconfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [react(), tsconfigPaths()],
})
```

Restart the development server after changing the Vite configuration.

The TypeScript alias and Vite's module resolution must agree. Configuring only one side can cause editor errors or failed builds.

# 🗁 Configure ESLint and Prettier

ESLint identifies potential code problems and enforces code-quality rules. Prettier formats source code consistently.

### 🖆 Install Prettier

```bash
npm install -D prettier
```

Create `.prettierrc.json`:

```json
{
  "semi": false,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 80,
  "tabWidth": 2
}
```

Create `.prettierignore`:

```text
node_modules
dist
coverage
package-lock.json
```

### 🖆 Add Formatting Scripts

Add the following scripts to the existing `package.json`:

```json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

Preserve the existing Vite and ESLint scripts.

Run formatting:

```bash
npm run format
```

Check formatting without changing files:

```bash
npm run format:check
```

### 🖆 Run ESLint

Vite's React TypeScript template includes ESLint configuration.

Run:

```bash
npm run lint
```

Fix automatically correctable issues where appropriate:

```bash
npx eslint . --fix
```

Do not disable rules indiscriminately. Fix the underlying issue or document a justified exception.

# 🗁 Configure Environment Variables

Vite loads environment variables from `.env` files.

Create `.env.development`:

```env
VITE_API_BASE_URL=http://localhost:3000/api
```

Access the variable in application code:

```ts
const apiBaseUrl = import.meta.env.VITE_API_BASE_URL

console.log(apiBaseUrl)
```

### 🖆 Environment File Types

| File | Purpose |
|---|---|
| `.env` | Default environment variables |
| `.env.local` | Local overrides, normally excluded from Git |
| `.env.development` | Development-specific variables |
| `.env.production` | Production-specific variables |
| `.env.development.local` | Local development overrides |
| `.env.production.local` | Local production overrides |

Vite exposes variables prefixed with `VITE_` to client-side application code.

**Never put passwords, private API keys, database credentials, or other secrets in `VITE_` variables.** Values exposed to browser code are not confidential.

Ensure local environment files are excluded from version control where appropriate.

# 🗁 Configure Application Scripts

A typical Vite React project includes the following scripts:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "eslint .",
    "preview": "vite preview",
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

### 🖆 Script Responsibilities

| Command | Purpose |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Runs TypeScript project checks and builds production assets |
| `npm run lint` | Runs ESLint |
| `npm run preview` | Serves the production build locally |
| `npm run format` | Formats project files |
| `npm run format:check` | Checks formatting without modifying files |

The exact scripts can vary with the Vite template version and project configuration.

# 🗁 Build the Production Application

### 🖆 Generate a Production Build

Run:

```bash
npm run build
```

Vite generates optimized production files in the `dist/` directory.

Typical output:

```text
dist/
├── assets/
│   ├── index-xxxxxxxx.js
│   └── index-xxxxxxxx.css
└── index.html
```

The filenames and generated assets depend on the build configuration and application contents.

### 🖆 Preview the Production Build

Run:

```bash
npm run preview
```

Open the local URL displayed by Vite.

The preview server is intended for local verification. It is not a replacement for a production web server.

### 🖆 Understand the Build Process

```mermaid
flowchart TD
    A["React and TypeScript Source"] --> B["TypeScript Project Checks"]
    B --> C["Vite Production Build"]
    C --> D["Transform and Bundle Modules"]
    D --> E["Process CSS and Assets"]
    E --> F["Generate Optimized Files"]
    F --> G["dist Directory"]
    G --> H["Deploy to Hosting Platform"]
```

# 🗁 Add Git Version Control

Initialize a Git repository:

```bash
git init
```

Check the generated `.gitignore` file. It should exclude generated and local-only files such as:

```gitignore
node_modules
dist
dist-ssr
*.local
```

Add project files:

```bash
git add .
```

Create the initial commit:

```bash
git commit -m "Initial React application setup"
```

Check the repository status:

```bash
git status
```

Do not commit `node_modules`, production build artifacts unless explicitly required, or local environment files containing private configuration.

# 🗁 Test the Application

### 🖆 Install Testing Dependencies

Install Vitest and React Testing Library:

```bash
npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

### 🖆 Configure Vitest

Update `vite.config.ts`:

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tsconfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [react(), tsconfigPaths()],
  test: {
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts',
    globals: true,
  },
})
```

If the installed Vitest version or Vite configuration types require a different configuration entry point, use the configuration API documented for that version.

Create `src/test/setup.ts`:

```ts
import '@testing-library/jest-dom/vitest'
```

### 🖆 Create a Component Test

Create `src/components/Counter.test.tsx`:

```tsx
import { fireEvent, render, screen } from '@testing-library/react'
import { describe, expect, it } from 'vitest'
import Counter from './Counter'

describe('Counter', () => {
  it('increments the counter', () => {
    render(<Counter />)

    fireEvent.click(
      screen.getByRole('button', { name: /increase/i }),
    )

    expect(screen.getByText('Current value: 1')).toBeInTheDocument()
  })
})
```

Add a test script to `package.json`:

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```

Run tests interactively:

```bash
npm run test
```

Run tests once:

```bash
npm run test:run
```

Tests should verify observable behavior rather than implementation details.

# 🗁 Troubleshooting

### 🖆 Node.js Version Is Unsupported

**Problem:** Vite reports that the installed Node.js version is unsupported.

**Solution:**

Check the installed version:

```bash
node --version
```

Install a Node.js release supported by the installed Vite version. Prefer an active LTS release and consult Vite's compatibility requirements.

### 🖆 Port Is Already in Use

**Problem:** The development server cannot bind to its default port.

**Solution:**

Start Vite on another port:

```bash
npm run dev -- --port 5174
```

To automatically select another available port:

```bash
npm run dev -- --port 5174 --strictPort false
```

Vite normally tries another available port unless strict port behavior is enabled.

### 🖆 Module Cannot Be Resolved

**Problem:** Vite reports that an imported module or path cannot be found.

**Solution:**

* Verify the import path.
* Check filename capitalization.
* Confirm that the dependency is installed.
* Verify TypeScript and Vite path alias configuration.
* Restart the development server after configuration changes.

### 🖆 TypeScript Build Fails

**Problem:** The production build reports TypeScript errors.

**Solution:**

Run the TypeScript build check separately:

```bash
npx tsc -b
```

Review the reported file and line numbers. Correct invalid types, missing imports, and unused declarations.

Avoid suppressing errors with `any` or `@ts-ignore` unless there is a documented reason.

### 🖆 Environment Variable Is Undefined

**Problem:** `import.meta.env.VITE_API_BASE_URL` returns `undefined`.

**Solution:**

* Confirm that the variable begins with `VITE_`.
* Check that the correct `.env` file is being loaded.
* Verify the variable name and spelling.
* Restart the development server.
* Confirm that the variable is available in the current build mode.

### 🖆 Changes Are Not Reflected in the Browser

**Problem:** The browser displays an older version of the application.

**Solution:**

* Check whether the development server is running.
* Review the browser console for runtime errors.
* Check whether the browser is displaying a cached production build.
* Restart the development server if configuration files changed.
* Clear relevant browser cache when necessary.

# 🗁 Best Practices

* Use a supported Node.js LTS release.
* Prefer TypeScript for application code.
* Keep components small and focused on clear responsibilities.
* Use semantic HTML and accessible component behavior.
* Define explicit types for reusable component interfaces.
* Keep feature-specific code close to the feature that owns it.
* Separate API communication from presentation components.
* Avoid unnecessary global state.
* Use environment variables for configuration, never for client-side secrets.
* Keep dependencies and lockfiles under version control.
* Run linting, tests, and production builds before deployment.
* Optimize assets and avoid unnecessarily large dependencies.
* Use error boundaries where appropriate to isolate rendering failures.
* Test the application in the browsers and devices relevant to its audience.

# 🗁 Setup Checklist

Use this checklist to verify that the React project is ready for development.

* [ ] Node.js and npm are installed.
* [ ] React application is created using Vite.
* [ ] Project dependencies are installed.
* [ ] Development server starts successfully.
* [ ] Project structure is organized.
* [ ] React entry point is configured.
* [ ] Reusable components are created.
* [ ] TypeScript configuration is reviewed.
* [ ] Path aliases are configured if needed.
* [ ] ESLint and Prettier are configured.
* [ ] Environment variables are configured.
* [ ] Git repository is initialized.
* [ ] Tests run successfully.
* [ ] Production build completes successfully.
* [ ] Production preview works correctly.

# 🗁 Official Documentation

* [React Documentation](https://react.dev/)
* [React TypeScript Guide](https://react.dev/learn/typescript)
* [Vite Documentation](https://vite.dev/guide/)
* [Vite React Plugin](https://github.com/vitejs/vite-plugin-react)
* [TypeScript Documentation](https://www.typescriptlang.org/docs/)
* [Node.js Documentation](https://nodejs.org/docs/latest/api/)
* [ESLint Documentation](https://eslint.org/docs/latest/)
* [Prettier Documentation](https://prettier.io/docs/)
* [Vitest Documentation](https://vitest.dev/guide/)
* [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)

# 🗁 Expected Outcome

After completing this recipe, you should be able to:

* Create a React application using Vite and TypeScript.
* Understand the application entry point and project structure.
* Build reusable, strongly typed React components.
* Manage component state and user input.
* Configure TypeScript path aliases.
* Set up ESLint and Prettier.
* Manage frontend environment variables safely.
* Write component tests using Vitest and React Testing Library.
* Generate and preview production builds.
* Maintain the application using Git.

The resulting project provides a practical foundation for building scalable, maintainable, and production-ready React applications.
