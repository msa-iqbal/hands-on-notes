# CSS Inheritance

CSS inheritance is a mechanism through which certain CSS property values are passed from a parent element to its descendants.

It helps maintain consistent styling across an HTML document without requiring developers to repeat the same declarations on every element.

For example, setting a font family or text color on the `body` element can affect many elements inside it.

# 🗁 Understanding CSS Inheritance

Consider the following HTML:

```html
<body>
  <div>
    <h1>Hello World</h1>
    <p>This is a paragraph.</p>
    <span>This is a span element.</span>
  </div>
</body>
```

CSS:

```css
body {
  color: darkblue;
  font-family: Arial, sans-serif;
}
```

The heading, paragraph, and span generally inherit the `color` and `font-family` values from their ancestors.

The browser does not need separate declarations for each element.

<text color="secondary">Inheritance follows the DOM element hierarchy. A descendant can inherit a value through its parent even when that parent does not explicitly declare the property.</text>

# 🗁 How Inheritance Works

Inheritance follows the parent-child relationship in the DOM tree.

```text
body
 └── div
      ├── h1
      ├── p
      └── span
```

If a property is inherited:

* The parent receives a value through the cascade.
* A child without its own specified value generally inherits the parent's computed value.
* The value can continue passing through multiple generations of descendants.
* A child can override the inherited value by declaring its own value.

Example:

```css
body {
  color: black;
}

div {
  color: blue;
}

p {
  color: red;
}
```

```html
<body>
  <div>
    <h1>Heading</h1>
    <p>Paragraph</p>
  </div>
</body>
```

Result:

| Element | Text color | Reason |
| --- | --- | --- |
| `body` | Black | Direct declaration |
| `div` | Blue | Direct declaration |
| `h1` | Blue | Inherits from `div` |
| `p` | Red | Direct declaration |

A direct declaration on an element takes precedence over an inherited value.

# 🗁 Inherited CSS Properties

Many text-related CSS properties are inherited by default.

Common inherited properties include:

| Property | Purpose |
| --- | --- |
| `color` | Text color |
| `font-family` | Font family |
| `font-size` | Font size |
| `font-style` | Normal, italic, or oblique text |
| `font-weight` | Font thickness |
| `line-height` | Line height |
| `text-align` | Horizontal text alignment |
| `text-indent` | First-line indentation |
| `text-transform` | Text capitalization |
| `visibility` | Element visibility |
| `cursor` | Mouse cursor appearance |
| `letter-spacing` | Spacing between characters |
| `word-spacing` | Spacing between words |
| `white-space` | Handling of whitespace |
| `direction` | Text direction |
| `list-style-type` | List marker type |

The complete inheritance behavior depends on each property's specification.

# 🗁 Non-Inherited CSS Properties

Many layout and box-model properties are not inherited by default.

Common non-inherited properties include:

| Property | Purpose |
| --- | --- |
| `margin` | Outer spacing |
| `padding` | Inner spacing |
| `border` | Element border |
| `width` | Element width |
| `height` | Element height |
| `display` | Display behavior |
| `position` | Positioning method |
| `top` | Top offset |
| `right` | Right offset |
| `bottom` | Bottom offset |
| `left` | Left offset |
| `background-color` | Background color |
| `background-image` | Background image |
| `box-shadow` | Shadow effect |
| `overflow` | Overflow behavior |
| `flex` | Flex item configuration |
| `grid-template-columns` | Grid column definition |

Example:

```css
.parent {
  width: 400px;
  padding: 20px;
  border: 2px solid black;
}

.child {
  /* Does not automatically inherit width, padding, or border */
}
```

The child does not automatically receive the parent's width, padding, or border.

# 🗁 The `inherit` Keyword

The `inherit` keyword explicitly instructs a property to use its parent's computed value.

It can be used with both normally inherited and non-inherited properties.

Example:

```css
.parent {
  color: blue;
  padding: 20px;
}

.child {
  color: inherit;
  padding: inherit;
}
```

HTML:

```html
<div class="parent">
  Parent
  <div class="child">
    Child
  </div>
</div>
```

The child receives:

* The parent's text color.
* The parent's computed padding value.

Without `padding: inherit`, the child would not automatically inherit the parent's padding.

**Important:** `inherit` always refers to the parent element's computed value, not necessarily a value directly declared on that parent.

# 🗁 The `initial` Keyword

The `initial` keyword resets a property to its initial value as defined by CSS.

Example:

```css
.parent {
  color: blue;
}

.child {
  color: initial;
}
```

The child does not inherit blue. Its color becomes the initial value of the `color` property, which is typically black.

Another example:

```css
p {
  font-size: initial;
}
```

This resets `font-size` to its CSS-defined initial value rather than inheriting the parent's font size.

The initial value is not necessarily the same as the browser's default appearance or a user-agent stylesheet declaration.

# 🗁 The `unset` Keyword

The `unset` keyword combines the behavior of `inherit` and `initial`.

Its behavior depends on whether the property is normally inherited.

* For inherited properties, `unset` behaves like `inherit`.
* For non-inherited properties, `unset` behaves like `initial`.

Example:

```css
.parent {
  color: blue;
  padding: 20px;
}

.child {
  color: unset;
  padding: unset;
}
```

Result:

* `color` inherits blue from the parent.
* `padding` resets to its initial value, which is `0`.

# 🗁 The `revert` Keyword

