# Font Optimization

Font optimization is the process of improving how web fonts are loaded, delivered, rendered, and displayed in a web application.

Typography is an important part of frontend design. However, loading too many font files, unnecessary font weights, or large font families can increase network requests and delay text rendering.

Poor font loading strategies can also cause:

* Flash of Invisible Text (FOIT).
* Flash of Unstyled Text (FOUT).
* Layout shifts.
* Increased page loading time.
* Unnecessary bandwidth consumption.

Font optimization helps maintain visual consistency while improving loading performance and user experience.

# 🗁 Understanding Web Fonts

A web font is a font file downloaded by a browser and used to render text on a webpage.

Common web font formats include:

| Format | Description |
| --- | --- |
| WOFF | Compressed web font format |
| WOFF2 | Modern, highly compressed web font format |
| TTF | TrueType font format |
| OTF | OpenType font format |
| EOT | Legacy Embedded OpenType format |

**WOFF2**

WOFF2 is generally the preferred format for modern web applications.

Advantages:

* Efficient compression.
* Smaller file sizes than traditional font formats.
* Broad support in modern browsers.
* Suitable for self-hosted web fonts.

Example:

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
}
```

For modern browser targets, WOFF2 is usually sufficient. Additional formats should only be included when the application's browser support requirements justify them.

# 🗁 System Fonts vs Web Fonts

There are two common ways to provide typography.

**System fonts**

System fonts are already installed on the user's operating system.

Example:

```css
body {
  font-family:
    Arial,
    Helvetica,
    sans-serif;
}
```

Advantages:

* No additional font download.
* Fast initial rendering.
* Simple implementation.
* Native platform appearance.

Disadvantages:

* Appearance may differ between operating systems.
* Limited control over typography consistency.
* The exact font may not exist on every device.

**Web fonts**

Web fonts are downloaded from a server or font provider.

Example:

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
}

body {
  font-family: "Inter", sans-serif;
}
```

Advantages:

* Consistent typography across supported platforms.
* Greater design flexibility.
* Access to custom font families.
* Better control over branding.

Disadvantages:

* Additional network requests.
* Increased resource transfer.
* Potential text rendering delays.
* Possible layout shifts.

# 🗁 Font Weights and Styles

Font families commonly provide multiple weights and styles.

Typical font weights include:

| Weight | Name |
| ---: | --- |
| 100 | Thin |
| 200 | Extra Light |
| 300 | Light |
| 400 | Regular |
| 500 | Medium |
| 600 | Semi Bold |
| 700 | Bold |
| 800 | Extra Bold |
| 900 | Black |

Each separate font file can increase the amount of data transferred.

For example, loading regular, medium, semibold, bold, and italic versions separately can create unnecessary overhead if the application uses only a few of them.

Register only the weights and styles actually required.

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
}

@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-semibold.woff2") format("woff2");
  font-weight: 600;
  font-style: normal;
}

@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-bold.woff2") format("woff2");
  font-weight: 700;
  font-style: normal;
}
```

Now the browser can select the appropriate font file based on the requested weight.

# 🗁 Variable Fonts

A variable font contains multiple design variations within a single font file.

Instead of downloading separate files for every weight, a variable font can provide a continuous range of supported values.

Example:

```css
@font-face {
  font-family: "Inter Variable";
  src: url("/fonts/inter-variable.woff2") format("woff2");
  font-weight: 100 900;
  font-style: normal;
}

body {
  font-family: "Inter Variable", sans-serif;
  font-weight: 400;
}

.heading {
  font-weight: 750;
}
```

The `font-weight` descriptor declares the supported weight range.

Variable fonts can also support other axes, including:

* Width (`wdth`).
* Slant (`slnt`).
* Italic (`ital`).
* Optical size (`opsz`).

Example:

```css
.heading {
  font-variation-settings:
    "wght" 750,
    "wdth" 95;
}
```

Use standard CSS properties such as `font-weight`, `font-stretch`, and `font-style` when they provide the required control. Use `font-variation-settings` for lower-level access to variation axes.

Advantages:

* Fewer font files.
* Flexible typography.
* Fine-grained control.
* Potentially reduced network overhead.

However, a variable font is not automatically smaller than every collection of static fonts. Compare actual file sizes and usage requirements.

# 🗁 Font Subsetting

Font subsetting removes unused characters from a font file.

A complete font may contain thousands of glyphs for multiple languages and writing systems.

If an application only requires a particular character set, loading every glyph may be unnecessary.

For example, an English-language application may not need every glyph included in a font that supports many writing systems.

A subset can reduce file size considerably.

Common subsets include:

* Latin.
* Latin Extended.
* Cyrillic.
* Greek.
* Arabic.
* Devanagari.
* Bengali.

Bengali websites should ensure that the selected font includes the necessary Bengali glyphs and shaping support.

Font subsetting must preserve the characters and glyphs required by the application's actual content. Avoid removing characters that may appear dynamically.

# 🗁 Font Loading with @font-face

The CSS `@font-face` rule registers a custom font.

Example:

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: "Inter", Arial, sans-serif;
}
```

