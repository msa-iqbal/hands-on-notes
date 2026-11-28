# Keyboard Navigation

**Keyboard Navigation** is the ability to navigate and interact with a website using a keyboard instead of a mouse or other pointing device.

It is an essential part of web accessibility because many users cannot operate a mouse or prefer keyboard-based interaction.

Keyboard navigation is particularly important for:

* People with motor disabilities.
* People who use alternative input devices.
* Screen reader users.
* Users with temporary physical limitations.
* Power users who prefer keyboard shortcuts.

An accessible website should allow users to reach and operate all interactive functionality using a keyboard, unless the underlying function inherently depends on a movement path rather than just its endpoints.

# 🗁 Common Keyboard Keys

Users rely on different keyboard keys to navigate and interact with web applications.

| Key | Typical behavior |
| --- | --- |
| Tab | Moves focus to the next focusable element. |
| Shift + Tab | Moves focus to the previous focusable element. |
| Enter | Activates links and buttons. |
| Space | Activates buttons and toggles checkboxes. |
| Arrow Keys | Navigate within certain widgets and controls. |
| Escape | Closes dialogs, menus, and other dismissible interfaces when supported. |
| Home | Moves to the beginning of certain lists or text fields, depending on context. |
| End | Moves to the end of certain lists or text fields, depending on context. |

The exact keyboard behavior depends on the element and interaction pattern.

# 🗁 Understanding Focus

**Focus** identifies the element that currently receives keyboard input.

For example, when a user presses Tab, the browser moves focus to the next eligible element.

Common focusable elements include:

* Links.
* Buttons.
* Form controls.
* Elements with a valid `tabindex` value.
* Certain browser-provided interactive controls.

A focused element may receive keyboard events and expose its focused state to assistive technologies.

# 🗁 Sequential Focus Navigation

Sequential focus navigation is the process of moving through focusable elements using Tab and Shift + Tab.

Example:

```html
<a href="/">Home</a>

<a href="/about">About</a>

<button type="button">
  Save
</button>

<input type="text" placeholder="Enter your name">
```

The expected navigation order follows the document's sequential focus order, which is generally based on the order of elements in the DOM.

Users should be able to move forward and backward through interactive controls without encountering unexpected jumps.

# 🗁 The tabindex Attribute

The `tabindex` attribute controls whether an element participates in keyboard focus navigation and how it can receive programmatic focus.

Common values include:

| Value | Behavior |
| --- | --- |
| `0` | Makes an element focusable in the normal sequential focus order. |
| `-1` | Allows programmatic focus but excludes the element from sequential Tab navigation. |
| Positive integer | Places an element in a priority-based sequential focus order. |

**tabindex="0"**

Use `tabindex="0"` when a custom element needs to participate in normal keyboard navigation.

```html
<div tabindex="0">
  Focusable content
</div>
```

However, making a generic element focusable does not automatically provide the keyboard behavior or semantics of a button.

**tabindex="-1"**

Use `tabindex="-1"` when an element needs to receive focus programmatically.

```html
<h2 id="results" tabindex="-1">
  Search Results
</h2>
```

```javascript
document.querySelector("#results").focus();
```

This is useful for moving focus to headings, error summaries, and dynamically displayed content.

**Positive tabindex**

```html
<button tabindex="2">Second</button>
<button tabindex="1">First</button>
<button tabindex="3">Third</button>
```

Positive values create a focus order that can differ from the natural document order.

Avoid positive `tabindex` values in ordinary application development because they make focus order difficult to maintain and understand.

# 🗁 Native Keyboard Accessibility

HTML provides built-in keyboard behavior for native interactive elements.

Examples include:

**Anchor**

```html
<a href="/documentation">
  Documentation
</a>
```

Users can focus the link with Tab and activate it with Enter.

**Button**

```html
<button type="button">
  Submit
</button>
```

Users can activate the button with Enter or Space.

**Checkbox**

```html
<label>
  <input type="checkbox" name="subscribe">
  Subscribe to updates
</label>
```

Users can toggle the checkbox with Space.

**Radio Buttons**

```html
<fieldset>
  <legend>Choose a plan</legend>

  <label>
    <input type="radio" name="plan" value="basic">
    Basic
  </label>

  <label>
    <input type="radio" name="plan" value="premium">
    Premium
  </label>
</fieldset>
```

Radio buttons with the same name generally behave as one group in sequential keyboard navigation, with arrow keys used to change the selection.

Prefer native elements instead of recreating their behavior with generic HTML elements.

# 🗁 Keyboard Focus Indicators

A focus indicator visually identifies the currently focused element.

Browsers usually provide a default focus outline.

Example:

```css
button:focus {
  outline: 2px solid blue;
  outline-offset: 3px;
}
```

