# Set Up Tailwind CSS

[Tailwind CSS](https://tailwindcss.com/) is a utility-first CSS framework that allows developers to build user interfaces directly in markup using predefined utility classes.

Instead of writing separate CSS rules for every component, Tailwind provides small, composable classes for:

* Layout and positioning
* Flexbox and CSS Grid
* Spacing and sizing
* Typography
* Colors and backgrounds
* Borders and shadows
* Responsive design
* Hover, focus, and other interactive states

This recipe demonstrates how to install and configure Tailwind CSS in a frontend project.

# 🗁 Prerequisites

Before starting, ensure you have:

* Node.js and npm installed.
* A React or other supported frontend project.
* Basic knowledge of JavaScript, HTML, and CSS.
* Familiarity with package management and terminal commands.

Check your environment:

```bash
node --version
npm --version
```

# 🗁 Install Tailwind CSS

Tailwind CSS v4 provides a simplified installation process for modern build tools.

For a Vite-based project, install Tailwind CSS and its Vite plugin:

```bash
npm install tailwindcss @tailwindcss/vite
```

# 🗁 Configure the Vite Plugin

Open `vite.config.js` or `vite.config.ts` and configure the Tailwind plugin.

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

The `@tailwindcss/vite` plugin integrates Tailwind CSS into Vite's development and production build processes.

# 🗁 Import Tailwind CSS

Open the main stylesheet, typically `src/index.css`, and add:

```css
@import "tailwindcss";
```

This imports Tailwind's generated styles and enables its utility classes.

Import the stylesheet from your application entry point:

```javascript
import "./index.css";
```

For example, in `src/main.jsx`:

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

# 🗁 Use Tailwind Utility Classes

You can now apply Tailwind classes directly to JSX elements.

Example:

```jsx
function App() {
  return (
    <main className="min-h-screen bg-gray-100 p-8">
      <div className="mx-auto max-w-3xl rounded-xl bg-white p-8 shadow-lg">
        <h1 className="text-3xl font-bold text-gray-900">
          Tailwind CSS Setup
        </h1>

        <p className="mt-4 text-gray-600">
          Tailwind CSS is ready to use in this project.
        </p>

        <button className="mt-6 rounded-lg bg-blue-600 px-5 py-3 font-medium text-white hover:bg-blue-700">
          Get Started
        </button>
      </div>
    </main>
  );
}

export default App;
```

# 🗁 Start the Development Server

Run the Vite development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal, usually:

```text
http://localhost:5173
```

Tailwind classes should now be applied to your application.

# 🗁 Configure a Custom Theme

Tailwind CSS v4 supports theme customization through CSS-first configuration.

For example, define custom colors and fonts in `src/index.css`:

```css
@import "tailwindcss";

@theme {
  --color-brand: #2563eb;
  --color-brand-dark: #1e40af;

  --font-display: "Inter", sans-serif;

  --breakpoint-3xl: 120rem;
}
```

Use the generated utility classes:

```jsx
function BrandButton() {
  return (
    <button className="bg-brand font-display rounded-lg px-5 py-3 text-white hover:bg-brand-dark">
      Continue
    </button>
  );
}

export default BrandButton;
```

The `@theme` directive defines design tokens that Tailwind uses to generate corresponding utility classes.

# 🗁 Configure Dark Mode

Tailwind CSS supports dark-mode styling through the `dark:` variant.

By default, the variant follows the user's operating-system preference.

```jsx
function Dashboard() {
  return (
    <div className="min-h-screen bg-white p-8 text-gray-900 dark:bg-gray-950 dark:text-white">
      <h1 className="text-2xl font-bold">
        Dashboard
      </h1>

      <p className="mt-2 text-gray-600 dark:text-gray-300">
        This interface supports dark mode.
      </p>
    </div>
  );
}

export default Dashboard;
```

To use a class-based dark-mode strategy, configure the variant in your CSS:

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));
```

Toggle the `dark` class on an ancestor element, such as the document root:

```javascript
document.documentElement.classList.toggle("dark");
```

# 🗁 Responsive Design

Tailwind uses mobile-first responsive breakpoints.

Common responsive prefixes include:

| Prefix | Minimum width |
|---|---:|
| `sm:` | 40rem |
| `md:` | 48rem |
| `lg:` | 64rem |
| `xl:` | 80rem |
| `2xl:` | 96rem |

Example:

```jsx
function ResponsiveLayout() {
  return (
    <div className="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-3">
      <div className="rounded-lg bg-blue-100 p-6">Card 1</div>
      <div className="rounded-lg bg-green-100 p-6">Card 2</div>
      <div className="rounded-lg bg-purple-100 p-6">Card 3</div>
    </div>
  );
}
```

The layout displays one column on small screens, two columns from the `md` breakpoint, and three columns from the `lg` breakpoint.

# 🗁 Project Structure

A typical React and Vite project using Tailwind CSS v4:

```text
my-frontend-app/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

