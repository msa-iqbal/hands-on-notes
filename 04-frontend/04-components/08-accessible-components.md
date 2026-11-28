# Accessible Components

Accessible components are user interface components designed and implemented so that people with different abilities can perceive, understand, navigate, and interact with them.

Accessibility is not an optional enhancement added after development. It is an essential part of component architecture and frontend engineering.

A reusable component should work with keyboards, screen readers, different input methods, and assistive technologies while maintaining a clear and understandable user experience.

For frontend developers, accessible component design means combining semantic HTML, appropriate ARIA attributes, keyboard interactions, focus management, and accessible visual design.

# 🗁 What Is Web Accessibility?

Web accessibility means making websites and applications usable by as many people as possible, including people with disabilities.

Users may experience:

* Visual impairments.
* Hearing impairments.
* Motor disabilities.
* Cognitive disabilities.
* Temporary injuries.
* Situational limitations.
* Age-related accessibility challenges.

For example:

* A blind user may navigate an application using a screen reader.
* A user with limited motor control may rely on keyboard navigation.
* A user with low vision may require sufficient color contrast and scalable text.
* A user with cognitive disabilities may benefit from clear instructions and predictable interactions.
* A user in a noisy environment may need captions for video content.

Accessible components help ensure that essential functionality is available through different interaction methods.

# 🗁 Why Accessible Components Matter

A component that works only with a mouse or depends entirely on visual information excludes some users.

For example:

```tsx
function ClickableCard() {
  return (
    <div onClick={() => console.log("Clicked")}>
      Open Details
    </div>
  );
}
```

This implementation has several problems:

* It is not naturally keyboard-focusable.
* It does not provide native button behavior.
* It lacks an accessible role.
* It does not automatically support Enter and Space activation.
* Assistive technologies may not understand its purpose.

A better implementation uses a semantic button when the action is an interaction:

```tsx
function ClickableCard() {
  return (
    <button
      type="button"
      onClick={() => console.log("Clicked")}
    >
      Open Details
    </button>
  );
}
```

Native HTML elements already provide important accessibility behavior.

**Benefits of accessible components:**

* More inclusive user experiences.
* Better keyboard usability.
* Improved compatibility with assistive technologies.
* More predictable interactions.
* Stronger semantic structure.
* Better overall usability.
* Reduced accessibility defects across applications.

# 🗁 Accessibility Standards and Guidelines

The Web Content Accessibility Guidelines (WCAG) provide internationally recognized recommendations for making web content accessible.

WCAG organizes its requirements around four principles.

<text weight="semibold">POUR principles</text>

| Principle | Meaning |
| --- | --- |
| Perceivable | Users must be able to perceive the information |
| Operable | Users must be able to operate the interface |
| Understandable | Information and interactions must be understandable |
| Robust | Content must work reliably with browsers and assistive technologies |

**Perceivable**

Information should not depend on only one sensory channel.

Examples:

* Provide text alternatives for meaningful images.
* Provide captions for prerecorded video with audio.
* Maintain sufficient text contrast.
* Do not communicate status using color alone.

**Operable**

Users must be able to operate interface controls.

Examples:

* Support keyboard navigation.
* Provide visible focus indicators.
* Avoid keyboard traps.
* Allow sufficient time for important interactions.

**Understandable**

Interfaces should behave consistently and communicate clearly.

Examples:

* Use descriptive labels.
* Provide understandable validation messages.
* Keep navigation predictable.
* Explain required input formats.

**Robust**

Content should use technologies and semantics that work with different browsers and assistive technologies.

Examples:

* Use valid HTML.
* Use semantic elements.
* Apply ARIA according to its specification.
* Avoid unnecessary custom interaction implementations.

WCAG conformance levels include A, AA, and AAA. WCAG 2.2 Level AA is a common target for modern web applications.

# 🗁 Semantic HTML

Semantic HTML uses elements according to their intended meaning.

It provides browsers and assistive technologies with information about the structure and purpose of content.

Prefer:

