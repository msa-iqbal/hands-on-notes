# CSS Colors and Backgrounds

CSS provides several ways to define colors and control element backgrounds. Colors can be applied to text, borders, backgrounds, shadows, and other visual properties.

Background properties control the appearance of an element's background, including solid colors, images, gradients, positioning, sizing, repetition, and clipping.

# 🗁 CSS Color Properties

Common CSS properties that accept color values include:

| Property | Purpose |
|---|---|
| `color` | Sets text color |
| `background-color` | Sets background color |
| `border-color` | Sets border color |
| `outline-color` | Sets outline color |
| `text-decoration-color` | Sets text decoration color |
| `text-emphasis-color` | Sets emphasis mark color |
| `caret-color` | Sets text input caret color |
| `column-rule-color` | Sets multi-column separator color |

Example:

```css
.heading {
    color: #1e3a8a;
}

.card {
    background-color: #f8fafc;
    border-color: #cbd5e1;
}

input {
    caret-color: royalblue;
}
```

# 🗁 Named Colors

CSS supports predefined color names.

```css
h1 {
    color: red;
}

p {
    color: navy;
}

button {
    background-color: tomato;
}
```

Examples of named colors:

| Color name | Description |
|---|---|
| `red` | Red |
| `blue` | Blue |
| `green` | Green |
| `black` | Black |
| `white` | White |
| `gray` | Gray |
| `orange` | Orange |
| `purple` | Purple |
| `tomato` | Tomato |
| `coral` | Coral |
| `gold` | Gold |
| `transparent` | Fully transparent color |
| `currentColor` | Uses the computed value of the `color` property |

Named colors are convenient for simple styling, but hexadecimal, RGB, HSL, and modern color functions provide more precise control.

# 🗁 Hexadecimal Colors

Hexadecimal colors represent RGB color channels using hexadecimal notation.

The standard six-digit format is:

```text
#RRGGBB
```

Each channel uses two hexadecimal digits.

* `RR` represents red.
* `GG` represents green.
* `BB` represents blue.

Each channel ranges from `00` to `FF`.

Examples:

```css
.black {
    color: #000000;
}

.white {
    color: #ffffff;
}

.red {
    color: #ff0000;
}

.green {
    color: #00ff00;
}

.blue {
    color: #0000ff;
}
```

**Three-digit hexadecimal notation**

When each channel contains two identical hexadecimal digits, the color can be shortened to three digits.

```css
.short-hex {
    color: #f00;
}
```

This is equivalent to:

```css
.full-hex {
    color: #ff0000;
}
```

**Eight-digit hexadecimal notation**

Eight-digit hexadecimal notation includes an alpha channel.

```text
#RRGGBBAA
```

The final two digits represent opacity.

```css
.transparent-red {
    background-color: #ff000080;
}
```

The alpha channel ranges from `00` (fully transparent) to `FF` (fully opaque).

# 🗁 RGB and RGBA Colors

RGB represents colors using red, green, and blue components.

Each component ranges from `0` to `255`.

```css
.rgb-example {
    color: rgb(255, 0, 0);
    background-color: rgb(0, 0, 255);
}
```

Modern RGB syntax also supports percentage values.

```css
.percentage-rgb {
    color: rgb(100% 0% 0%);
}
```

**RGBA transparency**

The alpha channel controls opacity.

```css
.rgba-example {
    background-color: rgba(0, 0, 0, 0.5);
}
```

The alpha value ranges from `0` to `1`.

* `0` means fully transparent.
* `0.5` means 50% opaque.
* `1` means fully opaque.

Modern syntax also supports an optional slash separator.

```css
.modern-rgb {
    background-color: rgb(0 0 0 / 50%);
}
```

# 🗁 HSL and HSLA Colors

HSL represents colors using:

* Hue
* Saturation
* Lightness

Syntax:

```css
color: hsl(hue saturation lightness);
```

**Hue**

Hue represents the color angle on a color wheel.

* `0deg`: Red
* `60deg`: Yellow
* `120deg`: Green
* `180deg`: Cyan
* `240deg`: Blue
* `300deg`: Magenta

**Saturation**

Saturation controls color intensity.

* `0%`: No saturation, resulting in gray.
* `100%`: Full saturation.

**Lightness**

Lightness controls how light or dark a color appears.

* `0%`: Black.
* `50%`: Normal color intensity.
* `100%`: White.

Example:

