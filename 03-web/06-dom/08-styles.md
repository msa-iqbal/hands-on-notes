# DOM Styles

JavaScript can dynamically modify the visual appearance of HTML elements through the DOM.

The browser exposes several APIs for working with CSS, including:

* The `style` property for reading and modifying inline CSS declarations.
* The `getComputedStyle()` method for retrieving resolved CSS values.
* The CSS Object Model (CSSOM) for interacting with stylesheets and CSS rules.
* CSS classes for managing reusable styling and component states.

Understanding these APIs helps developers build dynamic interfaces, implement interactive components, and control styles programmatically.

# 🗁 Understanding the style Property

Every HTML element exposes a `style` property that provides access to its inline CSS declarations.

Example:

```html
<div id="box" style="color: red; background-color: yellow;">
  Hello World
</div>
```

JavaScript:

```javascript
const box = document.querySelector("#box");

console.log(box.style.color);
console.log(box.style.backgroundColor);
```

Output:

```text
red
yellow
```

The `style` property returns a `CSSStyleDeclaration` object.

It represents the element's inline styles, not all CSS rules affecting the element.

# 🗁 Setting Inline Styles

You can assign CSS properties directly through the `style` object.

Example:

```javascript
const box = document.querySelector("#box");

box.style.color = "blue";

box.style.backgroundColor = "lightgray";

box.style.padding = "20px";

box.style.border = "1px solid black";
```

The browser updates the element's inline style declarations.

Result:

```html
<div
  id="box"
  style="
    color: blue;
    background-color: lightgray;
    padding: 20px;
    border: 1px solid black;
  "
>
  Hello World
</div>
```

# 🗁 CSS Property Naming in JavaScript

CSS property names generally use kebab-case, while JavaScript style properties use camelCase.

| CSS Property | JavaScript Property |
| --- | --- |
| `background-color` | `backgroundColor` |
| `font-size` | `fontSize` |
| `margin-top` | `marginTop` |
| `padding-left` | `paddingLeft` |
| `border-radius` | `borderRadius` |
| `z-index` | `zIndex` |
| `text-align` | `textAlign` |
| `line-height` | `lineHeight` |
| `box-shadow` | `boxShadow` |
| `max-width` | `maxWidth` |

Example:

```javascript
box.style.fontSize = "24px";

box.style.borderRadius = "8px";

box.style.textAlign = "center";
```

The CSS property `float` is accessed through `style.float`, while some JavaScript environments also expose `cssFloat`.

# 🗁 Setting Multiple Styles with cssText

The `cssText` property allows you to read or replace the complete inline CSS declaration string.

Example:

```javascript
box.style.cssText = `
  color: white;
  background-color: black;
  padding: 20px;
  border-radius: 10px;
`;
```

This replaces the element's existing inline declarations.

You can also read them:

```javascript
console.log(box.style.cssText);
```

Use `cssText` carefully because assigning a new value removes previous inline styles that are not included in the replacement.

For individual changes, assigning specific properties is generally safer.

# 🗁 setProperty()

The `setProperty()` method sets an individual CSS declaration.

Syntax:

```javascript
element.style.setProperty(propertyName, value, priority);
```

Example:

```javascript
box.style.setProperty("background-color", "black");

box.style.setProperty("font-size", "24px");

box.style.setProperty("padding", "20px");
```

Unlike direct JavaScript property assignment, `setProperty()` uses the original CSS property naming convention.

**Setting !important**

The optional third argument specifies the declaration priority.

```javascript
box.style.setProperty("color", "red", "important");
```

This creates an inline declaration equivalent to:

```css
color: red !important;
```

The priority argument should generally be `"important"` or an empty string.

# 🗁 getPropertyValue()

The `getPropertyValue()` method retrieves the value of an inline CSS declaration.

Syntax:

```javascript
element.style.getPropertyValue(propertyName);
```

Example:

```javascript
box.style.setProperty("background-color", "blue");

const background = box.style.getPropertyValue("background-color");

console.log(background);
```

Output:

```text
blue
```

It returns an empty string when the requested declaration is not present in the inline style.

It does not retrieve styles defined only in external stylesheets or `<style>` elements.

# 🗁 removeProperty()

The `removeProperty()` method removes an inline CSS declaration.

Syntax:

```javascript
element.style.removeProperty(propertyName);
```

Example:

```javascript
box.style.removeProperty("background-color");
```

You can remove multiple declarations:

```javascript
box.style.removeProperty("color");

box.style.removeProperty("padding");

box.style.removeProperty("border-radius");
```

The removed declaration no longer appears in the element's inline style.

# 🗁 getPropertyPriority()

The `getPropertyPriority()` method retrieves the priority of an inline CSS declaration.

Example:

```javascript
box.style.setProperty("color", "red", "important");

console.log(box.style.getPropertyPriority("color"));
```

Output:

```text
important
```

If the declaration does not use `!important`, the method returns an empty string.

# 🗁 Reading Computed Styles

The `getComputedStyle()` method retrieves the computed CSS values of an element.

Unlike `element.style`, it includes styles originating from stylesheets, inline declarations, inherited values, and browser styles.

Syntax:

```javascript
window.getComputedStyle(element);
```

Example:

HTML:

```html
<div id="box" class="box">
  Hello World
</div>
```

CSS:

```css
.box {
  color: blue;
  background-color: lightgray;
  padding: 20px;
  font-size: 18px;
}
```

JavaScript:

```javascript
const box = document.querySelector("#box");

const styles = window.getComputedStyle(box);

console.log(styles.color);

console.log(styles.backgroundColor);

console.log(styles.fontSize);
```

Output:

```text
rgb(0, 0, 255)
rgb(211, 211, 211)
18px
```

The browser typically returns colors in RGB or RGBA notation, even when the original CSS uses named colors or hexadecimal values.

# 🗁 Inline Styles vs Computed Styles

These APIs serve different purposes.

| Feature | element.style | getComputedStyle() |
| --- | --- | --- |
| Returns | Inline CSS declarations | Computed CSS values |
| Reads external stylesheets | No | Yes |
| Reads internal stylesheets | No | Yes |
| Reads inline styles | Yes | Yes |
| Modifies styles | Yes | No |
| Returns | CSSStyleDeclaration | CSSStyleDeclaration |

Example:

```html
<div id="box" class="box"></div>
```

```css
.box {
  color: red;
}
```

```javascript
const box = document.querySelector("#box");

console.log(box.style.color);

console.log(getComputedStyle(box).color);
```

Output:

```text

rgb(255, 0, 0)
```

The first result is empty because no inline `color` declaration exists.

The second result contains the computed color from the stylesheet.

# 🗁 getComputedStyle() and Pseudo-Elements

The `getComputedStyle()` method can also retrieve computed styles for pseudo-elements.

Example:

CSS:

```css
.card::before {
  content: "New";
  color: red;
}
```

JavaScript:

```javascript
const card = document.querySelector(".card");

const styles = getComputedStyle(card, "::before");

console.log(styles.content);

console.log(styles.color);
```

This is useful when inspecting generated content and styling applied through pseudo-elements.

# 🗁 Reading CSS Custom Properties

CSS custom properties can be accessed using `getPropertyValue()`.

Example:

CSS:

```css
:root {
  --primary-color: #2563eb;
  --spacing: 16px;
}

.card {
  background-color: var(--primary-color);
}
```

JavaScript:

```javascript
const root = document.documentElement;

const styles = getComputedStyle(root);

const primaryColor = styles.getPropertyValue("--primary-color").trim();

const spacing = styles.getPropertyValue("--spacing").trim();

console.log(primaryColor);

console.log(spacing);
```

Output:

```text
#2563eb
16px
```

The `trim()` method removes surrounding whitespace from the returned value.

# 🗁 Modifying CSS Custom Properties

You can dynamically change CSS custom properties through the `style` property.

Example:

```javascript
const root = document.documentElement;

root.style.setProperty("--primary-color", "#16a34a");

root.style.setProperty("--spacing", "24px");
```

