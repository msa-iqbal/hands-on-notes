# CSS-in-JS

CSS-in-JS is a styling approach that allows developers to define and manage CSS styles using JavaScript.

Instead of maintaining all styles in separate `.css` files, developers can define styles inside JavaScript or TypeScript files and associate them with components.

CSS-in-JS is commonly used in component-based frontend applications, particularly React applications.

It provides mechanisms for:

* Component-scoped styling.
* Dynamic styles based on props.
* Conditional styling.
* Theme management.
* Reusable style definitions.
* Design-system integration.
* Runtime or build-time style generation.

# 🗁 What Is CSS-in-JS?

Traditional CSS separates styles from JavaScript.

Example:

```css
.button {
  background: blue;
  color: white;
  padding: 10px 16px;
}
```

The component imports or references the stylesheet:

```tsx
export function Button() {
  return <button className="button">Save</button>;
}
```

With CSS-in-JS, styles can be defined directly in JavaScript.

Conceptual example:

```tsx
const buttonStyles = {
  background: "blue",
  color: "white",
  padding: "10px 16px",
};
```

```tsx
export function Button() {
  return (
    <button style={buttonStyles}>
      Save
    </button>
  );
}
```

This example uses React's inline `style` prop, which is a simple JavaScript-based styling technique. It is not the same as a full CSS-in-JS library.

Libraries such as Emotion and styled-components provide more advanced capabilities, including generated class names, component styling APIs, selectors, pseudo-classes, and theming.

# 🗁 How CSS-in-JS Works

CSS-in-JS libraries generally follow one of two approaches.

**Runtime CSS-in-JS**

Styles are interpreted or processed in the browser at runtime.

A library may:

* Receive style definitions from JavaScript.
* Evaluate dynamic style values.
* Generate CSS rules.
* Create or update style elements.
* Associate generated classes with components.

**Build-time CSS-in-JS**

Styles are transformed during compilation or build time.

The tooling extracts or generates CSS before the application runs, reducing the amount of styling work required in the browser.

Some libraries combine different techniques, so the exact implementation depends on the library.

# 🗁 Inline Styles vs CSS-in-JS

These concepts are related but not identical.

| Feature | React Inline Styles | CSS-in-JS Libraries |
| --- | --- | --- |
| Definition | JavaScript object | JavaScript or tagged-template syntax |
| Pseudo-classes | Not directly supported | Generally supported |
| Media queries | Not directly supported | Depends on library |
| Dynamic values | Supported | Supported |
| Generated CSS classes | No | Common |
| Component styling APIs | Limited | Often extensive |
| Theming | Manual implementation | Often supported |
| Runtime processing | React applies inline styles | Depends on library |

React inline styles are useful for simple dynamic values, but they cannot replace the full capabilities of CSS.

For example, the following is not valid as a React inline style:

```tsx
const styles = {
  "&:hover": {
    background: "blue",
  },
};
```

The React `style` prop accepts CSS properties, not nested selectors or pseudo-class definitions.

CSS-in-JS libraries provide APIs for expressing these more advanced styling rules.

# 🗁 Styled Components

<text color="secondary" size="sm">Library: styled-components</text>

<text color="secondary" size="sm">Documentation: https://styled-components.com/docs</text>

<text color="secondary" size="sm">Package: `styled-components`</text>

<text color="secondary" size="sm">Approach: Component-oriented CSS-in-JS</text>

Styled Components allows developers to create styled React components using tagged template literals.

Installation:

```bash
npm install styled-components
npm install -D @types/styled-components
```

The type definitions package is primarily relevant to projects using styled-components v5. TypeScript support is included in styled-components v6.

Example:

```tsx
import styled from "styled-components";

const Button = styled.button`
  background: #2563eb;
  color: white;
  padding: 10px 16px;
  border: none;
  border-radius: 6px;
  cursor: pointer;

  &:hover {
    background: #1d4ed8;
  }
`;

export function App() {
  return <Button>Save</Button>;
}
```

Here:

* `styled.button` creates a styled HTML button.
* The template literal contains CSS.
* The library generates and associates a class name with the component.
* The component can be reused like an ordinary React component.

# 🗁 Styled Components with Props

Styled Components supports dynamic styling based on component props.

Example:

```tsx
import styled from "styled-components";

type ButtonProps = {
  $variant: "primary" | "secondary";
};

const Button = styled.button<ButtonProps>`
  padding: 10px 16px;
  border: none;
  border-radius: 6px;

  background: ${({ $variant }) =>
    $variant === "primary" ? "#2563eb" : "#e2e8f0"};

  color: ${({ $variant }) =>
    $variant === "primary" ? "white" : "#1e293b"};
