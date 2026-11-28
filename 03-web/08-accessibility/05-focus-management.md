# Focus Management

Focus management is the practice of controlling and maintaining keyboard focus as users interact with a web application.

Focus determines which element receives keyboard input and where assistive technologies direct their interaction. Proper focus management helps users navigate interfaces predictably, especially when content changes dynamically or when applications use dialogs, menus, tabs, and client-side routing.

Focus management is particularly important for:

* Keyboard-only users.
* Screen reader users.
* Users with motor disabilities.
* Users navigating single-page applications (SPAs).
* Users interacting with dynamically updated interfaces.

The primary objective is to keep focus visible, meaningful, and consistent with the user's expectations.

# 🗁 Understanding DOM Focus

An element has focus when it is the current target for keyboard interaction.

In a browser, the currently focused element can be accessed through `document.activeElement`.

```javascript
console.log(document.activeElement);
```

For example, when a user focuses an input field, that input becomes the active element.

```html
<input type="text" placeholder="Enter your name">
```

```javascript
const activeElement = document.activeElement;

console.log(activeElement);
```

# 🗁 Programmatically Moving Focus

JavaScript provides the `focus()` method to move focus to an element.

```javascript
const input = document.querySelector("input");

input.focus();
```

This is useful when:

* Opening a dialog.
* Displaying a form validation error.
* Navigating to a new page in an SPA.
* Opening an interface that requires immediate keyboard interaction.

An element generally needs to be focusable before it can receive programmatic focus.

For example, headings and ordinary containers are not normally included in sequential keyboard navigation. They can receive programmatic focus by using `tabindex="-1"`.

```html
<h1 tabindex="-1">Account Settings</h1>
```

```javascript
const heading = document.querySelector("h1");

heading.focus();
```

`tabindex="-1"` allows programmatic focus without adding the element to the normal Tab sequence.

# 🗁 Removing Focus

The `blur()` method removes focus from an element.

```javascript
const input = document.querySelector("input");

input.blur();
```

Use `blur()` only when removing focus is part of an intentional interaction.

Avoid using it as a general technique for managing focus. Removing focus without providing a meaningful destination can leave keyboard users disoriented or return focus to an unexpected location.

# 🗁 Understanding Tabindex

The `tabindex` attribute controls whether an element can receive focus and how it participates in sequential keyboard navigation.

**Common values:**

| Value | Behavior |
| --- | --- |
| `0` | Includes the element in normal document-order keyboard navigation. |
| `-1` | Allows programmatic focus but excludes it from sequential Tab navigation. |
| Positive integer | Places the element in a custom sequential focus order. |

Example:

```html
<button>Normal button</button>

<div tabindex="0">Focusable container</div>

<h2 tabindex="-1">Programmatic focus target</h2>
```

Positive `tabindex` values should generally be avoided.

They create a focus order that can differ from the visual and DOM order, making navigation difficult to understand and maintain.

Prefer native interactive elements such as:

* `<button>`
* `<a>`
* `<input>`
* `<select>`
* `<textarea>`

Use `tabindex="0"` for custom interactive elements only when necessary, and implement their expected keyboard behavior.

# 🗁 Maintaining Logical Focus Order

Focus order should follow the logical reading and interaction sequence of the page.

For example:

```html
<header>
  <a href="/">Home</a>
  <a href="/about">About</a>
</header>

<main>
  <h1>Dashboard</h1>

  <button>Create Project</button>
  <button>View Projects</button>
</main>
```

The browser follows the DOM order when navigating these interactive elements with the Tab key.

A logical focus order should:

* Follow the meaningful reading sequence.
* Match the visual arrangement as closely as practical.
* Avoid unexpected jumps between unrelated controls.
* Keep interactive elements reachable.
* Preserve a predictable navigation experience after dynamic updates.

CSS visual reordering does not automatically change the DOM or keyboard focus order.

