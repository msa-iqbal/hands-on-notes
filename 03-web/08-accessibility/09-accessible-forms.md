# Accessible Forms

Accessible forms allow users to understand, navigate, complete, and submit information regardless of their abilities, input methods, or assistive technologies.

A form is not accessible simply because its controls are visible or functional. Each control needs an accessible name, clear instructions, appropriate semantics, keyboard support, and understandable validation feedback.

# 🗁 Why Form Accessibility Matters

Forms are common interaction points in web applications:

* Login and registration.
* Search and filtering.
* Contact and feedback.
* Checkout and payment.
* Account settings.
* File uploads.
* Multi-step application processes.

Poorly designed forms can prevent users from identifying fields, understanding requirements, correcting errors, or completing submissions.

# 🗁 Semantic Form Structure

Use native HTML elements to communicate the purpose and structure of a form.

```html
<form action="/register" method="post">
  <h1>Create an Account</h1>

  <div>
    <label for="name">Full name</label>
    <input
      type="text"
      id="name"
      name="name"
      autocomplete="name"
      required
    />
  </div>

  <div>
    <label for="email">Email address</label>
    <input
      type="email"
      id="email"
      name="email"
      autocomplete="email"
      required
    />
  </div>

  <button type="submit">Create account</button>
</form>
```

Important elements:

* `<form>` identifies a form.
* `<label>` provides an accessible name for a control.
* `<input>` collects user data.
* `<button>` provides an interactive action.
* `<fieldset>` groups related controls.
* `<legend>` names a group of controls.

Use headings to organize longer forms and preserve a logical document structure.

# 🗁 Labels and Accessible Names

Every form control should have an accessible name that clearly communicates its purpose.

The preferred approach is an explicitly associated label.

**Explicit label association**

Connect the label's `for` attribute to the control's unique `id`.

```html
<label for="email">Email address</label>

<input
  type="email"
  id="email"
  name="email"
/>
```

This association provides several benefits:

* Screen readers can identify the control.
* Clicking the label focuses the associated input.
* The label remains visible while the user enters information.
* The control receives a meaningful accessible name.

**Implicit label association**

A control can also be placed inside its label.

```html
<label>
  Email address

  <input
    type="email"
    name="email"
  />
</label>
```

Both approaches are valid. Explicit association is often easier to maintain in complex forms.

**Avoid placeholders as labels**

A placeholder provides an example or hint, not a reliable replacement for a label.

```html
<!-- Avoid -->
<input
  type="email"
  placeholder="Enter your email"
/>
```

Prefer:

```html
<label for="email">Email address</label>

<input
  type="email"
  id="email"
  name="email"
  placeholder="name@example.com"
/>
```

Placeholders can disappear when users enter information and may have insufficient contrast.

**Accessible names with ARIA**

`aria-label` can provide an accessible name when a visible label is not practical.

```html
<input
  type="search"
  aria-label="Search documentation"
/>
```

`aria-labelledby` can reference existing text.

```html
<h2 id="search-heading">Search documentation</h2>

<input
  type="search"
  aria-labelledby="search-heading"
/>
```

Prefer visible, associated HTML labels for ordinary form controls. ARIA should complement native semantics rather than unnecessarily replace them.

# 🗁 Grouping Related Controls

Use `<fieldset>` and `<legend>` when multiple controls belong to the same logical group.

**Radio button group**

```html
<fieldset>
  <legend>Preferred contact method</legend>

  <label>
    <input
      type="radio"
      name="contact"
      value="email"
    />
    Email
  </label>

  <label>
    <input
      type="radio"
      name="contact"
      value="phone"
    />
    Phone
  </label>
</fieldset>
```

The legend communicates the question shared by the radio buttons.

**Checkbox group**

```html
<fieldset>
  <legend>Select your interests</legend>

  <label>
    <input
      type="checkbox"
      name="interests"
      value="frontend"
    />
    Frontend development
  </label>

  <label>
    <input
      type="checkbox"
      name="interests"
      value="backend"
    />
    Backend development
  </label>
</fieldset>
```

