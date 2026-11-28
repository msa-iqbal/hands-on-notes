# Lazy Loading

Lazy loading is a performance optimization technique that delays loading resources until they are needed.

Instead of downloading every resource immediately when a page opens, the browser or application loads resources closer to the time they are required.

For example, consider a long article containing 30 images.

Without lazy loading, the browser may start downloading all 30 images immediately.

With lazy loading, images below the viewport can be downloaded as the user approaches them.

This reduces unnecessary network activity during the initial page load.

# 🗁 Why Lazy Loading Matters

Lazy loading improves resource delivery by prioritizing content that users need immediately.

Benefits include:

* Reduced initial page load time.
* Lower bandwidth consumption.
* Fewer unnecessary network requests.
* Reduced initial memory usage.
* Better performance on mobile networks.
* Faster initial rendering.
* Improved resource prioritization.

Lazy loading is especially useful for:

* Long articles.
* Image galleries.
* Product listings.
* Social media feeds.
* Large dashboards.
* Embedded videos.
* Maps and third-party widgets.

# 🗁 How Lazy Loading Works

A typical lazy-loading process:

```text
Page Starts Loading
        |
        v
Load Critical Resources
        |
        v
Display Initial Viewport
        |
        v
User Scrolls
        |
        v
Resource Approaches Viewport
        |
        v
Load Required Resource
        |
        v
Display Resource
```

The browser or application determines when a deferred resource should be loaded.

For native image and iframe lazy loading, the browser controls the loading threshold.

For custom lazy loading, developers can use APIs such as Intersection Observer.

# 🗁 Native Image Lazy Loading

Modern browsers support native lazy loading through the `loading` attribute.

Example:

```html
<img
  src="/images/article-01.webp"
  loading="lazy"
  width="800"
  height="450"
  alt="Article illustration"
/>
```

The browser delays loading the image until it approaches the viewport.

Advantages:

* Simple implementation.
* No custom JavaScript required.
* Browser-managed loading thresholds.
* Better integration with browser scheduling.
* Reduced initial network activity.

Native lazy loading is generally the preferred approach for ordinary images.

# 🗁 The loading Attribute

The `loading` attribute controls when certain resources should be loaded.

Common values:

| Value | Behavior |
| --- | --- |
| `eager` | Loads the resource without lazy-loading deferral |
| `lazy` | Defers loading until the resource approaches the viewport |

Example:

```html
<img
  src="/images/hero.webp"
  loading="eager"
  alt="Hero image"
/>

<img
  src="/images/gallery.webp"
  loading="lazy"
  alt="Gallery image"
/>
```

Use `eager` for important above-the-fold resources and `lazy` for suitable below-the-fold resources.

# 🗁 Do Not Lazy Load LCP Images

The Largest Contentful Paint (LCP) element often represents a large hero image or prominent content image.

Lazy-loading the LCP image can delay its discovery and download.

Avoid:

```html
<img
  src="/images/hero.webp"
  loading="lazy"
  alt="Featured content"
/>
```

Prefer:

```html
<img
  src="/images/hero.webp"
  loading="eager"
  fetchpriority="high"
  width="1200"
  height="675"
  alt="Featured content"
/>
```

Important considerations:

* Do not lazy-load the likely LCP image.
* Keep critical images discoverable in the initial HTML.
* Use `fetchpriority="high"` selectively.
* Avoid prioritizing many images simultaneously.

The `fetchpriority` attribute is a browser hint, not a guarantee of loading order.

# 🗁 Lazy Loading and Responsive Images

Lazy loading can be combined with responsive images.

Example:

```html
<img
  src="/images/gallery-800.webp"
  srcset="
    /images/gallery-400.webp 400w,
    /images/gallery-800.webp 800w,
    /images/gallery-1200.webp 1200w
  "
  sizes="(max-width: 600px) 100vw, 800px"
  loading="lazy"
  width="800"
  height="600"
  alt="Responsive gallery image"
/>
```

The browser selects an appropriate image candidate while deferring the resource until it is needed.

This combines two optimization techniques:

* Responsive image delivery reduces unnecessary image dimensions.
* Lazy loading reduces unnecessary early downloads.

# 🗁 Lazy Loading with picture