Important descriptors:

**font-family**

Defines the name used to reference the registered font.

**src**

Specifies the font resource location.

**font-weight**

Defines the weight or weight range supported by the font file.

**font-style**

Defines the supported style, such as normal or italic.

**font-display**

Controls how the browser handles text rendering while the font is loading.

# 🗁 Understanding font-display

The `font-display` descriptor controls the font loading behavior.

Common values include:

**auto**

Allows the browser to use its default font display strategy.

**block**

Uses a short block period during which text may remain invisible while the font loads, followed by a fallback period.

**swap**

Displays fallback text immediately and swaps to the custom font when it becomes available.

**fallback**

Uses a very short block period and a limited swap period.

**optional**

Allows the browser to use the custom font only when it becomes available within a short initial period. The browser may decide not to swap it in for the current page load.

Example:

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter.woff2") format("woff2");
  font-display: swap;
}
```

For many applications, `swap` is a practical default because users can read content immediately.

However, switching from a fallback font to a custom font may change text dimensions. This can still cause layout shifts.

# 🗁 FOIT and FOUT

Two common font loading behaviors are FOIT and FOUT.

**FOIT — Flash of Invisible Text**

FOIT occurs when text remains invisible while the browser waits for a custom font.

The user may see blank spaces where text should appear.

Potential problems:

* Content appears unavailable.
* Users cannot immediately read important text.
* Perceived loading performance decreases.

**FOUT — Flash of Unstyled Text**

FOUT occurs when the browser initially displays text using a fallback font and later replaces it with the custom font.

Potential problems:

* Typography changes after loading.
* Text wrapping may change.
* Layout shifts may occur.

Using `font-display: swap` favors immediate text visibility, but font metric adjustments may still be necessary to reduce layout changes.

# 🗁 Font Preloading

Preloading allows the browser to discover and download an important resource earlier.

For a font required immediately above the fold:

```html
<link
  rel="preload"
  href="/fonts/inter-regular.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

Important details:

* `rel="preload"` requests the resource early.
* `as="font"` identifies the resource type.
* `type="font/woff2"` describes the resource format.
* `crossorigin` is required for font preload requests, including same-origin font preloads, to ensure the request uses the appropriate CORS mode.

Preload only fonts that are genuinely important for initial rendering.

Preloading every font weight and style can compete with other critical resources.

# 🗁 Font Fallback Strategies

Always define fallback fonts.

Example:

```css
body {
  font-family:
    "Inter",
    Arial,
    Helvetica,
    sans-serif;
}
```

If the primary font is unavailable, the browser selects the next available font.

For system UI typography:

```css
body {
  font-family:
    system-ui,
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    sans-serif;
}
```

A good fallback strategy should consider:

* Similar visual appearance.
* Similar character widths.
* Appropriate language coverage.
* Readability.
* Availability across operating systems.

# 🗁 Reducing Font Layout Shifts

Different fonts have different metrics.

For example, a heading may occupy two lines with a fallback font but only one line with the custom font.

This can move surrounding content when the font changes.

Several techniques help reduce these shifts.

**Use metric-compatible fallback fonts**

Choose a fallback font with dimensions similar to the primary font.

**Use font metric overrides**

CSS supports descriptors that adjust font metrics for a registered font face.

Example:

```css
@font-face {
  font-family: "Inter Fallback";
  src: local("Arial");

  size-adjust: 100%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}
```

These values are illustrative and should be measured against the actual primary font.

**Use font-size-adjust**

The `font-size-adjust` property can help preserve perceived lowercase character size when fallback fonts are used.

```css
body {
  font-family: "Inter", Arial, sans-serif;
  font-size-adjust: 0.52;
}
```

Choose a suitable value based on the font's metrics.

**Reserve layout space**

