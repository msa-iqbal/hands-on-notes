# CSS Combinators

CSS combinators define relationships between elements in the DOM tree. They allow you to select elements based on their structural relationship with other elements.

Unlike basic selectors, which target elements by their tag name, class, ID, or attributes, combinators let you target elements based on their position within the document structure.

CSS provides four primary combinators:

* Descendant combinator (` `)
* Child combinator (`>`)
* Next-sibling combinator (`+`)
* Subsequent-sibling combinator (`~`)

# 🗁 Descendant Combinator

The descendant combinator selects elements that are descendants of another element, regardless of how deeply nested they are.

**Syntax**

```css
ancestor descendant {
  property: value;
}
```

**Example**

```html
<div class="container">
  <p>Direct child paragraph</p>

  <section>
    <p>Nested paragraph</p>
  </section>
</div>

<p>Outside paragraph</p>
```

```css
.container p {
  color: blue;
}
```

Both paragraphs inside `.container` become blue, including the deeply nested paragraph.

The paragraph outside `.container` remains unchanged.

**Key characteristics**

* Selects direct and indirect descendants.
* Can match elements at any nesting depth.
* Uses a space between selectors.

# 🗁 Child Combinator

The child combinator selects elements that are direct children of another element.

**Syntax**

```css
parent > child {
  property: value;
}
```

**Example**

```html
<div class="container">
  <p>Direct child paragraph</p>

  <section>
    <p>Nested paragraph</p>
  </section>
</div>
```

```css
.container > p {
  color: green;
}
```

Only the direct child paragraph becomes green.

The paragraph inside `<section>` is not selected because it is a descendant but not a direct child of `.container`.

**Key characteristics**

* Selects only immediate children.
* Does not match deeper descendants.
* Uses the greater-than (`>`) symbol.

# 🗁 Next-Sibling Combinator

The next-sibling combinator selects an element that immediately follows another element and shares the same parent.

**Syntax**

```css
element + sibling {
  property: value;
}
```

**Example**

```html
<h2>Heading</h2>
<p>First paragraph</p>
<p>Second paragraph</p>
```

```css
h2 + p {
  color: red;
}
```

Only the first paragraph becomes red because it immediately follows the `<h2>` element.

The second paragraph is not selected.

**Key characteristics**

* Selects only the immediately following sibling.
* Both elements must have the same parent.
* Uses the plus (`+`) symbol.
* Intervening elements prevent a match.

# 🗁 Subsequent-Sibling Combinator

The subsequent-sibling combinator selects all matching sibling elements that appear after a specified element under the same parent.

**Syntax**

```css
element ~ sibling {
  property: value;
}
```

**Example**

```html
<h2>Heading</h2>
<p>First paragraph</p>
<div>Some content</div>
<p>Second paragraph</p>
<p>Third paragraph</p>
```

```css
h2 ~ p {
  color: purple;
}
```

All three paragraphs become purple because they appear after the `<h2>` element and share the same parent.

The `<div>` does not prevent subsequent paragraphs from matching.

**Key characteristics**

* Selects all matching following siblings.
* Does not require immediate adjacency.
* Both elements must have the same parent.
* Uses the tilde (`~`) symbol.

# 🗁 Comparing CSS Combinators

| Combinator | Symbol | Relationship | Selection |
| --- | --- | --- | --- |
| Descendant | Space | Any descendant | All matching descendants |
| Child | `>` | Direct child | Immediate children only |
| Next sibling | `+` | Immediate next sibling | One following sibling |
| Subsequent sibling | `~` | Following siblings | All matching following siblings |

# 🗁 Combining Multiple Combinators

You can combine multiple combinators to create more specific selectors.

**Example: Descendant and child combinators**

```html
<div class="container">
  <section>
    <p>Paragraph inside section</p>
  </section>

  <p>Direct paragraph</p>
</div>
```

```css
.container section > p {
  color: blue;
}
```