The updated values become available to all CSS declarations that reference these variables through inheritance.

You can remove an inline custom property:

```javascript
root.style.removeProperty("--primary-color");
```

The browser can then use another applicable declaration or fallback value.

# 🗁 Working with CSS Classes Instead of Inline Styles

Although JavaScript can modify individual CSS properties, using CSS classes is often a better approach for managing component states.

Example:

HTML:

```html
<button id="theme-button" type="button">
  Change Theme
</button>

<div id="card" class="card">
  Welcome
</div>
```

CSS:

```css
.card {
  padding: 20px;
  color: black;
  background-color: white;
  border: 1px solid #ddd;
}

.card.dark {
  color: white;
  background-color: #222;
  border-color: #444;
}
```

JavaScript:

```javascript
const button = document.querySelector("#theme-button");

const card = document.querySelector("#card");

button.addEventListener("click", () => {
  card.classList.toggle("dark");
});
```

This separates responsibilities:

* CSS defines the appearance.
* JavaScript controls the component state.
* HTML provides the document structure.

For more details about class manipulation, see `07-classes.md`.

# 🗁 Practical Example: Dynamic Theme Switching

HTML:

```html
<button id="theme-toggle" type="button">
  Toggle Theme
</button>

<main class="container">
  <h1>Welcome</h1>

  <p>This page supports light and dark themes.</p>
</main>
```

CSS:

```css
:root {
  --background-color: #ffffff;
  --text-color: #222222;
  --card-background: #f5f5f5;
}

[data-theme="dark"] {
  --background-color: #121212;
  --text-color: #ffffff;
  --card-background: #242424;
}

body {
  color: var(--text-color);
  background-color: var(--background-color);
}

.container {
  padding: 24px;
  background-color: var(--card-background);
}
```

JavaScript:

```javascript
const toggleButton = document.querySelector("#theme-toggle");

const root = document.documentElement;

toggleButton.addEventListener("click", () => {
  const currentTheme = root.getAttribute("data-theme");

  const nextTheme = currentTheme === "dark" ? "light" : "dark";

  root.setAttribute("data-theme", nextTheme);
});
```

The theme is controlled through a custom data attribute, while CSS custom properties define the actual colors.

# 🗁 Working with Element Dimensions

JavaScript provides several properties for reading element dimensions and positions.

Common properties include:

| Property | Description |
| --- | --- |
| `clientWidth` | Inner width, including padding but excluding borders and vertical scrollbar |
| `clientHeight` | Inner height, including padding but excluding borders and horizontal scrollbar |
| `offsetWidth` | Layout width including padding, borders, and rendered scrollbar |
| `offsetHeight` | Layout height including padding, borders, and rendered scrollbar |
| `scrollWidth` | Width of the element's content, including horizontally overflowed content |
| `scrollHeight` | Height of the element's content, including vertically overflowed content |
| `getBoundingClientRect()` | Returns the element's size and position relative to the viewport |

Example:

```javascript
const box = document.querySelector("#box");

console.log(box.clientWidth);

console.log(box.offsetHeight);

console.log(box.scrollHeight);

console.log(box.getBoundingClientRect());
```

These measurements are useful for responsive components, animations, scrolling interfaces, and layout calculations.

# 🗁 getBoundingClientRect()

The `getBoundingClientRect()` method returns a `DOMRect` describing an element's size and position relative to the viewport.

Example:

```javascript
const box = document.querySelector("#box");

const rect = box.getBoundingClientRect();

console.log(rect.width);

console.log(rect.height);

console.log(rect.top);

console.log(rect.left);

console.log(rect.right);

console.log(rect.bottom);
```

The returned rectangle contains:

* `width` and `height`: Element dimensions.
* `top` and `left`: Distance from the viewport's top and left edges.
* `right` and `bottom`: Position of the opposite edges.
* `x` and `y`: Position coordinates.

The values can be fractional and may change when the page scrolls or the layout changes.

# 🗁 CSSOM and Stylesheets