```tsx
function Article() {
  return (
    <article>
      <header>
        <h1>Web Accessibility</h1>
        <p>Learn how to build inclusive interfaces.</p>
      </header>

      <section>
        <h2>Why Accessibility Matters</h2>
        <p>
          Accessible applications support different
          abilities and interaction methods.
        </p>
      </section>

      <footer>
        <p>Published today</p>
      </footer>
    </article>
  );
}
```

Avoid using generic elements for everything:

```tsx
function Article() {
  return (
    <div>
      <div>Web Accessibility</div>

      <div>
        Learn how to build inclusive interfaces.
      </div>

      <div>
        Why Accessibility Matters
      </div>
    </div>
  );
}
```

Common semantic elements include:

| Element | Purpose |
| --- | --- |
| `<header>` | Introductory content or navigation header |
| `<nav>` | Navigation section |
| `<main>` | Main content of the document |
| `<article>` | Self-contained content |
| `<section>` | Thematic content section |
| `<aside>` | Complementary content |
| `<footer>` | Footer content |
| `<button>` | Action control |
| `<a>` | Navigation link |
| `<form>` | User input form |
| `<label>` | Form control label |

Use semantic elements when their meaning matches the content.

# 🗁 Accessible Buttons

Buttons are among the most frequently used interactive components.

Always use the native `<button>` element for actions.

Example:

```tsx
type ButtonProps = {
  children: React.ReactNode;
  disabled?: boolean;
  onClick?: () => void;
};

function Button({
  children,
  disabled = false,
  onClick,
}: ButtonProps) {
  return (
    <button
      type="button"
      disabled={disabled}
      onClick={onClick}
    >
      {children}
    </button>
  );
}
```

Important considerations:

* Use a meaningful accessible name.
* Support keyboard activation.
* Preserve visible focus indicators.
* Use the correct button type.
* Communicate disabled states.
* Maintain sufficient contrast.
* Do not use a button for navigation when a link is appropriate.

**Button types:**

```tsx
<button type="button">
  Open Menu
</button>

<button type="submit">
  Submit Form
</button>

<button type="reset">
  Reset Form
</button>
```

A button inside a form defaults to submission behavior when its type is omitted. Explicitly setting the type helps avoid unintended form submissions.

# 🗁 Accessible Links

Links navigate users to another resource or location.

Use the native anchor element for navigation.

```tsx
<a href="/dashboard">
  Go to Dashboard
</a>
```

Avoid using clickable `<div>` elements as substitutes for links.

Links should have meaningful accessible names.

Prefer:

```tsx
<a href="/documentation">
  Read the documentation
</a>
```

Avoid:

```tsx
<a href="/documentation">
  Click here
</a>
```

When opening a new tab, communicate that behavior when it is relevant to users.

Example:

```tsx
<a
  href="https://example.com"
  target="_blank"
  rel="noopener noreferrer"
>
  Visit Example
  <span className="sr-only">
    (opens in a new tab)
  </span>
</a>
```

# 🗁 Accessible Images

Images should have appropriate text alternatives.

The `alt` attribute communicates the purpose or meaning of an image when it cannot be perceived visually.

**Informative image**

```tsx
<img
  src="/images/team.jpg"
  alt="The engineering team working together"
/>
```

**Decorative image**

```tsx
<img src="/images/decoration.svg" alt="" />
```

An empty `alt` tells assistive technologies that the image is decorative and can be ignored.

**Functional image**

When an image is used inside a button or link, the control needs an accessible name describing its action or destination.

```tsx
<button type="button" aria-label="Close dialog">
  <img src="/icons/close.svg" alt="" />
</button>
```

Do not use filenames or generic descriptions such as `"image"` as alternative text.

The alternative text should communicate the information or purpose that matters in context.

# 🗁 Accessible Form Components

Forms require clear labels, instructions, validation feedback, and appropriate control semantics.

A label should be programmatically associated with its input.

