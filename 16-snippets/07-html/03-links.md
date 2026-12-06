# HTML Links

HTML links allow users to navigate between web pages, websites, files, sections of a document, email addresses, and other resources.

The `<a>` element, also called the anchor element, creates hyperlinks. Links are fundamental to web navigation and connect individual documents into the World Wide Web.

# 🗁 Basic HTML Link

Use the `<a>` element with the `href` attribute to create a hyperlink.

```html
<a href="https://example.com">Visit Example</a>
```

* `<a>` defines the hyperlink.
* `href` specifies the destination URL.
* `Visit Example` is the visible link text.

The browser typically displays links with an underline and a different text color by default.

# 🗁 Link Syntax

```html
<a href="destination">Link Text</a>
```

Common attributes:

| Attribute | Purpose |
|---|---|
| `href` | Specifies the destination URL |
| `target` | Specifies where to open the destination |
| `rel` | Defines the relationship between the current document and destination |
| `download` | Suggests downloading the linked resource |
| `hreflang` | Specifies the language of the linked resource |
| `type` | Provides a hint about the destination resource's media type |
| `referrerpolicy` | Controls referrer information sent when navigating |

# 🗁 Absolute URLs

An absolute URL contains the complete address of a resource, including its scheme and domain.

```html
<a href="https://www.example.com">
    Visit Example
</a>

<a href="https://developer.mozilla.org/en-US/docs/Web/HTML">
    Learn HTML on MDN
</a>
```

Absolute URLs are commonly used when linking to external websites.

# 🗁 Relative URLs

A relative URL specifies a destination relative to the current document or its base URL.

Example project structure:

```text
website/
├── index.html
├── about.html
├── contact.html
└── pages/
    ├── services.html
    └── pricing.html
```

**Link to a file in the same directory**

```html
<a href="about.html">About Us</a>
```

**Link to a file in a child directory**

```html
<a href="pages/services.html">Our Services</a>
```

**Link to a file in the parent directory**

```html
<a href="../index.html">Home</a>
```

**Link to a file in a sibling directory**

```html
<a href="../pages/pricing.html">Pricing</a>
```

**Link to a file in a nested directory**

```html
<a href="../../documents/guide.html">Documentation</a>
```

Relative paths depend on the location of the current document and the applicable base URL.

# 🗁 Root-Relative URLs

A root-relative URL starts with `/` and resolves from the root of the website's URL hierarchy.

```html
<a href="/">Home</a>

<a href="/about.html">About Us</a>

<a href="/pages/services.html">Services</a>

<a href="/assets/images/logo.png">Logo</a>
```

Root-relative URLs are useful when navigating between pages within the same website.

They are resolved relative to the origin's root path, not necessarily the filesystem root of the hosting server.

# 🗁 Link to an External Website

Use an absolute URL to navigate to another website.

```html
<a href="https://www.google.com">
    Google
</a>

<a href="https://github.com">
    GitHub
</a>

<a href="https://developer.mozilla.org">
    MDN Web Docs
</a>
```

For external links opening a new browsing context, use appropriate `target` and `rel` attributes.

```html
<a
    href="https://developer.mozilla.org"
    target="_blank"
    rel="noopener"
>
    Open MDN
</a>
```

Modern browsers generally provide implicit `noopener` behavior for `target="_blank"`, but explicitly declaring it communicates the intended security behavior.

# 🗁 Open a Link in a New Tab

The `target` attribute controls where a linked resource opens.

Common values:

| Value | Behavior |
|---|---|
| `_self` | Opens in the current browsing context |
| `_blank` | Opens in a new tab or window |
| `_parent` | Opens in the parent browsing context |
| `_top` | Opens in the top-level browsing context |
| Named target | Opens in a browsing context with the specified name |

Example:

```html
<a href="https://example.com" target="_blank" rel="noopener">
    Open in New Tab
</a>
```

The browser decides whether `_blank` opens a new tab or window based on its settings.

# 🗁 Link to an Email Address

Use the `mailto:` URL scheme to create an email link.

```html
<a href="mailto:info@example.com">
    Send Email
</a>
```

Clicking the link usually opens the user's configured email application.

**Email with a subject**

```html
<a href="mailto:info@example.com?subject=Website%20Inquiry">
    Contact Us
</a>
```

**Email with a subject and body**

```html
<a
    href="mailto:info@example.com?subject=Support%20Request&body=Hello%2C%20I%20need%20assistance."
>
    Request Support
</a>
```

**Email with CC and BCC**

```html
<a href="mailto:info@example.com?cc=support@example.com&bcc=admin@example.com&subject=Support">
    Email Support
</a>
```

