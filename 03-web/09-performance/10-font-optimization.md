# Font Optimization

Font optimization is the process of reducing font-loading time, minimizing font file sizes, and improving text rendering performance in web applications.

Web fonts allow developers to use custom typography instead of relying entirely on system fonts.

However, poorly optimized fonts can introduce performance problems:

* Delayed text rendering.
* Increased network requests.
* Larger page payloads.
* Flash of Invisible Text (FOIT).
* Flash of Unstyled Text (FOUT).
* Layout shifts caused by font metric differences.
* Unnecessary downloads of unused font weights and character sets.

A good font optimization strategy balances typography, performance, accessibility, and visual consistency.

# 🗁 Understanding Web Fonts

Web fonts are font files downloaded by browsers when a website needs them.

Common web font formats include:

| Format | Description | Usage |
| --- | --- | --- |
| WOFF | Web Open Font Format | Legacy web font delivery |
| WOFF2 | Modern compressed web font format | Recommended for modern browsers |
| TTF | TrueType Font | General-purpose font format |
| OTF | OpenType Font | General-purpose font format |
| EOT | Embedded OpenType | Legacy Internet Explorer support |

WOFF2 is generally the preferred format for modern web applications because it provides efficient compression and broad browser support.

# 🗁 Font Loading Process

When a browser encounters a custom font, it may need to:

* Discover the font resource.
* Download the font file.
* Decode the font.
* Select the appropriate font face.
* Render text using the loaded font.

