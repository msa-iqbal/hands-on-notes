# CSS Common Tasks

CSS provides a wide range of techniques for solving everyday layout, styling, positioning, and responsive-design problems.

This document contains practical CSS solutions that can be reused when building websites and web applications.

Topics include:

* Centering elements
* Creating responsive layouts
* Building navigation bars
* Styling buttons and forms
* Creating cards and badges
* Managing spacing
* Handling text overflow
* Creating overlays and modals
* Building image layouts
* Implementing utility classes
* Debugging common CSS problems

# 🗁 CSS Reset and Global Styles

A CSS reset reduces inconsistent browser default styling.

A simple reset:

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}

* {
    margin: 0;
    padding: 0;
}

html {
    scroll-behavior: smooth;
}

body {
    min-height: 100vh;
    line-height: 1.5;
    font-family: Arial, sans-serif;
}
```

For a more comprehensive starting point:

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}

html {
    -webkit-text-size-adjust: 100%;
    text-size-adjust: 100%;
}

body {
    min-height: 100vh;
    margin: 0;
    line-height: 1.5;
}

img,
picture,
video,
canvas,
svg {
    display: block;
    max-width: 100%;
}

input,
button,
textarea,
select {
    font: inherit;
}

button {
    cursor: pointer;
}

textarea {
    resize: vertical;
}
```

This is a practical baseline rather than a universal reset. Adjust it according to project requirements.

# 🗁 Center an Element Horizontally

**Using `margin: auto`**

For a block element with a defined width:

```css
.container {
    width: 500px;
    max-width: 100%;
    margin-inline: auto;
}
```

The browser distributes the remaining horizontal space equally.

**Using Flexbox**

```css
.parent {
    display: flex;
    justify-content: center;
}
```

**Using Grid**

```css
.parent {
    display: grid;
    justify-items: center;
}
```

**Using absolute positioning**

```css
.parent {
    position: relative;
}

.child {
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
}
```

# 🗁 Center an Element Vertically

**Using Flexbox**

```css
.parent {
    display: flex;
    align-items: center;
    min-height: 300px;
}
```

**Using Grid**

```css
.parent {
    display: grid;
    align-items: center;
}
```

**Using absolute positioning**

```css
.parent {
    position: relative;
    min-height: 300px;
}

.child {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
}
```

# 🗁 Center an Element Horizontally and Vertically

Flexbox is one of the simplest approaches.

```css
.parent {
    display: flex;
    justify-content: center;
    align-items: center;

    min-height: 100vh;
}
```

Grid provides an equally concise solution:

```css
.parent {
    display: grid;
    place-items: center;

    min-height: 100vh;
}
```

**Using `place-content` versus `place-items`**

These properties have different purposes:

* `place-items` aligns grid items inside their grid areas.
* `place-content` aligns the grid tracks inside the grid container.

For centering a single element inside a full-page grid, `place-items: center` is usually appropriate.

# 🗁 Create a Full-Screen Container

```css
.full-screen {
    min-height: 100vh;
}
```

For modern mobile browsers, dynamic viewport units can better account for browser interface changes.

```css
.full-screen {
    min-height: 100vh;
    min-height: 100dvh;
}
```

Common viewport units:

| Unit | Meaning |
|---|---|
| `vw` | 1% of viewport width |
| `vh` | 1% of viewport height |
| `svh` | 1% of the small viewport height |
| `lvh` | 1% of the large viewport height |
| `dvh` | 1% of the dynamic viewport height |

# 🗁 Create a Maximum-Width Container

A maximum-width container keeps content readable on large screens.

```css
.container {
    width: min(100% - 32px, 1200px);
    margin-inline: auto;
}
```

The container:

* Maintains horizontal spacing on small screens.
* Stops growing after 1200 pixels.
* Remains centered.

A reusable container:

```css
.container {
    width: min(100% - 2rem, 1200px);
    margin-inline: auto;
}

.container-sm {
    width: min(100% - 2rem, 640px);
    margin-inline: auto;
}

.container-md {
    width: min(100% - 2rem, 768px);
    margin-inline: auto;
}

.container-lg {
    width: min(100% - 2rem, 1024px);
    margin-inline: auto;
}
```

# 🗁 Create a Responsive Two-Column Layout

**Using Grid**

```css
.layout {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
}
```

**Using Flexbox**

```css
.layout {
    display: flex;
    gap: 24px;
}

.layout > * {
    flex: 1;
    min-width: 0;
}
```

**Responsive Grid**

```css
.layout {
    display: grid;
    grid-template-columns: 1fr;
    gap: 24px;
}

@media (min-width: 768px) {
    .layout {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}
```

# 🗁 Create a Responsive Three-Column Layout

```css
.grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 20px;
}

@media (max-width: 768px) {
    .grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media (max-width: 480px) {
    .grid {
        grid-template-columns: 1fr;
    }
}
```

This layout displays:

* Three columns on larger screens.
* Two columns on medium screens.
* One column on small screens.

# 🗁 Create an Auto-Fit Responsive Grid

CSS Grid can automatically determine how many columns fit inside a container.

```css
.grid {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(250px, 1fr)
    );

    gap: 20px;
}
```

