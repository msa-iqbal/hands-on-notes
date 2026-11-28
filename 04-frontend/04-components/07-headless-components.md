# Headless Components

Headless components are reusable UI components that provide functionality, behavior, and interaction logic without enforcing a specific visual design.

They separate a component's behavior from its presentation.

Instead of providing a fully styled button, dropdown, dialog, or select menu, a headless component provides the underlying functionality while allowing developers to control how the interface looks.

This approach is particularly useful when building custom design systems, reusable component libraries, and applications with unique visual requirements.

# 🗁 What Are Headless Components?

A headless component provides the logic and behavior of a UI element without prescribing its visual appearance.

For example, a traditional dropdown component might provide:

* Dropdown positioning.
* Menu visibility.
* Item selection.
* Keyboard navigation.
* Focus management.
* Accessibility attributes.
* Default styling.

A headless dropdown provides the behavioral functionality but leaves the visual presentation to the developer.

Conceptually:

```text
Headless Component
       |
       v
Behavior and Logic
       |
       v
Developer-Defined UI
       |
       v
Rendered Interface
```

The developer controls the markup, styling, layout, and visual design.

# 🗁 Headless vs Traditional Components

Traditional components usually combine behavior and presentation.

Headless components separate them.

**Traditional component:**

```tsx
function Button() {
  return (
    <button className="rounded-lg bg-blue-600 px-4 py-2 text-white">
      Click Me
    </button>
  );
}
```

The component includes both its behavior and visual styling.

**Headless component:**

```tsx
import { useState } from "react";

function useToggle() {
  const [isOpen, setIsOpen] = useState(false);

  function toggle() {
    setIsOpen((current) => !current);
  }

  return {
    isOpen,
    toggle,
    open: () => setIsOpen(true),
    close: () => setIsOpen(false),
  };
}
```

A consumer can decide how to present the state:

```tsx
function CustomDropdown() {
  const { isOpen, toggle, close } = useToggle();

  return (
    <div>
      <button type="button" onClick={toggle}>
        Options
      </button>

      {isOpen && (
        <div className="custom-menu">
          <button type="button" onClick={close}>
            Close Menu
          </button>
        </div>
      )}
    </div>
  );
}
```

This example illustrates the separation of state logic and presentation. A production dropdown also needs appropriate keyboard interactions, focus management, dismissal behavior, and accessibility semantics.

# 🗁 Why Use Headless Components?

Headless components are useful when developers need complete control over the visual design while retaining reusable interaction logic.

Important benefits include:

**Design flexibility**

Developers can implement different visual designs using the same underlying behavior.

**Reusable behavior**

Interaction logic can be shared across multiple applications and components.

**Styling independence**

Components are not tied to a specific CSS framework or visual theme.

**Design system integration**

Headless behavior can be combined with an organization's own design tokens and components.

**Reduced duplication**

Common interaction requirements can be implemented once and reused.

**Customization**

Developers can control markup, layout, styles, and component composition.

# 🗁 Headless UI Architecture

A headless component commonly separates responsibilities into different layers.

```text
Application
    |
    v
Presentation Layer
    |
    |-- JSX
    |-- CSS / Tailwind
    |-- Design Tokens
    |
    v
Headless Logic Layer
    |
    |-- State Management
    |-- Event Handling
    |-- Keyboard Interaction
    |-- Focus Management
    |-- Accessibility Behavior
    |
    v
React and Browser APIs
```

The presentation layer consumes state and behavior from the headless layer.

This separation allows developers to change the visual interface without rewriting the underlying interaction logic.

# 🗁 Headless Components vs Hooks

Headless components and custom hooks are related, but they are not identical.

**Custom hooks**

Custom hooks encapsulate reusable React logic.

Example:

```tsx
import { useState } from "react";

function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  function increment() {
    setCount((value) => value + 1);
  }

  function decrement() {
    setCount((value) => value - 1);
  }

  return {
    count,
    increment,
    decrement,
  };
}
```

Usage:

```tsx
function Counter() {
  const { count, increment, decrement } = useCounter();

  return (
    <div>
      <p>{count}</p>

      <button type="button" onClick={decrement}>
        Decrease
      </button>

      <button type="button" onClick={increment}>
        Increase
      </button>
    </div>
  );
}
```

**Headless components**

Headless components can provide a higher-level abstraction around UI behavior.

They may expose:

* Custom hooks.
* State and event handlers.
* Accessibility properties.
* Render props.
* Compound component APIs.
* Behavior-oriented component primitives.

A custom hook can be the implementation mechanism for a headless component, but a headless component can provide a more complete interaction API.

# 🗁 Headless Dropdown Example

A dropdown is a useful example because its interaction behavior can be separated from its appearance.

A simple state hook:

```tsx
import { useState } from "react";

function useDropdown() {
  const [isOpen, setIsOpen] = useState(false);

  return {
    isOpen,

    open() {
      setIsOpen(true);
    },

    close() {
      setIsOpen(false);
    },

    toggle() {
      setIsOpen((current) => !current);
    },
  };
}
```

A presentation component:

```tsx
function Dropdown() {
  const { isOpen, toggle, close } = useDropdown();

  return (
    <div className="relative">
      <button
        type="button"
        onClick={toggle}
        aria-expanded={isOpen}
        aria-controls="dropdown-menu"
      >
        Open Menu
      </button>

      {isOpen && (
        <div id="dropdown-menu" className="dropdown-menu">
          <button type="button" onClick={close}>
            Profile
          </button>

          <button type="button" onClick={close}>
            Settings
          </button>
        </div>
      )}
    </div>
  );
}
```

This example demonstrates basic state and presentation separation.

A production menu or listbox requires a carefully implemented interaction pattern. For example, a menu generally needs keyboard navigation and menu-item semantics, while a listbox follows a different keyboard and selection model.

Use an established accessible primitive when those interaction requirements are needed.

# 🗁 Headless Dialog Example

A dialog requires state management, visibility control, and interaction behavior.

A basic state hook:

```tsx
import { useState } from "react";

function useDialog() {
  const [isOpen, setIsOpen] = useState(false);

  return {
    isOpen,
    open: () => setIsOpen(true),
    close: () => setIsOpen(false),
  };
}
```

A consumer can decide how to render it:

```tsx
function DeleteDialog() {
  const { isOpen, open, close } = useDialog();

  return (
    <>
      <button type="button" onClick={open}>
        Delete Item
      </button>

      {isOpen && (
        <div className="dialog-backdrop">
          <section
            className="dialog"
            role="dialog"
            aria-modal="true"
            aria-labelledby="dialog-title"
          >
            <h2 id="dialog-title">
              Delete this item?
            </h2>

            <p>This action cannot be undone.</p>

            <button type="button" onClick={close}>
              Cancel
            </button>

            <button type="button" onClick={close}>
              Confirm
            </button>
          </section>
        </div>
      )}
    </>
  );
}
```

This is only a simplified demonstration of the API.

A production dialog must also handle focus entry, focus trapping, focus restoration, Escape behavior, background interaction, and appropriate dismissal rules.

The HTML `dialog` element or an established dialog primitive can provide a stronger foundation for these requirements.

# 🗁 Headless Components with Render Props

Render props allow a headless component to expose behavior while the consumer controls rendering.

Example:

```tsx
import { useState } from "react";

type ToggleProps = {
  children: (state: {
    isOpen: boolean;
    toggle: () => void;
  }) => React.ReactNode;
};

function Toggle({ children }: ToggleProps) {
  const [isOpen, setIsOpen] = useState(false);

  function toggle() {
    setIsOpen((current) => !current);
  }

  return children({
    isOpen,
    toggle,
  });
}
```

Usage:

```tsx
function Example() {
  return (
    <Toggle>
      {({ isOpen, toggle }) => (
        <div>
          <button type="button" onClick={toggle}>
            Toggle
          </button>

          {isOpen && <p>Content is visible.</p>}
        </div>
      )}
    </Toggle>
  );
}
```