```tsx
function EmailField() {
  return (
    <div>
      <label htmlFor="email">
        Email Address
      </label>

      <input
        id="email"
        name="email"
        type="email"
        autoComplete="email"
        required
      />
    </div>
  );
}
```

Do not rely only on placeholders:

```tsx
<input placeholder="Email Address" />
```

Placeholders disappear when users enter information and do not replace persistent labels.

**Accessible validation**

```tsx
function EmailField() {
  const [email, setEmail] = React.useState("");
  const [error, setError] = React.useState("");

  function validate() {
    if (!email.includes("@")) {
      setError("Enter a valid email address.");
      return;
    }

    setError("");
  }

  return (
    <div>
      <label htmlFor="email">
        Email Address
      </label>

      <input
        id="email"
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        onBlur={validate}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? "email-error" : undefined}
      />

      {error && (
        <p id="email-error">
          {error}
        </p>
      )}
    </div>
  );
}
```

`aria-invalid` communicates that the field contains an invalid value.

`aria-describedby` connects the input to its associated error message.

For production forms, also consider:

* Clear instructions.
* Required field indicators.
* Appropriate autocomplete values.
* Error identification and correction guidance.
* Error summaries for complex forms.
* Accessible success feedback.
* Appropriate focus management after submission.

# 🗁 Accessible Dialogs

Dialogs present content in a separate interaction context, commonly above the main page.

Examples include:

* Confirmation dialogs.
* Authentication dialogs.
* Settings dialogs.
* Forms.
* Important notifications.

A dialog should have an accessible name and appropriate interaction behavior.

A simplified native implementation:

```tsx
import { useRef } from "react";

function DialogExample() {
  const dialogRef = useRef<HTMLDialogElement>(null);

  function openDialog() {
    dialogRef.current?.showModal();
  }

  function closeDialog() {
    dialogRef.current?.close();
  }

  return (
    <>
      <button type="button" onClick={openDialog}>
        Open Dialog
      </button>

      <dialog
        ref={dialogRef}
        aria-labelledby="dialog-title"
      >
        <h2 id="dialog-title">
          Confirm Action
        </h2>

        <p>Are you sure you want to continue?</p>

        <button type="button" onClick={closeDialog}>
          Cancel
        </button>

        <button type="button" onClick={closeDialog}>
          Confirm
        </button>
      </dialog>
    </>
  );
}
```

Using `showModal()` places the native dialog into modal mode.

Native dialog behavior provides useful browser-level functionality, including modal focus handling and Escape-based closing. Production implementations should still verify initial focus, focus restoration, dismissal requirements, and browser support.

For custom dialog implementations, important requirements include:

* An accessible dialog name.
* Appropriate modal semantics.
* Focus moved into the dialog.
* Keyboard focus contained while modal.
* Escape behavior when appropriate.
* Focus restored to the invoking element.
* Background content unavailable for interaction while modal.

Avoid implementing a modal using only a positioned `<div>` without considering these requirements.

# 🗁 Accessible Dropdowns and Menus

Dropdowns can represent different interaction patterns.

For example:

* A navigation dropdown.
* An action menu.
* A listbox.
* A select control.
* An autocomplete menu.

These patterns are not interchangeable.

Use native `<select>` for ordinary selection whenever it satisfies the requirements.

```tsx
function CountrySelect() {
  return (
    <div>
      <label htmlFor="country">
        Select Country
      </label>

      <select id="country" name="country">
        <option value="">Choose a country</option>
        <option value="bd">Bangladesh</option>
        <option value="us">United States</option>
        <option value="uk">United Kingdom</option>
      </select>
    </div>
  );
}
```

For a custom menu button, expose its expanded state:

```tsx
<button
  type="button"
  aria-expanded={isOpen}
  aria-controls="account-menu"
  onClick={toggleMenu}
>
  Account
</button>
```

A complete menu implementation must also follow the expected keyboard interaction pattern, including appropriate focus and menu-item behavior.

Do not add `role="menu"` to an ordinary collection of navigation links simply because it visually appears as a dropdown.

# 🗁 Accessible Tabs

Tabs allow users to switch between related content panels.

