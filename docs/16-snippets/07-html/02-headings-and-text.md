# HTML Headings and Text

HTML provides elements for structuring headings, paragraphs, inline text, quotations, and other textual content.

Proper text structure makes web pages easier to read, navigate, maintain, and understand. It also helps browsers, search engines, assistive technologies, and other tools interpret the content.

# 🗁 HTML Heading Elements

HTML provides six heading elements, from `<h1>` to `<h6>`.

```html
<h1>Main Heading</h1>
<h2>Section Heading</h2>
<h3>Subsection Heading</h3>
<h4>Nested Heading</h4>
<h5>Lower-Level Heading</h5>
<h6>Lowest-Level Heading</h6>
```

The heading levels represent a hierarchy:

| Element | Purpose |
|---|---|
| `<h1>` | Highest-level heading |
| `<h2>` | Second-level heading |
| `<h3>` | Third-level heading |
| `<h4>` | Fourth-level heading |
| `<h5>` | Fifth-level heading |
| `<h6>` | Sixth-level heading |

Browsers usually display headings with different font sizes and weights by default. Their semantic meaning comes from the heading level, not their visual appearance.

# 🗁 Heading Hierarchy

Use headings to organize content into logical sections.

```html
<h1>Web Development</h1>

<h2>Frontend Development</h2>

<h3>HTML</h3>
<p>HTML defines the structure of web pages.</p>

<h3>CSS</h3>
<p>CSS controls the presentation of web pages.</p>

<h3>JavaScript</h3>
<p>JavaScript adds behavior and interactivity.</p>

<h2>Backend Development</h2>

<h3>Server-Side Programming</h3>
<p>Backend applications process requests and manage data.</p>
```

The hierarchy can be represented as:

```mermaid
flowchart TD
    A["h1: Web Development"]
    A --> B["h2: Frontend Development"]
    A --> C["h2: Backend Development"]

    B --> D["h3: HTML"]
    B --> E["h3: CSS"]
    B --> F["h3: JavaScript"]

    C --> G["h3: Server-Side Programming"]
```

Best practices:

* Use headings according to content hierarchy.
* Do not select heading levels only for their visual size.
* Avoid skipping levels when creating nested sections.
* Use CSS to change heading appearance rather than choosing an incorrect heading level.
* Give each heading meaningful, descriptive text.

A page commonly has one primary `<h1>`, although HTML does not impose a strict one-`h1`-per-document requirement. The important requirement is a clear and logical heading structure.

# 🗁 Heading Styling with CSS

HTML defines heading meaning, while CSS controls visual presentation.

```html
<h1 class="page-title">Welcome to My Website</h1>
<h2 class="section-title">Our Services</h2>
```

```css
.page-title {
    font-size: 2.5rem;
    font-weight: 700;
    color: #1e293b;
}

.section-title {
    font-size: 1.75rem;
    font-weight: 600;
    color: #2563eb;
}
```

Avoid using `<h1>` or `<h2>` merely because their default font sizes look suitable.

# 🗁 Paragraph Element

The `<p>` element represents a paragraph of text.

```html
<p>
    HTML is the standard markup language for creating web pages.
</p>

<p>
    CSS controls presentation, while JavaScript provides dynamic behavior.
</p>
```

Browsers normally add vertical spacing around paragraphs.

Paragraphs should represent meaningful textual units rather than being used as generic layout containers.

# 🗁 Line Break

The `<br>` element creates a line break within text.

```html
<p>
    Muhammad S. A. Iqbal<br>
    Software Engineer<br>
    Bangladesh
</p>
```

The `<br>` element is a void element. It does not have a closing tag.

Use line breaks when the content itself requires a line separation, such as:

* Postal addresses.
* Poetry.
* Song or verse formatting.
* Other text where line boundaries are meaningful.

Do not use repeated `<br>` elements to create large vertical gaps. Use CSS margins, padding, and layout properties instead.

# 🗁 Horizontal Thematic Break

