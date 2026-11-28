# Theming

Theming is the practice of defining and managing the visual appearance of an application through a collection of configurable design values.

A theme typically controls:

* Colors.
* Typography.
* Backgrounds.
* Borders.
* Shadows.
* Spacing.
* Border radius.
* Component appearance.
* Interactive states.

A well-designed theming system allows an application to support multiple visual styles without rewriting component styles.

Common examples include:

* Light and dark themes.
* Brand-specific themes.
* Customer-specific themes.
* Seasonal themes.
* Accessibility-focused themes.
* User-customizable appearance.

Theming is an important part of scalable frontend architecture because it separates visual configuration from component implementation.

# 🗁 What Is a Theme?

A theme is a collection of design values that determine how an application looks.

For example, a light theme might use:

```css
:root {
  --color-background: #ffffff;
  --color-surface: #f8fafc;
  --color-text: #0f172a;
  --color-border: #e2e8f0;
  --color-primary: #2563eb;
}
```

A dark theme might use:

```css
[data-theme="dark"] {
  --color-background: #0f172a;
  --color-surface: #1e293b;
  --color-text: #f8fafc;
  --color-border: #334155;
  --color-primary: #60a5fa;
}
```

The component styles remain unchanged.

```css
.card {
  background-color: var(--color-surface);
  color: var(--color-text);
  border: 1px solid var(--color-border);
}
```

Changing the active theme changes the values consumed by the components.

# 🗁 Why Theming Matters

Theming provides several architectural and user-experience benefits.

**Visual consistency**

Components use the same design values throughout the application.

**Maintainability**

Visual changes can be made centrally rather than updating individual components.

**User customization**

Users can select an appearance that suits their preferences.

**Brand flexibility**

A product can support multiple brands or customer-specific appearances.

**Accessibility**

Themes can provide better contrast and alternative visual configurations.

**Scalability**

New components can consume existing theme values instead of introducing unrelated styling decisions.

# 🗁 Types of Themes

A frontend application can support different types of themes.

| Theme type | Purpose |
| --- | --- |
| Light theme | Bright backgrounds and dark text |
| Dark theme | Dark backgrounds and light text |
| System theme | Follows operating system preference |
| Brand theme | Applies a particular brand identity |
| Customer theme | Supports tenant-specific customization |
| High-contrast theme | Improves visual distinction |
| Custom theme | Allows user-defined appearance |

A project may support several of these simultaneously.

# 🗁 Theme Architecture

A maintainable theming system separates theme values from component styles.

A typical architecture looks like this:

```text
Theme System
    |
    +-- Design Tokens
    |      |
    |      +-- Colors
    |      +-- Typography
    |      +-- Spacing
    |      +-- Borders
    |      +-- Shadows
    |
    +-- Theme Definitions
    |      |
    |      +-- Light
    |      +-- Dark
    |      +-- Brand
    |
    +-- Theme Selection
    |      |
    |      +-- User Preference
    |      +-- System Preference
    |
    +-- Theme Provider
           |
           +-- Application Components
```

The design tokens define available values.

Theme definitions provide values for each appearance.

Theme selection determines which theme is active.

Components consume the resulting values.

# 🗁 CSS Custom Properties for Theming

CSS custom properties are one of the simplest and most effective ways to implement theming.

Define the default theme:

```css
:root {
  color-scheme: light;

  --color-background: #ffffff;
  --color-surface: #f8fafc;
  --color-text: #0f172a;
  --color-text-muted: #64748b;
  --color-border: #e2e8f0;
  --color-primary: #2563eb;
}
```

Define the dark theme:

```css
[data-theme="dark"] {
  color-scheme: dark;

  --color-background: #0f172a;
  --color-surface: #1e293b;
  --color-text: #f8fafc;
  --color-text-muted: #94a3b8;
  --color-border: #334155;
  --color-primary: #60a5fa;
}
```

Consume the variables:

```css
body {
  background-color: var(--color-background);
  color: var(--color-text);
}

.card {
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
}

.button {
  background-color: var(--color-primary);
  color: white;
}
```

The same CSS rules work with both themes.

# 🗁 Theme Selection with HTML Attributes

An application can activate a theme by changing an HTML attribute.

Example:

```html
<html data-theme="light">
```

Switching to dark mode:

```html
<html data-theme="dark">
```

JavaScript can update the attribute:

```javascript
document.documentElement.dataset.theme = "dark";
```

This approach does not require separate stylesheets for every theme.

The browser automatically resolves the CSS custom properties associated with the active attribute.

# 🗁 System Preference Detection