This approach reduces the need for multiple media queries.

**Difference between `auto-fit` and `auto-fill`**

* `auto-fit` collapses empty tracks so existing items can expand.
* `auto-fill` preserves available empty tracks.

# 🗁 Create a Responsive Sidebar Layout

```html
<div class="dashboard">
    <aside class="sidebar">
        Sidebar
    </aside>

    <main class="main-content">
        Main Content
    </main>
</div>
```

```css
.dashboard {
    display: grid;
    grid-template-columns: 260px minmax(0, 1fr);
    min-height: 100vh;
}

.sidebar {
    background-color: #1e293b;
    color: white;
    padding: 24px;
}

.main-content {
    padding: 24px;
    min-width: 0;
}

@media (max-width: 768px) {
    .dashboard {
        grid-template-columns: 1fr;
    }
}
```

For a more flexible sidebar:

```css
.dashboard {
    display: grid;
    grid-template-columns:
        minmax(180px, 260px)
        minmax(0, 1fr);
    gap: 24px;
}
```

# 🗁 Create a Sticky Header

A sticky header remains visible when scrolling within its scroll container.

```css
.header {
    position: sticky;
    top: 0;
    z-index: 1000;

    background-color: white;
    border-bottom: 1px solid #ddd;
}
```

Important considerations:

* Specify a threshold such as `top: 0`.
* Give the header an appropriate stacking order.
* Check ancestor overflow settings because they can affect sticky positioning.
* Ensure sticky elements do not obscure focused content.

# 🗁 Create a Fixed Header

A fixed header remains attached to the viewport rather than occupying its normal document-flow position.

```css
.header {
    position: fixed;
    top: 0;
    left: 0;

    width: 100%;
    z-index: 1000;

    background-color: white;
}
```

Because fixed elements are removed from normal document flow, reserve space for the header.

```css
body {
    padding-top: 70px;
}
```

Use a matching value for the actual header height.

# 🗁 Create a Navigation Bar

HTML:

```html
<nav class="navbar">
    <a href="/" class="logo">MyWebsite</a>

    <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
</nav>
```

CSS:

```css
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;

    padding: 16px 24px;
    background-color: #1e293b;
}

.logo {
    color: white;
    font-size: 1.4rem;
    font-weight: bold;
    text-decoration: none;
}

.nav-links {
    display: flex;
    gap: 24px;

    margin: 0;
    padding: 0;
    list-style: none;
}

.nav-links a {
    color: white;
    text-decoration: none;
}

.nav-links a:hover {
    color: #93c5fd;
}
```

# 🗁 Create a Responsive Navigation Bar

A simple responsive layout can stack navigation items on small screens.

```css
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;

    gap: 16px;
    padding: 16px 24px;
}

.nav-links {
    display: flex;
    flex-wrap: wrap;
    gap: 16px;

    list-style: none;
}

@media (max-width: 600px) {
    .navbar {
        flex-direction: column;
        align-items: flex-start;
    }

    .nav-links {
        flex-direction: column;
    }
}
```

For a collapsible mobile navigation menu, use an accessible button and JavaScript to control its expanded state.

# 🗁 Create a Button

```html
<button class="btn">
    Submit
</button>
```

```css
.btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;

    padding: 10px 20px;

    border: none;
    border-radius: 6px;

    background-color: #2563eb;
    color: white;

    font-size: 1rem;
    font-weight: 600;

    cursor: pointer;

    transition:
        background-color 0.2s ease,
        transform 0.2s ease;
}

.btn:hover {
    background-color: #1d4ed8;
}

.btn:active {
    transform: scale(0.97);
}

.btn:focus-visible {
    outline: 3px solid #93c5fd;
    outline-offset: 3px;
}
```

# 🗁 Create Button Variants

```css
.btn {
    display: inline-flex;
    justify-content: center;
    align-items: center;

    padding: 10px 18px;
    border: 1px solid transparent;
    border-radius: 6px;

    font: inherit;
    font-weight: 600;
    cursor: pointer;
}

.btn-primary {
    background-color: #2563eb;
    color: white;
}

.btn-secondary {
    background-color: #64748b;
    color: white;
}

.btn-success {
    background-color: #16a34a;
    color: white;
}

.btn-danger {
    background-color: #dc2626;
    color: white;
}

.btn-outline {
    border-color: #2563eb;
    background-color: transparent;
    color: #2563eb;
}

.btn-ghost {
    background-color: transparent;
    color: #334155;
}

.btn:disabled,
.btn[aria-disabled="true"] {
    opacity: 0.5;
    cursor: not-allowed;
}
```

A native disabled button should use the `disabled` attribute. `aria-disabled` communicates a disabled state to assistive technologies but does not automatically prevent interaction.

# 🗁 Create a Card

HTML:

```html
<article class="card">
    <img
        src="product.jpg"
        alt="Product image"
        class="card-image"
    >

    <div class="card-body">
        <h3>Product Title</h3>
        <p>Product description goes here.</p>
        <a href="#" class="card-link">Learn More</a>
    </div>
</article>
```

CSS:

```css
.card {
    overflow: hidden;

    border: 1px solid #e2e8f0;
    border-radius: 12px;

    background-color: white;

    box-shadow: 0 2px 8px rgb(0 0 0 / 5%);

    transition:
        transform 0.3s ease,
        box-shadow 0.3s ease;
}

.card:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 20px rgb(0 0 0 / 10%);
}

.card-image {
    display: block;
    width: 100%;
    aspect-ratio: 16 / 9;
    object-fit: cover;
}

.card-body {
    padding: 20px;
}

.card-link {
    color: #2563eb;
    text-decoration: none;
}
```

# 🗁 Create a Badge

Badges display small labels such as status, category, or notification counts.

```html
<span class="badge badge-success">
    Active
</span>

<span class="badge badge-warning">
    Pending
</span>

<span class="badge badge-danger">
    Inactive
</span>
```

```css
.badge {
    display: inline-flex;
    align-items: center;

    padding: 4px 10px;
    border-radius: 999px;

    font-size: 0.75rem;
    font-weight: 600;
}

.badge-success {
    background-color: #dcfce7;
    color: #166534;
}

.badge-warning {
    background-color: #fef3c7;
    color: #92400e;
}

.badge-danger {
    background-color: #fee2e2;
    color: #991b1b;
}
```

# 🗁 Create a Circular Image

```css
.avatar {
    width: 100px;
    height: 100px;

    border-radius: 50%;
    object-fit: cover;
}
```

For a responsive avatar:

```css
.avatar {
    width: clamp(48px, 10vw, 120px);
    aspect-ratio: 1;
    border-radius: 50%;
    object-fit: cover;
}
```

# 🗁 Make an Image Responsive

```css
img {
    display: block;
    max-width: 100%;
    height: auto;
}
```

For an image that fills a fixed-size container:

```css
.image-container {
    width: 100%;
    height: 300px;
    overflow: hidden;
}

.image-container img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}
```

Common `object-fit` values:

| Value | Behavior |
|---|---|
| `fill` | Stretches the image to fill the box |
| `contain` | Displays the complete image while preserving its aspect ratio |
| `cover` | Fills the box while preserving the aspect ratio and cropping if needed |
| `none` | Displays the image at its intrinsic size |
| `scale-down` | Uses the smaller result of `none` or `contain` |

# 🗁 Maintain an Aspect Ratio

The `aspect-ratio` property controls the preferred width-to-height ratio of an element.

```css
.video {
    aspect-ratio: 16 / 9;
    width: 100%;
}
```

Common aspect ratios:

```css
.square {
    aspect-ratio: 1 / 1;
}

.landscape {
    aspect-ratio: 16 / 9;
}

.portrait {
    aspect-ratio: 3 / 4;
}

.wide {
    aspect-ratio: 21 / 9;
}
```

# 🗁 Create a Background Image

```css
.hero {
    min-height: 400px;

    background-image: url("hero.jpg");
    background-position: center;
    background-repeat: no-repeat;
    background-size: cover;
}
```

**Background image with overlay**

```css
.hero {
    min-height: 400px;

    background:
        linear-gradient(
            rgb(0 0 0 / 50%),
            rgb(0 0 0 / 50%)
        ),
        url("hero.jpg") center / cover no-repeat;

    color: white;
}
```

The gradient improves text contrast over the image.

# 🗁 Create a Gradient Background

**Linear gradient**

```css
.box {
    background: linear-gradient(
        90deg,
        #2563eb,
        #7c3aed
    );
}
```

**Radial gradient**

```css
.box {
    background: radial-gradient(
        circle,
        #60a5fa,
        #1e40af
    );
}
```

**Conic gradient**

```css
.box {
    background: conic-gradient(
        red,
        yellow,
        green,
        blue,
        red
    );
}
```

# 🗁 Create a Box Shadow

```css
.card {
    box-shadow: 0 4px 12px rgb(0 0 0 / 10%);
}
```

The shorthand syntax:

```css
box-shadow: offset-x offset-y blur-radius spread-radius color;
```

Examples:

```css
.shadow-small {
    box-shadow: 0 2px 4px rgb(0 0 0 / 10%);
}

.shadow-medium {
    box-shadow: 0 4px 12px rgb(0 0 0 / 12%);
}

.shadow-large {
    box-shadow: 0 12px 30px rgb(0 0 0 / 15%);
}

.shadow-inset {
    box-shadow: inset 0 2px 5px rgb(0 0 0 / 10%);
}
```

# 🗁 Create a Border

```css
.box {
    border: 1px solid #cbd5e1;
}
```

**Rounded corners**

```css
.box {
    border-radius: 12px;
}
```

**Circular element**

```css
.circle {
    width: 100px;
    aspect-ratio: 1;
    border-radius: 50%;
}
```

**Only one side**

```css
.box {
    border-bottom: 2px solid #2563eb;
}
```

**Dashed border**

```css
.box {
    border: 2px dashed #64748b;
}
```

# 🗁 Create a Divider

Using a border:

```css
.divider {
    border: 0;
    border-top: 1px solid #e2e8f0;
    margin-block: 24px;
}
```

Using a pseudo-element:

```css
.divider {
    display: flex;
    align-items: center;
    gap: 16px;
}

.divider::before,
.divider::after {
    content: "";
    flex: 1;
    border-top: 1px solid #cbd5e1;
}
```

HTML:

```html
<div class="divider">
    OR
</div>
```

# 🗁 Create a Full-Width Element

```css
.full-width {
    width: 100%;
}
```

To break an element out of a centered content container and span the viewport:

```css
.full-bleed {
    width: 100vw;
    margin-inline: calc(50% - 50vw);
}
```

For layouts involving scrollbars and complex containing blocks, test the full-bleed technique to avoid horizontal overflow.

# 🗁 Handle Text Overflow

**Single-line ellipsis**

```css
.text {
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
}
```

**Multiple-line truncation**

```css
.text {
    display: -webkit-box;
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 3;

    overflow: hidden;
}
```

The line-clamp approach is widely supported in modern browsers, although compatibility should be checked for required environments.

**Break long words**

```css
.text {
    overflow-wrap: anywhere;
}
```

**Prevent text wrapping**

```css
.text {
    white-space: nowrap;
}
```

**Allow normal wrapping**

```css
.text {
    white-space: normal;
}
```

# 🗁 Control Overflow

```css
.container {
    overflow: hidden;
}
```

Common overflow values:

| Value | Description |
|---|---|
| `visible` | Content can extend outside the element |
| `hidden` | Overflow is clipped |
| `clip` | Overflow is clipped without creating a scroll container |
| `scroll` | Provides scrolling mechanism |
| `auto` | Provides scrolling when needed |

Control individual axes:

```css
.container {
    overflow-x: auto;
    overflow-y: hidden;
}
```

# 🗁 Create a Horizontal Scroll Container

```css
.horizontal-scroll {
    display: flex;
    gap: 16px;

    overflow-x: auto;
    padding: 16px;

    scroll-snap-type: x mandatory;
}

.horizontal-scroll > * {
    flex: 0 0 250px;
    scroll-snap-align: start;
}
```

This creates a horizontally scrollable row with snap positions.

# 🗁 Create a Modal Backdrop

```css
.modal-backdrop {
    position: fixed;
    inset: 0;
    z-index: 1000;

    display: grid;
    place-items: center;

    padding: 20px;
    background-color: rgb(0 0 0 / 60%);
}
```

The `inset` shorthand sets all four offsets.

A modal dialog can be styled separately:

```css
.modal {
    width: min(100%, 500px);
    padding: 24px;

    border-radius: 12px;
    background-color: white;
}
```

For native modal dialogs, use the HTML `dialog` element and its `showModal()` method when appropriate.

# 🗁 Create an Overlay on an Image

```html
<div class="image-card">
    <img src="image.jpg" alt="Mountain landscape">

    <div class="overlay">
        <h3>Mountain View</h3>
        <p>Explore the landscape.</p>
    </div>
</div>
```

```css
.image-card {
    position: relative;
    overflow: hidden;
    border-radius: 12px;
}

.image-card img {
    display: block;
    width: 100%;
}

.overlay {
    position: absolute;
    inset: 0;

    display: flex;
    flex-direction: column;
    justify-content: flex-end;

    padding: 24px;

    background: linear-gradient(
        transparent,
        rgb(0 0 0 / 75%)
    );

    color: white;
}
```

# 🗁 Create a Tooltip

A simple CSS tooltip can use a pseudo-element.

```html
<button class="tooltip" data-tooltip="Save changes">
    Save
</button>
```

```css
.tooltip {
    position: relative;
}

.tooltip::after {
    content: attr(data-tooltip);

    position: absolute;
    left: 50%;
    bottom: calc(100% + 8px);

    transform: translateX(-50%);

    padding: 6px 10px;
    border-radius: 5px;

    background-color: #1e293b;
    color: white;

    font-size: 0.8rem;
    white-space: nowrap;

    opacity: 0;
    visibility: hidden;

    transition: opacity 0.2s ease;
}

.tooltip:hover::after,
.tooltip:focus-visible::after {
    opacity: 1;
    visibility: visible;
}
```

For production interfaces, ensure tooltip content is also available through accessible text and that tooltips can be used with keyboard and touch interactions.

# 🗁 Create a Dropdown Menu

HTML:

```html
<div class="dropdown">
    <button class="dropdown-toggle">
        Options
    </button>

    <div class="dropdown-menu">
        <a href="#profile">Profile</a>
        <a href="#settings">Settings</a>
        <a href="#logout">Logout</a>
    </div>
</div>
```

CSS:

```css
.dropdown {
    position: relative;
    display: inline-block;
}

.dropdown-menu {
    position: absolute;
    top: 100%;
    left: 0;
    z-index: 10;

    display: none;
    min-width: 160px;

    padding: 8px;
    background-color: white;

    border: 1px solid #e2e8f0;
    border-radius: 8px;

    box-shadow: 0 8px 20px rgb(0 0 0 / 10%);
}

.dropdown-menu a {
    display: block;
    padding: 8px 12px;

    color: #334155;
    text-decoration: none;
}

.dropdown-menu a:hover {
    background-color: #f1f5f9;
}

.dropdown:hover .dropdown-menu,
.dropdown:focus-within .dropdown-menu {
    display: block;
}
```

