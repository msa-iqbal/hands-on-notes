# Cross-Site Scripting (XSS)

Cross-Site Scripting (XSS) is a web security vulnerability that allows an attacker to inject malicious client-side code into a web page viewed by other users.

XSS typically occurs when an application includes untrusted data in a web page without applying the correct output encoding or sanitization.

When successful, injected JavaScript can execute within the security context of the vulnerable website.

Depending on the application's architecture and browser protections, XSS can lead to:

* Unauthorized actions performed through a victim's browser.
* Exposure of sensitive information accessible to client-side scripts.
* Manipulation of page content.
* Phishing interfaces displayed within a trusted website.
* Abuse of authenticated application functionality.
* Compromise of user sessions when session protections are insufficient.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand how Cross-Site Scripting works.
* Distinguish reflected, stored, and DOM-based XSS.
* Understand HTML, JavaScript, URL, and CSS injection contexts.
* Apply context-aware output encoding.
* Safely render user-generated content.
* Configure Content Security Policy.
* Identify XSS vulnerabilities during code review and security testing.

# 🗁 Understanding Cross-Site Scripting

Browsers interpret HTML, CSS, and JavaScript to render web applications.

Applications frequently display data originating from external or untrusted sources, including:

* User profile information.
* Comments and reviews.
* Search parameters.
* Product descriptions.
* Messages.
* API responses.
* URL fragments.
* Third-party content.

If an application inserts untrusted data into an executable browser context without appropriate protection, the browser may interpret that data as code.

### 🖆 Normal Rendering

Suppose a user submits:

```text
Hello, welcome to my profile.
```

The application displays:

```html
<p>Hello, welcome to my profile.</p>
```

The browser interprets the content as ordinary text inside a paragraph.

### 🖆 Vulnerable Rendering

Consider an application that directly inserts user-controlled input into an HTML document without encoding or sanitization.

An attacker may submit content containing HTML elements or executable event handlers.

The browser may interpret the injected content as active markup rather than ordinary text.

The vulnerability exists because the application fails to preserve the distinction between trusted HTML structure and untrusted data.

### 🖆 XSS Execution Flow

```mermaid
flowchart TD
    A["Attacker Supplies Untrusted Content"] --> B["Application Receives Input"]
    B --> C["Application Stores or Reflects Content"]
    C --> D["Content Reaches Browser"]
    D --> E{"Correctly Handled?"}
    E -->|No| F["Browser Interprets Injected Content"]
    E -->|Yes| G["Content Rendered as Safe Data"]
    F --> H["Unexpected Script Execution"]
    G --> I["Normal Page Rendering"]
```

# 🗁 Types of Cross-Site Scripting

XSS is commonly classified into three major categories:

* Reflected XSS.
* Stored XSS.
* DOM-based XSS.

Understanding the differences is important because each type has a different data flow and remediation approach.

# 🗁 Reflected XSS

Reflected XSS occurs when an application immediately includes untrusted request data in its response without appropriate output encoding.

The injected content is not necessarily stored permanently by the application.

It is commonly associated with:

* Search pages.
* Error messages.
* URL query parameters.
* Redirect messages.
* Form validation responses.

### 🖆 How Reflected XSS Works

1. An application accepts input through a request parameter.
2. The backend includes that value in an HTML response.
3. The application fails to encode the value correctly.
4. A victim opens a specially crafted URL.
5. The browser interprets the injected content in the website's context.

### 🖆 Example of a Vulnerable Pattern

```javascript
app.get("/search", (req, res) => {
  const search = req.query.q;

  res.send(`
    <h1>Search results for: ${search}</h1>
  `);
});
```

The application directly inserts the query parameter into HTML.

This implementation is unsafe because the value is not encoded for the HTML context.

### 🖆 Secure Implementation

When rendering user-controlled text, use a template engine configured for automatic contextual escaping.

For example, with an appropriate template engine:

```html
<h1>Search results for: {{ search }}</h1>
```

The exact escaping behavior depends on the template engine and output context. Use its documented escaped-output syntax rather than an unescaped rendering mechanism.

For an API response, return data as JSON and let the frontend render it safely:

```javascript
app.get("/api/search", (req, res) => {
  res.json({
    query: String(req.query.q ?? "")
  });
});
```

### 🖆 Reflected XSS Flow

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Server

    U->>B: Opens a crafted URL
    B->>S: Sends request with input
    S->>S: Builds response using input
    S-->>B: Returns HTML response
    B->>B: Parses response
    Note over B: Unsafe content may execute
