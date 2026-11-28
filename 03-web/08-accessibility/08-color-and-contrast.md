# Color and Contrast

Color and contrast are important parts of accessible web design. They help users distinguish text, understand interface elements, identify states, and interact with content.

Poor color choices can make websites difficult to use, especially for people with:

* Low vision.
* Color vision deficiencies.
* Age-related vision changes.
* Light sensitivity.
* Difficulty distinguishing similar colors.

Accessible color design ensures that information is not communicated through color alone and that important visual elements have sufficient contrast.

# 🗁 Understanding Color in Web Design

CSS supports several color formats.

**Named colors**

```css
h1 {
  color: red;
}
```

**Hexadecimal colors**

```css
h1 {
  color: #2563eb;
}
```

**RGB colors**

```css
h1 {
  color: rgb(37, 99, 235);
}
```

**RGBA colors**

```css
h1 {
  color: rgba(37, 99, 235, 0.8);
}
```

**HSL colors**

```css
h1 {
  color: hsl(221, 83%, 53%);
}
```

**OKLCH colors**

```css
h1 {
  color: oklch(0.58 0.22 264);
}
```

OKLCH is a perceptually oriented color model that provides more intuitive control over lightness, chroma, and hue.

Regardless of the color format, accessibility depends on the resulting visual contrast and how the color is used.

# 🗁 Understanding Color Contrast

Color contrast describes the difference in luminance between two colors.

In web accessibility, contrast is especially important between:

* Text and its background.
* Icons and surrounding backgrounds.
* Form controls and their boundaries.
* Focus indicators and adjacent colors.
* Graphical objects and their backgrounds.

For example, dark text on a white background generally provides strong contrast.

```css
body {
  color: #111827;
  background-color: #ffffff;
}
```

Light gray text on a white background may provide insufficient contrast.

```css
body {
  color: #d1d5db;
  background-color: #ffffff;
}
```

The second example may be difficult to read for users with low vision.

# 🗁 Relative Luminance

WCAG contrast calculations use relative luminance.

Relative luminance represents the perceived brightness of a color based on its linearized red, green, and blue components.

For an sRGB color, first normalize each channel to a value between 0 and 1.

Then convert each channel to linear RGB:

\[
C_{linear} =
\begin{cases}
\frac{C_{sRGB}}{12.92}, & C_{sRGB} \leq 0.04045 \\
\left(\frac{C_{sRGB}+0.055}{1.055}\right)^{2.4}, & C_{sRGB} > 0.04045
\end{cases}
\]

Calculate relative luminance:

\[
L = 0.2126R + 0.7152G + 0.0722B
\]

Where:

* \(R\) is linear red.
* \(G\) is linear green.
* \(B\) is linear blue.

The green component has the greatest weighting because human vision is more sensitive to green wavelengths under typical viewing conditions.

Relative luminance ranges from:

* `0`: Black.
* `1`: White.

# 🗁 Contrast Ratio Formula

The WCAG contrast ratio compares the relative luminance of two colors.

\[
Contrast\ Ratio = \frac{L_1 + 0.05}{L_2 + 0.05}
\]

Where:

* \(L_1\) is the lighter color's relative luminance.
* \(L_2\) is the darker color's relative luminance.

The result ranges from:

* `1:1`: No contrast, such as identical colors.
* `21:1`: Maximum contrast, such as black and white.

For example, black text on a white background has a contrast ratio of `21:1`.

# 🗁 WCAG Contrast Requirements

WCAG 2.2 defines minimum contrast requirements for text and certain non-text interface elements.

| Content Type | Level AA | Level AAA |
| --- | ---: | ---: |
| Normal text | 4.5:1 | 7:1 |
| Large text | 3:1 | 4.5:1 |
| Non-text UI components and graphical objects | 3:1 | Not specified by SC 1.4.11 |

Large text generally means:

* At least 18 pt regular text.
* At least 14 pt bold text.

In CSS pixels, these correspond approximately to:

* 24 CSS px regular.
* 18.67 CSS px bold.

The non-text contrast requirement applies to visual information needed to identify interface components and meaningful graphical objects.

# 🗁 Normal Text Contrast

