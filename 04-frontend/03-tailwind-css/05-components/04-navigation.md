# Tailwind CSS Navigation

Navigation is an essential part of web application design. It allows users to move between pages, access features, explore content, and understand the structure of an application.

Tailwind CSS provides utility classes for building responsive navigation bars, menus, dropdowns, sidebars, mobile navigation, breadcrumbs, and tab navigation.

This guide follows **Tailwind CSS v4**.

# 🗁 What Is Navigation?

Navigation refers to the collection of links and controls that help users move through a website or application.

Common navigation patterns include:

* Navbar: Main horizontal navigation.
* Sidebar: Vertical navigation, commonly used in dashboards.
* Dropdown menu: Displays additional navigation options.
* Mobile menu: Provides navigation on smaller screens.
* Breadcrumbs: Shows the current page's location in a hierarchy.
* Tabs: Switches between related content sections.

# 🗁 Basic Navigation Bar

A navigation bar usually contains a brand name or logo and a collection of navigation links.

Example:

```html
<nav class="flex items-center justify-between bg-white px-6 py-4 shadow-sm">
  <a href="/" class="text-2xl font-bold text-blue-600">
    MyWebsite
  </a>

  <ul class="flex items-center gap-6">
    <li>
      <a href="/" class="text-gray-700 hover:text-blue-600">
        Home
      </a>
    </li>

    <li>
      <a href="/about" class="text-gray-700 hover:text-blue-600">
        About
      </a>
    </li>

    <li>
      <a href="/services" class="text-gray-700 hover:text-blue-600">
        Services
      </a>
    </li>

    <li>
      <a href="/contact" class="text-gray-700 hover:text-blue-600">
        Contact
      </a>
    </li>
  </ul>
</nav>
```

Important utilities:

| Utility | Purpose |
| --- | --- |
| `flex` | Creates a flex container |
| `items-center` | Aligns items vertically |
| `justify-between` | Distributes items across the available space |
| `gap-6` | Adds spacing between links |
| `px-6` | Adds horizontal padding |
| `py-4` | Adds vertical padding |
| `shadow-sm` | Adds a subtle shadow |

# 🗁 Navigation Links

Navigation links should be visually consistent and easy to identify.

Example:

```html
<a
  href="/dashboard"
  class="font-medium text-gray-700 transition-colors hover:text-blue-600"
>
  Dashboard
</a>
```

Useful utilities:

* `text-*`: Controls text color.
* `font-medium`: Sets font weight.
* `hover:*`: Applies styles when hovered.
* `transition-colors`: Animates color changes.
* `underline`: Adds an underline.
* `decoration-*`: Controls text-decoration styling.

# 🗁 Active Navigation Links

The active link indicates the user's current location.

Example:

```html
<nav aria-label="Main navigation">
  <ul class="flex gap-6">
    <li>
      <a
        href="/"
        aria-current="page"
        class="border-b-2 border-blue-600 pb-2 font-semibold text-blue-600"
      >
        Home
      </a>
    </li>

    <li>
      <a
        href="/about"
        class="pb-2 text-gray-600 hover:text-blue-600"
      >
        About
      </a>
    </li>

    <li>
      <a
        href="/services"
        class="pb-2 text-gray-600 hover:text-blue-600"
      >
        Services
      </a>
    </li>
  </ul>
</nav>
```

The `aria-current="page"` attribute communicates the current page to assistive technologies.

In dynamic applications, active navigation styles should be controlled by the routing system rather than hardcoded.

# 🗁 Responsive Navigation

A responsive navigation bar adapts to different screen sizes.

A common approach is to display full navigation links on larger screens and a menu button on smaller screens.

Example:

```html
<nav class="flex items-center justify-between bg-white px-6 py-4 shadow-sm">
  <a href="/" class="text-xl font-bold text-blue-600">
    MyWebsite
  </a>

  <!-- Desktop Navigation -->
  <ul class="hidden items-center gap-6 md:flex">
    <li><a href="/" class="text-gray-700 hover:text-blue-600">Home</a></li>
    <li><a href="/about" class="text-gray-700 hover:text-blue-600">About</a></li>
    <li><a href="/services" class="text-gray-700 hover:text-blue-600">Services</a></li>
    <li><a href="/contact" class="text-gray-700 hover:text-blue-600">Contact</a></li>
  </ul>

  <!-- Mobile Menu Button -->
  <button
    type="button"
    aria-label="Open navigation menu"
    class="rounded-md p-2 text-gray-700 hover:bg-gray-100 md:hidden"
  >
    <svg
      xmlns="http://www.w3.org/2000/svg"
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      stroke-width="2"
      class="size-6"
      aria-hidden="true"
    >
      <path d="M4 6h16M4 12h16M4 18h16" />
    </svg>
  </button>
</nav>
```

This example only demonstrates responsive visibility. The mobile menu button needs JavaScript or framework state to open and close an actual menu.

# 🗁 Mobile Navigation Menu

A mobile menu provides access to navigation links when the desktop navigation is hidden.

Example using React:

```tsx
"use client";

import { useState } from "react";

export default function Navbar() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <nav className="bg-white shadow-sm">
      <div className="flex items-center justify-between px-6 py-4">
        <a href="/" className="text-xl font-bold text-blue-600">
          MyWebsite
        </a>

        <button
          type="button"
          aria-label={isOpen ? "Close navigation menu" : "Open navigation menu"}
          aria-expanded={isOpen}
          aria-controls="mobile-navigation"
          onClick={() => setIsOpen((previous) => !previous)}
          className="rounded-md p-2 text-gray-700 hover:bg-gray-100 md:hidden"
        >
          <span aria-hidden="true">
            {isOpen ? "✕" : "☰"}
          </span>
        </button>

        <ul className="hidden items-center gap-6 md:flex">
          <li><a href="/">Home</a></li>
          <li><a href="/about">About</a></li>
          <li><a href="/services">Services</a></li>
          <li><a href="/contact">Contact</a></li>
        </ul>
      </div>

      {isOpen && (
        <ul
          id="mobile-navigation"
          className="space-y-3 border-t border-gray-200 px-6 py-4 md:hidden"
        >
          <li><a href="/" className="block py-2 text-gray-700">Home</a></li>
          <li><a href="/about" className="block py-2 text-gray-700">About</a></li>
          <li><a href="/services" className="block py-2 text-gray-700">Services</a></li>
          <li><a href="/contact" className="block py-2 text-gray-700">Contact</a></li>
        </ul>
      )}
    </nav>
  );
}
```

This example demonstrates:

* React state for menu visibility.
* Conditional rendering.
* Responsive visibility utilities.
* Accessible menu button attributes.
* Mobile navigation links.

For production use, consider closing the menu after navigation and handling Escape-key behavior when the menu functions as an overlay or disclosure.

# 🗁 Dropdown Navigation

Dropdown navigation displays additional links when a user interacts with a menu control.

For a simple hover-based example:

```html
<div class="group relative inline-block">
  <button
    type="button"
    class="inline-flex items-center gap-2 rounded-md px-4 py-2 font-medium text-gray-700 hover:bg-gray-100"
  >
    Services

    <svg
      xmlns="http://www.w3.org/2000/svg"
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      stroke-width="2"
      class="size-4"
      aria-hidden="true"
    >
      <path d="m6 9 6 6 6-6" />
    </svg>
  </button>

  <ul class="invisible absolute left-0 top-full z-10 mt-2 w-48 translate-y-2 rounded-lg border border-gray-200 bg-white p-2 opacity-0 shadow-lg transition-all group-hover:visible group-hover:translate-y-0 group-hover:opacity-100 group-focus-within:visible group-focus-within:translate-y-0 group-focus-within:opacity-100">
    <li>
      <a href="/web-development" class="block rounded-md px-4 py-2 hover:bg-gray-100">
        Web Development
      </a>
    </li>

    <li>
      <a href="/ui-design" class="block rounded-md px-4 py-2 hover:bg-gray-100">
        UI Design
      </a>
    </li>

    <li>
      <a href="/consulting" class="block rounded-md px-4 py-2 hover:bg-gray-100">
        Consulting
      </a>
    </li>
  </ul>
</div>
```

