# Semantic HTML

**Semantic HTML** is the practice of using HTML elements according to their intended meaning and purpose rather than choosing elements solely for their default appearance.

Semantic elements describe the structure and meaning of web content to browsers, developers, search engines, and assistive technologies.

For example:

```html
<!-- Non-semantic structure -->
<div class="header">
  <div class="title">My Website</div>
</div>

<div class="navigation">
  <a href="/">Home</a>
  <a href="/about">About</a>
</div>

<div class="main">
  <div class="article">
    <div class="heading">Introduction</div>
    <p>Welcome to my website.</p>
  </div>
</div>
```

A semantic version:

```html
<header>
  <h1>My Website</h1>
</header>

<nav aria-label="Main navigation">
  <a href="/">Home</a>
  <a href="/about">About</a>
</nav>

<main>
  <article>
    <h2>Introduction</h2>
    <p>Welcome to my website.</p>
  </article>
</main>
```

Both examples can be styled to look identical, but the semantic version communicates the document structure more effectively.

# 🗁 Why Semantic HTML Matters

Semantic HTML provides several important benefits.

* **Accessibility:** Assistive technologies can identify meaningful page regions and content relationships.
* **SEO:** Search engines can better interpret the structure and purpose of content.
* **Maintainability:** Developers can understand the document structure more easily.
* **Consistency:** Native elements provide predictable browser behavior.
* **Keyboard support:** Native interactive elements include built-in keyboard functionality.
* **Interoperability:** Semantic structures work more consistently across browsers and assistive technologies.

Semantic HTML also reduces the amount of custom JavaScript and ARIA needed to recreate native browser functionality.

# 🗁 Semantic vs Non-Semantic Elements

HTML elements can be broadly categorized according to whether they communicate meaningful structure or purpose.

**Semantic elements**

These elements describe their content or function.

Examples:

* `<header>`
* `<nav>`
* `<main>`
* `<section>`
* `<article>`
* `<aside>`
* `<footer>`
* `<form>`
* `<button>`
* `<table>`

**Non-semantic elements**

These elements do not describe the meaning of their content by themselves.

Examples:

* `<div>`
* `<span>`

Non-semantic elements are still useful for grouping content, applying styles, and creating layout structures when no more appropriate semantic element exists.

The goal is not to eliminate `div` and `span`. The goal is to use meaningful elements where they fit.

# 🗁 Document Structure Elements

HTML provides semantic elements for organizing the major regions of a page.

**Header**

The `<header>` element represents introductory content for a page or a section.

```html
<header>
  <h1>Developer Blog</h1>
  <p>Articles about web development.</p>
</header>
```

It commonly contains:

* Site or section titles.
* Logos.
* Introductory information.
* Search forms.
* Navigation-related content.

A page can contain multiple header elements when different sections need their own introductory content.

**Navigation**

The `<nav>` element represents a section containing major navigation links.

```html
<nav aria-label="Primary navigation">
  <a href="/">Home</a>
  <a href="/articles">Articles</a>
  <a href="/contact">Contact</a>
</nav>
```

Use it for important navigation groups rather than every collection of links.

When a page contains multiple navigation landmarks, give them distinguishable accessible names.

**Main**

The `<main>` element represents the dominant content of the document.

```html
<main>
  <h1>Web Development</h1>
  <p>Explore frontend development concepts.</p>
</main>
```

A document should normally have one main element that is not hidden.

It should not be nested inside elements such as `header`, `nav`, `article`, `aside`, or `footer`.

**Section**

The `<section>` element represents a thematic grouping of content.

```html
<section>
  <h2>HTML Fundamentals</h2>
  <p>Learn the structure of HTML documents.</p>
</section>
```

Sections generally benefit from a heading that identifies their subject.

Do not use `section` simply because you need a container for styling.

**Article**

The `<article>` element represents self-contained content that could make sense independently or be distributed separately.

```html
<article>
  <h2>Understanding Semantic HTML</h2>
  <p>Semantic HTML improves document structure.</p>
</article>
```

Common examples include:

* Blog posts.
* News articles.
* Forum posts.
* Product reviews.
* User comments.

**Aside**

