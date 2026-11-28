# Font Optimization in Next.js

Typography is an important part of frontend design. Fonts influence readability, visual hierarchy, branding, accessibility, and the overall user experience.

However, loading fonts incorrectly can negatively affect application performance.

External font requests, large font files, unnecessary font weights, and delayed font rendering can cause:

* Slower page loading.
* Layout shifts.
* Flash of Unstyled Text (FOUT).
* Flash of Invisible Text (FOIT).
* Increased network requests.
* Unnecessary bandwidth consumption.

Next.js provides built-in font optimization through `next/font`.

It supports local fonts and Google Fonts while helping applications reduce external font-loading dependencies.

# 🗁 Understanding Font Optimization

Font optimization is the process of delivering fonts efficiently while maintaining readability and visual quality.

Common techniques include:

* Using modern font formats.
* Loading only required font weights.
* Using variable fonts.
* Subsetting fonts.
* Preloading critical font files.
* Self-hosting fonts.
* Reducing external network requests.
* Using appropriate fallback fonts.

For example, consider an application that loads an entire font family with multiple weights:

```text
Font Family: Example Sans

100 - Thin
200 - Extra Light
300 - Light
400 - Regular
500 - Medium
600 - Semi Bold
700 - Bold
800 - Extra Bold
900 - Black
```

If the application only uses regular and bold text, downloading every weight creates unnecessary overhead.

Loading only the required font resources improves efficiency.

# 🗁 Understanding next/font

Next.js provides the `next/font` module for loading and optimizing fonts.

It supports:

* Google Fonts.
* Local font files.
* Variable fonts.
* Font subsets.
* Font weights.
* Font styles.
* CSS variables.

Importing a Google Font:

```tsx
import { Inter } from "next/font/google";
```

Importing a local font:

```tsx
import localFont from "next/font/local";
```

The `next/font` system downloads and self-hosts supported font resources during the build process.

This avoids the need for the browser to request Google Fonts directly at runtime when using the Google Fonts integration.

# 🗁 Using Google Fonts

Google Fonts provides a large collection of publicly available font families.

Next.js supports Google Fonts through `next/font/google`.

Example:

```tsx
// app/layout.tsx

import { Inter } from "next/font/google";
import type { ReactNode } from "react";

const inter = Inter({
  subsets: ["latin"],
  display: "swap",
});

export default function RootLayout({
  children,
}: Readonly<{
  children: ReactNode;
}>) {
  return (
    <html lang="en">
      <body className={inter.className}>
        {children}
      </body>
    </html>
  );
}
```

Explanation:

| Property | Purpose |
| --- | --- |
| `Inter` | Selects the font family |
| `subsets` | Specifies required character subsets |
| `display` | Controls font-display behavior |
| `className` | Applies the generated font class |

The font is configured once and applied throughout the application.

Next.js fetches the required font files during the build process. A build therefore requires access to the Google Fonts resources when using this integration.

# 🗁 Using Font Weights

You can specify the font weights required by your application.

Example:

```tsx
// app/layout.tsx

import { Roboto } from "next/font/google";

const roboto = Roboto({
  subsets: ["latin"],
  weight: ["400", "500", "700"],
});
```

The available weights depend on the selected font family.

Avoid requesting weights that the application does not use.

For example:

```tsx
const roboto = Roboto({
  subsets: ["latin"],
  weight: ["400", "700"],
});
```

This configuration requests regular and bold weights.

# 🗁 Using Variable Fonts

Variable fonts support multiple weight or style variations within a single font file.

Instead of loading separate files for several weights, a variable font can provide a continuous range of supported values.

Example:

```tsx
// app/layout.tsx

import { Inter } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  display: "swap",
});
```

Some font families expose variable weight ranges without requiring a `weight` property.

You can control the font weight using CSS:

```css
.heading {
  font-weight: 750;
}

.body {
  font-weight: 400;
}

.description {
  font-weight: 550;
}
```

Variable fonts are useful for:

* Flexible typography systems.
* Responsive design.
* Fine-grained font-weight control.
* Reducing the number of font files.
* Consistent visual hierarchy.

Always check the font family's supported variation axes.

# 🗁 Using CSS Variables

Next.js allows fonts to be exposed through CSS custom properties.

This is useful when building applications with Tailwind CSS, CSS Modules, or a centralized design system.

Example:

```tsx
// app/layout.tsx

import { Inter } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  variable: "--font-inter",
});

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body className={inter.variable}>
        {children}
      </body>
    </html>
  );
}
```

Use the variable in CSS:

```css
body {
  font-family: var(--font-inter), sans-serif;
}
```