The headless component owns the state, while the consumer controls the rendered interface.

Render props are useful when consumers need direct control over the presentation of a component's behavior.

# 🗁 Headless Components with Compound Components

Compound components allow related components to work together while sharing internal state.

For example:

```tsx
<Tabs defaultValue="overview">
  <Tabs.List>
    <Tabs.Trigger value="overview">
      Overview
    </Tabs.Trigger>

    <Tabs.Trigger value="settings">
      Settings
    </Tabs.Trigger>
  </Tabs.List>

  <Tabs.Content value="overview">
    Overview content
  </Tabs.Content>

  <Tabs.Content value="settings">
    Settings content
  </Tabs.Content>
</Tabs>
```

A headless tabs implementation can manage:

* Active tab state.
* Tab selection.
* Keyboard navigation.
* Focus behavior.
* ARIA relationships.

The consumer can customize the visual presentation of each part.

This pattern is particularly useful for complex components such as tabs, accordions, menus, and dialogs.

# 🗁 Accessibility in Headless Components

Accessibility is one of the most important considerations when developing headless components.

Because headless components often leave markup and styling to consumers, developers must clearly define which accessibility responsibilities are handled by the primitive and which remain with the consumer.

Important requirements include:

**Semantic HTML**

Use appropriate native elements whenever possible.

For example:

* `<button>` for actions.
* `<a>` for navigation.
* `<label>` for form labels.
* `<input>` for text entry.
* `<nav>` for navigation sections.

**Keyboard navigation**

Interactive components should support the expected keyboard behavior for their interaction pattern.

Examples:

* Tab and Shift+Tab for sequential focus navigation.
* Enter and Space for activating buttons.
* Arrow keys for certain composite widgets.
* Escape for dismissing appropriate overlays.

**Accessible names**

Interactive controls must have meaningful accessible names.

**Focus management**

Dialogs, menus, and other interactive overlays may need to manage focus when opening and closing.

**ARIA attributes**

Use ARIA only when necessary and according to the relevant interaction pattern.

For example:

```tsx
<button
  type="button"
  aria-expanded={isOpen}
  aria-controls="menu-content"
>
  Toggle Menu
</button>
```

ARIA should supplement correct semantic HTML, not replace it unnecessarily.

# 🗁 Headless UI Libraries

Several libraries provide headless or unstyled interaction primitives.

<text></text>

**<Entity value="Radix UI" category="software" disambig="React component primitives library"/>**

<Link url="https://www.radix-ui.com/primitives" title="Radix UI Primitives"/>

Provides accessible, unstyled React primitives for dialogs, dropdown menus, popovers, tabs, tooltips, and other interface patterns.

**<Entity value="Headless UI" category="software" disambig="Unstyled accessible UI component library by Tailwind Labs"/>**

<Link url="https://headlessui.com/" title="Headless UI"/>

Provides unstyled, accessible components designed to integrate naturally with Tailwind CSS.

**<Entity value="React Aria Components" category="software" disambig="Accessible React component library by Adobe"/>**

<Link url="https://react-spectrum.adobe.com/react-aria/components.html" title="React Aria Components"/>

Provides accessible React components and interaction patterns with extensive keyboard and assistive-technology support.

**<Entity value="Base UI" category="software" disambig="Unstyled React component library"/>**

<Link url="https://base-ui.com/" title="Base UI"/>

Provides unstyled React components designed for customization and accessible interactions.

**<Entity value="Downshift" category="software" disambig="React primitives for building accessible autocomplete and select components"/>**

<Link url="https://www.downshift-js.com/" title="Downshift"/>

Provides tools for building accessible autocomplete, combobox, and selection experiences.

These libraries have different APIs and design philosophies. Choose one according to the interaction requirements, framework compatibility, customization needs, and maintenance considerations of the project.

# 🗁 Headless Components with Tailwind CSS

Headless components work particularly well with Tailwind CSS because the behavior and styling remain separate.

For example, a component can provide state while Tailwind controls the visual appearance:

```tsx
import { useState } from "react";

function Disclosure() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <section className="rounded-lg border border-gray-200 p-4">
      <button
        type="button"
        className="flex w-full items-center justify-between font-medium"
        aria-expanded={isOpen}
        onClick={() => setIsOpen((value) => !value)}
      >
        Frequently Asked Question

        <span aria-hidden="true">
          {isOpen ? "−" : "+"}
        </span>
      </button>

      {isOpen && (
        <div className="mt-4 text-gray-600">
          This is the answer to the question.
        </div>
      )}
    </section>
  );
}
```

The component uses React for behavior and Tailwind for presentation.

For production disclosure widgets, also consider expected keyboard behavior, semantic structure, and whether a native `<details>` element is more appropriate.

# 🗁 When to Use Headless Components

Headless components are especially useful when:

* Building a custom design system.
* Developing a shared component library.
* Supporting multiple visual themes.
* Creating complex interactive components.
* Reusing behavior across different applications.
* Integrating with Tailwind CSS or CSS Modules.
* Requiring more presentation control than a pre-styled component library provides.

They may be unnecessary when:

* The project needs only a few simple components.
* A complete component library already satisfies the requirements.
* The team does not need extensive visual customization.
* Implementing and maintaining custom interaction logic would create unnecessary complexity.

The objective is not to make every component headless. It is to separate behavior and presentation when doing so provides a meaningful engineering benefit.

# 🗁 Common Headless Component Mistakes

| Mistake | Better approach |
| --- | --- |
| Treating a simple state hook as a complete accessible component | Implement or adopt the full interaction pattern |
| Ignoring keyboard behavior | Follow established keyboard interaction requirements |
| Using incorrect ARIA attributes | Follow the relevant WAI-ARIA pattern |
| Reimplementing complex widgets unnecessarily | Evaluate established headless libraries |
| Mixing presentation into behavior logic | Keep responsibilities clearly separated |
| Exposing too many internal state details | Design a focused public API |
| Ignoring focus management | Handle focus entry, movement, and restoration where required |
| Assuming unstyled means accessible | Test semantics, keyboard use, and assistive-technology behavior |
| Overengineering simple UI elements | Use headless abstractions where they provide real value |

# 🗁 Practical Exercise: Build a Headless Toggle

Create a reusable `useToggle` hook.

Requirements:

* Manage open and closed state.
* Expose `isOpen`.
* Expose `open()`.
* Expose `close()`.
* Expose `toggle()`.
* Allow multiple components to use the hook independently.

Build two different interfaces using the same hook:

* A simple expandable section.
* A custom-styled notification panel.

The objective is to reuse behavior without forcing both interfaces to share the same presentation.

# 🗁 Practical Exercise: Build a Headless Tabs Component

Create a reusable tabs component.

Requirements:

* Support multiple tab items.
* Manage the active tab.
* Allow controlled and uncontrolled usage.
* Support keyboard navigation.
* Provide appropriate ARIA relationships.
* Allow consumers to customize the appearance.

Consider using compound components:

```tsx
<Tabs defaultValue="profile">
  <Tabs.List>
    <Tabs.Trigger value="profile">
      Profile
    </Tabs.Trigger>

    <Tabs.Trigger value="security">
      Security
    </Tabs.Trigger>
  </Tabs.List>

  <Tabs.Content value="profile">
    Profile settings
  </Tabs.Content>

  <Tabs.Content value="security">
    Security settings
  </Tabs.Content>
</Tabs>
```

# 🗁 Key Takeaways

* Headless components separate UI behavior from visual presentation.
* They provide reusable interaction logic without enforcing a specific design.
* Custom hooks, render props, and compound components are common implementation techniques.
* Headless components are useful for custom design systems and reusable component libraries.
* Accessibility, keyboard interaction, and focus management remain essential.
* Radix UI, Headless UI, React Aria, Base UI, and Downshift provide established headless or unstyled building blocks.
* Tailwind CSS and headless components work well together because styling remains customizable.
* Not every component needs to be headless; use the approach when it provides meaningful flexibility and reuse.
