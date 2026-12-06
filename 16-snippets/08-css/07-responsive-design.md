# Responsive Design

Responsive design is an approach to web development that allows websites and applications to adapt their layout, content, and functionality to different screen sizes, resolutions, and devices.

A responsive website provides a consistent and usable experience across:

* Desktop computers
* Laptops
* Tablets
* Smartphones
* Large displays
* Different browser window sizes

Instead of creating separate websites for different devices, responsive design uses flexible layouts, fluid dimensions, media queries, and adaptable content.

# 🗁 Core Principles of Responsive Design

Responsive design is built around several fundamental principles.

**Fluid layouts**

Layouts should adapt to available screen space rather than relying on fixed dimensions.

```css
.container {
    width: 90%;
    max-width: 1200px;
    margin-inline: auto;
}
```

**Flexible images**

Images should scale within their containers without overflowing.

```css
img {
    max-width: 100%;
    height: auto;
}
```

**Media queries**

Media queries apply different styles depending on viewport characteristics.

```css
@media (max-width: 768px) {
    .navigation {
        flex-direction: column;
    }
}
```

**Mobile-first development**

Start with a layout suitable for smaller screens, then progressively enhance it for larger screens.

**Content-first design**

Design decisions should prioritize content readability and usability rather than targeting specific device models.

# 🗁 Responsive Design vs Adaptive Design

Responsive and adaptive design both address different screen sizes, but they use different approaches.

| Feature | Responsive Design | Adaptive Design |
|---|---|---|
| Layout | Fluid and flexible | Uses predefined layouts |
| Width | Adjusts continuously | Changes at selected breakpoints |
| Implementation | Often uses percentages and flexible units | Often uses fixed or predefined dimensions |
| Screen coverage | Adapts across a wide range of widths | Adapts to selected layout configurations |
| Maintenance | Usually one flexible layout system | May require several layout configurations |

Responsive design is commonly preferred for modern websites because it adapts naturally to a wide range of viewport sizes.

# 🗁 Viewport Meta Tag

The viewport meta tag tells mobile browsers how to control the page's dimensions and scaling.

Add this element inside the document's `<head>`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Explanation:

| Attribute | Purpose |
|---|---|
| `width=device-width` | Sets the viewport width to the device width |
| `initial-scale=1.0` | Sets the initial zoom level to 100% |

Without an appropriate viewport declaration, mobile browsers may render a page using a wider virtual viewport and scale it down.

This can make text and other content appear unnecessarily small.

# 🗁 Mobile-First Approach

Mobile-first development begins with styles for smaller screens and progressively adds enhancements for larger screens.

Example:

```css
.container {
    width: 100%;
    padding: 16px;
}

.cards {
    display: grid;
    grid-template-columns: 1fr;
    gap: 16px;
}

@media (min-width: 768px) {
    .container {
        max-width: 720px;
        margin-inline: auto;
    }

    .cards {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (min-width: 1024px) {
    .container {
        max-width: 1200px;
    }

    .cards {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

The base styles target smaller screens. Additional media queries progressively enhance the layout.

**Advantages**

* Encourages simple layouts.
* Prioritizes essential content.
* Reduces unnecessary mobile overrides.
* Supports progressive enhancement.
* Helps maintain consistent behavior across viewport sizes.

# 🗁 Desktop-First Approach

Desktop-first development starts with larger-screen styles and uses media queries to adjust the layout for smaller screens.

```css
.container {
    width: 1200px;
    margin-inline: auto;
}

.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
}

