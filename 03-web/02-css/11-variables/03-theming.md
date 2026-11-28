# CSS Theming

CSS Theming is the practice of changing an application's visual appearance by applying different sets of design values.

A theme typically controls:

* Colors.
* Backgrounds.
* Typography.
* Borders.
* Shadows.
* Spacing.
* Component appearance.

Common theme types include:

* Light theme.
* Dark theme.
* System theme.
* Custom user themes.
* Brand-specific themes.

CSS Custom Properties are commonly used to implement themes because their values can be changed dynamically without rewriting component styles.

# 🗁 Understanding Theme Architecture

A scalable theme architecture separates design tokens from component styles.

**Design tokens** define reusable visual values.

**Themes** assign values to those tokens.

**Components** consume the tokens without needing to know which theme is active.

Example architecture:

```text
Design Tokens
     |
     v
Theme Definitions
     |
     v
CSS Custom Properties
     |
     v
UI Components
```

This separation makes it easier to maintain consistent styling across an application.

# 🗁 Creating a Light Theme

The light theme is commonly used as the default application theme.

```css
:root {
  color-scheme: light;

  /* Backgrounds */
  --color-background: #ffffff;
  --color-surface: #f8fafc;

  /* Text */
  --color-text: #1e293b;
  --color-text-muted: #64748b;

  /* Borders */
  --color-border: #e2e8f0;

  /* Primary */
  --color-primary: #2563eb;
  --color-primary-hover: #1d4ed8;

  /* Shadows */
  --shadow-card: 0 4px 12px rgb(0 0 0 / 8%);
}
```

The `color-scheme` property informs the browser which color schemes the document supports. It can influence native controls, scrollbars, and other browser-provided UI.

# 🗁 Creating a Dark Theme

A dark theme uses darker backgrounds and lighter foreground colors.

```css
[data-theme="dark"] {
  color-scheme: dark;

  /* Backgrounds */
  --color-background: #0f172a;
  --color-surface: #1e293b;

  /* Text */
  --color-text: #f8fafc;
  --color-text-muted: #94a3b8;

  /* Borders */
  --color-border: #334155;

  /* Primary */
  --color-primary: #60a5fa;
  --color-primary-hover: #93c5fd;

  /* Shadows */
  --shadow-card: 0 4px 12px rgb(0 0 0 / 25%);
}
```

The theme is activated by applying `data-theme="dark"` to the root HTML element.

# 🗁 Applying Theme Variables to Components

Components should consume theme variables instead of defining their own unrelated colors.

```css
body {
  background-color: var(--color-background);
  color: var(--color-text);

  transition:
    background-color 0.2s ease,
    color 0.2s ease;
}

.card {
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-card);
}

.button {
  background-color: var(--color-primary);
  color: white;
}

.button:hover {
  background-color: var(--color-primary-hover);
}
```

When the theme changes, components automatically receive the updated values through the cascade and inheritance.

# 🗁 Switching Themes with HTML Attributes

A common approach is to use a data attribute on the root element.

HTML:

```html
<html lang="en" data-theme="light">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Theme Example</title>
  </head>
  <body>
    <main class="container">
      <h1>Theme Example</h1>
      <p>Switch between light and dark themes.</p>

      <button id="theme-toggle">Toggle Theme</button>
    </main>

    <script src="app.js"></script>
  </body>
</html>
```

CSS:

```css
:root {
  color-scheme: light;

  --color-background: #ffffff;
  --color-text: #1e293b;
  --color-surface: #f8fafc;
}

[data-theme="dark"] {
  color-scheme: dark;

  --color-background: #0f172a;
  --color-text: #f8fafc;
  --color-surface: #1e293b;
}

body {
  background-color: var(--color-background);
  color: var(--color-text);
}

.container {
  background-color: var(--color-surface);
  padding: 24px;
}
```

JavaScript:

```javascript
const root = document.documentElement;
const themeToggle = document.querySelector("#theme-toggle");

themeToggle.addEventListener("click", () => {
  const currentTheme = root.dataset.theme;

  root.dataset.theme =
    currentTheme === "dark" ? "light" : "dark";
});
```

The JavaScript changes the root element's theme attribute, and CSS applies the corresponding variables.

# 🗁 Switching Themes with CSS Classes

Themes can also be controlled using CSS classes.

CSS:

```css
:root {
  --background: white;
  --text: #1e293b;
}

.dark-theme {
  --background: #0f172a;
  --text: white;
}

body {
  background-color: var(--background);
  color: var(--text);
}
```

JavaScript:

```javascript
document.body.classList.toggle("dark-theme");
```

Both class-based and data-attribute approaches work. Data attributes are often convenient when the theme is an explicit application state.

# 🗁 Detecting System Theme Preference

The `prefers-color-scheme` media feature detects the user's operating-system or browser color-scheme preference.

```css
:root {
  color-scheme: light;

  --background: white;
  --text: #1e293b;
}

@media (prefers-color-scheme: dark) {
  :root {
    color-scheme: dark;

    --background: #0f172a;
    --text: #f8fafc;
  }
}

body {
  background-color: var(--background);
  color: var(--text);
}
```

When the user prefers a dark color scheme, the dark theme is applied automatically.

# 🗁 Supporting Light, Dark, and System Themes

A production application may support three theme preferences:

* Light: Always use the light theme.
* Dark: Always use the dark theme.
* System: Follow the operating-system preference.

A useful architecture separates the explicit theme preference from the resolved visual theme.

CSS:

```css
:root,
[data-theme="light"] {
  color-scheme: light;

  --background: #ffffff;
  --surface: #f8fafc;
  --text: #1e293b;
  --border: #e2e8f0;
}

[data-theme="dark"] {
  color-scheme: dark;

  --background: #0f172a;
  --surface: #1e293b;
  --text: #f8fafc;
  --border: #334155;
}

@media (prefers-color-scheme: dark) {
  [data-theme="system"] {
    color-scheme: dark;

    --background: #0f172a;
    --surface: #1e293b;
    --text: #f8fafc;
    --border: #334155;
  }
}

@media (prefers-color-scheme: light) {
  [data-theme="system"] {
    color-scheme: light;

    --background: #ffffff;
    --surface: #f8fafc;
    --text: #1e293b;
    --border: #e2e8f0;
  }
}
```

The application can store `light`, `dark`, or `system` in its theme preference.

# 🗁 Implementing Theme Persistence

Users generally expect their theme preference to remain selected after refreshing or reopening the application.

`localStorage` can persist the preference.

JavaScript:

```javascript
const root = document.documentElement;
const themeSelect = document.querySelector("#theme-select");

const savedTheme = localStorage.getItem("theme") || "system";

root.dataset.theme = savedTheme;

themeSelect.value = savedTheme;

themeSelect.addEventListener("change", () => {
  const selectedTheme = themeSelect.value;

  root.dataset.theme = selectedTheme;

  localStorage.setItem("theme", selectedTheme);
});
```

HTML:

```html
<label for="theme-select">Choose Theme:</label>

<select id="theme-select">
  <option value="system">System</option>
  <option value="light">Light</option>
  <option value="dark">Dark</option>
</select>
```

The CSS from the previous section handles the visual appearance.

For production applications, initialize the theme before the page is rendered whenever possible. This helps prevent a flash of the wrong theme during page loading.

# 🗁 Reacting to System Theme Changes

When the selected preference is `system`, the application should respond if the operating-system preference changes.

JavaScript:

```javascript
const root = document.documentElement;

const colorScheme = window.matchMedia(
  "(prefers-color-scheme: dark)"
);

function applyTheme(theme) {
  root.dataset.theme = theme;
}

function handleSystemThemeChange() {
  const selectedTheme = localStorage.getItem("theme") || "system";

  if (selectedTheme === "system") {
    applyTheme("system");
  }
}

colorScheme.addEventListener("change", handleSystemThemeChange);
```