```

# 🗁 Stored XSS

Stored XSS occurs when an application stores malicious or unsafe content and later displays it to other users without appropriate handling.

It is also called persistent XSS.

Common storage locations include:

* Database records.
* User profile descriptions.
* Comments and reviews.
* Discussion posts.
* Support tickets.
* Messaging systems.
* Product descriptions.
* Uploaded content metadata.

### 🖆 How Stored XSS Works

1. An attacker submits content through an application feature.
2. The application stores the content.
3. Another user visits the affected page.
4. The application retrieves the stored content.
5. The frontend renders the content unsafely.
6. The browser interprets the injected content.

### 🖆 Example of a Vulnerable Pattern

```javascript
app.post("/comments", async (req, res) => {
  await Comment.create({
    content: req.body.content
  });

  res.json({
    message: "Comment saved"
  });
});
```

Storing user-provided text is not automatically a vulnerability.

The vulnerability occurs when the application later renders that content in an unsafe browser context.

### 🖆 Secure Rendering

For ordinary text content, use safe DOM APIs:

```javascript
const commentElement = document.createElement("p");

commentElement.textContent = comment.content;

document
  .querySelector("#comments")
  .appendChild(commentElement);
```

`textContent` treats the supplied value as text instead of parsing it as HTML.

### 🖆 Stored XSS Flow

```mermaid
flowchart TD
    A["Attacker Submits Content"] --> B["Application"]
    B --> C["Database"]
    C --> D["Application Retrieves Content"]
    D --> E["Frontend Rendering"]
    E --> F{"Safe Rendering?"}
    F -->|No| G["Injected Content May Execute"]
    F -->|Yes| H["Content Displayed as Text"]
```

### 🖆 Important Consideration

Stored XSS can affect multiple users because one submitted record may be displayed repeatedly.

Applications that support user-generated HTML, such as rich-text editors, need a carefully designed sanitization policy.

# 🗁 DOM-Based XSS

DOM-based XSS occurs when client-side JavaScript processes untrusted data and introduces it into a dangerous browser DOM operation.

Unlike traditional reflected and stored XSS, the vulnerability may exist entirely in client-side code.

The server may return an otherwise safe HTML document while JavaScript later introduces unsafe content into the page.

### 🖆 Common Sources of Untrusted Data

* `window.location.search`
* `window.location.hash`
* `document.referrer`
* `window.name`
* Browser storage.
* External API responses.
* PostMessage events.

### 🖆 Common Dangerous DOM Sinks

* `innerHTML`
* `outerHTML`
* `insertAdjacentHTML`
* `document.write`
* `eval`
* `Function`
* String-based timer execution.

These APIs require careful handling when their input may contain untrusted data.

### 🖆 Vulnerable Example

```javascript
const params = new URLSearchParams(
  window.location.search
);

const message = params.get("message");

document.querySelector("#message").innerHTML = message;
```

The application treats the query parameter as HTML.

### 🖆 Secure Example

```javascript
const params = new URLSearchParams(
  window.location.search
);

const message = params.get("message");

document.querySelector("#message").textContent =
  message ?? "";
```

The browser displays the value as text.

### 🖆 DOM-Based XSS Data Flow

```mermaid
flowchart TD
    A["Untrusted Browser Data"] --> B["JavaScript Source"]
    B --> C["Client-Side Processing"]
    C --> D["DOM Sink"]
    D --> E{"Safe API or Contextual Handling?"}
    E -->|No| F["Potential DOM-Based XSS"]
    E -->|Yes| G["Safe DOM Rendering"]
```

# 🗁 Reflected vs Stored vs DOM-Based XSS

| Characteristic | Reflected XSS | Stored XSS | DOM-Based XSS |
|---|---|---|---|
| Primary location | Server response | Stored application content | Client-side JavaScript |
| Persistence | Usually not persistent | Persistent | Depends on the data source |
| Trigger | Crafted request | Viewing affected content | Client-side data processing |
| Common source | URL parameters | Comments and profiles | URL fragments and browser data |
| Common weakness | Unsafe server-side output | Unsafe stored-content rendering | Unsafe DOM manipulation |
| Main defense | Contextual output encoding | Safe rendering and sanitization | Safe DOM APIs |

These categories describe different attack paths. An application can contain more than one type of XSS vulnerability.

# 🗁 Understanding Browser Rendering Contexts

Output encoding must match the context where data is inserted.

A value safe for an HTML text node is not automatically safe inside JavaScript, CSS, or a URL.

### 🖆 HTML Text Context

Example:

```html
<p>USER_CONTENT</p>
```

Use HTML text encoding or safe text-rendering APIs.

For client-side JavaScript:

```javascript
element.textContent = userInput;
```

### 🖆 HTML Attribute Context

Example:

```html
<input value="USER_CONTENT">
```

Use an HTML template engine with proper attribute-context escaping.

Avoid dynamically constructing HTML attributes using string concatenation.

Also avoid inserting untrusted values into dangerous attributes such as inline event handlers.

### 🖆 JavaScript Context

Example:

```html
<script>
  const message = "USER_CONTENT";
