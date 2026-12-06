# Common HTML Tasks

HTML is the foundation of web page structure. In everyday development, you frequently use HTML to create links, display images, organize content, build forms, embed media, and structure complete pages.

This document provides practical solutions to common HTML development tasks with reusable examples.

# 🗁 Create a Basic HTML Page

Start with a valid HTML5 document structure.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>My Website</title>
  <meta name="description" content="A simple HTML webpage.">
</head>
<body>
  <header>
    <h1>My Website</h1>
  </header>

  <main>
    <p>Welcome to my website.</p>
  </main>

  <footer>
    <p>Copyright 2026 My Website</p>
  </footer>
</body>
</html>
```

# 🗁 Add a Heading and Paragraph

Use heading elements to organize content and paragraph elements for normal text.

```html
<h1>HTML Fundamentals</h1>

<h2>Introduction</h2>

<p>
  HTML defines the structure and meaning of web content.
</p>

<h3>Why Learn HTML?</h3>

<p>
  HTML is essential for building websites and web applications.
</p>
```

Use headings according to document hierarchy rather than selecting them only for their visual size.

# 🗁 Add a Link

Use the `<a>` element to create hyperlinks.

```html
<a href="https://developer.mozilla.org/">
  Visit MDN Web Docs
</a>
```

Open a link in a new tab:

```html
<a
  href="https://developer.mozilla.org/"
  target="_blank"
  rel="noopener"
>
  Open MDN
</a>
```

Link to another page in the same website:

```html
<a href="/about.html">About Us</a>
```

Link to a section on the current page:

```html
<a href="#contact">Contact Section</a>

<section id="contact">
  <h2>Contact</h2>
  <p>Contact information goes here.</p>
</section>
```

Link to an email address:

```html
<a href="mailto:hello@example.com">
  Send Email
</a>
```

Link to a telephone number:

```html
<a href="tel:+8801234567890">
  Call Us
</a>
```

# 🗁 Display an Image

Use the `<img>` element to display an image.

```html
<img
  src="/images/profile.jpg"
  alt="A developer working at a desk"
  width="400"
  height="300"
>
```

For responsive images, use CSS:

```html
<style>
  .responsive-image {
    max-width: 100%;
    height: auto;
    display: block;
  }
</style>

<img
  class="responsive-image"
  src="/images/banner.jpg"
  alt="Website banner"
  width="1200"
  height="600"
>
```

Use meaningful alternative text for informative images. Use an empty `alt` attribute for decorative images.

# 🗁 Create an Image Link

Wrap an image inside an anchor element to make it clickable.

```html
<a href="/gallery.html">
  <img
    src="/images/gallery-preview.jpg"
    alt="View the image gallery"
    width="300"
    height="200"
  >
</a>
```

The alternative text should communicate the purpose of the link.

# 🗁 Create an Ordered List

Use `<ol>` when the order of items matters.

```html
<h2>Development Process</h2>

<ol>
  <li>Analyze requirements</li>
  <li>Design the solution</li>
  <li>Write the code</li>
  <li>Test the application</li>
  <li>Deploy the project</li>
</ol>
```

# 🗁 Create an Unordered List

Use `<ul>` when item order is not important.

```html
<h2>Frontend Technologies</h2>

<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
  <li>TypeScript</li>
</ul>
```

# 🗁 Create a Description List

Use `<dl>`, `<dt>`, and `<dd>` to represent terms and their descriptions.

```html
<dl>
  <dt>HTML</dt>
  <dd>Defines webpage structure and meaning.</dd>

  <dt>CSS</dt>
  <dd>Controls webpage presentation and layout.</dd>

  <dt>JavaScript</dt>
  <dd>Adds behavior and interactivity.</dd>
</dl>
```

# 🗁 Create a Table

Use semantic table elements to organize tabular data.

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
      <td>Rahim</td>
      <td>IT</td>
      <td>Developer</td>
    </tr>

    <tr>
      <td>Karim</td>
      <td>Finance</td>
      <td>Accountant</td>
    </tr>
  </tbody>
</table>
```

Use CSS for presentation:

```html
<style>
  table {
    width: 100%;
    border-collapse: collapse;
  }

  th,
  td {
    border: 1px solid #ccc;
    padding: 10px;
    text-align: left;
  }

  thead {
    background-color: #f2f2f2;
  }
</style>
```

