# CSS Custom Properties

CSS Custom Properties are user-defined CSS values that can be reused throughout a stylesheet.

They are commonly called **CSS Variables** because they allow developers to define values once and reference them in multiple places.

Custom properties help make stylesheets:

* Easier to maintain.
* More consistent.
* Reusable across components.
* Easier to customize.
* Suitable for dynamic theming.
* More scalable in large applications.

# 🗁 Declaring Custom Properties

Custom properties are declared using a name that begins with two hyphens (`--`).

```css
:root {
  --primary-color: #2563eb;
  --secondary-color: #64748b;
  --text-color: #1e293b;
  --border-radius: 8px;
  --spacing: 16px;
}
```

The `:root` pseudo-class represents the document's root element, usually the `html` element.

Defining variables inside `:root` makes them available throughout the document through normal inheritance.

# 🗁 Using Custom Properties

Use the `var()` function to retrieve a custom property's value.

```css
:root {
  --primary-color: #2563eb;
  --text-color: #1e293b;
}

button {
  background-color: var(--primary-color);
  color: white;
}

.heading {
  color: var(--text-color);
}
```

Syntax:

```css
property: var(--custom-property);
```

A custom property cannot be used directly as a CSS property value without `var()`.

# 🗁 Custom Property Naming Convention

Custom property names are case-sensitive.

```css
:root {
  --primary-color: blue;
  --Primary-Color: red;
}

.example {
  color: var(--primary-color);
  background-color: var(--Primary-Color);
}
```

These are two different custom properties.

Recommended naming practices:

* Use descriptive names.
* Use lowercase letters.
* Separate words with hyphens.
* Group related variables using consistent prefixes.
* Avoid ambiguous names.

Example:

```css
:root {
  --color-primary: #2563eb;
  --color-secondary: #64748b;
  --color-success: #16a34a;

  --font-family-base: Arial, sans-serif;
  --font-size-base: 16px;

  --spacing-small: 8px;
  --spacing-medium: 16px;
  --spacing-large: 24px;

  --radius-small: 4px;
  --radius-medium: 8px;
}
```

# 🗁 Global Custom Properties

Global custom properties are commonly declared inside `:root`.

They can be accessed by elements throughout the document unless a more specific declaration overrides them.

```css
:root {
  --primary-color: #2563eb;
  --background-color: #ffffff;
  --text-color: #1e293b;
}

body {
  background-color: var(--background-color);
  color: var(--text-color);
}

button {
  background-color: var(--primary-color);
}
```

Global variables are useful for design tokens and application-wide styling.

# 🗁 Local Custom Properties

Custom properties can also be declared inside individual selectors.

```css
.card {
  --card-background: #f8fafc;
  --card-padding: 20px;

  background-color: var(--card-background);
  padding: var(--card-padding);
}
```

These properties are available to the element and its descendants through inheritance.

They are not automatically available to unrelated elements.

# 🗁 Custom Property Inheritance

Custom properties declared with the standard `--name` syntax inherit by default.

A descendant can use a custom property declared by an ancestor.

```css
.parent {
  --primary-color: blue;
}

.child {
  color: var(--primary-color);
}
```

HTML:

```html
<div class="parent">
  <p class="child">Inherited custom property</p>
</div>
```

The paragraph receives the value `blue`.

A child can override an inherited custom property:

```css
.parent {
  --primary-color: blue;
}

.child {
  --primary-color: red;
  color: var(--primary-color);
}
```

The child uses `red`.

# 🗁 Custom Properties with var()

The `var()` function retrieves a custom property's computed value.

Basic syntax:

```css
var(--property-name)
```

It also supports a fallback value.

```css
.element {
  color: var(--text-color, black);
}
```

If `--text-color` does not provide a usable value, the fallback `black` is used.

Fallback values are particularly useful when a custom property might not be defined in every context.

# 🗁 Custom Properties in Multiple CSS Properties

One custom property can be reused across different CSS properties.

```css
:root {
  --primary-color: #2563eb;
}

.button {
  background-color: var(--primary-color);
  border: 2px solid var(--primary-color);
  color: white;
}

.link {
  color: var(--primary-color);
}

.icon {
  fill: var(--primary-color);
}
```

Changing the variable updates all declarations that reference it.

# 🗁 Custom Properties with Calculations

Custom properties can be combined with CSS mathematical functions.

```css
:root {
  --base-spacing: 8px;
}

.container {
  padding: calc(var(--base-spacing) * 2);
}

.card {
  margin-bottom: calc(var(--base-spacing) * 3);
}
```

You can also use custom properties with `min()`, `max()`, and `clamp()`.

```css
:root {
  --base-size: 16px;
}

.heading {
  font-size: clamp(
    var(--base-size),
    4vw,
    calc(var(--base-size) * 3)
  );
}
```

# 🗁 Custom Properties in Media Queries

Custom properties can be redefined inside media queries.

```css
:root {
  --container-padding: 16px;
  --heading-size: 24px;
}

@media (min-width: 768px) {
  :root {
    --container-padding: 32px;
    --heading-size: 36px;
  }
}

.container {
  padding: var(--container-padding);
}

h1 {
  font-size: var(--heading-size);
}
```

