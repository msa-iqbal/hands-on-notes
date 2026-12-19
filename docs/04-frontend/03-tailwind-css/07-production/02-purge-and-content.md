# Purge and Content Detection in Tailwind CSS

Tailwind CSS uses source detection to identify utility classes in project files and generate the CSS required by an application.

Understanding source detection is important because it determines which utility classes are included in the final stylesheet.

This topic also explains the traditional concept of *purging unused CSS*, which was commonly associated with Tailwind CSS v3.

In Tailwind CSS v4, automatic source detection is the standard approach. Developers generally do not need a separate purge configuration.

# 🗁 What Is CSS Purging?

CSS purging is the process of removing unused CSS rules from a stylesheet.

Traditional CSS frameworks often provide large collections of predefined styles. An application may use only a small portion of those styles, meaning the remaining CSS increases the stylesheet size without providing any value.

For example, a framework might contain styles for:

* Buttons.
* Navigation bars.
* Cards.
* Tables.
* Forms.
* Alerts.
* Modals.
* Responsive layouts.

If an application uses only buttons and cards, the remaining unused styles may unnecessarily increase the CSS payload.

CSS purging addresses this problem by removing styles that are not required.

# 🗁 How Tailwind Handles Unused CSS

Tailwind follows a different approach from frameworks that ship a large predefined stylesheet.

It detects utility class candidates in project source files and generates the corresponding CSS.

Example:

```html
<div class="flex items-center gap-4 rounded-lg bg-blue-600 p-6 text-white">
  Tailwind Content
</div>
```

Tailwind identifies the utility candidates:

* `flex`
* `items-center`
* `gap-4`
* `rounded-lg`
* `bg-blue-600`
* `p-6`
* `text-white`

It then generates the CSS required by those candidates.

The generated stylesheet does not need to contain every possible Tailwind utility combination.

# 🗁 Understanding Content Detection

Content detection is the process of scanning source files to identify utility class candidates.

In Tailwind CSS v4, automatic source detection handles this process by default.

Common source files include:

* HTML.
* JSX.
* TSX.
* JavaScript.
* TypeScript.
* Template files.
* Other supported text-based source files.

Example project:

```text
my-app/
├── src/
│   ├── components/
│   │   ├── Button.tsx
│   │   └── Card.tsx
│   │
│   ├── pages/
│   │   └── Home.tsx
│   │
│   └── styles/
│       └── globals.css
│
├── public/
├── package.json
└── vite.config.ts
```

Tailwind scans the relevant project sources and generates CSS for detected utility candidates.

# 🗁 Automatic Source Detection in Tailwind CSS v4

Tailwind CSS v4 automatically detects source files relative to the stylesheet being processed.

For a standard project, no additional configuration is required.

Example:

```css
@import "tailwindcss";
```

Component:

```tsx
export default function Button() {
  return (
    <button className="rounded-lg bg-blue-600 px-5 py-3 text-white hover:bg-blue-700">
      Submit
    </button>
  );
}
```

Tailwind detects the classes in the component and generates the necessary CSS.

This automatic behavior simplifies configuration and removes the need for the traditional `content` array in standard v4 projects.

# 🗁 Files Excluded from Automatic Detection

Tailwind does not scan every file indiscriminately.

It ignores certain files and directories to avoid unnecessary scanning.

Common exclusions include:

* Files ignored by Git.
* `node_modules`.
* CSS files.
* Binary files.
* Lock files.

These exclusions improve scanning efficiency.

If utility classes exist in a location that is not automatically detected, you can explicitly register that source.

# 🗁 Using @source

The `@source` directive explicitly registers additional source locations.

This is useful when utility classes exist outside the automatically detected project sources.

Example:

```text
my-project/
├── src/
│   ├── components/
│   └── styles/
│       └── globals.css
│
└── packages/
    └── ui/
        └── src/
            ├── Button.tsx
            └── Card.tsx
```

Suppose the application imports components from `packages/ui`, but Tailwind does not automatically detect that directory.

You can register it:

```css
@import "tailwindcss";

@source "../../packages/ui/src";
```

Now Tailwind also scans the registered directory for utility candidates.

The path is resolved relative to the stylesheet containing the directive.

# 🗁 Using @source not inline()

Sometimes you need to exclude a directory from source detection.

Tailwind CSS v4 supports `@source not inline()` for excluding specific source candidates.

Example:

```css
@import "tailwindcss";

@source not inline("bg-red-500");
```

This excludes the specified candidate from being generated through that explicit source registration mechanism.

For excluding an entire directory, use the appropriate source-exclusion syntax supported by the installed Tailwind version.

Avoid relying on arbitrary filesystem exclusions without checking how source registration is configured.

# 🗁 Using @source inline()

You can explicitly include utility candidates even when they do not appear in scanned source files.

Example:

```css
@import "tailwindcss";

@source inline("bg-red-500 bg-blue-500 bg-green-500");
```

This ensures that the specified utilities are generated.

It is particularly useful when:

* A class is required by an external system.
* Utility names are supplied by a content source.
* A reusable component package requires a known set of classes.
* Source detection cannot discover a required candidate.

For example:

```css
@source inline("text-sm text-base text-lg");
```

This explicitly includes three typography utilities.

Use explicit candidates only when necessary. Large collections of unused utilities can increase the final CSS size.

# 🗁 Dynamic Class Names and Detection Problems

One of the most common reasons for missing Tailwind styles is dynamically constructing class names.

Consider this React example:

```tsx
type Props = {
  color: string;
};

export default function Alert({ color }: Props) {
  return (
    <div className={`bg-${color}-500 p-4 text-white`}>
      Alert Message
    </div>
  );
}
```

If `color` is `"red"`, the browser receives:

```html
<div class="bg-red-500 p-4 text-white">
  Alert Message
</div>
```

However, Tailwind scans source files rather than executing JavaScript.

It sees fragments such as:

```text
bg-
-500
```

It cannot reliably determine the complete class name.

As a result, the required background utility may not be generated.

# 🗁 Fixing Dynamic Class Names

Use complete class names in a lookup object.

```tsx
type Color = "red" | "blue" | "green";

type Props = {
  color: Color;
};

const backgrounds: Record<Color, string> = {
  red: "bg-red-500",
  blue: "bg-blue-500",
  green: "bg-green-500",
};

export default function Alert({ color }: Props) {
  return (
    <div className={`${backgrounds[color]} p-4 text-white`}>
      Alert Message
    </div>
  );
}
```

Now Tailwind can detect every possible utility class.

This approach also provides:

* Better TypeScript type safety.
* Predictable styling.
* Easier maintenance.
* Reliable production CSS generation.

For complex components, use a variant mapping or a library such as Class Variance Authority.

# 🗁 Dynamic Values with CSS Variables

Sometimes an application needs genuinely dynamic styling, such as a user-selected color.

Instead of constructing utility class names, use CSS variables.

Example:

```tsx
type Props = {
  color: string;
};

export default function ColorBox({ color }: Props) {
  return (
    <div
      style={{ "--box-color": color } as React.CSSProperties}
      className="rounded-lg bg-(--box-color) p-6 text-white"
    >
      Dynamic Background
    </div>
  );
}
```

Tailwind detects the static utility `bg-(--box-color)`.

The actual color value is supplied through the CSS custom property at runtime.

This is useful when values are truly dynamic rather than selected from a predefined collection.

# 🗁 Safelisting in Tailwind CSS

Safelisting means explicitly including CSS candidates that might not be detected in source files.

In Tailwind CSS v3, safelisting was commonly configured through the `safelist` option in `tailwind.config.js`.

Example from Tailwind CSS v3:

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./src/**/*.{html,js,jsx,ts,tsx}",
  ],

  safelist: [
    "bg-red-500",
    "bg-blue-500",
    "bg-green-500",
  ],
};
```

In Tailwind CSS v4, use `@source inline()` for explicit utility candidates.

Example:

```css
@import "tailwindcss";

@source inline("bg-red-500 bg-blue-500 bg-green-500");
```

This is the modern CSS-first equivalent for explicitly including known candidates.

# 🗁 Content Detection in External Component Libraries

External component libraries can introduce source-detection challenges.

Consider a shared UI package:

```text
workspace/
├── apps/
│   └── web/
│       └── src/
│
└── packages/
    └── ui/
        └── src/
            ├── Button.tsx
            └── Badge.tsx
```

The UI package contains:

```tsx
export function Badge() {
  return (
    <span className="rounded-full bg-green-100 px-3 py-1 text-green-700">
      Active
    </span>
  );
}
```

If Tailwind does not detect the package source, the styles may be missing.

Register the package source in the application's CSS:

```css
@import "tailwindcss";

