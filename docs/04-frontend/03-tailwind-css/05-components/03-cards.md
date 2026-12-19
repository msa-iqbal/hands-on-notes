# Tailwind CSS Cards

Cards are reusable UI components used to organize and present related information in a visually structured container.

They are commonly used in dashboards, product listings, blog pages, user profiles, analytics interfaces, and landing pages.

Tailwind CSS provides utility classes for building flexible card layouts with backgrounds, borders, shadows, spacing, images, typography, and responsive behavior.

This guide follows **Tailwind CSS v4**.

# 🗁 What Is a Card?

A card is a container that groups related content into a single visual component.

A typical card may contain:

* Image or thumbnail.
* Title and description.
* Metadata or category.
* Price or status.
* Action buttons.
* Links to additional information.

Example:

```html
<div class="max-w-sm overflow-hidden rounded-xl border border-gray-200 bg-white shadow-md">
  <div class="p-6">
    <h2 class="text-xl font-bold text-gray-900">
      Product Card
    </h2>

    <p class="mt-2 text-gray-600">
      A simple card built with Tailwind CSS.
    </p>

    <button class="mt-4 rounded-lg bg-blue-600 px-4 py-2 text-white hover:bg-blue-700">
      Learn More
    </button>
  </div>
</div>
```

# 🗁 Basic Card Structure

A basic card usually consists of a container, content section, heading, description, and optional action.

```html
<div class="max-w-sm rounded-xl bg-white p-6 shadow-lg">
  <h2 class="text-2xl font-bold text-gray-900">
    Welcome
  </h2>

  <p class="mt-3 text-gray-600">
    Build beautiful and reusable interfaces using Tailwind CSS.
  </p>

  <a
    href="/learn-more"
    class="mt-5 inline-block rounded-lg bg-blue-600 px-4 py-2 text-white hover:bg-blue-700"
  >
    Learn More
  </a>
</div>
```

Important utilities:

| Utility | Purpose |
| --- | --- |
| `max-w-sm` | Limits the card width |
| `rounded-xl` | Adds rounded corners |
| `bg-white` | Sets the background |
| `p-6` | Adds internal spacing |
| `shadow-lg` | Adds a shadow |
| `mt-3` | Adds top margin |
| `text-gray-600` | Sets text color |

# 🗁 Card Backgrounds

Background utilities control the card's appearance.

```html
<div class="rounded-xl bg-white p-6 shadow-md">
  White Card
</div>

<div class="rounded-xl bg-gray-100 p-6">
  Gray Card
</div>

<div class="rounded-xl bg-blue-600 p-6 text-white">
  Primary Card
</div>

<div class="rounded-xl bg-linear-to-br from-indigo-600 to-purple-600 p-6 text-white">
  Gradient Card
</div>
```

Choose background colors that maintain sufficient contrast with the card content.

# 🗁 Card Borders

Borders help visually separate cards from their surrounding content.

```html
<div class="rounded-xl border border-gray-200 bg-white p-6">
  <h2 class="font-bold">Bordered Card</h2>
  <p class="mt-2 text-gray-600">
    A card with a subtle border.
  </p>
</div>
```

Useful border utilities:

| Utility | Purpose |
| --- | --- |
| `border` | Adds a border |
| `border-2` | Adds a thicker border |
| `border-gray-200` | Sets border color |
| `border-blue-500` | Sets blue border |
| `border-dashed` | Uses dashed border |
| `border-solid` | Uses solid border |
| `border-transparent` | Makes the border transparent |

You can also apply borders to specific sides:

```html
<div class="rounded-lg border-l-4 border-blue-600 bg-blue-50 p-5">
  <h2 class="font-semibold text-blue-900">Information</h2>
  <p class="mt-2 text-blue-800">
    A card with a highlighted left border.
  </p>
</div>
```

# 🗁 Card Shadows

Shadows add depth and visual separation.

```html
<div class="rounded-xl bg-white p-6 shadow-sm">
  Small Shadow
</div>

<div class="rounded-xl bg-white p-6 shadow-md">
  Medium Shadow
</div>

<div class="rounded-xl bg-white p-6 shadow-lg">
  Large Shadow
</div>

<div class="rounded-xl bg-white p-6 shadow-xl">
  Extra Large Shadow
</div>
```