Normal text must meet a minimum contrast ratio of `4.5:1` to satisfy WCAG Level AA Success Criterion 1.4.3.

Example:

```css
body {
  color: #1f2937;
  background-color: #ffffff;
}
```

This dark foreground color provides strong contrast against white.

Avoid relying on very light text colors for important content.

```css
.muted-text {
  color: #d1d5db;
  background-color: #ffffff;
}
```

Even secondary text must satisfy the applicable contrast requirement unless a specific WCAG exception applies.

# 🗁 Large Text Contrast

Large text has a lower minimum contrast requirement because larger characters are generally easier to distinguish.

For Level AA, large text needs a contrast ratio of at least `3:1`.

```css
.hero-title {
  font-size: 32px;
  font-weight: 700;
  color: #64748b;
  background-color: #ffffff;
}
```

Do not assume that a heading automatically qualifies as large text. Its actual rendered size and weight determine whether the large-text threshold applies.

# 🗁 Non-Text Contrast

Text is not the only visual information that needs sufficient contrast.

WCAG 2.2 Success Criterion 1.4.11 requires a contrast ratio of at least `3:1` for visual information necessary to identify user interface components and their states, as well as meaningful graphical objects, against adjacent colors.

Examples include:

* Input boundaries when needed to identify the control.
* Checkbox indicators.
* Radio button indicators.
* Selected interface states.
* Meaningful chart elements.
* Icons required to understand an action.

Example:

```css
input {
  border: 2px solid #64748b;
  background-color: #ffffff;
}

input:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 2px;
}
```

Evaluate the relevant colors against their adjacent backgrounds rather than checking only the foreground and page background.

# 🗁 Color Must Not Be the Only Indicator

Never communicate important information through color alone.

Users with color vision deficiencies may not distinguish certain color combinations.

For example, a form that indicates errors only through red borders may be difficult to understand.

Insufficient approach:

```html
<input class="error-input">
```

```css
.error-input {
  border: 2px solid red;
}
```

Better approach:

```html
<label for="email">
  Email Address
</label>

<input
  id="email"
  type="email"
  aria-invalid="true"
  aria-describedby="email-error"
>

<p id="email-error">
  Error: Enter a valid email address.
</p>
```

```css
input[aria-invalid="true"] {
  border: 2px solid #dc2626;
}
```

The error is communicated through text and semantic state, not just color.

Other examples:

| Interface | Additional Indicator |
| --- | --- |
| Form errors | Error text and icon |
| Successful submission | Confirmation message |
| Required fields | Visible required indicator and explanation |
| Selected navigation item | Underline or another visual distinction |
| Chart categories | Labels, patterns, or shapes |
| Status indicators | Text labels or icons |
| Active controls | Border, shape, or other state indicator |

# 🗁 Color Vision Deficiencies

Color vision deficiencies affect how people distinguish certain colors.

Common categories include:

**Protanopia and Protanomaly**

These affect perception of red wavelengths.

**Deuteranopia and Deuteranomaly**

These affect perception of green wavelengths.

**Tritanopia and Tritanomaly**

These affect perception of blue and yellow distinctions.

**Monochromacy**

Some forms involve little or no color discrimination.

A common design problem is using red and green as the only indicators of different states.

For example, a dashboard that uses green for success and red for failure without text labels can be difficult to interpret.

Improve the design by combining color with:

* Icons.
* Labels.
* Patterns.
* Shapes.
* Clear visual distinctions.

# 🗁 Accessible Color Palettes

A color palette should provide consistent contrast across the entire interface.

A practical palette may include:

| Purpose | Example Color |
| --- | --- |
| Primary text | `#111827` |
| Secondary text | `#374151` |
| Page background | `#ffffff` |
| Secondary background | `#f3f4f6` |
| Primary action | `#1d4ed8` |
| Success | `#15803d` |
| Warning | `#a16207` |
| Error | `#b91c1c` |
| Borders | `#6b7280` |

These colors are examples, not a guarantee that every foreground-background combination satisfies WCAG.

Always calculate contrast for the actual combinations used in the interface.

# 🗁 Implementing Accessible Colors with CSS Variables

CSS custom properties help maintain consistent colors across an application.