A tabs interface requires relationships between tab controls and their panels.

A simplified structure:

```tsx
function Tabs() {
  const [activeTab, setActiveTab] = React.useState("profile");

  return (
    <div>
      <div role="tablist" aria-label="Account settings">
        <button
          type="button"
          role="tab"
          id="profile-tab"
          aria-selected={activeTab === "profile"}
          aria-controls="profile-panel"
          tabIndex={activeTab === "profile" ? 0 : -1}
          onClick={() => setActiveTab("profile")}
        >
          Profile
        </button>

        <button
          type="button"
          role="tab"
          id="security-tab"
          aria-selected={activeTab === "security"}
          aria-controls="security-panel"
          tabIndex={activeTab === "security" ? 0 : -1}
          onClick={() => setActiveTab("security")}
        >
          Security
        </button>
      </div>

      <section
        role="tabpanel"
        id="profile-panel"
        aria-labelledby="profile-tab"
        hidden={activeTab !== "profile"}
        tabIndex={0}
      >
        Profile settings
      </section>

      <section
        role="tabpanel"
        id="security-panel"
        aria-labelledby="security-tab"
        hidden={activeTab !== "security"}
        tabIndex={0}
      >
        Security settings
      </section>
    </div>
  );
}
```

This example establishes tab and panel relationships but does not implement the complete keyboard interaction pattern.

A production tabs component should support the appropriate arrow-key behavior, Home and End navigation where applicable, and a clearly defined manual or automatic activation model.

# 🗁 Keyboard Navigation

Keyboard accessibility allows users to operate an application without a mouse.

Common keyboard interactions include:

| Key | Common behavior |
| --- | --- |
| Tab | Move to the next focusable element |
| Shift + Tab | Move to the previous focusable element |
| Enter | Activate a link or button |
| Space | Activate a button or toggle certain controls |
| Escape | Dismiss appropriate overlays |
| Arrow keys | Navigate within certain composite widgets |
| Home | Move to the first item in supported widgets |
| End | Move to the last item in supported widgets |

Expected keyboard behavior depends on the component pattern.

For example:

* A group of ordinary links normally uses Tab navigation.
* A tab interface commonly uses arrow-key navigation between tabs.
* A listbox commonly uses arrow keys to move through options.
* A menu commonly supports arrow-key navigation between menu items.

Do not implement the same keyboard behavior for every component.

# 🗁 Focus Management

Focus management determines which element receives keyboard interaction.

It is especially important for:

* Dialogs.
* Dropdown menus.
* Popovers.
* Tabs.
* Autocomplete components.
* Route transitions.
* Dynamic forms.

React provides refs for accessing DOM elements.

Example:

```tsx
import { useEffect, useRef } from "react";

function SearchForm() {
  const inputRef = useRef<HTMLInputElement>(null);

  useEffect(() => {
    inputRef.current?.focus();
  }, []);

  return (
    <input
      ref={inputRef}
      type="search"
      aria-label="Search"
    />
  );
}
```

This example automatically focuses the input after the component mounts.

Use automatic focus only when it supports the intended user workflow.

For a dialog, a complete focus-management strategy should:

* Remember the element that opened the dialog.
* Move focus into the dialog.
* Keep focus within a modal dialog while open.
* Restore focus to the original element when it closes.

Avoid moving focus unexpectedly because it can disrupt keyboard and screen-reader users.

# 🗁 Visible Focus Indicators

Keyboard users need to understand which element currently has focus.

Do not remove focus outlines without providing an equivalent visible indicator.

Example:

```css
button:focus-visible,
a:focus-visible,
input:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 3px;
}
```

The `:focus-visible` pseudo-class allows browsers to display focus indicators according to their input-modality heuristics.

Tailwind CSS example:

```tsx
<button
  type="button"
  className="rounded-md px-4 py-2 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600"
>
  Save
</button>
```

Ensure that focus indicators remain visible against surrounding backgrounds.

# 🗁 ARIA Attributes