`;

export function App() {
  return (
    <>
      <Button $variant="primary">Save</Button>
      <Button $variant="secondary">Cancel</Button>
    </>
  );
}
```

The `$variant` property is a transient prop in styled-components. It is used for styling without being forwarded as an ordinary HTML attribute.

This allows one component to support multiple visual variations.

# 🗁 Styled Components with Themes

Styled Components provides a `ThemeProvider` that makes theme values available to styled components.

Example:

```tsx
import styled, { ThemeProvider } from "styled-components";

const theme = {
  colors: {
    primary: "#2563eb",
    text: "#0f172a",
    background: "#ffffff",
  },
};

const Button = styled.button`
  background: ${({ theme }) => theme.colors.primary};
  color: white;
  padding: 10px 16px;
  border: none;
  border-radius: 6px;
`;

export function App() {
  return (
    <ThemeProvider theme={theme}>
      <Button>Save</Button>
    </ThemeProvider>
  );
}
```

The theme object centralizes shared design values.

In a TypeScript application, you can extend the library's `DefaultTheme` interface to provide stronger typing for custom theme properties.

# 🗁 Emotion

<text color="secondary" size="sm">Library: Emotion</text>

<text color="secondary" size="sm">Documentation: https://emotion.sh/docs/introduction</text>

<text color="secondary" size="sm">Packages: `@emotion/react`, `@emotion/styled`</text>

Emotion is a CSS-in-JS library that provides flexible styling APIs.

It supports:

* Object-based styles.
* Tagged template literals.
* Styled components.
* Dynamic styles.
* Theme providers.
* CSS composition.

Installation:

```bash
npm install @emotion/react @emotion/styled
```

Example using the `styled` API:

```tsx
import styled from "@emotion/styled";

const Button = styled.button`
  background: #2563eb;
  color: white;
  padding: 10px 16px;
  border: none;
  border-radius: 6px;

  &:hover {
    background: #1d4ed8;
  }
`;

export function App() {
  return <Button>Save</Button>;
}
```

This API looks similar to styled-components.

However, Emotion is a separate library with its own implementation and configuration.

# 🗁 Emotion with Object Styles

Emotion also supports defining styles as JavaScript objects.

Example:

```tsx
/** @jsxImportSource @emotion/react */

import { css } from "@emotion/react";

const buttonStyles = css({
  backgroundColor: "#2563eb",
  color: "white",
  padding: "10px 16px",
  border: "none",
  borderRadius: "6px",

  "&:hover": {
    backgroundColor: "#1d4ed8",
  },
});

export function Button() {
  return (
    <button css={buttonStyles}>
      Save
    </button>
  );
}
```

The `css` prop provides an API for applying Emotion styles to elements.

In projects using the automatic JSX runtime, configure the appropriate JSX import source or equivalent build tooling for the `css` prop.

# 🗁 Emotion with Dynamic Styles

Emotion can calculate styles based on component properties.

Example:

```tsx
/** @jsxImportSource @emotion/react */

import { css } from "@emotion/react";

type ButtonProps = {
  primary?: boolean;
};

export function Button({ primary = true }: ButtonProps) {
  return (
    <button
      css={css({
        padding: "10px 16px",
        border: "none",
        borderRadius: "6px",
        backgroundColor: primary ? "#2563eb" : "#e2e8f0",
        color: primary ? "white" : "#1e293b",
      })}
    >
      Save
    </button>
  );
}
```

Dynamic styles make it possible to create flexible components without maintaining separate style definitions for every variation.

# 🗁 CSS-in-JS with Theme Providers

A theme provider allows shared design values to be passed through a React component tree.

Emotion supports theming through its `ThemeProvider`.

Example:

```tsx
/** @jsxImportSource @emotion/react */

import { ThemeProvider } from "@emotion/react";
import styled from "@emotion/styled";

const theme = {
  colors: {
    primary: "#2563eb",
    text: "#0f172a",
  },
};

const Button = styled.button`
  background: ${({ theme }) => theme.colors.primary};
  color: white;
  padding: 10px 16px;
`;

export function App() {
  return (
    <ThemeProvider theme={theme}>
      <Button>Save</Button>
    </ThemeProvider>
  );
}
```

A shared theme helps maintain consistent visual values across components.