Use predictable dimensions and layout constraints for important text containers where appropriate.

Avoid fixed heights that clip text when font metrics change.

# 🗁 Google Fonts Optimization

Google Fonts provides hosted web fonts.

Example:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />

<link
  rel="preconnect"
  href="https://fonts.gstatic.com"
  crossorigin
/>

<link
  href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap"
  rel="stylesheet"
/>
```

The request asks for the Inter font with three weights.

Optimization considerations:

* Request only the required font family.
* Request only the required weights.
* Avoid unnecessary font variants.
* Use `display=swap` where appropriate.
* Preconnect to external font origins when they are important resources.

Self-hosting fonts is another option. It provides more control over file delivery, caching, and privacy requirements.

# 🗁 Font Optimization in React

React applications use standard CSS font loading techniques.

A simple project structure:

```text
src/
├── assets/
│   └── fonts/
│       ├── inter-regular.woff2
│       ├── inter-semibold.woff2
│       └── inter-bold.woff2
├── styles/
│   └── fonts.css
└── App.jsx
```

Define the fonts:

```css
@font-face {
  font-family: "Inter";
  src: url("../assets/fonts/inter-regular.woff2")
    format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Inter";
  src: url("../assets/fonts/inter-semibold.woff2")
    format("woff2");
  font-weight: 600;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Inter";
  src: url("../assets/fonts/inter-bold.woff2")
    format("woff2");
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}
```

Import the stylesheet:

```jsx
import "./styles/fonts.css";

export default function App() {
  return (
    <main>
      <h1>Frontend Performance</h1>
      <p>Optimized typography improves user experience.</p>
    </main>
  );
}
```

For production, verify that the bundler emits the font assets correctly and that the generated URLs are valid.

# 🗁 Font Optimization in Next.js

Next.js provides `next/font` for self-hosting and optimizing fonts.

It supports local fonts and Google Fonts.

**Using Google Fonts**

```jsx
import { Inter } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  weight: ["400", "600", "700"],
  display: "swap",
});

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body className={inter.className}>
        {children}
      </body>
    </html>
  );
}
```

Next.js downloads and self-hosts the font assets during the build process.

This avoids requiring browsers to request the font directly from Google Fonts at runtime.

**Using local fonts**

```jsx
import localFont from "next/font/local";

const inter = localFont({
  src: [
    {
      path: "./fonts/inter-regular.woff2",
      weight: "400",
      style: "normal",
    },
    {
      path: "./fonts/inter-semibold.woff2",
      weight: "600",
      style: "normal",
    },
    {
      path: "./fonts/inter-bold.woff2",
      weight: "700",
      style: "normal",
    },
  ],
  display: "swap",
});

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body className={inter.className}>
        {children}
      </body>
    </html>
  );
}
```

For the App Router, fonts can be configured in the root layout and applied globally.

**Using CSS variables**

```jsx
import { Inter } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  variable: "--font-inter",
});

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body className={inter.variable}>
        {children}
      </body>
    </html>
  );
}
```

Then use the variable in CSS:

```css
body {
  font-family: var(--font-inter), sans-serif;
}
```

This approach is useful when integrating fonts with a design system or Tailwind CSS.

# 🗁 Font Optimization with Tailwind CSS

Tailwind CSS provides font family and font weight utilities.

Example:

```html
<h1 class="font-sans font-bold">
  Frontend Performance
</h1>

<p class="font-medium">
  Optimized typography improves readability.
</p>
```

In Tailwind CSS v4, custom font families can be defined using `@theme`.

```css
@import "tailwindcss";

@theme {
  --font-inter: "Inter", sans-serif;
}
```

Use the generated utility:

```html
<h1 class="font-inter font-bold">
  Frontend Performance
</h1>
```

If the font file is self-hosted, define it separately:

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter.woff2") format("woff2");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

@import "tailwindcss";

@theme {
  --font-inter: "Inter", sans-serif;
}
```

The declared weight range should match the actual font file. The example assumes a variable font supporting weights from 100 through 900.

# 🗁 Font Caching

Fonts are static assets that can benefit from HTTP caching.

For versioned font files:

```http
Cache-Control: public, max-age=31536000, immutable
```

Example:

```text
/fonts/inter-a82f1.woff2
```

When the font changes, generate a new filename or URL.

This allows browsers and CDNs to reuse previously downloaded font files without repeatedly checking for updates.

For frequently changing font URLs, use appropriate cache lifetimes and revalidation.

