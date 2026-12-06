# HTML Semantic Elements

Semantic HTML uses elements that clearly describe the meaning and purpose of their content. Instead of relying entirely on generic containers such as `<div>` and `<span>`, semantic elements communicate the structure of a document to browsers, developers, search engines, and assistive technologies.

Semantic HTML improves:

* Document structure and readability.
* Accessibility for screen reader users.
* Search engine understanding.
* Code maintainability.
* Consistency across web applications.
* Navigation and content organization.

For example, `<header>` communicates introductory content, `<nav>` identifies navigation links, `<main>` identifies the primary content, and `<footer>` represents footer information.

# 🗁 Semantic vs Non-Semantic Elements

Semantic elements describe the meaning of their content, while non-semantic elements primarily provide generic containers.

| Semantic Element | Purpose |
|---|---|
| `<header>` | Introductory content or a section header |
| `<nav>` | Navigation links |
| `<main>` | Primary page content |
| `<section>` | Thematic grouping of content |
| `<article>` | Independent, self-contained content |
| `<aside>` | Complementary content |
| `<footer>` | Footer information |
| `<figure>` | Self-contained illustrative content |
| `<figcaption>` | Caption for a figure |
| `<time>` | Date or time information |
| `<address>` | Contact information for an associated person or organization |

Non-semantic examples:

| Element | Purpose |
|---|---|
| `<div>` | Generic block-level container |
| `<span>` | Generic inline container |

Non-semantic elements remain useful when no suitable semantic element describes the content.

# 🗁 HTML Document Structure

A typical semantic HTML document separates the page into meaningful regions.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Semantic HTML Example</title>
</head>
<body>
  <header>
    <h1>My Website</h1>

    <nav aria-label="Main navigation">
      <a href="/">Home</a>
      <a href="/about">About</a>
      <a href="/contact">Contact</a>
    </nav>
  </header>

  <main>
    <section>
      <h2>Welcome</h2>
      <p>Welcome to my website.</p>
    </section>

    <article>
      <h2>Latest Article</h2>
      <p>Article content goes here.</p>
    </article>

    <aside>
      <h2>Related Information</h2>
      <p>Additional resources and links.</p>
    </aside>
  </main>

  <footer>
    <p>Copyright 2026 My Website.</p>
  </footer>
</body>
</html>
```

The browser uses these elements to construct a document structure. CSS controls their visual presentation; semantic meaning does not depend on their default appearance.

# 🗁 Header Element

The `<header>` element represents introductory content for a page or a section.

It commonly contains:

* Website or section titles.
* Logos and branding.
* Introductory text.
* Navigation elements.
* Search controls.

Example:

```html
<header>
  <a href="/" aria-label="Homepage">
    <img src="/images/logo.svg" alt="Company Logo">
  </a>

  <h1>Technology Blog</h1>

  <p>Articles about software development.</p>
</header>
```

A document can contain multiple `<header>` elements when different sections or articles need their own introductory content.

A `<header>` must not be placed inside another `<header>` or a `<footer>` element.

# 🗁 Navigation Element

The `<nav>` element represents a section containing major navigation links.

Example:

```html
<nav aria-label="Main navigation">
  <ul>
    <li><a href="/">Home</a></li>
    <li><a href="/tutorials">Tutorials</a></li>
    <li><a href="/projects">Projects</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>
```

A page can contain multiple navigation regions, such as:

* Main navigation.
* Footer navigation.
* Breadcrumb navigation.
* Table of contents.

When multiple navigation regions exist, use `aria-label` to distinguish their purposes.

```html
<nav aria-label="Main navigation">
  <a href="/">Home</a>
  <a href="/about">About</a>
</nav>

<nav aria-label="Breadcrumb">
  <a href="/">Home</a>
  <span aria-hidden="true">/</span>
  <a href="/docs">Documentation</a>
  <span aria-hidden="true">/</span>
  <span>HTML</span>