This selects paragraphs that are direct children of `<section>` elements inside `.container`.

**Example: Child and next-sibling combinators**

```html
<div class="card">
  <h2>Card title</h2>
  <p>Card description</p>
</div>
```

```css
.card > h2 + p {
  color: red;
}
```

This selects a paragraph that immediately follows an `<h2>` and shares the same parent, where that parent is a direct child of `.card`.

# 🗁 Combining Combinators with Other Selectors

Combinators can work with class selectors, ID selectors, attribute selectors, and pseudo-classes.

**Example**

```css
.navigation > li.active a {
  color: white;
}

.form-group input:focus {
  border-color: blue;
}

.card h2 + p {
  margin-top: 0;
}

ul > li:first-child {
  font-weight: bold;
}
```

These selectors demonstrate how structural relationships can be combined with other selector types.

# 🗁 Practical Examples

**Styling nested navigation menus**

```html
<nav class="navigation">
  <ul>
    <li>
      <a href="#">Home</a>

      <ul>
        <li><a href="#">Submenu item</a></li>
      </ul>
    </li>
  </ul>
</nav>
```

```css
.navigation > ul {
  display: flex;
}

.navigation > ul > li {
  list-style: none;
}

.navigation a {
  text-decoration: none;
}
```

**Styling paragraphs following headings**

```css
h2 + p {
  font-size: 1.1rem;
  font-weight: 500;
}
```

**Styling all paragraphs after a heading**

```css
h2 ~ p {
  color: #555;
}
```

**Styling direct form controls**

```css
.form-container > input {
  width: 100%;
  padding: 10px;
}
```

**Styling nested lists**

```css
.menu > li > ul {
  margin-left: 20px;
}
```

# 🗁 Specificity of Combinators

Combinators do not contribute to selector specificity.

Specificity is calculated from the selector components, not their structural relationships.

For example:

```css
.container p {
  color: blue;
}

#main p {
  color: red;
}
```

Specificity:

| Selector | Specificity |
| --- | --- |
| `.container p` | `0-1-1` |
| `#main p` | `1-0-1` |

The second selector has higher specificity because it contains an ID selector.

# 🗁 Best Practices

* Use the child combinator (`>`) when you need to target only direct children.
* Use the descendant combinator when nested elements should also be selected.
* Use the next-sibling combinator (`+`) for styling elements immediately following another element.
* Use the subsequent-sibling combinator (`~`) when all following matching siblings should be selected.
* Avoid unnecessarily deep selector chains.
* Prefer meaningful class names when a structural selector becomes difficult to understand.
* Keep selectors maintainable and avoid excessive specificity.
* Remember that sibling combinators only work between elements sharing the same parent.

# 🗁 Common Mistakes

**Confusing descendants with direct children**

```css
.container p {
  color: blue;
}
```

This selects all descendant paragraphs, not just direct children.

Use the child combinator when only immediate children should match:

```css
.container > p {
  color: blue;
}
```

**Assuming the next-sibling combinator selects multiple elements**

```css
h2 + p {
  color: red;
}
```

This selects only the immediately following paragraph.

Use `~` to select all subsequent matching paragraphs:

```css
h2 ~ p {
  color: red;
}
```

**Forgetting the shared-parent requirement**

```html
<div>
  <h2>Title</h2>
</div>

<p>Paragraph</p>
```

```css
h2 + p {
  color: red;
}
```

The paragraph is not selected because the heading and paragraph do not share the same parent.

# 🗁 Summary

CSS combinators provide a way to select elements based on their relationships in the DOM tree.

* **Descendant (` `):** Selects matching elements anywhere inside another element.
* **Child (`>`):** Selects only direct children.
* **Next sibling (`+`):** Selects the immediately following matching sibling.
* **Subsequent sibling (`~`):** Selects all matching following siblings.

Understanding combinators makes CSS selectors more precise, expressive, and maintainable.
