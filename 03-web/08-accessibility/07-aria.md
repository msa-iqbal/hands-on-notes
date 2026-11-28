# ARIA

ARIA stands for **Accessible Rich Internet Applications**. It is a set of attributes that developers can use to communicate accessibility information about web interfaces to assistive technologies.

ARIA helps describe elements that have complex or custom behavior, especially when native HTML does not provide sufficient semantics.

It communicates information such as:

* Roles: what an element represents.
* Names: how an element is identified.
* States: its current condition.
* Properties: additional characteristics.
* Relationships: how elements are connected.

ARIA is particularly useful when building:

* Custom interactive components.
* Tabs and application-style menus.
* Expandable interfaces.
* Dialogs and overlays.
* Dynamic notifications.
* Complex form controls.
* Rich web applications.

ARIA does not automatically make an interface accessible. Developers must still implement keyboard interaction, focus management, visual feedback, and appropriate behavior.

# 🗁 Understanding the Accessibility Tree

Browsers create an accessibility tree that exposes relevant information about the interface to assistive technologies.

This tree is derived from the DOM, native HTML semantics, and accessibility-related attributes.

For example:

```html
<button type="button">
  Save Changes
</button>
```

The browser exposes information similar to:

```text
Role: button
Name: Save Changes
State: Enabled
```

ARIA can modify or supplement the accessibility information exposed by an element.

```html
<div role="button" tabindex="0">
  Save Changes
</div>
```

The browser can expose this element as a button, but it does not automatically provide native button behavior.

The developer must implement keyboard activation and other expected interactions.

# 🗁 The First Rule of ARIA

The most important ARIA principle is:

**Use native HTML whenever possible.**

Native HTML elements already provide accessibility semantics and expected browser behavior.

Prefer:

```html
<button type="button">
  Submit
</button>
```

Instead of:

```html
<div role="button" tabindex="0">
  Submit
</div>
```

A native button automatically supports:

* Keyboard activation.
* Focus behavior.
* Button semantics.
* Disabled behavior through the `disabled` attribute.
* Accessibility API integration.

A custom button requires developers to recreate much of this behavior.

Other examples:

| Prefer | Avoid when native HTML is sufficient |
| --- | --- |
| `<button>` | `<div role="button">` |
| `<a href="/about">` | `<span role="link">` |
| `<input type="checkbox">` | `<div role="checkbox">` |
| `<select>` | Custom listbox |
| `<dialog>` | Custom modal implementation |

Native semantics reduce implementation complexity and accessibility defects.

# 🗁 ARIA Roles

A role describes what an element represents to assistive technologies.

Examples:

```html
<div role="button">Save</div>

<div role="navigation">Main Navigation</div>

<div role="alert">Something went wrong.</div>

<div role="status">Changes saved.</div>
```

Roles provide semantic information, but they do not automatically implement the corresponding interaction.

For example, `role="button"` does not automatically make a `<div>` respond to Enter and Space.

# 🗁 Common ARIA Roles

| Role | Purpose |
| --- | --- |
| `button` | Represents an interactive button. |
| `link` | Represents a link. |
| `navigation` | Identifies a navigation region. |
| `main` | Identifies the primary page content. |
| `banner` | Identifies a site-wide header region. |
| `complementary` | Identifies supporting content. |
| `search` | Identifies a search region. |
| `dialog` | Identifies a dialog window. |
| `alertdialog` | Identifies a dialog requiring an important response. |
| `tab` | Represents a tab control. |
| `tablist` | Groups related tabs. |
| `tabpanel` | Represents a tab's associated content. |
| `menu` | Represents an application-style menu. |
| `menuitem` | Represents an item within a menu. |
| `checkbox` | Represents a checkbox. |
| `radio` | Represents a radio option. |
| `switch` | Represents an on/off control. |
| `progressbar` | Represents progress toward task completion. |
| `status` | Identifies advisory information. |
| `alert` | Identifies important, time-sensitive information. |

Prefer native HTML landmarks and controls instead of manually assigning equivalent roles when possible.

# 🗁 ARIA Naming Attributes

Accessible names identify elements to assistive technologies.

ARIA provides several attributes for supplying names and descriptions.

**aria-label**

Provides an accessible name directly through an attribute.

```html
<button type="button" aria-label="Close dialog">
  <svg aria-hidden="true" viewBox="0 0 24 24">
    <path d="M6 6L18 18M18 6L6 18"></path>
  </svg>
</button>
```

