# Tailwind CSS Installation

Tailwind CSS is a utility-first CSS framework that allows developers to style interfaces directly in their markup using predefined utility classes.

Before using Tailwind CSS, you need to install it and configure it to work with your development environment.

This guide focuses on **Tailwind CSS v4**, which introduces a CSS-first configuration approach and simplifies the installation process.

# 🗁 Prerequisites

Before installing Tailwind CSS, make sure you have:

* Node.js installed.
* npm, pnpm, yarn, or another supported package manager.
* Basic knowledge of HTML, CSS, and JavaScript.
* A frontend project or a willingness to create one.

Verify your Node.js and npm installations:

```bash
node --version
npm --version
```

If these commands return version numbers, your development environment is ready.

# 🗁 Understanding Tailwind CSS Installation

Tailwind CSS works by scanning your project files for class names and generating the corresponding CSS.

The installation process generally involves:

* Installing Tailwind CSS and its integration package.
* Configuring the appropriate build tool.
* Importing Tailwind CSS into your main stylesheet.
* Starting the development server.
* Using utility classes in your components.

The integration package depends on your build environment.

Common installation options include:

| Environment | Integration |
| --- | --- |
| Vite | `@tailwindcss/vite` |
| Next.js | `@tailwindcss/postcss` |
| PostCSS-based projects | `@tailwindcss/postcss` |
| Standalone CLI | `@tailwindcss/cli` |

# 🗁 Installing Tailwind CSS with Vite

Vite provides a dedicated Tailwind CSS plugin that integrates Tailwind directly into its build process.

This is a recommended approach for projects using Vite, including React applications.

**Create a Vite project**

For a React application:

```bash
npm create vite@latest my-app -- --template react
```

Navigate into the project:

```bash
cd my-app
```

Install the project dependencies:

```bash
npm install
```

**Install Tailwind CSS**

Install Tailwind CSS and its Vite integration:

```bash
npm install tailwindcss @tailwindcss/vite
```

**Configure the Vite plugin**

Open `vite.config.js` or `vite.config.ts` and register the Tailwind CSS plugin.

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [
    react(),
    tailwindcss(),
  ],
});
```

If your project does not use React, keep its existing framework plugins and add `tailwindcss()`.

**Import Tailwind CSS**

Open your main CSS file, commonly `src/index.css`, and add:

```css
@import "tailwindcss";
```

Remove conflicting starter styles if necessary.

**Import the stylesheet**

Make sure the stylesheet is imported by your application entry point.

For example, in `src/main.jsx`:

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

**Start the development server**

```bash
npm run dev
```

Your Vite project is now ready to use Tailwind CSS.

# 🗁 Installing Tailwind CSS with Next.js

Next.js projects can integrate Tailwind CSS through PostCSS.

**Create a Next.js project**

```bash
npx create-next-app@latest my-app
```

Follow the installation prompts and select your preferred project configuration.

Navigate into the project:

```bash
cd my-app
```

**Install Tailwind CSS**

Install Tailwind CSS, its PostCSS integration, and PostCSS:

```bash
npm install tailwindcss @tailwindcss/postcss postcss
```

**Configure PostCSS**

Create or update `postcss.config.mjs` in the project root:

```js
const config = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};

export default config;
```

This tells Next.js to process Tailwind CSS through its PostCSS integration.

**Import Tailwind CSS**

Open your global stylesheet, commonly `app/globals.css`, and add:

```css
@import "tailwindcss";
```

**Import the global stylesheet**

Make sure the root layout imports the stylesheet.

For example, in `app/layout.tsx`:

```tsx
import "./globals.css";

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

**Start the development server**

```bash
npm run dev
```

Tailwind CSS is now available throughout your Next.js application.

# 🗁 Installing Tailwind CSS with the Standalone CLI

Tailwind CSS also provides a standalone CLI integration.

This approach is useful when you want to generate CSS without integrating Tailwind directly into Vite or another framework-specific build plugin.

**Install the packages**

```bash
npm install tailwindcss @tailwindcss/cli
```

**Create an input stylesheet**

Create `src/input.css`:

```css
@import "tailwindcss";
```

**Generate the output CSS**

Run:

```bash
npx @tailwindcss/cli -i ./src/input.css -o ./src/output.css --watch
```

The command:

* `-i` specifies the input CSS file.
* `-o` specifies the generated CSS file.
* `--watch` monitors source files and regenerates CSS when changes occur.

**Include the generated stylesheet**

Reference the generated CSS file from your HTML:

```html
<link href="./src/output.css" rel="stylesheet">
```

Keep the CLI running while developing so changes are detected automatically.

# 🗁 Testing the Installation

After installation, create a simple component to verify that Tailwind CSS works correctly.

For example:

```jsx
function App() {
  return (
    <main className="flex min-h-screen items-center justify-center bg-slate-950">
      <div className="rounded-xl bg-white p-8 shadow-xl">
        <h1 className="text-3xl font-bold text-blue-600">
          Tailwind CSS is working!
        </h1>

        <p className="mt-3 text-slate-600">
          Utility classes are generating styles correctly.
        </p>
      </div>
    </main>
  );
}

export default App;
```

If Tailwind CSS is installed correctly, you should see:

* A dark background covering the viewport.
* A white card centered on the screen.
* A large blue heading.
* Proper spacing, rounded corners, and a shadow.

This verifies that Tailwind is detecting your class names and generating the expected CSS.

# 🗁 Understanding Tailwind CSS v4 Configuration

One important difference between Tailwind CSS v3 and v4 is how configuration works.

Tailwind CSS v4 uses a CSS-first configuration approach.

A standard v4 project does not require a `tailwind.config.js` file.

For example:

```css
@import "tailwindcss";

@theme {
  --color-brand: #2563eb;
  --font-display: "Inter", sans-serif;
}
```

This defines custom theme variables that Tailwind can use to generate utilities.

You will explore `@theme` and customization in greater detail in the customization section.

# 🗁 Tailwind CSS v3 vs v4 Installation

Tailwind CSS v3 and v4 use different installation and configuration approaches.

| Feature | Tailwind CSS v3 | Tailwind CSS v4 |
| --- | --- | --- |
| Main CSS directives | `@tailwind` directives | `@import "tailwindcss"` |
| Configuration | JavaScript configuration | CSS-first configuration |
| Vite integration | PostCSS-based setup commonly used | Dedicated Vite plugin available |
| Next.js integration | PostCSS-based setup | Dedicated PostCSS package |
| CLI package | `tailwindcss` | `@tailwindcss/cli` |
| Source detection | Configured through `content` | Automatic source detection |
| Custom theme | `theme` in JavaScript configuration | `@theme` in CSS |

If you are maintaining an existing v3 project, do not blindly replace its configuration with v4 instructions. Upgrade the framework and its integration packages together.

# 🗁 Common Installation Problems

**Tailwind classes are not working**

Possible causes:

* The Tailwind integration package is not installed.
* The Vite plugin or PostCSS configuration is missing.
* The stylesheet does not import Tailwind CSS.
* The global stylesheet is not imported into the application.
* The development server needs to be restarted.

Verify each installation step before investigating more complex issues.

**PostCSS configuration errors**

If you are using Next.js, verify that:

* `@tailwindcss/postcss` is installed.
* The PostCSS configuration uses the correct package name.
* The configuration file exports a valid configuration object.

**Styles are missing from dynamically generated class names**

Tailwind detects complete class names in source files. It cannot reliably discover arbitrary class names constructed through string interpolation.

Avoid:

```jsx
<div className={`bg-${color}-500`}>
  Content
</div>
```

Prefer complete class names:

```jsx
const backgrounds = {
  blue: "bg-blue-500",
  red: "bg-red-500",
  green: "bg-green-500",
};

function Card({ color }) {
  return (
    <div className={backgrounds[color] ?? backgrounds.blue}>
      Content
    </div>
  );
}
```

**Old v3 installation commands do not work**

Commands such as:

```bash
npx tailwindcss init -p
```

belong to the older v3 installation workflow and should not be used as the standard v4 setup.

# 🗁 Best Practices

* Use the integration package designed for your build tool.
* Keep Tailwind CSS and its integration packages compatible.
* Follow the CSS-first configuration approach in v4.
* Import Tailwind CSS from a stylesheet included in your application.
* Avoid unnecessary configuration files.
* Use complete, statically detectable class names.
* Remove conflicting starter styles when testing the installation.
* Keep your package manager lockfile committed to version control.
* Refer to the official documentation when upgrading between major versions.

# 🗁 Official Documentation

* [Tailwind CSS Documentation](https://tailwindcss.com/docs)
* [Installation with Vite](https://tailwindcss.com/docs/installation/using-vite)
* [Installation with Next.js](https://tailwindcss.com/docs/installation/framework-guides/nextjs)
* [Installation with PostCSS](https://tailwindcss.com/docs/installation/using-postcss)
* [Installation with CLI](https://tailwindcss.com/docs/installation/tailwind-cli)
* [Tailwind CSS Upgrade Guide](https://tailwindcss.com/docs/upgrade-guide)

# 🗁 Key Takeaways

* Tailwind CSS generates utility classes from your project's source files.
* Tailwind CSS v4 uses a CSS-first installation and configuration approach.
* Vite projects can use `@tailwindcss/vite`.
* Next.js projects can use `@tailwindcss/postcss`.
* Standalone projects can use `@tailwindcss/cli`.
* The main stylesheet imports Tailwind using `@import "tailwindcss";`.
* Standard v4 projects do not need a JavaScript configuration file.