@source "../../../packages/ui/src";
```

Ensure the relative path matches the actual project structure.

This is especially important in monorepos and shared component-library architectures.

# 🗁 Base Directory and Source Detection

Tailwind CSS v4 supports an explicit base path for source detection.

This is useful when the current working directory differs from the directory containing the relevant application sources.

Example:

```css
@import "tailwindcss" source("../src");
```

The `source()` option establishes the starting location for automatic source detection relative to the stylesheet.

You can combine it with explicit source registration:

```css
@import "tailwindcss" source("../src");

@source "../../packages/ui/src";
```

This makes source discovery more predictable in complex repositories.

# 🗁 Traditional Content Configuration in Tailwind CSS v3

Tailwind CSS v3 used the `content` option in `tailwind.config.js` to specify which files should be scanned.

Example:

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],

  theme: {
    extend: {},
  },

  plugins: [],
};
```

Tailwind scanned the configured files and generated CSS for detected utility classes.

If a required file was missing from the `content` array, its utility classes might not appear in the generated stylesheet.

This configuration approach is historical context for v3 and is not the default v4 workflow.

# 🗁 Tailwind CSS v3 vs v4

| Feature | Tailwind CSS v3 | Tailwind CSS v4 |
| --- | --- | --- |
| Source configuration | `content` array | Automatic detection |
| Explicit source registration | Content paths | `@source` |
| Safelisting | `safelist` configuration | `@source inline()` |
| Base source control | Content paths | `source()` |
| Main configuration style | JavaScript configuration | CSS-first configuration |
| Unused CSS handling | Content-based generation | Source-based generation |

The main difference is the configuration model. Both versions generate CSS based on utility candidates rather than shipping every possible utility combination.

# 🗁 Troubleshooting Missing Utilities

When a utility class does not work, investigate the source-detection process.

**Check the class name**

Ensure the utility is valid for the installed Tailwind version.

**Check the source file**

Make sure the file containing the class is included in source detection.

**Check dynamic class construction**

Replace incomplete string fragments with complete class names.

**Check external packages**

Use `@source` when classes are located outside automatically detected sources.

**Check explicit candidates**

Use `@source inline()` when a known utility must be generated despite being absent from scanned source files.

**Check the stylesheet**

Ensure the stylesheet imports Tailwind:

```css
@import "tailwindcss";
```

**Rebuild the application**

Run the production build again after correcting the source-detection issue.

# 🗁 Best Practices

* Understand how automatic source detection works.
* Use complete utility class names in source files.
* Register external source directories when necessary.
* Use `@source inline()` selectively.
* Avoid unnecessary utility candidates.
* Use CSS variables for genuinely dynamic values.
* Keep source paths organized in monorepos.
* Prefer the v4 CSS-first approach in new projects.
* Understand the difference between v3 `content` configuration and v4 source detection.
* Verify generated CSS during production troubleshooting.

# 🗁 Practical Exercises

**Exercise: Understand Source Detection**

Create a Tailwind v4 project.

* Add utilities to HTML.
* Add utilities to JSX.
* Build the application.
* Inspect the generated CSS.
* Verify that the required utilities exist.

**Exercise: Fix Missing Utilities**

Create a React component that dynamically constructs background classes.

* Observe the missing styles.
* Replace dynamic fragments with a complete lookup object.
* Rebuild the application.
* Verify that all variants work.

**Exercise: Register External Sources**

Create a shared component directory outside the main application source.

* Add Tailwind classes to shared components.
* Register the directory using `@source`.
* Import the components into the application.
* Verify that their styles are generated.

**Exercise: Explicitly Include Utilities**

Use `@source inline()` to include a predefined collection of utility classes.

* Add several candidates.
* Build the application.
* Inspect the generated CSS.
* Compare the output with and without explicit candidates.

# 🗁 Key Takeaways

* CSS purging removes unnecessary styles from a stylesheet.
* Tailwind generates CSS based on detected utility candidates.
* Tailwind CSS v4 automatically detects source files.
* `@source` registers additional source locations.
* `@source inline()` explicitly includes utility candidates.
* Dynamic class-name fragments can cause missing styles.
* CSS variables are useful for genuinely dynamic values.
* External component libraries may require explicit source registration.
* Tailwind v3 used the `content` and `safelist` configuration options.
* Understanding source detection helps prevent missing utilities and unnecessary CSS generation.
