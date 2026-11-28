# Image Optimization in Next.js

Images are an essential part of modern web applications. They improve visual communication, support branding, provide product information, and enhance user experience.

However, unoptimized images can significantly affect application performance.

Large image files increase:

* Page loading time.
* Network bandwidth consumption.
* Largest Contentful Paint (LCP).
* Layout instability.
* Mobile data usage.
* Server and CDN resource consumption.

Next.js provides built-in image optimization through the `next/image` component.

This component helps developers deliver appropriately sized images, optimize image formats, manage loading behavior, and reduce layout shifts.

# 🗁 Understanding Image Optimization

Image optimization is the process of preparing images for efficient delivery without unnecessarily sacrificing visual quality.

Common optimization techniques include:

* Resizing images.
* Compressing image files.
* Selecting efficient image formats.
* Serving responsive image sizes.
* Lazy loading offscreen images.
* Preloading important images.
* Defining image dimensions.
* Using CDN-based image delivery.

For example, consider an original image:

```text
Original image:
Filename: product.jpg
Dimensions: 4000 × 3000
File size: 5 MB
```

A mobile device may only need:

```text
Optimized image:
Dimensions: 600 × 450
File size: 80 KB
```

The exact output size depends on image content, format, quality, and optimization settings.

Delivering appropriately sized images reduces unnecessary data transfer.

# 🗁 Understanding the Next.js Image Component

Next.js provides the `Image` component through `next/image`.

It extends the standard HTML image element with optimization-related functionality.

Import it:

```tsx
import Image from "next/image";
```

Basic example:

```tsx
// app/page.tsx

import Image from "next/image";

export default function HomePage() {
  return (
    <main>
      <h1>Welcome</h1>

      <Image
        src="/images/hero.jpg"
        alt="A beautiful landscape"
        width={1200}
        height={800}
      />
    </main>
  );
}
```

The image is loaded from the application's `public` directory.

```text
public/
└── images/
    └── hero.jpg
```

The browser accesses the image using:

```text
/images/hero.jpg
```

The `Image` component can generate optimized image variants when using the default Next.js image optimization loader.

# 🗁 Image Component vs HTML Image Element

Both approaches display images, but they provide different capabilities.

**HTML Image Element**

```tsx
<img
  src="/images/hero.jpg"
  alt="A beautiful landscape"
/>
```

**Next.js Image Component**

```tsx
import Image from "next/image";

<Image
  src="/images/hero.jpg"
  alt="A beautiful landscape"
  width={1200}
  height={800}
/>
```

Comparison:

| Feature | HTML `img` | Next.js `Image` |
| --- | --- | --- |
| Image display | Yes | Yes |
| Width and height | Supported | Supported |
| Automatic responsive candidates | Manual | Supported |
| Built-in optimization pipeline | No | Supported |
| Lazy loading | Browser-supported | Supported by default |
| Priority control | Browser APIs | Next.js preload options |
| Remote image configuration | No | Required for default loader |
| Layout shift prevention | Dimensions required | Dimensions or fill layout |

The HTML image element remains appropriate for many use cases.

Use Next.js `Image` when its optimization and responsive-image capabilities provide value.

# 🗁 Understanding Image Sources

The `Image` component supports local and remote image sources.

**Local Images from the Public Directory**

```tsx
<Image
  src="/images/logo.png"
  alt="Company logo"
  width={200}
  height={80}
/>
```

Directory structure:

```text
public/
└── images/
    ├── logo.png
    ├── hero.jpg
    └── product.webp
```

Files inside `public` are served directly from the application's root URL.

**Imported Local Images**

You can import images directly from the source directory.

```text
src/
├── app/
│   └── page.tsx
└── assets/
    └── logo.png
```

Example:

```tsx
import Image from "next/image";
import logo from "@/assets/logo.png";

export default function HomePage() {
  return (
    <Image
      src={logo}
      alt="Company logo"
    />
  );
}
```

Static image imports provide image metadata, including dimensions, so you do not need to specify `width` and `height` manually.

**Remote Images**

