# Lazy Loading

Lazy loading is a performance optimization technique that delays loading resources until they are actually needed.

Instead of downloading every image, component, video, or other resource immediately, an application loads resources when they become relevant to the user's current activity.

For example, an e-commerce website may contain hundreds of product images. Loading all images during the initial page request wastes bandwidth and increases loading time.

With lazy loading, the browser can prioritize images near the visible area and load additional images as the user scrolls.

Lazy loading is particularly useful for:

* Images below the initial viewport.
* Videos and embedded content.
* Large React components.
* Maps and charts.
* Heavy third-party integrations.
* Long lists and data-heavy interfaces.

# 🗁 What Is Lazy Loading?

Lazy loading means postponing resource loading until a specific condition or requirement is met.

Consider a page containing several images:

```html
<img src="/images/product-1.webp" alt="Product 1" />
<img src="/images/product-2.webp" alt="Product 2" />
<img src="/images/product-3.webp" alt="Product 3" />
<img src="/images/product-4.webp" alt="Product 4" />
<img src="/images/product-5.webp" alt="Product 5" />
```

Without lazy loading, the browser may begin requesting all these images as it processes the document.

For images that are far below the viewport, downloading them immediately may be unnecessary.

Using native lazy loading:

```html
<img
  src="/images/product-1.webp"
  alt="Product 1"
  loading="lazy"
/>

<img
  src="/images/product-2.webp"
  alt="Product 2"
  loading="lazy"
/>

<img
  src="/images/product-3.webp"
  alt="Product 3"
  loading="lazy"
/>
```

The browser can defer loading these images until they approach the visible area.

The browser determines the appropriate loading distance based on its implementation and current conditions.

# 🗁 Lazy Loading vs Eager Loading

Lazy loading and eager loading represent different resource-loading strategies.

| Lazy loading | Eager loading |
| --- | --- |
| Delays resource loading | Requests resources as early as appropriate |
| Useful for non-critical resources | Useful for critical resources |
| Reduces unnecessary initial downloads | Prioritizes immediate availability |
| Can reduce initial network usage | Can increase initial network usage |

**Lazy loading example:**

```html
<img
  src="/images/gallery-image.webp"
  alt="Gallery image"
  loading="lazy"
/>
```

**Eager loading example:**

```html
<img
  src="/images/hero-image.webp"
  alt="Main banner"
  loading="eager"
/>
```

For important above-the-fold images, eager loading may be appropriate.

However, not every image should be forced to load eagerly.

The browser's default loading behavior is generally suitable when no special loading strategy is necessary.

# 🗁 Native Image Lazy Loading

Modern browsers support native image lazy loading through the `loading` attribute.

Syntax:

```html
<img
  src="/images/example.webp"
  alt="Example image"
  loading="lazy"
/>
```

Available values:

* `lazy`: Allows the browser to defer loading until the image approaches the viewport.
* `eager`: Requests the image without lazy-loading deferral.
* `auto`: Allows browser-defined loading behavior.

Example gallery:

```html
<div class="gallery">
  <img
    src="/images/image-1.webp"
    alt="Mountain landscape"
    loading="lazy"
    width="800"
    height="600"
  />

  <img
    src="/images/image-2.webp"
    alt="Forest landscape"
    loading="lazy"
    width="800"
    height="600"
  />

  <img
    src="/images/image-3.webp"
    alt="Ocean landscape"
    loading="lazy"
    width="800"
    height="600"
  />
</div>
```

**Why specify dimensions?**

Providing image dimensions helps the browser reserve the required layout space before the image loads.

This reduces unexpected layout shifts.

The browser can calculate the image's aspect ratio using its width and height attributes.

# 🗁 When Not to Lazy Load Images

Lazy loading is not appropriate for every image.

Images that are important to the initial viewport should generally not be lazy-loaded.

Examples:

* Main hero images.
* Important promotional banners.
* Above-the-fold product images.
* The primary image responsible for Largest Contentful Paint.

Consider this example:

```html
<img
  src="/images/hero.webp"
  alt="Main promotional banner"
  loading="eager"
  fetchpriority="high"
  width="1600"
  height="700"
/>
```

Here:

* `loading="eager"` avoids lazy-loading deferral.
* `fetchpriority="high"` indicates that the resource is important.
* Width and height reserve layout space.

Use high fetch priority selectively. Marking too many resources as high priority can reduce the browser's ability to prioritize critical work effectively.

# 🗁 Understanding Intersection Observer

Before native lazy loading became widely available, developers frequently implemented lazy loading using the Intersection Observer API.

Intersection Observer allows JavaScript to detect when an element enters or leaves a specified observation area.

This makes it useful for:

* Lazy loading images.
* Loading components when visible.
* Infinite scrolling.
* Triggering animations.
* Loading embedded content.

Basic example:

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      console.log("Element entered the viewport");

      observer.unobserve(entry.target);
    }
  });
});

const element = document.querySelector(".target");

observer.observe(element);
```

The observer invokes its callback when the observed element's intersection with the root area changes.

**Important properties:**

* `root`: The element used as the observation viewport. `null` means the browser viewport.
* `rootMargin`: Expands or shrinks the root's effective observation area.
* `threshold`: Determines the intersection ratio at which callbacks are triggered.

Example with options:

```javascript
const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        console.log("Visible:", entry.target);

        observer.unobserve(entry.target);
      }
    });
  },
  {
    root: null,
    rootMargin: "200px",
    threshold: 0.1,
  }
);
```

With `rootMargin: "200px"`, the observation area is expanded around the viewport.

This allows the application to begin loading resources before they become visible.

# 🗁 Custom Image Lazy Loading

Intersection Observer can be used to implement custom image loading.

HTML:

```html
<img
  class="lazy-image"
  data-src="/images/product.webp"
  alt="Product image"
  width="800"
  height="600"
/>
```

JavaScript:

```javascript
const images = document.querySelectorAll(".lazy-image");

const imageObserver = new IntersectionObserver(
  (entries, observer) => {
    entries.forEach((entry) => {
      if (!entry.isIntersecting) {
        return;
      }

      const image = entry.target;

      image.src = image.dataset.src;

      image.removeAttribute("data-src");

      observer.unobserve(image);
    });
  },
  {
    rootMargin: "200px",
  }
);

images.forEach((image) => {
  imageObserver.observe(image);
});
```

How it works:

* Images initially contain their URLs in `data-src`.
* The observer monitors each image.
* When an image approaches the viewport, its actual URL is assigned to `src`.
* The browser begins downloading it.
* The observer stops monitoring that image.

For ordinary images, native `loading="lazy"` is simpler and should generally be preferred.

Custom Intersection Observer implementations are useful when loading requires additional application-specific behavior.

# 🗁 Lazy Loading in React

React applications can use lazy loading for components and images.

**Lazy-loading components**

React provides `lazy()` for dynamically importing components.

```jsx
import { lazy, Suspense } from "react";

const Analytics = lazy(() => import("./Analytics"));

export default function Dashboard() {
  return (
    <main>
      <h1>Dashboard</h1>

      <Suspense fallback={<p>Loading analytics...</p>}>
        <Analytics />
      </Suspense>
    </main>
  );
}
```

The component's module is requested when React attempts to render it.

If the component is rendered immediately, it may still load during initial page loading.

To delay loading until the user requests it:

```jsx
import { lazy, Suspense, useState } from "react";

const Analytics = lazy(() => import("./Analytics"));

export default function Dashboard() {
  const [showAnalytics, setShowAnalytics] = useState(false);

  return (
    <main>
      <h1>Dashboard</h1>

      <button onClick={() => setShowAnalytics(true)}>
        Show analytics
      </button>

      {showAnalytics && (
        <Suspense fallback={<p>Loading analytics...</p>}>
          <Analytics />
        </Suspense>
      )}
    </main>
  );
}
```

Now the application requests the analytics module only after the user clicks the button.

**Lazy-loading images in React**

```jsx
export default function ProductCard() {
  return (
    <article>
      <img
        src="/images/product.webp"
        alt="Product"
        loading="lazy"
        width="400"
        height="300"
      />

      <h2>Product Name</h2>
    </article>
  );
}
```

React supports standard HTML image attributes, including `loading`, `width`, and `height`.

# 🗁 Lazy Loading with Next.js

Next.js provides several approaches for loading resources efficiently.

**Native lazy loading**

The standard image element can use browser-native lazy loading:

```jsx
export default function ProductGallery() {
  return (
    <div>
      <img
        src="/images/product-1.webp"
        alt="Product 1"
        loading="lazy"
        width="600"
        height="400"
      />

      <img
        src="/images/product-2.webp"
        alt="Product 2"
        loading="lazy"
        width="600"
        height="400"
      />
    </div>
  );
}
```

**Next.js Image component**

The `Image` component from `next/image` supports optimized image delivery.

```jsx
import Image from "next/image";

export default function ProductGallery() {
  return (
    <div>
      <Image
        src="/images/product.webp"
        alt="Product image"
        width={800}
        height={600}
      />
    </div>
  );
}
```

Images that are not marked as priority-critical are generally lazy-loaded by default.

For an important above-the-fold image, use an appropriate priority strategy.

For example, in current Next.js versions:

```jsx
import Image from "next/image";