Operating systems and browsers expose the user's preferred color scheme through the `prefers-color-scheme` media feature.

CSS can respond to that preference:

```css
@media (prefers-color-scheme: dark) {
  :root:not([data-theme]) {
    color-scheme: dark;

    --color-background: #0f172a;
    --color-text: #f8fafc;
    --color-surface: #1e293b;
  }
}
```

The `:root:not([data-theme])` selector allows the system preference to apply only when an explicit theme has not been selected.

JavaScript can also detect the preference:

```javascript
const mediaQuery = window.matchMedia(
  "(prefers-color-scheme: dark)"
);

console.log(mediaQuery.matches);
```

The result is `true` when the operating system currently prefers dark mode.

To respond to future changes:

```javascript
mediaQuery.addEventListener("change", (event) => {
  console.log("Dark mode:", event.matches);
});
```

System preference is useful when users select an automatic theme mode.

# 🗁 Light and Dark Theme Implementation

A complete theme system should distinguish between explicit user preferences and system preferences.

A useful preference model is:

```ts
type ThemePreference = "light" | "dark" | "system";
```

The application can resolve the actual theme:

```ts
function resolveTheme(
  preference: ThemePreference,
  systemPrefersDark: boolean
): "light" | "dark" {
  if (preference === "system") {
    return systemPrefersDark ? "dark" : "light";
  }

  return preference;
}
```

Examples:

| Preference | System preference | Active theme |
| --- | --- | --- |
| `light` | Dark | Light |
| `dark` | Light | Dark |
| `system` | Dark | Dark |
| `system` | Light | Light |

This separation prevents application logic from becoming dependent on the operating system's current preference.

# 🗁 Theming with React Context

React Context is useful when theme state must be shared across many components.

A theme provider can manage:

* The selected theme preference.
* The resolved theme.
* Theme switching.
* System preference detection.
* Theme persistence.

Example:

```tsx
import {
  createContext,
  useContext,
  useEffect,
  useState,
  type ReactNode,
} from "react";

type ThemePreference = "light" | "dark" | "system";

type ThemeContextValue = {
  theme: ThemePreference;
  setTheme: (theme: ThemePreference) => void;
};

const ThemeContext = createContext<ThemeContextValue | null>(
  null
);

export function ThemeProvider({
  children,
}: {
  children: ReactNode;
}) {
  const [theme, setTheme] = useState<ThemePreference>("system");

  useEffect(() => {
    const root = document.documentElement;

    const mediaQuery = window.matchMedia(
      "(prefers-color-scheme: dark)"
    );

    function applyTheme() {
      const resolvedTheme =
        theme === "system"
          ? mediaQuery.matches
            ? "dark"
            : "light"
          : theme;

      root.dataset.theme = resolvedTheme;
    }

    applyTheme();

    mediaQuery.addEventListener("change", applyTheme);

    return () => {
      mediaQuery.removeEventListener("change", applyTheme);
    };
  }, [theme]);

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);

  if (!context) {
    throw new Error(
      "useTheme must be used inside ThemeProvider"
    );
  }

  return context;
}
```

The provider owns theme state, while individual components access it through the custom hook.

The effect also responds to operating system theme changes whenever the preference is `system`.

# 🗁 Creating a Theme Switcher

A theme switcher allows users to change their appearance preference.

Example:

```tsx
import { useTheme } from "./ThemeProvider";

export function ThemeSwitcher() {
  const { theme, setTheme } = useTheme();

  return (
    <select
      value={theme}
      onChange={(event) =>
        setTheme(event.target.value as typeof theme)
      }
      aria-label="Color theme"
    >
      <option value="light">Light</option>
      <option value="dark">Dark</option>
      <option value="system">System</option>
    </select>
  );
}
```

This component supports all three preference modes.

For a production application, persist the preference and ensure the initial theme is applied before the page becomes visible.

# 🗁 Persisting Theme Preferences

A theme preference should usually survive page refreshes and browser restarts.

For a simple browser-only application, `localStorage` can store the selected preference.

Example:

```tsx
const [theme, setTheme] = useState<ThemePreference>(() => {
  const savedTheme = localStorage.getItem("theme");

  if (
    savedTheme === "light" ||
    savedTheme === "dark" ||
    savedTheme === "system"
  ) {
    return savedTheme;
  }

  return "system";
});

useEffect(() => {
  localStorage.setItem("theme", theme);
}, [theme]);
```

This example assumes the code runs in a browser.

In server-rendered applications, accessing `localStorage` during server rendering is not possible because it is a browser API.

A framework-specific strategy is needed to initialize the preference safely.

