# Flexbox Common Patterns

Flexbox is widely used to build reusable interface layouts and solve common alignment problems.

Instead of manually positioning elements with margins, floats, or absolute positioning, Flexbox provides a consistent layout system.

Common Flexbox patterns include:

* Navigation bars.
* Centered content.
* Sidebar and main content.
* Equal-width columns.
* Responsive card layouts.
* Sticky footer layouts.
* Card layouts with aligned buttons.
* Toolbars.
* Media objects.
* Form layouts.
* Split layouts.

Understanding these patterns helps developers build maintainable and responsive interfaces.

# 🗁 Navigation Bar

A navigation bar commonly contains a logo on one side and navigation links on the other.

**HTML**

```html
<header class="header">
    <a href="#" class="logo">My Website</a>

    <nav class="navigation">
        <a href="#">Home</a>
        <a href="#">About</a>
        <a href="#">Services</a>
        <a href="#">Contact</a>
    </nav>
</header>
```

**CSS**

```css
.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;

    padding: 20px;
    background-color: #222;
}

.logo {
    color: white;
    font-size: 24px;
    font-weight: bold;
    text-decoration: none;
}

.navigation {
    display: flex;
    align-items: center;
    gap: 20px;
}

.navigation a {
    color: white;
    text-decoration: none;
}
```

**How it works**

* `display: flex` creates a flex container.
* `justify-content: space-between` separates the logo and navigation.
* `align-items: center` vertically aligns the children.
* `gap` creates consistent spacing between navigation links.

# 🗁 Centered Content

Centering content horizontally and vertically is one of the most common Flexbox patterns.

**HTML**

```html
<div class="container">
    <div class="content">
        <h2>Welcome</h2>
        <p>Centered content using Flexbox.</p>
    </div>
</div>
```

**CSS**

```css
.container {
    display: flex;
    justify-content: center;
    align-items: center;

    min-height: 100vh;
}

.content {
    padding: 30px;
    text-align: center;
}
```

**How it works**

* `justify-content: center` centers the content along the main axis.
* `align-items: center` centers it along the cross axis.
* `min-height: 100vh` provides at least the viewport height.

This pattern is useful for login screens, empty states, loading indicators, and hero sections.

# 🗁 Sidebar and Main Content

A common application layout contains a fixed-width sidebar and a flexible main content area.

**HTML**

```html
<div class="layout">
    <aside class="sidebar">
        Sidebar Navigation
    </aside>

    <main class="main-content">
        <h1>Main Content</h1>
        <p>Application content goes here.</p>
    </main>
</div>
```

**CSS**

```css
.layout {
    display: flex;
    gap: 20px;
}

.sidebar {
    flex: 0 0 250px;
    padding: 20px;
    background-color: #eee;
}

.main-content {
    flex: 1;
    min-width: 0;
    padding: 20px;
    background-color: #f5f5f5;
}
```

**How it works**

* The sidebar maintains a 250px flex basis.
* `flex: 1` allows the main content to occupy the remaining space.
* `min-width: 0` allows the main content to shrink below its automatic content-based minimum width.
* `gap` creates spacing between the sections.

**Responsive version**

```css
@media (max-width: 768px) {
    .layout {
        flex-direction: column;
    }

    .sidebar {
        flex-basis: auto;
    }
}
```

On smaller screens, the sidebar moves above the main content.

# 🗁 Equal-Width Columns

Flexbox makes it easy to create columns that share available space equally.

**HTML**

```html
<div class="columns">
    <div class="column">Column One</div>
    <div class="column">Column Two</div>
    <div class="column">Column Three</div>
</div>
```

**CSS**

```css
.columns {
    display: flex;
    gap: 20px;
}

.column {
    flex: 1;
    padding: 30px;
    background-color: #e8f0fe;
}
```

All three columns share the available space equally after accounting for the gaps.

**Unequal columns**

```css
.column-one {
    flex: 1;
}

.column-two {
    flex: 2;
}

.column-three {
    flex: 1;
}
```

The second column receives twice the distributable free space of either other column, assuming equal initial flex bases and no size constraints.

# 🗁 Responsive Card Layout

A responsive card layout allows cards to move onto additional rows when horizontal space becomes insufficient.

**HTML**

```html
<div class="card-container">
    <article class="card">
        <h3>Card One</h3>
        <p>Card description goes here.</p>
    </article>

    <article class="card">
        <h3>Card Two</h3>
        <p>Card description goes here.</p>
    </article>

    <article class="card">
        <h3>Card Three</h3>
        <p>Card description goes here.</p>
    </article>

    <article class="card">
        <h3>Card Four</h3>
        <p>Card description goes here.</p>
    </article>
</div>
```