# 🗁 Measuring Font Performance

Font optimization should be verified through browser developer tools.

**Network panel**

Inspect:

* Font requests.
* Font file sizes.
* Request priorities.
* Download duration.
* Cache behavior.
* Duplicate font downloads.

Filter requests by the Font resource type.

**Performance panel**

Record page loading and inspect:

* Font resource discovery.
* Text rendering.
* Layout shifts.
* Long tasks.
* Rendering delays.

**Lighthouse**

Run a Lighthouse audit to investigate:

* Font loading behavior.
* Render-blocking resources.
* Layout shifts.
* Overall loading performance.

**Coverage**

Chrome DevTools Coverage can help identify unused CSS. However, it does not directly tell you which glyphs inside a font file are unused.

Use font analysis and subsetting tools when investigating unused glyphs.

# 🗁 Common Font Optimization Mistakes

**Loading too many font families**

Multiple families increase the number of resources and maintenance complexity.

Use a small, consistent typography system.

**Loading unnecessary weights**

Requesting every available weight when only three are used wastes bandwidth.

Load only required weights or use an appropriately sized variable font.

**Ignoring font-display**

The default font display behavior may not provide the desired user experience.

Choose a suitable strategy explicitly.

**Preloading every font**

Excessive preloading competes with critical images, stylesheets, and scripts.

Preload only fonts needed for initial rendering.

**Using oversized font files**

A font containing many unnecessary glyphs may increase transfer size.

Consider subsetting where language and content requirements permit.

**Ignoring fallback fonts**

A missing or poorly configured fallback can make text rendering inconsistent.

Always define sensible fallback families.

**Using variable fonts without measuring them**

A variable font can simplify font management, but its file may still be large.

Compare actual transfer sizes.

**Ignoring language support**

A Latin-only font cannot correctly render all Bengali or other language characters.

Choose appropriate font coverage and verify shaping behavior.

# 🗁 Best Practices

* Prefer WOFF2 for modern web applications.
* Use system fonts when custom typography is unnecessary.
* Load only required font families, weights, and styles.
* Consider variable fonts when they reduce overall resource cost.
* Subset fonts when unused glyphs can safely be removed.
* Define `font-display` intentionally.
* Use sensible fallback font stacks.
* Preload only critical fonts.
* Avoid unnecessary external font requests.
* Use `next/font` in Next.js applications where appropriate.
* Apply long-lived caching to versioned font assets.
* Measure font file sizes and rendering behavior.
* Ensure fonts support all required languages.
* Test layout stability during font loading.

# 🗁 Practical Exercises

**Exercise: Inspect font loading**

Create a webpage using three different font weights.

Open Chrome DevTools and inspect:

* Number of font requests.
* Font file sizes.
* Download times.
* Request priorities.

Remove unused weights and compare the results.

**Exercise: Compare system fonts and web fonts**

Create two versions of a page:

* One using system fonts.
* One using a custom WOFF2 font.

Compare loading behavior, visual consistency, and layout stability.

**Exercise: Implement font-display**

Test these values:

* `block`.
* `swap`.
* `fallback`.
* `optional`.

Use network throttling to observe how text appears while the font is loading.

**Exercise: Optimize a variable font**

Download a variable font and configure its supported weight range.

Compare its file size with multiple static font files.

Test different font weights and verify that the font renders correctly.

**Exercise: Optimize a Next.js application**

Use `next/font` to configure a local font.

* Register the required weights.
* Apply it in the root layout.
* Test CSS variable integration.
* Inspect generated font assets.
* Verify caching and loading behavior.

**Exercise: Investigate layout shifts**

Create a page with a custom font and a visually different fallback font.

Measure layout shifts during loading.

Adjust fallback metrics and compare the results.

# 🗁 Key Takeaways

* Font optimization reduces unnecessary font downloads and improves text rendering.
* WOFF2 is generally the preferred format for modern browsers.
* System fonts avoid additional font downloads.
* Variable fonts can combine multiple font variations into one resource.
* Font subsetting removes unnecessary glyphs.
* `font-display` controls how text appears while custom fonts load.
* FOIT and FOUT describe different font loading behaviors.
* Preloading can accelerate critical font downloads.
* Fallback fonts and metric adjustments help reduce layout shifts.
* Next.js provides `next/font` for optimized font delivery.
* Tailwind CSS v4 supports custom font families through `@theme`.
* Browser developer tools help identify unnecessary font requests and loading problems.