Example:

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
}
```

When an element uses the `Inter` font, the browser loads the required font resource when needed.

# 🗁 Use WOFF2

WOFF2 is generally the best choice for modern web font delivery.

Example:

```css
@font-face {
  font-family: "Roboto";
  src: url("/fonts/roboto-regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
```

Benefits:

* Smaller font files.
* Reduced bandwidth consumption.
* Efficient web delivery.
* Broad support in modern browsers.

Avoid shipping multiple unnecessary font formats when your browser support requirements do not need them.

# 🗁 Use System Font Stacks

Not every website needs custom fonts.

System fonts use fonts already available on the user's device.

Example:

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

Advantages:

* No additional font download.
* Fast initial text rendering.
* Native platform appearance.
* Reduced network requests.
* Better performance on constrained connections.

System font stacks are particularly useful for dashboards, internal tools, and applications where custom typography is not essential.

# 🗁 Load Only Required Font Weights

Font families often contain multiple weights:

* 300: Light.
* 400: Regular.
* 500: Medium.
* 600: Semi-bold.
* 700: Bold.
* 800: Extra-bold.

Each separately supplied weight can require an additional font resource.

Avoid loading every available weight when the application uses only a few.

Example:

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

Use only the weights required by the design system.

# 🗁 Use Variable Fonts

Variable fonts can contain multiple weights, widths, and other typographic axes in a single font file.

Instead of downloading separate files for every weight, a variable font can provide a continuous range of values.

Example:

```css
@font-face {
  font-family: "Inter Variable";
  src: url("/fonts/inter-variable.woff2") format("woff2");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: "Inter Variable", sans-serif;
  font-weight: 400;
}

h1 {
  font-weight: 750;
}
```

Advantages:

* Fewer font files in some configurations.
* Flexible typography.
* More precise weight selection.
* Smooth typographic animations.

However, variable fonts are not automatically smaller than separate static font files. Compare actual file sizes and loading requirements.

# 🗁 Understand font-display

The `font-display` descriptor controls how a browser handles text while a custom font is loading.

Example:

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-display: swap;
}
```

Common values:

| Value | Behavior |
| --- | --- |
| `auto` | Browser chooses its default strategy |
| `block` | Uses a short invisible text period while waiting for the font |
| `swap` | Shows fallback text immediately and swaps when the font loads |
| `fallback` | Uses a very short block period and limited swap period |
| `optional` | Gives the browser flexibility to use the fallback font |

# 🗁 Flash of Invisible Text (FOIT)

FOIT occurs when text remains invisible while the browser waits for a custom font.

This can make a page appear empty or incomplete.

Example:

```css
@font-face {
  font-family: "CustomFont";
  src: url("/fonts/custom.woff2") format("woff2");
  font-display: block;
}
```

The `block` strategy allows an initial period during which text may remain invisible.

For many content-oriented websites, prolonged invisible text is undesirable.

# 🗁 Flash of Unstyled Text (FOUT)

FOUT occurs when the browser initially displays text using a fallback font and later replaces it with the custom font.

Example:

```css
@font-face {
  font-family: "CustomFont";
  src: url("/fonts/custom.woff2") format("woff2");
  font-display: swap;
}
```

The browser displays fallback text immediately and swaps to the custom font when it becomes available.

FOUT is often preferable to FOIT because users can read the content while the font loads.

# 🗁 Choose an Appropriate Fallback Font

A fallback font is displayed when the preferred font is unavailable or has not loaded.

Example:

```css
body {
  font-family:
    "Inter",
    "Segoe UI",
    Arial,
    sans-serif;
}
```

Choose fallback fonts with similar characteristics to the primary font.

Consider:

* Font family.
* Character width.
* Line height.
* Font weight.
* x-height.
* Overall visual appearance.

A compatible fallback reduces layout differences when the custom font loads.

# 🗁 Prevent Layout Shifts with Font Metrics

Different fonts can have different character widths and vertical metrics.

When a custom font replaces a fallback font, text can reflow and change element dimensions.

This can contribute to Cumulative Layout Shift (CLS).

CSS provides font metric adjustment descriptors:

* `size-adjust`
* `ascent-override`
* `descent-override`
* `line-gap-override`

Example:

```css
@font-face {
  font-family: "Adjusted Fallback";
  src: local("Arial");
  size-adjust: 95%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}

@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}

body {
  font-family:
    "Inter",
    "Adjusted Fallback",
    sans-serif;
}
```

These values are illustrative. Actual adjustments should be measured against the primary font.

The goal is to make fallback font metrics closer to the custom font.

# 🗁 Preload Critical Fonts

Preloading allows the browser to discover and request important font resources earlier.

Example:

```html
<link
  rel="preload"
  href="/fonts/inter-regular.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

Important considerations:

* Preload only fonts needed for initial rendering.
* Use the correct font URL.
* Include `as="font"`.
* Specify the correct MIME type.
* Include `crossorigin`, including for same-origin font preloads.
* Avoid preloading every font weight and style.

The browser uses the preload to fetch the resource early, but preloading does not guarantee that it will be used immediately.

# 🗁 Understand Font Subsetting

Font files may contain thousands of glyphs for different languages and writing systems.

A font subset contains only a selected portion of those glyphs.

For example, an English-only application may not need every glyph included in a complete multilingual font.

Benefits:

* Smaller font files.
* Reduced download time.
* Lower bandwidth consumption.
* More efficient font delivery.

However, subsets must contain every character the application needs.

# 🗁 Use unicode-range

The `unicode-range` descriptor specifies which Unicode characters a font face is intended to support.

Example:

```css
@font-face {
  font-family: "ExampleFont";
  src: url("/fonts/example-latin.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  unicode-range: U+0000-00FF;
}
```

A separate subset can be defined for another character range.

```css
@font-face {
  font-family: "ExampleFont";
  src: url("/fonts/example-greek.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  unicode-range: U+0370-03FF;
}
```

The browser can select the appropriate font resources according to the characters used.

Using `unicode-range` does not automatically split a font file. The actual files must contain the intended subsets.

# 🗁 Optimize Multilingual Fonts

Multilingual websites may require several writing systems.

For example:

* Latin.
* Bengali.
* Arabic.
* Cyrillic.
* Greek.
* Devanagari.
* CJK characters.

Loading an entire multilingual font for every visitor can increase download size.

Useful strategies:

* Generate language-specific subsets.
* Use `unicode-range` where appropriate.
* Load only required font families.
* Test mixed-language content.
* Ensure fallback fonts support all required characters.

For Bengali content, make sure the selected font correctly supports Bengali glyphs and shaping behavior.

Do not remove glyphs required for combining marks or complex text shaping.

# 🗁 Avoid Unnecessary Font Families

Every additional font family can introduce more resources and increase rendering complexity.

Example of unnecessary loading:

```css
.heading {
  font-family: "FontOne", sans-serif;
}

.body {
  font-family: "FontTwo", sans-serif;
}

.button {
  font-family: "FontThree", sans-serif;
}
```

Prefer a consistent typography system:

```css
:root {
  --font-primary: "Inter", sans-serif;
}

body {
  font-family: var(--font-primary);
}

button,
input,
textarea,
select {
  font-family: inherit;
}
```

Use additional font families only when they provide meaningful design value.

# 🗁 Use Local Font Sources Carefully

The `local()` source allows a browser to use an installed font on the user's device.

Example:

```css
@font-face {
  font-family: "ExampleFont";
  src:
    local("Example Font"),
    url("/fonts/example.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
}
```

However, installed font availability and versions can differ between operating systems.

If consistent typography is important, use a controlled web font resource instead of relying exclusively on local fonts.

# 🗁 Self-Hosted Fonts vs Third-Party Fonts

Fonts can be served from your own infrastructure or from external providers.

**Self-hosted fonts**

Advantages:

* Full control over font files.
* Control over caching policies.
* Fewer third-party dependencies.
* Predictable asset URLs.
* Easier integration with an existing CDN.

Disadvantages:

* You manage hosting and optimization.
* You are responsible for updates and delivery configuration.

**Third-party fonts**

Advantages:

* Convenient font selection.
* Managed font hosting.
* Easy integration.

Disadvantages:

* Additional external dependencies.
* Potential connection overhead.
* Less direct control over caching and delivery.
* Third-party availability and privacy considerations.

Choose the approach that best fits your architecture and requirements.

# 🗁 Font Loading with CSS

A complete example:

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-bold.woff2") format("woff2");
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}

:root {
  --font-primary: "Inter", Arial, sans-serif;
}

body {
  font-family: var(--font-primary);
  font-weight: 400;
}

h1,
h2,
h3 {
  font-weight: 700;
}
```

This example defines only the required regular and bold font weights.

# 🗁 Font Loading with JavaScript

The CSS Font Loading API allows JavaScript to inspect and control font loading.

Example:

```javascript
async function loadCustomFont() {
  const font = new FontFace(
    "Inter",
    'url("/fonts/inter-regular.woff2")',
    {
      weight: "400"
    }
  );

  try {
    await font.load();

    document.fonts.add(font);

    console.log("Font loaded successfully");
  } catch (error) {
    console.error("Font loading failed:", error);
  }
}

loadCustomFont();
```

The `document.fonts` property provides access to the document's font loading set.

Example:

```javascript
document.fonts.ready.then(() => {
  console.log("Font loading operations have settled");
});
```

The `document.fonts.check()` method can check whether a font is available for use.

```javascript
const isAvailable = document.fonts.check(
  '16px "Inter"'
);

console.log(isAvailable);
```

Use JavaScript font loading when an application has a specific requirement. Ordinary websites should generally rely on CSS font loading.

# 🗁 Cache Font Files

Fonts are often static assets that can be cached for long periods.

For versioned or content-hashed font files, a typical HTTP caching policy is:

```http
Cache-Control: public, max-age=31536000, immutable
```

Example asset:

```text
/fonts/inter-regular.a82f91c.woff2
```

Content-hashed filenames allow long-lived caching while making updated files available through new URLs.

Ensure your deployment process changes the URL whenever the font file changes.

# 🗁 Avoid Excessive Font Preloading

Preloading too many fonts can compete with more important resources.

For example, preloading every weight and font family can increase early network contention.

Prefer preloading only:

* The primary font used above the fold.
* The font required for the initial page content.
* Critical font files needed for the initial rendering experience.

Other font weights can be loaded when the browser needs them.

# 🗁 Measure Font Performance

Use browser developer tools to inspect font loading behavior.

**Network Panel**

Check:

* Font request count.
* Font file sizes.
* Download duration.
* HTTP cache behavior.
* Request priority.
* Failed font requests.
* Font MIME types.

**Performance Panel**

Inspect:

* Font-related rendering activity.
* Layout shifts.
* Text rendering behavior.
* Resource loading order.

**Lighthouse and PageSpeed Insights**

Review:

* Render-blocking resource recommendations.
* Font display recommendations.
* LCP and CLS.
* Overall page loading performance.

**Performance API**

Resource Timing can help inspect font resources.

```javascript
const fontResources = performance
  .getEntriesByType("resource")
  .filter((resource) => {
    return resource.name.endsWith(".woff2");
  });

console.table(fontResources);
```

This can help identify font download timing and transfer sizes.

# 🗁 Common Font Optimization Mistakes

* Loading unnecessary font families.
* Downloading every available font weight.
* Using TTF or OTF when WOFF2 is suitable.
* Forgetting `font-display`.
* Preloading too many fonts.
* Using large multilingual fonts without considering subsetting.
* Ignoring fallback font metrics.
* Depending entirely on local fonts.
* Loading fonts from unnecessary third-party services.
* Failing to cache static font assets.
* Using JavaScript to manage ordinary font loading unnecessarily.
* Removing glyphs required for multilingual text.

# 🗁 Font Optimization Checklist

* [ ] Prefer WOFF2 for modern web font delivery.
* [ ] Consider system fonts when custom typography is unnecessary.
* [ ] Load only required font families.
* [ ] Load only required weights and styles.
* [ ] Consider variable fonts where appropriate.
* [ ] Configure `font-display`.
* [ ] Select compatible fallback fonts.
* [ ] Adjust fallback font metrics when needed.
* [ ] Preload only critical fonts.
* [ ] Subset multilingual fonts where beneficial.
* [ ] Verify Unicode coverage and text shaping.
* [ ] Configure long-term caching for versioned assets.
* [ ] Inspect font requests in DevTools.
* [ ] Measure the impact on LCP and CLS.

# 🗁 Summary

Font optimization improves typography delivery while minimizing unnecessary network requests and layout instability.

Important techniques include:

* Using efficient font formats.
* Loading only required font families and weights.
* Using variable fonts when appropriate.
* Configuring `font-display`.
* Selecting compatible fallback fonts.
* Preloading critical font resources.
* Subsetting multilingual fonts.
* Caching static font assets.
* Measuring font loading and layout behavior.

The goal is to make text visible quickly, preserve consistent typography, and avoid unnecessary font-related performance costs.