Use fieldsets for meaningful groups, not automatically around every individual input.

# 🗁 Help Text and Instructions

Some controls need additional instructions beyond their labels.

Use visible descriptive text and associate it with the control using `aria-describedby`.

```html
<label for="password">Password</label>

<p id="password-help">
  Use at least 12 characters.
</p>

<input
  type="password"
  id="password"
  name="password"
  autocomplete="new-password"
  aria-describedby="password-help"
/>
```

A screen reader can announce the associated description when the user interacts with the input.

Multiple descriptive elements can be referenced using space-separated IDs.

```html
<label for="username">Username</label>

<p id="username-help">
  Your username must be unique.
</p>

<p id="username-format">
  Maximum 20 characters.
</p>

<input
  type="text"
  id="username"
  name="username"
  aria-describedby="username-help username-format"
/>
```

Keep instructions concise and close to the relevant control.

# 🗁 Required Fields

Clearly communicate which fields are required.

Use the native `required` attribute to expose the requirement programmatically.

```html
<label for="email">
  Email address <span>(required)</span>
</label>

<input
  type="email"
  id="email"
  name="email"
  required
/>
```

If a form has many required fields, another approach is to explain the convention near the form heading.

```html
<p>Fields marked with an asterisk are required.</p>

<label for="name">
  Full name *
</label>

<input
  type="text"
  id="name"
  name="name"
  required
/>
```

Best practices:

* Make required status visually clear.
* Use the native `required` attribute.
* Do not communicate required status through color alone.
* Clearly identify optional fields when that is the chosen convention.
* Avoid making unnecessary fields mandatory.

`aria-required="true"` is mainly useful for custom controls that do not expose native required semantics. It does not enforce validation.

# 🗁 Input Types and Attributes

Choose the appropriate input type for the information being collected.

```html
<input type="text" />
<input type="email" />
<input type="password" />
<input type="tel" />
<input type="url" />
<input type="number" />
<input type="date" />
<input type="time" />
<input type="search" />
<input type="checkbox" />
<input type="radio" />
<input type="file" />
```

Appropriate input types provide:

* Native browser validation.
* Better mobile keyboard layouts.
* More useful screen reader semantics.
* Better integration with password managers and autofill.
* Improved user experience.

**Use autocomplete tokens**

The `autocomplete` attribute identifies the type of information expected.

```html
<input
  type="text"
  name="name"
  autocomplete="name"
/>

<input
  type="email"
  name="email"
  autocomplete="email"
/>

<input
  type="tel"
  name="phone"
  autocomplete="tel"
/>

<input
  type="text"
  name="street"
  autocomplete="street-address"
/>

<input
  type="text"
  name="postalCode"
  autocomplete="postal-code"
/>

<input
  type="password"
  name="password"
  autocomplete="new-password"
/>
```

Common autocomplete tokens include:

| Token | Purpose |
| --- | --- |
| `name` | Full name |
| `given-name` | First or given name |
| `family-name` | Last or family name |
| `email` | Email address |
| `username` | Username |
| `current-password` | Existing password |
| `new-password` | New password |
| `tel` | Telephone number |
| `street-address` | Street address |
| `postal-code` | Postal or ZIP code |
| `country-name` | Country name |
| `organization` | Organization |
| `bday` | Date of birth |

Correct autocomplete values improve usability and support password managers.

**Use inputmode when appropriate**

`inputmode` hints which virtual keyboard should appear on mobile devices.

```html
<label for="verification-code">
  Verification code
</label>

<input
  type="text"
  id="verification-code"
  name="verificationCode"
  inputmode="numeric"
  autocomplete="one-time-code"
/>
```

Unlike `type="number"`, `inputmode="numeric"` does not impose numeric value semantics. It is useful for codes that may contain leading zeros.

**Use name and id correctly**

* `id` identifies an element in the document and supports label association.
* `name` identifies the submitted form field.
* `type` defines the control's behavior and semantics.
* `autocomplete` describes the expected information.
* `inputmode` suggests an appropriate virtual keyboard.

Do not omit `name` when a field must be included in traditional form submission.