You can also define a font system:

```css
:root {
  --font-body: var(--font-inter), sans-serif;
  --font-heading: var(--font-inter), sans-serif;
}

body {
  font-family: var(--font-body);
}

h1,
h2,
h3 {
  font-family: var(--font-heading);
}
```

CSS variables make font configuration easier to maintain across large applications.

# 🗁 Using Local Fonts

Local fonts are font files stored inside your application.

They are useful when:

* Using licensed commercial fonts.
* Working with custom brand typography.
* Avoiding build-time Google Fonts downloads.
* Requiring complete control over font hosting.
* Supporting offline or restricted build environments.

Example directory structure:

```text
src/
├── app/
│   ├── layout.tsx
│   └── page.tsx
└── assets/
    └── fonts/
        ├── inter-regular.woff2
        └── inter-bold.woff2
```

Load local fonts:

```tsx
// app/layout.tsx

import localFont from "next/font/local";

const inter = localFont({
  src: [
    {
      path: "../assets/fonts/inter-regular.woff2",
      weight: "400",
      style: "normal",
    },
    {
      path: "../assets/fonts/inter-bold.woff2",
      weight: "700",
      style: "normal",
    },
  ],
  display: "swap",
});

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body className={inter.className}>
        {children}
      </body>
    </html>
  );
}
```

The `src` property accepts an array when defining multiple font files and their associated weights or styles.

# 🗁 Using a Local Variable Font

A variable font can be loaded using a single local font file.

Example:

```tsx
// app/layout.tsx

import localFont from "next/font/local";

const brandFont = localFont({
  src: "../assets/fonts/brand-variable.woff2",
  weight: "100 900",
  display: "swap",
  variable: "--font-brand",
});
```

Apply the font:

```tsx
<body className={brandFont.variable}>
  {children}
</body>
```

Use it in CSS:

```css
body {
  font-family: var(--font-brand), sans-serif;
}
```

The weight range must match the actual variable font capabilities.

# 🗁 Understanding Font Formats

Different font formats have different characteristics.

| Format | Description |
| --- | --- |
| WOFF | Web font format with compression |
| WOFF2 | Modern compressed web font format |
| TTF | TrueType font format |
| OTF | OpenType font format |
| EOT | Legacy embedded OpenType format |

WOFF2 is generally preferred for modern web applications because it provides efficient compression and broad modern browser support.

Example local font files:

```text
fonts/
├── inter-regular.woff2
├── inter-medium.woff2
└── inter-bold.woff2
```

Use font files that are appropriate for web delivery and verify that their licensing permits web embedding.

# 🗁 Understanding Font Display

The CSS `font-display` property controls how text appears while a web font is loading.

Next.js font configuration supports the `display` option.

Common values:

| Value | Behavior |
| --- | --- |
| `auto` | Browser chooses the behavior |
| `block` | Initially hides text while waiting for the font |
| `swap` | Displays fallback text immediately and swaps when ready |
| `fallback` | Uses a short block period followed by a limited swap period |
| `optional` | Allows the browser to decide whether to use the downloaded font |

Example:

```tsx
const inter = Inter({
  subsets: ["latin"],
  display: "swap",
});
```

With `swap`, the browser displays a fallback font first and replaces it with the downloaded font when available.

This improves text visibility during font loading.

# 🗁 Understanding Fallback Fonts

Fallback fonts are alternative fonts used when the primary font is unavailable or has not loaded.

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

The browser attempts to use fonts in the declared order.

A fallback stack improves reliability across different environments.

When selecting fallback fonts, consider:

* Similar visual appearance.
* Character coverage.
* Font metrics.
* Readability.
* Language support.

A good fallback font can reduce noticeable layout changes when the primary font loads.

# 🗁 Preventing Layout Shifts

A layout shift occurs when elements unexpectedly change position or dimensions.

Font loading can cause layout shifts because different fonts have different character widths and line heights.

For example:

```text
Fallback Font:
Welcome to our application

Custom Font:
Welcome to our application
```

The text may occupy different widths, causing surrounding elements to move.

Next.js font optimization includes support for generating fallback font adjustments to reduce layout differences.

You can also define a fallback stack:

```css
body {
  font-family:
    var(--font-inter),
    Arial,
    sans-serif;
}
```

For critical typography, consider:

* Similar fallback font metrics.
* Consistent line heights.
* Appropriate font sizes.
* Stable container dimensions.
* Testing with slow network conditions.

The goal is to reduce unexpected layout changes during font loading.

# 🗁 Preloading Fonts

Preloading allows important font resources to be requested early.