The `picture` element supports responsive image selection and format fallback.

Example:

```html
<picture>
  <source
    srcset="/images/article.avif"
    type="image/avif"
  />

  <source
    srcset="/images/article.webp"
    type="image/webp"
  />

  <img
    src="/images/article.jpg"
    loading="lazy"
    width="800"
    height="450"
    alt="Article photograph"
  />
</picture>
```

The `loading` attribute belongs on the `img` element.

# 🗁 Lazy Loading Iframes

Embedded content can be expensive because it may load documents, scripts, stylesheets, and additional resources.

Examples include:

* YouTube videos.
* Google Maps.
* External dashboards.
* Social media embeds.

Use native iframe lazy loading:

```html
<iframe
  src="https://example.com/embed"
  loading="lazy"
  width="800"
  height="450"
  title="Embedded content"
></iframe>
```

This tells the browser to defer loading the iframe until it approaches the viewport.

Reserve the iframe's dimensions to prevent layout shifts.

```css
.embed-container {
  width: 100%;
  aspect-ratio: 16 / 9;
}
```

# 🗁 Lazy Loading Videos

Videos can consume significant bandwidth.

For videos that should not download immediately, use `preload="none"`.

Example:

```html
<video
  controls
  preload="none"
  width="800"
  poster="/images/video-poster.webp"
>
  <source src="/videos/demo.mp4" type="video/mp4" />
  <source src="/videos/demo.webm" type="video/webm" />
</video>
```

Important `preload` values:

| Value | Behavior |
| --- | --- |
| `none` | Avoids preloading video data |
| `metadata` | Requests metadata such as duration and dimensions |
| `auto` | Allows the browser to decide how much media data to preload |

The `preload` attribute is a hint. Browser behavior and user settings may influence the result.

# 🗁 Lazy Loading Background Images

CSS background images do not support the native HTML `loading` attribute.

Example:

```css
.card {
  background-image: url("/images/card-background.webp");
}
```

For custom background-image loading, JavaScript can be used.

Example:

```html
<div
  class="lazy-background"
  data-background="/images/card-background.webp"
></div>
```

```css
.lazy-background {
  min-height: 300px;
  background-position: center;
  background-size: cover;
}
```

JavaScript:

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (!entry.isIntersecting) {
      return;
    }

    const element = entry.target;
    const image = element.dataset.background;

    element.style.backgroundImage = `url("${image}")`;

    observer.unobserve(element);
  });
});

document.querySelectorAll(".lazy-background").forEach((element) => {
  observer.observe(element);
});
```

This loads the background image when its element enters the observer's intersection area.

For meaningful content images, prefer `img` elements with alternative text.

# 🗁 Intersection Observer API

Intersection Observer allows JavaScript to detect when an element intersects with a viewport or another specified root element.

It is useful for implementing custom lazy-loading behavior.

Example:

```javascript
const observer = new IntersectionObserver(
  (entries, observer) => {
    entries.forEach((entry) => {
      if (!entry.isIntersecting) {
        return;
      }

      console.log("Element is visible:", entry.target);

      observer.unobserve(entry.target);
    });
  },
  {
    root: null,
    rootMargin: "200px",
    threshold: 0
  }
);

document.querySelectorAll(".lazy-item").forEach((element) => {
  observer.observe(element);
});
```

Important options:

| Option | Description |
| --- | --- |
| `root` | The element used as the observation viewport; `null` means the browser viewport |
| `rootMargin` | Expands or shrinks the root intersection area |
| `threshold` | Specifies the proportion of visibility needed to trigger an intersection notification |

# 🗁 Understanding rootMargin

`rootMargin` allows an observer to trigger before an element becomes visible.

Example:

```javascript
const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        console.log("Resource is approaching the viewport");
      }
    });
  },
  {
    rootMargin: "300px 0px"
  }
);
```

Here, the observation area is expanded by 300 pixels above and below the viewport.

This allows resources to start loading before users actually reach them.

The appropriate value depends on network conditions, resource size, and expected scrolling behavior.

# 🗁 Custom Image Lazy Loading

A custom lazy-loading implementation can use `data-src` to store the image URL until the resource is needed.

HTML:

```html
<img
  class="lazy-image"
  data-src="/images/gallery.webp"
  width="800"
  height="450"
  alt="Gallery image"