The `<aside>` element represents content that is indirectly related to the surrounding content.

```html
<aside>
  <h2>Related Articles</h2>
  <ul>
    <li><a href="/html">HTML Basics</a></li>
    <li><a href="/css">CSS Basics</a></li>
  </ul>
</aside>
```

Common uses include sidebars, related links, and supplementary information.

**Footer**

The `<footer>` element represents footer content for its nearest sectioning content or the page.

```html
<footer>
  <p>&copy; 2026 Developer Blog</p>
  <a href="/privacy">Privacy Policy</a>
</footer>
```

It commonly contains:

* Copyright information.
* Contact details.
* Related links.
* Author information.
* Legal information.

A document can contain multiple footer elements when individual sections or articles have their own footers.

# 🗁 Heading Elements

HTML provides six heading levels, from `<h1>` through `<h6>`.

```html
<h1>Web Development</h1>

<h2>Frontend Development</h2>

<h3>HTML</h3>

<h4>Semantic HTML</h4>

<h5>Accessibility</h5>

<h6>Additional Resources</h6>
```

Headings establish the hierarchy of document content.

Important practices:

* Use headings according to their structural meaning.
* Avoid selecting heading levels solely for visual appearance.
* Do not skip levels without a meaningful structural reason.
* Use CSS to control heading appearance.
* Write descriptive headings that communicate the topic.

Headings are particularly important for screen reader users who navigate documents through heading lists.

# 🗁 Text-Level Semantic Elements

HTML provides elements that communicate the meaning or purpose of text.

**Strong Importance**

The `<strong>` element indicates strong importance, seriousness, or urgency.

```html
<p>
  <strong>Important:</strong>
  Save your changes before leaving.
</p>
```

**Emphasis**

The `<em>` element represents stress emphasis.

```html
<p>
  You should <em>always</em> validate user input.
</p>
```

**Mark**

The `<mark>` element represents text highlighted for reference or relevance.

```html
<p>
  Search result:
  <mark>Semantic HTML</mark>
</p>
```

**Time**

The `<time>` element represents a date, time, or duration.

```html
<p>
  Published on
  <time datetime="2026-11-19">
    November 19, 2026
  </time>
</p>
```

**Code**

The `<code>` element represents a fragment of computer code.

```html
<p>
  Use <code>querySelector()</code> to select an element.
</p>
```

**Abbreviation**

The `<abbr>` element represents an abbreviation or acronym.

```html
<p>
  Learn
  <abbr title="HyperText Markup Language">HTML</abbr>.
</p>
```

# 🗁 Interactive Semantic Elements

Native interactive elements provide built-in functionality and accessibility semantics.

**Button**

Use `<button>` for actions.

```html
<button type="button">
  Save Changes
</button>
```

Common button types:

* `button`: Performs a general action.
* `submit`: Submits a form.
* `reset`: Resets form controls to their initial values.

**Anchor**

Use `<a>` for navigation to another resource or location.

```html
<a href="/documentation">
  Documentation
</a>
```

Links and buttons serve different purposes:

| Element | Purpose |
| --- | --- |
| `<a>` | Navigate to another location or resource. |
| `<button>` | Perform an action. |

Avoid using links as buttons or buttons as navigation links unless there is a specific, justified interaction pattern.

**Details and Summary**

The `<details>` element represents a disclosure widget that can show or hide additional content.

The `<summary>` element provides its visible label.

```html
<details>
  <summary>What is semantic HTML?</summary>

  <p>
    Semantic HTML uses elements according to their meaning.
  </p>
</details>
```

The browser provides built-in interaction and keyboard support.

**Dialog**

The `<dialog>` element represents a dialog box or other interactive component.

```html
<dialog id="confirm-dialog">
  <h2>Confirm Action</h2>

  <p>Do you want to continue?</p>

  <button type="button" id="close-dialog">
    Close
  </button>
</dialog>
```

```javascript
const dialog = document.querySelector("#confirm-dialog");

dialog.showModal();

document.querySelector("#close-dialog").addEventListener("click", () => {
  dialog.close();
});
```

Native dialog behavior provides useful accessibility and focus-management features.

# 🗁 Semantic Form Elements