```css
:root {
  --color-text: #111827;
  --color-text-muted: #374151;

  --color-background: #ffffff;
  --color-surface: #f3f4f6;

  --color-primary: #1d4ed8;
  --color-success: #15803d;
  --color-warning: #a16207;
  --color-danger: #b91c1c;

  --color-border: #6b7280;
}
```

Use these variables consistently:

```css
body {
  color: var(--color-text);
  background-color: var(--color-background);
}

.card {
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
}

.button-primary {
  color: #ffffff;
  background-color: var(--color-primary);
}
```

Check each foreground and background pairing to ensure that it meets the applicable contrast requirements.

# 🗁 Accessible Dark Mode

Dark mode changes the foreground and background relationships of an interface.

It does not automatically improve accessibility.

A dark interface still needs sufficient contrast between:

* Text and background.
* Icons and background.
* Input boundaries and surrounding surfaces.
* Focus indicators and adjacent colors.
* Selected and unselected states.

Example:

```css
:root {
  color-scheme: light;

  --color-text: #111827;
  --color-background: #ffffff;
  --color-surface: #f3f4f6;
}

[data-theme="dark"] {
  color-scheme: dark;

  --color-text: #f9fafb;
  --color-background: #111827;
  --color-surface: #1f2937;
}

body {
  color: var(--color-text);
  background-color: var(--color-background);
}
```

The `color-scheme` property also communicates the supported color scheme to the browser, influencing native interface elements such as form controls.

Avoid using pure white text on pure black backgrounds everywhere without testing readability and user preferences. Strong contrast is useful, but excessive brightness differences can be uncomfortable for some users.

# 🗁 Supporting User Color Preferences

CSS provides media queries for detecting user preferences.

**prefers-color-scheme**

Detects whether the user prefers a light or dark color scheme.

```css
@media (prefers-color-scheme: dark) {
  :root {
    color-scheme: dark;

    --color-text: #f9fafb;
    --color-background: #111827;
  }
}
```

**forced-colors**

Detects whether the user agent is applying a forced color palette, commonly associated with Windows High Contrast Mode.

```css
@media (forced-colors: active) {
  button {
    border: 1px solid ButtonText;
  }

  a {
    color: LinkText;
  }
}
```

Avoid disabling forced-color adjustments without a specific, well-tested reason.

**prefers-contrast**

Detects a user's preference for increased or decreased contrast where supported.

```css
@media (prefers-contrast: more) {
  button {
    border: 2px solid currentColor;
  }
}
```

These preferences can improve the experience, but the default interface should remain accessible without relying on users to change system settings.

# 🗁 Transparency and Opacity

Transparency affects the final appearance of colors.

For example:

```css
.overlay {
  background-color: rgba(0, 0, 0, 0.5);
}
```

The resulting appearance depends on the background behind the overlay.

Similarly, applying `opacity` to an element affects the entire rendered element, including its text and descendants.

```css
.disabled-looking {
  opacity: 0.5;
}
```

This may reduce text and control contrast.

Do not assume that a color has sufficient contrast based on its original value when transparency is involved.

Evaluate the final composited colors against the actual background.

# 🗁 Gradients and Background Images

Text over gradients, photographs, or other complex backgrounds can have inconsistent contrast.

For example:

```css
.hero {
  background: linear-gradient(
    120deg,
    #1e3a8a,
    #2563eb
  );
  color: #ffffff;
}
```

Even if the text is readable over one part of the gradient, another part may have insufficient contrast.

Possible improvements include:

* Adding a sufficiently opaque background behind the text.
* Using a gradient overlay.
* Selecting a more consistent background region.
* Adjusting the text color.
* Avoiding important text over visually unpredictable images.

Example:

```css
.hero {
  background:
    linear-gradient(
      rgba(0, 0, 0, 0.65),
      rgba(0, 0, 0, 0.65)
    ),
    url("/images/hero.jpg") center / cover;

  color: #ffffff;
}
```

Always evaluate the final rendered result at different viewport sizes and image positions.

# 🗁 Accessible Charts and Data Visualization

Charts frequently communicate information through color.

Using color alone to distinguish categories can make data difficult to understand.

Consider a chart with three categories:

* Revenue.
* Expenses.
* Profit.

Do not rely only on three colored bars.