```css
.hsl-example {
    color: hsl(0 100% 50%);
    background-color: hsl(220 80% 45%);
}
```

**HSLA transparency**

An alpha channel can be added to control opacity.

```css
.hsla-example {
    background-color: hsl(220 80% 45% / 50%);
}
```

# 🗁 HWB Colors

HWB represents colors using hue, whiteness, and blackness.

It provides another way to describe colors in CSS.

```css
.hwb-example {
    color: hwb(220 10% 20%);
}
```

* Hue determines the base color.
* Whiteness controls how much white is mixed into the color.
* Blackness controls how much black is mixed into the color.

Modern CSS supports HWB color notation in compatible browsers.

# 🗁 LAB and LCH Colors

CSS supports perceptually oriented color spaces that provide more consistent color adjustments.

**LAB**

LAB represents colors using lightness, an A axis, and a B axis.

```css
.lab-example {
    color: lab(50% 40 30);
}
```

* `L`: Lightness.
* `A`: Green-to-red axis.
* `B`: Blue-to-yellow axis.

**LCH**

LCH represents colors using lightness, chroma, and hue.

```css
.lch-example {
    color: lch(60% 50 240);
}
```

* `L`: Lightness.
* `C`: Chroma, representing color intensity.
* `H`: Hue angle.

LCH is particularly useful when building consistent color palettes and adjusting brightness while retaining a similar hue.

# 🗁 OKLAB and OKLCH Colors

OKLAB and OKLCH are modern perceptual color spaces designed to provide more uniform visual adjustments.

**OKLAB**

```css
.oklab-example {
    color: oklab(60% 0.1 0.05);
}
```

**OKLCH**

```css
.oklch-example {
    color: oklch(65% 0.15 250);
}
```

OKLCH is useful for creating scalable design systems because lightness and chroma can be adjusted independently of hue.

Example color palette:

```css
:root {
    --primary-50: oklch(97% 0.02 250);
    --primary-100: oklch(92% 0.04 250);
    --primary-300: oklch(80% 0.09 250);
    --primary-500: oklch(60% 0.18 250);
    --primary-700: oklch(45% 0.16 250);
    --primary-900: oklch(30% 0.10 250);
}
```

# 🗁 Color Functions

CSS provides functions for manipulating and combining colors.

**`color()`**

The `color()` function allows colors to be specified in predefined color spaces.

```css
.wide-gamut {
    color: color(display-p3 1 0 0);
}
```

**`color-mix()`**

The `color-mix()` function combines two colors in a specified color space.

```css
.mixed-color {
    background-color: color-mix(
        in srgb,
        blue 60%,
        white
    );
}
```

Example using a design token:

```css
:root {
    --primary: #2563eb;
}

.button {
    background-color: var(--primary);
}

.button:hover {
    background-color: color-mix(
        in srgb,
        var(--primary),
        black 15%
    );
}
```

**Relative color syntax**

Relative color syntax derives a new color from an existing color.

```css
:root {
    --primary: oklch(60% 0.18 250);
}

.primary-light {
    background-color: oklch(
        from var(--primary)
        calc(l + 0.15)
        c
        h
    );
}
```

This makes it possible to create related color variations without manually calculating every color.

# 🗁 The `currentColor` Keyword

`currentColor` represents the computed value of the element's `color` property.

It allows related properties to reuse the same text color.

```css
.button {
    color: blue;
    border: 2px solid currentColor;
    box-shadow: 0 0 0 2px currentColor;
}
```

Changing the text color automatically changes the border and shadow color.

It is also useful in SVG styling and reusable components.

# 🗁 Transparent Colors

The `transparent` keyword represents a fully transparent color.

```css
.transparent-box {
    background-color: transparent;
}
```

Transparent backgrounds allow underlying content to remain visible.

Transparency can also be controlled using alpha channels.

```css
.overlay {
    background-color: rgb(0 0 0 / 40%);
}
```

# 🗁 CSS Custom Properties for Colors

CSS custom properties allow reusable color values to be defined and referenced throughout a stylesheet.

```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #64748b;
    --success-color: #16a34a;
    --danger-color: #dc2626;
    --background-color: #ffffff;
    --text-color: #1f2937;
}
```

Use `var()` to reference a custom property.

```css
.button {
    background-color: var(--primary-color);
    color: white;
}

body {
    background-color: var(--background-color);
    color: var(--text-color);
}
```

A fallback value can be provided.

```css
.card {
    background-color: var(--card-background, #f8fafc);
}
```