Special characters and spaces should be URL-encoded when used in email parameters.

# 🗁 Link to a Phone Number

Use the `tel:` URL scheme to create a clickable telephone link.

```html
<a href="tel:+8801700000000">
    Call Us
</a>
```

A mobile device may open its phone application when the link is activated.

Example with a formatted phone number:

```html
<a href="tel:+8801700000000">
    +880 1700-000000
</a>
```

The displayed text can be formatted for readability while the `href` contains the appropriate telephone number.

# 🗁 Link to a Specific Section

Use an element's `id` attribute as a fragment identifier to navigate to a specific location within a document.

```html
<h1 id="introduction">Introduction</h1>

<p>Introduction content...</p>

<h2 id="features">Features</h2>

<p>Feature descriptions...</p>

<h2 id="contact">Contact</h2>

<p>Contact information...</p>
```

Create links to those sections:

```html
<a href="#introduction">Introduction</a>

<a href="#features">Features</a>

<a href="#contact">Contact</a>
```

The `#` symbol identifies a fragment in the URL.

# 🗁 Link to a Section on Another Page

A fragment identifier can also target an element on another page.

```html
<a href="about.html#company-history">
    Company History
</a>
```

The destination page must contain an element with the matching ID.

```html
<h2 id="company-history">Company History</h2>

<p>Our company history...</p>
```

The browser navigates to the specified page and then attempts to scroll to the matching fragment.

# 🗁 Navigation Menu

Links are commonly used inside navigation elements to create website menus.

```html
<nav aria-label="Main navigation">
    <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/about.html">About</a></li>
        <li><a href="/services.html">Services</a></li>
        <li><a href="/contact.html">Contact</a></li>
    </ul>
</nav>
```

A basic CSS implementation:

```css
nav ul {
    display: flex;
    gap: 1.5rem;
    padding: 0;
    margin: 0;
    list-style: none;
}

nav a {
    color: #2563eb;
    text-decoration: none;
}

nav a:hover {
    text-decoration: underline;
}
```

Use `<nav>` for major navigation sections and provide an accessible label when a page contains multiple navigation landmarks.

# 🗁 Download Links

The `download` attribute indicates that the browser should download the linked resource rather than navigate to it.

```html
<a href="files/guide.pdf" download>
    Download Guide
</a>
```

Specify a suggested filename:

```html
<a href="files/document.pdf" download="html-guide.pdf">
    Download HTML Guide
</a>
```

The browser may choose whether to honor the download request. The attribute generally works for same-origin URLs and certain `blob:` or `data:` URLs.

For cross-origin downloads, the server's response headers and browser behavior also matter.

# 🗁 Link to a PDF File

A PDF can be linked like any other resource.

```html
<a href="documents/user-manual.pdf">
    Read User Manual
</a>
```

To suggest downloading the PDF:

```html
<a href="documents/user-manual.pdf" download>
    Download User Manual
</a>
```

The browser may display the PDF directly or download it depending on browser configuration and server response headers.

# 🗁 Link to Other File Types

Links can point to many types of resources.

```html
<a href="documents/report.pdf">PDF Report</a>

<a href="files/archive.zip">ZIP Archive</a>

<a href="images/photo.jpg">View Image</a>

<a href="videos/tutorial.mp4">Watch Video</a>

<a href="files/data.csv">Download CSV</a>
```

The destination server and browser determine how each resource is handled.

# 🗁 Link with an Image

An image can be placed inside an anchor element to make it clickable.

```html
<a href="https://example.com">
    <img
        src="images/logo.png"
        alt="Visit Example website"
        width="180"
    >
</a>
```

The image becomes the link's content.

Provide meaningful alternative text describing the link's purpose or destination.

If the image is purely decorative and the link has another accessible name, an empty `alt` attribute may be appropriate.

# 🗁 Link with an Icon

An icon can be used as a link's visible content.

```html
<a href="https://github.com" aria-label="Visit GitHub">
    <img src="icons/github.svg" alt="">
</a>
```

When using inline SVG:

```html
<a href="https://github.com" aria-label="Visit GitHub">
    <svg
        xmlns="http://www.w3.org/2000/svg"
        width="24"
        height="24"
        viewBox="0 0 24 24"
        aria-hidden="true"
    >
        <circle cx="12" cy="12" r="10" fill="currentColor"/>
    </svg>
</a>
```

An icon-only link needs an accessible name. Use visible text, `aria-label`, or another suitable accessible naming method.

# 🗁 Link with Multiple Attributes

A link can combine several attributes.