# 🗁 Native HTML Validation

HTML provides built-in validation attributes.

**Required fields**

```html
<input
  type="text"
  name="username"
  required
/>
```

**Minimum and maximum values**

```html
<input
  type="number"
  name="age"
  min="18"
  max="100"
/>
```

**Minimum and maximum lengths**

```html
<input
  type="text"
  name="username"
  minlength="3"
  maxlength="20"
/>
```

**Pattern validation**

```html
<input
  type="text"
  name="reference"
  pattern="[A-Z]{3}-[0-9]{4}"
  title="Use the format ABC-1234"
/>
```

The pattern attribute validates the entire input value.

Use patterns only when the format is genuinely required. Overly restrictive patterns can reject valid information, particularly names, addresses, and international telephone numbers.

**Type validation**

```html
<input
  type="email"
  name="email"
  required
/>

<input
  type="url"
  name="website"
/>
```

Browsers provide native validation based on the selected input type.

**JavaScript validation methods**

The Constraint Validation API provides programmatic access to validation.

```javascript
const form = document.querySelector("#registration-form");

form.addEventListener("submit", (event) => {
  if (!form.checkValidity()) {
    event.preventDefault();

    form.reportValidity();
  }
});
```

Important methods:

| Method | Purpose |
| --- | --- |
| `checkValidity()` | Checks whether controls satisfy their constraints |
| `reportValidity()` | Checks validity and asks the browser to display validation feedback |
| `setCustomValidity()` | Sets a custom validation message |

Custom validation example:

```html
<label for="password">Password</label>

<input
  type="password"
  id="password"
  name="password"
  required
/>

<label for="confirm-password">
  Confirm password
</label>

<input
  type="password"
  id="confirm-password"
  name="confirmPassword"
  required
/>
```

```javascript
const password = document.querySelector("#password");
const confirmation = document.querySelector("#confirm-password");

function validatePassword() {
  if (confirmation.value !== password.value) {
    confirmation.setCustomValidity("Passwords do not match.");
  } else {
    confirmation.setCustomValidity("");
  }
}

confirmation.addEventListener("input", validatePassword);
password.addEventListener("input", validatePassword);
```

An empty custom validity message clears the custom error.

Always provide a way to correct invalid input and avoid overriding useful native validation behavior unnecessarily.

# 🗁 Accessible Error Messages

Error messages must explain what went wrong and how the user can correct it.

Do not rely exclusively on:

* Red borders.
* Error icons.
* Color changes.
* Browser tooltips.
* Visual positioning.

Use text-based error messages associated with their controls.

**Inline error messages**

```html
<label for="email">Email address</label>

<input
  type="email"
  id="email"
  name="email"
  required
  aria-invalid="true"
  aria-describedby="email-error"
/>

<p id="email-error">
  Enter a valid email address.
</p>
```

Important attributes:

* `aria-invalid="true"` communicates that the control contains invalid data.
* `aria-describedby` associates the error message with the control.
* The error text explains the problem.

Remove `aria-invalid="true"` when the field becomes valid.

Do not mark fields invalid before validation has established that an error exists.

**Validation summary**

For longer forms, provide a summary of errors near the beginning of the form after an unsuccessful submission.

```html
<div
  id="error-summary"
  tabindex="-1"
  aria-labelledby="error-heading"
>
  <h2 id="error-heading">
    There are 2 errors in your form
  </h2>

  <ul>
    <li>
      <a href="#email">
        Enter a valid email address.
      </a>
    </li>

    <li>
      <a href="#password">
        Password must contain at least 12 characters.
      </a>
    </li>
  </ul>
</div>
```

The links should navigate users directly to the affected controls.

After rendering the summary following a failed submission, move focus to it.

```javascript
const errorSummary = document.querySelector("#error-summary");

errorSummary.focus();
```

The `tabindex="-1"` attribute makes the summary programmatically focusable without adding it to the normal Tab sequence.

**Combining inline errors and a summary**

A robust validation experience can include:

* An error summary at the top.
* Links to invalid fields.
* Inline error messages beside the affected controls.
* `aria-invalid` on invalid controls.
* `aria-describedby` connecting controls to their messages.