export default function Hero() {
  return (
    <Image
      src="/images/hero.webp"
      alt="Main promotional banner"
      width={1600}
      height={700}
      preload
    />
  );
}
```

The `preload` property is intended for images that should be prioritized early, such as an important LCP image. It should not be used indiscriminately.

Check the documentation for the installed Next.js version because image-priority APIs can change between releases.

**Lazy-loading components**

Next.js also supports dynamic component loading:

```jsx
"use client";

import dynamic from "next/dynamic";
import { useState } from "react";

const AnalyticsChart = dynamic(
  () => import("./AnalyticsChart"),
  {
    loading: () => <p>Loading chart...</p>,
  }
);

export default function Dashboard() {
  const [showChart, setShowChart] = useState(false);

  return (
    <main>
      <h1>Dashboard</h1>

      <button onClick={() => setShowChart(true)}>
        Open chart
      </button>

      {showChart && <AnalyticsChart />}
    </main>
  );
}
```

The chart module is loaded when the user requests it.

# 🗁 Lazy Loading Videos and Embedded Content

Videos and embedded resources can consume substantial network bandwidth.

A page containing multiple videos or external embeds should avoid loading every resource immediately.

**Native video loading**

The `preload` attribute controls how much video data the browser should preload.

```html
<video
  controls
  preload="none"
  poster="/images/video-poster.webp"
>
  <source src="/videos/tutorial.mp4" type="video/mp4" />
</video>
```

Common values:

* `none`: Do not preload video data.
* `metadata`: Request metadata such as duration and dimensions.
* `auto`: Allow the browser to decide whether to preload video data.

The `poster` attribute provides a preview image before playback.

**Lazy-loading an iframe**

```html
<iframe
  src="https://example.com/embed"
  title="Embedded content"
  loading="lazy"
  width="800"
  height="450"
></iframe>
```

This allows the browser to defer loading the embedded document until it approaches the viewport.

For third-party embeds, this can reduce unnecessary network requests and JavaScript execution.

# 🗁 Lazy Loading with Intersection Observer in React

A reusable React hook can detect when an element approaches the viewport.

```jsx
import { useEffect, useRef, useState } from "react";

export function useIntersectionObserver(options = {}) {
  const elementRef = useRef(null);
  const [isIntersecting, setIsIntersecting] = useState(false);

  useEffect(() => {
    const element = elementRef.current;

    if (!element) {
      return;
    }

    const observer = new IntersectionObserver(
      ([entry]) => {
        setIsIntersecting(entry.isIntersecting);
      },
      options
    );

    observer.observe(element);

    return () => {
      observer.disconnect();
    };
  }, [options]);

  return [elementRef, isIntersecting];
}
```

Usage:

```jsx
import { useIntersectionObserver } from "./useIntersectionObserver";

export default function LazySection() {
  const [elementRef, isVisible] = useIntersectionObserver({
    rootMargin: "200px",
    threshold: 0.1,
  });

  return (
    <section ref={elementRef}>
      {isVisible ? (
        <p>Content loaded when approaching the viewport.</p>
      ) : (
        <p>Waiting to load...</p>
      )}
    </section>
  );
}
```

This example demonstrates the concept, but a production hook should consider whether the options object remains stable between renders and whether the observer should continue monitoring after the first intersection.

A production implementation can use a memoized options object and disconnect after the first successful intersection when appropriate.

# 🗁 Lazy Loading and Infinite Scrolling

Lazy loading is often used with infinite scrolling.

Instead of displaying every item immediately, an application loads additional data when the user approaches the end of a list.

Example:

```jsx
import { useEffect, useRef } from "react";