```html
<a
    href="https://example.com/documentation"
    target="_blank"
    rel="noopener"
    hreflang="en"
    type="text/html"
    title="Open the documentation"
>
    Documentation
</a>
```

The `title` attribute provides advisory information, but it should not replace meaningful link text or an accessible name.

# 🗁 Link Relationship with rel

The `rel` attribute describes the relationship between the current document and the linked resource.

Common values:

| Value | Purpose |
|---|---|
| `noopener` | Prevents the opened page from accessing the originating page through `window.opener` |
| `noreferrer` | Prevents sending referrer information and also implies `noopener` |
| `nofollow` | Indicates that search engines should not follow the link for ranking purposes |
| `sponsored` | Identifies links associated with advertisements or sponsorships |
| `ugc` | Identifies links in user-generated content |
| `external` | Indicates that the linked resource is external |
| `help` | Indicates a help resource |
| `license` | Links to licensing information |
| `next` | Indicates the next document in a sequence |
| `prev` | Indicates the previous document in a sequence |
| `author` | Identifies information about the author |

Example:

```html
<a
    href="https://example.com"
    target="_blank"
    rel="noopener noreferrer"
>
    External Resource
</a>
```

For sponsored content:

```html
<a
    href="https://example.com/product"
    rel="sponsored"
>
    Sponsored Product
</a>
```

For user-generated links:

```html
<a
    href="https://example.com"
    rel="ugc nofollow"
>
    Community Resource
</a>
```

Use relationship values according to the actual purpose of the link.

# 🗁 Link Security Considerations

Opening an external page in a new browsing context can create security and privacy concerns.

**Use noopener**

```html
<a
    href="https://external.example"
    target="_blank"
    rel="noopener"
>
    External Website
</a>
```

This prevents the opened page from accessing the originating page through `window.opener`.

**Use noreferrer**

```html
<a
    href="https://external.example"
    target="_blank"
    rel="noreferrer"
>
    External Website
</a>
```

This prevents the browser from sending the referring page URL through the HTTP `Referer` header and also implies `noopener`.

**Avoid javascript: URLs for navigation**

Avoid using JavaScript URLs as substitutes for ordinary links.

```html
<!-- Avoid -->
<a href="javascript:void(0)">Click Here</a>
```

For an action that changes application state, use a `<button>` and JavaScript.

```html
<button type="button" onclick="showMessage()">
    Show Message
</button>

<script>
    function showMessage() {
        alert("Hello World");
    }
</script>
```

Use anchors for navigation and buttons for actions.

# 🗁 Accessible Link Text

Link text should describe the destination or purpose.

Avoid vague link labels:

```html
<!-- Avoid -->
<a href="/documentation">Click here</a>

<a href="/download">Read more</a>
```

Prefer descriptive labels:

```html
<a href="/documentation">
    Read the HTML documentation
</a>

<a href="/download">
    Download the installation guide
</a>
```

Good link text:

* Describes the destination.
* Makes sense when read independently.
* Avoids unnecessary repetition.
* Clearly distinguishes links pointing to different resources.

# 🗁 Keyboard Accessibility

Links are interactive elements and should be usable with a keyboard.

Browsers normally allow users to:

* Press `Tab` to move focus to links.
* Press `Shift + Tab` to move backward.
* Press `Enter` to activate a focused link.

Do not remove visible focus indicators without providing an accessible replacement.

```css
a:focus-visible {
    outline: 3px solid #2563eb;
    outline-offset: 3px;
}
```

Use meaningful link text and preserve native keyboard interaction.

# 🗁 Styling Links with CSS

CSS provides pseudo-classes for styling different link states.

```css
a:link {
    color: #2563eb;
}

a:visited {
    color: #7c3aed;
}

a:hover {
    color: #1d4ed8;
    text-decoration: underline;
}

a:active {
    color: #dc2626;
}

a:focus-visible {
    outline: 2px solid #2563eb;
    outline-offset: 3px;
}
```

| Pseudo-class | Meaning |
|---|---|
| `:link` | An unvisited link |
| `:visited` | A visited link |
| `:hover` | Pointer is over the link |
| `:active` | Link is being activated |
| `:focus` | Link has keyboard or programmatic focus |
| `:focus-visible` | Focus indicator should be visibly presented |

Use sufficient color contrast and do not communicate link states through color alone.

# 🗁 Remove Default Link Underline

The `text-decoration` property controls link underlining.

```css
a {
    text-decoration: none;
}
```

Add an underline on hover and focus:

```css
a {
    text-decoration: none;
}

a:hover,
a:focus-visible {
    text-decoration: underline;
}
```