The CSS media queries resolve the actual colors when the system preference changes.

# 🗁 Component-Level Theming

Individual components can define their own theme variables.

```css
.card {
  --card-background: #ffffff;
  --card-text: #1e293b;
  --card-border: #e2e8f0;

  background-color: var(--card-background);
  color: var(--card-text);
  border: 1px solid var(--card-border);
}

[data-theme="dark"] .card {
  --card-background: #1e293b;
  --card-text: #f8fafc;
  --card-border: #334155;
}
```

This is useful when a component needs additional theme-specific values beyond the global design tokens.

# 🗁 Multiple Brand Themes

Theming is not limited to light and dark modes.

Applications can support multiple brand identities using the same component styles.

```css
:root,
[data-brand="blue"] {
  --brand-primary: #2563eb;
  --brand-secondary: #64748b;
}

[data-brand="green"] {
  --brand-primary: #16a34a;
  --brand-secondary: #475569;
}

[data-brand="purple"] {
  --brand-primary: #9333ea;
  --brand-secondary: #6b7280;
}

.button {
  background-color: var(--brand-primary);
}

.badge {
  color: var(--brand-secondary);
}
```

Changing the `data-brand` attribute changes the application's brand colors.

# 🗁 Theme Tokens and Semantic Naming

Semantic tokens describe the purpose of a value rather than its literal appearance.

Prefer:

```css
:root {
  --color-background: #ffffff;
  --color-text-primary: #1e293b;
  --color-text-secondary: #64748b;
  --color-border: #e2e8f0;
  --color-action: #2563eb;
}
```

Avoid relying exclusively on literal color names:

```css
:root {
  --white: #ffffff;
  --black: #000000;
  --blue: #2563eb;
  --gray: #64748b;
}
```

Semantic naming makes themes easier to maintain because components depend on the role of a color rather than its specific value.

# 🗁 Theme Transition Effects

Theme changes can be animated using CSS transitions.

```css
body,
.card,
.button {
  transition:
    background-color 0.2s ease,
    color 0.2s ease,
    border-color 0.2s ease;
}
```

Avoid transitioning every CSS property unnecessarily. Restrict transitions to properties that genuinely improve the visual experience.

You can also disable these transitions for users who prefer reduced motion.

```css
@media (prefers-reduced-motion: reduce) {
  body,
  .card,
  .button {
    transition: none;
  }
}
```

# 🗁 Accessibility Considerations

A well-designed theme should remain accessible.

Important considerations:

* Maintain sufficient text and background contrast.
* Do not communicate information through color alone.
* Preserve visible keyboard focus indicators.
* Use appropriate colors for disabled and interactive states.
* Respect the user's system color-scheme preference.
* Test native form controls in both themes.
* Ensure charts and icons remain understandable.
* Respect reduced-motion preferences.

For example:

```css
.button:focus-visible {
  outline: 3px solid var(--color-primary);
  outline-offset: 3px;
}
```

# 🗁 Best Practices

* Use CSS custom properties as design tokens.
* Separate theme definitions from component styles.
* Prefer semantic variable names.
* Keep light and dark theme tokens consistent.
* Use a root-level data attribute for application themes.
* Support system preferences when appropriate.
* Persist explicit user preferences.
* Initialize the selected theme early to prevent visual flashes.
* Keep theme switching logic separate from component styling.
* Test every component under every supported theme.
* Verify color contrast and keyboard accessibility.

# 🗁 Summary

CSS Theming provides a structured way to change an application's visual appearance.

Important concepts include:

* Light and dark themes.
* CSS custom properties as design tokens.
* Root-level theme attributes.
* Class-based theme switching.
* System color-scheme detection.
* Theme persistence with `localStorage`.
* Dynamic system preference updates.
* Component-level theming.
* Multiple brand themes.
* Semantic token naming.
* Accessibility and transition effects.

Combining CSS custom properties, media queries, and JavaScript makes it possible to build flexible and maintainable theme systems for modern web applications.
