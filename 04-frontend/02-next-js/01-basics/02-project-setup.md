# Next.js Project Setup

Before building a Next.js application, you need to prepare your development environment, install the required tools, create a project, and understand how to run it.

Next.js provides an official project creation tool called **Create Next App**.

It generates a working Next.js project with the necessary dependencies, configuration files, and development scripts.

In this documentation, we will create a Next.js application using the App Router and explore its initial configuration.

# 🗁 Prerequisites

Before creating a Next.js project, make sure the following tools are installed.

### 🖆 Node.js

Node.js provides the JavaScript runtime required to execute Next.js outside the browser.

Download:

<https://nodejs.org/>

Check the installed version:

```bash
node -v
```

Check npm:

```bash
npm -v
```

Use a Node.js version supported by the Next.js release you intend to install. Prefer an active LTS release for general development.

### 🖆 Package Manager

A package manager installs and manages project dependencies.

Common options include:

* npm
* pnpm
* Yarn
* Bun

Check npm:

```bash
npm -v
```

Check pnpm:

```bash
pnpm -v
```

Check Yarn:

```bash
yarn -v
```

Check Bun:

```bash
bun -v
```

You do not need to install every package manager. Choose one and use it consistently within a project.

### 🖆 Code Editor

A code editor helps you write and manage application code.

Popular options include:

* Visual Studio Code
* WebStorm
* Neovim

Visual Studio Code is a common choice for Next.js development.

Useful VS Code extensions include:

* ESLint
* Prettier
* Tailwind CSS IntelliSense
* ES7+ React/Redux/React-Native snippets

Extensions are optional. Next.js does not require them to run.

### 🖆 Git

Git is recommended for tracking changes and collaborating with other developers.

Check the installation:

```bash
git --version
```

If Git is not installed, download it from:

<https://git-scm.com/>

# 🗁 Creating a Next.js Project

The recommended way to start a new Next.js application is with `create-next-app`.

### 🖆 Using npm

Run:

```bash
npx create-next-app@latest my-next-app
```

Explanation:

* `npx`: Executes a package without requiring a global installation.
* `create-next-app`: Official Next.js project creation tool.
* `@latest`: Uses the latest published version of the tool.
* `my-next-app`: Name of the new project directory.

### 🖆 Using pnpm

```bash
pnpm create next-app@latest my-next-app
```

### 🖆 Using Yarn

```bash
yarn create next-app my-next-app
```

### 🖆 Using Bun

```bash
bunx create-next-app@latest my-next-app
```

Choose one package manager rather than running all commands.

# 🗁 Understanding the Setup Prompts

When you create a project, Create Next App may ask several configuration questions.

The exact prompts can change between releases.

A typical setup includes the following options.

### 🖆 TypeScript

```text
Would you like to use TypeScript?
```

TypeScript adds static type checking to JavaScript.

Recommended:

```text
Yes
```

Benefits:

* Detects many errors during development.
* Improves code completion.
* Makes component contracts clearer.
* Improves maintainability.
* Provides better editor support.

You can still learn Next.js using JavaScript.

### 🖆 Linter

```text
Which linter would you like to use?
```

A linter analyzes source code and identifies potential problems.

ESLint is a common choice for Next.js projects.

Recommended:

```text
ESLint
```

Follow the current Next.js setup prompts because supported linting options and configuration conventions can change between releases.

### 🖆 React Compiler

Some versions of Create Next App offer an option to enable React Compiler.

React Compiler can automatically optimize certain React components and calculations.

You can enable it when appropriate, but it is not necessary for learning the fundamentals.

### 🖆 Tailwind CSS

```text
Would you like to use Tailwind CSS?
```

Tailwind CSS is a utility-first CSS framework.

Recommended:

```text
Yes
```

if you want to use Tailwind for styling.

Otherwise, choose `No` and use CSS Modules or another styling approach.

### 🖆 Source Directory

```text
Would you like your code inside a src/ directory?
```

This option determines where application source files are stored.

