# CSS Web Fonts

**Web Fonts** allow websites to use custom typefaces that may not already be installed on a user's device.

Without web fonts, browsers generally rely on locally available fonts and fallback font families.

Web fonts allow developers to maintain consistent typography across different operating systems, browsers, and devices.

CSS provides the `@font-face` rule to load and define custom fonts.

# 🗁 System Fonts vs Web Fonts

| System Fonts | Web Fonts |
| --- | --- |
| Installed on the user's device | Loaded from a font file |
| Usually do not require downloading | Require loading font resources |
| Availability depends on the operating system | Can provide consistent typography across platforms |
| Generally reduce external font requests | Can increase network requests and page weight |

Example of a system font:

```css
body {
  font-family: Arial, sans-serif;
}
```

Example of a web font:

```css
@font-face {
  font-family: "MyCustomFont";
  src: url("/fonts/my-font.woff2") format("woff2");
}

body {
  font-family: "MyCustomFont", sans-serif;
}
```

# 🗁 The @font-face Rule

The `@font-face` rule defines a custom font that the browser can download and use.

Basic syntax:

```css
@font-face {
  font-family: "FontName";
  src: url("font-file.woff2") format("woff2");
}
```

Important descriptors:

| Descriptor | Description |
| --- | --- |
| `font-family` | Defines the name used to reference the font |
| `src` | Specifies the font resource location |
| `font-weight` | Declares the supported font weight or range |
| `font-style` | Declares the supported font style |
| `font-stretch` | Declares the supported width variation |
| `font-display` | Controls how the font is displayed while loading |
| `unicode-range` | Restricts the characters for which the font face is used |
| `font-feature-settings` | Defines low-level OpenType feature settings |
| `font-variation-settings` | Defines low-level variable font axis settings |

# 🗁 Font File Formats

Web fonts are available in several file formats.

| Format | Description |
| --- | --- |
| WOFF | Web Open Font Format |
| WOFF2 | Improved WOFF format with better compression |
| TTF | TrueType Font |
| OTF | OpenType Font |
| EOT | Embedded OpenType, mainly associated with older Internet Explorer versions |

**WOFF2** is generally the preferred format for modern websites because of its efficient compression and broad browser support.

Example:

```css
@font-face {
  font-family: "CustomFont";
  src: url("/fonts/custom-font.woff2") format("woff2");
}
```

# 🗁 Loading Local Font Files

A font file can be stored inside the project's public directory and loaded using `url()`.

Example project structure:

```text
project/
├── public/
│   └── fonts/
│       ├── regular.woff2
│       └── bold.woff2
└── src/
    └── styles.css
```

CSS:

```css
@font-face {
  font-family: "MyFont";
  src: url("/fonts/regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
}

@font-face {
  font-family: "MyFont";
  src: url("/fonts/bold.woff2") format("woff2");
  font-weight: 700;
  font-style: normal;
}

body {
  font-family: "MyFont", sans-serif;
}
```

The browser selects the appropriate font face based on the requested weight and style.

# 🗁 Font Weight Declaration

When using multiple font files, declare their actual weights.

```css
@font-face {
  font-family: "MyFont";
  src: url("/fonts/myfont-regular.woff2") format("woff2");
  font-weight: 400;
}

@font-face {
  font-family: "MyFont";
  src: url("/fonts/myfont-medium.woff2") format("woff2");
  font-weight: 500;
}

@font-face {
  font-family: "MyFont";
  src: url("/fonts/myfont-bold.woff2") format("woff2");
  font-weight: 700;
}
```

Now CSS can request different weights:

```css
body {
  font-family: "MyFont", sans-serif;
  font-weight: 400;
}

h1 {
  font-weight: 700;
}
```

If a requested weight is unavailable, the browser uses font matching to select an available face.

# 🗁 Font Style Declaration

A font family may contain separate normal and italic font files.

```css
@font-face {
  font-family: "MyFont";
  src: url("/fonts/myfont-regular.woff2") format("woff2");
  font-style: normal;
  font-weight: 400;
}

@font-face {
  font-family: "MyFont";
  src: url("/fonts/myfont-italic.woff2") format("woff2");
  font-style: italic;
  font-weight: 400;
}
```

Use the font normally:

```css
body {
  font-family: "MyFont", sans-serif;
}

em {
  font-style: italic;
}
```

# 🗁 Variable Fonts

A variable font contains multiple variations within a single font file.

Instead of loading separate files for every weight, a variable font can support a continuous range of values.

For example:

```css
@font-face {
  font-family: "VariableFont";
  src: url("/fonts/variable-font.woff2") format("woff2");
  font-weight: 100 900;
  font-style: normal;
}

.heading {
  font-family: "VariableFont", sans-serif;
  font-weight: 750;
}
```

The `font-weight` descriptor declares the supported range.

Variable fonts may also support additional axes, such as:

* `wght`: Weight.
* `wdth`: Width.
* `slnt`: Slant.
* `ital`: Italic.
* `opsz`: Optical size.

Advanced control is available through `font-variation-settings`.

```css
.heading {
  font-variation-settings:
    "wght" 750,
    "wdth" 90;
}
```

Prefer high-level properties such as `font-weight`, `font-stretch`, and `font-style` when they provide the required control.

# 🗁 Font Display

The `font-display` descriptor controls how text is rendered while a web font is loading.

```css
@font-face {
  font-family: "MyFont";
  src: url("/fonts/myfont.woff2") format("woff2");
  font-display: swap;
}
```

Available values:

| Value | Behavior |
| --- | --- |
| `auto` | Browser chooses its default behavior |
| `block` | Uses a short block period before displaying fallback text |
| `swap` | Displays fallback text immediately and swaps when the font loads |
| `fallback` | Uses a very short block period and limited swap period |
| `optional` | Gives the browser more freedom to decide whether to use the downloaded font |

