# Intersection Observer API

The **Intersection Observer API** provides a way to asynchronously observe the visibility and intersection of an HTML element relative to another element or the browser viewport.

It allows developers to detect when an element enters, leaves, or becomes visible within a specified area.

Common use cases include:

* Lazy loading images and videos.
* Infinite scrolling.
* Triggering animations when elements become visible.
* Tracking advertisement visibility.
* Implementing scroll-based interactions.
* Loading content when users approach a section.
* Detecting whether an element is visible in a scroll container.

The primary interface is:

```javascript
IntersectionObserver
```

Unlike traditional scroll-event-based approaches, Intersection Observer allows the browser to manage intersection calculations asynchronously.

# 🗁 What Is Element Intersection?

An element intersects a root area when some portion of its bounding rectangle overlaps that area.

For example, imagine a webpage containing several sections.

When the user scrolls down, some sections enter the viewport while others leave it.

Intersection Observer can detect these changes without requiring the application to calculate element positions on every scroll event.

<escape>```text
          Browser Viewport
    ┌─────────────────────────┐
    │                         │
    │     Visible Element     │
    │    ┌──────────────┐     │
    │    │              │     │
    ├────┼──────────────┼─────┤
    │    │              │     │
    │    └──────────────┘     │
    │                         │
    └─────────────────────────┘

       Element intersects
       the viewport

```</escape>

The browser calculates the intersection and notifies the application when relevant intersection thresholds are crossed.

# 🗁 IntersectionObserver Constructor

Create an observer using the `IntersectionObserver` constructor.

```javascript
const observer = new IntersectionObserver(callback, options);
```

It accepts two arguments:

| Argument | Purpose |
| --- | --- |
| `callback` | Function executed when observed intersection changes occur |
| `options` | Optional configuration for the observation |

The callback receives:

* An array of `IntersectionObserverEntry` objects.
* The observer instance.

Example:

```javascript
const observer = new IntersectionObserver((entries, observer) => {
  console.log(entries);
});

const element = document.querySelector(".target");

observer.observe(element);
```

The `observe()` method begins observing the specified element.

# 🗁 Observer Options

The constructor accepts an optional configuration object.

```javascript
const observer = new IntersectionObserver(callback, {
  root: null,
  rootMargin: "0px",
  threshold: 0
});
```

Important options:

| Option | Description |
| --- | --- |
| `root` | Element used as the observation viewport |
| `rootMargin` | Margin around the root's intersection area |
| `threshold` | Visibility ratios that trigger callback notifications |

# 🗁 Root

The `root` option specifies the element used as the intersection reference area.

When `root` is `null`, the browser viewport is used.

```javascript
const observer = new IntersectionObserver(callback, {
  root: null
});
```

You can also use a scrollable container as the root.

```html
<div class="scroll-container">
  <div class="target">Observe me</div>
</div>
```

```javascript
const container = document.querySelector(".scroll-container");
const target = document.querySelector(".target");

const observer = new IntersectionObserver(callback, {
  root: container
});

observer.observe(target);
```

The root must be an ancestor of the observed target in the relevant document tree.

This is useful when observing elements inside independently scrollable containers.

# 🗁 Root Margin

The `rootMargin` option expands or shrinks the root's intersection area.

It uses CSS margin-like syntax.

```javascript
const observer = new IntersectionObserver(callback, {
  rootMargin: "100px"
});
```

This expands the root's effective intersection area by 100 pixels on each side.

You can specify different values for each side:

```javascript
const observer = new IntersectionObserver(callback, {
  rootMargin: "100px 50px 100px 50px"
});
```

The values represent:

* Top.
* Right.
* Bottom.
* Left.

A negative margin shrinks the effective root area.

Example:

```javascript
const observer = new IntersectionObserver(callback, {
  rootMargin: "0px 0px 200px 0px"
});
```

This makes the observer detect elements before they actually enter the visible viewport from below.

It is useful for loading content slightly before users reach it.

# 🗁 Threshold

The `threshold` option determines which intersection ratios trigger the observer callback.

An intersection ratio represents the proportion of the target's area that intersects the root's intersection area.