</nav>
```

Not every group of links needs a `<nav>` element. Use it for important navigation sections rather than ordinary collections of links.

# 🗁 Main Element

The `<main>` element represents the dominant content of the document.

Example:

```html
<body>
  <header>
    <h1>Developer Documentation</h1>
  </header>

  <main>
    <h2>HTML Fundamentals</h2>
    <p>Learn the fundamentals of HTML.</p>
  </main>

  <footer>
    <p>Documentation Portal</p>
  </footer>
</body>
```

Important rules:

* A document should have only one visible `<main>` element.
* It should contain content unique to the primary page.
* It should not be nested inside `<article>`, `<aside>`, `<footer>`, `<header>`, or `<nav>`.
* It should not contain content repeated across multiple pages, such as global navigation.

The `<main>` element is particularly useful for assistive technology because it provides a landmark for jumping directly to the primary content.

# 🗁 Section Element

The `<section>` element represents a thematic grouping of content, usually with a heading.

Example:

```html
<section>
  <h2>Frontend Development</h2>

  <p>
    Frontend development focuses on the user interface
    and user experience of web applications.
  </p>
</section>

<section>
  <h2>Backend Development</h2>

  <p>
    Backend development handles application logic,
    databases, and server-side processing.
  </p>
</section>
```

Use `<section>` when content belongs to a meaningful thematic group.

Avoid using it as a generic replacement for `<div>`. If the content does not represent a meaningful section of a document, a generic container may be more appropriate.

# 🗁 Article Element

The `<article>` element represents independent, self-contained content that can be distributed or reused separately.

Common examples include:

* Blog posts.
* News articles.
* Forum posts.
* Product reviews.
* Community discussions.
* User-submitted comments.

Example:

```html
<article>
  <header>
    <h2>Understanding Semantic HTML</h2>

    <p>
      Published by
      <span>Rahim</span>
    </p>
  </header>

  <p>
    Semantic HTML improves the meaning and structure
    of web documents.
  </p>

  <footer>
    <p>Category: Web Development</p>
  </footer>
</article>
```

An article can contain its own header, footer, sections, and other semantic elements.

# 🗁 Section vs Article

Both elements organize content, but they represent different concepts.

| Feature | `<section>` | `<article>` |
|---|---|---|
| Main purpose | Thematic grouping | Independent content |
| Independent distribution | Not necessarily | Usually suitable |
| Common use | Chapter or topic section | Blog post or news story |
| Heading | Generally expected | Usually expected |
| Nesting | Can contain articles | Can contain sections |

Example combining both:

```html
<main>
  <section>
    <h2>Latest News</h2>

    <article>
      <h3>New JavaScript Features</h3>
      <p>Details about recent language improvements.</p>
    </article>

    <article>
      <h3>Modern CSS Techniques</h3>
      <p>An overview of modern CSS capabilities.</p>
    </article>
  </section>
</main>
```

A section can contain multiple independent articles, and an article can contain multiple sections.

# 🗁 Aside Element

The `<aside>` element represents content indirectly related to the surrounding content.

Common examples include:

* Related articles.
* Author biographies.
* Sidebar navigation.
* Advertisements.
* Additional resources.
* Supplementary explanations.

Example:

```html
<main>
  <article>
    <h1>Learning HTML</h1>

    <p>
      HTML provides the structure of web documents.
    </p>
  </article>

  <aside>
    <h2>Related Tutorials</h2>

    <ul>
      <li><a href="/css">CSS Fundamentals</a></li>
      <li><a href="/javascript">JavaScript Basics</a></li>
    </ul>
  </aside>
</main>
```

An `<aside>` does not automatically create a visual sidebar. Its layout is controlled by CSS.

# 🗁 Footer Element

The `<footer>` element represents footer information for its nearest sectioning content or the page itself.

Common content includes:

* Copyright information.
* Author details.
* Related links.
* Contact information.
* Legal information.
* Secondary navigation.

Example:

```html
<footer>
  <p>&copy; 2026 Developer Notes</p>

  <nav aria-label="Footer navigation">
    <a href="/privacy">Privacy Policy</a>
    <a href="/terms">Terms of Service</a>
  </nav>