**CSS**

```css
.card-container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.card {
    flex: 1 1 250px;
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 8px;
}
```

**How it works**

* `flex-wrap: wrap` allows cards to move onto additional rows.
* `flex: 1 1 250px` establishes a 250px flex basis and allows cards to grow or shrink.
* `gap` maintains consistent spacing.

The actual number of cards per row depends on the available width and item size constraints.

# 🗁 Sticky Footer Layout

A sticky footer layout keeps the footer at the bottom of the viewport when the page content is short.

The footer is not fixed to the screen. It remains in normal document flow.

**HTML**

```html
<div class="page">
    <header class="header">
        Header
    </header>

    <main class="main-content">
        <h1>Page Content</h1>
        <p>Main content goes here.</p>
    </main>

    <footer class="footer">
        Footer
    </footer>
</div>
```

**CSS**

```css
html,
body {
    min-height: 100%;
}

body {
    margin: 0;
}

.page {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

.header {
    padding: 20px;
    background-color: #222;
    color: white;
}

.main-content {
    flex: 1;
    padding: 20px;
}

.footer {
    padding: 20px;
    background-color: #333;
    color: white;
}
```

**How it works**

* The page becomes a vertical flex container.
* `min-height: 100vh` ensures the page is at least as tall as the viewport.
* `flex: 1` allows the main content to consume the available vertical space.
* The footer naturally moves toward the bottom.

# 🗁 Card with Bottom-Aligned Button

Cards often contain headings, descriptions, and action buttons.

When descriptions have different lengths, the buttons may appear at different vertical positions.

Flexbox solves this by allowing the button to consume the remaining vertical space through an automatic margin.

**HTML**

```html
<article class="card">
    <h3>Professional Plan</h3>

    <p>
        Advanced features for professional users,
        including additional storage and collaboration.
    </p>

    <button>Choose Plan</button>
</article>
```

**CSS**

```css
.card {
    display: flex;
    flex-direction: column;

    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 8px;
}

.card button {
    margin-top: auto;
}
```

When the card has available vertical space, the button moves to the bottom.

For a group of equal-height cards, the parent can use:

```css
.cards {
    display: flex;
    align-items: stretch;
    gap: 20px;
}
```

# 🗁 Toolbar Layout

A toolbar often contains multiple actions aligned horizontally.

**HTML**

```html
<div class="toolbar">
    <div class="toolbar-left">
        <button>New</button>
        <button>Edit</button>
        <button>Delete</button>
    </div>

    <div class="toolbar-right">
        <button>Settings</button>
    </div>
</div>
```

**CSS**

```css
.toolbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
}

.toolbar-left,
.toolbar-right {
    display: flex;
    align-items: center;
    gap: 10px;
}
```

This pattern is useful for dashboards, admin panels, editors, and application toolbars.

# 🗁 Media Object Layout

A media object places an image or icon beside textual content.

**HTML**

```html
<article class="media">
    <img src="avatar.jpg" alt="User profile">

    <div class="media-content">
        <h3>John Doe</h3>
        <p>
            This is an example of a media object
            created with Flexbox.
        </p>
    </div>
</article>
```

**CSS**

```css
.media {
    display: flex;
    align-items: flex-start;
    gap: 15px;
}

.media img {
    width: 60px;
    height: 60px;
    object-fit: cover;
    border-radius: 50%;
    flex-shrink: 0;
}

.media-content {
    flex: 1;
    min-width: 0;
}
```

**How it works**

* The image and text are arranged horizontally.
* `gap` separates the image and text.
* `flex-shrink: 0` prevents the image from shrinking.
* `flex: 1` allows the text area to consume remaining space.

This pattern is useful for comments, user profiles, notifications, and message lists.

# 🗁 Form Layout

Flexbox can be used to organize form controls and labels.

**HTML**

```html
<form class="form">
    <div class="form-group">
        <label for="name">Name</label>
        <input type="text" id="name">
    </div>

    <div class="form-group">
        <label for="email">Email</label>
        <input type="email" id="email">
    </div>

    <button type="submit">Submit</button>
</form>
```

**CSS**

```css
.form {
    display: flex;
    flex-direction: column;
    gap: 20px;
    max-width: 400px;
}

.form-group {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.form-group input {
    padding: 10px;
}
```