Keep links visually distinguishable from ordinary text.

# 🗁 Button-Like Links

A link can be styled to look like a button while preserving its navigation behavior.

```html
<a class="button-link" href="/signup.html">
    Create Account
</a>
```

```css
.button-link {
    display: inline-block;
    padding: 0.75rem 1.25rem;
    color: white;
    background: #2563eb;
    border-radius: 0.5rem;
    text-decoration: none;
}

.button-link:hover {
    background: #1d4ed8;
}

.button-link:focus-visible {
    outline: 3px solid #93c5fd;
    outline-offset: 3px;
}
```

Use an anchor for navigation, even when it looks like a button. Use an actual `<button>` for actions.

# 🗁 URL Structure

A URL identifies a resource and may contain several components.

Example:

```text
https://www.example.com:443/products/item.html?color=blue#details
```

Its components:

| Component | Example | Meaning |
|---|---|---|
| Scheme | `https` | Communication protocol |
| Host | `www.example.com` | Domain name |
| Port | `443` | Network port |
| Path | `/products/item.html` | Resource location |
| Query | `?color=blue` | Additional parameters |
| Fragment | `#details` | Resource section identifier |

Not every URL contains every component.

# 🗁 URL Encoding

URLs cannot contain every character directly in every context. Special characters may need percent-encoding.

Examples:

| Character | Encoded form |
|---|---|
| Space | `%20` |
| `#` | `%23` |
| `&` | `%26` |
| `?` | `%3F` |
| `%` | `%25` |

Example:

```html
<a href="search.html?q=HTML%20tutorial">
    Search HTML Tutorial
</a>
```

When constructing URLs dynamically with JavaScript, use URL-related APIs such as `URL` and `URLSearchParams` instead of manually concatenating unescaped query values.

# 🗁 Base URL

The `<base>` element defines a base URL for resolving relative URLs in a document.

It belongs inside the `<head>` element.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <base href="https://example.com/resources/">
</head>
<body>
    <a href="guide.html">Guide</a>

    <img src="images/logo.png" alt="Example logo">
</body>
</html>
```

The relative destinations resolve as:

```text
https://example.com/resources/guide.html
https://example.com/resources/images/logo.png
```

Important considerations:

* A document should have only one `<base>` element.
* The `<base>` element affects relative URLs throughout the document.
* It can also define the default target for links and forms.
* An absolute URL is not resolved relative to the base URL.
* Place it early in the `<head>` to make URL resolution predictable.

# 🗁 Navigation Flow

A website commonly connects pages through navigation links.

```mermaid
flowchart TD
    A["Home Page"] --> B["About Page"]
    A --> C["Services Page"]
    A --> D["Contact Page"]

    C --> E["Web Development"]
    C --> F["Consulting"]

    B --> A
    D --> A
```

A browser processes a link activation by navigating to the destination URL, subject to browser behavior, security policies, and the destination response.

# 🗁 Complete Navigation Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>HTML Links Example</title>

    <style>
        body {
            max-width: 900px;
            margin: 2rem auto;
            padding: 0 1rem;
            font-family: Arial, sans-serif;
            line-height: 1.6;
        }

        nav ul {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
            padding: 0;
            list-style: none;
        }

        a {
            color: #2563eb;
        }

        a:hover {
            color: #1d4ed8;
        }

        a:focus-visible {
            outline: 3px solid #93c5fd;
            outline-offset: 3px;
        }

        section {
            margin-block: 3rem;
        }

        .button-link {
            display: inline-block;
            padding: 0.75rem 1.25rem;
            color: white;
            background: #2563eb;
            border-radius: 0.5rem;
            text-decoration: none;
        }
    </style>
</head>
<body>
    <header>
        <h1>My Website</h1>

        <nav aria-label="Main navigation">
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section id="home">
            <h2>Home</h2>

            <p>Welcome to my website.</p>

            <a
                href="https://developer.mozilla.org/en-US/docs/Web/HTML"
                target="_blank"
                rel="noopener"
            >
                Learn HTML on MDN
            </a>
        </section>

        <section id="about">
            <h2>About</h2>

            <p>Learn more about our organization.</p>

            <a href="about.html">Read About Us</a>
        </section>

        <section id="services">
            <h2>Services</h2>

            <p>Explore our available services.</p>

            <a href="services.html">View Services</a>
        </section>

        <section id="contact">
            <h2>Contact</h2>

            <p>Get in touch with our team.</p>

            <p>
                Email:
                <a href="mailto:info@example.com">
                    info@example.com
                </a>
            </p>

            <p>
                Phone:
                <a href="tel:+8801700000000">
                    +880 1700-000000
                </a>
            </p>

            <a class="button-link" href="contact.html">
                Contact Us
            </a>
        </section>
    </main>

    <footer>
        <p>
            <a href="#home">Back to Top</a>
        </p>
    </footer>
</body>
</html>
```