The `revert` keyword rolls a property's value back to the value established by a previous cascade origin.

It is useful when you want to undo author-level styling without necessarily forcing the property's initial value.

Example:

```css
button {
  color: red;
}

button.secondary {
  color: revert;
}
```

For the secondary button, the browser reverts the author-origin declaration and resolves the value using the remaining cascade origins.

The final appearance depends on available user and user-agent styles.

# 🗁 The `revert-layer` Keyword

The `revert-layer` keyword rolls a property's value back to a previous cascade layer or, when appropriate, an earlier cascade origin.

It is especially useful when CSS is organized into cascade layers.

Example:

```css
@layer base, components;

@layer base {
  button {
    color: blue;
  }
}

@layer components {
  button {
    color: red;
  }

  button.secondary {
    color: revert-layer;
  }
}
```

The secondary button uses the applicable value from the earlier layer rather than the component-layer declaration.

# 🗁 Comparing CSS-Wide Keywords

| Keyword | Behavior |
| --- | --- |
| `inherit` | Uses the parent's computed value |
| `initial` | Uses the property's initial value |
| `unset` | Inherits if normally inherited; otherwise uses the initial value |
| `revert` | Rolls back to a previous cascade origin |
| `revert-layer` | Rolls back to a previous cascade layer |

These keywords can be used with most CSS properties.

# 🗁 Inheritance and CSS Custom Properties

CSS custom properties are inherited by default when declared using the standard `--name` syntax.

Example:

```css
:root {
  --primary-color: royalblue;
  --text-color: #222;
}

.card {
  color: var(--text-color);
  border-color: var(--primary-color);
}
```

Descendants of `:root` can access these custom properties through `var()`.

A child can override an inherited custom property:

```css
.parent {
  --theme-color: blue;
}

.child {
  --theme-color: green;
  color: var(--theme-color);
}
```

The child uses green, while other descendants without their own declaration can inherit the value from their nearest ancestor that defines it.

# 🗁 Controlling Custom Property Inheritance with `@property`

The CSS `@property` at-rule allows developers to register custom properties with additional metadata, including whether they inherit.

Example:

```css
@property --theme-color {
  syntax: "<color>";
  inherits: false;
  initial-value: blue;
}

.parent {
  --theme-color: green;
}

.child {
  color: var(--theme-color);
}
```

Because `inherits` is set to `false`, the child does not inherit the parent's custom property value. It uses the registered initial value unless it has its own applicable declaration.

This feature is useful when creating predictable component-level custom properties.

# 🗁 The `all` Property

The `all` property provides a shorthand for resetting almost all CSS properties on an element to a selected CSS-wide keyword.

Example:

```css
.component {
  all: initial;
}
```

Other valid values include:

```css
.component {
  all: inherit;
}

.component {
  all: unset;
}

.component {
  all: revert;
}

.component {
  all: revert-layer;
}
```

The `all` property does not affect:

* Custom properties.
* `direction`.
* `unicode-bidi`.

Use it carefully because it can reset many styles that a component depends on, including typography and layout-related properties.

# 🗁 Practical Example: Global Typography

Inheritance is especially useful for defining consistent typography across an application.

```css
body {
  font-family: Arial, sans-serif;
  font-size: 16px;
  line-height: 1.6;
  color: #333;
}

h1,
h2,
h3 {
  font-family: Georgia, serif;
  color: #111;
}

button {
  font: inherit;
  color: inherit;
}
```

In this example:

* Most text elements inherit the body's font family, size, line height, and color.
* Headings override the inherited font family and color.
* Buttons explicitly inherit the font shorthand and text color.

The `font` shorthand resets several font-related properties before applying its specified values. Using `font: inherit` is a convenient way to make form controls follow the surrounding typography.

# 🗁 Common Inheritance Mistakes

| Mistake | Correct understanding |
| --- | --- |
| Assuming every property is inherited | Each CSS property defines whether it inherits by default |
| Assuming children inherit their parent's width | Width is not inherited by default |
| Confusing `inherit` with `initial` | `inherit` uses the parent's value; `initial` uses the property's initial value |
| Assuming `unset` always means inheritance | It depends on the property's inheritance behavior |
| Assuming inherited values override direct declarations | Direct declarations on the child take precedence over inherited values |
| Assuming custom properties never inherit | Standard custom properties inherit by default unless registered otherwise |

# 🗁 Best Practices

* Define global typography and text colors on `body` or suitable parent elements.
* Use inheritance to reduce repetitive declarations.
* Avoid relying on inheritance for layout properties that are not inherited by default.
* Use `inherit` when a child should explicitly follow its parent's computed value.
* Understand the differences between `initial`, `unset`, `revert`, and `revert-layer`.
* Use CSS custom properties for reusable design values.
* Keep component styles predictable by avoiding unnecessary inheritance overrides.

# 🗁 Key Takeaways

* CSS inheritance passes certain property values from parents to descendants.
* Text-related properties are commonly inherited.
* Layout and box-model properties are generally not inherited by default.
* A child can override an inherited value with its own declaration.
* The `inherit` keyword explicitly requests the parent's computed value.
* `initial` resets a property to its initial value.
* `unset` behaves like `inherit` or `initial`, depending on the property.
* CSS custom properties inherit by default unless registered otherwise.
* Inheritance reduces duplicated CSS and helps maintain consistent styling.