</footer>
```

A page can contain multiple footer elements, including footers belonging to individual articles or sections.

# 🗁 Figure and Figcaption

The `<figure>` element represents self-contained content, such as an illustration, diagram, photograph, code example, or chart.

The `<figcaption>` element provides a caption for its associated figure.

Example:

```html
<figure>
  <img
    src="/images/html-structure.png"
    alt="Diagram showing the structure of an HTML document"
  >

  <figcaption>
    Basic structure of an HTML document.
  </figcaption>
</figure>
```

A figure can contain different types of content.

Code example:

```html
<figure>
  <pre><code>
const message = "Hello, World!";
console.log(message);
  </code></pre>

  <figcaption>
    A simple JavaScript program.
  </figcaption>
</figure>
```

A `<figcaption>` can appear before or after the main content inside its `<figure>`.

# 🗁 Address Element

The `<address>` element provides contact information for the nearest `<article>` or `<body>` ancestor.

Example:

```html
<address>
  Contact the website administrator:

  <a href="mailto:admin@example.com">
    admin@example.com
  </a>

  <a href="tel:+8801700000000">
    +8801700000000
  </a>
</address>
```

Inside an article, it can identify the contact information of the article's author or publisher.

```html
<article>
  <h2>Web Development Guide</h2>

  <p>Article content goes here.</p>

  <footer>
    <address>
      Author:
      <a href="mailto:author@example.com">
        author@example.com
      </a>
    </address>
  </footer>
</article>
```

Do not use `<address>` simply to mark up an arbitrary postal address or every location mentioned in a document. Use it for contact information associated with the relevant content.

# 🗁 Time Element

The `<time>` element represents a date, time, or duration in a machine-readable format.

The `datetime` attribute provides a machine-readable value.

Example:

```html
<p>
  Published on
  <time datetime="2026-12-05">December 5, 2026</time>.
</p>
```

Date and time examples:

```html
<time datetime="2026-12-05">December 5, 2026</time>

<time datetime="14:30">2:30 PM</time>

<time datetime="2026-12-05T14:30:00+06:00">
  December 5, 2026 at 2:30 PM
</time>

<time datetime="P3D">Three days</time>
```

The `datetime` value follows the appropriate machine-readable date, time, or duration format.

# 🗁 Details and Summary

The `<details>` element creates a disclosure widget that users can expand or collapse.

The `<summary>` element provides its visible heading or label.

Example:

```html
<details>
  <summary>What is HTML?</summary>

  <p>
    HTML is the standard markup language
    used to structure web documents.
  </p>
</details>
```

The `open` attribute makes the content visible initially.

```html
<details open>
  <summary>Installation Instructions</summary>

  <p>Download the installer and follow the setup instructions.</p>
</details>
```

Multiple details elements can be used to create an FAQ interface.

```html
<section>
  <h2>Frequently Asked Questions</h2>

  <details>
    <summary>Is HTML a programming language?</summary>
    <p>HTML is a markup language.</p>
  </details>

  <details>
    <summary>What does CSS do?</summary>
    <p>CSS controls the presentation of web documents.</p>
  </details>

  <details>
    <summary>What does JavaScript do?</summary>
    <p>JavaScript adds behavior and interactivity.</p>
  </details>
</section>
```

The `name` attribute can group multiple `<details>` elements into an exclusive accordion group, where opening one closes another.

```html
<details name="faq">
  <summary>What is HTML?</summary>
  <p>HTML structures web documents.</p>
</details>

<details name="faq">
  <summary>What is CSS?</summary>
  <p>CSS styles web documents.</p>
</details>

<details name="faq">
  <summary>What is JavaScript?</summary>
  <p>JavaScript adds interactivity.</p>