Next.js automatically preloads relevant font files used by a page or layout when appropriate.

When using `next/font`, you generally do not need to manually create preload links.

Example:

```tsx
import { Inter } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  display: "swap",
});
```

Next.js manages font resource delivery based on the font configuration and usage.

Avoid manually preloading every font weight.

Excessive preloading can compete with more important resources such as critical images and stylesheets.

# 🗁 Font Subsetting

A font subset contains characters for a particular writing system or language range.

For example:

* Latin.
* Latin Extended.
* Cyrillic.
* Greek.
* Arabic.

Subsetting reduces unnecessary font data when an application only needs specific character sets.

Example:

```tsx
import { Inter } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
});
```

For applications supporting multiple languages, select the required subsets.

Do not exclude character sets that your users need.

# 🗁 Supporting Multiple Languages

Applications that support multiple languages may require different font families or character subsets.

For example, an application may use:

* Inter for English.
* Noto Sans Bengali for Bengali.
* Noto Sans Arabic for Arabic.

You can define multiple fonts:

```tsx
// app/layout.tsx

import { Inter } from "next/font/google";
import localFont from "next/font/local";

const inter = Inter({
  subsets: ["latin"],
  variable: "--font-inter",
});

const bengali = localFont({
  src: "../assets/fonts/noto-sans-bengali.woff2",
  variable: "--font-bengali",
});

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body
        className={`${inter.variable} ${bengali.variable}`}
      >
        {children}
      </body>
    </html>
  );
}
```

Use the appropriate font according to the document language or a language-specific section.

```css
:lang(en) {
  font-family: var(--font-inter), sans-serif;
}

:lang(bn) {
  font-family: var(--font-bengali), sans-serif;
}
```

For a multilingual application, verify that the selected fonts contain the required characters.

# 🗁 Using Fonts with Tailwind CSS

Fonts can be integrated into Tailwind CSS through CSS variables.

First, configure the font in the root layout:

```tsx
// app/layout.tsx

import { Inter } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  variable: "--font-inter",
});

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body className={inter.variable}>
        {children}
      </body>
    </html>
  );
}
```

For Tailwind CSS v4, define a font theme:

```css
/* app/globals.css */

@import "tailwindcss";

@theme inline {
  --font-sans: var(--font-inter);
}
```

Now use the font utility:

```tsx
export default function HomePage() {
  return (
    <main className="font-sans">
      <h1 className="text-4xl font-bold">
        Welcome
      </h1>

      <p className="text-base">
        Building modern applications with Next.js.
      </p>
    </main>
  );
}
```

The exact Tailwind configuration depends on the installed Tailwind version.

# 🗁 Using Fonts with CSS Modules

CSS Modules provide scoped styles for individual components.

Example:

```text
app/
├── layout.tsx
├── page.tsx
└── components/
    ├── Heading.tsx
    └── Heading.module.css
```

Component:

```tsx
// app/components/Heading.tsx

import styles from "./Heading.module.css";

export default function Heading() {
  return (
    <h1 className={styles.heading}>
      Welcome to Next.js
    </h1>
  );
}
```

CSS Module:

```css
/* app/components/Heading.module.css */

.heading {
  font-size: 2rem;
  font-weight: 700;
  line-height: 1.2;
}
```

The component inherits the font configured by its parent unless another font is explicitly applied.

# 🗁 Organizing a Typography System

Large applications should use a consistent typography system.

A typography system defines reusable font families, sizes, weights, and line heights.

Example:

```css
:root {
  --font-heading: var(--font-inter), sans-serif;
  --font-body: var(--font-inter), sans-serif;

  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;
  --text-3xl: 1.875rem;
  --text-4xl: 2.25rem;
}

body {
  font-family: var(--font-body);
  font-size: var(--text-base);
  line-height: 1.6;
}

h1,
h2,
h3 {
  font-family: var(--font-heading);
  line-height: 1.2;
}

h1 {
  font-size: var(--text-4xl);
}

h2 {
  font-size: var(--text-3xl);
}

h3 {
  font-size: var(--text-2xl);
}
```

This approach makes typography consistent and easier to maintain.

# 🗁 Using Fonts in Nested Layouts

Next.js supports nested layouts, allowing different application sections to have different typography configurations.

For example:

```text
app/
├── layout.tsx
├── page.tsx
└── dashboard/
    ├── layout.tsx
    └── page.tsx
```

Root layout:

```tsx
// app/layout.tsx

import { Inter } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  variable: "--font-inter",
});

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body className={inter.variable}>
        {children}
      </body>
    </html>
  );
}
```

Dashboard layout:

```tsx
// app/dashboard/layout.tsx

import { Roboto_Mono } from "next/font/google";

const robotoMono = Roboto_Mono({
  subsets: ["latin"],
});

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <section className={robotoMono.className}>
      {children}
    </section>
  );
}
```

The dashboard section can use a different font while the rest of the application inherits the root font.

# 🗁 Font Optimization and Performance

Font loading affects several performance metrics.

Important metrics include:

| Metric | Relationship to Fonts |
| --- | --- |
| LCP | Font loading can affect the rendering of text-based LCP elements |
| CLS | Font metric differences can cause layout shifts |
| FCP | Font loading behavior can influence when readable content appears |
| INP | Font loading is not a direct INP metric, but excessive frontend work can affect responsiveness |

For effective font performance:

* Load only necessary font families.
* Prefer WOFF2 where appropriate.
* Use variable fonts when beneficial.
* Select only required weights.
* Avoid unnecessary font styles.
* Use `display: "swap"` where appropriate.
* Avoid excessive preloading.
* Use suitable fallback fonts.
* Test multilingual character coverage.
* Monitor layout shifts.

# 🗁 Common Font Optimization Mistakes

**Loading too many font weights**

Downloading unused weights increases resource consumption.

**Using too many font families**

Multiple families can increase the number of requests and font resources.

**Using unnecessary external font requests**

Runtime requests to external font providers can introduce additional network dependencies.

**Ignoring font subsets**

Loading unnecessary character sets can increase file sizes.

**Using incorrect font weights**

Requesting unsupported weights can cause unexpected font rendering.

**Using a poor fallback font**

Different font metrics can create noticeable layout shifts.

**Preloading every font**

Excessive preload requests compete for network resources.

**Ignoring language support**

A font may not contain the characters required by the application's users.

**Mixing font configuration across components**

Inconsistent font definitions make typography difficult to maintain.

# 🗁 Best Practices

* Use `next/font` for application font integration.
* Prefer local fonts when build-time external font access or hosting control is important.
* Use Google Fonts integration when the selected family is suitable.
* Prefer WOFF2 for modern web font delivery.
* Load only required font weights and styles.
* Prefer variable fonts when they reduce resource overhead.
* Define reusable CSS font variables.
* Configure appropriate fallback fonts.
* Use font subsets carefully.
* Support all required writing systems.
* Avoid unnecessary font preloading.
* Establish a consistent typography scale.
* Keep font configuration centralized.
* Test font rendering on different devices.
* Monitor CLS and other Core Web Vitals.

# 🗁 Practical Exercises

**Exercise: Configure a Google Font**

* Create a Next.js application.
* Import Inter using `next/font/google`.
* Configure the Latin subset.
* Apply the font to the root layout.
* Verify the rendered typography.

**Exercise: Configure Local Fonts**

* Add WOFF2 font files.
* Import them using `next/font/local`.
* Configure regular and bold weights.
* Apply the font globally.
* Compare local font loading behavior.

**Exercise: Use Variable Fonts**

* Obtain a variable font.
* Configure its supported weight range.
* Apply different font weights.
* Verify that the font renders correctly.

**Exercise: Create a Typography System**

* Define font-family variables.
* Define heading sizes.
* Define body text sizes.
* Define font weights.
* Define line heights.
* Apply the system across components.

**Exercise: Support Multiple Languages**

* Configure English and Bengali fonts.
* Add language-specific CSS selectors.
* Render both languages.
* Verify character coverage and fallback behavior.

**Exercise: Integrate Tailwind CSS**

* Configure a font using `next/font`.
* Expose it through a CSS variable.
* Configure the Tailwind font theme.
* Apply typography utilities.
* Verify the generated styles.

**Exercise: Analyze Font Performance**

* Inspect font requests in browser developer tools.
* Compare font file sizes.
* Check font loading behavior.
* Inspect layout shifts.
* Remove unused font weights.
* Compare performance before and after optimization.

# 🗁 Key Takeaways

* Font optimization improves typography delivery and application performance.
* Next.js provides `next/font/google` and `next/font/local`.
* Google Fonts are downloaded and self-hosted during the build process when using the integration.
* Local fonts provide greater control over font hosting and licensing.
* Variable fonts can provide multiple weights through a single font resource.
* WOFF2 is generally preferred for modern web font delivery.
* Font subsets reduce unnecessary character data.
* `display: "swap"` helps keep text visible during font loading.
* CSS variables make typography configuration reusable.
* Appropriate fallback fonts help reduce layout instability.
* Next.js manages relevant font preloading automatically.
* A centralized typography system improves consistency and maintainability.