A threshold of `0`:

```javascript
const observer = new IntersectionObserver(callback, {
  threshold: 0
});
```

The callback is triggered when the target crosses the boundary between non-intersection and intersection.

A threshold of `0.5`:

```javascript
const observer = new IntersectionObserver(callback, {
  threshold: 0.5
});
```

The callback is triggered when the target crosses the 50% intersection ratio.

A threshold of `1`:

```javascript
const observer = new IntersectionObserver(callback, {
  threshold: 1
});
```

The callback is triggered when the target crosses the 100% intersection ratio.

You can also provide multiple thresholds:

```javascript
const observer = new IntersectionObserver(callback, {
  threshold: [0, 0.25, 0.5, 0.75, 1]
});
```

The callback can execute when any configured threshold is crossed.

# 🗁 IntersectionObserverEntry

The observer callback receives an array of `IntersectionObserverEntry` objects.

Each entry contains information about an observed target.

Important properties:

| Property | Description |
| --- | --- |
| `target` | Observed HTML element |
| `isIntersecting` | Indicates whether the target intersects the root |
| `intersectionRatio` | Proportion of the target intersecting the root |
| `boundingClientRect` | Bounding rectangle of the target |
| `intersectionRect` | Rectangle representing the intersection area |
| `rootBounds` | Bounding rectangle of the root intersection area, or `null` |
| `time` | Time when the intersection was recorded |

Example:

```javascript
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    console.log({
      target: entry.target,
      isIntersecting: entry.isIntersecting,
      intersectionRatio: entry.intersectionRatio,
      boundingClientRect: entry.boundingClientRect,
      intersectionRect: entry.intersectionRect
    });
  });
});

observer.observe(document.querySelector(".target"));
```

# 🗁 Understanding IsIntersecting

The `isIntersecting` property indicates whether the target intersects the root.

```javascript
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      console.log("Element entered the intersection area.");
    } else {
      console.log("Element left the intersection area.");
    }
  });
});
```

This property is useful for detecting when an element becomes visible or leaves the observation area.

With a threshold of `0`, a callback may also occur at an edge intersection where the intersection area has zero size.

Therefore, `isIntersecting` does not necessarily mean that a substantial portion of the element is visible.

# 🗁 Understanding Intersection Ratio

The `intersectionRatio` property represents the ratio of the target's area that intersects the root's intersection area.

Its value ranges from `0` to `1`.

```javascript
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    console.log(entry.intersectionRatio);
  });
}, {
  threshold: [0, 0.25, 0.5, 0.75, 1]
});
```

Example values:

| Ratio | Meaning |
| --- | --- |
| `0` | No intersection area |
| `0.25` | 25% of the target intersects the root |
| `0.5` | 50% intersects the root |
| `0.75` | 75% intersects the root |
| `1` | Entire target intersects the root |

The ratio is based on the target's geometric area, not a guarantee that the element is visually unobstructed or perceptually visible.

# 🗁 Observing Elements

Use the `observe()` method to start observing an element.

```javascript
const observer = new IntersectionObserver(entries => {
  console.log(entries);
});

const targets = document.querySelectorAll(".target");

targets.forEach(target => {
  observer.observe(target);
});
```

A single observer can observe multiple elements that share the same root and options.

The callback receives entries for targets whose intersection states have changed or that are being initially reported.

# 🗁 Unobserving Elements

Use `unobserve()` to stop observing a specific element.

```javascript
observer.unobserve(element);
```

This is useful when an element no longer needs intersection tracking.

For example, after an image has been loaded successfully, the application can stop observing that image.

# 🗁 Disconnecting the Observer

Use `disconnect()` to stop observing every target associated with an observer.

```javascript
observer.disconnect();
```

This is useful when:

* A component is removed.
* A page section is destroyed.
* A component framework unmounts a component.
* An observer is no longer needed.

# 🗁 Taking Pending Records

The `takeRecords()` method returns queued intersection entries that have not yet been delivered through the callback.

```javascript
const pendingEntries = observer.takeRecords();

console.log(pendingEntries);
```

It returns an array of `IntersectionObserverEntry` objects and clears the observer's pending entry queue.