Avoid using CSS positioning or positive `tabindex` values to create a focus sequence that conflicts with the underlying document structure.

# 🗁 Focus Styling and Visibility

Users need to identify which element currently has keyboard focus.

The CSS `:focus` pseudo-class matches an element when it receives focus.

```css
button:focus {
  outline: 3px solid blue;
  outline-offset: 3px;
}
```

The `:focus-visible` pseudo-class allows browsers to display focus indicators when they determine that a visible indicator is appropriate, commonly during keyboard navigation.

```css
button:focus-visible {
  outline: 3px solid blue;
  outline-offset: 3px;
}
```

A useful approach is to provide a visible indicator for all focused controls while allowing browser heuristics to determine when a prominent indicator should appear.

```css
:focus {
  outline: 2px solid transparent;
}

:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 3px;
}
```

Do not remove outlines without providing an accessible alternative.

A good focus indicator should:

* Have sufficient contrast against adjacent colors.
* Be visually distinguishable from the unfocused state.
* Remain visible while the element has focus.
* Avoid being clipped by containers.
* Avoid being hidden behind sticky headers, overlays, or other content.

WCAG 2.2 includes additional requirements related to focus appearance and focus not being obscured. In particular, Focus Not Obscured (Minimum) is covered by Success Criterion 2.4.11, and Focus Appearance is covered by 2.4.13 at Level AAA.

# 🗁 Managing Focus in Modals and Dialogs

Dialogs create a temporary interaction context.

When a modal opens, keyboard focus should move into the dialog. Users should be able to interact with its controls without accidentally navigating to the background page.

A modal dialog generally needs the following behavior:

* Move focus to an appropriate element when opened.
* Keep keyboard navigation within the modal.
* Support closing through an accessible close control.
* Support Escape when appropriate.
* Restore focus to the element that opened it when closed, if that element still exists and is available.

**Native HTML dialog**

The HTML `<dialog>` element provides built-in modal behavior through `showModal()`.

```html
<button id="open-dialog">Open Dialog</button>

<dialog id="confirm-dialog" aria-labelledby="dialog-title">
  <h2 id="dialog-title">Confirm Action</h2>

  <p>Are you sure you want to continue?</p>

  <button id="confirm-action">Confirm</button>
  <button id="close-dialog">Cancel</button>
</dialog>
```

```javascript
const dialog = document.querySelector("#confirm-dialog");
const openButton = document.querySelector("#open-dialog");
const closeButton = document.querySelector("#close-dialog");

openButton.addEventListener("click", () => {
  dialog.showModal();
});

closeButton.addEventListener("click", () => {
  dialog.close();
});
```

A modal opened using `showModal()`:

* Places the dialog in the browser's top layer.
* Makes the rest of the document inert for user interaction.
* Provides built-in modal focus behavior.
* Supports closing through the Escape key by default.

The browser also manages focus restoration when the dialog closes under normal circumstances.

For more complex dialogs, explicitly choose the initial focus target according to the content and interaction.

For example:

```html
<dialog id="edit-dialog" aria-labelledby="edit-title">
  <h2 id="edit-title">Edit Profile</h2>

  <label>
    Name
    <input id="profile-name" type="text">
  </label>

  <button id="save-profile">Save</button>
  <button id="cancel-edit">Cancel</button>
</dialog>
```

```javascript
const dialog = document.querySelector("#edit-dialog");
const nameInput = document.querySelector("#profile-name");

function openEditDialog() {
  dialog.showModal();
  nameInput.focus();
}
```

**Custom modal dialogs**

Custom dialogs require considerably more manual focus management.

They must provide:

* An appropriate dialog role and accessible name.
* Modal semantics when the dialog is modal.
* Initial focus management.
* Keyboard focus containment.
* Background interaction prevention.
* Escape handling when appropriate.
* Focus restoration when closed.

A simplified custom focus-containment example:

```javascript
function getFocusableElements(container) {
  return [
    ...container.querySelectorAll(
      'a[href], button:not([disabled]), input:not([disabled]), select:not([disabled]), textarea:not([disabled]), [tabindex]:not([tabindex="-1"])'
    )
  ].filter(element => {
    return element.getAttribute("aria-hidden") !== "true";
  });
}

function handleDialogKeydown(event, dialog) {
  if (event.key !== "Tab") return;

  const elements = getFocusableElements(dialog);

  if (!elements.length) {
    event.preventDefault();
    return;
  }

  const first = elements[0];
  const last = elements[elements.length - 1];

  if (event.shiftKey && document.activeElement === first) {
    event.preventDefault();
    last.focus();
  } else if (!event.shiftKey && document.activeElement === last) {
    event.preventDefault();
    first.focus();
  }
}
```

This is an illustrative starting point, not a complete production focus trap. Production implementations must account for visibility, disabled controls, radio groups, nested overlays, dynamically inserted controls, and focus changes caused by other scripts.

When possible, prefer native `<dialog>` over implementing a modal from scratch.

# 🗁 Focus Management in Single-Page Applications

Single-page applications update page content without performing a full document navigation.

Frameworks such as React, Vue, and Angular can replace or update content while leaving keyboard focus on an element that no longer exists or no longer makes sense in the new view.

For example, a user may activate a navigation link and expect the new page heading to become the starting point for keyboard and screen reader navigation.

A common approach is to move focus to the new page's main heading after navigation completes.

```html
<main>
  <h1 tabindex="-1">Projects</h1>
</main>
```

```javascript
function focusPageHeading() {
  const heading = document.querySelector("main h1");

  heading?.focus();
}
```

Call this function after the new route content has been rendered.

**Important considerations:**

* Move focus only after a meaningful navigation.
* Wait until the destination content exists in the DOM.
* Preserve focus for interactions that do not represent page navigation.
* Avoid moving focus unexpectedly during background updates.
* Update the document title when the route changes.
* Ensure the new page has a clear accessible heading.

Focus should not be moved on every component render. Doing so can interrupt typing, reading, and other interactions.

# 🗁 Focus Management in React

React applications can use `useRef` and `useEffect` to manage focus after rendering.

```jsx
import { useEffect, useRef } from "react";

function ProjectsPage() {
  const headingRef = useRef(null);

  useEffect(() => {
    headingRef.current?.focus();
  }, []);

  return (
    <main>
      <h1 ref={headingRef} tabIndex={-1}>
        Projects
      </h1>
    </main>
  );
}

export default ProjectsPage;
```

The heading receives focus after the component mounts.

For route-based applications, focus management should be coordinated with the routing lifecycle so it runs when the destination page is ready.

A reusable component can encapsulate this behavior:

```jsx
import { useEffect, useRef } from "react";

function PageHeading({ children }) {
  const headingRef = useRef(null);

  useEffect(() => {
    headingRef.current?.focus();
  }, []);

  return (
    <h1 ref={headingRef} tabIndex={-1}>
      {children}
    </h1>
  );
}
```

Use this pattern only when mounting the component represents a navigation event. Avoid automatically focusing headings in reusable components that may mount during ordinary UI updates.

# 🗁 Managing Focus in Dynamic Content

Modern applications frequently insert, remove, and update content without reloading the page.

Examples include:

* Loading search results.
* Adding a new item to a list.
* Displaying validation errors.
* Expanding additional content.
* Updating notification panels.
* Displaying asynchronous operation results.

Not every dynamic update requires moving focus.

Focus should move only when the user's interaction creates a clear expectation that the newly available content should become the next interaction point.

**Example: Adding a new item**

If a user adds a task to a list, it may be appropriate to leave focus on the Add button so they can add another task.

If the application opens an editor for the newly created task, moving focus into that editor may be appropriate.

**Example: Form validation**

When form submission fails, users need to understand what went wrong.

A validation summary can receive focus so users can immediately review the errors.