The fallback is used when the referenced custom property has no valid value.

**Theme switching**

```css
:root {
    color-scheme: light;

    --background: #ffffff;
    --surface: #f1f5f9;
    --text: #1e293b;
}

[data-theme="dark"] {
    color-scheme: dark;

    --background: #0f172a;
    --surface: #1e293b;
    --text: #f8fafc;
}

body {
    background-color: var(--background);
    color: var(--text);
}

.card {
    background-color: var(--surface);
}
```

HTML:

```html
<html data-theme="dark">
    <body>
        <div class="card">
            Dark theme content
        </div>
    </body>
</html>
```

The same component styles can support multiple themes by changing the custom property values.

# 🗁 Background Properties

CSS background properties control the appearance of an element's background.

Important properties include:

| Property | Purpose |
|---|---|
| `background-color` | Sets background color |
| `background-image` | Sets one or more background images |
| `background-repeat` | Controls image repetition |
| `background-position` | Sets image position |
| `background-size` | Controls image dimensions |
| `background-attachment` | Controls background scrolling behavior |
| `background-origin` | Defines the positioning area |
| `background-clip` | Defines the painting area |
| `background-blend-mode` | Controls blending between background layers |

These properties can be used individually or combined with the `background` shorthand.

# 🗁 Background Color

The `background-color` property sets the background color of an element.

```css
body {
    background-color: #f8fafc;
}

.card {
    background-color: white;
}

.alert {
    background-color: #fee2e2;
}
```

The background color is painted behind the element's content and padding, subject to background clipping rules.

# 🗁 Background Image

The `background-image` property sets an image as an element's background.

```css
.hero {
    background-image: url("../images/hero.jpg");
}
```

A background image does not affect the document flow or determine the element's dimensions.

The element still needs appropriate dimensions or content to make its background visible.

**Multiple background images**

CSS supports multiple background layers.

```css
.hero {
    background-image:
        linear-gradient(
            rgb(0 0 0 / 50%),
            rgb(0 0 0 / 50%)
        ),
        url("../images/hero.jpg");
}
```

The first image is painted above the second image.

Multiple layers can be used to combine gradients, textures, and photographs.

```css
.banner {
    background-image:
        radial-gradient(
            circle at top right,
            rgb(255 255 255 / 30%),
            transparent 40%
        ),
        linear-gradient(
            135deg,
            #2563eb,
            #7c3aed
        );
}
```

# 🗁 Background Repeat

The `background-repeat` property determines how background images repeat.

Common values:

| Value | Behavior |
|---|---|
| `repeat` | Repeats horizontally and vertically |
| `repeat-x` | Repeats horizontally |
| `repeat-y` | Repeats vertically |
| `no-repeat` | Does not repeat |
| `space` | Distributes repeated images with spacing |
| `round` | Resizes images so an integer number fits |

Example:

```css
.pattern {
    background-image: url("../images/pattern.png");
    background-repeat: repeat;
}

.hero {
    background-image: url("../images/hero.jpg");
    background-repeat: no-repeat;
}
```

Horizontal and vertical repetition can be specified separately.

```css
.pattern {
    background-repeat: repeat-x no-repeat;
}
```

The first value controls the horizontal axis, and the second controls the vertical axis.

# 🗁 Background Position

The `background-position` property controls where a background image is positioned.

Common keywords:

```css
.hero {
    background-position: center;
}
```

Other keyword values include:

* `top`
* `bottom`
* `left`
* `right`
* `center`

Examples:

```css
.hero {
    background-position: center center;
}

.logo {
    background-position: left top;
}

.banner {
    background-position: right bottom;
}
```

**Percentage positioning**

```css
.hero {
    background-position: 50% 50%;
}
```

The first percentage controls the horizontal alignment, while the second controls vertical alignment.

**Length positioning**

```css
.hero {
    background-position: 20px 40px;
}
```

**Mixed positioning**

```css
.hero {
    background-position: right 20px bottom 10px;
}
```

This places the image 20 pixels from the right edge and 10 pixels from the bottom edge of its positioning area.

# 🗁 Background Size

The `background-size` property controls the dimensions of background images.

Common values:

| Value | Behavior |
|---|---|
| `auto` | Uses the image's intrinsic dimensions |
| `cover` | Scales the image to cover the entire positioning area |
| `contain` | Scales the image to fit entirely inside the positioning area |
| Length | Sets explicit image dimensions |
| Percentage | Sets dimensions relative to the positioning area |

