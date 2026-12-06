# Output Encoding

Output encoding is a fundamental secure coding technique that prevents untrusted data from being interpreted as executable code when it is inserted into an application response.

It is particularly important for preventing Cross-Site Scripting (XSS), where an attacker attempts to inject malicious HTML, JavaScript, or other browser-interpreted content into a web application.

The central rule is:

**Treat untrusted data as data, never as executable markup or code. Encode it according to the exact context in which it is used.**

# 🗁 What Is Output Encoding?

Output encoding transforms potentially dangerous characters into representations that are interpreted as ordinary data rather than executable syntax.

For example, the HTML character `<` can be represented as `&lt;`.

Original input:

```text
<script>alert('XSS')</script>
```

HTML-encoded output:

```html
&lt;script&gt;alert(&#39;XSS&#39;)&lt;/script&gt;
```

The browser displays the content as text instead of interpreting it as a script element.

# 🗁 Why Input Validation Is Not Enough

Input validation checks whether incoming data meets application requirements. However, valid data can still contain characters that become dangerous in a particular output context.

Consider a user profile name:

```text
John <script>alert('XSS')</script>
```

The value might pass a general length or character validation rule. If the application inserts it directly into HTML, the browser may interpret the script as executable markup.

```javascript
const username = req.body.username;

// Unsafe
res.send(`<h1>Welcome ${username}</h1>`);
```

The correct solution is to encode the value for its output context or use a framework that automatically performs the appropriate escaping.

```javascript
res.render("profile", {
  username
});
```

When using a template engine such as EJS, use escaped interpolation:

```ejs
<h1>Welcome <%= username %></h1>
```

Avoid unescaped interpolation for untrusted values:

```ejs
<h1>Welcome <%- username %></h1>
```

The distinction is important:

* Validation determines whether data is acceptable.
* Sanitization removes or transforms disallowed content.
* Output encoding prevents data from being interpreted as syntax.
* Escaping is the process of representing special characters safely for a specific context.

# 🗁 Context-Specific Output Encoding

Different output contexts have different parsing rules. An encoder suitable for HTML text is not automatically safe for JavaScript, CSS, URLs, or HTML attributes.

| Output context | Security technique |
|---|---|
| HTML text | HTML entity encoding |
| HTML attributes | Attribute encoding and safe attribute handling |
| JavaScript strings | Avoid inline interpolation; use safe serialization |
| URL parameters | URL component encoding and scheme validation |
| CSS values | Allowlist acceptable values |
| Rich HTML | Allowlist-based HTML sanitization |

Always select the encoding technique based on where the value will be inserted.

# 🗁 HTML Text Encoding

HTML text encoding protects content inserted between HTML tags.

Important characters include:

| Character | Encoded representation |
|---|---|
| `&` | `&amp;` |
| `<` | `&lt;` |
| `>` | `&gt;` |
| `"` | `&quot;` |
| `'` | `&#39;` |

Example:

```javascript
function escapeHtml(value) {
  const entities = {
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#39;"
  };

  return String(value).replace(
    /[&<>"']/g,
    character => entities[character]
  );
}

const username = "<script>alert('XSS')</script>";

const safeUsername = escapeHtml(username);

console.log(safeUsername);
```

Output:

```html
&lt;script&gt;alert(&#39;XSS&#39;)&lt;/script&gt;
```

The function is appropriate for HTML text contexts. It should not be treated as a universal encoder for other contexts.

In production applications, prefer established framework escaping or well-maintained encoding libraries over custom implementations.

# 🗁 HTML Attribute Encoding

HTML attributes can also become injection points.

Unsafe example:

```javascript
const value = `" onmouseover="alert('XSS')`;

const html = `<input value="${value}">`;
```

An attacker may break out of the intended attribute and introduce another attribute.

Prefer safe DOM property assignment:

```javascript
const input = document.createElement("input");

input.setAttribute("value", userInput);

document.body.appendChild(input);
```