You can combine shadows with hover effects:

```html
<div class="rounded-xl bg-white p-6 shadow-md transition-shadow duration-300 hover:shadow-xl">
  <h2 class="text-xl font-bold">Interactive Card</h2>
  <p class="mt-2 text-gray-600">
    The shadow becomes stronger when hovered.
  </p>
</div>
```

# 🗁 Card Images

Images are commonly placed at the top of cards to introduce the content visually.

```html
<article class="max-w-sm overflow-hidden rounded-xl bg-white shadow-lg">
  <img
    src="/images/mountain.jpg"
    alt="Mountain landscape"
    class="h-52 w-full object-cover"
  />

  <div class="p-5">
    <h2 class="text-xl font-bold text-gray-900">
      Explore Nature
    </h2>

    <p class="mt-2 text-gray-600">
      Discover beautiful destinations and outdoor adventures.
    </p>

    <a
      href="/destinations"
      class="mt-4 inline-block font-semibold text-blue-600 hover:text-blue-800"
    >
      Explore More
    </a>
  </div>
</article>
```

Important image utilities:

* `w-full`: Makes the image occupy the full card width.
* `h-52`: Sets a fixed height.
* `object-cover`: Crops the image to fill its container.
* `object-contain`: Fits the entire image inside its container.
* `overflow-hidden`: Clips content outside the card boundary.
* `rounded-xl`: Adds rounded corners to the container.

Use meaningful `alt` text for informative images. Use empty `alt=""` for purely decorative images.

# 🗁 Product Cards

Product cards display product information in e-commerce applications.

A product card commonly includes:

* Product image.
* Product name.
* Price.
* Rating.
* Availability.
* Add-to-cart action.

Example:

```html
<article class="max-w-sm overflow-hidden rounded-xl border border-gray-200 bg-white shadow-sm">
  <div class="relative">
    <img
      src="/images/headphones.jpg"
      alt="Wireless headphones"
      class="h-56 w-full object-cover"
    />

    <span class="absolute left-3 top-3 rounded-full bg-red-600 px-3 py-1 text-xs font-semibold text-white">
      Sale
    </span>
  </div>

  <div class="p-5">
    <p class="text-sm font-medium text-gray-500">
      Electronics
    </p>

    <h2 class="mt-1 text-xl font-bold text-gray-900">
      Wireless Headphones
    </h2>

    <p class="mt-2 text-gray-600">
      High-quality wireless audio with comfortable design.
    </p>

    <div class="mt-4 flex items-center justify-between">
      <span class="text-xl font-bold text-gray-900">
        $79.99
      </span>

      <button class="rounded-lg bg-blue-600 px-4 py-2 text-white hover:bg-blue-700">
        Add to Cart
      </button>
    </div>
  </div>
</article>
```

# 🗁 Blog Cards

Blog cards present article previews.

```html
<article class="max-w-md overflow-hidden rounded-xl border border-gray-200 bg-white shadow-sm">
  <img
    src="/images/web-development.jpg"
    alt="Developer working on a laptop"
    class="h-52 w-full object-cover"
  />

  <div class="p-6">
    <span class="text-sm font-semibold text-blue-600">
      Web Development
    </span>

    <h2 class="mt-2 text-2xl font-bold text-gray-900">
      Modern Frontend Architecture
    </h2>

    <p class="mt-3 text-gray-600">
      Learn how to structure scalable frontend applications
      using modern development practices.
    </p>

    <div class="mt-5 flex items-center justify-between">
      <span class="text-sm text-gray-500">
        5 min read
      </span>

      <a
        href="/articles/frontend-architecture"
        class="font-semibold text-blue-600 hover:text-blue-800"
      >
        Read Article
      </a>
    </div>
  </div>
</article>
```

# 🗁 Profile Cards

Profile cards display information about users, employees, team members, or authors.