You can also display images hosted on external servers.

```tsx
<Image
  src="https://images.example.com/product.jpg"
  alt="Product image"
  width={800}
  height={600}
/>
```

With the default Next.js image optimization loader, remote image hosts must be configured.

# 🗁 Configuring Remote Image Hosts

Next.js uses `remotePatterns` to specify which remote image URLs are allowed.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "images.example.com",
        pathname: "/products/**",
      },
    ],
  },
};

export default nextConfig;
```

Now images matching this pattern can be used:

```tsx
<Image
  src="https://images.example.com/products/keyboard.jpg"
  alt="Mechanical keyboard"
  width={800}
  height={600}
/>
```

You can restrict remote sources using:

| Property | Purpose |
| --- | --- |
| `protocol` | Allowed protocol |
| `hostname` | Allowed domain |
| `port` | Allowed port |
| `pathname` | Allowed URL path |
| `search` | Allowed query string |

A more specific configuration reduces unnecessary access to unrelated remote image URLs.

Avoid allowing every remote hostname unless the application genuinely requires it.

# 🗁 Understanding Width and Height

The `width` and `height` properties define an image's intrinsic dimensions.

Example:

```tsx
<Image
  src="/images/banner.jpg"
  alt="Website banner"
  width={1600}
  height={600}
/>
```

These values help the browser calculate the image's aspect ratio before the image loads.

This reduces layout shifts.

The supplied dimensions do not necessarily determine the final rendered CSS size.

You can control the displayed size through CSS.

```tsx
<Image
  src="/images/banner.jpg"
  alt="Website banner"
  width={1600}
  height={600}
  className="w-full h-auto"
/>
```

For this example, the image scales to the available width while preserving its aspect ratio.

# 🗁 Responsive Images

Responsive images adapt to different screen sizes and display dimensions.

A desktop screen may need a large image, while a mobile screen needs a smaller version.

Next.js generates responsive image candidates and uses browser image-selection behavior.

Example:

```tsx
import Image from "next/image";

export default function Hero() {
  return (
    <Image
      src="/images/hero.jpg"
      alt="Mountain landscape"
      width={1600}
      height={900}
      sizes="(max-width: 768px) 100vw, 1200px"
      className="w-full h-auto"
    />
  );
}
```

The `sizes` property tells the browser approximately how much viewport width the image will occupy.

Common `sizes` values:

```tsx
// Full viewport width on mobile, half width on larger screens.
sizes="(max-width: 768px) 100vw, 50vw"
```

```tsx
// Full width on smaller screens, constrained on larger screens.
sizes="(max-width: 640px) 100vw, 1200px"
```

```tsx
// Approximately one-third of the viewport.
sizes="33vw"
```

Correct `sizes` values help the browser select an appropriate image candidate.

Without an appropriate `sizes` value, the browser may download a larger image than necessary for responsive layouts using `fill`.

# 🗁 Using the Fill Property

The `fill` property allows an image to occupy the dimensions of its parent container.

It is useful when the image should adapt to a container rather than use explicitly defined intrinsic dimensions.

Example:

```tsx
import Image from "next/image";

export default function Hero() {
  return (
    <div className="relative h-[400px] w-full">
      <Image
        src="/images/hero.jpg"
        alt="Mountain landscape"
        fill
        sizes="100vw"
        className="object-cover"
      />
    </div>
  );
}
```

Important requirements:

* The parent should establish the intended dimensions.
* The parent should use a positioning context such as `relative`.
* Use `object-fit` to control how the image fills the container.
* Provide `sizes` for responsive layouts.

Common `object-fit` values:

| Value | Behavior |
| --- | --- |
| `cover` | Fills the container and may crop |
| `contain` | Displays the complete image |
| `fill` | Stretches the image |
| `none` | Uses the image's intrinsic size |
| `scale-down` | Uses the smaller of `none` or `contain` |

# 🗁 Image Styling

The `Image` component accepts standard styling through `className` and `style`.

Example:

```tsx
<Image
  src="/images/profile.jpg"
  alt="User profile"
  width={300}
  height={300}
  className="rounded-full object-cover"
