# HTML

HTML (HyperText Markup Language) is the standard markup language used to structure content on the web. It defines the meaning and organization of elements such as headings, paragraphs, links, images, tables, forms, and semantic sections.

HTML works together with CSS and JavaScript to build modern web applications:

* **HTML** defines the document structure and content.
* **CSS** controls presentation, layout, and visual design.
* **JavaScript** provides behavior and interactivity.

# 🗁 What Is HTML?

HTML describes the structure of a web document using elements represented by tags.

Example:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Web Page</title>
</head>
<body>
    <h1>Hello, World!</h1>
    <p>This is my first HTML document.</p>
</body>
</html>
```

A browser parses the HTML document and constructs the Document Object Model (DOM), which represents the document as a tree of nodes.

# 🗁 Basic HTML Concepts

| Concept | Description |
|---|---|
| Tag | Markup syntax used to define an HTML element |
| Element | A complete HTML structure, usually including tags and content |
| Attribute | Additional information or configuration for an element |
| Content | Text or nested elements inside an element |
| Nesting | Placing one element inside another |
| DOM | Tree representation of the document |
| Semantic HTML | Elements that communicate the meaning of their content |
| Void element | An element that cannot contain child content |
| Document type | Declaration identifying the HTML document standard |

# 🗁 HTML Element Structure

A typical HTML element contains an opening tag, content, and a closing tag.

```html
<p>This is a paragraph.</p>
```

An element can also contain attributes:

```html
<a href="https://example.com" target="_blank">
    Visit Example
</a>
```

Some elements are void elements and do not have closing tags:

```html
<img src="photo.jpg" alt="A landscape">
<br>
<hr>
<input type="text">
```

HTML is generally case-insensitive for tag and attribute names, but lowercase naming is the recommended convention.

# 🗁 HTML Document Structure

A standard HTML document includes:

* `<!DOCTYPE html>` — declares the HTML document type.
* `<html>` — root element.
* `<head>` — metadata and resource references.
* `<body>` — visible document content.
* `<meta>` — document metadata.
* `<title>` — browser tab title.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Document</title>
</head>
<body>
    <header>
        <h1>Website Title</h1>
    </header>

    <main>
        <p>Main page content.</p>
    </main>

    <footer>
        <p>Copyright information.</p>
    </footer>
</body>
</html>
```

# 🗁 HTML Element Categories

HTML elements can be grouped by their behavior and purpose.

**Document structure elements**

* `<html>`
* `<head>`
* `<body>`

**Text content elements**

* `<h1>` through `<h6>`
* `<p>`
* `<strong>`
* `<em>`
* `<blockquote>`
* `<pre>`
* `<code>`

**Grouping elements**

* `<div>`
* `<span>`
* `<section>`
* `<article>`
* `<aside>`

**Interactive elements**

* `<a>`
* `<button>`
* `<input>`
* `<select>`
* `<textarea>`
* `<details>`
* `<summary>`

**Media elements**

* `<img>`
* `<audio>`
* `<video>`
* `<picture>`
* `<source>`
* `<iframe>`

**Table elements**

* `<table>`
* `<thead>`
* `<tbody>`
* `<tfoot>`
* `<tr>`
* `<th>`
* `<td>`

# 🗁 Block and Inline Elements

HTML elements have different default display behaviors.

**Block-level behavior**

Block elements generally start on a new line and occupy the available width of their containing block.

Examples:

* `<div>`
* `<p>`
* `<h1>`
* `<section>`
* `<article>`
* `<header>`
* `<footer>`

**Inline behavior**

Inline elements generally flow within surrounding text and occupy only the space required by their content.

Examples:

* `<span>`
* `<a>`
* `<strong>`
* `<em>`
* `<code>`
* `<label>`

These are default CSS display behaviors, not restrictions on how elements can be styled.

# 🗁 HTML Attributes

Attributes provide additional information about HTML elements.

```html
<a href="https://example.com" target="_blank">
    Open Website
</a>
```

Common attributes:

| Attribute | Purpose |
|---|---|
| `id` | Identifies a unique element |
| `class` | Assigns one or more CSS classes |
| `style` | Adds inline CSS declarations |
| `title` | Provides advisory information |
| `href` | Specifies a link destination |
| `src` | Specifies a resource location |
| `alt` | Provides alternative text for images |
| `name` | Identifies form controls and other elements |
| `value` | Specifies a control's value |
| `type` | Defines an element or input type |
| `disabled` | Disables an interactive control |
| `required` | Makes a form control mandatory |
| `hidden` | Indicates that an element is not currently relevant |
| `data-*` | Stores custom data attributes |

# 🗁 Global Attributes

Global attributes can be used on most HTML elements.

```html
<div
    id="main-content"
    class="container"
    title="Main content area"
    data-section="homepage"
>
    Welcome to the website.
</div>
```

Important global attributes include:

* `id`
* `class`
* `style`
* `title`
* `lang`
* `dir`
* `hidden`
* `tabindex`
* `contenteditable`
* `draggable`
* `data-*`
* `aria-*`

Use attributes according to their intended semantics. For example, `tabindex` should be used carefully because it can affect keyboard navigation order.

# 🗁 HTML Comments

Comments are ignored by the browser's HTML rendering process.

```html
<!-- This is an HTML comment -->

<header>
    <h1>Website Title</h1>
</header>
```

Use comments to explain non-obvious structures or temporarily annotate code during development.

Do not place passwords, API keys, private information, or other secrets in HTML comments. Page source is visible to users.

# 🗁 HTML Nesting

HTML elements can contain other elements.

```html
<article>
    <h2>Article Title</h2>

    <p>
        This article contains
        <strong>important information</strong>.
    </p>
</article>
```

Follow the HTML content model when nesting elements. Invalid nesting can cause browsers to repair the document structure in ways that differ from the original source.

# 🗁 Semantic HTML

Semantic elements communicate the purpose of content to browsers, assistive technologies, and developers.

Common semantic elements:

| Element | Purpose |
|---|---|
| `<header>` | Introductory content or navigation for a page or section |
| `<nav>` | Major navigation links |
| `<main>` | Main content of the document |
| `<section>` | Thematic grouping of content |
| `<article>` | Self-contained content |
| `<aside>` | Complementary content |
| `<footer>` | Footer information for a page or section |
| `<figure>` | Self-contained media or illustrative content |
| `<figcaption>` | Caption for a figure |

Semantic HTML improves document structure, accessibility, and maintainability.

# 🗁 HTML Forms

Forms collect information from users.

```html
<form action="/register" method="post">
    <label for="username">Username</label>
    <input
        type="text"
        id="username"
        name="username"
        required
    >

    <label for="email">Email</label>
    <input
        type="email"
        id="email"
        name="email"
        required
    >

    <button type="submit">Register</button>
</form>
```

Important form concepts:

* Form submission using GET and POST.
* Input types and validation.
* Labels and accessible controls.
* Select menus and text areas.
* Checkboxes and radio buttons.
* Form attributes and submission behavior.
* File uploads.
* Browser-side validation.

HTML validation improves usability but does not replace server-side validation.

# 🗁 HTML and Accessibility

Accessible HTML makes web content usable by people with different abilities and assistive technologies.

Important practices:

* Use semantic elements instead of unnecessary generic containers.
* Provide meaningful alternative text for informative images.
* Associate labels with form controls.
* Maintain a logical heading hierarchy.
* Use buttons for actions and links for navigation.
* Ensure interactive elements are keyboard accessible.
* Provide accessible names for controls.
* Use ARIA only when native HTML semantics are insufficient.
* Preserve visible focus indicators.
* Avoid using color as the only way to communicate information.

Example:

```html
<label for="email">Email address</label>

<input
    type="email"
    id="email"
    name="email"
    autocomplete="email"
    required
>
```

# 🗁 HTML, CSS, and JavaScript

These technologies serve different responsibilities.

```mermaid
flowchart TD
    A["HTML"] --> D["Web Page"]
    B["CSS"] --> D
    C["JavaScript"] --> D

    A --> E["Structure and Meaning"]
    B --> F["Presentation and Layout"]
    C --> G["Behavior and Interactivity"]
```

