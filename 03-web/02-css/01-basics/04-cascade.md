# CSS Cascade

The CSS Cascade is the mechanism browsers use to determine which CSS declarations apply when multiple rules target the same element.

In real-world projects, an HTML element may receive styles from several sources:

* Browser default styles.
* External stylesheets.
* Internal stylesheets.
* Inline styles.
* CSS frameworks and libraries.
* Component-specific styles.
* User-defined styles.

Sometimes these declarations conflict. For example, multiple rules may assign different colors to the same heading.

The cascade resolves these conflicts and determines the final computed styles.

# 🗁 Understanding the Cascade

Consider the following HTML:

```html
<h1 class="title" id="heading">Hello CSS</h1>
```

And the following CSS:

```css
h1 {
  color: blue;
}

.title {
  color: green;
}

#heading {
  color: red;
}
```

All three selectors target the same element and declare a different `color`.

The heading becomes red because the ID selector has greater specificity than the class and element selectors.

However, specificity is only one part of the cascade. The browser considers several factors before comparing selector specificity.

# 🗁 The Main Cascade Factors

The cascade evaluates competing declarations using an ordered set of criteria.

The major factors are:

* Origin and importance.
* Cascade layer precedence.
* Specificity.
* Scoping proximity.
* Source order.

The browser considers these factors in order. A later factor is considered only when the competing declarations are tied on the earlier factors.

**Simplified decision process:**

```text
Competing CSS declarations
          |
          v
Origin and importance
          |
          v
Cascade layer precedence
          |
          v
Selector specificity
          |
          v
Scoping proximity
          |
          v
Source order
          |
          v
Winning declaration
```

This is a simplified overview. CSS also has special rules for animations, transitions, encapsulation contexts, and other cascade details.

# 🗁 Origin and Importance

CSS declarations can originate from different sources.

The three primary origins are:

* **User-agent origin:** Styles supplied by the browser.
* **User origin:** Styles supplied by the user or user-agent configuration.
* **Author origin:** Styles written by website developers.

The `!important` annotation changes the priority of a declaration.

A simplified priority order for ordinary and important declarations is:

| Priority | Declaration type |
| --- | --- |
| Highest | Important user-agent declarations |
| | Important user declarations |
| | Important author declarations |
| | CSS animations |
| | Normal author declarations |
| | Normal user declarations |
| | Normal user-agent declarations |
| Lowest | Browser default fallback |

CSS transitions have a higher cascade priority than the categories shown above while they are active.

This explains why a normal author stylesheet usually overrides browser default styling, while an important user declaration can override an important author declaration.

# 🗁 The `!important` Annotation

The `!important` annotation increases the cascade priority of a declaration.

```css
p {
  color: blue !important;
}

p {
  color: red;
}
```

The paragraph becomes blue because the important declaration takes precedence over the normal declaration.

Even a more specific normal selector cannot override an important declaration in the same origin and relevant cascade context.

```css
p {
  color: blue !important;
}

#content p {
  color: red;
}
```

The paragraph remains blue.

**Important declarations and specificity:**

When two important declarations compete within the same origin and cascade layer, specificity determines the winner after the other relevant cascade criteria are considered.

```css
p {
  color: blue !important;
}

#content p {
  color: red !important;
}
```

The second declaration wins because its selector has greater specificity.

**Best practices:**

* Avoid unnecessary use of `!important`.
* Prefer fixing selector specificity or stylesheet organization.
* Use important declarations deliberately when a genuine priority requirement exists.
* Remember that `!important` does not mean a declaration always wins against every other CSS declaration.

# 🗁 Cascade Layers

Cascade layers allow developers to organize styles into named priority groups.

They are defined using `@layer`.

```css
@layer reset, base, components, utilities;
```

Styles can then be assigned to those layers.

```css
@layer base {
  h1 {
    color: blue;
  }
}

@layer components {
  h1 {
    color: green;
  }
}

@layer utilities {
  h1 {
    color: red;
  }
}
```

For normal declarations, later layers have higher priority than earlier layers.

Therefore, the heading becomes red.

**Layer precedence:**

For normal declarations:

```text
Earlier layer < Later layer < Unlayered styles
```

For important declarations, the order is reversed:

```text
Unlayered important < Later layer important < Earlier layer important
```

Important declarations inside layers take precedence over important declarations outside layers.

This reversal allows foundational layers to protect important rules from being easily overridden.

**Example:**

```css
@layer reset, base, components, utilities;

@layer base {
  h1 {
    color: blue !important;
  }
}

@layer utilities {
  h1 {
    color: red !important;
  }
}
```

The heading becomes blue because important declarations in earlier layers have higher priority.

Cascade layers are especially useful in large applications where styles come from frameworks, component libraries, and application-specific stylesheets.

# 🗁 Specificity

Specificity is the selector-based priority calculation used when competing declarations have the same relevant origin, importance, and cascade layer priority.

Selectors contribute different specificity values.

Specificity is commonly represented using three components:

```text
ID selectors - Class, attribute and pseudo-class selectors - Type and pseudo-element selectors
```

Examples:

| Selector | Specificity |
| --- | --- |
| `*` | `0-0-0` |
| `p` | `0-0-1` |
| `.title` | `0-1-0` |
| `#header` | `1-0-0` |
| `p.title` | `0-1-1` |
| `#header .title` | `1-1-0` |
| `#header p.title` | `1-1-1` |

The universal selector contributes no specificity.

Inline styles are treated separately from the normal selector specificity calculation and have high priority among normal author declarations.

**Example:**

```css
p {
  color: blue;
}

.text {
  color: green;
}

#message {
  color: red;
}
```

```html
<p class="text" id="message">Hello World</p>
```