@media (max-width: 768px) {
    .container {
        width: 100%;
        padding: 16px;
    }

    .cards {
        grid-template-columns: 1fr;
    }
}
```

This approach can be useful when adapting an existing desktop-oriented website, but it often requires more overrides.

For new projects, mobile-first is generally a practical default.

# 🗁 CSS Media Queries

Media queries allow CSS rules to apply conditionally based on device or viewport characteristics.

Basic syntax:

```css
@media media-type and (condition) {
    /* Responsive CSS */
}
```

Example:

```css
@media screen and (max-width: 768px) {
    body {
        font-size: 14px;
    }
}
```

**Common media features**

| Feature | Description |
|---|---|
| `width` | Viewport width |
| `height` | Viewport height |
| `orientation` | Portrait or landscape orientation |
| `aspect-ratio` | Viewport aspect ratio |
| `resolution` | Output resolution |
| `hover` | Whether the primary input mechanism can hover |
| `pointer` | Accuracy of the primary pointing device |
| `prefers-color-scheme` | User's preferred color scheme |
| `prefers-reduced-motion` | User's motion preference |

**Minimum width**

```css
@media (min-width: 768px) {
    .container {
        max-width: 720px;
    }
}
```

The styles apply when the viewport is at least 768 pixels wide.

**Maximum width**

```css
@media (max-width: 768px) {
    .container {
        padding: 12px;
    }
}
```

The styles apply when the viewport is no wider than 768 pixels.

**Range syntax**

Modern media queries support range comparisons.

```css
@media (width >= 768px) {
    .container {
        max-width: 720px;
    }
}

@media (width >= 768px) and (width < 1200px) {
    .sidebar {
        width: 220px;
    }
}
```

**Combining conditions**

```css
@media (min-width: 768px) and (orientation: landscape) {
    .layout {
        display: grid;
        grid-template-columns: 1fr 2fr;
    }
}
```

**Multiple conditions**

```css
@media (max-width: 600px), (orientation: portrait) {
    .navigation {
        flex-direction: column;
    }
}
```

The comma works as a logical OR between media queries.

# 🗁 Responsive Breakpoints

Breakpoints are viewport widths at which a layout changes to accommodate available space.

There are no universally correct breakpoint values. Choose breakpoints according to the content and layout requirements.

Common starting points:

| Breakpoint | Typical use |
|---|---|
| Below `576px` | Small mobile screens |
| `576px` and above | Larger mobile screens |
| `768px` and above | Tablets |
| `992px` and above | Small laptops |
| `1200px` and above | Desktop screens |
| `1400px` and above | Large desktop screens |

These values are conventions, not mandatory CSS standards.

Example:

```css
/* Small screens */
.container {
    width: 100%;
    padding: 12px;
}

/* Tablets */
@media (min-width: 768px) {
    .container {
        max-width: 720px;
        margin-inline: auto;
    }
}

/* Laptops */
@media (min-width: 992px) {
    .container {
        max-width: 960px;
    }
}

/* Desktops */
@media (min-width: 1200px) {
    .container {
        max-width: 1140px;
    }
}

