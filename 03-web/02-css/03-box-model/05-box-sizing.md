# CSS Box Sizing

The CSS `box-sizing` property controls how the browser calculates an element's total width and height.

It determines whether padding and borders are included within the dimensions specified by the `width` and `height` properties.

CSS provides two primary box-sizing models:

* `content-box`
* `border-box`

Understanding these models is essential for creating predictable layouts and avoiding unexpected element dimensions.

# 🗁 Understanding the CSS Box Model

Every HTML element is represented as a rectangular box consisting of four areas:

* Content: The area containing text, images, or other content.
* Padding: The space between the content and border.
* Border: The boundary surrounding the padding and content.
* Margin: The external space surrounding the border.

The total dimensions of an element depend on how these areas are calculated.

```mermaid
flowchart TD
    A["CSS Box Model"] --> B["Margin"]
    B --> C["Border"]
    C --> D["Padding"]
    D --> E["Content"]

    E --> F["Text, Images, or Other Elements"]

    B --> G["Outer Space"]
    C --> H["Border Around Element"]
    D --> I["Inner Space"]
    E --> J["Actual Content Area"]
```

# 🗁 The content-box Model

`content-box` is the default value of the CSS `box-sizing` property.

With this model, the declared `width` and `height` apply only to the content area.

Padding and borders are added outside those dimensions.

**Example**

```css
.box {
  box-sizing: content-box;
  width: 300px;
  height: 200px;
  padding: 20px;
  border: 5px solid black;
}
```

**Total width calculation**

```text
Content width:  300px
Left padding:    20px
Right padding:   20px
Left border:      5px
Right border:     5px
----------------------
Total width:    350px
```

**Total height calculation**

```text
Content height: 200px
Top padding:     20px
Bottom padding:  20px
Top border:       5px
Bottom border:    5px
----------------------
Total height:   250px
```

The element's final border-box dimensions are `350px × 250px`.

Margin is not included in these dimensions.

# 🗁 The border-box Model

`border-box` changes the dimension calculation.

With this model, the declared `width` and `height` include:

* Content
* Padding
* Border

Padding and borders are calculated inside the specified dimensions.

**Example**

```css
.box {
  box-sizing: border-box;
  width: 300px;
  height: 200px;
  padding: 20px;
  border: 5px solid black;
}
```

**Total dimensions**

```text
Declared width:  300px
Declared height: 200px

Total width:     300px
Total height:    200px
```

The content area becomes smaller to accommodate the padding and borders.

**Content width calculation**

```text
Total width:    300px
Left padding:   -20px
Right padding:  -20px
Left border:     -5px
Right border:    -5px
---------------------
Content width: 250px
```

**Content height calculation**

```text
Total height:   200px
Top padding:    -20px
Bottom padding: -20px
Top border:      -5px
Bottom border:   -5px
---------------------
Content height: 150px
```

The final border-box dimensions remain `300px × 200px`.

# 🗁 Comparing content-box and border-box

| Feature | `content-box` | `border-box` |
| --- | --- | --- |
| Default value | Yes | No |
| Declared width includes content | Yes | Yes |
| Declared width includes padding | No | Yes |
| Declared width includes border | No | Yes |
| Padding increases total dimensions | Yes | No |
| Border increases total dimensions | Yes | No |
| Predictable fixed dimensions | Requires calculation | Easier to manage |

# 🗁 Setting box-sizing Globally

A common CSS practice is to apply `box-sizing: border-box` to every element.

**Universal selector**

```css
* {
  box-sizing: border-box;
}
```

This makes the declared dimensions include padding and borders.

However, pseudo-elements also need to be considered.

**Recommended global reset**

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

This ensures that elements and their pseudo-elements use the same box-sizing model.

# 🗁 Inheriting box-sizing

Another approach is to set `box-sizing` on the root element and allow other elements to inherit it.

**Example**

```css
html {
  box-sizing: border-box;
}

*,
*::before,
*::after {
  box-sizing: inherit;
}
```

This approach makes it easier to override the box-sizing behavior of a specific component or section when necessary.

For example:

```css
.special-container {
  box-sizing: content-box;
}
```

Its descendants continue to inherit from their parent unless they have their own box-sizing declaration.

# 🗁 Box-sizing and Width Calculation

Understanding the relationship between `width` and `box-sizing` helps prevent layout problems.

**Using content-box**

```css
.container {
  width: 100%;
  padding: 20px;
  border: 5px solid black;
}
```

The total width becomes:

```text
100% + 40px + 10px
```

The element can exceed the width of its containing block.

**Using border-box**

```css
.container {
  box-sizing: border-box;
  width: 100%;
  padding: 20px;
  border: 5px solid black;
}
```

The total width remains `100%`.

The content area automatically adjusts to accommodate padding and borders.

# 🗁 Box-sizing with Height

The same calculation rules apply to height.

**content-box**

```css
.card {
  box-sizing: content-box;
  height: 200px;
  padding: 20px;
  border: 5px solid black;
}
```

Total height:

```text
200px + 40px + 10px = 250px
```

**border-box**

```css
.card {
  box-sizing: border-box;
  height: 200px;
  padding: 20px;
  border: 5px solid black;
}
```