</script>
```

Directly inserting user-controlled data into JavaScript source is dangerous.

Prefer transferring data through JSON responses or safe data attributes and reading it as data.

For example:

```javascript
const response = await fetch("/api/message");

const data = await response.json();

document.querySelector("#message").textContent =
  data.message;
```

### 🖆 URL Context

Example:

```html
<a href="USER_URL">Open link</a>
```

A URL must be validated according to the application's allowed schemes and destinations.

HTML encoding alone does not make a dangerous URL safe.

For example, applications should reject unexpected executable schemes when only ordinary web links are permitted.

### 🖆 CSS Context

Untrusted data should not be inserted directly into CSS source or style declarations.

Prefer controlled CSS classes and validated style values.

### 🖆 Context-Aware Encoding Summary

| Context | Recommended Approach |
|---|---|
| HTML text | HTML encoding or `textContent` |
| HTML attribute | Attribute-context encoding |
| JavaScript data | Avoid source interpolation; use safe data transfer |
| URL | Validate URL and allowed schemes |
| CSS | Avoid dynamic CSS source; validate permitted values |
| DOM rendering | Prefer safe DOM APIs |

# 🗁 Output Encoding

Output encoding transforms characters so that the browser interprets them as data rather than executable markup or syntax.

It is one of the most important XSS prevention techniques.

### 🖆 HTML Encoding

HTML encoding replaces special characters with their corresponding character references.

Common examples:

| Character | Encoded Representation |
|---|---|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |
| `"` | `&quot;` |
| `'` | `&#x27;` |

Example:

```text
Input:
<example>

Encoded:
&lt;example&gt;
```

The browser displays the encoded value as text rather than interpreting it as an HTML element.

### 🖆 Encoding vs Sanitization

These techniques serve different purposes.

| Technique | Purpose |
|---|---|
| Output encoding | Prevents data from changing the structure of the output context |
| HTML sanitization | Removes or restricts unsafe markup while preserving permitted HTML |
| Input validation | Restricts data to expected formats and values |

Do not treat these techniques as interchangeable.

### 🖆 When to Use Sanitization

If an application only needs ordinary text, do not allow HTML.

If an application intentionally supports formatted HTML, use a well-maintained HTML sanitization library with a restrictive allowlist.

For example, a rich-text editor might permit:

* Paragraphs.
* Headings.
* Lists.
* Bold and italic formatting.
* Approved links.

It should normally disallow:

* Script elements.
* Event-handler attributes.
* Dangerous URL schemes.
* Unnecessary embedded content.
* Unapproved HTML elements and attributes.

# 🗁 Safe DOM Manipulation

Modern frontend applications should use browser APIs that treat untrusted values as data.

### 🖆 Prefer textContent

Safe:

```javascript
const output = document.querySelector("#output");

output.textContent = userInput;
```

### 🖆 Avoid Unsafe innerHTML

Unsafe when populated with untrusted content:

```javascript
output.innerHTML = userInput;
```

`innerHTML` parses its input as HTML.

### 🖆 Use createElement

```javascript
const item = document.createElement("li");

item.textContent = userInput;

document.querySelector("#items").appendChild(item);
```

### 🖆 Use Framework Escaping

Modern frameworks generally provide safe default rendering for ordinary text.

For example, React escapes text values rendered through JSX:

```jsx
function Profile({ displayName }) {
  return <h1>{displayName}</h1>;
}
```

However, this protection does not apply universally to every API.

Be especially careful with:

* `dangerouslySetInnerHTML`.
* Direct DOM manipulation.
* Unsafe third-party components.
* Custom HTML rendering.
* Dynamic URL attributes.
* Untrusted data passed into other executable contexts.

### 🖆 React: Dangerous HTML Rendering

Avoid:

```jsx
function Comment({ html }) {
  return (
    <div
      dangerouslySetInnerHTML={{
        __html: html
      }}
    />
  );
}
```