Provide additional ways to distinguish the data:

* Direct labels.
* Legends.
* Patterns.
* Distinct shapes.
* Text summaries.
* Accessible tabular data.

Example:

```html
<figure>
  <figcaption>Quarterly Financial Summary</figcaption>

  <img
    src="financial-chart.png"
    alt="Quarterly financial chart comparing revenue, expenses, and profit."
  >

  <p>
    Revenue increased throughout the year. Expenses remained stable,
    while profit reached its highest level in the fourth quarter.
  </p>
</figure>
```

For complex charts, provide a detailed text alternative or an accessible data table.

# 🗁 Focus Indicators and Contrast

Focus indicators help keyboard users identify the currently focused element.

They should be visually distinguishable from adjacent colors.

```css
button:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 3px;
}
```

Consider:

* Contrast between the focus indicator and adjacent colors.
* Whether the indicator is clipped.
* Whether sticky elements obscure it.
* Whether the indicator remains visible in dark mode.
* Whether forced-colors mode preserves a usable indicator.

WCAG 2.2 Success Criterion 2.4.11 addresses focus visibility when a component receives keyboard focus. Success Criterion 2.4.13 defines additional focus appearance requirements at Level AAA.

# 🗁 Accessible Links

Links should be visually distinguishable from surrounding text without relying exclusively on color.

For example:

```css
a {
  color: #1d4ed8;
  text-decoration: underline;
  text-underline-offset: 3px;
}

a:hover {
  text-decoration-thickness: 2px;
}
```

An underline provides an additional visual indicator that the text is interactive.

If links are not underlined, ensure that another visible distinction is available and that contrast requirements are met.

# 🗁 Testing Color Contrast

Use dedicated contrast-checking tools during development.

Common tools include:

* WebAIM Contrast Checker.
* Colour Contrast Analyser (CCA).
* Chrome DevTools.
* Firefox Accessibility Inspector.
* axe DevTools.
* Lighthouse.

These tools can help calculate contrast ratios and identify potential issues.

**Manual testing workflow**

* Identify all text and background combinations.
* Check normal text against the `4.5:1` threshold.
* Check qualifying large text against the `3:1` threshold.
* Check meaningful non-text interface components against the `3:1` threshold.
* Inspect focus indicators and selected states.
* Test gradients, images, transparency, and overlays.
* Test light and dark themes.
* Test forced-colors mode.
* Check charts and other color-dependent information.

Automated tools may not reliably evaluate complex backgrounds, gradients, images, or every interactive state. Inspect the rendered interface as well.

# 🗁 Common Color Accessibility Mistakes

* Using light gray text on white backgrounds.
* Relying only on red and green to communicate states.
* Using color as the only indicator for form errors.
* Assuming large headings always meet large-text contrast requirements.
* Ignoring contrast in icons and graphical controls.
* Applying opacity to text without checking the final contrast.
* Placing text over unpredictable photographs.
* Assuming dark mode is automatically accessible.
* Removing focus outlines without alternatives.
* Using identical colors for links and surrounding text without another visual distinction.
* Forgetting to test hover, focus, selected, disabled, and error states.
* Ignoring forced-colors mode.

# 🗁 Best Practices

* Maintain at least `4.5:1` contrast for normal text at WCAG AA.
* Maintain at least `3:1` contrast for qualifying large text.
* Maintain at least `3:1` contrast for relevant non-text UI components and graphical objects.
* Never communicate important information through color alone.
* Use icons, labels, patterns, and shapes to reinforce meaning.
* Provide visible focus indicators.
* Test actual foreground and background combinations.
* Support user color preferences.
* Ensure light and dark themes are both accessible.
* Evaluate transparency and complex backgrounds.
* Test with contrast analyzers and real devices.

# 🗁 Summary

Accessible color design ensures that users can read content, recognize interface elements, and understand information regardless of their visual abilities.

The most important principles are:

* Maintain sufficient color contrast.
* Never rely on color alone to communicate meaning.
* Provide distinguishable focus indicators.
* Use additional visual cues for interface states.
* Support different color preferences and display modes.
* Test the final rendered appearance rather than relying only on color values.

Color accessibility should be considered throughout the design and development process, not added as a final adjustment.