The CSS Object Model (CSSOM) provides JavaScript interfaces for working with CSS stylesheets and CSS rules.

The `document.styleSheets` property exposes the document's associated stylesheets.

Example:

```javascript
console.log(document.styleSheets);
```

You can inspect the stylesheets:

```javascript
for (const stylesheet of document.styleSheets) {
  console.log(stylesheet.href);

  console.log(stylesheet.cssRules);
}
```

The `href` property identifies an external stylesheet URL. It is `null` for inline stylesheets.

Access to `cssRules` can be restricted by the browser's same-origin policy. Reading rules from a cross-origin stylesheet generally requires the appropriate CORS permission.

# 🗁 Accessing CSS Rules

A stylesheet exposes a `cssRules` collection containing its CSS rules when access is permitted.

Example:

HTML:

```html
<style id="main-styles">
  .card {
    color: blue;
    padding: 20px;
  }
</style>
```

JavaScript:

```javascript
const stylesheet = document.querySelector("#main-styles").sheet;

const rules = stylesheet.cssRules;

for (const rule of rules) {
  console.log(rule.cssText);
}
```

Output:

```css
.card { color: blue; padding: 20px; }
```

The CSSOM provides more advanced capabilities than modifying inline styles.

# 🗁 Best Practices

* Prefer CSS classes for reusable component styling and visual states.
* Use `element.style` for small, dynamic inline style changes.
* Use `getComputedStyle()` when you need to inspect the browser's computed CSS values.
* Use `setProperty()` when working with CSS custom properties or CSS property names in kebab-case.
* Use `removeProperty()` to remove individual inline declarations.
* Avoid repeatedly reading layout measurements after changing styles, because this can trigger synchronous layout calculations.
* Batch DOM reads before DOM writes when implementing performance-sensitive interactions.
* Avoid using `cssText` when you only need to modify one property.
* Keep accessibility states synchronized with visual states.
* Avoid modifying stylesheet rules unnecessarily when a class-based solution is sufficient.

# 🗁 Common Mistakes

* Assuming `element.style` includes styles from external stylesheets.
* Using kebab-case property names with direct JavaScript property assignment.
* Forgetting to include units such as `px` when setting dimensional CSS properties.
* Assuming `getComputedStyle()` returns the original CSS source value.
* Replacing all inline styles unintentionally through `cssText`.
* Using inline styles for complex component state management.
* Reading layout dimensions repeatedly after DOM writes.
* Assuming every stylesheet's `cssRules` collection can be accessed across origins.
* Treating `getComputedStyle()` as a method for modifying styles.

# 🗁 Summary

JavaScript provides several APIs for working with CSS through the DOM.

The most important concepts are:

| API | Purpose |
| --- | --- |
| `element.style` | Access inline CSS declarations |
| `style.setProperty()` | Set an inline CSS declaration |
| `style.getPropertyValue()` | Read an inline CSS declaration |
| `style.removeProperty()` | Remove an inline CSS declaration |
| `style.cssText` | Read or replace all inline declarations |
| `getComputedStyle()` | Read computed CSS values |
| `document.styleSheets` | Access document stylesheets |
| `getBoundingClientRect()` | Read element dimensions and viewport position |

For maintainable frontend applications, keep styling in CSS, use JavaScript to control state, and use the DOM styling APIs when direct CSS interaction is necessary.

# 🗁 Further Reading

* [MDN — HTMLElement.style](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/style)
* [MDN — CSSStyleDeclaration](https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleDeclaration)
* [MDN — Window.getComputedStyle()](https://developer.mozilla.org/en-US/docs/Web/API/Window/getComputedStyle)
* [MDN — CSS Object Model (CSSOM)](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Object_Model)
* [MDN — Document.styleSheets](https://developer.mozilla.org/en-US/docs/Web/API/Document/styleSheets)
* [MDN — Element.getBoundingClientRect()](https://developer.mozilla.org/en-US/docs/Web/API/Element/getBoundingClientRect)
* [MDN — CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)