Forms should use native elements that communicate their purpose.

**Label**

The `<label>` element identifies a form control.

```html
<label for="username">
  Username
</label>

<input
  type="text"
  id="username"
  name="username"
>
```

**Fieldset and Legend**

The `<fieldset>` element groups related form controls.

The `<legend>` element provides a caption for the group.

```html
<fieldset>
  <legend>Preferred Contact Method</legend>

  <label>
    <input type="radio" name="contact" value="email">
    Email
  </label>

  <label>
    <input type="radio" name="contact" value="phone">
    Phone
  </label>
</fieldset>
```

**Output**

The `<output>` element represents the result of a calculation or user action.

```html
<form oninput="result.value = Number(a.value) + Number(b.value)">
  <input type="number" id="a" value="10">
  +
  <input type="number" id="b" value="20">
  =
  <output name="result" for="a b">30</output>
</form>
```

# 🗁 Semantic Lists

HTML provides different list elements depending on the relationship between items.

**Unordered List**

Use `<ul>` when item order is not significant.

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

**Ordered List**

Use `<ol>` when sequence or ranking matters.

```html
<ol>
  <li>Create a repository.</li>
  <li>Stage your changes.</li>
  <li>Commit your changes.</li>
</ol>
```

**Description List**

Use `<dl>` for groups of terms and their descriptions.

```html
<dl>
  <dt>HTML</dt>
  <dd>Defines the structure of web content.</dd>

  <dt>CSS</dt>
  <dd>Controls the presentation of web content.</dd>
</dl>
```

# 🗁 Semantic Tables

Tables should represent tabular data rather than being used for page layout.

Important table elements include:

* `<table>`: Represents the table.
* `<caption>`: Provides a table title.
* `<thead>`: Groups header rows.
* `<tbody>`: Groups body rows.
* `<tfoot>`: Groups footer rows.
* `<tr>`: Represents a row.
* `<th>`: Represents a header cell.
* `<td>`: Represents a data cell.

Example:

```html
<table>
  <caption>Programming Languages</caption>

  <thead>
    <tr>
      <th scope="col">Language</th>
      <th scope="col">Type</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>JavaScript</td>
      <td>Dynamic</td>
    </tr>

    <tr>
      <td>TypeScript</td>
      <td>Static type checking</td>
    </tr>
  </tbody>
</table>
```

The `scope` attribute helps communicate the relationship between table headers and their associated cells.

For complex tables, additional structural techniques may be necessary.

# 🗁 Semantic Media Elements

HTML provides native elements for audio, video, and graphical content.

**Audio**

```html
<audio controls>
  <source src="audio.mp3" type="audio/mpeg">

  Your browser does not support audio playback.
</audio>
```

**Video**

```html
<video controls>
  <source src="video.mp4" type="video/mp4">

  <track
    kind="captions"
    src="captions.vtt"
    srclang="en"
    label="English"
  >

  Your browser does not support video playback.
</video>
```

**Figure and Figcaption**

Use `<figure>` to group self-contained content and `<figcaption>` to provide its caption.

```html
<figure>
  <img
    src="network-diagram.png"
    alt="Diagram showing three computers connected to a switch"
  >

  <figcaption>
    Basic network topology.
  </figcaption>
</figure>
```

# 🗁 Semantic HTML and Accessibility Trees

Browsers expose document information through an accessibility tree.

The accessibility tree provides assistive technologies with information about elements, including:

* Role.
* Accessible name.
* Accessible description.
* State.
* Relationships.

For example:

```html
<button type="button">
  Submit
</button>
```

The browser exposes the element with a button role and an accessible name derived from its text content.

A generic element does not automatically provide the same semantics:

```html
<div onclick="submitForm()">
  Submit
</div>
```

The generic `div` does not automatically become a keyboard-accessible button simply because it has an event handler.

This is one of the main reasons native semantic elements should be preferred.

# 🗁 Semantic HTML and ARIA

ARIA provides additional accessibility semantics when native HTML cannot express the required information.

For example:

```html
<button
  type="button"
  aria-expanded="false"
  aria-controls="menu"
>
  Toggle Menu
</button>

<nav id="menu" hidden>
  <a href="/">Home</a>
  <a href="/about">About</a>
</nav>
```