The `<hr>` element represents a thematic break between paragraph-level sections.

```html
<p>Introduction to HTML.</p>

<hr>

<p>Introduction to CSS.</p>
```

The `<hr>` element is a void element.

Browsers commonly display it as a horizontal line, but its semantic purpose is to indicate a change in topic or section.

Use CSS to control its appearance:

```css
hr {
    border: 0;
    border-top: 1px solid #d1d5db;
    margin: 2rem 0;
}
```

# 🗁 Text Emphasis

HTML provides semantic elements for emphasizing text.

**Strong importance**

The `<strong>` element indicates that its content has strong importance, seriousness, or urgency.

```html
<p>
    <strong>Important:</strong>
    Save your work before closing the application.
</p>
```

Browsers commonly display `<strong>` text in bold.

**Emphasis**

The `<em>` element indicates stress emphasis that can change the meaning of a sentence.

```html
<p>
    You <em>must</em> complete the configuration before deployment.
</p>
```

Browsers commonly display `<em>` text in italics.

**Nested emphasis**

Emphasis can be nested to represent different levels of stress:

```html
<p>
    This is <em>really <em>important</em></em>.
</p>
```

Use these elements according to their meaning, not merely their default visual appearance.

# 🗁 Bold and Italic Text

HTML includes `<b>` and `<i>` for text that is stylistically distinct without necessarily carrying the semantic emphasis of `<strong>` or `<em>`.

**Bold styling without strong importance**

```html
<p>
    The <b>HTML</b> element represents a document structure.
</p>
```

**Italic styling without emphasis**

```html
<p>
    The scientific name is <i>Homo sapiens</i>.
</p>
```

Comparison:

| Element | Meaning |
|---|---|
| `<strong>` | Strong importance |
| `<em>` | Stress emphasis |
| `<b>` | Attention drawn without added importance |
| `<i>` | Text in an alternate voice or mood, or otherwise offset from normal prose |

For purely visual styling, CSS is generally preferable.

# 🗁 Highlighted Text

The `<mark>` element represents text highlighted for reference or relevance.

```html
<p>
    Search result:
    <mark>HTML document structure</mark>
</p>
```

It is useful for:

* Search result highlighting.
* Relevant passages.
* Text referenced by surrounding content.
* Highlighted terms in an explanation.

Default browser styling commonly displays highlighted text with a background color.

Customize it with CSS:

```css
mark {
    background-color: #fef08a;
    color: #713f12;
    padding: 0.1rem 0.25rem;
}
```

# 🗁 Small Text

The `<small>` element represents side comments and small print, such as copyright information, legal notes, or disclaimers.

```html
<p>
    Product price: $49.99
    <small>Prices may change without notice.</small>
</p>
```

Browsers usually display `<small>` text at a reduced font size.

Use CSS when the goal is only to change font size.

# 🗁 Deleted and Inserted Text

HTML provides elements to represent document edits.

**Deleted text**

The `<del>` element represents content that has been deleted from a document.

```html
<p>
    Original price:
    <del>$100</del>
</p>
```

**Inserted text**

The `<ins>` element represents content that has been added to a document.

```html
<p>
    Updated price:
    <ins>$75</ins>
</p>
```

Both elements can include `datetime` to identify when the change was made.

```html
<p>
    Release date:
    <del datetime="2026-01-10">January 10</del>
    <ins datetime="2026-02-15">February 15</ins>
</p>
```

Use these elements when communicating edits or revisions, not simply to create strikethrough or underline styling.

# 🗁 Strikethrough Text

The `<s>` element represents content that is no longer accurate or relevant.

```html
<p>
    <s>Registration is closed.</s>
    Registration is now open.
</p>
```

Difference between `<s>` and `<del>`:

| Element | Purpose |
|---|---|
| `<s>` | Content that is no longer accurate or relevant |
| `<del>` | Content removed from a document revision |

For purely decorative strikethrough styling, CSS can be used:

```css
.strikethrough {
    text-decoration: line-through;
}
```

# 🗁 Underlined Text

The `<u>` element represents non-textual annotations, such as proper names in some languages or text marked as having a non-textual annotation.

```html
<p>
    This word has a <u>special annotation</u>.
</p>
```

Do not use `<u>` as a general-purpose replacement for CSS underlining.

```css
.underlined {
    text-decoration: underline;
    text-decoration-color: #2563eb;
    text-underline-offset: 0.2em;
}
```

Avoid styling ordinary text like a hyperlink unless it is actually interactive. This prevents confusing users.

# 🗁 Subscript Text

The `<sub>` element represents subscript text.

```html
<p>
    Water formula: H<sub>2</sub>O
</p>
```

Common uses include:

* Chemical formulas.
* Mathematical notation.
* Scientific expressions.

# 🗁 Superscript Text

The `<sup>` element represents superscript text.

```html
<p>
    Einstein's equation: E = mc<sup>2</sup>
</p>
```

Other examples:

```html
<p>
    Area: 10m<sup>2</sup>
</p>

<p>
    1<sup>st</sup> position
</p>
```

Use `<sub>` and `<sup>` when the typographic position has semantic meaning.

# 🗁 Abbreviations

The `<abbr>` element represents an abbreviation or acronym.

Use the `title` attribute to provide its expanded meaning when appropriate.

```html
<p>
    <abbr title="HyperText Markup Language">HTML</abbr>
    is used to structure web pages.
</p>
```

Another example:

```html
<p>
    <abbr title="Application Programming Interface">API</abbr>
    allows applications to communicate.
</p>
```

The `title` attribute can provide additional information, but do not rely on it as the only way to communicate an abbreviation's meaning. Important expansions should also be available in visible content when needed.

# 🗁 Inline Text Container

The `<span>` element is a generic inline container with no inherent semantic meaning.

It is commonly used to apply CSS classes or target text with JavaScript.

```html
<p>
    Welcome to
    <span class="highlight">Hands-on-Notes</span>.
</p>
```

```css
.highlight {
    color: #2563eb;
    font-weight: 700;
}
```

Use `<span>` when no more appropriate semantic element exists.

# 🗁 Code Text

HTML provides several elements for representing computer-related text.

**Inline code**

Use `<code>` for a fragment of computer code.

```html
<p>
    Use <code>console.log()</code> to print a message.
</p>
```

**Preformatted text**

Use `<pre>` to preserve whitespace and line breaks.

```html
<pre>
function greet() {
    console.log("Hello World");
}
</pre>
```

**Code block**

Combine `<pre>` and `<code>` for a code block:

```html
<pre><code>
const message = "Hello World";

console.log(message);
</code></pre>
```

A CSS example:

```css
pre {
    overflow-x: auto;
    padding: 1rem;
    background: #f1f5f9;
    border-radius: 0.5rem;
}

code {
    font-family: monospace;
}
```

Use `<code>` for code content and `<pre>` when whitespace and line formatting must be preserved.

# 🗁 Keyboard Input

The `<kbd>` element represents user input from a keyboard, voice input, or another text-entry mechanism.

```html
<p>
    Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save the file.
</p>
```

Another example:

```html
<p>
    Press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>
    to open the command palette.
</p>
```

Use `<kbd>` to distinguish input instructions from ordinary text.

# 🗁 Sample Output

The `<samp>` element represents sample output from a computer program.

```html
<p>Program output:</p>

<samp>
    Application started successfully.
</samp>
```

It is useful for documenting terminal output, system responses, and application messages.

# 🗁 Variable Element

The `<var>` element represents a variable in a mathematical expression or programming context.

```html
<p>
    The formula is
    <var>a</var> + <var>b</var> = <var>c</var>.
</p>
```

Another example:

```html
<p>
    The variable <var>username</var> stores the current user's name.
</p>
```

# 🗁 Blockquote

