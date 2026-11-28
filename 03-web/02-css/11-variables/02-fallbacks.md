# CSS Custom Property Fallbacks

CSS custom property fallbacks provide alternative values when a custom property cannot be used successfully.

They are commonly implemented through the `var()` function.

Fallbacks help prevent unexpected styling when:

* A custom property is not defined.
* A custom property contains an invalid value for the consuming CSS property.
* A component is used outside its expected styling context.
* A theme does not define every required variable.
* A reusable component needs default values.

# 🗁 Basic Fallback Syntax

The `var()` function accepts an optional fallback value.

```css
var(--custom-property, fallback-value)
```

Example:

```css
.button {
  background-color: var(--button-color, blue);
}
```

If `--button-color` is unavailable or invalid because it is missing, the browser uses `blue`.

# 🗁 Fallback for Undefined Custom Properties

If a custom property has not been declared, the fallback value is used.

```css
.button {
  background-color: var(--primary-color, #2563eb);
  color: var(--text-color, white);
}
```

No global declaration is required for these properties because fallback values are provided.

This approach is useful for reusable components that may be embedded in different parts of an application.

# 🗁 Fallback with Global Custom Properties

Global custom properties can define the default design values.

```css
:root {
  --primary-color: #2563eb;
  --text-color: #1e293b;
}

.button {
  background-color: var(--primary-color, blue);
  color: var(--text-color, white);
}
```

The fallback values are only used when the corresponding custom properties cannot provide usable values.

In this example, both properties are defined, so the browser uses the global values.

# 🗁 Fallback with Local Custom Properties

Components can define their own defaults.

```css
.card {
  --card-background: white;
  --card-padding: 20px;

  background-color: var(--card-background, #f8fafc);
  padding: var(--card-padding, 16px);
}
```

The local declarations take precedence for the card and its descendants through normal cascade and inheritance rules.

# 🗁 Nested Fallbacks

A fallback can contain another `var()` function.

This allows developers to create multiple levels of fallback values.

```css
:root {
  --default-color: blue;
}

.button {
  color: var(--button-color, var(--default-color, black));
}
```

Resolution:

* If `--button-color` is available, use it.
* Otherwise, use `--default-color`.
* If neither is available, use `black`.

Nested fallbacks are useful when building layered design systems.

# 🗁 Multiple Fallback Values

A fallback can contain multiple CSS tokens.

```css
:root {
  --font-family: Arial, Helvetica, sans-serif;
}

body {
  font-family: var(--font-family, "Segoe UI", sans-serif);
}
```

If `--font-family` is unavailable, the entire fallback sequence is used.

You can also provide complex values:

```css
.card {
  box-shadow: var(
    --card-shadow,
    0 4px 12px rgb(0 0 0 / 10%)
  );
}
```

The fallback is not limited to a single word or token.

# 🗁 Comma Handling in Fallbacks

The first comma in `var()` separates the custom property name from its fallback.

Additional commas belong to the fallback value.

```css
.element {
  font-family: var(
    --custom-font,
    Arial,
    Helvetica,
    sans-serif
  );
}
```

The fallback consists of:

```css
Arial, Helvetica, sans-serif
```

This is a single fallback value containing a font stack.

# 🗁 Fallback for Component-Level Theming

Fallbacks make components more independent from global theme definitions.

```css
.button {
  background-color: var(--button-bg, #2563eb);
  color: var(--button-text, white);
  border-radius: var(--button-radius, 8px);
  padding: var(--button-padding, 12px 20px);
}
```

A component can work with default styling even when no custom theme values are supplied.

A parent component can override its appearance:

```css
.danger-button {
  --button-bg: #dc2626;
  --button-text: white;
}

.success-button {
  --button-bg: #16a34a;
  --button-text: white;
}
```

The same button component can support different visual styles.

# 🗁 Fallbacks in Light and Dark Themes

Fallbacks are useful when implementing themes with CSS custom properties.

```css
:root {
  --background-color: white;
  --text-color: #1e293b;
  --border-color: #e2e8f0;
}

[data-theme="dark"] {
  --background-color: #0f172a;
  --text-color: #f8fafc;
  --border-color: #334155;
}

body {
  background-color: var(--background-color, white);
  color: var(--text-color, black);
}

.card {
  border: 1px solid var(--border-color, gray);
}
```