Important utilities:

* `group`: Establishes a parent group.
* `group-hover:*`: Applies styles when the parent is hovered.
* `group-focus-within:*`: Applies styles when a descendant receives focus.
* `absolute`: Positions the dropdown relative to its positioned ancestor.
* `z-10`: Controls stacking order.
* `opacity-0`: Makes the menu transparent.
* `invisible`: Hides the menu from interaction and accessibility exposure.
* `transition-all`: Animates supported property changes.

This is a simple disclosure-style example, not a complete accessible application menu. A production dropdown should have explicit open/close behavior, appropriate keyboard support, and accurate expanded-state semantics.

# 🗁 Sidebar Navigation

Sidebars are commonly used in admin dashboards and application interfaces.

Example:

```html
<aside class="flex min-h-screen w-64 flex-col border-r border-gray-200 bg-gray-900 p-5 text-white">
  <div class="mb-8 text-2xl font-bold">
    Dashboard
  </div>

  <nav aria-label="Sidebar navigation">
    <ul class="space-y-2">
      <li>
        <a href="/dashboard" class="block rounded-lg bg-blue-600 px-4 py-3">
          Overview
        </a>
      </li>

      <li>
        <a href="/users" class="block rounded-lg px-4 py-3 text-gray-300 hover:bg-gray-800 hover:text-white">
          Users
        </a>
      </li>

      <li>
        <a href="/projects" class="block rounded-lg px-4 py-3 text-gray-300 hover:bg-gray-800 hover:text-white">
          Projects
        </a>
      </li>

      <li>
        <a href="/settings" class="block rounded-lg px-4 py-3 text-gray-300 hover:bg-gray-800 hover:text-white">
          Settings
        </a>
      </li>
    </ul>
  </nav>
</aside>
```

Useful utilities:

| Utility | Purpose |
| --- | --- |
| `w-64` | Sets sidebar width |
| `min-h-screen` | Sets minimum height to the viewport height |
| `flex-col` | Arranges children vertically |
| `border-r` | Adds a right border |
| `space-y-2` | Adds vertical spacing between children |
| `bg-gray-900` | Sets a dark background |

# 🗁 Sticky Navigation

Sticky navigation remains visible when the user scrolls through a page.

Use `sticky` with a position offset such as `top-0`.

```html
<nav class="sticky top-0 z-50 flex items-center justify-between border-b border-gray-200 bg-white/95 px-6 py-4 shadow-sm backdrop-blur">
  <a href="/" class="text-xl font-bold text-blue-600">
    MyWebsite
  </a>

  <ul class="flex gap-6">
    <li><a href="/" class="text-gray-700 hover:text-blue-600">Home</a></li>
    <li><a href="/about" class="text-gray-700 hover:text-blue-600">About</a></li>
    <li><a href="/contact" class="text-gray-700 hover:text-blue-600">Contact</a></li>
  </ul>
</nav>
```

Important utilities:

* `sticky`: Enables sticky positioning.
* `top-0`: Sets the sticky top offset.
* `z-50`: Places the navigation above many other elements.
* `bg-white/95`: Applies a partially transparent background.
* `backdrop-blur`: Blurs content behind the navigation.

Sticky positioning depends on the scrolling container and ancestor layout. An ancestor's overflow settings can prevent sticky behavior from working as expected.

# 🗁 Breadcrumb Navigation

Breadcrumbs show the current page's location within a website hierarchy.

Example:

```html
<nav aria-label="Breadcrumb">
  <ol class="flex flex-wrap items-center gap-2 text-sm">
    <li>
      <a href="/" class="text-gray-500 hover:text-blue-600">
        Home
      </a>
    </li>

    <li aria-hidden="true" class="text-gray-400">/</li>

    <li>
      <a href="/products" class="text-gray-500 hover:text-blue-600">
        Products
      </a>
    </li>

    <li aria-hidden="true" class="text-gray-400">/</li>

    <li aria-current="page" class="font-semibold text-gray-900">
      Laptops
    </li>
  </ol>
</nav>
```