The text becomes red because `#message` has greater specificity.

Specificity is explained in more detail in the CSS Selectors section.

# 🗁 Scoping Proximity

Scoping proximity is relevant when CSS rules use the `@scope` at-rule.

When competing declarations have equal origin, importance, layer priority, and specificity, the browser considers how close each declaration's scope root is to the target element.

The rule associated with the closest scope root wins.

Example:

```html
<div class="outer">
  <div class="inner">
    <p>Hello CSS</p>
  </div>
</div>
```

```css
@scope (.outer) {
  p {
    color: blue;
  }
}

@scope (.inner) {
  p {
    color: red;
  }
}
```

Both rules have the same specificity and other relevant cascade priorities.

The inner scope is closer to the paragraph, so the paragraph becomes red.

Scoping proximity is considered only after specificity. It does not automatically make a scoped selector more specific.

# 🗁 Source Order

Source order is the final tie-breaker when competing declarations have equal priority across the preceding cascade criteria.

The declaration appearing later in the relevant order wins.

```css
h1 {
  color: blue;
}

h1 {
  color: red;
}
```

The heading becomes red because the second declaration appears later.

Source order also applies across stylesheets.

```html
<link rel="stylesheet" href="first.css">
<link rel="stylesheet" href="second.css">
```

If both stylesheets contain equally prioritized declarations targeting the same element and property, the declaration from `second.css` wins.

Source order does not override higher specificity, importance, or cascade layer precedence.

# 🗁 Inheritance and the Cascade

Inheritance and the cascade are related but different CSS concepts.

Inheritance allows certain properties to pass from a parent element to its descendants.

```css
body {
  color: darkblue;
  font-family: Arial, sans-serif;
}
```

Descendant text generally inherits these values unless another applicable declaration overrides them.

```html
<body>
  <div>
    <p>This paragraph inherits the body color.</p>
  </div>
</body>
```

Not every CSS property is inherited.

For example, `margin`, `padding`, and `border` are not inherited by default.

A property can explicitly request inheritance using the `inherit` keyword.

```css
button {
  color: inherit;
  font-family: inherit;
}
```

The browser first determines which declarations apply to an element through the cascade. If no applicable declaration supplies a value and the property is inherited, the element may receive the inherited value from its parent.

Inheritance is covered in detail in the next topic.

# 🗁 CSS-Wide Keywords

CSS provides special keywords that control how property values are resolved.

| Keyword | Meaning |
| --- | --- |
| `inherit` | Uses the computed value from the parent element |
| `initial` | Uses the property's initial value |
| `unset` | Acts like `inherit` for inherited properties and `initial` for non-inherited properties |
| `revert` | Rolls the value back to the previous cascade origin |
| `revert-layer` | Rolls the value back to a previous cascade layer |

**Examples:**

```css
p {
  color: inherit;
}

h1 {
  color: initial;
}

div {
  font-size: unset;
}

button {
  all: revert;
}
```

The `all` property resets almost all CSS properties on an element to their corresponding CSS-wide keyword behavior.

It does not affect custom properties, `direction`, or `unicode-bidi`.

**Using `revert-layer`:**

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

The secondary button uses the value from the earlier applicable layer rather than the component-layer declaration.

# 🗁 Practical Cascade Example

Consider the following HTML:

```html
<div id="app">
  <p class="message">Understanding CSS Cascade</p>
</div>
```

CSS:

```css
@layer base, components, utilities;

@layer base {
  p {
    color: blue;
    font-size: 16px;
  }
}

@layer components {
  .message {
    color: green;
    font-size: 18px;
  }
}

@layer utilities {
  .message {
    color: red;
  }
}

#app .message {
  font-weight: bold;
}
```

**Final computed styles:**

| Property | Final value | Reason |
| --- | --- | --- |
| `color` | `red` | The utilities layer has higher normal layer priority |
| `font-size` | `18px` | The components layer overrides the base layer |
| `font-weight` | `bold` | The matching author declaration sets this property |

Notice that the unlayered `#app .message` selector has greater specificity than `.message`, but it does not declare `color` or `font-size`. Specificity is evaluated separately for each property being cascaded.

# 🗁 Common Cascade Mistakes

| Mistake | Correct understanding |
| --- | --- |
| Assuming the last CSS rule always wins | Source order is considered only after higher-priority cascade factors |
| Assuming ID selectors always win | Importance, origin, and layer precedence can override specificity |
| Using `!important` everywhere | It creates additional priority conflicts and makes styles harder to maintain |
| Assuming inline styles always win | Important declarations and other higher-priority cascade rules can override normal inline styles |
| Confusing inheritance with specificity | Inheritance supplies values from ancestors; specificity compares matching selectors |
| Assuming unlayered styles always win | Unlayered styles have higher priority for normal declarations, but lower priority for important declarations than layered important styles |

# 🗁 Best Practices

* Organize large stylesheets with cascade layers.
* Keep selector specificity low and predictable.
* Avoid unnecessary ID selectors for styling.
* Use `!important` only when there is a clear reason.
* Keep related component styles together.
* Understand the difference between inheritance and cascade resolution.
* Use browser developer tools to inspect overridden declarations.
* Establish a consistent stylesheet loading and layering strategy.

# 🗁 Key Takeaways

* The cascade determines which CSS declaration wins when multiple declarations compete.
* Origin and importance are considered before specificity.
* Cascade layers establish priority groups for declarations.
* Specificity compares the selectors of competing declarations.
* Scoping proximity matters when scoped rules otherwise tie.
* Source order resolves the remaining ties.
* Inheritance supplies values from parent elements but is not the same as the cascade.
* CSS-wide keywords provide explicit control over value resolution.
