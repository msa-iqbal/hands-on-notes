# Screen Readers

A screen reader is assistive technology that converts digital content into speech, Braille, or both. It allows people who are blind or have low vision to navigate websites, understand content, interact with controls, and complete tasks without relying on visual presentation.

Screen readers interpret information exposed by the browser through the accessibility tree. This information includes:

* Accessible names.
* Roles.
* States.
* Properties.
* Relationships.
* Text content.
* Available interaction methods.

Screen reader accessibility is an important part of web accessibility because a visually understandable interface is not necessarily understandable through assistive technology.

# 🗁 How Screen Readers Work

A browser does not expose the rendered page directly to assistive technologies as a simple collection of HTML elements.

Instead, it creates an accessibility tree from the DOM, CSS, native HTML semantics, and accessibility-related attributes.

The accessibility tree represents the interface using information such as:

* **Role:** What an element is, such as a button, heading, link, or checkbox.
* **Name:** The accessible name identifying the element.
* **Value:** The current value of an element, such as an input's contents.
* **State:** Whether an element is checked, expanded, disabled, selected, or otherwise.
* **Description:** Additional explanatory information.
* **Relationships:** Connections between elements, such as a label associated with an input.

Screen readers consume this accessibility information and present it to users through speech or refreshable Braille displays.

The general process looks like this:

```text
HTML
  |
  v
DOM
  |
  v
Browser Accessibility Implementation
  |
  v
Accessibility Tree
  |
  v
Operating System Accessibility API
  |
  v
Screen Reader
  |
  v
Speech or Braille Output
```

The exact implementation differs across browsers, operating systems, and assistive technologies.

# 🗁 Common Screen Readers

Different screen readers are available across desktop and mobile platforms.

| Screen Reader | Platform | Browser Compatibility |
| --- | --- | --- |
| NVDA | Windows | Primarily Firefox and Chrome |
| JAWS | Windows | Commonly Chrome and Edge |
| Narrator | Windows | Microsoft Edge and other supported browsers |
| VoiceOver | macOS | Primarily Safari |
| VoiceOver | iOS | Safari and supported applications |
| TalkBack | Android | Chrome and supported applications |
| Orca | Linux | Firefox and supported desktop applications |

Developers should test representative browser and screen reader combinations because accessibility behavior can vary.

# 🗁 Screen Reader Navigation Modes

Many screen readers provide different navigation modes depending on the content and interaction.

**Browse mode**

Browse mode, also called virtual navigation mode in some screen readers, allows users to explore page content without interacting with every element as an ordinary form control.

Users can navigate through:

* Headings.
* Paragraphs.
* Links.
* Lists.
* Tables.
* Landmarks.
* Images.
* Form controls.

For example, users may press a screen reader shortcut to move directly between headings instead of navigating every element sequentially.

**Forms or focus mode**

Focus mode allows users to interact directly with form controls and other interactive elements.

In this mode, keyboard input is generally passed to the focused control.

For example:

* Typing into an input.
* Selecting options.
* Operating buttons.
* Interacting with custom widgets.

The exact mode-switching behavior depends on the screen reader and browser.

**Application-specific interaction**

Some complex widgets, such as application-style menus and custom grids, require particular keyboard interaction patterns.

Developers should implement standard interaction models rather than expecting screen readers to compensate for missing keyboard behavior.

# 🗁 Accessible Names

An accessible name identifies an element to assistive technology.

For example, a button containing visible text normally receives its accessible name from that text.

```html
<button>Save Changes</button>
```

A screen reader may announce something similar to:

```text
Save Changes, button
```

The exact announcement depends on the screen reader.

An element's accessible name can come from several sources, including:

* Visible text content.
* Associated `<label>` elements.
* `aria-label`.
* `aria-labelledby`.
* Other HTML naming mechanisms.

Prefer visible text and native HTML labeling whenever possible.

# 🗁 Accessible Names for Buttons

Buttons should have meaningful accessible names that explain their purpose.

```html
<button type="button">
  Download Report
</button>
```

Avoid vague button labels such as:

```html
<button>Click Here</button>
<button>More</button>
<button>Submit</button>
```

These labels may be insufficient when users navigate through a list of buttons without surrounding context.

If a button contains only an icon, provide an accessible name.

```html
<button type="button" aria-label="Close dialog">
  <svg aria-hidden="true" viewBox="0 0 24 24">
    <path d="M6 6L18 18M18 6L6 18"></path>
  </svg>
</button>
```

The SVG is hidden from assistive technology because the button already has an accessible name.

# 🗁 Accessible Names for Form Controls

