# WCAG Basics

**WCAG (Web Content Accessibility Guidelines)** is a set of internationally recognized guidelines for making web content accessible to people with disabilities.

WCAG is developed by the **World Wide Web Consortium (W3C)** through its Web Accessibility Initiative (WAI).

It provides recommendations and testable success criteria that developers, designers, content authors, and organizations can use to evaluate and improve web accessibility.

WCAG applies to:

* Websites.
* Web applications.
* Mobile web experiences.
* Digital documents.
* User interfaces.
* Web-based interactive content.

The guidelines address different accessibility needs, including visual, auditory, motor, and cognitive disabilities.

# 🗁 WCAG Versions

WCAG has evolved through multiple versions to address changing web technologies and accessibility requirements.

| Version | Description |
| --- | --- |
| WCAG 1.0 | The original accessibility guidelines, published in 1999. |
| WCAG 2.0 | Introduced the four foundational accessibility principles in 2008. |
| WCAG 2.1 | Added success criteria addressing mobile accessibility, low vision, and cognitive accessibility in 2018. |
| WCAG 2.2 | Added further requirements for focus appearance, dragging movements, target sizes, and other accessibility needs in 2023. |

WCAG 2.2 is the latest published WCAG 2.x recommendation.

WCAG 2.2 is backward-compatible with WCAG 2.1 and 2.0 in the sense that content conforming to WCAG 2.2 also satisfies the requirements of those earlier versions.

WCAG 3.0 is a separate developing initiative and should not be treated as a finalized replacement for WCAG 2.2.

# 🗁 The Four WCAG Principles

WCAG is organized around four fundamental principles known as **POUR**.

<escape>POUR</escape> stands for:

* Perceivable.
* Operable.
* Understandable.
* Robust.

# 🗁 Perceivable

Information and user interface components must be presented in ways users can perceive.

Users must be able to identify and understand the information presented by a website, even when they cannot perceive it through a particular sensory channel.

Important considerations:

* Provide text alternatives for meaningful images.
* Provide captions for prerecorded audio in video.
* Provide alternatives for audio-only and video-only content.
* Ensure sufficient color contrast.
* Support text resizing.
* Avoid relying exclusively on color.
* Maintain meaningful content structure.

**Example: Image Alternative Text**

```html
<img
  src="developer.jpg"
  alt="Developer working on a laptop"
>
```

The alternative text communicates the image's meaning to users who cannot see it.

**Example: Form Error Identification**

```html
<label for="email">
  Email Address
</label>

<input
  type="email"
  id="email"
  aria-invalid="true"
  aria-describedby="email-error"
>

<p id="email-error">
  Please enter a valid email address.
</p>
```

The error is communicated through text rather than color alone.

# 🗁 Operable

User interface components and navigation must be operable.

Users must be able to interact with the website through different input methods.

Important considerations:

* Support keyboard navigation.
* Provide visible focus indicators.
* Avoid keyboard traps.
* Give users sufficient time to complete tasks.
* Avoid content that can trigger seizures.
* Provide understandable navigation.
* Make interactive targets accessible.

**Example: Keyboard-Accessible Button**

```html
<button type="button">
  Save Changes
</button>
```

Native buttons support keyboard interaction without requiring custom JavaScript.

**Example: Skip Navigation Link**

```html
<a href="#main-content">
  Skip to main content
</a>

<nav aria-label="Main navigation">
  <a href="/">Home</a>
  <a href="/about">About</a>
</nav>

<main id="main-content">
  <h1>Welcome</h1>
</main>
```

A skip link allows keyboard users to bypass repeated navigation and move directly to the main content.

# 🗁 Understandable

Information and interface behavior must be understandable.

Users should be able to read content, understand instructions, and predict how interactive components behave.

Important considerations:

* Use clear and readable language.
* Maintain consistent navigation.
* Provide meaningful labels.
* Explain form requirements.
* Identify errors clearly.
* Avoid unexpected context changes.
* Help users correct mistakes.

**Example: Clear Form Label**

```html
<label for="username">
  Username
</label>

<input
  type="text"
  id="username"
  name="username"
  autocomplete="username"
>
```

The label clearly communicates what information is expected.

# 🗁 Robust

Content must be robust enough to work with different browsers, technologies, and assistive tools.

Important considerations:

* Use valid semantic HTML.
* Provide correct accessible names and roles.
* Ensure custom controls expose their states.
* Avoid conflicting accessibility attributes.
* Use ARIA according to its specifications.
* Test with different assistive technologies.

**Example: Semantic Interactive Element**

```html
<button
  type="button"
  aria-expanded="false"
>
  Show Details
</button>
```

The button exposes its expanded state through an accessibility attribute.

JavaScript must update that state when the associated content is opened or closed.

# 🗁 WCAG Conformance Levels

WCAG defines three conformance levels.

| Level | Meaning |
| --- | --- |
| A | Minimum accessibility requirements. |
| AA | Addresses significant and common accessibility barriers. |
| AAA | Highest conformance level, with more demanding requirements. |

**Level A**

Level A contains foundational accessibility requirements.

Examples:

* Provide text alternatives for meaningful non-text content.
* Make functionality available through a keyboard.
* Avoid content that causes seizures above specified thresholds.
* Provide descriptive page titles.

**Level AA**

Level AA adds requirements that improve accessibility for a broader range of users.

Examples:

* Meet minimum text contrast requirements.
* Support text resizing.
* Provide visible keyboard focus.
* Maintain consistent navigation.
* Provide captions for prerecorded synchronized media.

**Level AAA**

Level AAA contains more demanding requirements.

Examples:

* Higher contrast ratios.
* More extensive alternatives for multimedia.
* Additional readability and navigation requirements.

AAA is not always achievable for every type of content or appropriate as a universal requirement for an entire website.

# 🗁 WCAG Success Criteria

A **success criterion** is a testable requirement used to determine whether web content meets a particular accessibility requirement.

Each success criterion belongs to:

* One of the four POUR principles.
* A guideline within that principle.
* A conformance level: A, AA, or AAA.

For example:

| Success Criterion | Requirement | Level |
| --- | --- | --- |
| 1.1.1 Non-text Content | Provide text alternatives for non-text content. | A |
| 1.3.1 Info and Relationships | Make information and relationships programmatically determinable. | A |
| 1.4.3 Contrast (Minimum) | Maintain minimum text contrast. | AA |
| 2.1.1 Keyboard | Make functionality operable through a keyboard. | A |
| 2.4.7 Focus Visible | Make keyboard focus visible. | AA |
| 3.3.1 Error Identification | Identify input errors in text. | A |
| 4.1.2 Name, Role, Value | Expose appropriate name, role, and value information for user interface components. | A |

Success criteria provide measurable requirements rather than vague recommendations.

# 🗁 WCAG Success Criterion Numbering

WCAG uses a hierarchical numbering system.

For example:

`1.4.3 Contrast (Minimum)`

The numbers represent:

* `1`: Perceivable principle.
* `4`: Distinguishable guideline.
* `3`: Specific success criterion.

Another example:

`2.1.1 Keyboard`

This belongs to:

* `2`: Operable principle.
* `1`: Keyboard Accessible guideline.
* `1`: Keyboard success criterion.

This numbering makes it easier to identify and reference specific accessibility requirements.

# 🗁 Important WCAG 2.2 Requirements

WCAG 2.2 introduced additional success criteria that address common accessibility barriers.

Some important additions include:

| Success Criterion | Level | Purpose |
| --- | --- | --- |
| 2.4.11 Focus Not Obscured (Minimum) | AA | Ensure focused components are not entirely hidden by author-created content. |
| 2.4.12 Focus Not Obscured (Enhanced) | AAA | Ensure focused components are not obscured by author-created content. |
| 2.4.13 Focus Appearance | AAA | Define minimum requirements for focus indicator appearance. |
| 2.5.7 Dragging Movements | AA | Provide a single-pointer alternative to dragging movements. |
| 2.5.8 Target Size (Minimum) | AA | Provide sufficiently large pointer targets or qualifying spacing. |
| 3.2.6 Consistent Help | A | Keep repeated help mechanisms in a consistent relative order. |
| 3.3.7 Redundant Entry | A | Avoid requiring users to re-enter information they have already provided during the same process, subject to exceptions. |
| 3.3.8 Accessible Authentication (Minimum) | AA | Avoid unnecessary cognitive function tests during authentication, subject to exceptions. |
| 3.3.9 Accessible Authentication (Enhanced) | AAA | Apply stronger requirements to authentication processes. |

WCAG 2.2 also removed success criterion 4.1.1 Parsing from the conformance requirements because it was considered obsolete for modern web technologies.