A focus indicator helps keyboard users understand where they are on the page.

Avoid removing focus outlines without providing a visible replacement.

```css
/* Avoid */
button:focus {
  outline: none;
}
```

A better approach is to style focus states explicitly.

```css
button:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 3px;
}
```

# 🗁 :focus and :focus-visible

CSS provides different pseudo-classes for styling focused elements.

**:focus**

Matches an element whenever it has focus.

```css
input:focus {
  border-color: blue;
}
```

**:focus-visible**

Matches a focused element when the browser determines that a visible focus indicator should be presented.

```css
button:focus-visible {
  outline: 3px solid blue;
}
```

`:focus-visible` is particularly useful because it allows developers to provide keyboard-focused styling without necessarily displaying the same indicator for every pointer interaction.

Do not assume that `:focus-visible` is equivalent to checking whether the user pressed Tab. Browsers use heuristics to determine when it matches.

# 🗁 Focus Order

Focus order describes the sequence in which users move through focusable elements.

A logical focus order should generally follow the visual and structural reading order.

Example:

```html
<header>
  <a href="/">Logo</a>

  <nav>
    <a href="/home">Home</a>
    <a href="/about">About</a>
  </nav>
</header>

<main>
  <h1>Contact Us</h1>

  <form>
    <label for="name">Name</label>
    <input id="name" name="name">

    <label for="email">Email</label>
    <input id="email" name="email">

    <button type="submit">Send</button>
  </form>
</main>
```

The DOM order provides a sensible navigation sequence.

Avoid CSS techniques that visually rearrange interactive content into an order that conflicts with the underlying DOM order.

# 🗁 Skip Navigation Links

A skip link allows users to bypass repeated navigation and move directly to the main content.

This is especially useful for keyboard and screen reader users.

```html
<a href="#main-content" class="skip-link">
  Skip to main content
</a>

<header>
  <nav aria-label="Main navigation">
    <a href="/">Home</a>
    <a href="/services">Services</a>
    <a href="/contact">Contact</a>
  </nav>
</header>

<main id="main-content">
  <h1>Welcome</h1>
  <p>Main page content.</p>
</main>
```

```css
.skip-link {
  position: absolute;
  top: 10px;
  left: 10px;
  z-index: 1000;
  padding: 10px 16px;
  background: #111827;
  color: white;
  transform: translateY(-200%);
}

.skip-link:focus {
  transform: translateY(0);
}
```

The link becomes visible when it receives keyboard focus.

For interfaces with sticky headers or complex layouts, ensure the destination is not hidden behind other content.

# 🗁 Keyboard Accessibility for Custom Controls

Custom controls often require additional keyboard behavior.

Consider a custom button implemented using a `div`.

```html
<div class="custom-button" onclick="saveData()">
  Save
</div>
```

This element is not automatically keyboard-accessible.

A native button is preferable:

```html
<button type="button" onclick="saveData()">
  Save
</button>
```

If a custom element is genuinely necessary, developers must provide appropriate semantics, focusability, and keyboard interaction.

Example:

```html
<div
  role="button"
  tabindex="0"
  id="custom-button"
>
  Save
</div>
```

```javascript
const button = document.querySelector("#custom-button");

function activateButton() {
  saveData();
}

button.addEventListener("click", activateButton);

button.addEventListener("keydown", (event) => {
  if (event.key === "Enter" || event.key === " ") {
    event.preventDefault();
    activateButton();
  }
});
```

This example illustrates the additional work required to imitate native button behavior. In production, using an actual `<button>` is more reliable.

# 🗁 Keyboard Navigation for Dropdown Menus

Native HTML controls should be preferred whenever they meet the requirement.

For example:

```html
<label for="country">
  Select Country
</label>

<select id="country" name="country">
  <option value="bd">Bangladesh</option>
  <option value="us">United States</option>
  <option value="uk">United Kingdom</option>
</select>
```

The browser provides keyboard interaction for the select element.

Custom dropdown widgets need a deliberate keyboard interaction model, including:

* Opening and closing the dropdown.
* Moving through available options.
* Selecting an option.
* Exposing the selected state.
* Managing focus correctly.

The WAI-ARIA Authoring Practices Guide provides recommended interaction patterns for custom widgets.

# 🗁 Keyboard Navigation for Dialogs

A modal dialog should provide a controlled keyboard interaction experience.

When a modal dialog opens:

* Move focus into the dialog.
* Keep keyboard focus within the modal while it is active.
* Support an appropriate method of closing it.
* Restore focus to the element that opened it when the dialog closes.

Native HTML `<dialog>` with `showModal()` provides built-in modal behavior.