Example:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Interactive Page</title>
    <style>
        .message {
            color: blue;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <p class="message" id="message">
        Welcome!
    </p>

    <button type="button" id="change-message">
        Change Message
    </button>

    <script>
        const button = document.querySelector("#change-message");
        const message = document.querySelector("#message");

        button.addEventListener("click", () => {
            message.textContent = "Message updated!";
        });
    </script>
</body>
</html>
```

In larger applications, CSS and JavaScript are usually maintained in separate files.

# 🗁 HTML Parsing and DOM

When a browser loads an HTML document, it parses the markup and constructs a DOM tree.

```mermaid
flowchart TD
    A["HTML Source"] --> B["HTML Parser"]
    B --> C["DOM Tree"]
    C --> D["CSS Styling"]
    D --> E["Layout"]
    E --> F["Paint and Composite"]
    F --> G["Rendered Page"]
```

A simplified DOM representation:

```mermaid
flowchart TD
    A["html"] --> B["head"]
    A --> C["body"]

    B --> D["title"]

    C --> E["header"]
    C --> F["main"]
    C --> G["footer"]

    E --> H["h1"]
    F --> I["p"]
    G --> J["p"]
```

JavaScript can access and modify the DOM after the browser has parsed the document.

# 🗁 HTML File Types

Common HTML-related file extensions:

| Extension | Description |
|---|---|
| `.html` | Standard HTML document |
| `.htm` | Alternative HTML extension |
| `.xhtml` | XHTML document using XML syntax rules |
| `.svg` | Scalable Vector Graphics document, which can be embedded in HTML |
| `.webmanifest` | Web application manifest, commonly linked from HTML |

# 🗁 HTML Development Tools

Useful tools for HTML development:

| Tool | Purpose |
|---|---|
| Visual Studio Code | Source code editor |
| Chrome DevTools | Inspect and debug HTML, CSS, and JavaScript |
| Firefox Developer Tools | Browser inspection and debugging |
| HTML Validator | Detect markup errors |
| Lighthouse | Audit performance, accessibility, SEO, and best practices |
| W3C Nu HTML Checker | Validate HTML documents |
| Emmet | Expand HTML abbreviations |
| Prettier | Format HTML and other source files |

# 🗁 HTML Best Practices

* Use `<!DOCTYPE html>` at the beginning of every HTML document.
* Declare the document language using the `lang` attribute.
* Use UTF-8 character encoding.
* Include a responsive viewport meta tag.
* Use lowercase element and attribute names.
* Quote attribute values.
* Indent nested elements consistently.
* Use semantic elements whenever appropriate.
* Keep heading levels logically organized.
* Provide meaningful image alternative text.
* Associate form controls with labels.
* Use descriptive link text.
* Keep CSS and JavaScript separate from HTML when practical.
* Avoid unnecessary wrapper elements.
* Escape special characters when required.
* Validate markup with an HTML validator.
* Test keyboard navigation and accessibility.
* Do not use HTML elements solely for their default visual appearance.

# 🗁 HTML Learning Roadmap

Follow the files in this directory in the listed order.

| File | Topic |
|---|---|
| `01-document-structure.md` | HTML document structure, DOCTYPE, head, body, and document metadata |
| `02-headings-and-text.md` | Headings, paragraphs, text formatting, quotations, and code elements |
| `03-links.md` | Hyperlinks, URL types, navigation, and link attributes |
| `04-images.md` | Images, alternative text, responsive images, and picture sources |
| `05-lists.md` | Ordered, unordered, and description lists |
| `06-tables.md` | Table structure, headers, captions, and accessible data tables |
| `07-forms.md` | Form elements, input types, validation, and submission |
| `08-semantic-elements.md` | Semantic HTML elements and page layout |
| `09-meta-tags.md` | Metadata, viewport, SEO, social sharing, and document information |
| `10-common-tasks.md` | Practical HTML patterns and commonly used snippets |

# 🗁 Official Documentation and References

* [MDN HTML Documentation](https://developer.mozilla.org/en-US/docs/Web/HTML)
* [MDN HTML Elements Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
* [MDN HTML Attributes Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes)
* [WHATWG HTML Living Standard](https://html.spec.whatwg.org/)
* [W3C Nu HTML Checker](https://validator.w3.org/nu/)
* [W3C Web Accessibility Initiative](https://www.w3.org/WAI/)
* [Web.dev Learn HTML](https://web.dev/learn/html/)