Without `src/`:

```text
my-next-app/
├── app/
├── components/
└── package.json
```

With `src/`:

```text
my-next-app/
├── src/
│   ├── app/
│   └── components/
└── package.json
```

Both structures are valid.

### 🖆 App Router

```text
Would you like to use App Router?
```

Recommended:

```text
Yes
```

The App Router is the modern Next.js routing system based on the `app/` directory.

This curriculum uses the App Router.

### 🖆 Import Alias

```text
Would you like to customize the import alias?
```

An import alias allows you to use shorter, cleaner import paths.

For example:

```tsx
import Header from "@/components/Header";
```

Instead of:

```tsx
import Header from "../../../components/Header";
```

A common alias is:

```text
@/*
```

The actual alias is configured in `tsconfig.json` or `jsconfig.json`.

# 🗁 Recommended Project Configuration

For a modern learning project, the following configuration is a practical starting point:

| Setting | Recommendation |
| --- | --- |
| Language | TypeScript |
| Linter | ESLint |
| React Compiler | Optional |
| Tailwind CSS | Yes, if preferred |
| Source directory | Yes |
| App Router | Yes |
| Import alias | `@/*` |

These are recommendations, not mandatory requirements.

# 🗁 Complete Project Creation Example

Run:

```bash
npx create-next-app@latest my-next-app
```

Select your preferred options in the interactive setup.

After installation, navigate into the project:

```bash
cd my-next-app
```

Start the development server:

```bash
npm run dev
```

The terminal should display a local development address, commonly:

```text
http://localhost:3000
```

Open that address in your browser.

You should see the initial Next.js application page.

# 🗁 Understanding the Project Structure

A newly generated project may have a structure similar to this:

```text
my-next-app/
│
├── public/
│   ├── file.svg
│   ├── globe.svg
│   └── next.svg
│
├── src/
│   └── app/
│       ├── favicon.ico
│       ├── globals.css
│       ├── layout.tsx
│       └── page.tsx
│
├── .gitignore
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── package-lock.json
├── postcss.config.mjs
├── tsconfig.json
└── README.md
```

The exact files depend on the selected options and the installed Next.js version.

### 🖆 `src/`

Contains application source code when the source-directory option is enabled.

It is optional.

### 🖆 `src/app/`

Contains routes, layouts, loading states, error boundaries, and other App Router files.

This is the main application routing directory.

### 🖆 `page.tsx`

Defines the UI for a route.

Example:

```tsx
export default function HomePage() {
  return (
    <main>
      <h1>Welcome to Next.js</h1>
    </main>
  );
}
```

This file creates the root route:

```text
/
```

### 🖆 `layout.tsx`

Defines a shared layout for a route segment and its children.

Example:

```tsx
import type { ReactNode } from "react";

export default function RootLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

The root layout is required for an App Router application.

### 🖆 `globals.css`

Contains global CSS styles.

Example:

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
}
```

### 🖆 `public/`

Stores static assets such as images, icons, and other files.

For example:

```text
public/
└── images/
    └── logo.png
```

The image can be referenced using:

```text
/images/logo.png
```

### 🖆 `next.config.ts`

Contains Next.js configuration.

For example:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  /* configuration options */
};