If HTML rendering is an actual requirement, sanitize the content with a maintained HTML sanitizer and enforce a strict allowlist before rendering.

# 🗁 Content Security Policy (CSP)

Content Security Policy is a browser security mechanism that allows applications to restrict which resources may be loaded and which script execution mechanisms are permitted.

CSP provides defense in depth against XSS.

It is not a substitute for fixing unsafe rendering.

### 🖆 What CSP Can Restrict

* JavaScript sources.
* Stylesheet sources.
* Image sources.
* Font sources.
* Frame embedding.
* Form submission destinations.
* Object and plugin content.
* Certain forms of inline script execution.

### 🖆 Example CSP Policy

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
```

This policy establishes several restrictions:

| Directive | Purpose |
|---|---|
| `default-src 'self'` | Uses the application's origin as the default source |
| `script-src 'self'` | Restricts script sources to the application's origin |
| `object-src 'none'` | Blocks object and plugin content |
| `base-uri 'self'` | Restricts permitted base URLs |
| `frame-ancestors 'none'` | Prevents the application from being embedded in frames |

A production policy must account for the application's actual resource requirements.

### 🖆 Nonce-Based CSP

A nonce is a cryptographically random value generated for an individual response.

The server includes it in the CSP header and in the script elements authorized to execute.

Conceptual example:

```http
Content-Security-Policy: script-src 'nonce-RANDOM_PER_RESPONSE_VALUE'
```

Corresponding HTML:

```html
<script nonce="RANDOM_PER_RESPONSE_VALUE">
  // Authorized application script
</script>
```

The nonce must be unpredictable, generated securely, and unique per response.

Do not use a fixed nonce across requests.

### 🖆 CSP Reporting

CSP reporting allows browsers to report policy violations.

Applications can use these reports to identify:

* Unexpected script execution.
* Unauthorized resource loading.
* Incorrect policy configuration.
* Potential injection attempts.

CSP reporting should be configured with appropriate privacy and operational controls.

# 🗁 Cookie Security and XSS

Cookies are frequently used to store session identifiers and authentication-related information.

An XSS vulnerability may allow malicious JavaScript to perform actions through the victim's browser.

### 🖆 HttpOnly

The `HttpOnly` attribute prevents JavaScript from directly reading a cookie through browser APIs such as `document.cookie`.

Example:

```http
Set-Cookie: session=SESSION_VALUE; HttpOnly; Secure; SameSite=Lax; Path=/
```

This helps reduce direct cookie theft through JavaScript.

However, `HttpOnly` does not prevent malicious scripts from making authenticated requests through the victim's browser.

### 🖆 Secure

The `Secure` attribute restricts cookie transmission to secure connections.

### 🖆 SameSite

The `SameSite` attribute controls when cookies are included in cross-site requests.

It is particularly relevant to CSRF protection.

### 🖆 Important Distinction

| Security Control | Protection |
|---|---|
| HttpOnly | Prevents direct JavaScript access to the cookie |
| Secure | Restricts cookie transmission to HTTPS |
| SameSite | Controls cross-site cookie sending |
| CSP | Restricts certain browser resource and script execution behavior |
| Output encoding | Prevents untrusted data from becoming executable content |

No single cookie attribute eliminates XSS.

# 🗁 XSS Prevention in Backend Applications

Backend applications are responsible for controlling how data is returned to clients.

### 🖆 Express.js JSON Responses

For APIs, return structured JSON rather than dynamically constructed HTML whenever possible.

```javascript
app.get("/api/profile", async (req, res) => {
  const profile = await getProfile(req.user.id);

  res.json({
    displayName: profile.displayName,
    biography: profile.biography
  });
});
```

The frontend must still render these values safely.

JSON serialization does not automatically protect every later rendering context.

### 🖆 Server-Side Template Rendering

Use a maintained template engine that provides automatic contextual escaping.

Avoid unescaped output features for untrusted values.

Review template configuration and custom helpers carefully.

### 🖆 Input Validation

Validate expected formats at the application boundary.

Example:

```javascript
function validateDisplayName(value) {
  return (
    typeof value === "string" &&
    value.length > 0 &&
    value.length <= 100
  );
}
```

A display name may legitimately contain punctuation and international characters.

Do not use overly restrictive validation as a substitute for output encoding.

# 🗁 XSS Prevention in Modern Frontend Applications

Modern frontend frameworks reduce many common XSS risks through automatic escaping, but unsafe APIs and third-party integrations can reintroduce vulnerabilities.

### 🖆 React

Prefer JSX interpolation:

```jsx
function Message({ message }) {
  return <p>{message}</p>;
}
```

Avoid direct HTML injection.

### 🖆 Vue

Prefer ordinary interpolation:

```vue
<template>
  <p>{{ message }}</p>