This is a basic visual dropdown. Interactive production menus should also manage keyboard navigation, expanded state, and touch interaction.

# 🗁 Create a Custom Checkbox

```html
<label class="custom-checkbox">
    <input type="checkbox">
    <span class="checkmark"></span>
    Remember me
</label>
```

```css
.custom-checkbox {
    display: inline-flex;
    align-items: center;
    gap: 10px;

    cursor: pointer;
}

.custom-checkbox input {
    width: 18px;
    height: 18px;

    accent-color: #2563eb;
}
```

Using the native checkbox with `accent-color` is often preferable because it preserves built-in accessibility and interaction behavior.

# 🗁 Create a Custom Radio Button

```html
<label>
    <input type="radio" name="payment" value="card">
    Credit Card
</label>

<label>
    <input type="radio" name="payment" value="cash">
    Cash
</label>
```

```css
input[type="radio"] {
    accent-color: #2563eb;
}
```

# 🗁 Style a Form

```css
.form {
    display: grid;
    gap: 16px;

    max-width: 500px;
}

.form-group {
    display: grid;
    gap: 6px;
}

.form input,
.form textarea,
.form select {
    width: 100%;
    padding: 10px 12px;

    border: 1px solid #cbd5e1;
    border-radius: 6px;

    background-color: white;
    color: #1e293b;
}

.form input:focus,
.form textarea:focus,
.form select:focus {
    outline: 2px solid #bfdbfe;
    border-color: #2563eb;
}

.form button {
    padding: 12px;

    border: none;
    border-radius: 6px;

    background-color: #2563eb;
    color: white;

    cursor: pointer;
}
```

# 🗁 Create a Two-Column Form

```css
.form-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 16px;
}

.form-grid .full-width {
    grid-column: 1 / -1;
}

@media (max-width: 600px) {
    .form-grid {
        grid-template-columns: 1fr;
    }
}
```

# 🗁 Create a Responsive Font Size

The `clamp()` function defines a minimum, preferred, and maximum value.

```css
.heading {
    font-size: clamp(1.5rem, 4vw, 3rem);
}
```

Syntax:

```css
clamp(minimum, preferred, maximum);
```

Examples:

```css
h1 {
    font-size: clamp(2rem, 5vw, 4rem);
}

h2 {
    font-size: clamp(1.5rem, 3vw, 2.5rem);
}

p {
    font-size: clamp(1rem, 1.5vw, 1.25rem);
}
```

This helps create fluid typography without requiring many breakpoint-specific font sizes.

# 🗁 Create a Responsive Spacing System

CSS custom properties make spacing consistent.

```css
:root {
    --space-1: 0.25rem;
    --space-2: 0.5rem;
    --space-3: 0.75rem;
    --space-4: 1rem;
    --space-5: 1.5rem;
    --space-6: 2rem;
    --space-7: 3rem;
    --space-8: 4rem;
}
```

Usage:

```css
.card {
    padding: var(--space-5);
}

.section {
    margin-block: var(--space-8);
}

.navigation {
    gap: var(--space-4);
}
```

Fluid spacing:

```css
.section {
    padding-block: clamp(2rem, 6vw, 5rem);
}
```

# 🗁 Create a Dark Mode

CSS custom properties provide a convenient way to implement themes.

```css
:root {
    color-scheme: light;

    --background: #ffffff;
    --surface: #f1f5f9;
    --text: #1e293b;
    --border: #cbd5e1;
}

[data-theme="dark"] {
    color-scheme: dark;

    --background: #0f172a;
    --surface: #1e293b;
    --text: #f8fafc;
    --border: #334155;
}

body {
    background-color: var(--background);
    color: var(--text);
}

.card {
    background-color: var(--surface);
    border: 1px solid var(--border);
}
```

HTML:

```html
<html data-theme="dark">
```

**Automatic system preference**

```css
@media (prefers-color-scheme: dark) {
    :root:not([data-theme="light"]) {
        color-scheme: dark;

        --background: #0f172a;
        --surface: #1e293b;
        --text: #f8fafc;
        --border: #334155;
    }
}
```

A complete theme implementation should define how explicit user preferences interact with the operating system preference.

# 🗁 Create a CSS Utility Class System

Utility classes represent small, reusable styling rules.

```css
/* Display */
.d-block {
    display: block;
}

.d-inline {
    display: inline;
}

.d-flex {
    display: flex;
}

.d-grid {
    display: grid;
}

.d-none {
    display: none;
}

/* Flex alignment */
.items-center {
    align-items: center;
}

.justify-center {
    justify-content: center;
}

.justify-between {
    justify-content: space-between;
}

/* Text alignment */
.text-left {
    text-align: left;
}

.text-center {
    text-align: center;
}

.text-right {
    text-align: right;
}

/* Width */
.w-full {
    width: 100%;
}

/* Height */
.h-full {
    height: 100%;
}

/* Border radius */
.rounded {
    border-radius: 8px;
}

.rounded-full {
    border-radius: 9999px;
}

/* Overflow */
.overflow-hidden {
    overflow: hidden;
}

.overflow-auto {
    overflow: auto;
}
```