```html
<article class="max-w-sm rounded-xl border border-gray-200 bg-white p-6 text-center shadow-md">
  <img
    src="/images/profile.jpg"
    alt="Profile portrait"
    class="mx-auto size-24 rounded-full object-cover"
  />

  <h2 class="mt-4 text-xl font-bold text-gray-900">
    Alex Morgan
  </h2>

  <p class="mt-1 text-sm text-blue-600">
    Frontend Developer
  </p>

  <p class="mt-4 text-gray-600">
    Building accessible and scalable web applications.
  </p>

  <button class="mt-5 rounded-lg bg-blue-600 px-5 py-2 text-white hover:bg-blue-700">
    View Profile
  </button>
</article>
```

# 🗁 Dashboard Cards

Dashboard cards display metrics, statistics, and summaries.

```html
<div class="rounded-xl border border-gray-200 bg-white p-6 shadow-sm">
  <div class="flex items-center justify-between">
    <h2 class="text-sm font-medium text-gray-500">
      Total Revenue
    </h2>

    <span class="rounded-lg bg-green-100 px-2 py-1 text-xs font-semibold text-green-700">
      +12.5%
    </span>
  </div>

  <p class="mt-3 text-3xl font-bold text-gray-900">
    $24,500
  </p>

  <p class="mt-2 text-sm text-gray-500">
    Compared with the previous month
  </p>
</div>
```

Dashboard cards are useful for:

* Total revenue.
* User statistics.
* Orders.
* Website traffic.
* Conversion rates.
* Performance metrics.

# 🗁 Responsive Card Grids

Multiple cards are often displayed in a responsive grid.

Tailwind's Grid utilities make this straightforward.

```html
<div class="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
  <article class="rounded-xl bg-white p-6 shadow-md">
    <h2 class="text-xl font-bold">Card One</h2>
    <p class="mt-2 text-gray-600">First card description.</p>
  </article>

  <article class="rounded-xl bg-white p-6 shadow-md">
    <h2 class="text-xl font-bold">Card Two</h2>
    <p class="mt-2 text-gray-600">Second card description.</p>
  </article>

  <article class="rounded-xl bg-white p-6 shadow-md">
    <h2 class="text-xl font-bold">Card Three</h2>
    <p class="mt-2 text-gray-600">Third card description.</p>
  </article>
</div>
```

Responsive behavior:

| Breakpoint | Grid Columns |
| --- | --- |
| Default | 1 |
| `sm` | 2 |
| `lg` | 3 |

You can also use an auto-fitting grid with arbitrary CSS values:

```html
<div class="grid grid-cols-[repeat(auto-fit,minmax(min(100%,16rem),1fr))] gap-6">
  <div class="rounded-xl bg-white p-6 shadow-md">Card One</div>
  <div class="rounded-xl bg-white p-6 shadow-md">Card Two</div>
  <div class="rounded-xl bg-white p-6 shadow-md">Card Three</div>
  <div class="rounded-xl bg-white p-6 shadow-md">Card Four</div>
</div>
```

This allows the browser to determine how many cards fit based on the available width and minimum column size.

# 🗁 Interactive Cards

Cards can respond to hover, focus, and other interaction states.

Example:

```html
<a
  href="/services"
  class="group block max-w-sm rounded-xl border border-gray-200 bg-white p-6 shadow-sm transition-all duration-300 hover:-translate-y-1 hover:border-blue-300 hover:shadow-xl focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-blue-600"
>
  <h2 class="text-xl font-bold text-gray-900 transition-colors group-hover:text-blue-600">
    Web Development
  </h2>

  <p class="mt-3 text-gray-600">
    Build modern and scalable web applications.
  </p>

  <span class="mt-5 inline-block font-semibold text-blue-600">
    Explore Services →
  </span>
</a>
```

Important utilities:

* `group`: Establishes a parent group for descendant state variants.
* `group-hover:*`: Changes descendant styles when the parent is hovered.
* `hover:*`: Applies styles to the hovered element.
* `focus-visible:*`: Adds keyboard-focused styling.
* `transition-all`: Animates supported property changes.
* `hover:-translate-y-1`: Moves the card slightly upward.

When the entire card is a navigation target, using an anchor element makes the interaction semantic.

# 🗁 Card Overlays

Overlays can be used for image cards, promotional content, and visual effects.