For larger TypeScript projects, define the theme type through Emotion's supported theme augmentation mechanism.

# 🗁 CSS-in-JS and React Server Components

React Server Components introduce additional architectural considerations for CSS-in-JS libraries.

Some CSS-in-JS solutions depend on runtime style insertion, React context, or client-side rendering behavior.

These requirements may not work automatically inside Server Components.

For example, a library that relies on React hooks or browser APIs cannot simply be used in a Server Component.

Before selecting a CSS-in-JS library for a React Server Components application, evaluate:

* Server Component compatibility.
* Server-side rendering support.
* Style extraction or streaming support.
* Client-side hydration behavior.
* Provider requirements.
* Bundle size.
* Runtime styling overhead.

For Next.js App Router projects, consult the specific library's current integration documentation.

Do not assume that every CSS-in-JS library supports Server Components equally.

# 🗁 CSS-in-JS and Server-Side Rendering

Server-side rendering introduces a challenge: CSS must be available when the server-rendered HTML is delivered.

If styles are generated only after JavaScript executes in the browser, users may initially see unstyled content.

This is commonly called a flash of unstyled content (FOUC).

CSS-in-JS libraries may provide server-side rendering mechanisms that collect or stream the required styles.

A typical SSR styling workflow involves:

* Rendering the component tree on the server.
* Collecting styles associated with rendered components.
* Including generated CSS in the HTML response.
* Hydrating the application in the browser.
* Maintaining consistent style generation between server and client.

Incorrect SSR configuration can cause:

* Missing initial styles.
* Hydration mismatches.
* Duplicate style elements.
* Visual flickering.
* Incorrect dynamic styling.

Follow the official integration guide for the selected library and framework version.

# 🗁 CSS-in-JS Performance Considerations

CSS-in-JS performance depends on the implementation and how styles are used.

Potential costs include:

* Runtime style generation.
* JavaScript processing.
* Style insertion and updates.
* Additional JavaScript bundle size.
* Dynamic style recalculation.
* Server-side style collection.

For example, creating a new styled component inside a frequently rendering React component can repeatedly create component definitions.

Avoid this pattern:

```tsx
import styled from "styled-components";

export function App() {
  const Button = styled.button`
    background: blue;
    color: white;
  `;

  return <Button>Save</Button>;
}
```

Prefer defining styled components outside the React component:

```tsx
import styled from "styled-components";

const Button = styled.button`
  background: blue;
  color: white;
`;

export function App() {
  return <Button>Save</Button>;
}
```

This avoids recreating the styled component definition on every render.

Other performance practices include:

* Avoid unnecessary dynamic style generation.
* Reuse shared styled components.
* Keep theme objects stable where appropriate.
* Avoid excessive component-level style duplication.
* Measure bundle size and runtime behavior.
* Prefer build-time CSS extraction when runtime costs are a concern.

# 🗁 CSS-in-JS vs CSS Modules

Both approaches support component-oriented styling, but their implementation differs.

| Feature | CSS Modules | CSS-in-JS |
| --- | --- | --- |
| Styling syntax | Standard CSS | JavaScript or template literals |
| Class scoping | Build-time transformation | Library-dependent |
| Dynamic styles | Conditional classes and CSS variables | Often direct JavaScript interpolation |
| Pseudo-classes | Native CSS | Supported by many libraries |
| Media queries | Native CSS | Supported by many libraries |
| Runtime overhead | Generally minimal | Depends on implementation |
| Theming | CSS variables and classes | Often theme providers |
| SSR configuration | Usually straightforward | Library-dependent |
| Component integration | CSS imported by components | Styles defined through JavaScript APIs |

CSS Modules are generally simpler when the application needs ordinary CSS with local scoping.

CSS-in-JS can be useful when JavaScript-driven styling and component-level styling APIs provide meaningful advantages.

# 🗁 CSS-in-JS vs Tailwind CSS

These approaches solve styling problems differently.

| Feature | CSS-in-JS | Tailwind CSS |
| --- | --- | --- |
| Styling model | JavaScript-defined styles | Utility classes |
| Styling location | JavaScript or TypeScript | Markup and class strings |
| Dynamic styling | Often based on props | Conditional class composition |
| CSS generation | Library-dependent | Build-time utility generation |
| Design tokens | Theme objects or variables | Theme configuration and CSS variables |
| Runtime overhead | Depends on library | Typically no per-component styling runtime |
| Component abstraction | Styled components | React components and utility composition |

