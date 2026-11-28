# CSS Grid Common Patterns

CSS Grid provides a powerful way to build common web layout patterns, including responsive card grids, dashboards, page structures, image galleries, and application interfaces.

Understanding these patterns helps developers build flexible layouts with less CSS and fewer unnecessary media queries.

# 🗁 Responsive Card Grid

A responsive card grid automatically adjusts the number of columns based on the available container width.

The `repeat()`, `auto-fit`, and `minmax()` functions make this possible.

**HTML:**

```html
<div class="card-grid">
  <article class="card">Card One</article>
  <article class="card">Card Two</article>
  <article class="card">Card Three</article>
  <article class="card">Card Four</article>
  <article class="card">Card Five</article>
  <article class="card">Card Six</article>
</div>
```

**CSS:**

```css
.card-grid {
  display: grid;

  grid-template-columns: repeat(
    auto-fit,
    minmax(min(100%, 250px), 1fr)
  );

  gap: 20px;
}

.card {
  padding: 24px;
  background-color: #e5e7eb;
  border-radius: 8px;
}
```

**How it works:**

* `auto-fit` calculates how many columns can fit.
* `minmax()` establishes the minimum and maximum track sizes.
* `1fr` distributes available space.
* `gap` controls spacing between cards.

This pattern is useful for product listings, blog cards, team members, and dashboards.

# 🗁 Website Page Layout

A typical website contains a header, navigation, sidebar, main content, and footer.

CSS Grid Areas make this structure easy to define.

**HTML:**

```html
<div class="page">
  <header class="header">Header</header>

  <nav class="navigation">Navigation</nav>

  <aside class="sidebar">Sidebar</aside>

  <main class="main">Main Content</main>

  <footer class="footer">Footer</footer>
</div>
```

**CSS:**

```css
.page {
  display: grid;

  min-height: 100vh;

  grid-template-columns: 250px 1fr;

  grid-template-rows: 80px 60px 1fr 60px;

  grid-template-areas:
    "header header"
    "navigation navigation"
    "sidebar main"
    "footer footer";

  gap: 15px;
}

.header {
  grid-area: header;
}

.navigation {
  grid-area: navigation;
}

.sidebar {
  grid-area: sidebar;
}

.main {
  grid-area: main;
}

.footer {
  grid-area: footer;
}

.page > * {
  padding: 20px;
  background-color: #e5e7eb;
}
```

This pattern provides a clear separation between the major sections of a website.

# 🗁 Dashboard Layout

Dashboards often contain multiple widgets with different dimensions.

CSS Grid allows some widgets to span multiple rows or columns.

**HTML:**

```html
<div class="dashboard">
  <div class="widget revenue">Revenue</div>
  <div class="widget users">Users</div>
  <div class="widget orders">Orders</div>
  <div class="widget chart">Analytics Chart</div>
  <div class="widget activity">Recent Activity</div>
</div>
```

**CSS:**

```css
.dashboard {
  display: grid;

  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: minmax(120px, auto);

  gap: 20px;
}

.widget {
  padding: 24px;
  background-color: #e5e7eb;
  border-radius: 8px;
}

.revenue {
  grid-column: span 2;
}

.users {
  grid-column: span 1;
}

.orders {
  grid-column: span 1;
}

.chart {
  grid-column: span 3;
  grid-row: span 2;
}

.activity {
  grid-column: span 1;
  grid-row: span 2;
}
```

**How it works:**

* The dashboard contains four equal-width columns.
* The revenue widget spans two columns.
* The analytics chart spans three columns and two rows.
* The activity widget spans one column and two rows.
* `grid-auto-rows` defines the minimum size of automatically created rows.

This pattern is useful for analytics dashboards, admin panels, and monitoring interfaces.

# 🗁 Holy Grail Layout

The Holy Grail layout is a classic website structure containing:

* Header
* Main content
* Left sidebar
* Right sidebar
* Footer

**HTML:**

```html
<div class="holy-grail">
  <header class="header">Header</header>

  <aside class="left-sidebar">Left Sidebar</aside>

  <main class="main">Main Content</main>

  <aside class="right-sidebar">Right Sidebar</aside>

  <footer class="footer">Footer</footer>
</div>
```

**CSS:**