**Cover**

```css
.hero {
    background-image: url("../images/hero.jpg");
    background-size: cover;
    background-position: center;
}
```

`cover` ensures that the entire element is covered by the background image. Some portions of the image may be cropped.

**Contain**

```css
.logo {
    background-image: url("../images/logo.png");
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
}
```

`contain` ensures that the complete image remains visible, although empty space may remain.

**Explicit dimensions**

```css
.pattern {
    background-image: url("../images/pattern.png");
    background-size: 100px 100px;
}
```

**Single dimension**

```css
.hero {
    background-size: 100% auto;
}
```

This makes the image width equal to the positioning area's width while preserving its aspect ratio.

# 🗁 Background Attachment

The `background-attachment` property controls how a background image behaves when the document or element scrolls.

Common values:

**Scroll**

```css
body {
    background-attachment: scroll;
}
```

The background image moves with the element's scrollable content.

**Fixed**

```css
body {
    background-image: url("../images/background.jpg");
    background-attachment: fixed;
    background-position: center;
    background-size: cover;
}
```

The background image is fixed relative to the viewport.

**Local**

```css
.panel {
    overflow: auto;
    background-image: url("../images/texture.png");
    background-attachment: local;
}
```

The background image scrolls with the element's contents.

Fixed backgrounds may behave differently on mobile browsers and can have performance or usability implications.

# 🗁 Background Origin

The `background-origin` property defines the positioning area used for background images.

Possible values:

| Value | Positioning area |
|---|---|
| `border-box` | Border box |
| `padding-box` | Padding box |
| `content-box` | Content box |

Example:

```css
.box {
    padding: 30px;
    border: 10px solid transparent;
    background-image: url("../images/pattern.png");
    background-origin: content-box;
}
```

The property affects background positioning and sizing calculations.

# 🗁 Background Clip

The `background-clip` property controls how far the background painting extends.

Common values:

| Value | Painting area |
|---|---|
| `border-box` | Extends through the border box |
| `padding-box` | Extends through the padding box |
| `content-box` | Extends through the content box |
| `text` | Clips the background to the text |

Example:

```css
.card {
    background-color: lightblue;
    background-clip: content-box;
}
```

**Text background clipping**

```css
.gradient-text {
    background-image: linear-gradient(
        90deg,
        #2563eb,
        #9333ea
    );

    background-clip: text;
    color: transparent;
}
```

The background is visible through the text shapes, creating a gradient text effect.

# 🗁 Background Blend Mode

The `background-blend-mode` property controls how background images and background colors blend together.

Common values include:

* `normal`
* `multiply`
* `screen`
* `overlay`
* `darken`
* `lighten`
* `color-dodge`
* `color-burn`
* `hard-light`
* `soft-light`
* `difference`
* `exclusion`
* `hue`
* `saturation`
* `color`
* `luminosity`

Example:

```css
.hero {
    background-color: #2563eb;
    background-image: url("../images/hero.jpg");
    background-blend-mode: multiply;
    background-size: cover;
}
```

Blend modes are useful for applying color effects to background images without editing the original image.

# 🗁 Background Shorthand

The `background` shorthand combines several background properties into one declaration.

```css
.hero {
    background:
        #1e293b
        url("../images/hero.jpg")
        center / cover
        no-repeat
        fixed;
}
```

The shorthand can specify:

* Background color
* Background image
* Background position
* Background size
* Background repeat
* Background attachment
* Background origin
* Background clip

Position and size are separated by a slash.

```css
background: url("image.jpg") center / cover no-repeat;
```

Multiple background layers can also be specified.

```css
.hero {
    background:
        linear-gradient(
            rgb(0 0 0 / 50%),
            rgb(0 0 0 / 50%)
        ),
        url("../images/hero.jpg") center / cover no-repeat;
}
```

When using the shorthand, omitted background properties are reset to their initial values. This can unintentionally override previously declared background settings.

# 🗁 CSS Gradients

Gradients generate smooth color transitions without requiring image files.

CSS supports linear, radial, conic, and repeating gradients.

# 🗁 Linear Gradients

A linear gradient transitions between colors along a straight line.

Syntax:

```css
background-image: linear-gradient(direction, color-stop1, color-stop2);
```

Example:

```css
.box {
    background-image: linear-gradient(
        to right,
        blue,
        purple
    );
}
```

**Gradient directions**

