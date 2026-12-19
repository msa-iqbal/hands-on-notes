# CSS Snippets

CSS (Cascading Style Sheets) is a stylesheet language used to describe the presentation and layout of HTML documents. It controls how web pages look across different devices, screen sizes, and rendering environments.

This section of Hands-on-Notes provides practical CSS references, examples, and reusable snippets for everyday frontend development.

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Understand and use CSS selectors.
* Apply colors, backgrounds, borders, and visual effects.
* Understand the CSS box model.
* Build layouts using Flexbox and CSS Grid.
* Position elements using CSS positioning techniques.
* Create responsive layouts for different screen sizes.
* Apply transitions and animations.
* Use pseudo-classes and pseudo-elements.
* Solve common CSS styling and layout problems.
* Write reusable, maintainable, and accessible CSS.

# 🗁 Folder Structure

```text
08-CSS/
├── README.md
├── 01-selectors.md
├── 02-colors-and-backgrounds.md
├── 03-box-model.md
├── 04-flexbox.md
├── 05-grid.md
├── 06-positioning.md
├── 07-responsive-design.md
├── 08-animations.md
├── 09-pseudo-classes-and-elements.md
└── 10-common-tasks.md
```

# 🗁 Learning Roadmap

Follow the files in the listed order.

| Order | File | Topics |
|---|---|---|
| 01 | [Selectors](01-selectors.md) | Element, class, ID, attribute, combinator, and selector specificity |
| 02 | [Colors and Backgrounds](02-colors-and-backgrounds.md) | Color formats, gradients, background images, and background properties |
| 03 | [Box Model](03-box-model.md) | Content, padding, border, margin, sizing, and box-sizing |
| 04 | [Flexbox](04-flexbox.md) | Flex containers, items, alignment, ordering, wrapping, and common layouts |
| 05 | [Grid](05-grid.md) | Grid containers, tracks, cells, areas, alignment, and responsive grids |
| 06 | [Positioning](06-positioning.md) | Static, relative, absolute, fixed, sticky, stacking contexts, and z-index |
| 07 | [Responsive Design](07-responsive-design.md) | Media queries, viewport units, fluid layouts, breakpoints, and mobile-first design |
| 08 | [Animations](08-animations.md) | Transitions, transforms, keyframes, animation properties, and motion effects |
| 09 | [Pseudo-Classes and Elements](09-pseudo-classes-and-elements.md) | Interactive states, structural selectors, form states, and generated content |
| 10 | [Common Tasks](10-common-tasks.md) | Practical CSS solutions, reusable patterns, layout techniques, and debugging |

# 🗁 Recommended Learning Sequence

The topics build on one another:

```mermaid
flowchart TD
    A["CSS Selectors"] --> B["Colors and Backgrounds"]
    B --> C["Box Model"]
    C --> D["Flexbox"]
    D --> E["CSS Grid"]
    E --> F["Positioning"]
    F --> G["Responsive Design"]
    G --> H["Animations"]
    H --> I["Pseudo-Classes and Elements"]
    I --> J["Common Tasks"]
```

# 🗁 Prerequisites

Before studying this section, you should have a basic understanding of:

* HTML document structure.
* HTML elements and attributes.
* Semantic HTML.
* Forms and common HTML input elements.
* Basic web browser behavior.

Familiarity with the following concepts is also useful:

* File paths and project directory structures.
* Browser developer tools.
* Basic JavaScript.
* How browsers load and render web pages.

# 🗁 Recommended Practice

Learn CSS by writing and modifying actual stylesheets.

Suggested exercises:

* Create a simple personal profile page.
* Build a navigation bar with Flexbox.
* Create a responsive card layout using Grid.
* Design a two-column dashboard with a sidebar.
* Implement a responsive image gallery.
* Create a form with validation-state styling.
* Build a sticky header and footer.
* Design a light and dark theme using CSS custom properties.
* Create hover effects and accessible focus indicators.
* Build a responsive landing page.

# 🗁 Best Practices

* Prefer semantic HTML and use CSS for presentation.
* Use class selectors for reusable component styling.
* Keep selectors simple and maintainable.
* Use CSS custom properties for shared design values.
* Prefer Flexbox and Grid for modern layouts.
* Use relative and flexible units where appropriate.
* Design mobile-first when it suits the project.
* Avoid unnecessary fixed widths and heights.
* Provide visible keyboard focus indicators.
* Respect the user's reduced-motion preference.
* Maintain sufficient text and background contrast.
* Avoid excessive specificity and unnecessary `!important`.
* Test layouts across different viewport sizes.
* Remove unused styles and duplicated declarations.
* Use browser developer tools to inspect and debug layout issues.

# 🗁 Useful References

* [MDN — CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
* [MDN — CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
* [MDN — Learn CSS](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics)
* [MDN — CSS Layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout)
* [web.dev — Learn CSS](https://web.dev/learn/css/)
* [CSS-Tricks](https://css-tricks.com/)

# 🗁 Completion Checklist

Use this checklist to track your progress through the CSS section.

* [ ] Understand CSS selectors and specificity.
* [ ] Work with colors and background properties.
* [ ] Understand the CSS box model.
* [ ] Build layouts using Flexbox.
* [ ] Build layouts using CSS Grid.
* [ ] Position elements correctly.
* [ ] Create responsive designs.
* [ ] Apply CSS transitions and animations.
* [ ] Use pseudo-classes and pseudo-elements.
* [ ] Complete practical CSS tasks.
* [ ] Build and test a complete responsive webpage.

# 🗁 Final Goal

By completing this section, you should be comfortable using CSS to transform structured HTML into responsive, accessible, and visually consistent web interfaces.

The goal is not simply to memorize CSS properties. It is to understand how CSS rules interact, how browsers calculate layouts, and how to choose the right styling technique for a particular problem.