# 🗁 Common Mistakes

**Using `href` incorrectly**

Incorrect:

```html
<a>Visit Website</a>
```

Correct:

```html
<a href="https://example.com">Visit Website</a>
```

An anchor without `href` does not create a normal hyperlink.

**Using a button for navigation**

Incorrect:

```html
<button onclick="location.href='/about.html'">
    About
</button>
```

Correct:

```html
<a href="/about.html">About</a>
```

Use an anchor for navigation and a button for actions.

**Using an anchor for an action**

Incorrect:

```html
<a href="#" onclick="saveData()">Save</a>
```

Correct:

```html
<button type="button" onclick="saveData()">
    Save
</button>
```

**Forgetting the fragment identifier**

Incorrect:

```html
<a href="contact">Contact</a>
```

Correct when targeting an element ID:

```html
<a href="#contact">Contact</a>

<section id="contact">
    <h2>Contact</h2>
</section>
```

**Using duplicate IDs**

Incorrect:

```html
<h2 id="services">Services</h2>

<h2 id="services">More Services</h2>
```

Correct:

```html
<h2 id="services">Services</h2>

<h2 id="additional-services">More Services</h2>
```

IDs should be unique within a document.

**Using vague link text**

Avoid labels such as `Click here` and `Read more` when more descriptive text is possible.

**Opening every link in a new tab**

Do not use `target="_blank"` without a genuine user-experience reason. Unexpected new tabs can disrupt navigation.

**Using `href="#"` as a placeholder**

An empty fragment can move the page to its top and create misleading navigation behavior. Use a real destination or a button for actions.

# 🗁 Best Practices

* Use `<a>` for navigation and `<button>` for actions.
* Write descriptive link text.
* Prefer meaningful relative URLs for internal resources when appropriate.
* Use absolute URLs for external websites.
* Use fragment identifiers to link to document sections.
* Ensure fragment IDs are unique.
* Use `target="_blank"` only when opening a new browsing context is useful.
* Apply `rel="noopener"` when explicitly opening external links in a new browsing context.
* Use `rel="noreferrer"` when the referrer should not be shared.
* Provide accessible names for image-only and icon-only links.
* Preserve visible keyboard focus indicators.
* Ensure link colors have sufficient contrast.
* Do not use color as the only indicator of a link.
* Avoid JavaScript URLs for navigation.
* Use the `download` attribute only when a download is intended.
* Test internal links after moving or renaming files.
* Check external destinations for broken or outdated URLs.
* Avoid unnecessary use of the `<base>` element because it changes relative URL resolution across the document.

# 🗁 Quick Reference

| Requirement | Example |
|---|---|
| Basic link | `<a href="/about.html">About</a>` |
| External link | `<a href="https://example.com">Example</a>` |
| New tab | `<a href="https://example.com" target="_blank" rel="noopener">Example</a>` |
| Same-page section | `<a href="#contact">Contact</a>` |
| Another page section | `<a href="about.html#history">History</a>` |
| Email link | `<a href="mailto:info@example.com">Email</a>` |
| Email with subject | `<a href="mailto:info@example.com?subject=Hello">Email</a>` |
| Telephone link | `<a href="tel:+8801700000000">Call</a>` |
| Download link | `<a href="guide.pdf" download>Download</a>` |
| Suggested filename | `<a href="guide.pdf" download="html-guide.pdf">Download</a>` |
| Image link | `<a href="/"><img src="logo.png" alt="Home"></a>` |
| Accessible icon link | `<a href="/" aria-label="Home">...</a>` |
| External relationship | `<a href="https://example.com" rel="external">Example</a>` |
| Sponsored link | `<a href="https://example.com" rel="sponsored">Product</a>` |
| Root-relative link | `<a href="/services.html">Services</a>` |
| Parent directory | `<a href="../index.html">Home</a>` |
| Base URL | `<base href="https://example.com/">` |

# 🗁 Official Documentation

* [MDN Anchor Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a)
* [MDN URL Structure](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL)
* [MDN URL API](https://developer.mozilla.org/en-US/docs/Web/API/URL)
* [MDN Link Types and rel Attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel)
* [MDN Base Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/base)
* [WHATWG HTML Living Standard](https://html.spec.whatwg.org/)