Utility classes are useful when they follow a consistent naming convention and avoid uncontrolled duplication.

# 🗁 Create a CSS Grid Layout with Header, Sidebar, and Footer

HTML:

```html
<div class="page-layout">
    <header class="header">
        Header
    </header>

    <aside class="sidebar">
        Sidebar
    </aside>

    <main class="content">
        Main Content
    </main>

    <footer class="footer">
        Footer
    </footer>
</div>
```

CSS:

```css
.page-layout {
    display: grid;

    min-height: 100vh;

    grid-template-columns: 250px minmax(0, 1fr);

    grid-template-rows: auto 1fr auto;

    grid-template-areas:
        "header header"
        "sidebar content"
        "footer footer";
}

.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.content {
    grid-area: content;
    min-width: 0;
}

.footer {
    grid-area: footer;
}

@media (max-width: 768px) {
    .page-layout {
        grid-template-columns: 1fr;

        grid-template-areas:
            "header"
            "content"
            "sidebar"
            "footer";
    }
}
```

# 🗁 Create a Sticky Footer

A sticky footer layout keeps the footer at the bottom when the page has little content, without fixing it over the content.

```css
html,
body {
    min-height: 100%;
}

body {
    min-height: 100vh;

    display: flex;
    flex-direction: column;
}

main {
    flex: 1;
}

footer {
    margin-top: auto;
}
```

For mobile viewport handling:

```css
body {
    min-height: 100vh;
    min-height: 100dvh;

    display: flex;
    flex-direction: column;
}
```

# 🗁 Create a Fixed Bottom Action Bar

```css
.bottom-bar {
    position: fixed;
    right: 0;
    bottom: 0;
    left: 0;
    z-index: 1000;

    display: flex;
    justify-content: space-between;
    align-items: center;

    padding: 16px 24px;

    background-color: white;
    border-top: 1px solid #e2e8f0;
}
```

Reserve space for the bar so that it does not cover the page content.

```css
body {
    padding-bottom: 80px;
}
```

# 🗁 Create a Progress Bar

HTML:

```html
<div
    class="progress"
    role="progressbar"
    aria-label="Upload progress"
    aria-valuemin="0"
    aria-valuemax="100"
    aria-valuenow="65"
>
    <div class="progress-bar" style="width: 65%"></div>
</div>
```

CSS:

```css
.progress {
    height: 10px;
    overflow: hidden;

    border-radius: 999px;
    background-color: #e2e8f0;
}

.progress-bar {
    height: 100%;

    border-radius: inherit;
    background-color: #2563eb;

    transition: width 0.3s ease;
}
```

When progress changes dynamically, update both the visual width and `aria-valuenow`.

# 🗁 Create a Notification

```css
.notification {
    padding: 16px;
    border-radius: 8px;

    background-color: #eff6ff;
    border-left: 4px solid #2563eb;

    color: #1e40af;
}

.notification-success {
    background-color: #dcfce7;
    border-color: #16a34a;
    color: #166534;
}

.notification-warning {
    background-color: #fef3c7;
    border-color: #d97706;
    color: #92400e;
}

.notification-error {
    background-color: #fee2e2;
    border-color: #dc2626;
    color: #991b1b;
}
```

# 🗁 Create a Print-Friendly Page

The `@media print` rule applies styles when a document is printed or rendered for print.

```css
@media print {
    body {
        background: white;
        color: black;
        font-size: 12pt;
    }

    nav,
    .sidebar,
    .no-print {
        display: none !important;
    }

    main {
        width: 100%;
    }

    a {
        color: black;
        text-decoration: underline;
    }

    img {
        max-width: 100%;
        break-inside: avoid;
    }

    h1,
    h2,
    h3 {
        break-after: avoid;
    }

    .card,
    table,
    figure {
        break-inside: avoid;
    }
}
```

# 🗁 Create a Responsive Table

```html
<div class="table-wrapper">
    <table>
        <thead>
            <tr>
                <th>Name</th>
                <th>Role</th>
                <th>Status</th>
            </tr>
        </thead>

        <tbody>
            <tr>
                <td>John</td>
                <td>Developer</td>
                <td>Active</td>
            </tr>

            <tr>
                <td>Sarah</td>
                <td>Designer</td>
                <td>Active</td>
            </tr>
        </tbody>
    </table>
</div>
```

```css
.table-wrapper {
    max-width: 100%;
    overflow-x: auto;
}

table {
    width: 100%;
    min-width: 500px;

    border-collapse: collapse;
}

th,
td {
    padding: 12px;
    border: 1px solid #e2e8f0;
    text-align: left;
}

thead {
    background-color: #f1f5f9;
}
```

This allows the table to scroll horizontally on narrow screens rather than forcing the entire page to overflow.

# 🗁 Create a Responsive Video

```html
<div class="video-wrapper">
    <iframe
        src="https://www.youtube.com/embed/VIDEO_ID"
        title="Video player"
        allowfullscreen
    ></iframe>
</div>
```

```css
.video-wrapper {
    width: 100%;
    aspect-ratio: 16 / 9;
}

.video-wrapper iframe {
    display: block;
    width: 100%;
    height: 100%;
    border: 0;
}
```