This helps users understand the overall problem and correct individual fields.

# 🗁 Validation Timing

Validation timing affects both usability and accessibility.

A practical strategy is:

* Validate the complete form when the user submits it.
* Provide immediate feedback when a user corrects an existing error.
* Validate on blur carefully when it improves the experience.
* Avoid announcing errors aggressively on every keystroke.
* Preserve user-entered values when validation fails.

Aggressive validation can interrupt screen reader users and make forms frustrating to complete.

For example, displaying an error immediately after a user types the first character of an email address may be unnecessary. Wait until an appropriate validation point.

# 🗁 Client-Side and Server-Side Validation

Client-side validation improves the user experience, but it is not a security boundary.

Users can bypass browser validation by:

* Disabling JavaScript.
* Modifying HTML attributes.
* Sending requests directly through HTTP clients.
* Manipulating form submissions.
* Changing values in browser developer tools.

Always validate submitted data on the server.

A reliable architecture uses:

* Client-side validation for fast feedback.
* Server-side validation for authoritative enforcement.
* Clear error responses for rejected data.
* Consistent validation rules where practical.

Never trust client-provided values simply because they passed browser validation.

# 🗁 Accessible Checkboxes and Radio Buttons

Checkboxes allow independent selections. Radio buttons allow one selection from a group.

Use native HTML controls and visible labels.

**Checkbox**

```html
<label>
  <input
    type="checkbox"
    name="newsletter"
    value="yes"
  />

  Subscribe to the newsletter
</label>
```

**Radio buttons**

```html
<fieldset>
  <legend>Account type</legend>

  <label>
    <input
      type="radio"
      name="accountType"
      value="personal"
      required
    />

    Personal
  </label>

  <label>
    <input
      type="radio"
      name="accountType"
      value="business"
    />

    Business
  </label>
</fieldset>
```

Best practices:

* Give each control a meaningful label.
* Use the same `name` for radio buttons in one group.
* Use unique values for different choices.
* Group related controls with `<fieldset>` and `<legend>`.
* Ensure controls are keyboard accessible.
* Provide visible focus indicators.
* Make the clickable label area comfortable to use.

# 🗁 Accessible Select Controls

Native `<select>` elements provide built-in keyboard and assistive technology support.

```html
<label for="country">Country</label>

<select
  id="country"
  name="country"
  required
>
  <option value="">Select a country</option>
  <option value="bd">Bangladesh</option>
  <option value="in">India</option>
  <option value="us">United States</option>
</select>
```

For larger forms, group related options using `<optgroup>`.

```html
<label for="framework">Framework</label>

<select id="framework" name="framework">
  <option value="">Choose a framework</option>

  <optgroup label="Frontend">
    <option value="react">React</option>
    <option value="vue">Vue</option>
  </optgroup>

  <optgroup label="Backend">
    <option value="express">Express</option>
    <option value="nestjs">NestJS</option>
  </optgroup>
</select>
```

Avoid replacing native selects with custom dropdowns unless the design requires functionality that native controls cannot provide.

# 🗁 Accessible Custom Controls

Custom controls may be necessary for specialized interactions, but they introduce additional accessibility responsibilities.

A custom control must correctly implement:

* Accessible name.
* Appropriate role.
* Keyboard interaction.
* Focus management.
* State communication.
* Screen reader announcements.
* Disabled and selected states.
* High-contrast and visible focus behavior.

For example, a custom checkbox may require:

```html
<div
  role="checkbox"
  aria-checked="false"
  tabindex="0"
>
  Accept terms and conditions
</div>
```

However, this markup alone is not a complete checkbox implementation. JavaScript must handle Space key interaction, state changes, and accurate `aria-checked` updates.

A native checkbox is generally preferable:

```html
<label>
  <input
    type="checkbox"
    name="terms"
    required
  />

  Accept terms and conditions
</label>
```

Native controls provide substantial accessibility behavior automatically.

**Custom comboboxes**

A custom searchable dropdown is especially complex. It may need:

* `role="combobox"`.
* `aria-expanded`.
* `aria-controls`.
* `aria-activedescendant`.
* A correctly structured listbox.
* Arrow key navigation.
* Enter and Escape handling.
* Proper focus and selection management.

Follow the WAI-ARIA Authoring Practices for the specific interaction pattern rather than inventing keyboard behavior.

# 🗁 Accessible File Uploads

File inputs should have visible labels and clear instructions.

```html
<label for="avatar">Profile picture</label>

<p id="avatar-help">
  Upload a PNG or JPEG image up to 5 MB.
</p>

<input
  type="file"
  id="avatar"
  name="avatar"
  accept="image/png, image/jpeg"
  aria-describedby="avatar-help"
/>
```

Best practices:

* Associate the input with a visible label.
* Explain accepted file types.
* Communicate file size limits.
* Display selected file names.
* Provide clear feedback for invalid uploads.
* Allow users to remove or replace selected files.
* Validate file type and size on the server.

The `accept` attribute guides the file picker but does not guarantee that uploaded files are valid.

# 🗁 Multi-Step Forms

Long forms are sometimes divided into multiple steps.

A multi-step form should communicate:

* The current step.
* The total number of steps.
* The purpose of each step.
* Whether previous steps can be revisited.
* What information is required.
* Whether entered information is preserved.

Example:

```html
<form>
  <section aria-labelledby="step-heading">
    <p>Step 2 of 4</p>

    <h1 id="step-heading">
      Contact Information
    </h1>

    <label for="email">Email address</label>

    <input
      type="email"
      id="email"
      name="email"
      autocomplete="email"
      required
    />

    <button type="button">Previous</button>
    <button type="submit">Continue</button>
  </section>
</form>
```

When changing steps:

* Update the page or section heading.
* Move focus to the new step heading or another appropriate starting point.
* Preserve previously entered data.
* Communicate validation errors.
* Avoid unexpected context changes.
* Make navigation controls understandable.

For a progress indicator, use appropriate semantics such as a progress element or clearly labeled text.

# 🗁 Forms Inside Dialogs

Forms sometimes appear in modal dialogs.

An accessible dialog should:

* Have an accessible name.
* Receive focus when opened.
* Keep keyboard focus within the modal while it is active.
* Provide a clear way to close it.
* Restore focus to the element that opened it when closed.
* Preserve a logical reading and interaction order.

Example:

```html
<dialog aria-labelledby="dialog-heading">
  <form method="dialog">
    <h2 id="dialog-heading">
      Update Profile
    </h2>

    <label for="display-name">
      Display name
    </label>

    <input
      type="text"
      id="display-name"
      name="displayName"
    />

    <button value="cancel">
      Cancel
    </button>

    <button value="save">
      Save
    </button>
  </form>
</dialog>
```

The native `<dialog>` element provides useful modal behavior when opened using `showModal()`. Focus management and the complete interaction should still be tested.

# 🗁 Submit and Button Types

Always use the correct button type.

```html
<button type="submit">Submit</button>

<button type="reset">Reset</button>

<button type="button">Cancel</button>
```

Inside a form, a button without an explicit type defaults to `submit`.

Unintended form submission can occur when a button is intended only to perform another action.

Use clear action labels:

* Create account.
* Save changes.
* Send message.
* Continue to payment.
* Upload document.

Avoid vague labels such as "Click here" when a more descriptive action is possible.

# 🗁 Password Managers and Autofill

Password managers and browser autofill improve accessibility and reduce the amount of information users must enter manually.

Use correct autocomplete tokens:

```html
<label for="username">Username</label>

<input
  type="text"
  id="username"
  name="username"
  autocomplete="username"
/>

<label for="password">Password</label>

<input
  type="password"
  id="password"
  name="password"
  autocomplete="current-password"
/>
```

For registration:

```html
<input
  type="password"
  name="password"
  autocomplete="new-password"
/>
```

Avoid unnecessarily disabling autocomplete. Doing so can make forms harder to use and interfere with password managers.

# 🗁 Accessible Form Design Checklist