The form uses a vertical Flexbox layout, while each form group uses another vertical Flexbox layout.

# 🗁 Split Layout

A split layout places two sections side by side, often with different proportions.

**HTML**

```html
<section class="split-layout">
    <div class="split-content">
        <h1>Build Better Websites</h1>
        <p>Create modern and responsive interfaces.</p>
    </div>

    <div class="split-image">
        <img src="workspace.jpg" alt="Developer workspace">
    </div>
</section>
```

**CSS**

```css
.split-layout {
    display: flex;
    align-items: center;
    gap: 40px;
}

.split-content,
.split-image {
    flex: 1;
    min-width: 0;
}

.split-image img {
    display: block;
    width: 100%;
    height: auto;
    object-fit: cover;
}
```

**Responsive version**

```css
@media (max-width: 768px) {
    .split-layout {
        flex-direction: column;
    }
}
```

This pattern is useful for landing pages, product presentations, and marketing sections.

# 🗁 Responsive Navigation Pattern

On smaller screens, navigation links may need to wrap or stack vertically.

**HTML**

```html
<header class="header">
    <div class="logo">Brand</div>

    <nav class="navigation">
        <a href="#">Home</a>
        <a href="#">Products</a>
        <a href="#">About</a>
        <a href="#">Contact</a>
    </nav>
</header>
```

**CSS**

```css
.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 20px;
}

.navigation {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
}

@media (max-width: 600px) {
    .header {
        flex-direction: column;
        align-items: flex-start;
    }

    .navigation {
        flex-direction: column;
        align-items: flex-start;
    }
}
```

This example uses wrapping at larger sizes and a vertical layout on smaller screens.

# 🗁 Common Flexbox Pattern Selection

Different interface requirements call for different Flexbox techniques.

| Requirement | Recommended Technique |
| --- | --- |
| Logo and navigation on opposite sides | `justify-content: space-between` |
| Center an element horizontally and vertically | `justify-content` and `align-items` |
| Fixed sidebar with flexible content | `flex: 0 0 <size>` and `flex: 1` |
| Equal-width columns | `flex: 1` |
| Cards that wrap | `flex-wrap: wrap` |
| Footer at bottom on short pages | Vertical flex container and `flex: 1` on main |
| Button at bottom of a card | `margin-top: auto` |
| Image beside text | Horizontal flex container and `gap` |
| Toolbar with separated groups | Nested flex containers |
| Vertical form layout | `flex-direction: column` |
| Two-column section on desktop | Flexible items and responsive direction changes |

# 🗁 Common Mistakes

**Using Flexbox for every layout**

Flexbox is primarily designed for one-dimensional layouts. CSS Grid is often more suitable for complex two-dimensional layouts.

**Forgetting `min-width: 0`**

Long content can prevent flexible content areas from shrinking as expected.

**Using fixed heights unnecessarily**

Fixed heights can cause content overflow when text or viewport sizes change.

**Using margins instead of `gap` for every item**

Use `gap` for consistent spacing between sibling elements.

**Confusing sticky footers with fixed footers**

A sticky footer layout uses available page space to push the footer downward. A fixed footer is positioned relative to the viewport and can overlap content.

**Changing visual order without considering accessibility**

CSS ordering does not change DOM order, keyboard navigation order, or the normal screen-reader reading sequence.

# 🗁 Best Practices

* Build layouts around reusable flex containers.
* Use nested Flexbox containers for independent layout sections.
* Prefer `gap` for consistent spacing.
* Use `flex: 1` for flexible content areas.
* Use `flex: 0 0 <size>` for fixed-basis elements.
* Use `margin: auto` when an item should consume available free space.
* Use `flex-wrap: wrap` for layouts that should adapt naturally.
* Use media queries when the layout needs a structural change.
* Avoid unnecessary fixed widths and heights.
* Use CSS Grid when the layout requires coordinated rows and columns.
* Test layouts with different content lengths and viewport sizes.

# 🗁 Summary

Flexbox provides practical solutions for many everyday interface layouts.

Common patterns include:

* Navigation bars.
* Centered content.
* Sidebar and main content.
* Equal-width columns.
* Responsive card layouts.
* Sticky footers.
* Bottom-aligned card buttons.
* Toolbars.
* Media objects.
* Form layouts.
* Split layouts.
* Responsive navigation.

Combining container properties, item properties, alignment techniques, and responsive rules makes it possible to build flexible and maintainable interfaces.