/>
```

With inline styles:

```tsx
<Image
  src="/images/product.jpg"
  alt="Product"
  width={500}
  height={500}
  style={{
    borderRadius: "12px",
    objectFit: "cover",
  }}
/>
```

You can use Tailwind CSS, CSS Modules, or ordinary CSS to style images.

# 🗁 Image Loading Strategies

Loading strategy determines when an image should be requested.

Different images have different performance requirements.

**Lazy Loading**

Lazy loading delays loading until an image is approaching the visible viewport.

Next.js `Image` uses lazy loading by default.

Example:

```tsx
<Image
  src="/images/product.jpg"
  alt="Product image"
  width={600}
  height={400}
/>
```

Lazy loading is useful for:

* Product catalogs.
* Long article pages.
* Image galleries.
* Below-the-fold content.
* Large collections of images.

**Eager Loading**

Eager loading requests an image immediately instead of waiting for lazy-loading conditions.

```tsx
<Image
  src="/images/hero.jpg"
  alt="Homepage hero"
  width={1600}
  height={900}
  loading="eager"
/>
```

Use eager loading only when the image needs to load early.

**Preloading Important Images**

An important image may be the Largest Contentful Paint element.

For such images, Next.js provides the `preload` property.

```tsx
<Image
  src="/images/hero.jpg"
  alt="Homepage hero"
  width={1600}
  height={900}
  preload
/>
```

Preloading requests the image earlier, which can improve loading performance when the image is a critical resource.

Use it selectively.

Do not preload every image.

For images that are not immediately important, retain lazy loading.

# 🗁 Understanding Image Quality

Image quality controls the compression level used by the default optimization pipeline.

Example:

```tsx
<Image
  src="/images/product.jpg"
  alt="Product image"
  width={800}
  height={600}
  quality={75}
/>
```

Higher quality generally produces larger files.

Lower quality generally produces smaller files.

The appropriate quality depends on:

* Image content.
* Display size.
* Visual importance.
* Image format.
* Network conditions.

The default quality is generally sufficient for many applications.

You can configure allowed quality values:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    qualities: [60, 75, 85, 95],
  },
};

export default nextConfig;
```

When a quality value is specified, it should be included in the configured allowed values in versions that enforce the quality allowlist.

# 🗁 Modern Image Formats

Different image formats provide different compression and compatibility characteristics.

| Format | Typical use |
| --- | --- |
| JPEG | Photographs |
| PNG | Transparency and graphics |
| WebP | General web images |
| AVIF | Highly compressed web images |
| SVG | Vector graphics and icons |
| GIF | Simple animations |

Next.js can negotiate optimized image formats using the browser's supported formats.

Configure formats:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    formats: ["image/avif", "image/webp"],
  },
};

export default nextConfig;
```

The image optimization pipeline selects an appropriate configured format based on browser support.

AVIF can provide smaller files than WebP in many cases, although the result depends on the image and encoding settings.

# 🗁 Understanding Image Optimization Configuration

Next.js provides several image configuration options.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    formats: ["image/avif", "image/webp"],

    deviceSizes: [
      640,
      750,
      828,
      1080,
      1200,
      1920,
    ],

    imageSizes: [
      32,
      48,
      64,
      96,
      128,
      256,
    ],

    minimumCacheTTL: 60,
  },
};

export default nextConfig;
```

Important configuration properties:

| Property | Description |
| --- | --- |
| `formats` | Preferred optimized output formats |
| `deviceSizes` | Responsive widths for larger layouts |
| `imageSizes` | Responsive widths for smaller images |
| `remotePatterns` | Allowed remote image sources |
| `qualities` | Allowed image quality values |
| `minimumCacheTTL` | Minimum image optimization cache lifetime |
| `unoptimized` | Disables the default image optimization process |

The exact available options and defaults can vary by Next.js version.

# 🗁 Disabling Image Optimization

Sometimes images should be served without going through the default Next.js optimization pipeline.

The `unoptimized` property disables optimization for an individual image.