Important files:

| File | Responsibility |
|---|---|
| `vite.config.js` | Registers the Tailwind Vite plugin |
| `src/index.css` | Imports Tailwind and defines custom styles |
| `src/main.jsx` | Loads the global stylesheet |
| `src/App.jsx` | Contains the application interface |
| `package.json` | Stores project dependencies and scripts |

# 🗁 Build for Production

Generate an optimized production build:

```bash
npm run build
```

Vite processes the application and generates production assets in the `dist/` directory.

Preview the production build locally:

```bash
npm run preview
```

# 🗁 Verify the Installation

Use this checklist to confirm that Tailwind is configured correctly:

* [ ] Tailwind CSS package is installed.
* [ ] The Vite plugin is registered.
* [ ] The main stylesheet imports `tailwindcss`.
* [ ] The stylesheet is imported by the application entry point.
* [ ] Utility classes render correctly.
* [ ] Responsive classes work at different viewport widths.
* [ ] Production build completes successfully.

# 🗁 Troubleshooting

**Tailwind classes are not working**

Check that the Vite plugin is registered and the stylesheet contains:

```css
@import "tailwindcss";
```

Also verify that the stylesheet is imported into the application entry point.

**Custom styles are not generated**

Check the syntax of your `@theme` declarations and ensure that the CSS file is processed by Vite.

**Changes are not reflected**

Restart the development server:

```bash
npm run dev
```

If dependency installation is corrupted, reinstall packages:

```bash
rm -rf node_modules package-lock.json
npm install
```

**Dark mode is not working**

Check whether the application is using the default system-preference strategy or a custom class-based strategy. Ensure that the corresponding configuration is applied.

# 🗁 Tailwind CSS v3 Compatibility

Tailwind CSS v3 uses a different configuration approach.

For an existing v3 project, install the v3 packages:

```bash
npm install -D tailwindcss@3 postcss autoprefixer
npx tailwindcss init -p
```

Configure `tailwind.config.js`:

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

Add the v3 directives to the main CSS file:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

Do not mix the v3 configuration workflow with the v4 Vite-plugin workflow.

# 🗁 Best Practices

* Prefer Tailwind's built-in utility classes before introducing custom CSS.
* Extract repeated interface patterns into reusable components.
* Use responsive prefixes to support different screen sizes.
* Define shared design tokens for consistent colors, fonts, and spacing.
* Use semantic HTML elements when building interfaces.
* Keep component markup readable by avoiding unnecessarily long class lists.
* Use a consistent approach to dark mode across the application.
* Remove unused dependencies and avoid mixing incompatible Tailwind versions.
* Validate the production build before deployment.

# 🗁 Useful References

* [Tailwind CSS Documentation](https://tailwindcss.com/docs)
* [Tailwind CSS Installation](https://tailwindcss.com/docs/installation)
* [Tailwind CSS with Vite](https://tailwindcss.com/docs/installation/using-vite)
* [Tailwind CSS Theme Variables](https://tailwindcss.com/docs/theme)
* [Tailwind CSS Responsive Design](https://tailwindcss.com/docs/responsive-design)