/>
```

JavaScript:

```javascript
const observer = new IntersectionObserver(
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
    rootMargin: "200px"
  }
);

document.querySelectorAll(".lazy-image").forEach((image) => {
  observer.observe(image);
});
```

This example demonstrates custom loading behavior.

For ordinary images, native `loading="lazy"` is usually simpler and preferable.

# 🗁 Lazy Loading JavaScript Modules

Large JavaScript applications often contain features that are not required immediately.

Dynamic imports allow modules to be downloaded when needed.

Example:

```javascript
const button = document.querySelector("#open-editor");

button.addEventListener("click", async () => {
  const { initializeEditor } = await import("./editor.js");

  initializeEditor();
});
```

The editor module is loaded when the user clicks the button.

Benefits:

* Smaller initial JavaScript bundles.
* Reduced initial network transfer.
* Faster startup.
* Better feature-level loading.

This technique is commonly called code splitting or lazy loading JavaScript modules.

# 🗁 Route-Based Code Splitting

Single-page applications can load route-specific JavaScript only when a user visits a route.

Example with a generic dynamic import:

```javascript
async function loadPage(page) {
  switch (page) {
    case "dashboard": {
      const module = await import("./pages/dashboard.js");

      module.render();
      break;
    }

    case "settings": {
      const module = await import("./pages/settings.js");

      module.render();
      break;
    }

    default:
      console.log("Page not found");
  }
}
```

Benefits:

* Smaller initial bundles.
* Reduced unused JavaScript.
* Better initial loading performance.
* More efficient application architecture.

Frameworks such as React, Vue, and Angular provide routing and component-level code-splitting mechanisms.

# 🗁 Lazy Loading React Components

React supports lazy loading components with `React.lazy()` and `Suspense`.

Example:

```jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard.jsx"));

function App() {
  return (
    <Suspense fallback={<p>Loading dashboard...</p>}>
      <Dashboard />
    </Suspense>
  );
}

export default App;
```

The component is loaded when React renders it.

`Suspense` displays fallback content while the lazy component is loading.

This helps avoid loading every application component in the initial bundle.

# 🗁 Lazy Loading Vue Components

Vue supports asynchronous components.

Example:

```javascript
import { defineAsyncComponent } from "vue";

const Dashboard = defineAsyncComponent(
  () => import("./Dashboard.vue")
);

export default Dashboard;
```

The component is loaded when Vue needs to render it.

Vue Router also supports lazy-loaded route components.

# 🗁 Lazy Loading Angular Components

Angular supports lazy-loaded routes through dynamic imports.

Example:

```typescript
import { Routes } from "@angular/router";

export const routes: Routes = [
  {
    path: "dashboard",
    loadComponent: () =>
      import("./dashboard/dashboard.component")
        .then((module) => module.DashboardComponent)
  }
];
```

The component code is loaded when the route is activated.

Lazy loading can significantly reduce the initial JavaScript payload in large Angular applications.

# 🗁 Loading Placeholders

A placeholder can improve perceived performance while a resource loads.

Common placeholder techniques:

* Skeleton screens.
* Blur-up images.
* Dominant background colors.
* Low-resolution image previews.
* Loading indicators.

Example:

```html
<div class="image-placeholder">
  <img
    src="/images/product.webp"
    loading="lazy"
    width="800"
    height="600"
    alt="Product image"
  />
</div>
```

```css
.image-placeholder {
  background: #e5e7eb;
  aspect-ratio: 4 / 3;
  overflow: hidden;
}

.image-placeholder img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

Placeholders should reserve space for the final resource to prevent layout shifts.

# 🗁 Lazy Loading and Cumulative Layout Shift

Lazy-loaded resources can cause layout shifts if their dimensions are not reserved.

For example, an image without dimensions may cause content below it to move when the image loads.

Avoid:

```html
<img
  src="/images/article.webp"
  loading="lazy"
  alt="Article image"
/>
```

Prefer:

```html
<img
  src="/images/article.webp"
  loading="lazy"
  width="800"
  height="450"
  alt="Article image"
/>
```

Providing dimensions allows the browser to calculate the image's aspect ratio before the image is downloaded.