# 🗁 Preventing Theme Flash

A common problem in server-rendered applications is a flash of the wrong theme during initial page loading.

For example:

* The server renders the page using a light theme.
* The browser loads the page.
* JavaScript reads the saved dark preference.
* The page switches to dark mode.

Users may briefly see the wrong appearance.

This is commonly called a flash of unthemed content or flash of incorrect theme.

Possible solutions include:

**Early theme initialization**

Run a small script before the page's visible content is rendered.

**Cookie-based preference**

Store the theme preference in a cookie that the server can read.

**Framework-supported theme integration**

Use a theme library or framework integration that handles initial theme resolution.

**System preference CSS**

Use `prefers-color-scheme` as a fallback when no explicit preference exists.

The best solution depends on the rendering architecture and persistence requirements.

# 🗁 Theming in Next.js

Next.js applications require special consideration because Server Components and Client Components have different execution environments.

A theme provider that uses React state, browser APIs, or event listeners must run in a Client Component.

Example:

```tsx
// app/providers.tsx

"use client";

import { ThemeProvider } from "./ThemeProvider";

export function Providers({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <ThemeProvider>
      {children}
    </ThemeProvider>
  );
}
```

Use the provider in the root layout:

```tsx
// app/layout.tsx

import { Providers } from "./providers";
import "./globals.css";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body>
        <Providers>
          {children}
        </Providers>
      </body>
    </html>
  );
}
```

`"use client"` establishes the client module boundary for the provider.

The root layout can remain a Server Component while rendering the client provider.

`suppressHydrationWarning` is sometimes appropriate when an early theme initialization script changes the root HTML attribute before hydration. It should not be used as a general solution for unrelated hydration mismatches.

For production applications, use a reliable initial theme strategy to avoid visual flashing and inconsistent server/client rendering.

# 🗁 Multi-Brand Theming

Some applications need to support different brands using the same component system.

For example, a SaaS platform may support multiple customer organizations.

Each organization can provide its own theme values.

Example:

```css
:root {
  --color-primary: #2563eb;
  --color-background: #ffffff;
  --color-text: #0f172a;
}

[data-brand="company-a"] {
  --color-primary: #7c3aed;
}

[data-brand="company-b"] {
  --color-primary: #059669;
}

[data-brand="company-c"] {
  --color-primary: #ea580c;
}
```

Components consume the shared token names:

```css
.button {
  background-color: var(--color-primary);
  color: white;
}
```

The brand attribute determines the actual color.

This architecture allows multiple brands to share the same component implementation.

For tenant-based applications, theme configuration should be validated and controlled by the application rather than accepting arbitrary untrusted CSS.

# 🗁 Component-Level Theming

Sometimes a component needs a different visual appearance without changing the global theme.

CSS custom properties can be scoped to that component.

Example:

```css
.card {
  --card-background: white;
  --card-text: #0f172a;

  background: var(--card-background);
  color: var(--card-text);
}

.card--featured {
  --card-background: #eff6ff;
  --card-text: #1e3a8a;
}
```

Usage:

```html
<div class="card">
  Standard card
</div>

<div class="card card--featured">
  Featured card
</div>
```

This is useful for reusable components that support multiple appearances.

# 🗁 Theming with Tailwind CSS v4

Tailwind CSS v4 supports theme variables through `@theme`.

Example:

```css
@import "tailwindcss";

@theme {
  --color-primary: #2563eb;
  --color-surface: #ffffff;
  --color-text: #0f172a;
}
```

For class-based dark mode:

```css
@custom-variant dark (&:where(.dark, .dark *));
```

Define dark theme variables:

```css
.dark {
  --color-primary: #60a5fa;
  --color-surface: #1e293b;
  --color-text: #f8fafc;
}
```

Use utilities in markup:

```html
<div class="bg-surface text-text">
  <button class="bg-primary text-white">
    Save
  </button>
</div>
```

The CSS custom properties change when the `dark` class is applied.

For more complex theme systems, keep theme values in semantic CSS variables and use Tailwind utilities to consume them.

# 🗁 Theming with CSS-in-JS

CSS-in-JS libraries can also provide theme management.

For example, styled-components supports `ThemeProvider`.

```tsx
import styled, {
  ThemeProvider,
} from "styled-components";

const lightTheme = {
  colors: {
    background: "#ffffff",
    text: "#0f172a",
    primary: "#2563eb",
  },
};

const darkTheme = {
  colors: {
    background: "#0f172a",
    text: "#f8fafc",
    primary: "#60a5fa",
  },
};

const Card = styled.div`
  background: ${({ theme }) => theme.colors.background};
  color: ${({ theme }) => theme.colors.text};
  padding: 24px;