</template>
```

Avoid `v-html` for untrusted content.

### 🖆 Angular

Angular provides contextual sanitization for many template bindings.

Avoid bypassing built-in security mechanisms without a clear, reviewed requirement.

Methods such as `bypassSecurityTrustHtml` require particular care.

### 🖆 General Frontend Rules

* Prefer text-rendering APIs.
* Avoid unsafe HTML insertion.
* Validate URL schemes.
* Sanitize permitted rich HTML.
* Avoid evaluating dynamic strings as JavaScript.
* Review third-party components.
* Use CSP as an additional security layer.
* Keep frontend dependencies updated.

# 🗁 XSS Testing and Detection

XSS testing should be performed only on systems that you own or are authorized to assess.

Testing should cover all locations where untrusted data enters the application and is later rendered.

### 🖆 Manual Testing

Inspect:

* Search results.
* User profiles.
* Comments and reviews.
* Messaging systems.
* Error messages.
* URL query parameters.
* URL fragments.
* Rich-text editor output.
* Client-side DOM updates.

Use harmless test strings to determine whether data is rendered as text or interpreted as markup.

### 🖆 Automated Security Testing

| Tool | Purpose |
|---|---|
| OWASP ZAP | Automated web application security testing |
| Burp Suite | Intercepting proxy and application testing |
| Semgrep | Static code analysis |
| CodeQL | Semantic source-code security analysis |
| Browser Developer Tools | Inspect DOM changes and script execution behavior |

Automated testing should be combined with manual code review because complex DOM-based and business-specific XSS issues may not be detected automatically.

### 🖆 Source and Sink Analysis

For DOM-based XSS, identify sources of untrusted data and determine whether they reach dangerous sinks.

| Sources | Potentially Dangerous Sinks |
|---|---|
| `location.search` | `innerHTML` |
| `location.hash` | `outerHTML` |
| `document.referrer` | `insertAdjacentHTML` |
| `window.name` | `document.write` |
| Browser storage | `eval` |
| External messages | `Function` |

A source-to-sink connection is a useful signal for security review, but the complete data flow and any intervening validation or sanitization must be evaluated.

### 🖆 XSS Testing Workflow

```mermaid
flowchart TD
    A["Define Authorized Testing Scope"] --> B["Identify Untrusted Inputs"]
    B --> C["Identify Rendering Locations"]
    C --> D["Inspect Output Context"]
    D --> E["Review Encoding and Sanitization"]
    E --> F["Perform Controlled Tests"]
    F --> G{"Unsafe Execution Possible?"}
    G -->|Yes| H["Document Vulnerability"]
    G -->|No| I["Record Test Results"]
    H --> J["Implement Remediation"]
    J --> K["Retest"]
```

# 🗁 Common XSS Mistakes

### 🖆 Encoding Only on Input

Applications sometimes encode user input when it is first received and then assume the stored value is safe everywhere.

This is unreliable because the same value may later appear in different contexts.

Prefer context-aware output encoding at the point of rendering.

### 🖆 Using HTML Sanitization for Ordinary Text

If an application only needs to display text, rendering through `textContent` or a properly escaped template is generally simpler and safer than allowing HTML.

### 🖆 Assuming JSON Is Automatically Safe

JSON is a data format, not a universal XSS defense.

Data returned through JSON can still become dangerous if inserted into the DOM using unsafe APIs.

### 🖆 Assuming CSP Fixes XSS

CSP provides additional browser-side restrictions, but vulnerable rendering logic must still be corrected.

### 🖆 Trusting Frontend Frameworks Completely

Frameworks provide useful defaults, but direct DOM manipulation, unsafe HTML APIs, and third-party components can bypass those protections.

### 🖆 Assuming HttpOnly Prevents XSS

HttpOnly protects direct access to the cookie value. It does not prevent injected scripts from interacting with the application through the browser.

### 🖆 Using Regular Expressions as an HTML Sanitizer

HTML has complex parsing rules. A custom regular-expression-based filter is not a reliable substitute for a maintained HTML sanitizer.

# 🗁 Secure XSS Architecture

A secure application should maintain clear boundaries between untrusted data and browser-executable content.

```mermaid
flowchart TD
    A["External Input"] --> B["Backend Validation"]
    B --> C["Business Logic"]
    C --> D["Database Storage"]
    D --> E["API or Template Response"]
    E --> F["Frontend Rendering"]
    F --> G["Context-Aware Encoding"]
    G --> H["Browser DOM"]

    I["HTML Sanitizer"] -.-> F
    J["Content Security Policy"] -.-> H
    K["Secure Cookie Attributes"] -.-> H