Use tables for structured data, not for general page layout.

# 🗁 Create a Form

Forms collect information from users.

```html
<form action="/register" method="post">
  <label for="name">Full Name</label>
  <input
    type="text"
    id="name"
    name="name"
    required
  >

  <label for="email">Email Address</label>
  <input
    type="email"
    id="email"
    name="email"
    required
  >

  <button type="submit">Register</button>
</form>
```

The `action` attribute identifies the submission destination, while `method` determines how form data is submitted.

# 🗁 Create Different Input Types

HTML provides specialized input types for common data.

```html
<form>
  <label for="username">Username</label>
  <input type="text" id="username" name="username">

  <label for="password">Password</label>
  <input type="password" id="password" name="password">

  <label for="email">Email</label>
  <input type="email" id="email" name="email">

  <label for="age">Age</label>
  <input type="number" id="age" name="age" min="18">

  <label for="birthday">Date of Birth</label>
  <input type="date" id="birthday" name="birthday">

  <label for="website">Website</label>
  <input type="url" id="website" name="website">

  <label for="search">Search</label>
  <input type="search" id="search" name="search">

  <label for="color">Favorite Color</label>
  <input type="color" id="color" name="color">

  <label for="resume">Upload Resume</label>
  <input type="file" id="resume" name="resume">

  <button type="submit">Submit</button>
</form>
```

# 🗁 Create Radio Buttons

Radio buttons allow users to select one option from a group.

```html
<fieldset>
  <legend>Select Your Gender</legend>

  <label>
    <input type="radio" name="gender" value="male">
    Male
  </label>

  <label>
    <input type="radio" name="gender" value="female">
    Female
  </label>

  <label>
    <input type="radio" name="gender" value="other">
    Other
  </label>
</fieldset>
```

Radio buttons belong to the same group when they share the same `name` value.

# 🗁 Create Checkboxes

Checkboxes allow users to select multiple independent options.

```html
<fieldset>
  <legend>Select Your Skills</legend>

  <label>
    <input type="checkbox" name="skills" value="html">
    HTML
  </label>

  <label>
    <input type="checkbox" name="skills" value="css">
    CSS
  </label>

  <label>
    <input type="checkbox" name="skills" value="javascript">
    JavaScript
  </label>
</fieldset>
```

# 🗁 Create a Dropdown List

Use `<select>` and `<option>` to create a dropdown.

```html
<label for="country">Select Country</label>

<select id="country" name="country">
  <option value="">Choose a country</option>
  <option value="bangladesh">Bangladesh</option>
  <option value="india">India</option>
  <option value="pakistan">Pakistan</option>
  <option value="nepal">Nepal</option>
</select>
```

Create grouped options:

```html
<label for="technology">Choose Technology</label>

<select id="technology" name="technology">
  <optgroup label="Frontend">
    <option value="html">HTML</option>
    <option value="css">CSS</option>
    <option value="javascript">JavaScript</option>
  </optgroup>

  <optgroup label="Backend">
    <option value="nodejs">Node.js</option>
    <option value="python">Python</option>
    <option value="php">PHP</option>
  </optgroup>
</select>
```

# 🗁 Create a Textarea

Use `<textarea>` for multi-line user input.

```html
<label for="message">Message</label>

<textarea
  id="message"
  name="message"
  rows="5"
  cols="40"
  placeholder="Write your message..."
></textarea>
```

# 🗁 Add Form Validation

HTML provides built-in validation attributes.

```html
<form action="/register" method="post">
  <label for="username">Username</label>

  <input
    type="text"
    id="username"
    name="username"
    minlength="3"
    maxlength="20"
    required
  >

  <label for="email">Email</label>

  <input
    type="email"
    id="email"
    name="email"
    required
  >

  <label for="password">Password</label>

  <input
    type="password"
    id="password"
    name="password"
    minlength="8"
    required
  >

  <button type="submit">Create Account</button>
</form>
```

Common validation attributes:

| Attribute | Purpose |
|---|---|
| `required` | Requires a value |
| `minlength` | Minimum text length |
| `maxlength` | Maximum text length |
| `min` | Minimum numeric or date value |
| `max` | Maximum numeric or date value |
| `step` | Permitted value increments |
| `pattern` | Regular expression constraint |
| `type` | Input type validation |