ARIA stands for Accessible Rich Internet Applications.

It provides attributes that communicate additional semantic information and interaction states to assistive technologies.

ARIA is especially useful when creating custom interactive widgets that cannot be fully described using native HTML elements.

Common attributes include:

| Attribute | Purpose |
| --- | --- |
| `aria-label` | Provides an accessible name |
| `aria-labelledby` | References an element that provides the accessible name |
| `aria-describedby` | References additional descriptive information |
| `aria-expanded` | Communicates expanded or collapsed state |
| `aria-controls` | Identifies an element controlled by the current element |
| `aria-hidden` | Removes content from the accessibility tree |
| `aria-live` | Identifies a region where updates may be announced |
| `aria-invalid` | Communicates invalid input |
| `aria-required` | Communicates that a field is required |
| `aria-selected` | Communicates selection state |
| `aria-pressed` | Communicates the pressed state of a toggle button |

Example:

```tsx
<button
  type="button"
  aria-label="Open navigation"
  aria-expanded={isOpen}
  aria-controls="main-navigation"
>
  <MenuIcon />
</button>
```

Important ARIA principles:

* Prefer native HTML semantics when available.
* Do not add unnecessary ARIA roles.
* Do not use ARIA to compensate for incorrect HTML.
* Keep dynamic state attributes synchronized with actual component state.
* Ensure referenced IDs exist when their attributes are used.
* Follow the appropriate ARIA interaction pattern.

# 🗁 Screen Reader Support

Screen readers communicate interface information through synthesized speech or other output methods.

Examples include:

* NVDA.
* JAWS.
* VoiceOver.
* TalkBack.

Accessible components should expose meaningful information to these technologies.

For example, an icon-only button should have an accessible name:

```tsx
<button
  type="button"
  aria-label="Delete item"
>
  <TrashIcon aria-hidden="true" />
</button>
```

The decorative icon is hidden from the accessibility tree, while the button retains its accessible name.

For dynamically updated information, consider a live region:

```tsx
function SaveStatus({ saved }: { saved: boolean }) {
  return (
    <p role="status">
      {saved ? "Changes saved successfully." : ""}
    </p>
  );
}
```

The `status` role provides a polite live region for advisory updates.

Use live regions carefully. Announcing every minor interface change can create an overwhelming experience.

# 🗁 Color Contrast

Text and interface controls must have sufficient contrast against their backgrounds.

WCAG contrast requirements commonly used for Level AA include:

| Content | Minimum contrast ratio |
| --- | ---: |
| Normal text | 4.5:1 |
| Large text | 3:1 |
| Relevant non-text UI components and graphical objects | 3:1 |

Large text generally means at least 18pt regular or 14pt bold.

Example:

```css
.text-primary {
  color: #0f172a;
  background: #ffffff;
}
```

Avoid relying only on color to communicate meaning.

For example, an error should not be identified only through a red border.

Provide an accompanying message or icon:

```tsx
<div>
  <label htmlFor="email">
    Email Address
  </label>

  <input
    id="email"
    aria-invalid="true"
    aria-describedby="email-error"
  />

  <p id="email-error">
    Email address is required.
  </p>
</div>
```

Contrast should be evaluated for actual rendered colors, including text, backgrounds, borders, and interactive states.

# 🗁 Accessible Component States

Interactive components should expose their state visually and semantically.

Common states include:

* Default.
* Hover.
* Focus.
* Active.
* Selected.
* Disabled.
* Loading.
* Expanded.
* Error.
* Success.

For example:

```tsx
<button
  type="button"
  disabled={isLoading}
  aria-busy={isLoading}
>
  {isLoading ? "Saving..." : "Save Changes"}
</button>
```

The disabled attribute prevents ordinary user interaction with the button.

The `aria-busy` attribute communicates that the relevant element is currently being updated.

For a component with dynamically changing content, ensure that state changes are communicated appropriately to assistive technologies.

# 🗁 Accessible Component APIs

Accessibility should be part of the public API of reusable components.

For example:

```tsx
type InputProps = {
  id: string;
  label: string;
  value: string;
  onChange: (value: string) => void;
  error?: string;
  hint?: string;
  required?: boolean;
};
```

Implementation:

```tsx
function Input({
  id,
  label,
  value,
  onChange,
  error,
  hint,
  required = false,
}: InputProps) {
  const descriptionId = `${id}-description`;
  const errorId = `${id}-error`;

  const describedBy = [
    hint ? descriptionId : null,
    error ? errorId : null,
  ]
    .filter(Boolean)
    .join(" ") || undefined;

  return (
    <div>
      <label htmlFor={id}>
        {label}
        {required && <span> (required)</span>}
      </label>

      <input
        id={id}
        value={value}
        required={required}
        aria-invalid={Boolean(error)}
        aria-describedby={describedBy}
        onChange={(event) => onChange(event.target.value)}
      />

      {hint && (
        <p id={descriptionId}>
          {hint}
        </p>
      )}

      {error && (
        <p id={errorId}>
          {error}
        </p>
      )}
    </div>
  );
}
```

Usage:

```tsx
<Input
  id="email"
  label="Email Address"
  value={email}
  onChange={setEmail}
  hint="Use your work email address."
  error={emailError}
  required
/>
```

A reusable component should provide accessible defaults while still allowing consumers to customize legitimate requirements.

In larger libraries, consider supporting additional properties such as:

* `aria-label`.
* `aria-labelledby`.
* `aria-describedby`.
* `disabled`.
* `required`.
* Native HTML attributes.

Avoid requiring consumers to manually recreate accessibility behavior that the component should already provide.

# 🗁 Accessibility in Next.js Applications

Accessibility considerations apply to the entire application, not just individual React components.

In Next.js applications, important areas include:

**Navigation**

Use semantic links and navigation landmarks.

**Route changes**

Ensure users can understand when navigation occurs. Consider document titles, headings, and focus behavior.

**Images**

Provide appropriate alternative text for meaningful images.

**Forms**

Use associated labels and accessible validation feedback.

**Dynamic content**

Communicate important updates using appropriate live-region patterns.

**Dialogs and overlays**

Manage focus and keyboard interaction correctly.

**Metadata**

Provide meaningful page titles and descriptions.

Next.js applications should be tested with both automated tools and real assistive technologies.

# 🗁 Testing Accessible Components

Accessibility testing should be part of the component development process.

Use several testing approaches.

**Keyboard testing**

Test the component without a mouse.

Verify:

* Every interactive element is reachable.
* Focus indicators are visible.
* Keyboard interactions work as expected.
* Focus does not become trapped unexpectedly.
* Focus returns appropriately after closing overlays.

**Screen reader testing**

Use screen readers to verify:

* Accessible names.
* Element roles.
* State announcements.
* Form labels.
* Error messages.
* Dynamic content updates.

**Automated testing**

Useful tools include:

* <Entity value="axe-core" category="software" disambig="Automated accessibility testing engine"/> — <Link url="https://github.com/dequelabs/axe-core" title="axe-core"/>.
* <Entity value="Lighthouse" category="software" disambig="Web performance and quality auditing tool"/> — <Link url="https://developer.chrome.com/docs/lighthouse" title="Lighthouse"/>.
* <Entity value="Accessibility Insights" category="software" disambig="Accessibility testing tools by Microsoft"/> — <Link url="https://accessibilityinsights.io/" title="Accessibility Insights"/>.
* <Entity value="WAVE" category="software" disambig="Web accessibility evaluation tool"/> — <Link url="https://wave.webaim.org/" title="WAVE"/>.

Automated tools can detect many common issues, but they cannot establish complete accessibility on their own.

Manual evaluation remains necessary.

# 🗁 Accessibility Testing with React

The React Testing Library ecosystem provides tools for testing components through accessible roles and names.

Example:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";

function SaveButton({
  onSave,
}: {
  onSave: () => void;
}) {
  return (
    <button type="button" onClick={onSave}>
      Save Changes
    </button>
  );
}

