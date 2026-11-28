# Tailwind CSS Text Utilities

Text styling is an essential part of building readable and visually consistent interfaces. Tailwind CSS provides utility classes for controlling text size, color, alignment, line height, letter spacing, decoration, wrapping, and other typography properties.

This document focuses on text styling in **Tailwind CSS v4**.

# 🗁 Text Size

The `font-size` property controls how large or small text appears.

Tailwind provides predefined text-size utilities.

| Utility | Default font size |
| --- | ---: |
| `text-xs` | 0.75rem |
| `text-sm` | 0.875rem |
| `text-base` | 1rem |
| `text-lg` | 1.125rem |
| `text-xl` | 1.25rem |
| `text-2xl` | 1.5rem |
| `text-3xl` | 1.875rem |
| `text-4xl` | 2.25rem |
| `text-5xl` | 3rem |
| `text-6xl` | 3.75rem |
| `text-7xl` | 4.5rem |
| `text-8xl` | 6rem |
| `text-9xl` | 8rem |

Example:

```html
<div class="space-y-2">
  <p class="text-xs">Extra small text</p>
  <p class="text-sm">Small text</p>
  <p class="text-base">Normal text</p>
  <p class="text-lg">Large text</p>
  <p class="text-xl">Extra large text</p>
  <p class="text-2xl">Heading text</p>
  <p class="text-4xl">Large heading</p>
</div>
```

You can also use arbitrary font sizes:

```html
<p class="text-[17px]">
  Custom font size
</p>

<h1 class="text-[2.75rem]">
  Custom heading size
</h1>
```

Use predefined sizes for consistency and arbitrary values when a design requires a specific measurement.

# 🗁 Text Color

The `color` property controls the foreground color of text.

Tailwind provides color utilities using color names and shade levels.

Example:

```html
<div class="space-y-2">
  <p class="text-red-500">Red text</p>
  <p class="text-blue-500">Blue text</p>
  <p class="text-green-600">Green text</p>
  <p class="text-gray-700">Gray text</p>
  <p class="text-purple-600">Purple text</p>
</div>
```

Color utilities follow a naming pattern:

```text
text-{color}-{shade}
```

Examples:

* `text-red-500`
* `text-blue-600`
* `text-green-700`
* `text-gray-900`

You can use arbitrary colors:

```html
<p class="text-[#2563eb]">
  Custom hexadecimal color
</p>

<p class="text-[rgb(30,64,175)]">
  Custom RGB color
</p>
```

For reusable brand colors, define theme variables:

```css
@import "tailwindcss";

@theme {
  --color-brand: #2563eb;
  --color-brand-dark: #1e40af;
}
```

Usage:

```html
<h1 class="text-brand">
  Brand-colored heading
</h1>

<p class="text-brand-dark">
  Supporting text
</p>
```

# 🗁 Text Alignment

The `text-align` property controls horizontal text alignment.

| Utility | CSS value |
| --- | --- |
| `text-left` | `left` |
| `text-center` | `center` |
| `text-right` | `right` |
| `text-justify` | `justify` |
| `text-start` | `start` |
| `text-end` | `end` |

Example:

```html
<div class="space-y-4">
  <p class="text-left">
    Left-aligned text
  </p>

  <p class="text-center">
    Center-aligned text
  </p>

  <p class="text-right">
    Right-aligned text
  </p>

  <p class="text-justify">
    Justified text distributes spacing between words
    so that the lines align with both container edges.
  </p>
</div>
```

`text-start` and `text-end` are logical alignment utilities. They adapt to the writing direction, making them useful for multilingual interfaces.

# 🗁 Line Height

The `line-height` property controls the vertical distance between lines of text.

Tailwind provides line-height utilities.

| Utility | Default line height |
| --- | ---: |
| `leading-none` | 1 |
| `leading-tight` | 1.25 |
| `leading-snug` | 1.375 |
| `leading-normal` | 1.5 |
| `leading-relaxed` | 1.625 |
| `leading-loose` | 2 |

Example:

```html
<div class="space-y-4">
  <p class="leading-none">
    Compact line spacing for short text.
  </p>

  <p class="leading-tight">
    Tight line spacing for headings and compact content.
  </p>

  <p class="leading-normal">
    Normal line spacing for general content.
  </p>

  <p class="leading-relaxed">
    Relaxed line spacing improves readability for longer
    paragraphs.
  </p>

  <p class="leading-loose">
    Loose line spacing creates additional vertical space
    between lines.
  </p>
</div>
```

You can also define a specific line height:

```html
<p class="text-base leading-7">
  This paragraph uses a line height of 1.75rem.
</p>
```

A comfortable line height is particularly important for long-form content.

# 🗁 Letter Spacing

The `letter-spacing` property controls the horizontal space between characters.

Tailwind provides these utilities:

| Utility | Description |
| --- | --- |
| `tracking-tighter` | Very tight spacing |
| `tracking-tight` | Tight spacing |
| `tracking-normal` | Normal spacing |
| `tracking-wide` | Wide spacing |
| `tracking-wider` | Wider spacing |
| `tracking-widest` | Widest spacing |

Example:

```html
<div class="space-y-3">
  <p class="tracking-tighter">
    Tighter letter spacing
  </p>

  <p class="tracking-tight">
    Tight letter spacing
  </p>

  <p class="tracking-normal">
    Normal letter spacing
  </p>

  <p class="tracking-wide">
    Wide letter spacing
  </p>

  <p class="tracking-wider">
    Wider letter spacing
  </p>

  <p class="tracking-widest">
    Widest letter spacing
  </p>
</div>
```

Custom letter spacing:

```html
<h1 class="tracking-[0.15em]">
  CUSTOM SPACING
</h1>
```

Letter spacing is commonly adjusted for headings, navigation labels, and uppercase text.

# 🗁 Text Decoration

Text decoration controls visual lines associated with text.

Tailwind provides utilities for underlines, overlines, line-through effects, and removing decoration.

| Utility | Description |
| --- | --- |
| `underline` | Adds an underline |
| `overline` | Adds an overline |
| `line-through` | Adds a line through the text |
| `no-underline` | Removes text decoration |

Example:

```html
<div class="space-y-3">
  <p class="underline">
    Underlined text
  </p>

  <p class="overline">
    Overlined text
  </p>

  <p class="line-through">
    Deleted or completed text
  </p>

  <a href="#" class="no-underline">
    Link without underline
  </a>
</div>
```

# 🗁 Text Decoration Color

You can customize the color of an underline or other text decoration.

Example:

```html
<p class="underline decoration-red-500">
  Red underline
</p>

<p class="underline decoration-blue-600">
  Blue underline
</p>

<p class="line-through decoration-gray-400">
  Gray line-through
</p>
```

You can also use arbitrary colors:

```html
<p class="underline decoration-[#16a34a]">
  Custom decoration color
</p>
```

# 🗁 Text Decoration Style

The `text-decoration-style` property controls the appearance of decoration lines.

| Utility | CSS value |
| --- | --- |
| `decoration-solid` | `solid` |
| `decoration-double` | `double` |
| `decoration-dotted` | `dotted` |
| `decoration-dashed` | `dashed` |
| `decoration-wavy` | `wavy` |

Example:

```html
<div class="space-y-3">
  <p class="underline decoration-solid">
    Solid underline
  </p>

  <p class="underline decoration-double">
    Double underline
  </p>

  <p class="underline decoration-dotted">
    Dotted underline
  </p>

  <p class="underline decoration-dashed">
    Dashed underline
  </p>

  <p class="underline decoration-wavy decoration-red-500">
    Wavy red underline
  </p>
</div>
```

# 🗁 Text Decoration Thickness and Offset

You can control the thickness of a decoration line.

Example:

```html
<p class="underline decoration-1">
  Thin underline
</p>

<p class="underline decoration-2">
  Medium underline
</p>

<p class="underline decoration-4">
  Thick underline
</p>
```

The `underline-offset-*` utilities control the distance between the text and its underline.

```html
<div class="space-y-4">
  <p class="underline underline-offset-2">
    Small underline offset
  </p>

  <p class="underline underline-offset-4">
    Medium underline offset
  </p>

  <p class="underline underline-offset-8">
    Large underline offset
  </p>
</div>
```

These utilities are useful for creating more polished links and interactive text.

# 🗁 Text Transform

The `text-transform` property controls the capitalization of text.

| Utility | CSS value |
| --- | --- |
| `uppercase` | `uppercase` |
| `lowercase` | `lowercase` |
| `capitalize` | `capitalize` |
| `normal-case` | `none` |

Example:

```html
<div class="space-y-2">
  <p class="uppercase">
    This text becomes uppercase.
  </p>

  <p class="lowercase">
    THIS TEXT BECOMES LOWERCASE.
  </p>

  <p class="capitalize">
    this text capitalizes each word.
  </p>

  <p class="normal-case">
    Normal text transformation.
  </p>
</div>
```

Text transformation changes the visual presentation, not the original text content.

# 🗁 Text Overflow