**Understanding font swapping**

With `font-display: swap`, users can read text immediately using a fallback font. Once the custom font loads, the browser replaces the fallback.

This improves text visibility but may cause layout shifts if the fallback font has significantly different metrics.

# 🗁 Unicode Range

The `unicode-range` descriptor specifies which Unicode characters a particular font face can be used to render.

This is especially useful for multilingual websites.

```css
@font-face {
  font-family: "MultilingualFont";
  src: url("/fonts/latin.woff2") format("woff2");
  unicode-range: U+0000-00FF;
}

@font-face {
  font-family: "MultilingualFont";
  src: url("/fonts/bengali.woff2") format("woff2");
  unicode-range: U+0980-09FF;
}
```

The browser can use the appropriate font resource for the characters being displayed.

Unicode ranges are useful for reducing unnecessary font downloads when a font family is divided into character subsets.

# 🗁 Google Fonts

Google Fonts provides hosted fonts that developers can include in their websites.

For example, a stylesheet can be loaded through an HTML link:

```html
<link
  rel="preconnect"
  href="https://fonts.googleapis.com"
>

<link
  rel="preconnect"
  href="https://fonts.gstatic.com"
  crossorigin
>

<link
  href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap"
  rel="stylesheet"
>
```

Then use the font in CSS:

```css
body {
  font-family: "Roboto", sans-serif;
}

h1 {
  font-weight: 700;
}
```

Google Fonts can also be integrated using CSS `@import`, although an HTML stylesheet link is generally preferable for loading performance.

# 🗁 Preloading Web Fonts

Preloading allows the browser to discover important font resources earlier.

Use the HTML `preload` link:

```html
<link
  rel="preload"
  href="/fonts/myfont-regular.woff2"
  as="font"
  type="font/woff2"
  crossorigin
>
```

Important attributes:

* `rel="preload"`: Requests an important resource early.
* `as="font"`: Identifies the resource type.
* `type="font/woff2"`: Specifies the expected font format.
* `crossorigin`: Uses the appropriate CORS mode for font fetching, including same-origin font preloads.

Preload only fonts that are critical to the initial page rendering. Preloading too many font files can compete with other important resources.

# 🗁 Font Loading and CORS

Web fonts loaded from another origin are subject to Cross-Origin Resource Sharing (CORS).

For cross-origin font requests, the font server must provide appropriate CORS response headers.

For example:

```http
Access-Control-Allow-Origin: *
```

A server may instead allow specific origins.

Fonts served from the same origin generally do not require cross-origin permission.

# 🗁 Font Loading Performance

Web fonts can affect page loading and rendering performance.

Useful optimization techniques include:

* Prefer WOFF2 for modern browsers.
* Load only the font families actually needed.
* Avoid loading unnecessary weights and styles.
* Use variable fonts when they reduce the total number of font resources.
* Subset fonts when appropriate.
* Use `font-display: swap` or another suitable strategy.
* Preload critical fonts selectively.
* Host fonts locally when appropriate.
* Avoid loading multiple third-party font providers unnecessarily.

# 🗁 Font Fallback and Metric Compatibility

Fallback fonts are important because custom fonts may take time to load or may fail to load.

```css
body {
  font-family:
    "MyCustomFont",
    Arial,
    sans-serif;
}
```

A fallback font with different character widths or vertical metrics can cause layout shifts when the custom font becomes available.

CSS provides font metric override descriptors that can help match fallback font metrics.

```css
@font-face {
  font-family: "AdjustedFallback";
  src: local("Arial");
  size-adjust: 95%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}
```

These descriptors can be used to tune a fallback face to more closely match the intended web font. Their values should be measured or tested rather than copied blindly.

# 🗁 Practical Example

A complete local web font configuration:

```css
@font-face {
  font-family: "SiteFont";
  src: url("/fonts/site-regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "SiteFont";
  src: url("/fonts/site-bold.woff2") format("woff2");
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}

:root {
  --font-family: "SiteFont", Arial, sans-serif;
}

body {
  font-family: var(--font-family);
  font-weight: 400;
  line-height: 1.6;
}

h1,
h2,
h3 {
  font-weight: 700;
}
```

HTML preload:

```html
<link
  rel="preload"
  href="/fonts/site-regular.woff2"
  as="font"
  type="font/woff2"
  crossorigin
>
```

This configuration provides custom typography, fallback support, and an explicit font-loading strategy.

# 🗁 Best Practices

* Prefer WOFF2 for modern web font delivery.
* Use `@font-face` for locally hosted custom fonts.
* Declare the correct font weight and style.
* Use variable fonts when appropriate.
* Choose a suitable `font-display` strategy.
* Preload only critical font files.
* Provide reliable fallback fonts.
* Use `unicode-range` for multilingual font subsets when beneficial.
* Optimize font files and avoid unnecessary font variations.
* Test font rendering across browsers and operating systems.
* Pay attention to layout shifts caused by font swapping.

# 🗁 Summary

Web fonts allow websites to use custom typefaces independently of the fonts installed on users' devices.

Important concepts include:

* `@font-face`: Defines custom fonts.
* WOFF and WOFF2: Web font formats.
* `font-weight` and `font-style`: Define available font variations.
* Variable fonts: Provide multiple variations in one file.
* `font-display`: Controls font rendering during loading.
* `unicode-range`: Defines supported character ranges.
* Font preloading: Prioritizes critical font resources.
* CORS: Controls cross-origin font access.
* Font optimization: Improves loading performance and reduces layout shifts.

Understanding web fonts helps developers build consistent, performant, and professional typography systems.