The fallback values provide additional protection if a variable is missing.

# 🗁 Fallbacks with JavaScript

JavaScript can update custom properties dynamically while CSS fallbacks preserve default styling.

CSS:

```css
.button {
  background-color: var(--button-color, #2563eb);
}
```

JavaScript:

```javascript
const button = document.querySelector(".button");

button.style.setProperty("--button-color", "#16a34a");
```

If the inline custom property is later removed, the browser resolves the value using the remaining cascade. If no usable declaration exists, the fallback is used.

```javascript
button.style.removeProperty("--button-color");
```

# 🗁 Invalid Custom Property Values

An important distinction exists between an undefined custom property and a custom property whose value is invalid for the consuming property.

Consider:

```css
:root {
  --primary-color: 20px;
}

.button {
  background-color: var(--primary-color, blue);
}
```

The custom property exists and contains `20px`, so the fallback `blue` is not selected.

However, `20px` is not a valid `background-color` value.

As a result, the declaration becomes invalid at computed-value time. The browser does not retry the `var()` fallback.

This behavior is important when debugging custom property issues.

# 🗁 The Difference Between var() Fallbacks and Initial Values

A fallback in `var()` is used when the referenced custom property has the guaranteed-invalid value.

```css
.element {
  color: var(--text-color, black);
}
```

If `--text-color` is unavailable, `black` is used.

The CSS-wide keyword `initial` has a different purpose.

```css
.element {
  color: initial;
}
```

This sets `color` to its initial value rather than retrieving a custom property's fallback.

For ordinary unregistered custom properties, the initial value is the guaranteed-invalid value. Therefore:

```css
:root {
  --primary-color: initial;
}

.button {
  background-color: var(--primary-color, blue);
}
```

The fallback `blue` is used.

# 🗁 Fallbacks with @property

Registered custom properties can define their own initial values.

```css
@property --button-color {
  syntax: "<color>";
  inherits: false;
  initial-value: blue;
}

.button {
  background-color: var(--button-color, red);
}
```

Because `--button-color` has an initial value of `blue`, the `var()` fallback `red` is not needed when the property is otherwise unset.

Registered custom properties also validate values against their declared syntax.

This provides stronger control over reusable design tokens.

# 🗁 Common Mistakes

**Using an invalid fallback syntax**

Incorrect:

```css
.element {
  color: var(--text-color);
}
```

This is valid syntax, but it does not provide a fallback.

Correct:

```css
.element {
  color: var(--text-color, black);
}
```

**Assuming fallback handles every invalid value**

Incorrect assumption:

```css
:root {
  --background-color: 20px;
}

.element {
  background-color: var(--background-color, white);
}
```

The fallback is not used because the custom property exists. Its value is invalid for `background-color`.

**Confusing empty values with missing variables**

An empty custom property is not the same as an undefined custom property.

```css
:root {
  --custom-value: ;
}

.element {
  color: var(--custom-value, red);
}
```

The fallback is not selected merely because the custom property's value is empty. The resulting declaration may become invalid depending on the consuming property.

# 🗁 Best Practices

* Provide fallback values for optional custom properties.
* Use nested fallbacks only when multiple fallback levels are necessary.
* Define global defaults for important design tokens.
* Give reusable components sensible local defaults.
* Keep fallback values consistent with the design system.
* Avoid assuming that `var()` fallback handles invalid values for every CSS property.
* Use `@property` when custom property validation and initial values are required.
* Test components independently from their global theme.
* Avoid excessive fallback nesting because it makes stylesheets harder to understand.

# 🗁 Summary

CSS custom property fallbacks provide alternative values through the `var()` function.

Important concepts include:

* Basic fallback syntax.
* Fallbacks for undefined properties.
* Nested fallback values.
* Multiple-token fallback values.
* Component-level defaults.
* Light and dark theme fallbacks.
* JavaScript integration.
* Invalid custom property behavior.
* Registered custom properties and initial values.

Using fallbacks correctly makes CSS variables more reliable and reusable across large applications.