Tailwind CSS is not CSS-in-JS. It is a utility-first CSS framework.

# 🗁 Advantages of CSS-in-JS

**Component-oriented styling**

Styles can be defined alongside the components that use them.

**Dynamic styling**

Styles can respond to component props and application state.

**Reusable styled components**

Common visual patterns can be shared through styled component definitions.

**Theming support**

Theme providers can distribute shared design values across the component tree.

**Local styling**

Many libraries generate unique class names or otherwise scope styles to reduce naming conflicts.

**JavaScript integration**

Styling can use existing application data, types, and component APIs.

# 🗁 Limitations of CSS-in-JS

**Runtime overhead**

Some libraries perform styling work in the browser.

**JavaScript bundle size**

Styling libraries add dependencies and potentially additional client-side code.

**Server Component compatibility**

Some approaches require client-side features and need special integration.

**Additional abstraction**

Developers must learn the library's styling APIs and conventions.

**Debugging complexity**

Generated styles and dynamic rules can make debugging more involved.

**Library dependency**

The application may become tightly coupled to a particular styling library.

**SSR configuration**

Server-rendered applications may require additional setup to ensure styles are included correctly.

# 🗁 Choosing a CSS-in-JS Library

Consider these factors when evaluating a library:

| Factor | What to evaluate |
| --- | --- |
| React compatibility | Does it support your React version? |
| Framework compatibility | Does it work with your framework and rendering model? |
| SSR | Does it support server-side rendering? |
| Server Components | Does it support your Server Component requirements? |
| Performance | Does it introduce runtime styling overhead? |
| TypeScript | Does it provide good type support? |
| Theming | Does it support the required theme architecture? |
| Maintenance | Is the library actively maintained? |
| Ecosystem | Does it integrate with existing project tools? |

Do not select a styling library only because it has a convenient syntax.

Evaluate the application's rendering architecture and long-term maintenance requirements.

# 🗁 CSS-in-JS Best Practices

* Define styled components outside frequently rendering component functions.
* Use shared theme values instead of repeating hardcoded colors.
* Keep styling abstractions simple.
* Avoid unnecessary runtime style generation.
* Use TypeScript for strongly typed component properties.
* Avoid passing styling-only properties to native HTML elements.
* Follow the library's SSR integration instructions.
* Check compatibility with React Server Components when using them.
* Reuse common styled components.
* Measure performance instead of assuming a library is fast or slow.
* Keep business logic separate from styling definitions.
* Use CSS variables when they provide a simpler solution for dynamic values.

# 🗁 Practical Exercises

**Exercise: Create a Styled Button**

Build a reusable Button component using styled-components or Emotion.

Support:

* Primary variant.
* Secondary variant.
* Danger variant.
* Disabled state.
* Hover state.
* Focus-visible state.

**Exercise: Create a Theme Provider**

Define a theme containing:

* Primary color.
* Secondary color.
* Background color.
* Text color.
* Border radius.
* Spacing values.

Make these values available to multiple components.

**Exercise: Implement Dynamic Styling**

Create a Card component that accepts:

* Background color.
* Border color.
* Padding.
* Visual variant.

Use typed component properties to control its appearance.

**Exercise: Compare Styling Approaches**

Implement the same Button component using:

* Global CSS.
* CSS Modules.
* Styled Components.
* Emotion.

Compare readability, reusability, dynamic styling, and project complexity.

**Exercise: Investigate SSR Compatibility**

Choose a CSS-in-JS library and investigate how it integrates with a Next.js App Router application.

Identify its requirements for providers, style collection, rendering, and hydration.

# 🗁 Key Takeaways

* CSS-in-JS defines styles using JavaScript or TypeScript.
* It is commonly used in component-based frontend applications.
* Styled Components and Emotion are established CSS-in-JS libraries.
* Dynamic styles can be based on component properties and application state.
* Theme providers help centralize design values.
* CSS-in-JS libraries differ in their runtime and build-time behavior.
* Server-side rendering requires correct style integration.
* React Server Components introduce additional compatibility considerations.
* Runtime styling can introduce performance overhead depending on implementation.
* CSS Modules and Tailwind CSS are alternative styling approaches, not CSS-in-JS libraries.
* The right solution depends on rendering architecture, maintainability, performance, and team requirements.

CSS-in-JS provides a powerful way to connect component behavior with visual presentation. Its value comes from using that connection deliberately rather than introducing JavaScript abstractions where ordinary CSS would be simpler.