Total height remains `200px`.

# 🗁 Box-sizing and Margin

Margin is always outside the border box, regardless of the `box-sizing` value.

**Example**

```css
.box {
  box-sizing: border-box;
  width: 300px;
  padding: 20px;
  border: 5px solid black;
  margin: 15px;
}
```

The border-box width remains `300px`.

However, the horizontal space occupied in normal flow, including both margins, becomes:

```text
Border-box width: 300px
Left margin:       15px
Right margin:      15px
-----------------------
Total space:      330px
```

`box-sizing: border-box` does not include margins in the declared width.

# 🗁 Box-sizing with Flexbox and Grid

The `box-sizing` property also affects elements participating in flexbox and grid layouts.

**Flexbox example**

```css
.flex-container {
  display: flex;
  gap: 20px;
}

.flex-item {
  box-sizing: border-box;
  width: 50%;
  padding: 20px;
  border: 2px solid black;
}
```

The declared width of each flex item includes its padding and borders.

However, flexbox can shrink or grow items according to its sizing rules, so the final rendered width may differ from the declared width.

**Grid example**

```css
.grid-container {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

.grid-item {
  box-sizing: border-box;
  padding: 20px;
  border: 1px solid gray;
}
```

The grid items include padding and borders within their allocated dimensions.

# 🗁 Measuring Element Dimensions with JavaScript

JavaScript provides several ways to inspect element dimensions.

**getBoundingClientRect()**

Returns the element's rendered border-box dimensions, including padding and borders.

```javascript
const element = document.querySelector(".box");

const rect = element.getBoundingClientRect();

console.log(rect.width);
console.log(rect.height);
```

The returned dimensions can include fractional CSS pixels.

**offsetWidth and offsetHeight**

These properties return integer dimensions of the element's border box, including padding, borders, and rendered scrollbars.

```javascript
const element = document.querySelector(".box");

console.log(element.offsetWidth);
console.log(element.offsetHeight);
```

**clientWidth and clientHeight**

These properties return the inner dimensions, including padding but excluding borders and rendered scrollbars.

```javascript
const element = document.querySelector(".box");

console.log(element.clientWidth);
console.log(element.clientHeight);
```

**Comparison**

| JavaScript Property | Includes Content | Includes Padding | Includes Border | Includes Scrollbar |
| --- | --- | --- | --- | --- |
| `getBoundingClientRect()` | Yes | Yes | Yes | No separate scrollbar contribution |
| `offsetWidth` | Yes | Yes | Yes | Yes |
| `offsetHeight` | Yes | Yes | Yes | Yes |
| `clientWidth` | Yes | Yes | No | No |
| `clientHeight` | Yes | Yes | No | No |

`getBoundingClientRect()` reports the rendered rectangle, while the offset and client dimensions are generally integer measurements.

# 🗁 Common Practical Patterns

**Global box-sizing reset**

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

**Responsive container**

```css
.container {
  width: 100%;
  max-width: 1200px;
  padding-inline: 20px;
  margin-inline: auto;
}
```

**Card component**

```css
.card {
  box-sizing: border-box;
  width: 100%;
  max-width: 350px;
  padding: 24px;
  border: 1px solid #ddd;
  border-radius: 10px;
}
```

**Fixed-size button**

```css
.button {
  box-sizing: border-box;
  min-width: 120px;
  padding: 12px 20px;
  border: 2px solid transparent;
}
```

# 🗁 Best Practices

* Prefer `box-sizing: border-box` for predictable component dimensions.
* Apply box-sizing consistently to elements and pseudo-elements.
* Understand that margin remains outside the border box.
* Use a global reset to avoid unexpected width and height calculations.
* Remember that flexbox and grid can apply additional sizing rules.
* Use `getBoundingClientRect()` when you need rendered element dimensions.
* Use `offsetWidth` and `offsetHeight` when integer border-box measurements are sufficient.
* Avoid mixing box-sizing models unnecessarily within the same component system.

# 🗁 Common Mistakes

**Assuming border-box includes margin**

```css
.box {
  box-sizing: border-box;
  width: 300px;
  margin: 20px;
}
```

The border-box width remains `300px`, but margins add external space.

**Forgetting pseudo-elements**

```css
* {
  box-sizing: border-box;
}
```

This does not automatically apply the declaration to pseudo-elements.

Use:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

**Assuming box-sizing changes every layout calculation**

`box-sizing` controls how CSS calculates an element's dimensions. It does not disable flexbox shrinking, grid sizing, min-content constraints, or other layout rules.

**Confusing content-box and border-box**

Under `content-box`, padding and borders increase the total dimensions.

Under `border-box`, padding and borders are included within the declared dimensions.

# 🗁 Summary

The CSS `box-sizing` property determines how an element's width and height are calculated.

Important concepts include:

* `content-box` uses the content area as the declared dimension.
* `border-box` includes padding and borders within the declared dimension.
* Margin remains outside the border box.
* Global box-sizing resets provide consistent dimension calculations.
* JavaScript provides multiple ways to measure rendered element dimensions.

Using `box-sizing: border-box` consistently makes CSS layouts easier to understand, maintain, and control.