# 🗁 Understanding WCAG Conformance

A website conforms to WCAG at a particular level only when all applicable requirements for that level are satisfied.

Conformance is not determined by passing a percentage of automated accessibility checks.

WCAG conformance also considers:

* Complete web pages.
* Complete processes.
* Accessibility-supported technologies.
* Non-interference requirements.
* Content that is part of the page and its user experience.

For example, if a checkout process contains multiple pages, accessibility must be considered across the complete process rather than evaluating only the first page.

# 🗁 Accessibility-Supported Technologies

WCAG requires content to rely on technologies in ways that are compatible with assistive technologies.

A feature should not depend on a technology being used in an inaccessible way.

For example, a custom JavaScript widget should expose its role, accessible name, state, and keyboard behavior correctly.

Native HTML controls are generally the most reliable starting point because browsers already provide their accessibility semantics and interaction behavior.

# 🗁 WCAG Testing Methods

WCAG conformance requires evaluating both technical behavior and the actual user experience.

**Automated Testing**

Tools can identify common issues such as:

* Missing accessible names.
* Missing image alternatives.
* Insufficient contrast.
* Invalid ARIA attributes.
* Some structural problems.

Useful tools:

* Lighthouse.
* axe DevTools.
* WAVE.
* Accessibility Insights.

**Manual Testing**

Manual evaluation is necessary for requirements that automated tools cannot reliably verify.

Examples:

* Navigate the complete interface using only a keyboard.
* Verify that focus is visible and not obscured.
* Check whether alternative text communicates the correct meaning.
* Test with screen readers.
* Verify that form instructions and error messages are understandable.
* Check whether custom interactions behave predictably.

**Assistive Technology Testing**

Test with commonly used assistive technologies:

* NVDA on Windows.
* JAWS on Windows.
* VoiceOver on Apple platforms.
* TalkBack on Android.

Testing should consider the browsers and assistive technology combinations relevant to the application's users.

# 🗁 WCAG Implementation Checklist

Use this checklist when evaluating a web application.

**Perceivable**

* [ ] Meaningful images have appropriate alternative text.
* [ ] Decorative images are ignored by assistive technologies.
* [ ] Videos provide required captions.
* [ ] Text has sufficient contrast.
* [ ] Content does not rely exclusively on color.
* [ ] Text can be resized without losing functionality.
* [ ] Content has meaningful structure.

**Operable**

* [ ] Interactive elements work with a keyboard.
* [ ] Keyboard focus is visible.
* [ ] Focus is not obscured.
* [ ] There are no keyboard traps.
* [ ] Navigation is understandable.
* [ ] Interactive targets meet applicable size requirements.
* [ ] Users have sufficient time to complete tasks.

**Understandable**

* [ ] Page language is identified.
* [ ] Form controls have meaningful labels.
* [ ] Instructions are clear.
* [ ] Errors are identified and explained.
* [ ] Navigation is consistent.
* [ ] Interactions behave predictably.

**Robust**

* [ ] Semantic HTML is used appropriately.
* [ ] Interactive controls expose accessible names and roles.
* [ ] Component states are communicated correctly.
* [ ] ARIA attributes are used appropriately.
* [ ] Important interactions work with assistive technologies.

# 🗁 Official WCAG Resources

* WCAG 2.2: <https://www.w3.org/TR/WCAG22/>
* WCAG Overview: <https://www.w3.org/WAI/standards-guidelines/wcag/>
* WCAG Understanding Documents: <https://www.w3.org/WAI/WCAG22/Understanding/>
* WCAG Quick Reference: <https://www.w3.org/WAI/WCAG22/quickref/>
* W3C Accessibility Tutorials: <https://www.w3.org/WAI/tutorials/>

# 🗁 Summary

WCAG provides a structured and testable framework for improving web accessibility.

Important concepts:

* **WCAG:** International guidelines for accessible web content.
* **POUR:** The four foundational accessibility principles.
* **Conformance Levels:** A, AA, and AAA.
* **Guidelines:** Organize accessibility requirements within each principle.
* **Success Criteria:** Define testable accessibility requirements.
* **Conformance:** Requires satisfying all applicable requirements at the selected level.
* **Accessibility Testing:** Combines automated tools, manual evaluation, and assistive technology testing.

For most general-purpose web applications, WCAG 2.2 Level AA is a useful engineering target. Actual legal obligations depend on the applicable jurisdiction and sector.