/* Large desktops */
@media (min-width: 1400px) {
    .container {
        max-width: 1320px;
    }
}
```

**Content-driven breakpoints**

Rather than selecting breakpoints only because they are common device widths:

* Resize the browser gradually.
* Identify where content becomes cramped.
* Find where navigation stops fitting.
* Check where columns become too narrow.
* Add a breakpoint where the design needs to change.

This produces more robust responsive layouts.

# 🗁 Fluid Widths and Flexible Units

Fixed widths can cause horizontal scrolling on smaller screens.

Avoid:

```css
.container {
    width: 1200px;
}
```

Prefer:

```css
.container {
    width: 90%;
    max-width: 1200px;
    margin-inline: auto;
}
```

Useful flexible units include:

| Unit | Description |
|---|---|
| `%` | Relative to a relevant containing dimension |
| `vw` | Percentage of viewport width |
| `vh` | Percentage of viewport height |
| `dvw` | Percentage of dynamic viewport width |
| `dvh` | Percentage of dynamic viewport height |
| `rem` | Relative to the root font size |
| `em` | Relative to the element's font size, depending on the property |
| `fr` | Fraction of available space in CSS Grid |

Example:

```css
.hero {
    width: 90%;
    min-height: 60vh;
    margin-inline: auto;
}
```

**Using min(), max(), and clamp()**

These CSS functions help create flexible dimensions.

```css
.container {
    width: min(90%, 1200px);
    margin-inline: auto;
}
```

The container uses the smaller of 90% of its containing block or 1200 pixels.

```css
.hero {
    min-height: max(400px, 60vh);
}
```

The minimum height is whichever value is larger.

```css
.heading {
    font-size: clamp(2rem, 5vw, 4rem);
}
```

The font size:

* Does not go below `2rem`.
* Scales with viewport width.
* Does not exceed `4rem`.

These functions reduce the need for multiple media queries.

# 🗁 Responsive Typography

Responsive typography ensures that text remains readable across different screen sizes.

Avoid unnecessarily large fixed font sizes.

```css
h1 {
    font-size: 48px;
}
```

A fluid alternative:

```css
h1 {
    font-size: clamp(2rem, 5vw, 4rem);
    line-height: 1.15;
}
```

**Fluid body text**

```css
body {
    font-size: clamp(1rem, 1.2vw, 1.125rem);
    line-height: 1.6;
}
```

**Responsive heading system**

```css
:root {
    --font-xs: 0.75rem;
    --font-sm: 0.875rem;
    --font-md: 1rem;
    --font-lg: clamp(1.25rem, 2vw, 1.5rem);
    --font-xl: clamp(1.75rem, 4vw, 3rem);
    --font-2xl: clamp(2rem, 5vw, 4rem);
}

h1 {
    font-size: var(--font-2xl);
}

h2 {
    font-size: var(--font-xl);
}

h3 {
    font-size: var(--font-lg);
}
```

**Readable line lengths**

Long lines can reduce reading comfort on large displays.

```css
.article {
    max-width: 70ch;
    margin-inline: auto;
}
```

The `ch` unit is based on the width of the `0` character in the current font.

It is useful for controlling readable text line lengths.

# 🗁 Responsive Images

Responsive images adapt to the dimensions of their containers.

Basic responsive image:

```css
img {
    max-width: 100%;
    height: auto;
    display: block;
}
```

This prevents images from exceeding their container width while preserving their aspect ratio.

**Object-fit**

The `object-fit` property controls how replaced content, such as images, fits within its dimensions.

```css
.image {
    width: 100%;
    height: 250px;
    object-fit: cover;
}
```

Common values:

| Value | Description |
|---|---|
| `fill` | Stretches content to fill the box |
| `contain` | Fits the entire content inside the box |
| `cover` | Fills the box while preserving aspect ratio, potentially cropping |
| `none` | Uses the content's intrinsic size |
| `scale-down` | Uses the smaller result of `none` or `contain` |

**Object-position**

```css
.image {
    width: 100%;
    height: 300px;
    object-fit: cover;
    object-position: center top;
}
```

This controls which part of the image remains visible when cropping occurs.

**Picture element**

The HTML `<picture>` element allows different image sources to be selected based on media conditions.

```html
<picture>
    <source
        media="(max-width: 600px)"
        srcset="images/mobile-banner.webp"
    >

    <source
        media="(max-width: 1024px)"
        srcset="images/tablet-banner.webp"
    >

    <img
        src="images/desktop-banner.webp"
        alt="Website banner"
    >
</picture>
```

The browser selects an appropriate source according to the supported conditions.

**Srcset and sizes**

The `srcset` and `sizes` attributes allow browsers to select suitable image resources.

```html
<img
    src="images/photo-800.jpg"
    srcset="
        images/photo-400.jpg 400w,
        images/photo-800.jpg 800w,
        images/photo-1200.jpg 1200w
    "
    sizes="
        (max-width: 600px) 100vw,
        (max-width: 1000px) 80vw,
        800px
    "
    alt="Landscape photograph"