```html
<div id="error-summary" tabindex="-1">
  <h2>There are errors in your form</h2>

  <ul>
    <li>
      <a href="#email">Enter a valid email address</a>
    </li>
  </ul>
</div>

<label for="email">Email</label>
<input id="email" type="email" aria-invalid="true">
```

```javascript
const errorSummary = document.querySelector("#error-summary");

errorSummary.focus();
```

For forms with multiple errors, provide links from the summary to the corresponding fields.

**Live regions versus moving focus**

Use live regions when content needs to be announced without interrupting the user's current interaction.

```html
<div aria-live="polite" id="status-message"></div>
```

```javascript
const statusMessage = document.querySelector("#status-message");

statusMessage.textContent = "Your changes have been saved.";
```

An assertive live region can be used for urgent information, but should be reserved for situations that genuinely require immediate announcement.

Do not move focus to every status message. Announcing routine updates through live regions is usually less disruptive.

# 🗁 Focus Management in Menus

Menus provide a collection of related actions or navigation options.

A simple navigation menu built with native links can normally use the browser's standard Tab navigation.

```html
<nav aria-label="Main navigation">
  <a href="/">Home</a>
  <a href="/products">Products</a>
  <a href="/contact">Contact</a>
</nav>
```

For an application-style menu using the ARIA menu pattern, keyboard behavior is more complex.

Typical menu interaction includes:

* Enter or Space to open the menu.
* Arrow keys to move between menu items.
* Escape to close the menu.
* Focus restoration to the menu trigger when appropriate.

Do not add `role="menu"` to ordinary website navigation merely to make it sound more accessible. The ARIA menu pattern is intended for application-style menus with specific keyboard interaction.

# 🗁 Focus Management in Tabs

Tabs allow users to switch between related content panels.

The ARIA Authoring Practices Guide defines two common keyboard interaction models:

* Automatic activation: moving focus between tabs also activates them.
* Manual activation: arrow keys move focus, while Enter or Space activates the selected tab.

In either model, the tab interface should maintain a clear relationship between tab controls and their associated panels.

Example:

```html
<div role="tablist" aria-label="Account settings">
  <button
    id="profile-tab"
    role="tab"
    aria-selected="true"
    aria-controls="profile-panel"
    tabindex="0"
  >
    Profile
  </button>

  <button
    id="security-tab"
    role="tab"
    aria-selected="false"
    aria-controls="security-panel"
    tabindex="-1"
  >
    Security
  </button>
</div>

<section
  id="profile-panel"
  role="tabpanel"
  aria-labelledby="profile-tab"
  tabindex="0"
>
  Profile settings
</section>
```

The active tab is normally the only tab in the sequential Tab order. Arrow keys move between tabs according to the selected interaction model.

Do not simply make every tab a normal Tab stop if implementing the complete ARIA tabs pattern.

# 🗁 Focus Management in Accordions

Accordions show and hide associated content.

Native buttons provide the expected keyboard interaction without requiring custom focus management.

```html
<h3>
  <button
    aria-expanded="false"
    aria-controls="faq-panel"
    id="faq-button"
  >
    What is focus management?
  </button>
</h3>

<div id="faq-panel" hidden>
  Focus management controls where keyboard focus moves during interaction.
</div>
```

When the button is activated:

* Update `aria-expanded`.
* Show or hide the associated panel.
* Keep focus on the button.

Focus generally should not move into the panel just because it was expanded. Users can navigate into the revealed content naturally.

# 🗁 Focus Management in Popovers and Disclosure Interfaces

Popovers and disclosure widgets reveal additional content.

Their focus behavior depends on the type of content.

For a simple disclosure containing explanatory text, focus usually remains on the trigger.

For a popover containing interactive controls, users need a predictable way to move into the content and dismiss it.

Consider:

* Whether the content is informational or interactive.
* Whether focus should move into the revealed content.
* How users dismiss the interface.
* Where focus should return after dismissal.
* Whether clicking outside should close it.
* Whether the interface behaves as a dialog, menu, or non-modal popover.