`;

export function App() {
  return (
    <ThemeProvider theme={darkTheme}>
      <Card>
        Themed content
      </Card>
    </ThemeProvider>
  );
}
```

The theme object is provided through React context and consumed by styled components.

The same architectural idea can be implemented with other CSS-in-JS libraries.

# 🗁 Accessibility Considerations

A theme system should preserve usability across all supported appearances.

Important considerations include:

**Color contrast**

Text and interactive elements must maintain sufficient contrast against their backgrounds.

**Focus visibility**

Keyboard focus indicators should remain visible in every theme.

**Semantic meaning**

Do not communicate success, errors, or warnings using color alone.

**User preferences**

Allow users to select an appropriate appearance when possible.

**System preferences**

Respect the operating system's color scheme when the user chooses automatic mode.

**Motion preferences**

Consider `prefers-reduced-motion` when implementing theme transitions or other animated visual changes.

Example:

```css
.theme-transition {
  transition:
    background-color 200ms ease,
    color 200ms ease;
}

@media (prefers-reduced-motion: reduce) {
  .theme-transition {
    transition: none;
  }
}
```

# 🗁 Common Theming Mistakes

**Hardcoding colors in components**

Hardcoded colors make global theme changes difficult.

Use semantic tokens instead.

**Mixing theme state with component state**

Theme selection is generally application-level state.

Keep it separate from unrelated component behavior.

**Ignoring server rendering**

Browser-only theme initialization can produce hydration problems or visual flashing.

Plan the initial theme strategy carefully.

**Using `localStorage` during server rendering**

Browser storage is unavailable on the server.

Initialize browser-dependent preferences in an appropriate client-side or server-aware workflow.

**Creating separate components for every theme**

A component should generally consume theme values rather than duplicate its implementation for each appearance.

**Using `suppressHydrationWarning` indiscriminately**

It only suppresses certain hydration warnings on the relevant element. It does not fix incorrect rendering logic.

**Ignoring contrast in dark mode**

A color combination that works in light mode may be difficult to read in dark mode.

Test every supported theme.

# 🗁 Theming Best Practices

* Use semantic design tokens for shared visual values.
* Keep theme definitions separate from component styles.
* Use CSS custom properties for flexible runtime theming.
* Support system preference when appropriate.
* Separate theme preference from resolved theme.
* Persist user preferences when useful.
* Prevent incorrect-theme flashing during initial rendering.
* Keep theme providers focused on theme responsibilities.
* Support accessibility in every theme.
* Avoid duplicating components for different visual themes.
* Use a consistent strategy across React and Next.js applications.
* Validate customer-specific theme values.
* Test theme switching and initial page rendering.

# 🗁 Practical Exercises

**Exercise: Build a Light and Dark Theme**

Create semantic CSS variables for:

* Background.
* Surface.
* Primary text.
* Secondary text.
* Border.
* Primary color.

Implement both light and dark themes.

**Exercise: Build a React Theme Provider**

Create a provider that supports:

* Light.
* Dark.
* System.

Expose the theme state through a custom hook.

**Exercise: Persist Theme Preferences**

Store the user's preference in browser storage.

Ensure that refreshing the page does not reset the selection.

**Exercise: Implement a Theme Switcher**

Create an accessible selector that allows users to switch between all supported theme preferences.

**Exercise: Build a Multi-Brand Interface**

Create three brand themes with different primary colors.

Use the same Button, Card, and Navigation components across all brands.

**Exercise: Integrate Theming into Next.js**

Create a theme provider for the App Router.

Investigate how to initialize the theme before the first visible render and avoid hydration inconsistencies.

# 🗁 Key Takeaways

* Theming controls an application's visual appearance through configurable design values.
* A theme commonly includes colors, typography, spacing, borders, and shadows.
* CSS custom properties provide a flexible foundation for theme switching.
* Semantic design tokens make theme definitions easier to maintain.
* Light, dark, and system themes are common appearance modes.
* React Context can distribute theme state throughout an application.
* User preferences can be persisted using browser storage or cookies.
* Next.js requires careful handling of browser-dependent theme initialization.
* Multi-brand theming allows shared components to support different visual identities.
* Tailwind CSS and CSS-in-JS can both participate in a theming architecture.
* Accessibility and contrast must be considered for every supported theme.

Theming is more than switching between light and dark backgrounds. It is an architectural approach that separates visual configuration from component implementation, making frontend applications adaptable, consistent, and easier to maintain.