```html
<button id="open-dialog" type="button">
  Open Dialog
</button>

<dialog id="dialog">
  <h2>Confirm Action</h2>

  <p>Do you want to continue?</p>

  <button id="close-dialog" type="button">
    Close
  </button>
</dialog>
```

```javascript
const dialog = document.querySelector("#dialog");
const openButton = document.querySelector("#open-dialog");
const closeButton = document.querySelector("#close-dialog");

openButton.addEventListener("click", () => {
  dialog.showModal();
});

closeButton.addEventListener("click", () => {
  dialog.close();
});
```

The browser manages modal focus behavior and restores focus when the dialog closes.

For custom dialogs, developers must implement equivalent focus management and keyboard behavior.

# 🗁 Keyboard Traps

A keyboard trap occurs when a user cannot move keyboard focus away from an element or component through normal keyboard interaction.

For example, a poorly implemented modal may prevent users from reaching its close button or returning to the rest of the page.

Avoid:

* Capturing Tab without a valid reason.
* Preventing Escape from closing dismissible interfaces without justification.
* Creating custom widgets that do not support expected navigation.
* Keeping focus inside a component after it has been closed.

Modal dialogs are a special case: keeping focus within an active modal is intentional, provided users can operate and dismiss the dialog.

# 🗁 Keyboard Accessibility for SPA Applications

Single-page applications often update content without loading a new document.

Examples include:

* Client-side routing.
* Dynamic search results.
* Form validation.
* Tab interfaces.
* Dialogs.
* Expandable panels.

These updates can create focus-management problems.

For example, after client-side navigation, the browser may leave focus on the navigation link even though the main page content has changed.

A common solution is to move focus to the new page heading.

```html
<main>
  <h1 id="page-title" tabindex="-1">
    Dashboard
  </h1>
</main>
```

```javascript
const pageTitle = document.querySelector("#page-title");

pageTitle.focus();
```

Focus management should be intentional. Do not move focus unexpectedly during ordinary content updates.

# 🗁 Keyboard Accessibility Testing

Keyboard testing should be part of the regular development process.

A basic testing procedure:

* Reload the page.
* Do not use the mouse.
* Press Tab to move forward through interactive elements.
* Press Shift + Tab to move backward.
* Use Enter and Space to activate controls.
* Use arrow keys where the interaction pattern requires them.
* Press Escape to close applicable dialogs and menus.
* Verify that focus indicators are visible.
* Confirm that no component creates an unintended keyboard trap.
* Complete important user journeys using only the keyboard.

Also test:

* Forms and validation.
* Navigation menus.
* Dialogs.
* Dropdowns.
* Custom widgets.
* Dynamic page navigation.
* Responsive layouts.

# 🗁 Common Keyboard Accessibility Mistakes

| Mistake | Better approach |
| --- | --- |
| Using clickable `div` elements | Use native buttons or links. |
| Removing focus outlines | Provide clear visible focus indicators. |
| Using positive `tabindex` values | Prefer natural document order. |
| Creating mouse-only interactions | Support keyboard interaction. |
| Ignoring focus after navigation | Manage focus intentionally. |
| Creating keyboard traps | Ensure users can leave components. |
| Rearranging content visually without considering DOM order | Keep visual and keyboard order understandable. |
| Forgetting skip links on complex pages | Provide a way to bypass repeated navigation. |
| Implementing custom controls without keyboard behavior | Follow established interaction patterns. |

# 🗁 Best Practices

* Use native HTML interactive elements whenever possible.
* Ensure all functionality is available through a keyboard.
* Maintain a logical focus order.
* Provide visible focus indicators.
* Use `:focus-visible` for appropriate focus styling.
* Avoid positive `tabindex` values.
* Use `tabindex="-1"` for intentional programmatic focus targets.
* Provide skip navigation links on pages with repeated navigation.
* Manage focus when opening and closing dialogs.
* Restore focus after dismissing modal interfaces.
* Avoid unintended keyboard traps.
* Test complete workflows without a mouse.
* Follow established keyboard interaction patterns for custom widgets.

# 🗁 Summary

Keyboard navigation allows users to operate web applications without relying on a mouse.

Important concepts:

* **Focus:** Identifies the element currently receiving keyboard input.
* **Tab and Shift + Tab:** Navigate sequentially through focusable elements.
* **tabindex:** Controls sequential and programmatic focus behavior.
* **Focus Indicators:** Show users which element currently has focus.
* **Focus Order:** Defines the logical sequence of keyboard navigation.
* **Skip Links:** Allow users to bypass repeated navigation.
* **Keyboard Traps:** Prevent users from moving focus away from a component.
* **Focus Management:** Ensures focus moves appropriately during dynamic interactions.

Keyboard accessibility is fundamental to WCAG compliance and should be considered in every interactive component, from simple buttons to complex application interfaces.