Browser validation improves usability but does not replace server-side validation.

# 🗁 Group Form Controls

Use `<fieldset>` and `<legend>` to organize related form controls.

```html
<form>
  <fieldset>
    <legend>Personal Information</legend>

    <label for="full-name">Full Name</label>
    <input
      type="text"
      id="full-name"
      name="fullName"
      required
    >

    <label for="personal-email">Email</label>
    <input
      type="email"
      id="personal-email"
      name="email"
      required
    >
  </fieldset>

  <fieldset>
    <legend>Preferences</legend>

    <label>
      <input type="checkbox" name="newsletter" value="yes">
      Receive newsletter
    </label>
  </fieldset>

  <button type="submit">Save</button>
</form>
```

# 🗁 Add Audio

Use the `<audio>` element to embed audio content.

```html
<audio controls>
  <source src="/media/audio.mp3" type="audio/mpeg">
  <source src="/media/audio.ogg" type="audio/ogg">

  Your browser does not support HTML audio.
</audio>
```

Useful attributes:

| Attribute | Purpose |
|---|---|
| `controls` | Displays playback controls |
| `autoplay` | Requests automatic playback |
| `loop` | Repeats playback |
| `muted` | Starts muted |
| `preload` | Provides a loading hint |

Example:

```html
<audio controls preload="metadata">
  <source src="/media/podcast.mp3" type="audio/mpeg">
</audio>
```

# 🗁 Add Video

Use the `<video>` element to embed video content.

```html
<video controls width="640" height="360">
  <source src="/media/tutorial.mp4" type="video/mp4">
  <source src="/media/tutorial.webm" type="video/webm">

  Your browser does not support HTML video.
</video>
```

Enable captions with a WebVTT track:

```html
<video controls width="640">
  <source src="/media/tutorial.mp4" type="video/mp4">

  <track
    src="/media/captions-en.vtt"
    kind="captions"
    srclang="en"
    label="English"
    default
  >
</video>
```

Provide captions for spoken content to improve accessibility.

# 🗁 Embed an External Webpage

Use `<iframe>` to embed another webpage or supported external content.

```html
<iframe
  src="https://example.com"
  title="Example Website"
  width="800"
  height="450"
  loading="lazy"
></iframe>
```

Important considerations:

* Always provide a descriptive `title`.
* Use `loading="lazy"` when appropriate.
* Embed only trusted content.
* Configure appropriate security restrictions.
* The embedded website may prevent framing through its security policies.

Use `sandbox` to restrict iframe capabilities when suitable:

```html
<iframe
  src="https://example.com"
  title="Restricted Embedded Content"
  sandbox
  width="600"
  height="400"
></iframe>
```

Add only the sandbox permissions required by the embedded application.

# 🗁 Embed a YouTube Video

YouTube provides an embed URL for displaying videos through an iframe.

```html
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="YouTube video player"
  loading="lazy"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  referrerpolicy="strict-origin-when-cross-origin"
  allowfullscreen
></iframe>
```

Replace `VIDEO_ID` with the actual video identifier.

# 🗁 Add a Download Link

Use the `download` attribute to suggest downloading a linked resource.

```html
<a href="/files/document.pdf" download>
  Download PDF
</a>
```

Specify a suggested filename:

```html
<a
  href="/files/report.pdf"
  download="annual-report.pdf"
>
  Download Annual Report
</a>
```

The browser's behavior depends on the resource origin, response headers, and supported download policies.

# 🗁 Open a Link in a New Tab

Use `target="_blank"` to request a new browsing context.

```html
<a
  href="https://example.com"
  target="_blank"
  rel="noopener noreferrer"
>
  Visit Example
</a>
```

`noopener` prevents the opened page from receiving access to the originating page through `window.opener`.

`noreferrer` also suppresses the referrer information.

# 🗁 Add an Email Link

Use the `mailto:` URL scheme.

```html
<a href="mailto:support@example.com">
  Contact Support
</a>
```

Add a subject and body:

```html
<a
  href="mailto:support@example.com?subject=Technical%20Support&body=I%20need%20assistance."
>
  Send Support Email
</a>
```

URL-encode spaces and special characters in email parameters.

# 🗁 Add a Telephone Link

Use the `tel:` URL scheme.