Breadcrumbs are particularly useful for:

* E-commerce websites.
* Documentation websites.
* Content management systems.
* Nested application pages.

The current page should be identified with `aria-current="page"`.

# 🗁 Tab Navigation

Tabs allow users to switch between related content sections.

Example of a visual tab layout:

```html
<div>
  <nav aria-label="Account sections" class="flex gap-6 border-b border-gray-200">
    <a
      href="/account/profile"
      aria-current="page"
      class="border-b-2 border-blue-600 pb-3 font-semibold text-blue-600"
    >
      Profile
    </a>

    <a
      href="/account/security"
      class="pb-3 text-gray-600 hover:text-blue-600"
    >
      Security
    </a>

    <a
      href="/account/notifications"
      class="pb-3 text-gray-600 hover:text-blue-600"
    >
      Notifications
    </a>
  </nav>
</div>
```

These are navigation links styled as tabs. If tabs switch content without navigating to another page, implement the complete ARIA tabs pattern, including `tablist`, `tab`, `tabpanel`, keyboard navigation, and selected-state management.

# 🗁 Navigation with Icons

Icons help users identify navigation destinations quickly.

Example:

```html
<nav aria-label="Main navigation">
  <ul class="flex gap-6">
    <li>
      <a href="/dashboard" class="inline-flex items-center gap-2 text-gray-700 hover:text-blue-600">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          class="size-5"
          aria-hidden="true"
        >
          <rect x="3" y="3" width="7" height="7" rx="1" />
          <rect x="14" y="3" width="7" height="7" rx="1" />
          <rect x="3" y="14" width="7" height="7" rx="1" />
          <rect x="14" y="14" width="7" height="7" rx="1" />
        </svg>

        Dashboard
      </a>
    </li>

    <li>
      <a href="/settings" class="inline-flex items-center gap-2 text-gray-700 hover:text-blue-600">
        <span aria-hidden="true">⚙</span>
        Settings
      </a>
    </li>
  </ul>
</nav>
```

When an icon is decorative and the link already has descriptive text, hide the icon from assistive technologies using `aria-hidden="true"`.

# 🗁 Navigation in React

React makes navigation components dynamic by using component state, props, and routing libraries.

Example of a reusable navigation component:

```tsx
interface NavItem {
  label: string;
  href: string;
}

interface NavbarProps {
  items: NavItem[];
  currentPath: string;
}

export function Navbar({ items, currentPath }: NavbarProps) {
  return (
    <nav aria-label="Main navigation">
      <ul className="flex items-center gap-6">
        {items.map((item) => {
          const isActive = currentPath === item.href;

          return (
            <li key={item.href}>
              <a
                href={item.href}
                aria-current={isActive ? "page" : undefined}
                className={[
                  "font-medium transition-colors",
                  isActive
                    ? "text-blue-600"
                    : "text-gray-600 hover:text-blue-600",
                ].join(" ")}
              >
                {item.label}
              </a>
            </li>
          );
        })}
      </ul>
    </nav>
  );
}
```

Usage:

```tsx
import { Navbar } from "./Navbar";

const navigationItems = [
  { label: "Home", href: "/" },
  { label: "About", href: "/about" },
  { label: "Services", href: "/services" },
  { label: "Contact", href: "/contact" },
];

export default function Header() {
  return (
    <header className="border-b border-gray-200 px-6 py-4">
      <Navbar
        items={navigationItems}
        currentPath="/about"
      />
    </header>
  );
}
```

This example demonstrates reusable navigation data and active-link styling. In a real application, use the routing library's navigation and link components instead of ordinary anchors when client-side routing is required.

# 🗁 Next.js Navigation

Next.js provides the `Link` component for client-side navigation.

Example:

```tsx
import Link from "next/link";

export default function Navigation() {
  return (
    <nav aria-label="Main navigation" className="flex gap-6">
      <Link
        href="/"
        className="text-gray-700 hover:text-blue-600"
      >
        Home
      </Link>

      <Link
        href="/about"
        className="text-gray-700 hover:text-blue-600"
      >
        About
      </Link>

      <Link
        href="/dashboard"
        className="text-gray-700 hover:text-blue-600"
      >
        Dashboard
      </Link>
    </nav>
  );
}
```