This makes responsive design easier to maintain because component declarations can remain unchanged while the variable values adapt to the viewport.

**Important:** Regular custom properties cannot be used as the values of media-query conditions.

For example, this does not work:

```css
:root {
  --breakpoint: 768px;
}

/* Invalid approach */
@media (min-width: var(--breakpoint)) {
  .container {
    padding: 32px;
  }
}
```

Use literal values in media-query conditions or another appropriate responsive strategy.

# 🗁 Custom Properties with JavaScript

JavaScript can read and modify CSS custom properties.

**Setting a custom property:**

```javascript
document.documentElement.style.setProperty(
  "--primary-color",
  "#16a34a"
);
```

This changes the global primary color.

**Reading a custom property:**

```javascript
const rootStyles = getComputedStyle(document.documentElement);

const primaryColor = rootStyles
  .getPropertyValue("--primary-color")
  .trim();

console.log(primaryColor);
```

**Setting a local custom property:**

```javascript
const card = document.querySelector(".card");

card.style.setProperty("--card-background", "#f1f5f9");
```

**Removing an inline custom property:**

```javascript
document.documentElement.style.removeProperty("--primary-color");
```

After removal, the browser resolves the property using the remaining cascade and inheritance rules.

# 🗁 Custom Properties for Design Tokens

Design tokens are reusable values that represent a design system's visual decisions.

CSS custom properties provide a convenient way to implement them.

```css
:root {
  /* Colors */
  --color-primary: #2563eb;
  --color-secondary: #64748b;
  --color-success: #16a34a;
  --color-danger: #dc2626;

  /* Typography */
  --font-family-base: Arial, sans-serif;
  --font-size-small: 14px;
  --font-size-base: 16px;
  --font-size-large: 24px;

  /* Spacing */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;

  /* Borders */
  --border-width: 1px;
  --border-radius-small: 4px;
  --border-radius-medium: 8px;
  --border-radius-large: 16px;

  /* Shadows */
  --shadow-small: 0 2px 6px rgb(0 0 0 / 10%);
  --shadow-medium: 0 6px 16px rgb(0 0 0 / 12%);
}
```

Components can consume these tokens:

```css
.card {
  padding: var(--space-6);
  border: var(--border-width) solid #e2e8f0;
  border-radius: var(--border-radius-medium);
  box-shadow: var(--shadow-small);
}

.button {
  padding: var(--space-3) var(--space-4);
  background-color: var(--color-primary);
  border-radius: var(--border-radius-small);
  color: white;
}
```

# 🗁 Registering Custom Properties with @property

The `@property` at-rule allows developers to register custom properties with additional information.

You can define:

* The property's syntax.
* Its inheritance behavior.
* Its initial value.

Example:

```css
@property --progress {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 0%;
}

.progress {
  --progress: 0%;

  width: 200px;
  height: 10px;

  background: linear-gradient(
    to right,
    #2563eb var(--progress),
    #e5e7eb var(--progress)
  );

  transition: --progress 0.5s ease;
}

.progress:hover {
  --progress: 100%;
}
```

Unlike ordinary unregistered custom properties, a registered property can have a defined syntax and can support interpolation when its values are compatible.

Common syntax descriptors include:

| Syntax | Meaning |
| --- | --- |
| `"<color>"` | Color value |
| `"<length>"` | Length value |
| `"<percentage>"` | Percentage value |
| `"<number>"` | Numeric value |
| `"<length-percentage>"` | Length or percentage |
| `"*"` | Any valid token sequence |

The `inherits` descriptor controls whether the registered property inherits from its parent.

# 🗁 Custom Properties vs Sass Variables

CSS custom properties and Sass variables both help reuse values, but they work differently.

| Feature | CSS Custom Properties | Sass Variables |
| --- | --- | --- |
| Syntax | `--primary: blue` | `$primary: blue` |
| Usage | `var(--primary)` | `$primary` |
| Processing | Browser runtime | Build time |
| Inheritance | Yes, by default | No CSS inheritance |
| JavaScript access | Yes | Not directly |
| Dynamic updates | Yes | Not after compilation |
| Media-query redefinition | Yes | Compile-time substitution |

CSS custom properties remain in the generated CSS and can be changed at runtime.

Sass variables are replaced during compilation.

# 🗁 Best Practices

* Define application-wide variables inside `:root`.
* Use descriptive and consistent names.
* Organize variables by category.
* Use design tokens for repeated values.
* Use local custom properties for component-specific values.
* Provide fallback values when appropriate.
* Avoid unnecessary duplication.
* Use JavaScript only when runtime changes are needed.
* Use `@property` when typed values or controlled inheritance are useful.
* Keep variable naming consistent across the project.

# 🗁 Summary

CSS Custom Properties provide a native mechanism for defining reusable CSS values.

Important concepts include:

* Declaring properties with the `--` prefix.
* Accessing values through `var()`.
* Global and local custom properties.
* Inheritance and overriding.
* Fallback values.
* Responsive variable definitions.
* JavaScript integration.
* Design tokens.
* Registering properties with `@property`.

They are especially useful for building scalable design systems, reusable components, responsive interfaces, and dynamic themes.