```html
<article class="group relative h-80 overflow-hidden rounded-xl">
  <img
    src="/images/city.jpg"
    alt="City skyline"
    class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-110"
  />

  <div class="absolute inset-0 bg-linear-to-t from-black/80 via-black/20 to-transparent"></div>

  <div class="absolute inset-x-0 bottom-0 p-6 text-white">
    <h2 class="text-2xl font-bold">
      Discover the City
    </h2>

    <p class="mt-2 text-sm text-gray-200">
      Explore new places and experiences.
    </p>
  </div>
</article>
```

The gradient overlay improves text readability while keeping the image visible.

# 🗁 Reusable Card Components

In larger applications, reusable card components help maintain consistent styling and reduce duplicated markup.

Example using React and TypeScript:

```tsx
import type { ReactNode } from "react";

interface CardProps {
  title: string;
  description?: string;
  children?: ReactNode;
  className?: string;
}

export function Card({
  title,
  description,
  children,
  className = "",
}: CardProps) {
  return (
    <article
      className={[
        "rounded-xl border border-gray-200 bg-white p-6 shadow-sm",
        className,
      ]
        .filter(Boolean)
        .join(" ")}
    >
      <h2 className="text-xl font-bold text-gray-900">
        {title}
      </h2>

      {description && (
        <p className="mt-2 text-gray-600">
          {description}
        </p>
      )}

      {children && (
        <div className="mt-5">
          {children}
        </div>
      )}
    </article>
  );
}
```

Usage:

```tsx
import { Card } from "./Card";

export default function Dashboard() {
  return (
    <div className="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
      <Card
        title="Total Users"
        description="Registered users on the platform."
      >
        <p className="text-3xl font-bold text-blue-600">
          12,450
        </p>
      </Card>

      <Card
        title="Total Orders"
        description="Orders received this month."
      >
        <p className="text-3xl font-bold text-green-600">
          2,340
        </p>
      </Card>

      <Card
        title="Pending Tasks"
        description="Tasks waiting for completion."
      >
        <p className="text-3xl font-bold text-orange-600">
          18
        </p>
      </Card>
    </div>
  );
}
```

This component demonstrates composition through `children`, allowing different content to be placed inside the same card structure.

For more complex applications, consider separate components such as:

* `Card`
* `CardHeader`
* `CardContent`
* `CardFooter`
* `CardImage`
* `CardActions`

This approach provides greater flexibility when card layouts become more complex.

# 🗁 Best Practices

* Use cards to group related information rather than wrapping every element in a card.
* Maintain consistent spacing, borders, shadows, and corner radii.
* Use meaningful HTML elements such as `<article>` when appropriate.
* Use semantic links and buttons for interactive elements.
* Avoid making a non-interactive card appear clickable.
* Provide meaningful image alternative text.
* Use `object-cover` when images need consistent dimensions.
* Apply responsive grid layouts for multiple cards.
* Keep card content concise and easy to scan.
* Maintain sufficient text and background contrast.
* Use reusable components for repeated card patterns.
* Avoid excessive shadows, animations, and decorative effects.
* Ensure interactive cards provide keyboard-accessible focus states.

# 🗁 Practical Exercises

**Exercise: Build a Product Listing Page**

Create an e-commerce product listing page using Tailwind CSS.

Requirements:

* Product image.
* Product name.
* Category.
* Price.
* Discount badge.
* Rating display.
* Add-to-cart button.
* Hover effects.
* Responsive grid layout.
* Consistent card dimensions.

**Exercise: Build an Admin Dashboard**

Create a dashboard containing:

* Total users card.
* Total revenue card.
* Total orders card.
* Pending tasks card.
* Recent activity card.
* Responsive layout.
* Reusable React card components.

**Exercise: Build a Blog Listing Page**

Create a blog listing interface with:

* Featured article card.
* Article thumbnail.
* Category badge.
* Title and description.
* Author information.
* Publication date.
* Reading time.
* Read-more link.

# 🗁 Key Takeaways

* Cards group related information into reusable visual containers.
* Background, border, shadow, spacing, and typography utilities control card appearance.
* Images, overlays, and interactive states improve card presentation.
* Grid utilities make responsive card layouts straightforward.
* Product, blog, profile, and dashboard cards serve different content requirements.
* React composition makes card components reusable and flexible.
* Semantic HTML, accessibility, and consistent design are essential for production-ready card components.