Every form control should have an accessible name that identifies its purpose.

Use explicit labels whenever possible.

```html
<label for="email">
  Email Address
</label>

<input
  id="email"
  name="email"
  type="email"
>
```

A screen reader can associate the label with the input and announce its name when the user interacts with it.

Placeholder text is not a replacement for a label.

```html
<input
  type="email"
  placeholder="Enter your email"
>
```

The placeholder may disappear when users enter information, and it does not provide the same persistent labeling relationship.

# 🗁 Headings and Document Structure

Headings help screen reader users understand the structure of a page and navigate directly to relevant sections.

Use semantic heading elements in a logical hierarchy.

```html
<h1>Web Development Guide</h1>

<h2>Frontend Development</h2>

<h3>HTML</h3>
<p>HTML defines the structure of web documents.</p>

<h3>CSS</h3>
<p>CSS controls the presentation of web documents.</p>

<h2>Backend Development</h2>

<h3>Server-Side Programming</h3>
<p>Server-side code handles application logic.</p>
```

Best practices:

* Use one clear primary page heading in most page layouts.
* Organize sections with meaningful heading levels.
* Do not choose heading elements solely for their visual appearance.
* Do not skip heading levels without a meaningful structural reason.
* Use CSS to control heading appearance.

Screen readers commonly provide heading navigation shortcuts, making proper heading structure especially valuable.

# 🗁 Landmarks and Page Navigation

Landmark elements identify major regions of a web page.

They help screen reader users navigate directly to important areas without traversing every element.

Common semantic landmarks include:

| HTML Element | Landmark Role |
| --- | --- |
| `<header>` | Banner, when used in the appropriate page context |
| `<nav>` | Navigation |
| `<main>` | Main |
| `<aside>` | Complementary |
| `<footer>` | Content information, when used in the appropriate page context |
| `<form>` | Form, when it has an accessible name |
| `<section>` | Region, when it has an accessible name |

Example:

```html
<header>
  <a href="/">Company</a>
</header>

<nav aria-label="Main navigation">
  <a href="/">Home</a>
  <a href="/products">Products</a>
  <a href="/contact">Contact</a>
</nav>

<main>
  <h1>Products</h1>
  <p>Explore our available products.</p>
</main>

<aside>
  <h2>Related Resources</h2>
</aside>

<footer>
  <p>Copyright 2026 Example Company</p>
</footer>
```

Landmarks should describe the actual page structure.

Avoid adding redundant ARIA landmark roles to native HTML elements when their implicit semantics already provide the same role.

# 🗁 Alternative Text for Images

Screen readers cannot interpret an image's visual content directly.

The `alt` attribute provides a text alternative for images.

For informative images, describe the information or purpose conveyed by the image.

```html
<img
  src="network-topology.png"
  alt="Diagram showing three computers connected to a central network switch."
>
```

For decorative images, use an empty alternative.

```html
<img src="decorative-pattern.png" alt="">
```

An empty `alt` tells assistive technology that the image does not need to be announced.

Do not omit `alt` from ordinary content images. When the attribute is missing, screen readers may announce the filename or image URL.

**Functional images**

When an image is used as a link or button, its alternative text should communicate the function.

```html
<a href="/">
  <img src="logo.svg" alt="Company home">
</a>
```

**Complex images**

Charts, diagrams, and infographics may require a more detailed text explanation than a short `alt` attribute can provide.

Provide an accessible summary or an adjacent detailed description.

```html
<figure>
  <img
    src="sales-chart.png"
    alt="Bar chart comparing quarterly sales from Q1 to Q4."
  >

  <figcaption>
    Sales increased each quarter, reaching the highest value in Q4.
  </figcaption>
</figure>
```

Avoid repeating identical information in both the alternative text and the surrounding description.

# 🗁 Links and Descriptive Text

Links should communicate their destination or purpose.

```html
<a href="/documentation">
  Read the documentation
</a>
```

Avoid using the same generic link text repeatedly when the destinations differ.

```html
<a href="/article-1">Read more</a>
<a href="/article-2">Read more</a>
```

A better approach is to provide descriptive link text.

```html
<a href="/article-1">
  Read the HTML accessibility guide
</a>

<a href="/article-2">
  Read the CSS layout guide
</a>
```

When link text must remain short, `aria-label` can provide additional context, but visible descriptive text is generally preferable.

# 🗁 Lists and Tables

Semantic lists and tables provide structural information to screen readers.

**Lists**

Use list elements for collections of related items.

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

Screen readers can identify the list and communicate its structure and item count.

**Tables**

Use HTML tables for tabular data rather than for page layout.