```css
.horizontal {
    background-image: linear-gradient(to right, blue, purple);
}

.vertical {
    background-image: linear-gradient(to bottom, blue, purple);
}

.diagonal {
    background-image: linear-gradient(135deg, blue, purple);
}
```

**Angle-based gradients**

```css
.gradient {
    background-image: linear-gradient(
        45deg,
        red,
        orange,
        yellow
    );
}
```

**Color stops**

```css
.gradient {
    background-image: linear-gradient(
        90deg,
        red 0%,
        orange 40%,
        yellow 70%,
        green 100%
    );
}
```

**Hard color transitions**

```css
.flag {
    background-image: linear-gradient(
        to right,
        red 50%,
        white 50%
    );
}
```

Adjacent color stops can create sharp boundaries instead of gradual transitions.

# 🗁 Radial Gradients

A radial gradient transitions outward from a central point.

```css
.circle {
    background-image: radial-gradient(
        circle,
        white,
        blue
    );
}
```

**Ellipse gradient**

```css
.ellipse {
    background-image: radial-gradient(
        ellipse,
        white,
        blue
    );
}
```

**Positioning the gradient**

```css
.gradient {
    background-image: radial-gradient(
        circle at top right,
        yellow,
        orange,
        red
    );
}
```

**Controlling gradient size**

```css
.gradient {
    background-image: radial-gradient(
        circle closest-side,
        white,
        blue
    );
}
```

Common size keywords include:

* `closest-side`
* `farthest-side`
* `closest-corner`
* `farthest-corner`

# 🗁 Conic Gradients

A conic gradient transitions between colors around a central point.

```css
.chart {
    background-image: conic-gradient(
        red,
        yellow,
        green,
        blue,
        red
    );
}
```

**Starting angle**

```css
.chart {
    background-image: conic-gradient(
        from 90deg,
        red,
        yellow,
        green,
        blue
    );
}
```

**Positioning**

```css
.chart {
    background-image: conic-gradient(
        at center,
        red,
        yellow,
        blue
    );
}
```

Conic gradients are useful for pie charts, color wheels, decorative patterns, and circular progress indicators.

# 🗁 Repeating Gradients

Repeating gradients repeat their color pattern across the background.

**Repeating linear gradient**

```css
.pattern {
    background-image: repeating-linear-gradient(
        45deg,
        #2563eb 0,
        #2563eb 10px,
        #ffffff 10px,
        #ffffff 20px
    );
}
```

**Repeating radial gradient**

```css
.pattern {
    background-image: repeating-radial-gradient(
        circle,
        #2563eb 0,
        #2563eb 5px,
        #ffffff 5px,
        #ffffff 10px
    );
}
```

**Repeating conic gradient**

```css
.pattern {
    background-image: repeating-conic-gradient(
        red 0deg 10deg,
        white 10deg 20deg
    );
}
```

Repeating gradients are useful for stripes, grids, circular patterns, and decorative backgrounds.

# 🗁 Background Overlays

A background overlay places a semi-transparent color or gradient over an image.

```css
.hero {
    min-height: 400px;

    background-image:
        linear-gradient(
            rgb(0 0 0 / 60%),
            rgb(0 0 0 / 60%)
        ),
        url("../images/hero.jpg");

    background-size: cover;
    background-position: center;
}
```

This improves text contrast when content appears over a photograph.

A gradient overlay can also vary in transparency.

```css
.hero {
    background-image:
        linear-gradient(
            to bottom,
            rgb(0 0 0 / 10%),
            rgb(0 0 0 / 75%)
        ),
        url("../images/hero.jpg");

    background-size: cover;
    background-position: center;
}
```

# 🗁 Backgrounds and Accessibility

Backgrounds and colors should support readable and accessible interfaces.

**Maintain sufficient contrast**

Text must remain readable against its background.

Avoid combinations where foreground and background colors are too similar.

**Do not communicate information using color alone**

Use text, icons, labels, or other visual indicators alongside color.

```html
<p class="error">
    <strong>Error:</strong> Email address is invalid.
</p>
```

```css
.error {
    color: #b91c1c;
    background-color: #fee2e2;
    padding: 12px;
}
```

**Preserve visible focus indicators**

```css
button:focus-visible {
    outline: 3px solid #2563eb;
    outline-offset: 3px;
}
```

**Respect reduced motion preferences**

Background animations and other decorative motion should respect user preferences.

```css
.animated-background {
    animation: background-move 10s infinite alternate;
}

@media (prefers-reduced-motion: reduce) {
    .animated-background {
        animation: none;
    }
}
```