export default function InfiniteList({
  items,
  loadMore,
  hasMore,
}) {
  const sentinelRef = useRef(null);

  useEffect(() => {
    const sentinel = sentinelRef.current;

    if (!sentinel || !hasMore) {
      return;
    }

    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          loadMore();
        }
      },
      {
        rootMargin: "300px",
      }
    );

    observer.observe(sentinel);

    return () => {
      observer.disconnect();
    };
  }, [loadMore, hasMore]);

  return (
    <div>
      {items.map((item) => (
        <article key={item.id}>
          {item.name}
        </article>
      ))}

      {hasMore && (
        <div ref={sentinelRef}>
          Loading more items...
        </div>
      )}
    </div>
  );
}
```

A complete implementation should also prevent duplicate requests while a previous request is running.

It should handle:

* Loading states.
* Request failures.
* End-of-list conditions.
* Duplicate records.
* Pagination state.
* Accessibility and keyboard navigation.

Infinite scrolling is not always the best interface. Pagination can be more predictable for search results, data tables, and applications where users need direct navigation to specific pages.

# 🗁 Lazy Loading and Virtualization

Lazy loading and virtualization solve different problems.

**Lazy loading**

Delays downloading or initializing resources until they are needed.

**Virtualization**

Renders only the visible portion of a large collection instead of keeping every item in the DOM.

For example, a list containing 10,000 records may become expensive even if all records are already available locally.

Virtualization displays only a small visible window and updates rendered items as the user scrolls.

Common virtualization libraries include:

* TanStack Virtual.
* React Virtuoso.

A list can benefit from both techniques:

* Lazy loading fetches additional records when needed.
* Virtualization limits the number of rendered DOM elements.

Use each technique to address its specific performance problem.

# 🗁 Lazy Loading Tradeoffs

Lazy loading improves resource efficiency, but it introduces some considerations.

**Delayed content availability**

Users may see loading placeholders while resources are being downloaded.

**Unexpected loading gaps**

An insufficient preloading distance can cause blank areas when users scroll quickly.

**Additional implementation complexity**

Custom lazy-loading logic requires observer management, loading states, and failure handling.

**Layout shifts**

If dimensions are not reserved, content may move when resources load.

**Interaction delays**

A component loaded only after a click may introduce a noticeable delay before the interface becomes usable.

**SEO considerations**

Important content should not depend entirely on user interactions that search engine crawlers may not perform.

For important page content, use appropriate server rendering or other crawlable delivery strategies.

# 🗁 Common Lazy Loading Mistakes

**Lazy-loading the main hero image**

The most important image may be delayed, negatively affecting LCP.

**Lazy-loading every image without considering position**

Images in the initial viewport should generally load without lazy-loading deferral.

**Forgetting image dimensions**

Images without reserved space can cause layout shifts.

**Using JavaScript for everything**

Native browser lazy loading is simpler for ordinary images and iframes.

**Creating unnecessary observers**

A separate observer for every element may introduce unnecessary overhead. Reusing observers can be more efficient when implementing large custom lazy-loading systems.

**Triggering duplicate requests**

Infinite scrolling can issue multiple requests when the sentinel remains visible.

Track loading state and prevent overlapping requests where appropriate.

**Ignoring error states**

A failed image or dynamic component should have a sensible fallback or recovery mechanism.

**Lazy-loading critical functionality**

Essential functionality should not be delayed in a way that makes the initial experience feel incomplete.

# 🗁 Best Practices

* Prefer native `loading="lazy"` for ordinary offscreen images and iframes.
* Do not lazy-load important above-the-fold images.
* Reserve image dimensions or aspect ratios.
* Use `IntersectionObserver` for custom visibility-based behavior.
* Lazy-load expensive optional components.
* Use meaningful loading placeholders.
* Handle dynamic import and network failures.
* Avoid loading too many resources at once.
* Use video `preload` appropriately.
* Combine lazy loading with virtualization when large collections require it.
* Keep important content accessible and discoverable.
* Measure the impact of lazy loading under realistic network conditions.

# 🗁 Practical Exercises

**Exercise: Implement image lazy loading**

Create a gallery containing at least 20 images.

* Add native lazy loading.
* Set appropriate image dimensions.
* Open Chrome DevTools Network.
* Observe when images are requested.
* Compare behavior with eager loading.

**Exercise: Build a custom Intersection Observer**

Create a page containing several sections.

* Observe each section.
* Display a message when a section approaches the viewport.
* Use `rootMargin` to change the loading distance.
* Disconnect observers when they are no longer needed.

**Exercise: Lazy-load a React component**

Create a chart component using a charting library.

* Import it with `React.lazy()`.
* Wrap it in `Suspense`.
* Render it only after a user action.
* Verify that its JavaScript chunk is requested only when necessary.

**Exercise: Optimize embedded videos**

Create a page containing multiple videos.

* Use `preload="none"`.
* Add poster images.
* Compare network activity with and without deferred loading.

**Exercise: Build an infinite scrolling list**

Create a list that loads additional records when the user approaches the bottom.

* Use an Intersection Observer sentinel.
* Implement pagination.
* Prevent duplicate requests.
* Handle loading and error states.
* Stop loading when no more records exist.

# 🗁 Key Takeaways

* Lazy loading delays resource loading until resources are needed.
* Native image lazy loading uses the `loading="lazy"` attribute.
* Important above-the-fold images should generally not be lazy-loaded.
* Image dimensions help prevent layout shifts.
* Intersection Observer enables custom visibility-based loading.
* React supports lazy component loading through `lazy()` and `Suspense`.
* Next.js supports optimized images and dynamically loaded components.
* Videos and iframes can also benefit from deferred loading.
* Infinite scrolling commonly uses Intersection Observer.
* Virtualization and lazy loading solve different performance problems.
* Effective lazy loading reduces unnecessary initial resource downloads without delaying critical content.