</details>
```

# 🗁 Dialog Element

The `<dialog>` element represents a dialog box or interactive modal interface.

It can be displayed as a modal dialog using JavaScript.

```html
<button id="open-dialog" type="button">
  Open Dialog
</button>

<dialog id="confirm-dialog">
  <h2>Confirm Action</h2>

  <p>Do you want to continue?</p>

  <button id="close-dialog" type="button">
    Cancel
  </button>
</dialog>

<script>
  const dialog = document.querySelector("#confirm-dialog");
  const openButton = document.querySelector("#open-dialog");
  const closeButton = document.querySelector("#close-dialog");

  openButton.addEventListener("click", () => {
    dialog.showModal();
  });

  closeButton.addEventListener("click", () => {
    dialog.close();
  });
</script>
```

Important methods:

| Method | Purpose |
|---|---|
| `show()` | Displays a non-modal dialog |
| `showModal()` | Displays a modal dialog |
| `close()` | Closes the dialog |

A modal dialog places the rest of the document into an inactive state while it is open. Native dialog behavior also supports keyboard interaction and focus management.

# 🗁 Semantic Text Elements

HTML provides semantic inline elements that communicate the meaning of text.

| Element | Meaning |
|---|---|
| `<strong>` | Strong importance, seriousness, or urgency |
| `<em>` | Stress emphasis |
| `<mark>` | Highlighted or marked text |
| `<small>` | Side comments or small print |
| `<cite>` | Title of a creative work |
| `<q>` | Short inline quotation |
| `<blockquote>` | Extended quotation |
| `<abbr>` | Abbreviation or acronym |
| `<dfn>` | Defining instance of a term |
| `<code>` | Fragment of computer code |
| `<kbd>` | User input, often keyboard input |
| `<samp>` | Sample output from a computer program |
| `<var>` | Variable in a mathematical or programming context |
| `<sub>` | Subscript text |
| `<sup>` | Superscript text |
| `<del>` | Deleted content |
| `<ins>` | Inserted content |
| `<data>` | Machine-readable value associated with content |
| `<bdi>` | Isolates text direction from surrounding content |
| `<bdo>` | Overrides text direction |

Examples:

```html
<p>
  <strong>Important:</strong>
  Save your work regularly.
</p>

<p>
  You should <em>always</em> validate user input.
</p>

<p>
  Search results for <mark>semantic HTML</mark>.
</p>

<p>
  <abbr title="HyperText Markup Language">HTML</abbr>
  structures web documents.
</p>

<p>
  Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save.
</p>

<p>
  The output is <samp>Hello, World!</samp>.
</p>

<p>
  The formula is H<sub>2</sub>O.
</p>

<p>
  The mathematical expression is x<sup>2</sup>.
</p>
```

# 🗁 Blockquote and Quotation

The `<blockquote>` element represents an extended quotation from another source.

```html
<blockquote cite="https://developer.mozilla.org/">
  <p>
    HTML provides the structure of web documents.
  </p>
</blockquote>
```

The `cite` attribute can contain the URL of the source, but it is not normally displayed to users.

The `<q>` element represents a short inline quotation.

```html
<p>
  The documentation describes HTML as
  <q cite="https://developer.mozilla.org/">
    the standard markup language for documents
  </q>.
</p>
```

Use these elements according to the structure and meaning of the quoted content rather than choosing them only for their default quotation marks or indentation.

# 🗁 Abbreviations and Definitions

The `<abbr>` element identifies an abbreviation or acronym.

```html
<p>
  <abbr title="Application Programming Interface">API</abbr>
  allows software systems to communicate.
</p>
```

The `<dfn>` element identifies the defining instance of a term.

```html
<p>
  <dfn>Semantic HTML</dfn>
  is the practice of using HTML elements according
  to their meaning and purpose.
</p>
```

These elements improve the semantic clarity of technical documentation.

# 🗁 Code and Keyboard Input

HTML provides several elements for representing technical content.

```html
<p>
  Use the <code>querySelector()</code> method
  to select an element.
</p>

<p>
  Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to copy text.
</p>