Use `aria-label` when an element does not have suitable visible text.

**aria-labelledby**

References another element whose text provides the accessible name.

```html
<h2 id="dialog-title">
  Delete Account
</h2>

<div
  role="dialog"
  aria-labelledby="dialog-title"
>
  <p>Are you sure you want to delete your account?</p>
</div>
```

This is useful when visible text already exists and should identify an element.

Multiple IDs can be referenced:

```html
<h2 id="product-name">Laptop</h2>
<p id="product-category">Electronics</p>

<button aria-labelledby="product-name product-category">
  Add to Cart
</button>
```

**aria-describedby**

References additional descriptive information.

```html
<label for="password">
  Password
</label>

<input
  id="password"
  type="password"
  aria-describedby="password-help"
>

<p id="password-help">
  Use at least twelve characters.
</p>
```

The label identifies the input, while the description provides additional guidance.

**aria-description**

Provides a description directly as an attribute.

```html
<button
  aria-description="Opens the report in a new browser tab."
>
  View Report
</button>
```

Use descriptive relationships carefully. Prefer visible explanatory text and `aria-describedby` when practical.

# 🗁 ARIA State and Property Attributes

ARIA states and properties communicate additional information about interface elements.

Common examples include:

| Attribute | Meaning |
| --- | --- |
| `aria-expanded` | Whether controlled content is expanded. |
| `aria-pressed` | Whether a toggle button is pressed. |
| `aria-checked` | Whether a checkbox, radio, or supported control is checked. |
| `aria-selected` | Whether an item is selected. |
| `aria-disabled` | Whether an element is disabled. |
| `aria-invalid` | Whether an input contains an invalid value. |
| `aria-required` | Whether an input is required. |
| `aria-busy` | Whether an element is being updated. |
| `aria-hidden` | Whether an element is excluded from the accessibility tree. |
| `aria-current` | Which item represents the current page or step. |
| `aria-haspopup` | Whether an element opens a popup and its popup type. |
| `aria-controls` | Identifies elements controlled by an element. |
| `aria-live` | Defines how updates should be announced. |

Some attributes represent states that change during interaction. Keep their values synchronized with the actual interface.

# 🗁 aria-expanded

`aria-expanded` communicates whether an element controls content that is currently expanded or collapsed.

Example:

```html
<button
  type="button"
  aria-expanded="false"
  aria-controls="details"
>
  Show Details
</button>

<div id="details" hidden>
  Additional information.
</div>
```

JavaScript:

```javascript
const button = document.querySelector("button");
const details = document.querySelector("#details");

button.addEventListener("click", () => {
  const expanded = button.getAttribute("aria-expanded") === "true";

  button.setAttribute("aria-expanded", String(!expanded));
  details.hidden = expanded;
});
```

The state and visibility remain synchronized.

# 🗁 aria-pressed

`aria-pressed` communicates the state of a toggle button.

```html
<button type="button" aria-pressed="false">
  Bold
</button>
```

JavaScript:

```javascript
const boldButton = document.querySelector("button");

boldButton.addEventListener("click", () => {
  const pressed = boldButton.getAttribute("aria-pressed") === "true";

  boldButton.setAttribute("aria-pressed", String(!pressed));
});
```

A toggle button retains a consistent accessible name while its pressed state changes.

For a normal action button, do not add `aria-pressed` unless the button actually represents a persistent on/off state.

# 🗁 aria-checked

`aria-checked` communicates the checked state of supported controls.

It is commonly used with custom checkboxes, radio buttons, and switches.

```html
<div
  role="checkbox"
  aria-checked="false"
  tabindex="0"
>
  Accept Terms
</div>
```

This example still requires JavaScript to implement:

* Space-key activation.
* Checked-state updates.
* Appropriate visual feedback.
* Disabled behavior if supported.
* Any required group behavior.

For ordinary checkboxes, prefer native HTML:

```html
<label>
  <input type="checkbox" name="terms">
  Accept Terms
</label>
```

# 🗁 aria-selected

`aria-selected` identifies the currently selected item in supported composite widgets.

For example, tabs use it to communicate the selected tab.

```html
<div role="tablist" aria-label="Settings">
  <button
    role="tab"
    aria-selected="true"
    aria-controls="general-panel"
    id="general-tab"
  >
    General
  </button>

  <button
    role="tab"
    aria-selected="false"
    aria-controls="security-panel"
    id="security-tab"
    tabindex="-1"
  >
    Security
  </button>
</div>
```