The iframe's title provides an accessible name for the embedded content.

# 🗁 Hide an Element Visually

There are different ways to hide an element.

**`display: none`**

```css
.hidden {
    display: none;
}
```

The element is removed from layout and generally from the accessibility tree.

**`visibility: hidden`**

```css
.invisible {
    visibility: hidden;
}
```

The element remains in layout but is not displayed.

**`opacity: 0`**

```css
.transparent {
    opacity: 0;
}
```

The element becomes transparent but still occupies space and can remain interactive and accessible.

**Visually hidden but available to screen readers**

```css
.visually-hidden {
    position: absolute;

    width: 1px;
    height: 1px;

    padding: 0;
    margin: -1px;

    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    border: 0;
}
```

Use this technique for content that should remain available to assistive technologies while being visually hidden.

# 🗁 Disable Text Selection

```css
.no-select {
    user-select: none;
}
```

Use this sparingly. Preventing text selection can make content harder to use and copy.

# 🗁 Customize the Scrollbar

```css
/* Firefox */
.scroll-container {
    scrollbar-width: thin;
    scrollbar-color: #64748b #e2e8f0;
}

/* Chromium and WebKit browsers */
.scroll-container::-webkit-scrollbar {
    width: 8px;
    height: 8px;
}

.scroll-container::-webkit-scrollbar-track {
    background: #e2e8f0;
}

.scroll-container::-webkit-scrollbar-thumb {
    background: #64748b;
    border-radius: 999px;
}

.scroll-container::-webkit-scrollbar-thumb:hover {
    background: #475569;
}
```

Scrollbar styling support differs between browser engines. Avoid making scrollbars difficult to see or use.

# 🗁 Prevent Layout Overflow

Horizontal overflow is a common issue in responsive web development.

Common causes include:

* Fixed-width elements exceeding the viewport.
* Grid columns with large intrinsic minimum sizes.
* Long unbreakable text.
* Images wider than their containers.
* Large fixed-position elements.
* Incorrect viewport-width calculations.
* Flex items refusing to shrink.

Useful solutions:

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}

img,
video {
    max-width: 100%;
}

.container {
    width: min(100% - 2rem, 1200px);
    margin-inline: auto;
}

.grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
}

.flex-child {
    min-width: 0;
}

.text {
    overflow-wrap: anywhere;
}
```

Avoid applying `overflow-x: hidden` to the entire page as the first solution. It can conceal the underlying layout problem and may interfere with legitimate content.

# 🗁 Debug CSS Layout Problems

CSS debugging becomes easier when problems are isolated systematically.

**Inspect element dimensions**

```css
.debug * {
    outline: 1px solid red;
}
```

This temporarily outlines every element inside a debugging container.

**Inspect the box model**

```css
* {
    box-sizing: border-box;
}
```

**Inspect layout containers**

```css
.debug-container {
    display: grid;
    outline: 2px solid red;
}

.debug-flex {
    display: flex;
    outline: 2px solid blue;
}
```

**Use browser developer tools**

Common debugging steps:

* Inspect the element in the Elements panel.
* Check computed styles.
* Review the box model.
* Identify overridden declarations.
* Inspect inherited styles.
* Toggle CSS declarations.
* Examine Flexbox and Grid overlays.
* Check responsive viewport dimensions.
* Review console errors and resource-loading problems.

# 🗁 Common CSS Problems and Solutions

| Problem | Possible solution |
|---|---|
| Element is not centered | Check parent layout and alignment properties |
| Image exceeds container | Apply `max-width: 100%` |
| Flex item overflows | Set `min-width: 0` when appropriate |
| Grid item overflows | Use `minmax(0, 1fr)` |
| Text extends outside a box | Use `overflow-wrap: anywhere` |
| Sticky header does not work | Inspect ancestor overflow and positioning context |
| Fixed header covers content | Reserve space for its height |
| `z-index` does not work | Check stacking contexts |
| Margin behaves unexpectedly | Inspect margin collapsing and parent layout |
| Button text is not centered | Use Flexbox or Grid alignment |
| Background image is distorted | Use `background-size: cover` or `contain` |
| Image is cropped unexpectedly | Inspect `object-fit` and `object-position` |
| Transition does not work | Check that the property is animatable and values differ |
| Media query does not apply | Check breakpoint conditions and cascade |
| Element is unexpectedly hidden | Inspect `display`, `visibility`, `opacity`, and ancestor styles |

# 🗁 CSS Custom Properties for Reusable Design Tokens

CSS custom properties help centralize colors, spacing, typography, and layout values.

```css
:root {
    /* Colors */
    --color-primary: #2563eb;
    --color-secondary: #64748b;
    --color-success: #16a34a;
    --color-danger: #dc2626;

    /* Text */
    --text-primary: #1e293b;
    --text-secondary: #64748b;

    /* Backgrounds */
    --background: #ffffff;
    --surface: #f8fafc;

    /* Spacing */
    --spacing-sm: 0.5rem;
    --spacing-md: 1rem;
    --spacing-lg: 1.5rem;
    --spacing-xl: 2rem;

    /* Radius */
    --radius-sm: 4px;
    --radius-md: 8px;
    --radius-lg: 12px;

    /* Shadows */
    --shadow-sm: 0 2px 4px rgb(0 0 0 / 8%);
    --shadow-md: 0 4px 12px rgb(0 0 0 / 12%);
}
```

Usage:

```css
.card {
    padding: var(--spacing-lg);
    border-radius: var(--radius-lg);
    background-color: var(--surface);
    color: var(--text-primary);
    box-shadow: var(--shadow-md);
}
```

# 🗁 Useful CSS Functions

CSS functions reduce repetitive calculations and make layouts more flexible.

| Function | Purpose |
|---|---|
| `calc()` | Performs calculations |
| `min()` | Returns the smallest value |
| `max()` | Returns the largest value |
| `clamp()` | Constrains a value between minimum and maximum |
| `var()` | References a custom property |
| `minmax()` | Defines a minimum and maximum track size |
| `repeat()` | Repeats grid track definitions |
| `fit-content()` | Limits a size based on available space and content |
| `url()` | References an external resource |
| `attr()` | Retrieves an attribute value in supported contexts |

Examples:

```css
.container {
    width: calc(100% - 40px);
}