export default nextConfig;
```

Depending on the project setup, the configuration file may use `.js`, `.mjs`, or `.ts`.

### 🖆 `package.json`

Defines project metadata, dependencies, and scripts.

Example:

```json
{
  "name": "my-next-app",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  },
  "dependencies": {
    "next": "latest",
    "react": "latest",
    "react-dom": "latest"
  }
}
```

The actual generated file contains specific dependency versions rather than necessarily using `latest`.

# 🗁 Understanding NPM Scripts

The `scripts` section of `package.json` contains commands used during development and deployment.

Common scripts include:

### 🖆 Development

```bash
npm run dev
```

Starts the Next.js development server.

Common characteristics:

* Fast development feedback.
* Automatic recompilation.
* Detailed development errors.
* Local application access.

### 🖆 Production Build

```bash
npm run build
```

Creates an optimized production build.

It checks and prepares the application for deployment.

### 🖆 Production Server

```bash
npm run start
```

Starts the production server after a successful build.

Typical workflow:

```bash
npm run build
npm run start
```

The production server is not a replacement for the development server.

### 🖆 Linting

If the project includes an ESLint script:

```bash
npm run lint
```

This analyzes your code using the configured ESLint rules.

The available scripts depend on the generated project configuration.

# 🗁 Installing Additional Dependencies

You can install additional packages when your application requires them.

### 🖆 Installing a Production Dependency

```bash
npm install axios
```

This installs Axios and adds it to the project's dependencies.

### 🖆 Installing a Development Dependency

```bash
npm install -D prettier
```

The `-D` option installs a development dependency.

### 🖆 Installing Multiple Packages

```bash
npm install zod react-hook-form
```

### 🖆 Removing a Package

```bash
npm uninstall axios
```

### 🖆 Listing Installed Dependencies

```bash
npm list --depth=0
```

Keep dependencies limited to what the project actually needs.

# 🗁 Running the Development Server

After creating the application, start the development server:

```bash
npm run dev
```

Next.js usually makes the application available at:

```text
http://localhost:3000
```

The development server provides a convenient environment for building and testing your application.

### 🖆 Changing the Port

You can use a different port:

```bash
npm run dev -- --port 3001
```

The application will then be available at:

```text
http://localhost:3001
```

You can also configure a custom host when needed:

```bash
npm run dev -- --hostname 0.0.0.0
```

This can make the development server accessible through other network interfaces, depending on your environment and firewall configuration.

# 🗁 Creating Your First Custom Page

Let's replace the default homepage with a simple application page.

Open:

```text
src/app/page.tsx
```

Replace its contents:

```tsx
export default function HomePage() {
  return (
    <main>
      <h1>My First Next.js Application</h1>

      <p>
        This application was created using Next.js.
      </p>

      <section>
        <h2>What I Am Learning</h2>

        <ul>
          <li>App Router</li>
          <li>React Server Components</li>
          <li>Data Fetching</li>
          <li>Full-Stack Development</li>
        </ul>
      </section>
    </main>
  );
}
```

Save the file.

Your browser should automatically display the updated page through the development server's refresh behavior.

# 🗁 Creating a New Route

The App Router uses folders and special files to define routes.

Let's create an About page.

Create:

```text
src/app/about/page.tsx
```

Add:

```tsx
export default function AboutPage() {
  return (
    <main>
      <h1>About Us</h1>

      <p>
        This is the about page of our application.
      </p>
    </main>
  );
}
```

Open:

```text
http://localhost:3000/about
```

The new page should appear.

The folder name defines the route segment, and `page.tsx` makes that segment publicly accessible as a page.

# 🗁 Git Initialization

Create Next App may initialize a Git repository automatically when Git is available.

Check the repository status:

```bash
git status
```

If Git has not been initialized:

```bash
git init
```

Stage the project:

```bash
git add .
```

Create the initial commit:

```bash
git commit -m "Initial Next.js project setup"
```

A typical Next.js project includes a `.gitignore` file to exclude generated files and local dependencies.

Common ignored directories include:

```text
node_modules/
.next/
```

Do not commit secrets, private credentials, or local environment files containing sensitive values.

# 🗁 Environment Variables

Next.js supports environment variables through `.env` files.

Create:

```text
.env.local
```

Example:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/mydb"
API_SECRET="your-secret-value"
```

Access server-side environment variables:

```ts
const databaseUrl = process.env.DATABASE_URL;
```

By default, environment variables are intended for server-side use.

Variables prefixed with `NEXT_PUBLIC_` can be exposed to browser-side code.

Example:

```env
NEXT_PUBLIC_API_URL="https://api.example.com"
```

Access it:

```ts
const apiUrl = process.env.NEXT_PUBLIC_API_URL;
```