```html
<table>
  <caption>Employee Information</caption>

  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Department</th>
      <th scope="col">Position</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <th scope="row">Alice</th>
      <td>Engineering</td>
      <td>Developer</td>
    </tr>

    <tr>
      <th scope="row">Bob</th>
      <td>Design</td>
      <td>Designer</td>
    </tr>
  </tbody>
</table>
```

Captions and header associations help users understand the relationship between table cells.

# 🗁 Form Instructions and Validation

Screen reader users need to understand form requirements, errors, and input states.

Provide clear instructions and associate error messages with their controls.

```html
<label for="username">
  Username
</label>

<input
  id="username"
  name="username"
  type="text"
  aria-invalid="true"
  aria-describedby="username-error"
>

<p id="username-error">
  Username must contain at least four characters.
</p>
```

The `aria-describedby` attribute associates the explanatory text with the input.

When validation fails:

* Identify the invalid field.
* Explain the problem in text.
* Associate the error message with the control.
* Preserve entered values where possible.
* Provide a useful way to reach the invalid fields.
* Announce important validation results appropriately.

Avoid communicating errors using color alone.

# 🗁 Screen Reader Announcements

Screen readers announce information when users navigate or interact with the page.

Developers can influence these announcements through semantic HTML, accessible names, states, descriptions, and live regions.

For example, a button with an expanded state:

```html
<button
  type="button"
  aria-expanded="false"
  aria-controls="details-panel"
>
  Show Details
</button>

<div id="details-panel" hidden>
  Additional information appears here.
</div>
```

When the panel opens, update both the visibility and the state:

```javascript
const button = document.querySelector("button");
const panel = document.querySelector("#details-panel");

button.addEventListener("click", () => {
  const expanded = button.getAttribute("aria-expanded") === "true";

  button.setAttribute("aria-expanded", String(!expanded));
  panel.hidden = expanded;
});
```

Assistive technology can use `aria-expanded` to communicate whether the associated content is expanded or collapsed.

# 🗁 Live Regions

Live regions allow developers to communicate dynamic content changes without moving keyboard focus.

They are useful for:

* Form submission results.
* Search result counts.
* Background operation status.
* Shopping cart updates.
* Connection status changes.
* Notifications.

The `aria-live` attribute controls how changes should be announced.

**Polite announcements**

```html
<div aria-live="polite" id="status">
</div>
```

A polite live region generally announces updates when the user is not being interrupted by higher-priority speech.

Example:

```javascript
const status = document.querySelector("#status");

status.textContent = "Your profile has been updated.";
```

**Assertive announcements**

```html
<div aria-live="assertive" id="urgent-status">
</div>
```

Assertive live regions can interrupt current announcements.

Use them sparingly for information that genuinely requires immediate attention.

**Status and alert roles**

HTML and ARIA also provide predefined live-region semantics.

```html
<div role="status">
  Your changes have been saved.
</div>
```

```html
<div role="alert">
  Your session is about to expire.
</div>
```

`role="status"` generally provides polite announcement behavior, while `role="alert"` generally provides assertive announcement behavior.

Do not combine redundant live-region mechanisms without a specific reason.

# 🗁 Using ARIA Correctly

Accessible Rich Internet Applications (ARIA) provides attributes that communicate semantics, states, properties, and relationships to assistive technologies.

Examples include:

| Attribute | Purpose |
| --- | --- |
| `aria-label` | Provides an accessible name. |
| `aria-labelledby` | References another element that provides the accessible name. |
| `aria-describedby` | References additional descriptive content. |
| `aria-hidden` | Hides an element and its descendants from the accessibility tree. |
| `aria-expanded` | Communicates whether controlled content is expanded. |
| `aria-pressed` | Communicates the pressed state of a toggle button. |
| `aria-checked` | Communicates the checked state of supported controls. |
| `aria-selected` | Communicates the selected state of supported widgets. |
| `aria-current` | Identifies the current item in a related set. |
| `aria-live` | Defines how dynamic updates should be announced. |

ARIA does not automatically provide keyboard behavior, focus management, or interaction functionality.

For example, adding `role="button"` to a `<div>` does not automatically make it behave like a native button.

```html
<div role="button" tabindex="0">
  Save
</div>
```

This element still requires JavaScript to implement expected keyboard activation and other button behavior.

Prefer native HTML whenever it provides the required semantics and interaction.

# 🗁 Hiding Content from Screen Readers

There are different ways to hide content, and they do not have the same behavior.

**The hidden attribute**

```html
<div hidden>
  This content is not displayed.
</div>
```