Before releasing a form, verify the following:

**Structure and labels**

* Every input has an accessible name.
* Labels are visibly associated with their controls.
* Related controls are grouped appropriately.
* Headings describe form sections.
* Instructions are clear and concise.

**Keyboard accessibility**

* All controls can be reached using the keyboard.
* Focus order is logical.
* Focus indicators are visible.
* Custom controls support expected keyboard interaction.
* Dialog focus is managed correctly.

**Validation**

* Required fields are identified.
* Error messages explain how to fix problems.
* Invalid controls expose their state.
* Error summaries link to affected fields.
* Focus moves appropriately after failed submission.
* User-entered information is preserved.

**Responsive and visual design**

* Labels and instructions remain readable when zoomed.
* Controls are usable on mobile devices.
* Text and interface elements have sufficient contrast.
* Errors are not communicated through color alone.
* Touch targets are sufficiently large.

**Testing**

* Test with keyboard-only navigation.
* Test with screen readers.
* Test browser zoom and text resizing.
* Test mobile input methods.
* Run automated accessibility checks.
* Verify server-side validation.

# 🗁 Relevant WCAG Success Criteria

The following WCAG criteria are particularly relevant to accessible forms.

| Success Criterion | Level | Purpose |
| --- | --- | --- |
| 1.3.1 Info and Relationships | A | Programmatic relationships and structure |
| 1.3.5 Identify Input Purpose | AA | Identify common personal information fields |
| 1.4.3 Contrast (Minimum) | AA | Text contrast |
| 1.4.11 Non-text Contrast | AA | Contrast of relevant controls and visual information |
| 2.1.1 Keyboard | A | Keyboard accessibility |
| 2.4.3 Focus Order | A | Meaningful focus sequence |
| 2.4.7 Focus Visible | AA | Visible keyboard focus |
| 2.5.8 Target Size (Minimum) | AA | Minimum target size, subject to defined exceptions |
| 3.2.2 On Input | A | Avoid unexpected context changes |
| 3.3.1 Error Identification | A | Identify input errors |
| 3.3.2 Labels or Instructions | A | Provide labels and instructions |
| 3.3.3 Error Suggestion | AA | Suggest corrections when known |
| 3.3.7 Redundant Entry | A | Avoid requiring previously entered information again |
| 3.3.8 Accessible Authentication (Minimum) | AA | Reduce cognitive-function-test barriers during authentication |
| 4.1.2 Name, Role, Value | A | Expose interface component semantics and states |

WCAG requirements should be evaluated in the context of the complete interaction, not merely the presence of individual HTML attributes.

# 🗁 Common Accessibility Mistakes

* Using placeholders instead of labels.
* Omitting labels from icon-only controls.
* Using generic error messages.
* Relying only on red borders to identify errors.
* Displaying validation errors without associating them with controls.
* Removing keyboard focus indicators.
* Creating custom controls without keyboard support.
* Disabling autocomplete unnecessarily.
* Using restrictive patterns that reject valid user information.
* Moving focus unpredictably.
* Clearing all form fields after a validation failure.
* Relying only on client-side validation.
* Using buttons without appropriate types.
* Failing to communicate progress in multi-step forms.

# 🗁 Best Practices

* Prefer native HTML form controls.
* Associate every control with a visible label.
* Use fieldsets and legends for related controls.
* Provide clear instructions before users need them.
* Use appropriate input types and autocomplete tokens.
* Keep validation understandable and predictable.
* Associate error messages with invalid controls.
* Provide an error summary for complex forms.
* Preserve user input after unsuccessful submission.
* Ensure every interaction works with a keyboard.
* Test with real assistive technologies.
* Validate data on the server.

# 🗁 Summary

Accessible forms are built on semantic HTML, clear labels, understandable instructions, keyboard accessibility, and effective validation.

Native HTML controls should be the default because they provide established browser and assistive technology behavior. ARIA should be introduced when additional semantics or state communication are genuinely needed.

A well-designed form does more than collect data: it helps users understand what is expected, complete the task efficiently, and recover from mistakes without unnecessary barriers.