```css
.holy-grail {
  display: grid;

  min-height: 100vh;

  grid-template-columns: 200px 1fr 200px;

  grid-template-rows: 80px 1fr 60px;

  grid-template-areas:
    "header header header"
    "left main right"
    "footer footer footer";

  gap: 15px;
}

.header {
  grid-area: header;
}

.left-sidebar {
  grid-area: left;
}

.main {
  grid-area: main;
}

.right-sidebar {
  grid-area: right;
}

.footer {
  grid-area: footer;
}

.holy-grail > * {
  padding: 20px;
  background-color: #e5e7eb;
}
```

**Responsive version:**

```css
@media (max-width: 768px) {
  .holy-grail {
    grid-template-columns: 1fr;

    grid-template-rows:
      80px
      auto
      1fr
      auto
      60px;

    grid-template-areas:
      "header"
      "left"
      "main"
      "right"
      "footer";
  }
}
```

The layout changes from three columns to one column on smaller screens.

# 🗁 Image Gallery

CSS Grid is useful for creating image galleries with equal-sized or differently sized items.

**HTML:**

```html
<div class="gallery">
  <img src="image-1.jpg" alt="Mountain landscape">
  <img src="image-2.jpg" alt="Forest landscape">
  <img src="image-3.jpg" alt="Ocean landscape">
  <img src="image-4.jpg" alt="City landscape">
  <img src="image-5.jpg" alt="Desert landscape">
  <img src="image-6.jpg" alt="Lake landscape">
</div>
```

**CSS:**

```css
.gallery {
  display: grid;

  grid-template-columns: repeat(
    auto-fit,
    minmax(200px, 1fr)
  );

  gap: 15px;
}

.gallery img {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  border-radius: 8px;
}
```

**How it works:**

* The gallery automatically adjusts its column count.
* Each image fills its grid area.
* `aspect-ratio` maintains a consistent image shape.
* `object-fit: cover` prevents image distortion while filling the available space.

# 🗁 Featured Image Gallery

You can create more visually interesting galleries by allowing selected images to span multiple columns or rows.

**CSS:**

```css
.gallery {
  display: grid;

  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: 150px;

  gap: 15px;
}

.gallery img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.gallery img:first-child {
  grid-column: span 2;
  grid-row: span 2;
}

.gallery img:nth-child(4) {
  grid-column: span 2;
}
```

This creates a featured image that occupies a larger area than the other images.

# 🗁 Centering an Element

CSS Grid provides a simple way to center an element horizontally and vertically.

```css
.container {
  display: grid;
  place-items: center;

  min-height: 100vh;
}
```

**HTML:**

```html
<div class="container">
  <div class="content">
    Centered Content
  </div>
</div>
```

The `place-items` shorthand combines `align-items` and `justify-items`.

You can also use:

```css
.container {
  display: grid;
  place-content: center;

  min-height: 100vh;
}
```

The difference:

* `place-items` aligns grid items inside their grid areas.
* `place-content` aligns the grid tracks inside the grid container.

# 🗁 Two-Column Content Layout

A common layout contains a main content section and a secondary sidebar.

```css
.content-layout {
  display: grid;

  grid-template-columns:
    minmax(0, 2fr)
    minmax(250px, 1fr);

  gap: 30px;
}
```

The main content receives twice the flexible space of the sidebar, while the sidebar has a minimum width of 250 pixels.

You can make the layout responsive:

```css
@media (max-width: 768px) {
  .content-layout {
    grid-template-columns: 1fr;
  }
}
```

This pattern is useful for blogs, documentation websites, and content-heavy applications.

# 🗁 Application Shell Layout

Application interfaces commonly contain a sidebar, top navigation, and a main workspace.

**HTML:**

```html
<div class="app">
  <aside class="app-sidebar">
    Sidebar
  </aside>

  <header class="app-header">
    Top Navigation
  </header>

  <main class="app-main">
    Workspace
  </main>
</div>
```

**CSS:**

```css
.app {
  display: grid;

  min-height: 100vh;

  grid-template-columns: 260px 1fr;

  grid-template-rows: 70px 1fr;

  grid-template-areas:
    "sidebar header"
    "sidebar main";
}

.app-sidebar {
  grid-area: sidebar;
}

.app-header {
  grid-area: header;
}

.app-main {
  grid-area: main;
  min-width: 0;
  overflow: auto;
}

.app > * {
  padding: 20px;
  background-color: #e5e7eb;
}
```

