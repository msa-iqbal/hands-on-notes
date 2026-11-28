# CSS Fonts

Fonts define the visual appearance of text on a web page. They influence readability, accessibility, branding, and the overall user experience.

CSS provides several font-related properties that control the typeface, style, weight, size, and other characteristics of text.

The `font-family` property is the primary property used to specify which typeface a browser should use.

# 🗁 Font Family

The `font-family` property defines the typeface used to display text.

```css
body {
  font-family: Arial, Helvetica, sans-serif;
}
```

Multiple font names can be specified as a fallback list.

The browser tries each font in order and uses the first available font that can render the requested text.

```css
h1 {
  font-family: "Segoe UI", Arial, sans-serif;
}
```

Font names containing spaces should be enclosed in quotation marks.

```css
.heading {
  font-family: "Times New Roman", serif;
}
```

# 🗁 Generic Font Families

CSS provides generic font families that allow browsers to select an appropriate available typeface.

| Generic family | Description |
| --- | --- |
| `serif` | Fonts with small decorative strokes |
| `sans-serif` | Fonts without decorative strokes |
| `monospace` | Fonts with equal character widths |
| `cursive` | Fonts designed to resemble handwriting |
| `fantasy` | Decorative display fonts |
| `system-ui` | Platform's default user-interface font |
| `ui-serif` | Platform's default serif interface font |
| `ui-sans-serif` | Platform's default sans-serif interface font |
| `ui-monospace` | Platform's default monospace interface font |
| `ui-rounded` | Platform's default rounded interface font |
| `emoji` | Fonts designed for emoji characters |
| `math` | Fonts designed for mathematical notation |
| `fangsong` | Chinese typefaces combining serif and calligraphic characteristics |

Example:

```css
body {
  font-family: system-ui, sans-serif;
}

code {
  font-family: ui-monospace, monospace;
}
```

Using generic families at the end of a font stack provides a reliable fallback.

# 🗁 Serif Fonts

Serif fonts contain small decorative strokes or extensions at the ends of letterforms.

Common examples include:

* Times New Roman
* Georgia
* Garamond
* Palatino

```css
.article {
  font-family: Georgia, serif;
}
```

Serif fonts are commonly used in editorial content, books, and long-form reading experiences.

# 🗁 Sans-Serif Fonts

Sans-serif fonts do not have decorative strokes at the ends of letterforms.

Common examples include:

* Arial
* Helvetica
* Verdana
* Tahoma
* Roboto
* Open Sans

```css
body {
  font-family: Arial, Helvetica, sans-serif;
}
```

Sans-serif fonts are widely used in modern websites, applications, and user interfaces.

# 🗁 Monospace Fonts

Monospace fonts use equal horizontal space for each character.

Common examples include:

* Consolas
* Courier New
* Monaco
* Menlo
* Source Code Pro

```css
code,
pre {
  font-family: Consolas, "Courier New", monospace;
}
```

Monospace fonts are particularly useful for:

* Source code.
* Terminal output.
* Configuration files.
* Technical documentation.
* Tabular data requiring character alignment.

# 🗁 System Fonts

System fonts use the default interface typeface provided by the operating system.

```css
body {
  font-family: system-ui, sans-serif;
}
```

A more detailed system-oriented font stack can be written as:

```css
body {
  font-family:
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    sans-serif;
}
```

System fonts can improve visual consistency with native applications and avoid downloading additional font files.

# 🗁 Font Weight

The `font-weight` property controls the thickness of text characters.

Common numeric values include:

| Value | Description |
| --- | --- |
| `100` | Thin |
| `200` | Extra Light |
| `300` | Light |
| `400` | Normal |
| `500` | Medium |
| `600` | Semi Bold |
| `700` | Bold |
| `800` | Extra Bold |
| `900` | Black |

Example:

```css
.heading {
  font-weight: 700;
}

.description {
  font-weight: 400;
}
```

The available weights depend on the selected font. If the requested weight is unavailable, the browser uses font matching to determine an appropriate weight.

# 🗁 Font Style

The `font-style` property controls whether text appears normal, italic, or oblique.

