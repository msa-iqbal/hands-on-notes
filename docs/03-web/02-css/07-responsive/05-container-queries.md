# CSS Container Queries

**CSS Container Queries** allow an element to apply styles based on the size or characteristics of its containing element rather than the viewport.

Traditional media queries respond to the viewport dimensions. Container queries respond to the available space inside a particular component's container.

This makes container queries especially useful for reusable components that may appear in different layouts.

For example, a product card might appear:

* In a narrow sidebar.
* In a medium-width content section.
* In a wide desktop layout.

Instead of relying on the viewport width, the card can adapt to the space available in its own container.

# 🗁 Media Queries vs Container Queries

| Media Queries | Container Queries |
| --- | --- |
| Respond to viewport or device characteristics | Respond to a container's characteristics |
| Use `@media` | Use `@container` |
| Useful for page-level layouts | Useful for component-level layouts |
| Depend on the browsing environment | Depend on the containing element |

Example of a media query:

```css
@media (min-width: 48rem) {
  .card {
    display: flex;
  }
}
```

Example of a container query:

```css
@container (min-width: 30rem) {
  .card {
    display: flex;
  }
}
```

# 🗁 Declaring a Query Container

Before using size container queries, an element must establish a containment context.

The `container-type` property defines the type of containment.

```css
.card-container {
  container-type: inline-size;
}
```

Common values:

| Value | Description |
| --- | --- |
| `normal` | Default value; does not establish size query containment |
| `inline-size` | Enables queries against the container's inline size |
| `size` | Enables queries against both inline and block dimensions |

For most component-responsive layouts, `inline-size` is the preferred choice.

# 🗁 Basic Container Query Syntax

The `@container` rule applies styles when a container satisfies a specified condition.

```css
.card-container {
  container-type: inline-size;
}

@container (min-width: 30rem) {
  .card {
    display: flex;
    align-items: center;
    gap: 1.5rem;
  }
}
```

When the container's inline size reaches `30rem`, the card changes to a horizontal layout.

# 🗁 Named Containers

When a page contains multiple query containers, naming them makes it possible to target a specific container.

Use the `container-name` property or the `container` shorthand.

```css
.sidebar {
  container-name: sidebar;
  container-type: inline-size;
}
```

Then reference the container by name:

```css
@container sidebar (min-width: 20rem) {
  .widget {
    grid-template-columns: 1fr 1fr;
  }
}
```

The shorthand can define both the name and type:

```css
.sidebar {
  container: sidebar / inline-size;
}
```

# 🗁 Container Query Conditions

Container queries support several size-related conditions.

**Minimum width**

```css
@container (min-width: 30rem) {
  .card {
    padding: 2rem;
  }
}
```

**Maximum width**

```css
@container (max-width: 25rem) {
  .card {
    padding: 0.75rem;
  }
}
```

**Width range**

```css
@container (width >= 30rem) and (width < 50rem) {
  .card {
    gap: 1.5rem;
  }
}
```

**Height condition**

Height queries require a container that establishes size containment in the block dimension, such as `container-type: size`.

```css
.panel {
  container-type: size;
}

@container (height >= 20rem) {
  .panel-content {
    overflow: auto;
  }
}
```

# 🗁 Container Query Units

CSS provides special units that are relative to the size of a query container.

| Unit | Meaning |
| --- | --- |
| `cqw` | 1% of the query container's width |
| `cqh` | 1% of the query container's height |
| `cqi` | 1% of the query container's inline size |
| `cqb` | 1% of the query container's block size |
| `cqmin` | Smaller of `cqi` and `cqb` |
| `cqmax` | Larger of `cqi` and `cqb` |

Example:

```css
.card-container {
  container-type: inline-size;
}

.card-title {
  font-size: clamp(1.25rem, 5cqi, 2.5rem);
}
```

The title scales according to the container's inline size.

If no eligible query container exists, container query units use the small viewport dimension corresponding to the unit.

# 🗁 Style Queries

Container style queries allow CSS to apply styles based on the computed style of a query container.

A common use case is responding to a custom property.

```css
.card-container {
  --theme: light;
  container-type: inline-size;
}

@container style(--theme: light) {
  .card {
    background: white;
    color: #222;
  }
}
```

A style query can also be used with a named container:

```css
.theme-container {
  container-name: theme;
  --theme: dark;
}

@container theme style(--theme: dark) {
  .card {
    background: #222;
    color: white;
  }
}
```

Style queries are useful for component theming and design-system patterns.

# 🗁 Practical Example

A responsive product card that adapts to its own container:

```html
<div class="product-container">
  <article class="product-card">
    <img src="product.jpg" alt="Product image">

    <div class="product-content">
      <h2>Wireless Headphones</h2>
      <p>Comfortable headphones with high-quality sound.</p>
      <button>View Product</button>
    </div>
  </article>
</div>
```

```css
.product-container {
  container: product / inline-size;
}

.product-card {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
  padding: 1rem;
  border: 1px solid #ddd;
  border-radius: 0.75rem;
}

.product-card img {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}

.product-content h2 {
  font-size: 1.25rem;
}

@container product (min-width: 35rem) {
  .product-card {
    grid-template-columns: 40% 1fr;
    align-items: center;
    padding: 1.5rem;
  }

  .product-content h2 {
    font-size: 1.75rem;
  }
}
```

The card changes its layout when its own container reaches `35rem`, regardless of the overall viewport width.

# 🗁 Nested Container Queries

Container queries can be nested to create component layouts with multiple levels of adaptation.

```css
.page-container {
  container: page / inline-size;
}

.card-container {
  container: card / inline-size;
}

@container page (min-width: 60rem) {
  .layout {
    grid-template-columns: 2fr 1fr;
  }
}

@container card (min-width: 30rem) {
  .card {
    display: flex;
    align-items: center;
  }
}
```

Each named query targets its corresponding eligible container.

# 🗁 Container Query Limitations

* A size query requires an appropriate containment context.
* A size container generally cannot use its own queried size to style itself; queries are intended to style descendants.
* `container-type: inline-size` introduces inline-size containment, which can affect intrinsic sizing behavior.
* Container queries do not completely replace media queries.
* A container query can only target an eligible ancestor container.
* Container query units require an appropriate query container to resolve as intended.

# 🗁 Best Practices

* Use container queries for reusable, independently responsive components.
* Prefer `container-type: inline-size` when querying component width.
* Give containers meaningful names when multiple containers exist.
* Keep page-level responsiveness in media queries.
* Use container query units for fluid component sizing.
* Avoid unnecessary containment contexts.
* Test components in narrow and wide parent layouts.
* Combine container queries with CSS Grid, Flexbox, and fluid sizing.

# 🗁 Summary

CSS Container Queries allow components to adapt to their own available space instead of depending exclusively on the viewport.

Important concepts include:

* `container-type` establishes a query container.
* `container-name` identifies a specific container.
* `@container` applies conditional styles.
* `cqi`, `cqw`, and related units provide container-relative sizing.
* Style queries enable conditional styling based on container styles.

Container queries make responsive components more reusable, modular, and independent of page layout.