This pattern is useful for admin dashboards, project management tools, and SaaS applications.

# 🗁 Responsive Layout Without Many Media Queries

CSS Grid can create responsive layouts using intrinsic sizing functions.

```css
.container {
  display: grid;

  grid-template-columns: repeat(
    auto-fit,
    minmax(min(100%, 300px), 1fr)
  );

  gap: 24px;
}
```

This pattern allows the browser to calculate the number of columns based on available space.

For simple card collections, it can eliminate the need for multiple breakpoint-specific column definitions.

However, media queries are still useful when the overall page structure needs to change significantly.

# 🗁 Grid with Fixed Header and Scrollable Content

Some applications require a fixed-size header and a main content area that scrolls independently.

```css
.app {
  display: grid;

  height: 100vh;

  grid-template-rows: 70px minmax(0, 1fr);
}

.header {
  grid-row: 1;
}

.main {
  grid-row: 2;
  min-height: 0;
  overflow: auto;
}
```

The header maintains its height while the main content occupies the remaining available space.

`minmax(0, 1fr)` and `min-height: 0` help prevent automatic minimum sizing from forcing the grid to grow beyond its available height.

# 🗁 Common Mistakes

**Using Grid when Flexbox is more appropriate**

Grid is generally useful for two-dimensional layouts, while Flexbox is often simpler for one-dimensional arrangements.

For example, a simple horizontal navigation bar may be easier to implement with Flexbox.

**Using fixed dimensions everywhere**

```css
.container {
  display: grid;
  grid-template-columns: 300px 300px 300px;
}
```

This can create overflow on smaller screens.

Prefer flexible sizing when appropriate.

```css
.container {
  display: grid;

  grid-template-columns: repeat(
    auto-fit,
    minmax(min(100%, 250px), 1fr)
  );
}
```

**Using unnecessary positioning**

Grid already provides row and column placement.

Avoid adding `position: absolute` when normal grid placement can achieve the desired layout.

**Ignoring content overflow**

Long text, large images, and wide tables can exceed their assigned grid areas.

Consider:

```css
.grid-item {
  min-width: 0;
  overflow-wrap: anywhere;
}
```

Use these properties according to the content and desired overflow behavior.

**Changing visual order without considering accessibility**

Properties such as `order` and dense auto-placement can change the visual sequence without changing the DOM order.

Keep the document structure logical and meaningful.

# 🗁 Choosing Between Grid and Flexbox

| Requirement | Recommended Layout |
| --- | --- |
| Horizontal navigation | Flexbox |
| Vertical button group | Flexbox |
| Responsive card collection | Grid |
| Dashboard with multiple sections | Grid |
| Complete page structure | Grid |
| Centering a single element | Either |
| Two-dimensional content layout | Grid |
| One-dimensional alignment | Flexbox |
| Complex image gallery | Grid |
| Toolbar with flexible controls | Flexbox |

Grid and Flexbox are complementary technologies. Many production interfaces use both together.

# 🗁 Best Practices

* Use Grid for two-dimensional layouts involving rows and columns.
* Use Flexbox for one-dimensional alignment and distribution.
* Prefer `minmax()` and fractional units for flexible layouts.
* Use `auto-fit` and `auto-fill` for responsive repeated tracks.
* Use named grid areas for readable page structures.
* Use `min-width: 0` when grid content needs to shrink below its automatic minimum size.
* Use `minmax(0, 1fr)` for flexible tracks that must not expand beyond their available space.
* Keep HTML source order logical and accessible.
* Avoid unnecessary fixed dimensions and absolute positioning.
* Test layouts at different viewport sizes and with varying content lengths.

# 🗁 Summary

| Pattern | Common Use Case |
| --- | --- |
| Responsive card grid | Products, blogs, team members |
| Website page layout | Headers, navigation, sidebars, footer |
| Dashboard layout | Analytics and admin interfaces |
| Holy Grail layout | Traditional website structure |
| Image gallery | Photography and media collections |
| Centered layout | Modals, login panels, empty states |
| Two-column layout | Articles and sidebars |
| Application shell | SaaS and admin applications |
| Scrollable content layout | Application workspaces |

CSS Grid becomes especially powerful when its core features are combined: flexible tracks, named areas, item spanning, intrinsic sizing, and responsive repetition.