For active navigation, the current pathname can be obtained using `usePathname()` from `next/navigation`.

```tsx
"use client";

import Link from "next/link";
import { usePathname } from "next/navigation";

const items = [
  { label: "Home", href: "/" },
  { label: "About", href: "/about" },
  { label: "Dashboard", href: "/dashboard" },
];

export default function Navigation() {
  const pathname = usePathname();

  return (
    <nav aria-label="Main navigation">
      <ul className="flex gap-6">
        {items.map((item) => {
          const isActive = pathname === item.href;

          return (
            <li key={item.href}>
              <Link
                href={item.href}
                aria-current={isActive ? "page" : undefined}
                className={
                  isActive
                    ? "font-semibold text-blue-600"
                    : "text-gray-600 hover:text-blue-600"
                }
              >
                {item.label}
              </Link>
            </li>
          );
        })}
      </ul>
    </nav>
  );
}
```

Because `usePathname()` is a Client Component hook, the component must be within a client boundary.

For nested routes, active matching may require checking whether the current pathname starts with a navigation item's path. Exact matching is usually preferable for root routes to prevent `/` from matching every page.

# 🗁 Navigation Accessibility

Accessible navigation should work for mouse, keyboard, touch, and assistive technology users.

Important practices:

* Use semantic `<nav>` elements.
* Give each navigation landmark a descriptive accessible name when multiple navigation landmarks exist.
* Use actual anchor elements for navigation.
* Provide meaningful link text.
* Mark the current page using `aria-current="page"`.
* Maintain visible keyboard focus indicators.
* Ensure mobile menu buttons expose their expanded state.
* Use appropriate keyboard interactions for dropdowns and tabs.
* Do not use hover as the only way to reveal important navigation.
* Ensure navigation remains usable at high zoom levels.

# 🗁 Best Practices

* Keep primary navigation simple and predictable.
* Use consistent spacing and typography.
* Provide a clear active-link indicator.
* Use responsive layouts for mobile and desktop.
* Use `sticky` only when persistent navigation improves usability.
* Avoid excessive dropdown nesting.
* Use semantic links instead of clickable `<div>` elements.
* Implement real open and close behavior for interactive menus.
* Use routing-library navigation components in client-side applications.
* Keep navigation data separate from presentation when building reusable components.
* Provide accessible labels and keyboard interaction.
* Avoid hiding important navigation exclusively behind hover interactions.

# 🗁 Practical Exercises

**Exercise: Build a Responsive Website Navbar**

Requirements:

* Brand name or logo.
* Home, About, Services, and Contact links.
* Active navigation state.
* Desktop horizontal layout.
* Mobile menu button.
* Expandable mobile navigation.
* Hover and focus-visible states.
* Accessible navigation labels.

**Exercise: Build an Admin Dashboard Sidebar**

Requirements:

* Dashboard overview.
* Users.
* Projects.
* Reports.
* Settings.
* Active navigation styling.
* Navigation icons.
* Responsive layout.
* Collapsible sidebar on smaller screens.

**Exercise: Build a Documentation Navigation System**

Requirements:

* Breadcrumb navigation.
* Sidebar navigation.
* Active section indicator.
* Nested navigation items.
* Mobile-friendly layout.
* Accessible keyboard interactions.

# 🗁 Key Takeaways

* Navigation helps users move through websites and applications.
* Tailwind CSS provides utilities for building horizontal navbars, sidebars, dropdowns, breadcrumbs, and responsive menus.
* Responsive visibility utilities such as `hidden`, `flex`, and `md:flex` help adapt navigation to different screen sizes.
* React state can control interactive mobile menus.
* `group-hover:` and `group-focus-within:` support simple dropdown styling.
* `sticky` and positioning utilities help create persistent navigation.
* Next.js provides `Link` and `usePathname()` for application navigation.
* Semantic HTML, keyboard support, and accessible state attributes are essential for production-ready navigation.