Do not use `aria-selected` as a generic replacement for checked or pressed states. Its meaning depends on the supported widget role.

# 🗁 aria-disabled

`aria-disabled` communicates that an element is unavailable for interaction.

```html
<button type="button" aria-disabled="true">
  Submit
</button>
```

Unlike the native `disabled` attribute, `aria-disabled="true"` does not automatically prevent interaction.

The developer must prevent activation and provide suitable styling.

For native buttons, prefer:

```html
<button type="button" disabled>
  Submit
</button>
```

Use `aria-disabled` when an element must remain focusable or when a custom interaction requires the disabled state to be communicated without using native disabling behavior.

# 🗁 aria-invalid

`aria-invalid` communicates that an input contains an invalid value.

```html
<label for="email">
  Email Address
</label>

<input
  id="email"
  type="email"
  aria-invalid="true"
  aria-describedby="email-error"
>

<p id="email-error">
  Enter a valid email address.
</p>
```

Common values include:

* `true`: The value is invalid.
* `false`: The value is valid.
* `grammar`: A grammatical error exists.
* `spelling`: A spelling error exists.

In ordinary form validation, `true` and `false` are the most commonly used values.

Only mark a field invalid when an actual validation error exists.

# 🗁 aria-required

`aria-required` communicates that a control requires a value.

```html
<label for="username">
  Username
</label>

<input
  id="username"
  type="text"
  aria-required="true"
>
```

For native form controls, prefer the HTML `required` attribute:

```html
<input id="username" name="username" required>
```

Native required controls provide browser validation behavior and expose their required state to assistive technologies.

# 🗁 aria-hidden

`aria-hidden` controls whether an element is exposed in the accessibility tree.

```html
<span aria-hidden="true">
  ★
</span>
```

This is useful for decorative icons that do not provide additional information.

Important considerations:

* `aria-hidden="true"` does not visually hide content.
* It does not remove the element from keyboard navigation.
* It should not be applied to focusable elements or their ancestors while they remain interactive.
* It should not hide content that users need to understand or operate the interface.

If content must be unavailable to everyone, consider the native `hidden` attribute instead.

# 🗁 aria-current

`aria-current` identifies the current item within a related set.

It is useful for navigation menus, breadcrumbs, pagination, and multi-step processes.

```html
<nav aria-label="Main navigation">
  <a href="/">Home</a>

  <a href="/products" aria-current="page">
    Products
  </a>

  <a href="/contact">Contact</a>
</nav>
```

Common values include:

* `page`
* `step`
* `location`
* `date`
* `time`
* `true`
* `false`

Use the value that accurately describes the current item.

# 🗁 aria-haspopup

`aria-haspopup` communicates that an element opens a popup.

```html
<button
  type="button"
  aria-haspopup="menu"
  aria-expanded="false"
>
  Actions
</button>
```

Supported values include:

* `menu`
* `listbox`
* `tree`
* `grid`
* `dialog`
* `true`

The value `true` is equivalent to `menu`.

Do not add `aria-haspopup` to every button that reveals content. Use it when the control opens a popup with the corresponding supported interaction semantics.

# 🗁 aria-controls

`aria-controls` identifies an element or elements controlled by another element.

```html
<button
  type="button"
  aria-controls="notification-panel"
  aria-expanded="false"
>
  Notifications
</button>

<div id="notification-panel" hidden>
  No new notifications.
</div>
```

The attribute expresses a relationship between the control and the controlled content.

It does not automatically show, hide, or manage the target element.

# 🗁 ARIA Live Regions

Live regions communicate dynamic content changes to assistive technologies.

They are particularly useful when information changes without a page reload or focus movement.

**aria-live="polite"**

```html
<div id="status" aria-live="polite"></div>
```

Polite updates are generally announced when the screen reader can do so without interrupting the current announcement.

**aria-live="assertive"**

```html
<div id="alert" aria-live="assertive"></div>
```

Assertive updates can interrupt current announcements and should be reserved for urgent information.

**aria-live="off"**

```html
<div aria-live="off">
  Background content
</div>
```

Automatic announcements are disabled for changes in this region.

**aria-atomic**

Controls whether the entire live-region content should be presented when an update occurs.

```html
<div aria-live="polite" aria-atomic="true">
  <span id="cart-count">3</span>
  items in your cart
</div>
```