Never expose database passwords, private API keys, or authentication secrets through `NEXT_PUBLIC_` variables.

Environment variable values are generally read at build or runtime depending on the feature and deployment configuration. Understand the relevant behavior before changing production configuration.

# 🗁 Common Setup Problems

### 🖆 Node.js Version Error

Possible cause:

* Your installed Node.js version does not meet the requirements of the installed Next.js release.

Check:

```bash
node -v
```

Install a supported Node.js version.

### 🖆 Port Already in Use

Possible cause:

Another application is already using port `3000`.

Solution:

```bash
npm run dev -- --port 3001
```

### 🖆 Dependency Installation Failure

Possible causes:

* Network problems.
* Invalid package versions.
* Corrupted package-manager cache.
* Incompatible dependency requirements.

Start by checking the error output and package-manager configuration.

You can retry installation using:

```bash
npm install
```

Avoid deleting lockfiles as a first troubleshooting step because they preserve dependency resolution.

### 🖆 Module Not Found

Possible causes:

* Incorrect import path.
* Incorrect filename capitalization.
* Missing dependency.
* Incorrect alias configuration.

Check the import statement and confirm the target file exists.

### 🖆 Changes Not Appearing

Possible solutions:

* Save the file.
* Check terminal errors.
* Refresh the browser.
* Restart the development server if necessary.

If the development build cache becomes corrupted, stop the server and remove the `.next` directory before restarting:

```bash
rm -rf .next
npm run dev
```

On Windows PowerShell:

```powershell
Remove-Item -Recurse -Force .next
npm run dev
```

# 🗁 Recommended Development Workflow

A practical development workflow looks like this:

```text
Create Project
      │
      ▼
Install Dependencies
      │
      ▼
Configure Application
      │
      ▼
Start Development Server
      │
      ▼
Build Pages and Components
      │
      ▼
Test Application
      │
      ▼
Run Production Build
      │
      ▼
Deploy Application
```

For larger projects, also introduce:

* Git branching and code reviews.
* Automated tests.
* Type checking.
* Code formatting.
* Environment-specific configuration.
* Continuous integration and deployment.

# 🗁 Best Practices

* Use a supported Node.js LTS version.
* Use the official Create Next App tool for initial setup.
* Prefer TypeScript for maintainable applications.
* Start with the App Router when building a new application.
* Choose one package manager and maintain its lockfile.
* Keep environment variables out of source control.
* Never expose private credentials to browser code.
* Keep dependencies updated deliberately.
* Use meaningful directory and file names.
* Separate reusable components from route-specific UI.
* Test production builds before deployment.
* Understand the generated configuration instead of blindly accepting it.

# 🗁 Practical Exercises

* Install Node.js and verify the installation.
* Create a Next.js project using npm.
* Explore every file in the generated project.
* Start the development server.
* Replace the default homepage.
* Create an About page using the App Router.
* Change the development server port.
* Install an additional dependency.
* Initialize Git and create an initial commit.
* Create an `.env.local` file and access a server-only environment variable.
* Run a production build and investigate the generated output.

# 🗁 Key Takeaways

* Create Next App is the official tool for creating Next.js projects.
* Node.js and a package manager are required for normal local development.
* The App Router uses the `app/` directory.
* `page.tsx` defines a route's page UI.
* `layout.tsx` defines shared layout UI.
* `npm run dev` starts the development server.
* `npm run build` creates a production build.
* `npm run start` starts the production server.
* Environment variables allow configuration without hardcoding values.
* A good project setup creates a foundation for scalable application development.

# 🗁 Official Resources

* Next.js Installation: <https://nextjs.org/docs/app/getting-started/installation>
* Create Next App: <https://nextjs.org/docs/app/api-reference/cli/create-next-app>
* Next.js Project Structure: <https://nextjs.org/docs/app/getting-started/project-structure>
* Node.js: <https://nodejs.org/>
* npm Documentation: <https://docs.npmjs.com/>
* TypeScript: <https://www.typescriptlang.org/docs/>