For embedded content, use fixed dimensions or CSS `aspect-ratio` to reserve space.

# 🗁 Lazy Loading and SEO

Search engines can process JavaScript and discover resources in many situations, but lazy-loading implementation can affect content discovery.

Important practices:

* Use native lazy loading for suitable images.
* Keep important content accessible in the initial HTML.
* Do not hide essential content behind user interactions that search engines cannot trigger.
* Provide meaningful image alternative text.
* Use valid image URLs.
* Avoid custom lazy-loading techniques that prevent resources from being discovered.

Native lazy loading is generally a safer approach for ordinary content images.

# 🗁 When Not to Use Lazy Loading

Lazy loading is not appropriate for every resource.

Avoid lazy-loading:

* The main hero image.
* The likely LCP image.
* Important above-the-fold content.
* Critical fonts required for initial rendering.
* Essential application resources.
* Content that must be immediately available.

Lazy loading too aggressively can make resources appear late when users scroll quickly.

The goal is to defer noncritical resources, not to delay important content.

# 🗁 Native Lazy Loading vs Intersection Observer

| Feature | Native Lazy Loading | Intersection Observer |
| --- | --- | --- |
| Implementation | HTML attribute | JavaScript |
| Complexity | Low | Higher |
| Browser-managed threshold | Yes | Developer-configured |
| Custom loading behavior | Limited | Flexible |
| Images | Built-in support | Custom implementation |
| Iframes | Built-in support | Custom implementation |
| Recommended use | Ordinary images and iframes | Custom visibility-based behavior |

Prefer native lazy loading whenever it satisfies the requirement.

Use Intersection Observer when custom behavior is necessary.

# 🗁 Measure Lazy Loading Performance

Use browser developer tools to verify lazy-loading behavior.

**Chrome DevTools Network Panel**

Inspect:

* When resources start downloading.
* Whether below-the-fold images are deferred.
* Image transfer sizes.
* Request priorities.
* Unnecessary early requests.

**Performance Panel**

Inspect:

* Resource loading order.
* Main-thread activity.
* Layout shifts.
* Rendering behavior.

**Lighthouse and PageSpeed Insights**

Review:

* LCP.
* CLS.
* Image loading recommendations.
* Initial page payload.
* Unused JavaScript.

**Real-World Testing**

Test:

* Slow network connections.
* Mobile devices.
* Long pages.
* Fast scrolling.
* Different viewport sizes.

A lazy-loading implementation should improve initial loading without making content appear noticeably late.

# 🗁 Common Lazy Loading Mistakes

* Lazy-loading the LCP image.
* Lazy-loading every image indiscriminately.
* Using custom JavaScript when native loading is sufficient.
* Forgetting image dimensions.
* Delaying important above-the-fold content.
* Setting an unnecessarily large `rootMargin`.
* Failing to stop observing loaded elements.
* Ignoring image loading errors.
* Creating layout shifts with missing placeholders.
* Lazy-loading essential application dependencies.
* Assuming lazy loading automatically reduces every performance metric.

# 🗁 Lazy Loading Checklist

* [ ] Identify resources that are not immediately needed.
* [ ] Use native `loading="lazy"` for suitable images.
* [ ] Lazy-load noncritical iframes.
* [ ] Use `preload="none"` for videos that should not download immediately.
* [ ] Never lazy-load the likely LCP image.
* [ ] Keep critical resources discoverable.
* [ ] Use `IntersectionObserver` for custom loading behavior.
* [ ] Reserve space for images and embedded content.
* [ ] Implement route-based code splitting.
* [ ] Lazy-load large components when appropriate.
* [ ] Provide useful loading placeholders.
* [ ] Test on slow networks and mobile devices.
* [ ] Measure LCP, CLS, and resource loading behavior.

# 🗁 Summary

Lazy loading delays the loading of noncritical resources until they are needed.

Important techniques include:

* Native image lazy loading.
* Lazy-loaded iframes and media.
* Intersection Observer.
* Dynamic JavaScript imports.
* Route-based code splitting.
* Component-level lazy loading.
* Loading placeholders.
* Layout space reservation.

The goal is to prioritize critical content during initial loading while efficiently delivering the remaining resources as users need them.