The browser normally removes hidden content from the accessibility tree.

**The aria-hidden attribute**

```html
<div aria-hidden="true">
  This content is hidden from assistive technology.
</div>
```

The content may remain visually visible while being excluded from the accessibility tree.

Do not apply `aria-hidden="true"` to an element that contains focusable controls that users can still reach with a keyboard.

**Visually hidden content**

Sometimes information should remain available to screen readers while being visually hidden.

A reusable CSS utility can accomplish this.

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

Example:

```html
<button type="button">
  <svg aria-hidden="true" viewBox="0 0 24 24">
    <path d="M12 5v14M5 12h14"></path>
  </svg>

  <span class="sr-only">Add item</span>
</button>
```

The visible icon provides the visual representation, while the hidden text provides the button's accessible name.

# 🗁 Screen Reader Testing Tools

Testing with actual screen readers is essential because automated accessibility tools cannot fully reproduce the experience of assistive technology users.

Common testing tools include:

**NVDA**

* Free and open-source.
* Available for Windows.
* Works with major browsers.
* Useful for testing headings, landmarks, forms, and dynamic announcements.

**JAWS**

* Commercial screen reader for Windows.
* Widely used in professional environments.
* Useful for testing enterprise web applications.

**VoiceOver**

* Built into macOS and iOS.
* Useful for testing Apple platform accessibility.
* Supports keyboard, gesture, and touch-based navigation.

**TalkBack**

* Built into many Android devices.
* Useful for testing mobile web accessibility.
* Supports gesture-based navigation and touch exploration.

**Narrator**

* Built into Windows.
* Useful for testing Windows accessibility without installing another screen reader.

# 🗁 Practical Screen Reader Testing Workflow

Use a consistent workflow to evaluate the accessibility of a page.

**Page structure**

* Navigate by headings.
* Verify that heading levels are logical.
* Navigate by landmarks.
* Check that major page regions have meaningful names where necessary.

**Links and buttons**

* Navigate through links and buttons.
* Confirm that each control has a meaningful accessible name.
* Verify that repeated controls can be distinguished.
* Check that icon-only controls have accessible names.

**Forms**

* Navigate through every form control.
* Confirm that labels are announced.
* Check required and invalid states.
* Verify that descriptions and validation errors are associated correctly.

**Dynamic interfaces**

* Open and close dialogs.
* Expand and collapse accordions.
* Navigate tabs and menus.
* Trigger notifications and live-region updates.
* Confirm that focus remains predictable.

**Images and media**

* Verify that informative images have useful alternatives.
* Confirm that decorative images are ignored.
* Check that media controls have accessible names.
* Provide captions and transcripts where appropriate.

**Mobile accessibility**

* Test touch exploration.
* Verify that controls have meaningful labels.
* Check focus and reading order.
* Ensure that dynamic content is announced correctly.

# 🗁 Common Screen Reader Accessibility Mistakes

* Using generic link and button names.
* Omitting alternative text from informative images.
* Writing alternative text that repeats nearby content unnecessarily.
* Using placeholder text instead of form labels.
* Skipping meaningful heading structure.
* Building custom controls without appropriate semantics.
* Adding ARIA roles without implementing their expected interaction.
* Hiding focusable content with `aria-hidden`.
* Using live regions for every small interface update.
* Communicating errors only through color.
* Creating complex tables without proper headers.
* Assuming that a visually correct interface is automatically accessible.
* Relying exclusively on automated accessibility scanners.

# 🗁 Best Practices

* Use semantic HTML as the foundation of accessibility.
* Give interactive elements meaningful accessible names.
* Structure pages with headings and landmarks.
* Provide useful alternative text for informative images.
* Associate labels and descriptions with form controls.
* Expose dynamic states using appropriate native semantics or ARIA.
* Use live regions for important updates that should not move focus.
* Avoid redundant or unnecessary ARIA attributes.
* Preserve predictable keyboard and reading order.
* Test with actual screen readers across representative platforms.
* Combine automated accessibility checks with manual testing.

# 🗁 Summary

Screen readers transform the information exposed by a browser's accessibility tree into speech or Braille, allowing users to navigate and interact with web applications without depending on visual presentation.

Accessible interfaces should provide:

* Meaningful accessible names.
* Correct roles, states, and properties.
* Logical heading and landmark structures.
* Useful text alternatives for images.
* Properly labeled form controls.
* Understandable dynamic announcements.
* Predictable keyboard interaction.
* Consistent focus behavior.

The most reliable way to build screen reader-friendly applications is to start with semantic HTML, add ARIA only when necessary, and test the complete experience with real assistive technologies.