```tsx
<Image
  src="/images/logo.svg"
  alt="Company logo"
  width={200}
  height={80}
  unoptimized
/>
```

You can also configure optimization globally:

```tsx
// next.config.ts

const nextConfig = {
  images: {
    unoptimized: true,
  },
};

export default nextConfig;
```

This can be useful when:

* Using an external image optimization service.
* Serving already optimized assets.
* Working with certain SVG assets.
* Using a custom image delivery pipeline.

Disabling optimization means you are responsible for delivering appropriately sized and efficient images.

# 🗁 Using Custom Image Loaders

A custom loader allows you to generate image URLs using an external image optimization service.

For example, an image CDN may support URL parameters for resizing and format selection.

Create a loader:

```tsx
// lib/image-loader.ts

import type { ImageLoaderProps } from "next/image";

export default function imageLoader({
  src,
  width,
  quality,
}: ImageLoaderProps) {
  const params = [
    `w=${width}`,
    `q=${quality || 75}`,
  ];

  return `https://cdn.example.com/${src}?${params.join("&")}`;
}
```

Use it:

```tsx
import Image from "next/image";
import imageLoader from "@/lib/image-loader";

export default function ProductImage() {
  return (
    <Image
      loader={imageLoader}
      src="products/keyboard.jpg"
      alt="Keyboard"
      width={800}
      height={600}
    />
  );
}
```

Alternatively, configure a global loader file:

```tsx
// next.config.ts

const nextConfig = {
  images: {
    loader: "custom",
    loaderFile: "./src/lib/image-loader.ts",
  },
};

export default nextConfig;
```

The loader must return a valid image URL for the requested source and width.

A custom loader does not automatically provide image optimization. The external service must implement the required transformations.

# 🗁 Handling SVG Images

SVG is a vector format commonly used for logos, icons, and illustrations.

Example:

```tsx
<Image
  src="/images/logo.svg"
  alt="Company logo"
  width={180}
  height={60}
/>
```

You can also use a standard image element:

```tsx
<img
  src="/images/logo.svg"
  alt="Company logo"
  width="180"
  height="60"
/>
```

SVG files are generally already scalable and do not benefit from raster resizing in the same way as JPEG, WebP, or AVIF images.

When working with SVG files, consider their source and security characteristics.

The `dangerouslyAllowSVG` option enables SVG handling through the default optimization endpoint and should only be enabled with appropriate security configuration.

# 🗁 Understanding Image Security

Remote images introduce security considerations.

The default image optimization endpoint fetches images from configured sources.

Restrict remote image access using `remotePatterns`.

Avoid unnecessarily broad patterns.

For SVG optimization, consider:

* Whether the source is trusted.
* Whether SVG content can contain active content.
* Whether the image should be served directly instead.
* Appropriate Content Security Policy settings.
* Appropriate response headers.

Example:

```tsx
// next.config.ts

const nextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "cdn.example.com",
        pathname: "/images/**",
      },
    ],
  },
};
```

For untrusted user-uploaded images, validate file types and contents before storing or serving them.

# 🗁 Image Optimization with External CDNs

Large applications often use dedicated image CDNs.

Examples include:

* Cloudinary.
* ImageKit.
* Imgix.
* Akamai Image Manager.

These services can provide:

* Automatic format selection.
* Responsive image resizing.
* Image compression.
* Cropping and transformations.
* Global CDN delivery.
* Image caching.

Example architecture:

```text
Next.js Application
       |
       v
Image URL
       |
       v
Image CDN
       |
       +---- Resize
       |
       +---- Compress
       |
       +---- Format Conversion
       |
       +---- Cache
       |
       v
Browser
```

A custom loader can integrate Next.js `Image` with an external image CDN.

Choose the optimization architecture based on application size, hosting environment, image volume, and infrastructure requirements.

# 🗁 Image Optimization and Static Export

The default Next.js image optimization service requires a server capable of processing image requests.

For applications using static export:

```tsx
// next.config.ts

const nextConfig = {
  output: "export",

  images: {
    unoptimized: true,
  },
};