The `<blockquote>` element represents an extended quotation from another source.

```html
<blockquote cite="https://developer.mozilla.org/">
    <p>
        HTML provides the structure and meaning of web content.
    </p>
</blockquote>
```

The `cite` attribute can contain the URL of the source.

It does not automatically display a citation or attribution to users. Provide visible attribution when appropriate.

```html
<figure>
    <blockquote>
        <p>
            The secret of getting ahead is getting started.
        </p>
    </blockquote>

    <figcaption>
        — Mark Twain
    </figcaption>
</figure>
```

# 🗁 Inline Quotation

The `<q>` element represents a short inline quotation.

```html
<p>
    The documentation says:
    <q>Keep your HTML semantic and accessible.</q>
</p>
```

Browsers commonly add quotation marks automatically.

Use `<q>` for short quotations within a paragraph and `<blockquote>` for longer standalone quotations.

# 🗁 Citation Element

The `<cite>` element represents the title of a creative work.

```html
<p>
    My favorite reference is
    <cite>Learning Web Design</cite>.
</p>
```

It can be used for titles such as:

* Books.
* Articles.
* Films.
* Research papers.
* Other creative works.

Do not use `<cite>` merely to identify the author of a quotation. Use ordinary text for author names.

# 🗁 Address Element

The `<address>` element represents contact information for the nearest article or body ancestor.

```html
<address>
    Website maintained by Documentation Team.<br>
    Email:
    <a href="mailto:info@example.com">info@example.com</a>
</address>
```

For an article-specific author:

```html
<article>
    <h2>HTML Fundamentals</h2>

    <p>HTML defines the structure of web content.</p>

    <address>
        Written by
        <a href="mailto:author@example.com">Documentation Team</a>
    </address>
</article>
```

Do not use `<address>` for arbitrary postal addresses or unrelated location information. Use it for contact information associated with the relevant page or article.

# 🗁 Word and Line Breaking

HTML provides elements and entities for controlling text-breaking behavior.

**Non-breaking space**

Use `&nbsp;` to insert a space that prevents a line break between adjacent words.

```html
<p>
    HTML&nbsp;CSS&nbsp;JavaScript
</p>
```

**Word break opportunity**

The `<wbr>` element identifies an optional line-break opportunity.

```html
<p>
    https://example.com/very-long-resource-name<wbr>/documentation<wbr>/html
</p>
```

The browser may break the line at the indicated position when necessary.

**Soft hyphen**

Use `&shy;` to indicate an optional hyphenation point.

```html
<p>
    This is a very long ex&shy;am&shy;ple word.
</p>
```

A hyphen is displayed only when the browser breaks the word at that position.

# 🗁 Bidirectional Text

The `<bdi>` and `<bdo>` elements help manage bidirectional text.

**Bidirectional isolation**

The `<bdi>` element isolates text whose direction may differ from surrounding content.

```html
<p>
    User:
    <bdi>محمد</bdi>
</p>
```

This is useful when displaying user-generated text containing unknown languages or writing directions.

**Bidirectional override**

The `<bdo>` element overrides the direction of its text.

```html
<p>
    <bdo dir="rtl">This text is displayed right to left.</bdo>
</p>
```

The `dir` attribute must be set to `ltr` or `rtl` for `<bdo>`.

Use these elements only when ordinary language and direction declarations are insufficient.

# 🗁 Text Direction with CSS

CSS can control text direction and alignment.

```html
<p class="english">
    This is English text.
</p>

<p class="arabic">
    هذا نص باللغة العربية.
</p>
```

```css
.english {
    direction: ltr;
    text-align: left;
}

.arabic {
    direction: rtl;
    text-align: right;
}
```

For layouts that should adapt to different writing directions, prefer CSS logical properties:

```css
.content {
    margin-inline-start: 1rem;
    padding-inline: 1.5rem;
    border-inline-start: 3px solid #2563eb;
}
```