For ordinary text values, setting DOM properties directly is safer than concatenating HTML strings.

Avoid inserting untrusted data into event-handler attributes such as:

```html
<button onclick="USER_INPUT">
```

Use event listeners instead:

```javascript
const button = document.createElement("button");

button.textContent = "Submit";

button.addEventListener("click", () => {
  console.log("Button clicked");
});
```

# 🗁 JavaScript Context Encoding

Embedding untrusted values directly inside JavaScript source code is dangerous.

Unsafe example:

```javascript
const username = req.query.username;

res.send(`
  <script>
    const username = '${username}';
  </script>
`);
```

An attacker could supply characters that terminate the string and inject executable JavaScript.

Prefer keeping application data separate from executable scripts.

For example, retrieve data through an API:

```javascript
const response = await fetch("/api/profile");

const profile = await response.json();

document.querySelector("#username").textContent =
  profile.username;
```

If server-rendered JSON is required, serialize data using a proper JSON serializer and use a framework-supported mechanism that safely embeds serialized data into HTML. JSON serialization alone does not guarantee safety when the result is inserted into an HTML script context.

Never build JavaScript source by concatenating untrusted values.

# 🗁 URL Encoding and Validation

URL encoding represents special characters safely within URL components.

For example:

```javascript
const searchTerm = "node.js security & testing";

const query = encodeURIComponent(searchTerm);

const url = `/search?q=${query}`;

console.log(url);
```

Output:

```text
/search?q=node.js%20security%20%26%20testing
```

However, URL encoding does not make an unsafe URL scheme safe.

For example:

```text
javascript:alert(1)
```

Encoding or escaping a URL does not automatically prevent dangerous navigation.

Validate URL schemes and, when appropriate, restrict destinations to trusted hosts.

```javascript
function isSafeUrl(value) {
  try {
    const url = new URL(value);

    return (
      ["https:", "http:"].includes(url.protocol) &&
      url.hostname === "example.com"
    );
  } catch {
    return false;
  }
}

console.log(
  isSafeUrl("https://example.com/profile")
); // true

console.log(
  isSafeUrl("javascript:alert(1)")
); // false
```

For external destinations, consider whether HTTP is necessary. Prefer HTTPS whenever possible.

# 🗁 CSS Context Encoding

Untrusted values inserted into CSS can create unexpected behavior and, depending on the context and browser capabilities, security issues.

Avoid constructing CSS rules using untrusted strings.

Unsafe example:

```javascript
const userColor = req.query.color;

element.style.cssText = `color: ${userColor}`;
```

Prefer validating values against an explicit allowlist:

```javascript
const allowedColors = [
  "red",
  "blue",
  "green",
  "black"
];

const requestedColor = req.query.color;

const color = allowedColors.includes(requestedColor)
  ? requestedColor
  : "black";

element.style.color = color;
```

For numeric values, validate the expected type and range before assigning them.

```javascript
function getSafeWidth(value) {
  const width = Number(value);

  if (
    !Number.isFinite(width) ||
    width < 0 ||
    width > 1200
  ) {
    return 300;
  }

  return width;
}

element.style.width = `${getSafeWidth(userWidth)}px`;
```

# 🗁 DOM-Based Output Safety

DOM-based XSS occurs when client-side JavaScript places untrusted data into browser DOM locations that interpret it as HTML or executable content.

Unsafe APIs include:

* `innerHTML`
* `outerHTML`
* `document.write()`
* `insertAdjacentHTML()`
* `eval()`
* `new Function()`

Example of unsafe DOM manipulation:

```javascript
const username = new URLSearchParams(
  window.location.search
).get("username");

document.querySelector("#profile").innerHTML =
  `<h2>${username}</h2>`;
```

An attacker could provide HTML or JavaScript through the URL parameter.

Use safe DOM APIs instead:

```javascript
const username = new URLSearchParams(
  window.location.search
).get("username");

const heading = document.createElement("h2");

heading.textContent = username ?? "Guest";

document.querySelector("#profile").appendChild(heading);
```