```

### 🖆 Security Responsibilities

| Layer | Responsibility |
|---|---|
| Backend | Validate data and apply business rules |
| Database | Store data without assuming it is safe HTML |
| API | Return structured data |
| Template engine | Apply contextual output escaping |
| Frontend | Use safe DOM APIs |
| Sanitization layer | Restrict permitted HTML when required |
| Browser policy | Enforce CSP restrictions |
| Session management | Protect authentication credentials |

# 🗁 XSS Incident Response

If an XSS vulnerability is discovered in a production application, remediation should address the vulnerable rendering path and any potential impact on affected users.

### 🖆 Immediate Investigation

* Identify affected pages and application components.
* Determine whether the issue is reflected, stored, or DOM-based.
* Identify affected user accounts and content records.
* Review application logs and relevant security telemetry.
* Determine whether unauthorized actions may have occurred.

### 🖆 Remediation

* Correct unsafe rendering operations.
* Apply context-aware output encoding.
* Sanitize permitted rich HTML.
* Remove or neutralize malicious stored content.
* Review similar rendering paths.
* Configure or strengthen CSP.
* Update vulnerable frontend dependencies.

### 🖆 Recovery

* Deploy the corrected application.
* Retest affected workflows.
* Review potentially compromised sessions and accounts.
* Invalidate sessions where compromise is suspected.
* Rotate exposed credentials or tokens when necessary.
* Monitor for repeated exploitation attempts.
* Document the incident and remediation.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Unsafe DOM Rendering

Review the following code:

```javascript
function renderProfile(profile) {
  document.querySelector("#profile").innerHTML = `
    <h2>${profile.name}</h2>
    <p>${profile.biography}</p>
  `;
}
```

Tasks:

* Identify the untrusted values.
* Explain why the rendering approach is unsafe.
* Rewrite the implementation using safe DOM APIs.
* Test the result using harmless HTML-like input.

### 🖆 Exercise: Build a Secure Comment System

Create a comment system with:

* User authentication.
* Comment submission.
* Database persistence.
* Comment retrieval.
* Safe frontend rendering.
* Comment editing and deletion.

Requirements:

* Store ordinary text without treating it as trusted HTML.
* Use safe rendering APIs.
* Validate comment length.
* Apply authorization to editing and deletion.
* Add automated tests for unsafe rendering.

### 🖆 Exercise: Implement Rich-Text Sanitization

Build a rich-text feature that supports a limited set of formatting elements.

Requirements:

* Define an HTML allowlist.
* Use a maintained HTML sanitizer.
* Restrict URL schemes.
* Reject event-handler attributes.
* Test nested and malformed markup.
* Verify that sanitized content remains safe when rendered.

### 🖆 Exercise: Configure Content Security Policy

Create a CSP policy for a small frontend application.

Requirements:

* Restrict scripts to trusted sources.
* Disable unnecessary object content.
* Restrict frame embedding.
* Use nonce-based inline script authorization if required.
* Configure CSP reporting.
* Test the policy without breaking legitimate application functionality.

# 🗁 Key Takeaways

* XSS occurs when untrusted content is interpreted as executable browser content.
* Reflected XSS involves unsafe request data returned in a response.
* Stored XSS involves unsafe persistent content displayed to users.
* DOM-based XSS involves unsafe client-side data processing and DOM operations.
* Output encoding must match the context where data is rendered.
* `textContent` is preferable to `innerHTML` for ordinary text.
* Rich HTML should be sanitized using a maintained library and a restrictive allowlist.
* Modern frontend frameworks provide useful protections, but unsafe APIs can bypass them.
* CSP adds defense in depth but does not replace secure rendering.
* HttpOnly protects direct cookie access but does not prevent all actions performed by injected scripts.
* XSS prevention requires secure backend and frontend development practices.

# 🗁 Further Reading

* [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
* [OWASP DOM Based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
* [OWASP Cross Site Scripting](https://owasp.org/www-community/attacks/xss/)
* [OWASP Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)
* [MDN – Cross-Site Scripting](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS)
* [MDN – Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)
* [DOMPurify](https://github.com/cure53/DOMPurify)