Logical properties adapt to the writing direction instead of assuming that left and right always represent the same semantic sides.

# 🗁 Text Formatting Comparison

| Element | Meaning or purpose | Common default appearance |
|---|---|---|
| `<h1>`–`<h6>` | Heading hierarchy | Bold, different sizes |
| `<p>` | Paragraph | Block-level text with spacing |
| `<strong>` | Strong importance | Bold |
| `<em>` | Stress emphasis | Italic |
| `<b>` | Attention without added importance | Bold |
| `<i>` | Alternate voice or offset text | Italic |
| `<mark>` | Relevant highlighted text | Highlighted background |
| `<small>` | Side comments and small print | Smaller text |
| `<del>` | Deleted content | Strikethrough |
| `<ins>` | Inserted content | Underlined |
| `<s>` | No longer accurate or relevant content | Strikethrough |
| `<u>` | Non-textual annotation | Underlined |
| `<sub>` | Subscript | Lowered text |
| `<sup>` | Superscript | Raised text |
| `<span>` | Generic inline container | No special styling |
| `<code>` | Code fragment | Monospace |
| `<pre>` | Preformatted text | Preserved whitespace |
| `<kbd>` | User input | Monospace |
| `<samp>` | Program output | Monospace |
| `<var>` | Variable | Often italic |
| `<q>` | Short quotation | Quotation marks |
| `<blockquote>` | Extended quotation | Indented block |
| `<cite>` | Title of a creative work | Often italic |
| `<address>` | Contact information | Often italic |
| `<br>` | Line break | New line |
| `<hr>` | Thematic break | Horizontal line |

# 🗁 Complete Text Formatting Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>HTML Text Formatting</title>

    <style>
        body {
            max-width: 800px;
            margin: 2rem auto;
            padding: 0 1rem;
            font-family: Arial, sans-serif;
            line-height: 1.7;
        }

        code,
        kbd,
        samp {
            font-family: monospace;
        }

        mark {
            background: #fef08a;
        }

        pre {
            overflow-x: auto;
            padding: 1rem;
            background: #f1f5f9;
            border-radius: 0.5rem;
        }

        blockquote {
            margin-inline: 0;
            padding-inline-start: 1rem;
            border-inline-start: 4px solid #2563eb;
        }
    </style>
</head>
<body>
    <h1>HTML Text Formatting</h1>

    <h2>Paragraphs and Headings</h2>

    <p>
        HTML provides elements for organizing textual content.
    </p>

    <h2>Text Emphasis</h2>

    <p>
        This is <strong>important</strong> information.
    </p>

    <p>
        This is <em>emphasized</em> information.
    </p>

    <p>
        This is <mark>highlighted</mark> information.
    </p>

    <h2>Scientific Text</h2>

    <p>
        Water: H<sub>2</sub>O
    </p>

    <p>
        Einstein's equation: E = mc<sup>2</sup>
    </p>

    <h2>Code Example</h2>

    <p>
        Use <code>console.log()</code> to display output.
    </p>

    <pre><code>
const greeting = "Hello World";

console.log(greeting);
    </code></pre>

    <h2>Keyboard Input</h2>

    <p>
        Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save.
    </p>

    <h2>Quotation</h2>

    <blockquote>
        <p>
            Good documentation makes complex systems easier to understand.
        </p>
    </blockquote>

    <h2>Program Output</h2>

    <p>
        <samp>Application started successfully.</samp>
    </p>

    <h2>Document Revision</h2>

    <p>
        Previous value:
        <del>$100</del>
    </p>

    <p>
        Updated value:
        <ins>$75</ins>
    </p>
</body>
</html>
```

# 🗁 Common Mistakes

**Using headings for visual styling**

Incorrect:

```html
<h3>This is just a large paragraph.</h3>
```

Correct:

```html
<p class="large-text">
    This is a paragraph with custom styling.