The `textContent` property treats the supplied value as text rather than HTML.

Other useful safe DOM operations include:

```javascript
element.textContent = userInput;

element.setAttribute("title", userInput);

element.value = userInput;

element.style.color = validatedColor;
```

These APIs still require appropriate handling for special properties and URL-bearing attributes. For example, assigning an untrusted value to `href` or `src` requires URL validation.

# 🗁 React Output Escaping

React automatically escapes string values rendered through JSX.

```tsx
interface ProfileProps {
  username: string;
}

function Profile({ username }: ProfileProps) {
  return (
    <section>
      <h1>Welcome, {username}</h1>
    </section>
  );
}
```

If `username` contains HTML markup, React renders it as text instead of interpreting it as HTML.

Avoid bypassing this protection with `dangerouslySetInnerHTML`:

```tsx
function Profile({ html }: { html: string }) {
  return (
    <div
      dangerouslySetInnerHTML={{
        __html: html
      }}
    />
  );
}
```

Only use this mechanism when HTML rendering is genuinely required and the content has been processed through a suitable HTML sanitizer.

# 🗁 Output Encoding in Node.js and Express

Express applications frequently render user-controlled values through templates or construct API responses.

Prefer template engines with automatic escaping.

Example using EJS:

```javascript
app.get("/profile", (req, res) => {
  const username = req.query.username ?? "Guest";

  res.render("profile", {
    username
  });
});
```

Template:

```ejs
<h1>Welcome, <%= username %></h1>
```

The escaped interpolation protects the HTML text context.

For JSON APIs, use Express's JSON response method:

```javascript
app.get("/api/profile", (req, res) => {
  const profile = {
    username: req.query.username ?? "Guest"
  };

  res.json(profile);
});
```

JSON serialization keeps the response structured as JSON. The frontend must still handle the returned values safely when displaying them.

# 🗁 HTML Sanitization for Rich Content

Sometimes applications intentionally allow users to submit formatted HTML, such as:

* Blog posts
* Rich-text editor content
* Product descriptions
* Discussion comments
* Documentation content

In these situations, encoding all HTML would prevent the intended formatting from being rendered.

Instead, use a well-maintained HTML sanitizer with a restrictive allowlist.

Example using DOMPurify in a browser application:

```javascript
import DOMPurify from "dompurify";

const userHtml = `
  <h2>My Article</h2>
  <p>Welcome to my website.</p>
  <script>alert("XSS")</script>
`;

const cleanHtml = DOMPurify.sanitize(userHtml);

document.querySelector("#article").innerHTML = cleanHtml;
```

DOMPurify removes disallowed or dangerous markup while preserving permitted HTML.

For server-side sanitization, use a supported server-side DOM implementation and a maintained sanitizer configuration appropriate to that environment.

Remember the distinction:

* Output encoding displays content as text.
* HTML sanitization permits a controlled subset of HTML.
* Neither should be replaced by simple string filtering.

# 🗁 Content Security Policy

Content Security Policy (CSP) provides an additional browser-enforced security layer.

It can restrict where scripts, styles, images, and other resources are loaded from.

Example Express configuration using Helmet:

```javascript
import express from "express";
import helmet from "helmet";

const app = express();

app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'"],
        objectSrc: ["'none'"],
        baseUri: ["'self'"],
        frameAncestors: ["'none'"]
      }
    }
  })
);
```

A production CSP should be designed around the application's actual resource requirements. Nonces or hashes can support legitimate inline scripts without broadly enabling unsafe inline execution.

CSP is defense in depth. It does not replace output encoding, safe DOM manipulation, or HTML sanitization.

# 🗁 Common Output Encoding Mistakes