This method is useful in specialized cases where an application needs to process pending records before disconnecting an observer.

# 🗁 Lazy Loading Images

Lazy loading means loading resources only when they are needed.

Instead of downloading every image immediately, an application can load images when they approach the viewport.

HTML:

```html
<img
  class="lazy-image"
  data-src="/images/photo-1.jpg"
  alt="Photo 1"
  width="600"
  height="400"
>

<img
  class="lazy-image"
  data-src="/images/photo-2.jpg"
  alt="Photo 2"
  width="600"
  height="400"
>
```

JavaScript:

```javascript
const images = document.querySelectorAll(".lazy-image");

const imageObserver = new IntersectionObserver((entries, observer) => {
  entries.forEach(entry => {
    if (!entry.isIntersecting) return;

    const image = entry.target;

    image.src = image.dataset.src;

    image.removeAttribute("data-src");

    observer.unobserve(image);
  });
}, {
  rootMargin: "200px"
});

images.forEach(image => {
  imageObserver.observe(image);
});
```

The `rootMargin` allows images to start loading before they become visible.

For straightforward image lazy loading, native HTML loading is also available:

```html
<img
  src="/images/photo.jpg"
  alt="Photo"
  loading="lazy"
>
```

Native lazy loading is generally preferable when custom observation behavior is unnecessary.

# 🗁 Infinite Scrolling

Infinite scrolling loads additional content when the user approaches the end of a list.

A common implementation observes a sentinel element placed after the current content.

HTML:

```html
<div id="content">
  <!-- Existing content -->
</div>

<div id="sentinel"></div>
```

JavaScript:

```javascript
const content = document.querySelector("#content");
const sentinel = document.querySelector("#sentinel");

let isLoading = false;

const observer = new IntersectionObserver(async entries => {
  const entry = entries[0];

  if (!entry.isIntersecting || isLoading) {
    return;
  }

  isLoading = true;

  try {
    const response = await fetch("/api/posts?page=2");

    if (!response.ok) {
      throw new Error("Unable to load posts.");
    }

    const posts = await response.json();

    posts.forEach(post => {
      const article = document.createElement("article");

      article.textContent = post.title;

      content.append(article);
    });
  } catch (error) {
    console.error(error);
  } finally {
    isLoading = false;
  }
});

observer.observe(sentinel);
```

In a production application, update the page number after each successful request and disconnect or stop observing the sentinel when no more content is available.

The `isLoading` flag prevents multiple overlapping requests while content is being fetched.

# 🗁 Scroll-Based Animations

Intersection Observer can trigger animations when elements enter the viewport.

HTML:

```html
<section class="reveal">
  Content becomes visible when scrolling.
</section>
```

CSS:

```css
.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.5s ease, transform 0.5s ease;
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}
```

JavaScript:

```javascript
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add("visible");

      observer.unobserve(entry.target);
    }
  });
}, {
  threshold: 0.2
});

document.querySelectorAll(".reveal").forEach(element => {
  observer.observe(element);
});
```

The observer adds the `visible` class when at least the configured intersection threshold is reached.

The element is then unobserved because the animation only needs to run once.

# 🗁 Tracking Advertisement Visibility

Intersection Observer can help estimate whether an advertisement occupies a sufficient portion of the viewport.

```javascript
const advertisement = document.querySelector(".advertisement");

const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.intersectionRatio >= 0.5) {
      console.log("Advertisement is at least 50% intersecting.");
    }
  });
}, {
  threshold: [0.5]
});

observer.observe(advertisement);
```

For viewability measurement, intersection alone is not sufficient.

A production measurement system may also need to consider:

* How long the element remains intersecting.
* Whether the browser tab is visible.
* Whether the element is obscured.
* The measurement requirements of the relevant advertising standard.

# 🗁 Reusable Intersection Observer Utility

A reusable utility can simplify intersection-based behavior across an application.

```javascript
function observeVisibility(elements, callback, options = {}) {
  const observer = new IntersectionObserver((entries, observer) => {
    entries.forEach(entry => {
      callback(entry, observer);
    });
  }, options);

  elements.forEach(element => {
    observer.observe(element);
  });

  return observer;
}
```