The `text-overflow` property controls how overflowing text is displayed when it cannot fit inside its container.

Tailwind provides:

| Utility | Description |
| --- | --- |
| `truncate` | Hides overflow and displays an ellipsis |
| `text-ellipsis` | Uses an ellipsis for overflowing text |
| `text-clip` | Clips overflowing text |

The `truncate` utility combines:

* `overflow: hidden`
* `text-overflow: ellipsis`
* `white-space: nowrap`

Example:

```html
<div class="w-64">
  <p class="truncate">
    This is a very long sentence that will be truncated
    when it exceeds the available container width.
  </p>
</div>
```

You can also control the properties separately:

```html
<div class="w-64 overflow-hidden whitespace-nowrap text-ellipsis">
  This is a long text with an ellipsis.
</div>
```

For multiline truncation, use line-clamp utilities:

```html
<div class="line-clamp-3">
  Tailwind CSS provides utilities for controlling text
  overflow. Multiline truncation is useful for cards,
  article previews, product descriptions, and other
  content where only a limited number of lines should
  be visible.
</div>
```

`line-clamp-3` limits the displayed content to three lines.

# 🗁 Whitespace Handling

The `white-space` property controls how spaces, tabs, and line breaks are handled.

| Utility | Description |
| --- | --- |
| `whitespace-normal` | Normal wrapping behavior |
| `whitespace-nowrap` | Prevents wrapping |
| `whitespace-pre` | Preserves whitespace and line breaks |
| `whitespace-pre-line` | Preserves line breaks but collapses spaces |
| `whitespace-pre-wrap` | Preserves whitespace and allows wrapping |
| `whitespace-break-spaces` | Preserves spaces and allows wrapping according to CSS break-spaces behavior |

Example:

```html
<div class="space-y-4">
  <p class="whitespace-normal">
    This text wraps normally when the container becomes narrow.
  </p>

  <p class="whitespace-nowrap">
    This text stays on a single line.
  </p>

  <p class="whitespace-pre">
    Line one
    Line two
    Line three
  </p>

  <p class="whitespace-pre-line">
    Line one
    Line two
    Line three
  </p>
</div>
```

Use `whitespace-nowrap` carefully because long text may overflow its container.

# 🗁 Word Breaking and Wrapping

Word-breaking utilities control how long words and strings behave when they exceed the available width.

| Utility | Description |
| --- | --- |
| `break-normal` | Normal word breaking behavior |
| `break-words` | Allows long words to break when necessary |
| `break-all` | Allows breaking between any characters |
| `break-keep` | Prevents normal word breaking, particularly useful for CJK text |

Example:

```html
<div class="w-48 space-y-4">
  <p class="break-normal">
    Normal word breaking behavior.
  </p>

  <p class="break-words">
    https://example.com/averylongunbrokenurlthatmightoverflow
  </p>

  <p class="break-all">
    https://example.com/averylongunbrokenurlthatmightoverflow
  </p>
</div>
```

Use `break-words` for long URLs, identifiers, and user-generated content.

`break-all` can make ordinary text harder to read because it may break words at arbitrary character positions.

# 🗁 Text Indentation

The `text-indent` property controls the indentation of the first line of text in a block.

Example:

```html
<p class="indent-8">
  The first line of this paragraph is indented.
  Subsequent lines start at the normal position.
  This behavior is useful for certain editorial
  and document-style layouts.
</p>
```

You can use arbitrary indentation values:

```html
<p class="indent-[2.5rem]">
  Paragraph with custom first-line indentation.
</p>
```

# 🗁 Vertical Alignment

The `vertical-align` property controls how inline or inline-block elements align relative to the surrounding text or line box.

Tailwind provides utilities such as:

| Utility | Description |
| --- | --- |
| `align-baseline` | Aligns with the baseline |
| `align-top` | Aligns with the top |
| `align-middle` | Aligns with the middle |
| `align-bottom` | Aligns with the bottom |
| `align-text-top` | Aligns with the top of the text |
| `align-text-bottom` | Aligns with the bottom of the text |
| `align-sub` | Subscript alignment |
| `align-super` | Superscript alignment |

Example:

```html
<p>
  Normal text
  <span class="align-super text-xs">superscript</span>
  and
  <span class="align-sub text-xs">subscript</span>
</p>
```

Vertical alignment is commonly useful for icons, mathematical expressions, and inline labels.

# 🗁 Responsive Text Styling

Tailwind allows you to apply different text utilities at different screen sizes.

Use responsive breakpoint prefixes:

| Prefix | Minimum width |
| --- | ---: |
| `sm:` | 40rem |
| `md:` | 48rem |
| `lg:` | 64rem |
| `xl:` | 80rem |
| `2xl:` | 96rem |

Example:

```html
<h1 class="text-2xl font-bold sm:text-3xl md:text-4xl lg:text-5xl">
  Responsive Typography
</h1>
```

The heading changes size according to the viewport width.

You can also adjust alignment and line height:

```html
<p class="text-left leading-6 md:text-center md:leading-8">
  This paragraph is left-aligned on smaller screens
  and centered on medium screens and larger.
</p>
```

Responsive typography helps maintain readability across mobile devices, tablets, laptops, and desktop screens.

# 🗁 Arbitrary Text Values

Tailwind supports arbitrary values when predefined utilities do not meet a design requirement.

Examples:

```html
<h1 class="text-[42px] tracking-[0.12em] leading-[1.2]">
  Custom Typography
</h1>

<p class="text-[#334155]">
  Custom text color
</p>

<p class="indent-[30px]">
  Custom text indentation
</p>
```

Arbitrary values are useful for precise designs, but reusable theme values are generally preferable for consistent application-wide styling.

# 🗁 Practical Example: Article Typography

The following example combines several text utilities into a readable article layout.

```html
<article class="mx-auto max-w-3xl space-y-6 p-6">

  <header class="space-y-3">
    <p class="text-sm font-semibold uppercase tracking-widest text-blue-600">
      Web Development
    </p>

    <h1 class="text-3xl font-bold leading-tight tracking-tight text-gray-900 md:text-5xl">
      Understanding Modern CSS
    </h1>

    <p class="text-lg leading-relaxed text-gray-600">
      Learn how modern CSS techniques help developers
      create responsive and maintainable interfaces.
    </p>
  </header>

  <div class="flex flex-wrap items-center gap-3 text-sm text-gray-500">
    <span>Published: November 21, 2026</span>
    <span>•</span>
    <span>8 min read</span>
  </div>

  <div class="space-y-4 text-base leading-8 text-gray-700">
    <p>
      CSS is responsible for the visual presentation of
      web documents. It controls layout, typography,
      colors, spacing, and responsive behavior.
    </p>

    <h2 class="text-2xl font-semibold text-gray-900">
      Why Typography Matters
    </h2>

    <p>
      Good typography improves readability, establishes
      hierarchy, and helps users understand information.
      Consistent font sizes and line heights make long
      content easier to read.
    </p>

    <p class="break-words">
      Learn more at
      <a
        href="https://developer.mozilla.org/"
        class="text-blue-600 underline decoration-blue-400 underline-offset-4 hover:text-blue-800"
      >
        MDN Web Docs
      </a>.
    </p>
  </div>

</article>
```

# 🗁 Best Practices

* Establish a consistent typography scale for the entire application.
* Use readable font sizes for body text.
* Maintain comfortable line heights for paragraphs.
* Use text colors with sufficient contrast against their backgrounds.
* Avoid excessive letter spacing in normal body text.
* Use `truncate` for single-line content that must fit within a fixed layout.
* Use `line-clamp-*` for multiline previews.
* Prefer `break-words` for long URLs and user-generated content.
* Use responsive utilities to adapt typography to different screen sizes.
* Prefer reusable theme values over repeatedly defining arbitrary styles.
* Use semantic HTML elements such as headings, paragraphs, and links instead of relying only on visual styling.

# 🗁 Key Takeaways

* `text-*` utilities control font size and text color.
* `text-left`, `text-center`, and `text-right` control alignment.
* `leading-*` controls line height.
* `tracking-*` controls letter spacing.
* `underline`, `overline`, and `line-through` control text decoration.
* `uppercase`, `lowercase`, and `capitalize` control text transformation.
* `truncate` and `line-clamp-*` help manage overflowing content.
* `whitespace-*` controls whitespace and line-break behavior.
* `break-*` utilities control how long words and strings wrap.
* Responsive prefixes allow typography to adapt to different screen sizes.

# 🗁 Practice Exercises

* Create a heading hierarchy using different text sizes and weights.
* Build a paragraph with custom text color, line height, and letter spacing.
* Create a navigation menu using uppercase text and custom tracking.
* Style links with different underline colors, styles, and offsets.
* Create a product card with a truncated title and a three-line description.
* Experiment with `whitespace-nowrap`, `whitespace-pre`, and `whitespace-pre-wrap`.
* Build a responsive article layout with different typography at each breakpoint.
* Create a reusable typography system using Tailwind theme variables.