<p>
  Example output:
  <samp>File saved successfully.</samp>
</p>

<p>
  The variable <var>total</var> stores the final amount.
</p>
```

These elements are particularly useful in programming tutorials and technical documentation.

# 🗁 Bidirectional Text

The `<bdi>` and `<bdo>` elements help handle text direction in multilingual documents.

The `<bdi>` element isolates text whose direction may differ from surrounding content.

```html
<p>
  User:
  <bdi>علي</bdi>
</p>
```

The `<bdo>` element explicitly overrides text direction.

```html
<p>
  <bdo dir="rtl">This text is displayed right to left.</bdo>
</p>
```

The `dir` attribute also supports document-level and element-level direction settings.

```html
<html lang="ar" dir="rtl">
```

For Bengali content, the normal text direction is left-to-right.

# 🗁 Semantic Layout with CSS

Semantic elements do not dictate a page layout. CSS controls their visual arrangement.

```html
<body>
  <header class="site-header">
    <h1>Developer Portal</h1>

    <nav aria-label="Main navigation">
      <a href="/">Home</a>
      <a href="/docs">Docs</a>
      <a href="/about">About</a>
    </nav>
  </header>

  <main class="page-layout">
    <section class="content">
      <article>
        <h2>Semantic HTML</h2>
        <p>Meaningful document structure.</p>
      </article>
    </section>

    <aside class="sidebar">
      <h2>Related Topics</h2>
      <a href="/html">HTML</a>
      <a href="/css">CSS</a>
    </aside>
  </main>

  <footer class="site-footer">
    <p>Developer Portal</p>
  </footer>
</body>
```

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
}

.site-header,
.site-footer {
  padding: 20px;
  background: #202938;
  color: white;
}

.site-header nav {
  display: flex;
  gap: 16px;
}

.site-header a {
  color: white;
}

.page-layout {
  display: grid;
  grid-template-columns: 1fr 280px;
  gap: 24px;
  padding: 24px;
}

.content,
.sidebar {
  padding: 20px;
  background: #f4f5f7;
}

@media (max-width: 700px) {
  .page-layout {
    grid-template-columns: 1fr;
  }
}
```

Semantic HTML provides meaning, while CSS Grid, Flexbox, and other CSS layout systems determine how content is positioned.

# 🗁 Semantic HTML and Accessibility

Semantic HTML gives assistive technologies useful information about page structure and interaction.

For example:

* `<nav>` creates a navigation landmark.
* `<main>` creates a main landmark.
* `<header>` and `<footer>` can create banner and content-information landmarks depending on their context.
* `<aside>` can create a complementary landmark.
* Headings provide a navigable content outline.
* `<button>` provides native keyboard interaction.
* `<label>` associates descriptive text with form controls.
* `<details>` provides a native disclosure interaction.

A meaningful heading structure helps users understand document hierarchy.

```html
<main>
  <h1>Web Development</h1>

  <section>
    <h2>Frontend Development</h2>

    <section>
      <h3>HTML</h3>
      <p>HTML structures web documents.</p>
    </section>

    <section>
      <h3>CSS</h3>
      <p>CSS controls document presentation.</p>
    </section>
  </section>

  <section>
    <h2>Backend Development</h2>
    <p>Backend systems handle server-side operations.</p>
  </section>
</main>
```

Use headings according to their logical hierarchy. Do not choose heading levels merely to obtain a particular font size.

# 🗁 Semantic HTML and SEO

Search engines use many signals to understand web pages. Semantic HTML can help communicate content organization and meaning.

Useful practices include:

* Use descriptive page titles.
* Provide a meaningful primary heading.
* Organize content with appropriate sections.
* Use descriptive link text.
* Provide useful image alternative text.
* Identify dates with `<time>` when appropriate.
* Use structured data when the content and application require it.
* Avoid misleading or excessive semantic markup.

Semantic elements alone do not guarantee better search rankings. Their primary value is accurate document structure and meaning.