export default nextConfig;
```

Alternatively, configure a custom image loader backed by an external image service.

Static hosting does not automatically provide the default Next.js image optimization endpoint.

# 🗁 Common Image Optimization Mistakes

**Using oversized source images**

Uploading a 5000-pixel image for a small thumbnail wastes bandwidth.

**Ignoring dimensions**

Images without reserved layout space can cause layout shifts.

**Using `fill` without a positioned parent**

The image may not occupy the intended layout area.

**Forgetting `sizes`**

Responsive images may download unnecessarily large candidates.

**Preloading every image**

Excessive preloading competes with other critical resources.

**Using low-quality images**

Aggressive compression can produce visible artifacts.

**Allowing every remote hostname**

Overly broad remote image configuration increases unnecessary exposure.

**Using `unoptimized` everywhere**

This removes the benefits of the default optimization pipeline.

**Ignoring mobile performance**

Large desktop images can be expensive on mobile networks.

**Optimizing only the file format**

Format selection alone does not replace correct sizing, compression, and loading strategies.

# 🗁 Best Practices

* Prefer `next/image` for application images when its features are beneficial.
* Use descriptive `alt` text.
* Provide intrinsic dimensions or use `fill` with a properly sized parent.
* Configure remote image hosts explicitly.
* Use responsive `sizes` values.
* Prefer modern image formats when supported.
* Choose an appropriate quality level.
* Allow lazy loading for below-the-fold images.
* Preload only genuinely critical images.
* Avoid serving unnecessarily large source images.
* Use external image CDNs when they fit the infrastructure.
* Test image delivery on mobile networks.
* Monitor LCP and layout shifts.
* Keep image assets organized and consistently named.

# 🗁 Practical Exercises

**Exercise: Display Local Images**

* Create a `public/images` directory.
* Add several image files.
* Display them using `next/image`.
* Set width, height, and alt text.

**Exercise: Display Remote Images**

* Configure `remotePatterns`.
* Load an image from an approved external domain.
* Test an unapproved domain.
* Verify that the configuration behaves as expected.

**Exercise: Build a Responsive Hero**

* Create a hero image.
* Use `fill`.
* Configure the parent container.
* Add `object-cover`.
* Configure responsive `sizes`.
* Test different viewport sizes.

**Exercise: Build a Product Gallery**

* Create a collection of product images.
* Display them in a responsive grid.
* Use appropriate dimensions.
* Lazy-load offscreen images.
* Test image loading performance.

**Exercise: Compare Image Formats**

* Prepare JPEG, WebP, and AVIF versions of an image.
* Compare file sizes.
* Compare visual quality.
* Observe browser format negotiation.

**Exercise: Configure Image Optimization**

* Configure `formats`.
* Configure `deviceSizes`.
* Configure `imageSizes`.
* Configure remote image patterns.
* Test the generated image requests.

**Exercise: Integrate an Image CDN**

* Select an image CDN.
* Configure a custom loader.
* Generate resized image URLs.
* Test quality and format parameters.
* Compare CDN delivery with the default Next.js optimizer.

**Exercise: Analyze Image Performance**

* Open browser developer tools.
* Inspect image network requests.
* Compare transferred file sizes.
* Check responsive image candidates.
* Measure LCP and layout shifts.
* Identify unnecessary image downloads.

# 🗁 Key Takeaways

* Image optimization improves loading performance and reduces bandwidth consumption.
* Next.js provides the `Image` component through `next/image`.
* Local images can be served from `public` or imported from source files.
* Remote image hosts must be configured when using the default optimizer.
* Width and height help reserve layout space and prevent layout shifts.
* `fill` allows images to adapt to their parent containers.
* The `sizes` property helps browsers select appropriate responsive image candidates.
* Lazy loading is useful for offscreen images.
* Preloading should be reserved for important images.
* AVIF and WebP can reduce image file sizes.
* Custom loaders integrate external image optimization services.
* Static exports require an alternative image optimization strategy.
* Correct sizing, compression, loading, and delivery should work together for effective image optimization.