| Mistake | Correct approach |
|---|---|
| Using HTML encoding in every context | Select encoding for the exact output context |
| Trusting validated input as safe HTML | Encode or sanitize at the output boundary |
| Using `innerHTML` for plain text | Use `textContent` |
| Concatenating user input into JavaScript | Keep data separate from executable code |
| Encoding a URL without validating its scheme | Validate the URL and its destination |
| Rendering raw template values | Use escaped template interpolation |
| Using custom string filters as sanitizers | Use established context-aware libraries |
| Treating CSP as the only XSS protection | Apply layered security controls |

# 🗁 Output Encoding Security Testing

Test output encoding with representative values that contain special characters and markup.

Example test inputs:

```text
Normal User
Alice & Bob
<admin>
"quoted value"
<script>alert(1)</script>
<img src=x onerror=alert(1)>
javascript:alert(1)
```

Verify that:

* Plain text is displayed without becoming executable HTML.
* HTML attributes cannot be broken out of their intended context.
* Untrusted values do not execute as JavaScript.
* URL schemes and destinations are validated.
* Rich HTML is sanitized according to the application's allowlist.
* DOM updates use safe APIs.
* Framework escaping is not bypassed unnecessarily.

Example unit test for an HTML encoder:

```typescript
import { describe, expect, it } from "vitest";

function escapeHtml(value: string): string {
  const entities: Record<string, string> = {
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#39;"
  };

  return value.replace(
    /[&<>"']/g,
    character => entities[character]
  );
}

describe("escapeHtml", () => {
  it("encodes HTML-sensitive characters", () => {
    expect(
      escapeHtml(`<script>alert("XSS")</script>`)
    ).toBe(
      "&lt;script&gt;alert(&quot;XSS&quot;)&lt;/script&gt;"
    );
  });

  it("preserves ordinary text", () => {
    expect(escapeHtml("Hello World")).toBe("Hello World");
  });

  it("encodes ampersands", () => {
    expect(escapeHtml("A & B")).toBe("A &amp; B");
  });
});
```

# 🗁 Output Encoding Workflow

A secure output-handling workflow can be represented as follows:

```mermaid
flowchart TD
    A["Receive Untrusted Data"] --> B["Validate Input"]
    B --> C["Process Application Data"]
    C --> D{"Where Will Data Be Used?"}
    D -->|"HTML Text"| E["HTML Entity Encoding"]
    D -->|"HTML Attribute"| F["Attribute-Safe Handling"]
    D -->|"JavaScript"| G["Separate Data from Code"]
    D -->|"URL"| H["Encode Component and Validate URL"]
    D -->|"CSS"| I["Validate Against Allowlist"]
    D -->|"Rich HTML"| J["Allowlist HTML Sanitization"]
    E --> K["Render Output"]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
    K --> L["Verify Browser Interpretation"]
```

# 🗁 Output Encoding Best Practices

1. Encode untrusted values at the point where they enter an output context.
2. Use context-specific encoding rather than a universal escaping function.
3. Prefer framework-provided automatic escaping.
4. Use `textContent` instead of `innerHTML` for plain text.
5. Avoid dynamic construction of JavaScript source code.
6. Validate URL schemes and trusted destinations separately from URL encoding.
7. Restrict dynamic CSS values through explicit allowlists.
8. Use a maintained HTML sanitizer when rich HTML is required.
9. Avoid raw template interpolation and unsafe framework escape hatches.
10. Apply CSP as an additional security layer.
11. Include XSS-focused test cases in automated security testing.
12. Review third-party libraries and components that manipulate the DOM.

# 🗁 Key Takeaways

* Output encoding prevents untrusted data from being interpreted as executable syntax.
* Encoding must match the exact output context.
* Input validation and output encoding solve different security problems.
* HTML encoding is not suitable for JavaScript, CSS, URL, or SQL contexts.
* Safe DOM APIs and framework escaping reduce XSS risks.
* HTML sanitization is appropriate when controlled rich HTML must be rendered.
* CSP strengthens the security model but cannot replace correct output handling.

Secure output handling is essential for protecting web applications against XSS and other injection-related vulnerabilities. The safest design keeps data separate from executable markup and applies the correct security mechanism at every output boundary.
