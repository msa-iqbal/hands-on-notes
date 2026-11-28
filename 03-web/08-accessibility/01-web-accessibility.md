# Web Accessibility

Web accessibility is the practice of designing and developing websites and web applications so that people with different abilities can perceive, understand, navigate, and interact with them.

It ensures that digital content is accessible regardless of a person's physical, sensory, cognitive, or technological limitations.

Accessibility is commonly abbreviated as **a11y**. The abbreviation represents the letter `a`, eleven omitted letters, and the letter `y`.

Web accessibility covers more than screen readers. It includes keyboard navigation, readable content, visual contrast, understandable interactions, captions, accessible forms, and compatibility with assistive technologies.

# 🗁 Understanding Accessibility Needs

People interact with websites in different ways. Understanding these differences helps developers build interfaces that work for more users.

**Visual accessibility**

Users may experience blindness, low vision, color vision deficiencies, or light sensitivity.

Development considerations:

* Provide meaningful alternative text for images.
* Use sufficient text and interface contrast.
* Support browser zoom and text resizing.
* Ensure content works with screen readers.
* Avoid relying exclusively on color to communicate information.

**Auditory accessibility**

Users may experience deafness or hearing loss.

Development considerations:

* Provide captions for prerecorded videos.
* Provide transcripts for audio content.
* Offer visual alternatives for important sound notifications.
* Avoid making audio the only way to receive essential information.

**Motor accessibility**

Users may have limited mobility, difficulty with precise movements, or difficulty operating a mouse.

Development considerations:

* Support keyboard navigation.
* Provide sufficiently large interaction targets.
* Maintain logical focus order.
* Avoid mouse-only interactions.
* Allow users enough time to complete tasks.

**Cognitive accessibility**

Users may experience difficulties with memory, attention, reading, comprehension, or information processing.

Development considerations:

* Use clear and straightforward language.
* Keep navigation consistent.
* Make interactions predictable.
* Provide helpful instructions.
* Display understandable error messages.
* Avoid unnecessary visual and interaction complexity.

# 🗁 The POUR Principles

The Web Content Accessibility Guidelines (WCAG) organize accessibility around four fundamental principles known as POUR.

| Principle | Description |
| --- | --- |
| Perceivable | Information and interface elements must be presentable in ways users can perceive. |
| Operable | Interface components and navigation must be operable. |
| Understandable | Information and interface behavior must be understandable. |
| Robust | Content must work reliably with browsers and assistive technologies. |

**Perceivable**

Users must be able to access the information presented by a website.

Examples:

* Add alternative text to meaningful images.
* Provide captions for videos.
* Maintain sufficient color contrast.
* Provide text alternatives for visual information.

**Operable**

Users must be able to interact with the website through different input methods.

Examples:

* Support keyboard navigation.
* Provide visible focus indicators.
* Avoid keyboard traps.
* Make controls easy to activate.

**Understandable**

Users must be able to understand the content and predict how the interface behaves.

Examples:

* Use descriptive labels.
* Provide clear instructions.
* Keep navigation consistent.
* Explain form validation errors.

**Robust**

Content must remain compatible with different browsers, devices, and assistive technologies.

Examples:

* Use semantic HTML.
* Provide correct accessible names and roles.
* Use ARIA appropriately.
* Ensure custom controls expose their states and behavior.

# 🗁 Understanding Assistive Technologies

Assistive technologies help people interact with digital content when conventional interfaces are difficult or inaccessible.

Common examples include:

| Technology | Purpose |
| --- | --- |
| Screen readers | Convert interface information into speech or Braille output. |
| Screen magnifiers | Enlarge content for users with low vision. |
| Speech recognition | Allow users to control interfaces using voice commands. |
| Alternative keyboards | Provide different ways to enter information and navigate. |
| Switch devices | Allow interaction through switches or other adapted input devices. |
| Text-to-speech tools | Convert written content into spoken output. |

Developers should ensure that websites expose meaningful structure, labels, relationships, and interaction states so assistive technologies can interpret them correctly.

# 🗁 Understanding WCAG

**Web Content Accessibility Guidelines (WCAG)** are internationally recognized guidelines developed by the World Wide Web Consortium (W3C) through its Web Accessibility Initiative (WAI).

WCAG provides testable success criteria for evaluating web accessibility.

The guidelines are organized into three conformance levels.

| Level | Description |
| --- | --- |
| Level A | The minimum level of accessibility requirements. |
| Level AA | Addresses significant and common accessibility barriers. |
| Level AAA | Provides a higher level of accessibility requirements. |

Level AA is a common accessibility target for websites and web applications.

The current WCAG 2.2 recommendation includes additional success criteria beyond WCAG 2.1, including requirements related to focus visibility, dragging movements, and target size.

# 🗁 Accessibility and Semantic HTML

Semantic HTML provides meaning and structure to web content.

Browsers expose this information through accessibility APIs, allowing assistive technologies to understand the page.

For example:

```html
<header>
  <h1>Developer Documentation</h1>
</header>

<nav aria-label="Main navigation">
  <a href="/">Home</a>
  <a href="/guides">Guides</a>
  <a href="/about">About</a>
</nav>

<main>
  <article>
    <h2>Web Accessibility</h2>
    <p>
      Learn how to build accessible web applications.
    </p>
  </article>
</main>

<footer>
  <p>Developer Documentation</p>
</footer>
```

Semantic elements communicate the purpose of different regions.

Prefer native HTML elements instead of recreating their behavior with generic elements.

For example:

```html
<!-- Avoid -->
<div class="button" onclick="saveData()">
  Save
</div>

<!-- Prefer -->
<button type="button" onclick="saveData()">
  Save
</button>
```

The native button already provides keyboard interaction, focus behavior, and accessibility semantics.

# 🗁 Accessibility and Keyboard Navigation

Not every user operates a website using a mouse.

Keyboard accessibility allows users to navigate and interact using keys such as Tab, Shift, Enter, Space, Escape, and the arrow keys.

Important practices:

* All interactive elements should be keyboard-accessible.
* Focus should follow a logical order.
* Focus indicators should remain visible.
* Users should not become trapped inside components.
* Custom widgets should implement appropriate keyboard interactions.
* Dialogs and menus should manage focus correctly.

Native HTML controls should be preferred because they already provide much of the required keyboard behavior.

# 🗁 Accessibility and Screen Readers

Screen readers communicate interface information through speech or Braille.

They use semantic HTML and accessibility information such as:

* Element roles.
* Accessible names.
* Accessible descriptions.
* Element states.
* Relationships between elements.
* Document headings and landmarks.

For example:

```html
<button type="button" aria-label="Close dialog">
  ×
</button>
```

The accessible name communicates the purpose of the button even though its visible content is only a symbol.

Meaningful text should generally be preferred over unnecessary ARIA labels.

# 🗁 Accessibility and Color Contrast

Text and important interface elements must have sufficient contrast against their backgrounds.

For WCAG 2.2 Level AA:

| Content | Minimum contrast ratio |
| --- | ---: |
| Normal text | 4.5:1 |
| Large text | 3:1 |
| Essential non-text interface components | 3:1 |

Large text generally means at least 18pt regular or 14pt bold.

Color should not be the only way to communicate information.

For example, an invalid form field should include an understandable error message rather than relying exclusively on a red border.

# 🗁 Accessibility and Forms

Accessible forms help users understand what information is required and how to correct mistakes.

Important practices:

* Associate labels with their controls.
* Explain required fields.
* Provide useful validation messages.
* Identify errors in text.
* Group related controls appropriately.
* Preserve entered information when validation fails.
* Make form controls keyboard-accessible.

Example:

```html
<form>
  <div>
    <label for="email">
      Email Address
    </label>

    <input
      type="email"
      id="email"
      name="email"
      required
    >
  </div>

  <button type="submit">
    Subscribe
  </button>
</form>
```

# 🗁 Accessibility Testing

Accessibility testing identifies problems that prevent users from interacting with a website.

Testing should combine automated tools with manual evaluation.

**Automated testing**

Useful tools include:

* Lighthouse.
* axe DevTools.
* WAVE.
* Accessibility Insights.

These tools can identify many common problems, including missing accessible names, insufficient contrast, and certain structural issues.

**Manual testing**

Useful methods include:

* Navigate the entire website using only a keyboard.
* Test forms and interactive components.
* Inspect the accessibility tree.
* Test with screen readers.
* Check browser zoom and text resizing.
* Verify focus visibility and order.
* Review error messages and dynamic updates.

Automated testing cannot determine whether every interaction is understandable or whether alternative text accurately communicates an image's purpose.

# 🗁 Accessibility in the Development Workflow

Accessibility should be considered throughout the development lifecycle.

**During planning**

* Identify accessibility requirements.
* Consider different user interaction methods.
* Include accessibility in design specifications.

**During design**

* Establish accessible color palettes.
* Design visible focus indicators.
* Use readable typography.
* Create predictable layouts and interactions.

**During development**

* Use semantic HTML.
* Implement keyboard interactions.
* Provide accessible names and descriptions.
* Handle focus management.
* Support assistive technologies.

**During testing**

* Run automated accessibility checks.
* Perform keyboard testing.
* Test with screen readers.
* Review contrast and responsive behavior.

**Before release**

* Fix accessibility defects.
* Verify critical user journeys.
* Include accessibility checks in continuous integration where appropriate.

# 🗁 Common Accessibility Mistakes

| Mistake | Better approach |
| --- | --- |
| Using clickable `div` elements | Use native buttons or links. |
| Missing image alternatives | Provide meaningful `alt` text. |
| Removing focus outlines | Provide visible focus indicators. |
| Using color alone for errors | Include descriptive error messages. |
| Missing form labels | Associate labels with controls. |
| Using ARIA unnecessarily | Prefer semantic HTML. |
| Creating mouse-only interactions | Support keyboard and alternative input methods. |
| Using headings only for visual styling | Maintain meaningful heading structure. |
| Ignoring screen reader behavior | Test with assistive technologies. |
| Relying only on automated tools | Combine automated and manual testing. |

# 🗁 Official Resources

* WCAG: <https://www.w3.org/TR/WCAG22/>
* W3C Web Accessibility Initiative: <https://www.w3.org/WAI/>
* WAI Tutorials: <https://www.w3.org/WAI/tutorials/>
* ARIA Authoring Practices Guide: <https://www.w3.org/WAI/ARIA/apg/>
* MDN Accessibility: <https://developer.mozilla.org/en-US/docs/Web/Accessibility>

# 🗁 Summary

Web accessibility ensures that websites and applications can be used by people with different abilities and interaction requirements.

The essential concepts include:

* Understanding different accessibility needs.
* Applying the POUR principles.
* Following WCAG guidelines.
* Using semantic HTML.
* Supporting assistive technologies.
* Providing keyboard-accessible interactions.
* Maintaining readable content and sufficient contrast.
* Testing accessibility throughout development.

Building accessible applications is a continuous engineering responsibility, not a final styling or testing task.