Usage:

```javascript
const elements = document.querySelectorAll(".observe");

const observer = observeVisibility(
  elements,
  (entry, observer) => {
    if (entry.isIntersecting) {
      console.log("Visible:", entry.target);
    }
  },
  {
    threshold: 0.5
  }
);
```

Cleanup:

```javascript
observer.disconnect();
```

# 🗁 Intersection Observer vs Scroll Events

Before Intersection Observer, developers commonly used scroll events to detect element visibility.

A typical scroll-based implementation:

```javascript
window.addEventListener("scroll", () => {
  const element = document.querySelector(".target");

  const rect = element.getBoundingClientRect();

  const isVisible =
    rect.top < window.innerHeight &&
    rect.bottom > 0;

  console.log(isVisible);
});
```

This approach requires repeatedly calculating element positions during scrolling.

Comparison:

| Feature | Scroll Events | Intersection Observer |
| --- | --- | --- |
| Detection | Manual position calculations | Browser-managed intersection tracking |
| Execution | Often runs frequently while scrolling | Asynchronous callback notifications |
| Configuration | Custom calculations | Root, margin, and thresholds |
| Multiple elements | Requires manual management | One observer can monitor multiple targets |
| Use case | Precise scroll-position logic | Visibility and intersection detection |

Intersection Observer is generally preferable for visibility-based behavior.

Scroll events remain useful when an application needs exact scroll offsets, continuous scroll progress, or other calculations that intersection notifications do not provide.

# 🗁 Performance Considerations

Intersection Observer can improve application architecture by avoiding repeated manual intersection calculations.

However, observers still produce callbacks and should be managed appropriately.

Follow these practices:

* Reuse observers when targets share the same configuration.
* Avoid creating unnecessary observers for individual elements.
* Unobserve targets when they are no longer needed.
* Disconnect observers when their owning components are destroyed.
* Use appropriate thresholds.
* Use `rootMargin` to preload content at a useful distance.
* Avoid expensive operations inside observer callbacks.
* Prevent duplicate network requests in infinite scrolling.
* Prefer native image lazy loading when custom behavior is unnecessary.

# 🗁 Limitations

Intersection Observer detects geometric intersection, not every aspect of visual visibility.

For example:

* An element can intersect the viewport while being covered by another element.
* An element can be transparent while still geometrically intersecting.
* CSS transforms and clipping can affect intersection calculations.
* Intersection callbacks are asynchronous.
* Notifications are generated when relevant thresholds are crossed, not continuously for every pixel of scrolling.

If an application needs to determine whether an element is actually visible to the user, additional visibility checks may be required.

# 🗁 Browser Compatibility

The Intersection Observer API is supported by modern major browsers.

Basic feature detection:

```javascript
if ("IntersectionObserver" in window) {
  console.log("Intersection Observer is supported.");
} else {
  console.log("Intersection Observer is unavailable.");
}
```

Older browsers may require a polyfill if they are part of the application's support requirements.

# 🗁 Production Best Practices

* Use Intersection Observer for visibility-based interactions.
* Prefer native `loading="lazy"` for ordinary image lazy loading.
* Use a sentinel element for infinite scrolling.
* Select thresholds based on the actual interaction requirements.
* Use `rootMargin` for preloading content.
* Reuse observers with matching configurations.
* Prevent duplicate requests during infinite scrolling.
* Unobserve elements after one-time operations.
* Disconnect observers during component cleanup.
* Do not treat geometric intersection as proof of unobstructed visibility.
* Use scroll events when continuous scroll-position information is required.

# 🗁 Summary

The Intersection Observer API provides an efficient way to observe how elements intersect with a viewport or another root element.

Its primary features include:

* `IntersectionObserver()` for creating an observer.
* `observe()` for monitoring an element.
* `unobserve()` for stopping observation of one element.
* `disconnect()` for stopping all observations.
* `takeRecords()` for retrieving pending intersection entries.

It is particularly useful for lazy loading, infinite scrolling, scroll-triggered animations, and visibility measurement.