# 🗁 Practical Examples

**Hero section with image and overlay**

```html
<section class="hero">
    <div class="hero-content">
        <h1>Build Something Great</h1>
        <p>Create modern and responsive websites.</p>
        <a href="#services" class="hero-button">Explore</a>
    </div>
</section>
```

```css
.hero {
    min-height: 500px;

    display: grid;
    place-items: center;

    padding: 40px;

    background-image:
        linear-gradient(
            rgb(15 23 42 / 75%),
            rgb(15 23 42 / 40%)
        ),
        url("../images/hero.jpg");

    background-position: center;
    background-size: cover;
    background-repeat: no-repeat;

    color: white;
    text-align: center;
}

.hero-content {
    max-width: 700px;
}

.hero-button {
    display: inline-block;
    padding: 12px 24px;

    background-color: #2563eb;
    color: white;

    text-decoration: none;
    border-radius: 6px;
}
```

**Gradient button**

```css
.button {
    padding: 12px 24px;

    background-image: linear-gradient(
        135deg,
        #2563eb,
        #7c3aed
    );

    color: white;
    border: none;
    border-radius: 8px;

    cursor: pointer;
    transition: filter 0.2s ease;
}

.button:hover {
    filter: brightness(1.1);
}
```

**Gradient border effect**

```css
.gradient-border {
    padding: 2px;
    border-radius: 12px;

    background-image: linear-gradient(
        135deg,
        #2563eb,
        #9333ea
    );
}

.gradient-border-content {
    padding: 20px;
    border-radius: 10px;
    background-color: white;
}
```

**Dark overlay card**

```css
.image-card {
    min-height: 300px;

    background-image:
        linear-gradient(
            to top,
            rgb(0 0 0 / 80%),
            transparent
        ),
        url("../images/card.jpg");

    background-position: center;
    background-size: cover;

    color: white;
}
```

**Color palette using custom properties**

```css
:root {
    --color-primary: #2563eb;
    --color-primary-dark: #1d4ed8;

    --color-secondary: #7c3aed;

    --color-success: #16a34a;
    --color-warning: #d97706;
    --color-danger: #dc2626;

    --color-background: #f8fafc;
    --color-surface: #ffffff;

    --color-text: #1e293b;
    --color-muted: #64748b;
    --color-border: #e2e8f0;
}

body {
    background-color: var(--color-background);
    color: var(--color-text);
}

.card {
    background-color: var(--color-surface);
    border: 1px solid var(--color-border);
}

.button-primary {
    background-color: var(--color-primary);
    color: white;
}
```

# 🗁 Common Mistakes

* Using `background-image` when `background-color` is sufficient.
* Forgetting to set an element's dimensions when its background image has no content to establish its size.
* Using `background-size: cover` without considering image cropping.
* Using `background-size: contain` when the background must fill the entire element.
* Forgetting `background-repeat: no-repeat` for images that should appear only once.
* Using low-contrast text over background images.
* Assuming `background-attachment: fixed` behaves identically on all devices.
* Overusing gradients and background effects, making interfaces visually distracting.
* Accidentally resetting other background properties when using the shorthand.
* Using color alone to communicate errors, warnings, or success states.
* Choosing colors without considering color contrast and readability.

# 🗁 Key Takeaways

* CSS supports named, hexadecimal, RGB, HSL, HWB, LAB, LCH, OKLAB, and OKLCH colors.
* Alpha channels control color transparency.
* `currentColor` reuses the element's computed text color.
* CSS custom properties make color systems reusable and maintainable.
* `background-color` defines a solid background color.
* `background-image` supports images, gradients, and multiple background layers.
* `background-repeat`, `background-position`, and `background-size` control image presentation.
* `background-attachment` controls background scrolling behavior.
* `background-origin` and `background-clip` control background positioning and painting areas.
* Linear, radial, conic, and repeating gradients create backgrounds without external image files.
* Accessible color combinations improve readability and usability.

# 🗁 Further Learning

* [MDN — CSS Colors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_colors)
* [MDN — CSS Backgrounds and Borders](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_backgrounds_and_borders)
* [MDN — Background](https://developer.mozilla.org/en-US/docs/Web/CSS/background)
* [MDN — Linear Gradients](https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/linear-gradient)
* [MDN — Radial Gradients](https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/radial-gradient)
* [MDN — Conic Gradients](https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/conic-gradient)
* [MDN — CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)