>
```

This allows the browser to choose an image based on the available display size and resource density.

# 🗁 Responsive Background Images

Background images can be adjusted using CSS.

```css
.hero {
    min-height: 400px;
    background-image: url("images/hero.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
}
```

**Different background images for different screens**

```css
.hero {
    background-image: url("images/desktop.jpg");
    background-size: cover;
    background-position: center;
}

@media (max-width: 600px) {
    .hero {
        background-image: url("images/mobile.jpg");
    }
}
```

Use this approach when mobile and desktop compositions require different imagery.

# 🗁 Responsive Layouts with Flexbox

Flexbox is useful for layouts that need flexible alignment and wrapping.

```css
.container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.item {
    flex: 1 1 250px;
}
```

Each item can grow, shrink, and wrap according to the available space.

**Responsive navigation**

```html
<nav class="navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
    <a href="/services">Services</a>
    <a href="/contact">Contact</a>
</nav>
```

```css
.navigation {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
}

@media (max-width: 600px) {
    .navigation {
        flex-direction: column;
        align-items: stretch;
    }
}
```

**Responsive card layout**

```css
.cards {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.card {
    flex: 1 1 280px;
    min-width: 0;
}
```

Flexbox handles the available space and wraps cards when necessary.

# 🗁 Responsive Layouts with CSS Grid

CSS Grid is useful for responsive two-dimensional layouts.

**Auto-fit and minmax**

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

This automatically adjusts the number of columns based on available space.

**Auto-fill**

```css
.grid {
    display: grid;
    grid-template-columns: repeat(
        auto-fill,
        minmax(200px, 1fr)
    );
    gap: 16px;
}
```

`auto-fill` creates as many tracks as can fit, potentially leaving empty tracks.

**Auto-fit**

```css
.grid {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(200px, 1fr)
    );
    gap: 16px;
}
```

`auto-fit` collapses empty repeated tracks, allowing existing items to expand.

**Responsive page layout**

```css
.layout {
    display: grid;
    grid-template-columns: 1fr;
    gap: 24px;
}

@media (min-width: 900px) {
    .layout {
        grid-template-columns: 250px 1fr;
    }
}
```

The layout changes from one column to a sidebar and content arrangement.

# 🗁 Container Queries

Container queries allow components to respond to the size of their containing element rather than the viewport.

This is useful for reusable components that appear in different layout contexts.

**Defining a query container**

```css
.card-container {
    container-type: inline-size;
}
```

**Writing a container query**

```css
.card {
    display: block;
}

@container (min-width: 500px) {
    .card {
        display: grid;
        grid-template-columns: 200px 1fr;
        gap: 20px;
    }
}
```

When the query container reaches at least 500 pixels of inline size, the card changes its layout.

**Named container**

```css
.sidebar {
    container-type: inline-size;
    container-name: sidebar;
}

.widget {
    display: block;
}

@container sidebar (min-width: 300px) {
    .widget {
        display: grid;
        grid-template-columns: 80px 1fr;
        gap: 12px;
    }
}
```

Named containers make it easier to target a particular container when multiple containers exist.

**Container query units**

CSS provides units based on query container dimensions.

| Unit | Description |
|---|---|
| `cqw` | 1% of query container width |
| `cqh` | 1% of query container height |
| `cqi` | 1% of query container inline size |
| `cqb` | 1% of query container block size |
| `cqmin` | Smaller of `cqi` and `cqb` |
| `cqmax` | Larger of `cqi` and `cqb` |

Example:

```css
.card-title {
    font-size: clamp(1rem, 5cqi, 2rem);
}
```

Container queries complement media queries:

* Use media queries for page-level layout changes.
* Use container queries for component-level layout changes.

# 🗁 Responsive Navigation

Navigation often needs a different arrangement on small screens.

**Desktop navigation**

```css
.navigation {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.navigation-links {
    display: flex;
    gap: 24px;
}
```

**Stacked mobile navigation**

```css
@media (max-width: 768px) {
    .navigation {
        flex-direction: column;
        align-items: stretch;
    }

    .navigation-links {
        flex-direction: column;
        gap: 12px;
    }
}
```

This creates a stacked layout on smaller screens.

For a collapsible mobile navigation menu, JavaScript or an appropriate native HTML interaction pattern may be needed.

# 🗁 Responsive Spacing

Spacing should adapt to available screen space.

```css
.container {
    padding: clamp(16px, 4vw, 48px);
}

.section {
    margin-block: clamp(32px, 6vw, 80px);
}

.card {
    padding: clamp(16px, 2vw, 28px);
}
```

This creates fluid spacing without requiring many breakpoints.

**Spacing variables**

```css
:root {
    --space-1: 4px;
    --space-2: 8px;
    --space-3: 12px;
    --space-4: 16px;
    --space-5: 24px;
    --space-6: 32px;

    --page-padding: clamp(16px, 4vw, 48px);
}

.container {
    padding-inline: var(--page-padding);
}
```

Consistent spacing variables make responsive design easier to maintain.

# 🗁 Responsive Tables

Wide tables can create horizontal overflow on smaller screens.

A common solution is to place the table inside a horizontally scrollable container.

```html
<div class="table-wrapper">
    <table>
        <thead>
            <tr>
                <th>Name</th>
                <th>Email</th>
                <th>Department</th>
                <th>Location</th>
            </tr>
        </thead>

        <tbody>
            <tr>
                <td>Alex</td>
                <td>alex@example.com</td>
                <td>Engineering</td>
                <td>Dhaka</td>
            </tr>
        </tbody>
    </table>
</div>
```

```css
.table-wrapper {
    width: 100%;
    overflow-x: auto;
}

table {
    width: 100%;
    min-width: 600px;
    border-collapse: collapse;
}

th,
td {
    padding: 12px;
    border: 1px solid #ddd;
    text-align: left;
}
```

The table remains readable while users can scroll horizontally when necessary.

For data-heavy applications, alternative mobile presentations may be more usable than forcing a large table into a narrow viewport.

# 🗁 Responsive Forms

Forms should remain usable on different screen sizes.

```css
.form {
    width: min(100%, 600px);
    margin-inline: auto;
    padding: clamp(16px, 4vw, 32px);
}

.form-group {
    display: grid;
    gap: 8px;
    margin-bottom: 16px;
}

.form input,
.form select,
.form textarea,
.form button {
    width: 100%;
    box-sizing: border-box;
    padding: 12px;
}
```

**Responsive form columns**

```css
.form-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 16px;
}

@media (min-width: 700px) {
    .form-grid {
        grid-template-columns: repeat(2, 1fr);
    }
}
```

The form uses one column on narrow screens and two columns on wider screens.

# 🗁 Responsive Display Properties

CSS display values can be changed at different breakpoints.

```css
.desktop-only {
    display: block;
}

.mobile-only {
    display: none;
}

@media (max-width: 600px) {
    .desktop-only {
        display: none;
    }

    .mobile-only {
        display: block;
    }
}
```

Use responsive visibility carefully.

Hiding content visually does not automatically remove it from the accessibility tree or prevent assistive technologies from accessing it.

Avoid hiding important content simply to make a layout fit.

# 🗁 Orientation and Pointer Media Queries

Responsive interfaces can adapt to input capabilities and screen orientation.

**Orientation**

```css
@media (orientation: landscape) {
    .hero {
        min-height: 70vh;
    }
}

@media (orientation: portrait) {
    .hero {
        min-height: 50vh;
    }
}
```

**Hover capability**

```css
@media (hover: hover) {
    .button:hover {
        background-color: #1d4ed8;
    }
}
```

This applies hover-specific styling when the primary input mechanism supports hovering.

**Pointer accuracy**

```css
@media (pointer: coarse) {
    .button {
        min-height: 44px;
        padding-inline: 20px;
    }
}
```

Coarse pointers, such as touch input, benefit from larger interactive targets.

Do not rely exclusively on hover to reveal important content.

# 🗁 Reduced Motion Preferences

Some users prefer reduced motion because of accessibility needs or personal preferences.

The `prefers-reduced-motion` media feature detects this operating-system preference.

```css
.animated-card {
    transition: transform 300ms ease;
}

.animated-card:hover {
    transform: translateY(-5px);
}

@media (prefers-reduced-motion: reduce) {
    .animated-card {
        transition: none;
    }

    .animated-card:hover {
        transform: none;
    }
}
```

Respecting reduced-motion preferences improves accessibility.

# 🗁 Dark Mode and Color Scheme

Responsive design also considers user preferences beyond viewport size.

The `prefers-color-scheme` media feature detects the preferred color scheme.

```css
:root {
    color-scheme: light;
    --background: #ffffff;
    --text: #1e293b;
}

body {
    background-color: var(--background);
    color: var(--text);
}

@media (prefers-color-scheme: dark) {
    :root {
        color-scheme: dark;
        --background: #0f172a;
        --text: #f8fafc;
    }
}
```

A website can use this feature to provide a suitable color scheme.

# 🗁 Viewport Units and Mobile Browsers

Traditional viewport units include:

* `vw`
* `vh`
* `vmin`
* `vmax`

Mobile browsers can show and hide browser interface controls while scrolling. This can make traditional viewport-height calculations behave differently from what developers expect.

Modern CSS provides dynamic viewport units.

| Unit | Description |
|---|---|
| `svh` | Small viewport height |
| `lvh` | Large viewport height |
| `dvh` | Dynamic viewport height |
| `svw` | Small viewport width |
| `lvw` | Large viewport width |
| `dvw` | Dynamic viewport width |

Example:

```css
.hero {
    min-height: 100vh;
    min-height: 100dvh;
}
```

The second declaration provides a dynamic viewport-height value where supported, while the first serves as a fallback.

Use viewport units thoughtfully, especially for mobile full-screen layouts.

# 🗁 Box Sizing for Responsive Layouts

The `box-sizing` property determines how element dimensions are calculated.

Using `content-box`, padding and borders are added outside the declared width.

Using `border-box`, padding and borders are included within the declared width.

A common global reset:

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}
```

Example:

```css
.container {
    width: 100%;
    padding: 20px;
    border: 2px solid #333;
}
```

With `border-box`, the container's total rendered width remains 100%.

This makes responsive layouts more predictable.

# 🗁 Preventing Horizontal Overflow

Unwanted horizontal scrolling is a common responsive design problem.

Potential causes include:

* Fixed-width elements.
* Images larger than their containers.
* Long unbreakable text.
* Grid tracks with large intrinsic minimum sizes.
* Flex items that cannot shrink.
* Absolutely positioned elements extending beyond the viewport.
* Large margins or padding.
* Tables and code blocks with wide content.

**Prevent image overflow**

```css
img,
video,
iframe {
    max-width: 100%;
}
```

**Allow long text to wrap**

```css
.text {
    overflow-wrap: anywhere;
}
```

**Allow flex items to shrink**

```css
.flex-item {
    min-width: 0;
}
```

**Control grid minimum sizes**

```css
.grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
}
```

**Control container width**

```css
.container {
    width: min(100% - 32px, 1200px);
    margin-inline: auto;
}
```

Avoid using `overflow-x: hidden` as the first solution. It can conceal the real cause and clip important content.

# 🗁 Complete Responsive Website Layout

The following example combines several responsive techniques.

**HTML**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Responsive Website</title>

    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <div class="container header-content">
            <a href="/" class="logo">MyWebsite</a>

            <nav class="navigation">
                <a href="#home">Home</a>
                <a href="#about">About</a>
                <a href="#services">Services</a>
                <a href="#contact">Contact</a>
            </nav>
        </div>
    </header>

    <main>
        <section class="hero container" id="home">
            <div class="hero-content">
                <h1>Build Better Websites</h1>
                <p>
                    Create responsive experiences for every screen.
                </p>

                <a href="#services" class="button">
                    Explore Services
                </a>
            </div>

            <img
                src="images/hero.jpg"
                alt="Modern workspace"
            >
        </section>

        <section class="services container" id="services">
            <h2>Our Services</h2>

            <div class="cards">
                <article class="card">
                    <h3>Web Development</h3>
                    <p>Build modern web applications.</p>
                </article>

                <article class="card">
                    <h3>UI Design</h3>
                    <p>Create intuitive user interfaces.</p>
                </article>

                <article class="card">
                    <h3>Consulting</h3>
                    <p>Improve your development workflow.</p>
                </article>
            </div>
        </section>
    </main>

    <footer class="footer" id="contact">
        <p>Copyright 2026 MyWebsite</p>
    </footer>

</body>
</html>
```

**CSS**

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}

:root {
    --primary: #2563eb;
    --text: #1e293b;
    --background: #ffffff;
    --surface: #f1f5f9;

    --page-width: 1200px;
    --page-padding: clamp(16px, 4vw, 32px);
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    color: var(--text);
    background: var(--background);
    line-height: 1.6;
}

.container {
    width: min(100% - 32px, var(--page-width));
    margin-inline: auto;
}

.header {
    padding: 16px 0;
    background: var(--surface);
}

.header-content {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
}

.logo {
    font-size: 1.5rem;
    font-weight: bold;
    color: var(--text);
    text-decoration: none;
}

.navigation {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.navigation a {
    color: var(--text);
    text-decoration: none;
}

.hero {
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    gap: 40px;
    padding-block: 64px;
}

.hero h1 {
    font-size: clamp(2rem, 5vw, 3.5rem);
    line-height: 1.1;
}

.hero img {
    width: 100%;
    height: 350px;
    object-fit: cover;
    border-radius: 12px;
}

.button {
    display: inline-block;
    padding: 12px 24px;
    background: var(--primary);
    color: white;
    text-decoration: none;
    border-radius: 6px;
}

.services {
    padding-block: 48px;
}

.cards {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(min(100%, 250px), 1fr)
    );
    gap: 20px;
}

.card {
    padding: var(--page-padding);
    background: var(--surface);
    border-radius: 10px;
}

.footer {
    padding: 24px;
    text-align: center;
    background: var(--surface);
}

@media (max-width: 768px) {
    .header-content {
        flex-direction: column;
        align-items: flex-start;
    }

    .navigation {
        gap: 12px;
    }

    .hero {
        grid-template-columns: 1fr;
        padding-block: 40px;
    }

    .hero img {
        height: 260px;
    }
}

@media (max-width: 480px) {
    .navigation {
        flex-direction: column;
    }

    .hero {
        gap: 24px;
    }

    .hero img {
        height: 220px;
    }
}
```

This example demonstrates:

* Mobile-first responsive adjustments.
* Flexible containers.
* CSS Grid.
* Fluid typography.
* Responsive images.
* Flexible card layouts.
* Media queries.
* Consistent spacing.
* Box sizing.

# 🗁 Responsive Design Testing

Responsive testing verifies that a website works across different viewport sizes and input methods.

**Browser developer tools**

Use browser developer tools to:

* Enable device emulation.
* Change viewport width and height.
* Test portrait and landscape orientations.
* Inspect computed CSS properties.
* Identify overflowing elements.
* Test touch-oriented interactions.
* Inspect media query activation.

**Manual testing**

Test at several viewport sizes rather than checking only one mobile and one desktop preset.

Useful test categories:

| Test category | What to verify |
|---|---|
| Small mobile | Text, navigation, and buttons fit |
| Large mobile | Content spacing and card layouts |
| Tablet | Multi-column transitions |
| Laptop | Sidebar and content proportions |
| Desktop | Maximum container width and readability |
| Large display | Excessive line lengths and stretched layouts |

**Responsive testing checklist**

* [ ] Viewport meta tag is present.
* [ ] No unintended horizontal scrolling.
* [ ] Images scale correctly.
* [ ] Text remains readable.
* [ ] Navigation is usable.
* [ ] Buttons and controls have adequate touch targets.
* [ ] Forms remain usable.
* [ ] Tables have an appropriate overflow strategy.
* [ ] Layouts work in portrait and landscape.
* [ ] Sticky and fixed elements behave correctly.
* [ ] Content is not hidden or clipped.
* [ ] Keyboard navigation works.
* [ ] Reduced-motion preferences are respected.
* [ ] Color contrast remains sufficient.

# 🗁 Accessibility Considerations

Responsive design should preserve accessibility across different screen sizes.

Important practices:

* Use semantic HTML elements.
* Keep content in a logical reading order.
* Do not rely exclusively on visual position to communicate meaning.
* Support keyboard navigation.
* Provide visible focus indicators.
* Use sufficiently large interactive targets.
* Avoid horizontal scrolling for ordinary text content.
* Maintain readable font sizes and line spacing.
* Respect reduced-motion preferences.
* Avoid hiding important content at smaller breakpoints.
* Ensure zooming and text resizing do not break the interface.
* Maintain adequate color contrast.

A responsive interface should adapt to users, not force users to adapt to the interface.

# 🗁 Common Responsive Design Mistakes

* Forgetting the viewport meta tag.
* Using fixed pixel widths for major layout containers.
* Designing only for popular device dimensions.
* Adding too many arbitrary breakpoints.
* Using desktop-first styles without considering mobile constraints.
* Forgetting `box-sizing: border-box`.
* Allowing images to overflow their containers.
* Using fixed heights for content that can grow.
* Ignoring long text and unbreakable content.
* Hiding essential information on mobile screens.
* Relying exclusively on hover interactions.
* Using `overflow-x: hidden` to conceal layout problems.
* Ignoring tablet and intermediate viewport sizes.
* Overusing media queries where Grid, Flexbox, or `clamp()` would be simpler.
* Failing to test actual browser behavior.
* Ignoring accessibility and touch interaction.

# 🗁 Best Practices

* Use a mobile-first approach for new projects.
* Include the viewport meta tag.
* Prefer fluid widths and flexible layouts.
* Use CSS Grid and Flexbox for responsive structures.
* Choose breakpoints based on content requirements.
* Use `min()`, `max()`, and `clamp()` for fluid sizing.
* Apply `max-width: 100%` to images and other media.
* Use `minmax()` and `auto-fit` for flexible grid layouts.
* Use container queries for reusable components.
* Prefer logical properties for writing-mode-independent layouts.
* Keep text line lengths readable.
* Avoid unnecessary fixed heights.
* Test intermediate screen widths.
* Check keyboard and touch interactions.
* Respect user accessibility preferences.
* Keep responsive CSS organized and maintainable.

# 🗁 Key Takeaways

* Responsive design adapts interfaces to different viewport sizes and user environments.
* Fluid layouts use flexible dimensions instead of relying entirely on fixed widths.
* The viewport meta tag is essential for correct mobile rendering.
* Mobile-first design starts with small-screen styles and progressively enhances larger layouts.
* Media queries apply styles according to viewport and device characteristics.
* Breakpoints should be selected according to content requirements.
* Flexbox and Grid provide flexible responsive layout systems.
* `clamp()`, `min()`, and `max()` simplify fluid dimensions.
* Responsive images use flexible sizing, `srcset`, `sizes`, and the `<picture>` element.
* Container queries allow components to adapt to their parent containers.
* Logical properties support different writing directions.
* Accessibility must be considered at every viewport size.
* Responsive testing should cover different screen sizes, orientations, and input methods.

# 🗁 Further Learning

* [MDN — Responsive Web Design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
* [MDN — CSS Media Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries)
* [MDN — Using Media Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries)
* [MDN — CSS Container Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_size_and_style_queries)
* [MDN — Responsive Images](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images)
* [MDN — CSS Flexible Box Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
* [MDN — CSS Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
* [web.dev — Learn Responsive Design](https://web.dev/learn/design/)
* [web.dev — Responsive Images](https://web.dev/learn/images/responsive-images/)