With `aria-atomic="true"`, the complete region is intended to be announced rather than only the changed part.

**aria-relevant**

Specifies which types of changes are relevant for announcement.

Common values include:

* `additions`
* `removals`
* `text`
* `all`

Example:

```html
<div
  aria-live="polite"
  aria-relevant="additions text"
>
</div>
```

Avoid configuring live regions unnecessarily. Simple `aria-live="polite"` behavior is sufficient for many interfaces.

# 🗁 ARIA Roles for Status and Alerts

Two useful live-region roles are `status` and `alert`.

**Status**

Use `role="status"` for advisory information that does not require immediate attention.

```html
<div role="status" id="save-status">
  Changes saved successfully.
</div>
```

**Alert**

Use `role="alert"` for important information that needs immediate attention.

```html
<div role="alert">
  Payment failed. Please try again.
</div>
```

These roles provide implicit live-region behavior.

Avoid repeatedly announcing the same message or using alerts for routine updates.

# 🗁 ARIA Relationships

ARIA provides attributes that connect related interface elements.

These relationships help assistive technologies understand how controls and content work together.

Common relationship attributes include:

| Attribute | Purpose |
| --- | --- |
| `aria-labelledby` | Identifies the accessible name source. |
| `aria-describedby` | Identifies additional descriptive content. |
| `aria-controls` | Identifies controlled elements. |
| `aria-owns` | Defines an accessibility parent-child relationship. |
| `aria-details` | References a more detailed description. |
| `aria-flowto` | Identifies an alternate reading sequence. |
| `aria-activedescendant` | Identifies the active descendant of a composite widget. |

`aria-owns`, `aria-flowto`, and `aria-activedescendant` are specialized attributes. Use them only when their specific relationship model is necessary.

For example, `aria-activedescendant` can support composite widgets where DOM focus remains on a container while the active item changes.

# 🗁 ARIA in Custom Widgets

ARIA becomes especially important when developers create custom interactive components.

However, every custom widget needs a complete interaction model, not just ARIA attributes.

**Custom checkbox**

```html
<div
  role="checkbox"
  aria-checked="false"
  tabindex="0"
  id="custom-checkbox"
>
  Remember me
</div>
```

JavaScript:

```javascript
const checkbox = document.querySelector("#custom-checkbox");

function toggleCheckbox() {
  const checked = checkbox.getAttribute("aria-checked") === "true";

  checkbox.setAttribute("aria-checked", String(!checked));
}

checkbox.addEventListener("click", toggleCheckbox);

checkbox.addEventListener("keydown", event => {
  if (event.key === " ") {
    event.preventDefault();
    toggleCheckbox();
  }
});
```

This is a simplified example. A production implementation must also consider disabled states, form integration, and appropriate visual feedback.

**Custom switch**

```html
<button
  type="button"
  role="switch"
  aria-checked="false"
>
  Dark Mode
</button>
```

A switch uses `aria-checked` to communicate whether it is on or off.

A native checkbox styled as a switch is often a simpler and more robust implementation.

# 🗁 ARIA in Dialogs

ARIA can provide accessible dialog semantics when creating custom dialog interfaces.

```html
<div
  role="dialog"
  aria-modal="true"
  aria-labelledby="dialog-title"
  aria-describedby="dialog-description"
>
  <h2 id="dialog-title">
    Delete Project
  </h2>

  <p id="dialog-description">
    This action cannot be undone.
  </p>

  <button type="button">
    Confirm
  </button>

  <button type="button">
    Cancel
  </button>
</div>
```

The attributes communicate:

* `role="dialog"`: The element is a dialog.
* `aria-modal="true"`: The dialog is modal.
* `aria-labelledby`: The dialog's accessible name.
* `aria-describedby`: Additional dialog information.

These attributes do not implement modal behavior.

A production modal also needs:

* Initial focus management.
* Keyboard focus containment.
* Background interaction prevention.
* Appropriate Escape handling.
* Focus restoration.
* A visible method of closing the dialog.

Prefer native `<dialog>` with `showModal()` when its behavior fits the requirements.

# 🗁 ARIA in Tabs

Tabs are a common example of a composite widget that requires coordinated ARIA semantics and keyboard behavior.

A tab interface generally uses:

* `tablist` for the tab container.
* `tab` for each tab control.
* `tabpanel` for the associated content.
* `aria-selected` for the selected tab.
* `aria-controls` to identify the associated panel.
* `aria-labelledby` to identify the panel's tab.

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