```html
<a href="tel:+8801234567890">
  Call Support
</a>
```

This allows compatible devices to open their calling application.

# 🗁 Create a Button

Use the `<button>` element for interactive actions.

```html
<button type="button">
  Click Me
</button>
```

Create a form submission button:

```html
<button type="submit">
  Submit Form
</button>
```

Create a form reset button:

```html
<button type="reset">
  Reset Form
</button>
```

Always specify the appropriate button type inside forms. A button without an explicit type may behave as a submit button.

# 🗁 Create a Navigation Menu

Use `<nav>` with anchor elements to create navigation.

```html
<header>
  <nav aria-label="Main navigation">
    <ul>
      <li><a href="/">Home</a></li>
      <li><a href="/about.html">About</a></li>
      <li><a href="/services.html">Services</a></li>
      <li><a href="/contact.html">Contact</a></li>
    </ul>
  </nav>
</header>
```

Use CSS to arrange the links horizontally:

```html
<style>
  nav ul {
    display: flex;
    gap: 20px;
    list-style: none;
    padding: 0;
    margin: 0;
  }

  nav a {
    text-decoration: none;
    color: #333;
  }
</style>
```

# 🗁 Create a Semantic Page Layout

Use semantic elements to divide a webpage into meaningful regions.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Semantic Website Layout</title>
</head>
<body>
  <header>
    <h1>Developer Notes</h1>

    <nav aria-label="Main navigation">
      <a href="/">Home</a>
      <a href="/tutorials.html">Tutorials</a>
      <a href="/about.html">About</a>
    </nav>
  </header>

  <main>
    <section>
      <h2>Latest Tutorials</h2>

      <article>
        <h3>Learn HTML</h3>
        <p>Understand the fundamentals of HTML.</p>
      </article>

      <article>
        <h3>Learn CSS</h3>
        <p>Learn how to style webpages.</p>
      </article>
    </section>

    <aside>
      <h2>Related Topics</h2>
      <p>Explore more development resources.</p>
    </aside>
  </main>

  <footer>
    <p>Copyright 2026 Developer Notes.</p>
  </footer>
</body>
</html>
```

# 🗁 Add a Figure and Caption

Use `<figure>` and `<figcaption>` to associate media with a caption.

```html
<figure>
  <img
    src="/images/web-development.jpg"
    alt="A computer displaying source code"
    width="600"
    height="400"
  >

  <figcaption>
    A developer working on a web application.
  </figcaption>
</figure>
```

# 🗁 Display a Date and Time

Use `<time>` with the `datetime` attribute to provide a machine-readable date or time.

```html
<p>
  Published on
  <time datetime="2026-12-05">December 5, 2026</time>.
</p>
```

Machine-readable date and time:

```html
<time datetime="2026-12-05T09:30:00+06:00">
  December 5, 2026 at 9:30 AM
</time>
```

# 🗁 Display Abbreviations

Use `<abbr>` to represent abbreviations and provide their expanded meaning.

```html
<p>
  <abbr title="HyperText Markup Language">HTML</abbr>
  is used to structure webpages.
</p>
```

# 🗁 Display Code Examples

Use `<code>` for inline code and `<pre>` for preformatted code blocks.

```html
<p>
  Use the <code>console.log()</code> function to display output.
</p>

<pre><code>
function greet() {
  console.log("Hello, World!");
}
</code></pre>
```

# 🗁 Create Expandable Content

Use `<details>` and `<summary>` to create native expandable content.

```html
<details>
  <summary>What is HTML?</summary>

  <p>
    HTML is the standard markup language for structuring web content.
  </p>
</details>
```

Set the `open` attribute to show the content initially:

```html
<details open>
  <summary>Installation Instructions</summary>

  <p>Follow the installation steps to configure your environment.</p>
</details>
```

# 🗁 Create a Dialog

Use the `<dialog>` element to represent a dialog box.

```html
<dialog id="information-dialog">
  <h2>Information</h2>

  <p>This is a dialog window.</p>

  <form method="dialog">
    <button type="submit">Close</button>
  </form>
</dialog>
```

Open it using JavaScript:

```html
<button id="open-dialog" type="button">
  Open Dialog
</button>

<dialog id="information-dialog">
  <h2>Information</h2>
  <p>This is a dialog window.</p>

  <button id="close-dialog" type="button">
    Close
  </button>