```css
.normal {
  font-style: normal;
}

.italic {
  font-style: italic;
}

.oblique {
  font-style: oblique;
}
```

Differences:

* `normal`: Standard upright text.
* `italic`: Uses an italic typeface variant when available.
* `oblique`: Slants the normal typeface, or uses an available oblique variant.

# 🗁 Font Stretch

The `font-stretch` property selects a narrower or wider variation of a font when the font supports variable widths or corresponding font faces.

```css
.heading {
  font-stretch: condensed;
}

.description {
  font-stretch: expanded;
}
```

Common values include:

* `ultra-condensed`
* `extra-condensed`
* `condensed`
* `semi-condensed`
* `normal`
* `semi-expanded`
* `expanded`
* `extra-expanded`
* `ultra-expanded`

Percentage values can also be used:

```css
.heading {
  font-stretch: 75%;
}
```

The selected font must support the requested stretch range.

# 🗁 Font Variant

The `font-variant` property controls alternate typographic forms.

A common use is displaying lowercase characters as small capitals.

```css
.heading {
  font-variant: small-caps;
}
```

More specific control is available through properties such as:

```css
.article {
  font-variant-caps: small-caps;
}
```

# 🗁 Font Shorthand

The `font` property allows multiple font-related properties to be declared in a single declaration.

```css
.heading {
  font: italic 700 2rem/1.3 Arial, sans-serif;
}
```

The shorthand can include:

* `font-style`
* `font-variant`
* `font-weight`
* `font-stretch`
* `font-size`
* `line-height`
* `font-family`

The required components are `font-size` and `font-family`.

Example:

```css
body {
  font: 400 1rem/1.6 system-ui, sans-serif;
}
```

The shorthand resets several font-related properties to their initial values when they are omitted. Use it carefully when preserving previously configured font settings matters.

# 🗁 Font Inheritance

Font properties generally inherit from parent elements.

```css
body {
  font-family: Arial, sans-serif;
  font-size: 1rem;
  font-weight: 400;
}

h1 {
  font-size: 2rem;
  font-weight: 700;
}
```

The heading inherits the font family from the body but overrides its font size and weight.

# 🗁 Font Fallback Strategy

A good font stack includes multiple alternatives and a generic family.

```css
body {
  font-family:
    "Roboto",
    "Segoe UI",
    Arial,
    sans-serif;
}
```

This provides fallback behavior when a preferred font is unavailable.

For multilingual websites, ensure the selected fonts support the character sets required by the content.

# 🗁 Practical Example

A complete typography foundation for a website:

```css
:root {
  --font-body: "Segoe UI", Arial, sans-serif;
  --font-heading: Georgia, serif;
  --font-code: Consolas, monospace;
}

body {
  font-family: var(--font-body);
  font-size: 1rem;
  font-weight: 400;
}

h1,
h2,
h3 {
  font-family: var(--font-heading);
  font-weight: 700;
}

code,
pre {
  font-family: var(--font-code);
}

strong {
  font-weight: 700;
}

em {
  font-style: italic;
}
```

This example separates body, heading, and code typography to create a consistent visual system.

# 🗁 Best Practices

* Use a consistent font family across related components.
* Provide appropriate fallback fonts.
* Include a generic font family at the end of each font stack.
* Use readable font weights and styles.
* Choose typefaces that support the required languages and characters.
* Use monospace fonts for code and terminal content.
* Prefer system fonts when external font downloads are unnecessary.
* Avoid loading too many font families and weights.
* Use font shorthand carefully because omitted font properties are reset.
* Test typography across different operating systems and browsers.

# 🗁 Summary

CSS font properties control the appearance and presentation of text.

Important properties include:

* `font-family`: Selects the typeface.
* `font-size`: Controls text size.
* `font-weight`: Controls character thickness.
* `font-style`: Controls normal, italic, and oblique styles.
* `font-stretch`: Controls the width variation of a font.
* `font-variant`: Controls alternate typographic forms.
* `font`: Combines multiple font declarations.

Understanding font families and font properties provides the foundation for building readable and consistent web typography.