<section
  id="security-panel"
  role="tabpanel"
  aria-labelledby="security-tab"
  tabindex="0"
  hidden
>
  Security settings
</section>
```

A complete tabs implementation must also support the appropriate arrow-key navigation and activation model.

# 🗁 ARIA in Navigation

Navigation landmarks help users identify and move between important navigation regions.

Multiple navigation regions should have distinct accessible names when necessary.

```html
<nav aria-label="Main navigation">
  <a href="/">Home</a>
  <a href="/products">Products</a>
</nav>

<nav aria-label="Breadcrumb">
  <a href="/">Home</a>
  <a href="/products">Products</a>
  <span aria-current="page">Laptop</span>
</nav>
```

Native `<nav>` elements already expose navigation landmark semantics. The labels distinguish the two navigation regions.

# 🗁 Common ARIA Mistakes

* Using ARIA when native HTML already provides the required semantics.
* Assuming ARIA automatically implements keyboard behavior.
* Assigning incorrect roles to elements.
* Using `aria-label` to replace visible text unnecessarily.
* Adding `aria-hidden="true"` to interactive content.
* Forgetting to update dynamic ARIA states.
* Using `aria-pressed` on ordinary action buttons.
* Using `aria-selected` for unrelated controls.
* Applying `aria-live` to too many elements.
* Using `role="alert"` for routine notifications.
* Adding `aria-modal="true"` without implementing modal behavior.
* Using `aria-controls` without understanding the actual relationship.
* Building custom widgets without following established keyboard interaction patterns.
* Adding redundant ARIA roles to semantic HTML elements.

# 🗁 ARIA Authoring Practices Guide

The ARIA Authoring Practices Guide (APG) provides design patterns and implementation guidance for accessible custom widgets.

It covers components such as:

* Accordion.
* Alert and alert dialog.
* Button.
* Checkbox.
* Combobox.
* Dialog.
* Disclosure.
* Grid.
* Link.
* Listbox.
* Menu and menubar.
* Radio group.
* Slider.
* Switch.
* Tabs.
* Toolbar.
* Tooltip.
* Tree view.

The APG explains expected keyboard interactions, roles, states, and properties for these patterns.

Reference: <https://www.w3.org/WAI/ARIA/apg/>

Use APG patterns when implementing custom widgets instead of inventing interaction behavior.

# 🗁 Testing ARIA Implementations

Test ARIA behavior with both automated tools and actual assistive technologies.

**Automated testing**

Useful tools include:

* axe-core.
* Lighthouse accessibility audits.
* Accessibility Insights.
* WAVE.

These tools can identify many common issues, including missing names, invalid ARIA attributes, and certain semantic problems.

However, they cannot verify every interaction or announcement.

**Manual testing**

Check the following:

* Whether interactive elements expose the correct roles.
* Whether controls have meaningful accessible names.
* Whether states update when the interface changes.
* Whether descriptions are associated correctly.
* Whether live-region updates are announced appropriately.
* Whether hidden content is excluded correctly.
* Whether custom widgets support the expected keyboard behavior.
* Whether dialogs and other overlays manage focus correctly.

**Screen reader testing**

Test with representative combinations such as:

* NVDA with Firefox or Chrome.
* JAWS with Chrome or Edge.
* VoiceOver with Safari.
* TalkBack with Chrome on Android.

Confirm that the actual experience matches the intended interaction.

# 🗁 Best Practices

* Prefer semantic HTML over custom ARIA implementations.
* Use ARIA to fill semantic gaps, not replace native functionality.
* Provide meaningful accessible names.
* Keep accessible states synchronized with the interface.
* Use correct roles for custom widgets.
* Follow established keyboard interaction patterns.
* Avoid hiding interactive elements from assistive technology.
* Use live regions selectively.
* Keep relationships between controls and content accurate.
* Test with screen readers and keyboard navigation.
* Consult the WAI-ARIA specification and APG for complex components.

# 🗁 Summary

ARIA improves the accessibility information exposed by web applications, especially when building complex or custom interfaces.

Its main capabilities include:

* Defining roles.
* Providing accessible names and descriptions.
* Communicating states and properties.
* Establishing relationships between elements.
* Announcing dynamic content updates.

ARIA does not replace semantic HTML, keyboard interaction, or focus management.

The most effective approach is to build interfaces with native HTML first, add ARIA only when necessary, and follow established accessibility patterns for custom components.