</dialog>

<script>
  const dialog = document.querySelector("#information-dialog");

  document.querySelector("#open-dialog").addEventListener("click", () => {
    dialog.showModal();
  });

  document.querySelector("#close-dialog").addEventListener("click", () => {
    dialog.close();
  });
</script>
```

# 🗁 Create a Responsive Image with Picture

Use `<picture>` to provide alternative image sources based on supported formats or media conditions.

```html
<picture>
  <source
    media="(max-width: 600px)"
    srcset="/images/banner-mobile.jpg"
  >

  <source
    type="image/avif"
    srcset="/images/banner.avif"
  >

  <source
    type="image/webp"
    srcset="/images/banner.webp"
  >

  <img
    src="/images/banner.jpg"
    alt="A responsive website banner"
    width="1200"
    height="600"
  >
</picture>
```

The browser selects a suitable source and falls back to the `<img>` element when necessary.

# 🗁 Add a Favicon

Add a favicon reference inside `<head>`.

```html
<link rel="icon" href="/favicon.ico">
```

You can also use an SVG favicon:

```html
<link
  rel="icon"
  type="image/svg+xml"
  href="/favicon.svg"
>
```

# 🗁 Add External CSS

Use `<link>` to connect an external stylesheet.

```html
<head>
  <link rel="stylesheet" href="/css/style.css">
</head>
```

External CSS keeps presentation separate from document structure.

# 🗁 Add Internal CSS

Use the `<style>` element inside `<head>`.

```html
<head>
  <style>
    body {
      font-family: Arial, sans-serif;
    }

    h1 {
      color: #2563eb;
    }
  </style>
</head>
```

Use external stylesheets for reusable styles across multiple pages.

# 🗁 Add JavaScript

Use the `<script>` element to include JavaScript.

External script:

```html
<script src="/js/app.js" defer></script>
```

Inline script:

```html
<script>
  console.log("HTML and JavaScript are connected.");
</script>
```

The `defer` attribute allows an external classic script to execute after HTML parsing, before the `DOMContentLoaded` event.

For JavaScript modules:

```html
<script type="module" src="/js/app.js"></script>
```

Module scripts are deferred by default.

# 🗁 Add a Data Attribute

Use `data-*` attributes to associate custom data with HTML elements.

```html
<button
  type="button"
  data-user-id="101"
  data-role="admin"
>
  View User
</button>
```

JavaScript can access these values through `dataset`.

```html
<script>
  const button = document.querySelector("button");

  console.log(button.dataset.userId);
  console.log(button.dataset.role);
</script>
```

The `data-*` attributes are useful for storing element-associated data, but they should not be used to store sensitive information.

# 🗁 Add an ID and Class

Use `id` to identify a unique element and `class` to group elements for styling or scripting.

```html
<header id="site-header" class="header">
  <h1 class="site-title">Developer Notes</h1>
</header>

<main class="content">
  <p class="description">Learn modern web development.</p>
  <p class="description">Build practical projects.</p>
</main>
```

CSS example:

```css
#site-header {
  background-color: #1f2937;
}

.description {
  color: #555;
}
```

JavaScript example:

```javascript
const header = document.getElementById("site-header");
const descriptions = document.querySelectorAll(".description");
```

# 🗁 Add an HTML Comment

Use comments to document markup or temporarily explain code.

```html
<!-- Main website navigation -->
<nav>
  <a href="/">Home</a>
  <a href="/about.html">About</a>
</nav>
```

Comments are visible in the page source. Never place passwords, API secrets, or confidential information inside HTML comments.

# 🗁 Set a Default Link Target

Use the `<base>` element to configure the default target for links.

```html
<head>
  <base target="_blank">
</head>
```

This affects links without an explicit `target` attribute. Use it carefully because it changes navigation behavior across the document.

# 🗁 Create a File Upload Form

Use `enctype="multipart/form-data"` when submitting files through a form.

```html
<form
  action="/upload"
  method="post"
  enctype="multipart/form-data"
>
  <label for="profile-image">Choose Profile Image</label>

  <input
    type="file"
    id="profile-image"
    name="profileImage"
    accept="image/png, image/jpeg, image/webp"
    required
  >

  <button type="submit">Upload</button>