JavaScript must update the expanded state and the visibility of the menu when the button is activated.

Important principles:

* Prefer native HTML semantics.
* Do not add unnecessary ARIA roles.
* Do not override native roles without a valid reason.
* Ensure ARIA states reflect the actual interface state.
* Remember that ARIA does not provide keyboard functionality automatically.

# 🗁 Complete Semantic Page Example

The following example combines common semantic HTML elements into a practical document structure.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Developer Blog</title>
</head>

<body>

  <header>
    <h1>Developer Blog</h1>

    <nav aria-label="Primary navigation">
      <a href="/">Home</a>
      <a href="/articles">Articles</a>
      <a href="/contact">Contact</a>
    </nav>
  </header>

  <main>

    <article>
      <header>
        <h2>Understanding Semantic HTML</h2>

        <p>
          Published on
          <time datetime="2026-11-19">
            November 19, 2026
          </time>
        </p>
      </header>

      <section>
        <h3>Introduction</h3>

        <p>
          Semantic HTML provides meaningful structure
          to web documents.
        </p>
      </section>

      <section>
        <h3>Benefits</h3>

        <ul>
          <li>Improved accessibility.</li>
          <li>Better document structure.</li>
          <li>Improved maintainability.</li>
        </ul>
      </section>

      <footer>
        <p>Written by the Development Team.</p>
      </footer>
    </article>

    <aside>
      <h2>Related Topics</h2>

      <ul>
        <li><a href="/html">HTML Basics</a></li>
        <li><a href="/accessibility">Accessibility</a></li>
      </ul>
    </aside>

  </main>

  <footer>
    <p>&copy; 2026 Developer Blog</p>
  </footer>

</body>
</html>
```

This structure communicates the page's major regions, article content, navigation, supplementary information, and footer content.

# 🗁 Common Semantic HTML Mistakes

| Mistake | Better approach |
| --- | --- |
| Using `div` for every element | Choose semantic elements where appropriate. |
| Using headings only for visual styling | Use headings to represent content hierarchy. |
| Using buttons for navigation | Use anchors with valid destinations. |
| Using anchors for actions | Use buttons for actions. |
| Using tables for page layout | Use CSS layout systems. |
| Using `section` as a generic container | Use it for thematic content groupings. |
| Using `nav` for every link collection | Reserve it for major navigation regions. |
| Adding ARIA to native elements unnecessarily | Prefer native HTML semantics. |
| Creating custom controls without keyboard support | Use native controls or implement the complete interaction pattern. |
| Omitting the document language | Set the appropriate `lang` attribute on the root HTML element. |

# 🗁 Best Practices

* Use semantic HTML elements according to their intended purpose.
* Maintain a logical heading hierarchy.
* Use one primary `main` landmark for the page.
* Give multiple navigation regions distinguishable labels.
* Use native buttons, links, and form controls.
* Associate labels with their form controls.
* Use proper table headers for tabular data.
* Provide meaningful alternative text for images.
* Mark decorative images with empty alternative text.
* Use semantic elements instead of generic containers when they communicate the content's purpose.
* Add ARIA only when native HTML does not provide the required semantics.
* Inspect the browser accessibility tree during development.
* Test semantic structures with screen readers.

# 🗁 Summary

Semantic HTML uses elements according to their meaning and purpose.

Important concepts:

* **Document Structure:** `header`, `nav`, `main`, `section`, `article`, `aside`, and `footer`.
* **Headings:** `h1` through `h6` establish content hierarchy.
* **Text Semantics:** `strong`, `em`, `mark`, `time`, and `code` communicate meaning.
* **Interactive Elements:** `button`, `a`, `details`, and `dialog` provide native functionality.
* **Forms:** `label`, `fieldset`, and `legend` communicate form structure.
* **Lists:** `ul`, `ol`, and `dl` represent different item relationships.
* **Tables:** `table`, `th`, and `td` communicate tabular data.
* **Accessibility Tree:** Exposes semantic information to assistive technologies.

Semantic HTML is the foundation of accessible web development. Well-structured markup makes applications easier to understand, navigate, maintain, and use.