Native HTML popover functionality can handle certain display and dismissal behaviors, but it does not automatically implement every keyboard interaction pattern required by a menu or dialog.

Choose semantics and focus behavior based on the actual interaction.

# 🗁 Restoring Focus After an Interaction

When an interface temporarily takes control of focus, users should generally return to the element that initiated the interaction.

For example:

* Closing a modal should return focus to its opening button.
* Closing a menu should return focus to its trigger when appropriate.
* Closing an editor should return focus to the control that opened it.
* Completing a temporary workflow should provide a meaningful focus destination.

A simple custom implementation can store the previously focused element.

```javascript
let previousFocus = null;

function openPanel(panel) {
  previousFocus = document.activeElement;

  panel.hidden = false;
  panel.querySelector("button")?.focus();
}

function closePanel(panel) {
  panel.hidden = true;

  if (previousFocus?.isConnected) {
    previousFocus.focus();
  }
}
```

The `isConnected` property checks whether an element is still attached to the document.

If the original trigger no longer exists, choose another meaningful focus destination instead of attempting to restore focus to a removed element.

# 🗁 Managing Focus When Removing Elements

Removing a focused element can leave focus in an unexpected location.

For example, consider a list where each item has a Delete button.

```html
<ul id="task-list">
  <li>
    <span>Complete documentation</span>
    <button>Delete</button>
  </li>
</ul>
```

When the user deletes an item, consider where focus should move.

Possible destinations include:

* The Delete button of the next item.
* The Delete button of the previous item.
* The list heading or container if no items remain.
* An Add button that allows the user to create another item.

The destination should preserve the user's context and support continued interaction.

Do not simply remove the focused element and assume the browser will choose an appropriate destination.

# 🗁 Avoiding Unexpected Focus Changes

Moving focus without a clear reason can disrupt users.

Avoid:

* Automatically focusing an input when a page loads without a strong reason.
* Moving focus every time a component updates.
* Moving focus to a notification after every background request.
* Stealing focus when users are typing in another field.
* Moving focus to hidden or disabled elements.
* Automatically moving focus when an accordion expands.
* Repeatedly focusing elements through timers or render effects.

The `autofocus` attribute can be useful in controlled contexts, but it should not be applied indiscriminately.

```html
<input type="text" autofocus>
```

Automatically focusing an element may scroll the page, open a virtual keyboard on mobile devices, or change the screen reader's starting context.

Use it only when immediate focus is genuinely necessary and expected.

# 🗁 Handling Focus During Asynchronous Rendering

In modern applications, content may not exist immediately when an interaction occurs.

For example, opening a dialog might trigger an asynchronous component load.

Calling `.focus()` before the target element is rendered will not work as intended.

Coordinate focus with the rendering lifecycle.

In React, refs and effects provide a convenient mechanism:

```jsx
import { useEffect, useRef } from "react";

function SearchDialog({ isOpen }) {
  const inputRef = useRef(null);

  useEffect(() => {
    if (isOpen) {
      inputRef.current?.focus();
    }
  }, [isOpen]);

  if (!isOpen) return null;

  return (
    <div role="dialog" aria-modal="true" aria-label="Search">
      <input ref={inputRef} type="search" />
    </div>
  );
}
```

This example demonstrates focusing an input after it becomes available. It is not a complete modal implementation; production dialogs also need appropriate focus containment, background behavior, dismissal, and focus restoration.

Use `useLayoutEffect` only when focus must be applied synchronously after DOM mutations and before the browser paints. In most cases, ordinary `useEffect` is sufficient.

# 🗁 Focus and WCAG Requirements

Several WCAG success criteria are particularly relevant to focus management.