</form>
```

The server must validate the uploaded file's actual content, size, and permitted type. The `accept` attribute is only a client-side selection hint.

# 🗁 Create a Search Form

Use a form with a search input.

```html
<form action="/search" method="get" role="search">
  <label for="site-search">Search this website</label>

  <input
    type="search"
    id="site-search"
    name="q"
    placeholder="Enter search terms"
    required
  >

  <button type="submit">Search</button>
</form>
```

The browser submits the search term as a query parameter, such as `/search?q=html`.

# 🗁 Create a Contact Form

A contact form combines text inputs, email inputs, and a message area.

```html
<form action="/contact" method="post">
  <label for="contact-name">Name</label>
  <input
    type="text"
    id="contact-name"
    name="name"
    autocomplete="name"
    required
  >

  <label for="contact-email">Email</label>
  <input
    type="email"
    id="contact-email"
    name="email"
    autocomplete="email"
    required
  >

  <label for="contact-subject">Subject</label>
  <input
    type="text"
    id="contact-subject"
    name="subject"
    required
  >

  <label for="contact-message">Message</label>
  <textarea
    id="contact-message"
    name="message"
    rows="6"
    required
  ></textarea>

  <button type="submit">Send Message</button>
</form>
```

The backend must process the submission, validate the data, and handle spam protection.

# 🗁 Create a Complete HTML Starter Template

This template combines common HTML elements into a reusable starting point for small projects.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <meta
    name="viewport"
    content="width=device-width, initial-scale=1.0"
  >

  <meta
    name="description"
    content="A practical starter template for modern HTML projects."
  >

  <title>HTML Starter Template</title>

  <link rel="icon" href="/favicon.ico">
  <link rel="stylesheet" href="/css/style.css">

  <script src="/js/app.js" defer></script>
</head>
<body>
  <header class="site-header">
    <a href="/" class="logo">My Website</a>

    <nav aria-label="Main navigation">
      <a href="/">Home</a>
      <a href="/about.html">About</a>
      <a href="/contact.html">Contact</a>
    </nav>
  </header>

  <main>
    <section aria-labelledby="welcome-heading">
      <h1 id="welcome-heading">Welcome to My Website</h1>

      <p>
        This is a reusable HTML starter template.
      </p>

      <a href="/about.html">Learn More</a>
    </section>

    <section aria-labelledby="features-heading">
      <h2 id="features-heading">Features</h2>

      <ul>
        <li>Semantic HTML structure</li>
        <li>Responsive viewport configuration</li>
        <li>External CSS and JavaScript</li>
        <li>Accessible navigation</li>
      </ul>
    </section>

    <section aria-labelledby="contact-heading">
      <h2 id="contact-heading">Contact Us</h2>

      <form action="/contact" method="post">
        <label for="email">Email Address</label>

        <input
          type="email"
          id="email"
          name="email"
          required
        >

        <button type="submit">Send</button>
      </form>
    </section>
  </main>

  <footer class="site-footer">
    <p>Copyright 2026 My Website.</p>
  </footer>
</body>
</html>
```

# 🗁 Common HTML Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Image does not display | Incorrect `src` path | Verify the image location and filename |
| Link does not work | Incorrect `href` | Check the URL and relative path |
| CSS does not load | Incorrect stylesheet path | Verify the `<link>` reference |
| JavaScript does not execute | Script error or incorrect path | Check the browser console |
| Form does not submit | Missing or incorrect form configuration | Verify `action`, `method`, and button type |
| Form data is missing | Missing `name` attribute | Add a `name` to successful controls |
| Page looks incorrect on mobile | Missing viewport configuration | Add the viewport meta tag |
| Special characters appear incorrectly | Incorrect encoding | Declare UTF-8 |
| Embedded content is blocked | External framing restrictions | Check the provider's embedding policy |
| HTML elements behave unexpectedly | Invalid nesting or malformed markup | Validate the HTML document |
| Anchor navigation does not work | Missing or mismatched `id` | Match the fragment with an element ID |
| Uploaded files are missing | Incorrect form encoding | Use `multipart/form-data` |

# 🗁 Debug HTML in the Browser

Modern browsers include developer tools for inspecting HTML documents.

Common inspection tasks:

* Inspect the DOM tree.
* Examine element attributes.
* Check computed styles.
* Find missing or incorrect resources.
* Monitor network requests.
* Inspect form behavior.
* Review JavaScript errors.
* Test responsive layouts.
* Examine accessibility information.

Typical browser shortcuts:

| Browser | Open Developer Tools |
|---|---|
| Chrome | `F12` or `Ctrl + Shift + I` |
| Edge | `F12` or `Ctrl + Shift + I` |
| Firefox | `F12` or `Ctrl + Shift + I` |
| Safari | Enable Develop menu, then use Web Inspector |

# 🗁 Validate HTML

HTML validation helps identify markup errors and standards violations.

Recommended tools:

* [Nu HTML Checker](https://validator.w3.org/nu/)
* [W3C Markup Validation Service](https://validator.w3.org/)
* Browser Developer Tools.
* HTML-aware code editor extensions.

Validation helps identify:

* Missing required attributes.
* Invalid element nesting.
* Duplicate IDs.
* Incorrect attribute usage.
* Deprecated or obsolete markup.
* Structural errors.

A validator can identify many markup problems, but it cannot guarantee that a webpage is accessible, secure, or functionally correct.

# 🗁 HTML Development Workflow

A typical HTML development workflow follows this sequence:

```mermaid
flowchart TD
    A[Define Page Requirements] --> B[Create HTML Document]
    B --> C[Build Semantic Structure]
    C --> D[Add Content and Media]
    D --> E[Create Forms and Navigation]
    E --> F[Connect CSS and JavaScript]
    F --> G[Validate HTML]
    G --> H[Test in Browser]
    H --> I{Problems Found?}
    I -->|Yes| J[Debug and Correct]
    J --> G
    I -->|No| K[Review Accessibility and Responsiveness]
    K --> L[Deploy Website]
```

# 🗁 Best Practices

* Use a valid HTML5 document structure.
* Write semantic and meaningful markup.
* Maintain a consistent indentation style.
* Use descriptive IDs and class names.
* Provide appropriate alternative text for images.
* Associate labels with form controls.
* Use native HTML elements whenever possible.
* Keep heading hierarchy logical.
* Use tables only for tabular data.
* Include captions for audio and video where appropriate.
* Validate user input on both client and server.
* Keep sensitive information out of HTML source.
* Load JavaScript without unnecessarily blocking HTML parsing.
* Optimize images and other media.
* Test pages with keyboard navigation and assistive technologies.
* Validate markup before deployment.

# 🗁 Quick Reference

| Task | HTML Element or Attribute |
|---|---|
| Page structure | `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>` |
| Page title | `<title>` |
| Heading | `<h1>` to `<h6>` |
| Paragraph | `<p>` |
| Hyperlink | `<a>` |
| Image | `<img>` |
| Ordered list | `<ol>` |
| Unordered list | `<ul>` |
| Description list | `<dl>` |
| Table | `<table>` |
| Form | `<form>` |
| Text input | `<input type="text">` |
| Email input | `<input type="email">` |
| Radio button | `<input type="radio">` |
| Checkbox | `<input type="checkbox">` |
| Dropdown | `<select>` |
| Multi-line input | `<textarea>` |
| Button | `<button>` |
| Audio | `<audio>` |
| Video | `<video>` |
| External webpage | `<iframe>` |
| Navigation | `<nav>` |
| Main content | `<main>` |
| Article | `<article>` |
| Section | `<section>` |
| Expandable content | `<details>` |
| Dialog | `<dialog>` |
| Figure | `<figure>` |
| Caption | `<figcaption>` |
| Time | `<time>` |
| Code | `<code>` |
| Preformatted text | `<pre>` |
| Custom data | `data-*` |
| Unique identifier | `id` |
| Reusable grouping | `class` |

# 🗁 Official Documentation

* [MDN: HTML Reference](https://developer.mozilla.org/en-US/docs/Web/HTML)
* [MDN: HTML Elements Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
* [MDN: HTML Forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms)
* [MDN: HTML Images](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img)
* [MDN: HTML Audio](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/audio)
* [MDN: HTML Video](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/video)
* [MDN: HTML Iframe](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe)
* [MDN: HTML Dialog](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog)
* [WHATWG HTML Living Standard](https://html.spec.whatwg.org/)
* [W3C Nu HTML Checker](https://validator.w3.org/nu/)