# 🗁 Accessibility Tree and Document Structure

Browsers expose document semantics through accessibility APIs. Assistive technologies use this information to provide navigation and interaction support.

A simplified relationship between HTML and accessibility information:

```mermaid
flowchart TD
    A[HTML Source] --> B[Browser HTML Parser]
    B --> C[DOM Tree]
    C --> D[Accessibility Tree]
    D --> E[Operating System Accessibility API]
    E --> F[Screen Reader or Assistive Technology]
    F --> G[User Navigation and Interaction]
```

Semantic elements provide information that can be translated into meaningful roles, names, states, and relationships.

# 🗁 Semantic Page Structure Diagram

A common semantic page organization can be represented as follows:

```mermaid
flowchart TD
    A[HTML Document] --> B[Header]
    A --> C[Navigation]
    A --> D[Main]
    A --> E[Footer]

    D --> F[Section]
    D --> G[Article]
    D --> H[Aside]

    F --> I[Heading and Content]
    G --> J[Article Header]
    G --> K[Article Body]
    G --> L[Article Footer]
```

This is a conceptual example rather than a mandatory HTML hierarchy. Actual document structure depends on the content and relationships being represented.

# 🗁 Complete Semantic Website Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <meta
    name="description"
    content="A developer portal featuring web development tutorials."
  >

  <title>Developer Portal</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      line-height: 1.6;
      color: #222;
    }

    .site-header {
      padding: 20px;
      background: #202938;
      color: white;
    }

    .site-header nav ul {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
      padding: 0;
      list-style: none;
    }

    .site-header nav a {
      color: white;
    }

    .layout {
      display: grid;
      grid-template-columns: 1fr 280px;
      gap: 24px;
      max-width: 1200px;
      margin: auto;
      padding: 24px;
    }

    article,
    aside {
      padding: 20px;
      background: #f4f5f7;
      border-radius: 8px;
    }

    article {
      margin-bottom: 20px;
    }

    figure {
      margin: 20px 0;
    }

    figure img {
      max-width: 100%;
      height: auto;
    }

    figcaption {
      color: #555;
      font-size: 0.9rem;
    }

    .site-footer {
      padding: 20px;
      background: #202938;
      color: white;
      text-align: center;
    }

    @media (max-width: 700px) {
      .layout {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>

<body>
  <header class="site-header">
    <h1>Developer Portal</h1>

    <p>Practical resources for software developers.</p>

    <nav aria-label="Main navigation">
      <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/tutorials">Tutorials</a></li>
        <li><a href="/projects">Projects</a></li>
        <li><a href="/contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main class="layout">
    <section>
      <h2>Latest Tutorials</h2>

      <article>
        <header>
          <h3>Understanding Semantic HTML</h3>

          <p>
            Published on
            <time datetime="2026-12-05">December 5, 2026</time>
          </p>
        </header>

        <figure>
          <img
            src="/images/html-structure.png"
            alt="Illustration of a semantic HTML document structure"
          >

          <figcaption>
            A typical semantic HTML document structure.
          </figcaption>
        </figure>

        <p>
          Semantic HTML uses meaningful elements to describe
          the structure and purpose of web content.
        </p>

        <footer>
          <p>Category: HTML</p>
        </footer>
      </article>

      <article>
        <h3>Getting Started with CSS</h3>

        <p>
          CSS controls the presentation and layout
          of HTML documents.
        </p>

        <p>
          <a href="/tutorials/css">Read CSS Tutorial</a>
        </p>
      </article>
    </section>

    <aside>
      <h2>Related Topics</h2>

      <ul>
        <li><a href="/html">HTML Fundamentals</a></li>
        <li><a href="/css">CSS Fundamentals</a></li>
        <li><a href="/javascript">JavaScript Basics</a></li>
      </ul>

      <section>
        <h3>About This Portal</h3>

        <p>
          A collection of practical development resources.
        </p>
      </section>
    </aside>
  </main>

  <footer class="site-footer">
    <p>&copy; 2026 Developer Portal</p>

    <address>
      Contact:
      <a href="mailto:info@example.com">info@example.com</a>
    </address>
  </footer>
</body>
</html>
```

# 🗁 Common Semantic HTML Mistakes

* Using `<div>` for every section when meaningful semantic elements are available.
* Using `<section>` as a generic styling container.
* Using `<article>` for content that is not independently meaningful.
* Creating multiple visible `<main>` elements in the same document.
* Nesting `<main>` inside inappropriate sectioning elements.
* Using `<nav>` for every group of links.
* Choosing heading levels based on appearance instead of document hierarchy.
* Using `<address>` for arbitrary location information.
* Using `<strong>` or `<em>` only to achieve bold or italic styling.
* Assuming semantic elements automatically create visual layouts.
* Adding unnecessary ARIA roles that duplicate native HTML semantics.
* Using semantic elements without considering the actual meaning of their content.

# 🗁 Best Practices

* Prefer native semantic HTML elements when they accurately describe content.
* Use `<main>` for the primary content of a page.
* Use `<header>` and `<footer>` for introductory and closing information.
* Use `<nav>` for important navigation regions.
* Use `<section>` for thematic content groups.
* Use `<article>` for independently meaningful content.
* Use `<aside>` for complementary information.
* Use headings to create a logical document hierarchy.
* Use `<figure>` and `<figcaption>` for self-contained illustrative content.
* Use `<time>` for machine-readable dates and times.
* Use native interactive elements such as `<button>`, `<details>`, and `<dialog>`.
* Keep visual styling separate from document semantics.
* Test document structure with accessibility tools and screen readers.
* Use ARIA only when native HTML semantics do not adequately express the required behavior.

# 🗁 Quick Reference

| Element | Purpose |
|---|---|
| `<header>` | Introductory content |
| `<nav>` | Navigation links |
| `<main>` | Primary document content |
| `<section>` | Thematic content grouping |
| `<article>` | Independent content |
| `<aside>` | Complementary content |
| `<footer>` | Footer information |
| `<figure>` | Self-contained illustrative content |
| `<figcaption>` | Figure caption |
| `<address>` | Contact information |
| `<time>` | Date or time |
| `<details>` | Expandable disclosure widget |
| `<summary>` | Disclosure heading |
| `<dialog>` | Dialog interface |
| `<strong>` | Strong importance |
| `<em>` | Stress emphasis |
| `<mark>` | Highlighted text |
| `<small>` | Small print or side comments |
| `<cite>` | Title of a creative work |
| `<q>` | Inline quotation |
| `<blockquote>` | Extended quotation |
| `<abbr>` | Abbreviation |
| `<dfn>` | Defining instance of a term |
| `<code>` | Computer code |
| `<kbd>` | User keyboard input |
| `<samp>` | Program output |
| `<var>` | Variable |
| `<sub>` | Subscript |
| `<sup>` | Superscript |
| `<del>` | Deleted content |
| `<ins>` | Inserted content |
| `<data>` | Machine-readable value |
| `<bdi>` | Bidirectional text isolation |
| `<bdo>` | Bidirectional text override |
| `<div>` | Generic block container |
| `<span>` | Generic inline container |

# 🗁 Official Documentation

* [MDN: HTML Elements Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
* [MDN: HTML Semantics](https://developer.mozilla.org/en-US/docs/Glossary/Semantics)
* [MDN: `<header>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/header)
* [MDN: `<nav>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/nav)
* [MDN: `<main>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/main)
* [MDN: `<section>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/section)
* [MDN: `<article>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/article)
* [MDN: `<aside>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/aside)
* [MDN: `<footer>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/footer)
* [MDN: `<figure>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/figure)
* [MDN: `<details>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details)
* [MDN: `<dialog>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog)
* [W3C WAI: Page Structure](https://www.w3.org/WAI/tutorials/page-structure/)
* [WHATWG HTML Living Standard](https://html.spec.whatwg.org/)