it("calls the save handler when activated", async () => {
  const user = userEvent.setup();
  const onSave = vi.fn();

  render(<SaveButton onSave={onSave} />);

  const button = screen.getByRole("button", {
    name: "Save Changes",
  });

  await user.click(button);

  expect(onSave).toHaveBeenCalledOnce();
});
```

Testing through roles and accessible names encourages components to expose the semantics users and assistive technologies rely on.

For keyboard behavior:

```tsx
it("supports keyboard activation", async () => {
  const user = userEvent.setup();
  const onSave = vi.fn();

  render(<SaveButton onSave={onSave} />);

  await user.tab();

  expect(
    screen.getByRole("button", {
      name: "Save Changes",
    })
  ).toHaveFocus();

  await user.keyboard("{Enter}");

  expect(onSave).toHaveBeenCalledOnce();
});
```

Additional tests should cover focus order, disabled states, error messages, and the interaction requirements of complex widgets.

# 🗁 Common Accessibility Mistakes

| Mistake | Better approach |
| --- | --- |
| Using clickable `<div>` elements | Use semantic buttons or links |
| Missing image alternatives | Provide meaningful `alt` text or empty `alt` for decorative images |
| Using placeholders instead of labels | Associate persistent labels with controls |
| Removing focus outlines | Provide visible focus indicators |
| Ignoring keyboard navigation | Implement the expected keyboard behavior |
| Using ARIA unnecessarily | Prefer native HTML semantics |
| Incorrect ARIA roles | Follow established interaction patterns |
| Communicating errors only through color | Provide text and appropriate state information |
| Poor dialog focus management | Move, contain, and restore focus appropriately |
| Ignoring dynamic announcements | Use appropriate live-region semantics |
| Relying only on automated tools | Combine automated and manual testing |
| Treating accessibility as a final step | Include accessibility in component design from the beginning |

# 🗁 Practical Exercise: Build an Accessible Form

Create a registration form with:

* Full name.
* Email address.
* Password.
* Confirm password.
* Terms and conditions checkbox.
* Submit button.

Requirements:

* Use semantic HTML.
* Associate labels with controls.
* Provide required field indicators.
* Validate input.
* Display accessible error messages.
* Use `aria-invalid` where appropriate.
* Connect descriptions and errors using `aria-describedby`.
* Support keyboard navigation.
* Provide understandable success feedback.

# 🗁 Practical Exercise: Build an Accessible Dialog

Create a reusable confirmation dialog.

Requirements:

* Open and close through buttons.
* Provide an accessible name.
* Move focus into the dialog.
* Support keyboard navigation.
* Handle Escape appropriately.
* Prevent interaction with background content while modal.
* Restore focus after closing.
* Provide clear action labels.

Use the native `<dialog>` element or an established accessible component primitive.

# 🗁 Practical Exercise: Audit a Component Library

Review your existing reusable components.

Evaluate:

* Buttons.
* Inputs.
* Selects.
* Checkboxes.
* Radio buttons.
* Dropdowns.
* Tabs.
* Dialogs.
* Navigation.
* Alerts.

For each component, verify semantic structure, accessible names, keyboard behavior, focus handling, state communication, and contrast.

Document any accessibility problems and improve the component APIs to prevent the same problems from appearing in future implementations.

# 🗁 Key Takeaways

* Accessible components support users with different abilities and interaction methods.
* WCAG provides guidelines based on perceivable, operable, understandable, and robust principles.
* Semantic HTML should be the foundation of accessible component development.
* Native buttons, links, labels, and form controls provide valuable built-in behavior.
* ARIA communicates additional semantics and state when necessary.
* Keyboard navigation and visible focus indicators are essential.
* Dialogs, menus, tabs, and other complex widgets require pattern-specific interaction behavior.
* Accessible component APIs should provide appropriate names, labels, descriptions, and states.
* Automated testing should be combined with keyboard and screen reader testing.
* Accessibility should be considered throughout component design, implementation, documentation, and maintenance.