</p>
```

```css
.large-text {
    font-size: 1.5rem;
    font-weight: 600;
}
```

**Skipping heading levels without a structural reason**

Avoid jumping from `<h1>` directly to `<h4>` when the content represents a nested section.

**Using `<br>` for layout spacing**

Incorrect:

```html
<p>First paragraph.</p>
<br><br><br>
<p>Second paragraph.</p>
```

Correct:

```html
<p class="first-paragraph">First paragraph.</p>
<p>Second paragraph.</p>
```

```css
.first-paragraph {
    margin-bottom: 3rem;
}
```

**Using `<b>` instead of `<strong>` for important information**

Choose `<strong>` when the content has strong importance. Use `<b>` when the text should be stylistically distinguished without that meaning.

**Using `<i>` instead of `<em>` for stress emphasis**

Choose `<em>` when the sentence requires stress emphasis. Use `<i>` for alternate voice, technical terms, or other offset text.

**Using `<blockquote>` for ordinary indentation**

Use `<blockquote>` for actual quotations. Use CSS for visual indentation.

**Using `<u>` to indicate hyperlinks**

Use `<a>` for links. Underlining ordinary text can confuse users about whether it is interactive.

# 🗁 Best Practices

* Use semantic HTML elements according to their meaning.
* Organize content with a logical heading hierarchy.
* Write descriptive headings that explain each section.
* Divide long content into meaningful paragraphs.
* Use `<strong>` and `<em>` for semantic importance and emphasis.
* Use `<code>`, `<pre>`, `<kbd>`, and `<samp>` for technical documentation.
* Use `<blockquote>` and `<q>` for actual quotations.
* Use `<sub>` and `<sup>` for appropriate scientific and mathematical notation.
* Use `<span>` only when no more meaningful inline element applies.
* Use CSS for purely visual formatting.
* Avoid excessive inline formatting.
* Ensure text remains readable when users zoom or change text settings.
* Provide appropriate language and direction information for multilingual content.

# 🗁 Quick Reference

| Requirement | HTML |
|---|---|
| Main heading | `<h1>Heading</h1>` |
| Lower-level heading | `<h2>Heading</h2>` |
| Paragraph | `<p>Paragraph</p>` |
| Line break | `<br>` |
| Thematic break | `<hr>` |
| Strong importance | `<strong>Important</strong>` |
| Stress emphasis | `<em>Emphasis</em>` |
| Bold styling | `<b>Bold</b>` |
| Italic styling | `<i>Italic</i>` |
| Highlight | `<mark>Highlighted</mark>` |
| Small print | `<small>Small text</small>` |
| Deleted content | `<del>Deleted</del>` |
| Inserted content | `<ins>Inserted</ins>` |
| Strikethrough | `<s>Outdated</s>` |
| Underline annotation | `<u>Annotated</u>` |
| Subscript | `H<sub>2</sub>O` |
| Superscript | `x<sup>2</sup>` |
| Inline container | `<span>Text</span>` |
| Inline code | `<code>console.log()</code>` |
| Preformatted text | `<pre>Text</pre>` |
| Keyboard input | `<kbd>Ctrl</kbd>` |
| Program output | `<samp>Output</samp>` |
| Variable | `<var>value</var>` |
| Short quotation | `<q>Quotation</q>` |
| Extended quotation | `<blockquote>Quotation</blockquote>` |
| Creative work title | `<cite>Book Title</cite>` |
| Contact information | `<address>Contact details</address>` |
| Abbreviation | `<abbr title="Expanded">ABC</abbr>` |
| Optional word break | `<wbr>` |
| Bidirectional isolation | `<bdi>Text</bdi>` |
| Direction override | `<bdo dir="rtl">Text</bdo>` |

# 🗁 Official Documentation

* [MDN HTML Heading Elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/Heading_Elements)
* [MDN Paragraph Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/p)
* [MDN Text Fundamentals](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
* [MDN Inline Text Semantics](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements#inline_text_semantics)
* [WHATWG HTML Living Standard](https://html.spec.whatwg.org/)