| Success Criterion | Level | Requirement |
| --- | --- | --- |
| 2.1.1 Keyboard | A | All functionality must be operable through a keyboard interface. |
| 2.1.2 No Keyboard Trap | A | Keyboard focus must not become trapped without a way to move away. |
| 2.4.3 Focus Order | A | Focus order must preserve meaning and operability. |
| 2.4.7 Focus Visible | AA | Keyboard-operable interfaces must provide a visible focus indicator. |
| 2.4.11 Focus Not Obscured (Minimum) | AA | A focused component must not be entirely hidden by author-created content. |
| 2.4.12 Focus Not Obscured (Enhanced) | AAA | A focused component must not be hidden by author-created content. |
| 2.4.13 Focus Appearance | AAA | Focus indicators must meet additional size and contrast requirements. |

Focus management is not simply about calling `.focus()`. It is about ensuring that users can understand their current position, interact with controls, and continue through the interface without losing context.

# 🗁 Testing Focus Management

Test focus behavior throughout the application rather than checking only individual components.

**Keyboard testing**

* Navigate the entire interface using Tab and Shift + Tab.
* Confirm that focus follows a logical order.
* Verify that every interactive control is reachable.
* Check that custom controls support their expected keyboard commands.
* Confirm that no unintended keyboard traps exist.

**Dialog testing**

* Open dialogs using the keyboard.
* Verify initial focus.
* Navigate through all dialog controls.
* Test Escape behavior.
* Confirm focus returns to the trigger after closing.
* Verify that background content cannot receive interaction while a modal is open.

**SPA navigation testing**

* Navigate between routes using keyboard controls.
* Confirm focus moves to the intended destination after navigation.
* Verify that ordinary component updates do not steal focus.
* Check that page titles and headings reflect the new route.

**Dynamic content testing**

* Submit invalid forms.
* Confirm that errors are announced or focused appropriately.
* Add and remove list items.
* Check where focus moves when a focused element disappears.
* Verify that routine status updates do not unnecessarily interrupt users.

**Visual and assistive technology testing**

* Confirm that focus indicators are visible.
* Check for focus indicators hidden behind sticky elements.
* Test with screen readers such as NVDA, JAWS, and VoiceOver.
* Verify that the focused element and its accessible name are announced correctly.

# 🗁 Common Focus Management Mistakes

* Removing focus outlines without an alternative.
* Using positive `tabindex` values to force a custom order.
* Moving focus to a new element after every render.
* Opening a modal without managing initial focus.
* Allowing keyboard focus to escape a custom modal.
* Closing an overlay without restoring focus.
* Removing the focused element without selecting a meaningful destination.
* Using `blur()` to hide focus problems.
* Automatically focusing inputs without considering the user experience.
* Moving focus for routine updates that should use live regions.
* Using `role="menu"` or `role="dialog"` without implementing the corresponding interaction pattern.
* Assuming that native HTML semantics eliminate the need to test focus behavior.

# 🗁 Best Practices

* Prefer native interactive HTML elements.
* Preserve the natural DOM and keyboard focus order.
* Use `tabindex="-1"` for programmatic focus targets when appropriate.
* Keep focus indicators visible and distinguishable.
* Move focus only when the interaction creates a clear expectation.
* Manage initial focus and focus restoration for overlays.
* Prefer native `<dialog>` for modal interactions.
* Use live regions for announcements that do not require moving focus.
* Coordinate focus changes with framework rendering lifecycles.
* Ensure focused elements are not obscured by sticky headers or overlays.
* Test with keyboards and screen readers throughout development.

# 🗁 Summary

Focus management ensures that keyboard and assistive technology users maintain a predictable position while interacting with web applications.

A well-designed focus strategy:

* Makes the current interaction point clear.
* Preserves logical navigation.
* Manages dialogs and overlays correctly.
* Handles route changes and dynamic content.
* Restores focus after temporary interactions.
* Prevents unexpected focus changes.
* Supports accessible and consistent application behavior.

Focus is not merely a visual state. It is a fundamental part of the interaction model of an accessible web application.