.heading {
    font-size: clamp(2rem, 5vw, 4rem);
}

.box {
    width: min(100%, 800px);
}

.grid {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(200px, 1fr)
    );
}

.tooltip::after {
    content: attr(data-tooltip);
}
```

# 🗁 Practical CSS Architecture

A small project can organize CSS into logical sections.

```css
/* 1. Reset */
*,
*::before,
*::after {
    box-sizing: border-box;
}

/* 2. Design tokens */
:root {
    --primary: #2563eb;
    --text: #1e293b;
    --background: #ffffff;
}

/* 3. Base styles */
body {
    margin: 0;
    color: var(--text);
    background: var(--background);
    font-family: Arial, sans-serif;
}

/* 4. Layout */
.container {
    width: min(100% - 2rem, 1200px);
    margin-inline: auto;
}

/* 5. Components */
.button {
    padding: 10px 18px;
    border: 0;
    border-radius: 6px;
    background: var(--primary);
    color: white;
}

/* 6. Utilities */
.text-center {
    text-align: center;
}

/* 7. Responsive rules */
@media (max-width: 768px) {
    .container {
        width: min(100% - 1.5rem, 1200px);
    }
}
```

For larger projects, consider separating styles into files or modules based on their responsibilities.

# 🗁 CSS Checklist for Production

Use this checklist when reviewing CSS before deploying a website.

**Layout**

* [ ] Main content has a sensible maximum width.
* [ ] Grid and Flexbox layouts adapt to narrow screens.
* [ ] Images and media scale within their containers.
* [ ] No unintended horizontal overflow exists.
* [ ] Fixed and sticky elements do not cover important content.

**Typography**

* [ ] Font sizes are readable.
* [ ] Line heights support comfortable reading.
* [ ] Text wraps correctly.
* [ ] Long words and URLs do not break the layout.

**Interaction**

* [ ] Buttons and links have clear hover states.
* [ ] Keyboard focus indicators are visible.
* [ ] Disabled controls look and behave appropriately.
* [ ] Interactive components work on touch devices.

**Accessibility**

* [ ] Text and background colors have sufficient contrast.
* [ ] Essential information is not available only through CSS-generated content.
* [ ] Reduced-motion preferences are respected.
* [ ] Hidden content behaves correctly for assistive technologies.

**Performance**

* [ ] Images use appropriate dimensions and formats.
* [ ] Animations avoid unnecessary layout recalculation.
* [ ] Unused CSS is removed.
* [ ] Large stylesheets are organized and maintainable.

**Maintainability**

* [ ] Repeated values use design tokens where appropriate.
* [ ] Selectors are reasonably simple.
* [ ] Naming conventions are consistent.
* [ ] Media queries are organized.
* [ ] Browser compatibility requirements are checked.

# 🗁 Key Takeaways

* Flexbox and Grid simplify common alignment and layout problems.
* `margin-inline: auto` is useful for centering fixed or maximum-width block containers.
* `place-items: center` provides a concise Grid centering solution.
* `position: sticky` and `position: fixed` solve different positioning requirements.
* Responsive layouts should use flexible sizing and appropriate breakpoints.
* `clamp()`, `min()`, and `max()` support fluid sizing.
* `object-fit` controls how images fit their containers.
* `aspect-ratio` maintains consistent element proportions.
* Pseudo-elements can create decorative elements without extra HTML.
* CSS custom properties improve consistency and maintainability.
* Browser developer tools are essential for debugging CSS.
* Accessibility, responsive behavior, and performance should be considered throughout development.

# 🗁 Further Learning

* [MDN — CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
* [MDN — CSS Layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout)
* [MDN — Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
* [MDN — CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
* [MDN — Responsive Design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
* [MDN — CSS Functions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Values_and_Units/CSS_Value_Functions)
* [MDN — CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)
* [MDN — CSS Media Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries)
* [web.dev — Learn CSS](https://web.dev/learn/css/)
* [CSS-Tricks — CSS Almanac](https://css-tricks.com/almanac/)
