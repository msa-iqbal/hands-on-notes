# Image Optimization in Next.js

Images are often among the largest resources downloaded by a web application.

Unoptimized images can increase page loading time, consume unnecessary bandwidth, and negatively affect Core Web Vitals.

Next.js provides built-in image optimization through the `next/image` component.

It helps developers deliver appropriately sized images, modern image formats, responsive image resources, and improved loading behavior.

This document covers image optimization techniques and how to implement them in Next.js applications.

# 🗁 Why Image Optimization Matters

Images can significantly affect frontend performance.

Common image-related problems include:

* Large image file sizes.
* Incorrect image dimensions.
* Images larger than their displayed dimensions.
* Unnecessary image downloads.
* Slow image delivery.
* Layout shifts while images load.
* Poor image quality after compression.
* Images that are not optimized for mobile devices.

For example, displaying a 4000 × 3000 image inside a 300 × 200 card wastes bandwidth if the browser downloads the original image unnecessarily.

Image optimization aims to deliver an appropriate image for the actual display requirements.

# 🗁 Image Formats

Different image formats have different characteristics.

| Format | Characteristics | Common usage |
| --- | --- | --- |
| JPEG | Lossy compression, widely supported | Photographs |
| PNG | Lossless compression, transparency | Graphics and screenshots |
| WebP | Modern lossy and lossless compression | General web images |
| AVIF | Efficient modern compression | Photographs and complex images |
| SVG | Vector-based graphics | Icons and logos |
| GIF | Animated raster images | Simple animations |

**JPEG**

JPEG is commonly used for photographs and images containing many colors.

Advantages:

* Broad browser support.
* Good compression for photographs.
* Suitable for photographic content.

Disadvantages:

* Lossy compression.
* Does not support transparency.

**PNG**

PNG is useful for graphics requiring lossless compression or transparency.

Advantages:

* Lossless compression.
* Supports transparent backgrounds.
* Suitable for screenshots and interface graphics.

Disadvantages:

* Can produce large files for photographs.

**WebP**

WebP is a modern image format supporting lossy and lossless compression.

Advantages:

* Often smaller than comparable JPEG or PNG files.
* Supports transparency.
* Supports animation.

**AVIF**

AVIF can provide excellent compression efficiency.

Advantages:

* Often produces smaller images at comparable visual quality.
* Supports transparency.
* Supports HDR and other advanced image features.

Disadvantages:

* Encoding can be computationally expensive.
* Browser and tooling compatibility should be considered for the intended audience.

**SVG**

SVG stores graphics as vector instructions rather than fixed-resolution pixels.

Advantages:

* Scales without pixelation.
* Usually efficient for simple icons and logos.
* Can be styled and manipulated.

Disadvantages:

* Complex SVG files can become large.
* Untrusted SVG files can contain potentially unsafe content.

# 🗁 The Next.js Image Component

Next.js provides the `Image` component from `next/image`.

It extends the standard HTML image element with additional optimization features.

Import it:

```tsx
import Image from "next/image";
```

Basic example:

```tsx
import Image from "next/image";

export default function ProductPage() {
  return (
    <main>
      <Image
        src="/products/laptop.webp"
        alt="Laptop computer"
        width={800}
        height={600}
      />
    </main>
  );
}
```

Important properties:

| Property | Purpose |
| --- | --- |
| `src` | Image source |
| `alt` | Alternative text |
| `width` | Image intrinsic width |
| `height` | Image intrinsic height |
| `fill` | Makes the image fill its positioned parent |
| `sizes` | Describes the expected rendered width |
| `priority` | Legacy loading-priority property in older Next.js versions |
| `preload` | Preloads an important image in supported versions |
| `quality` | Controls output image quality |
| `placeholder` | Controls the loading placeholder |
| `loading` | Controls lazy or eager loading |

The `Image` component uses the configured image optimization pipeline for supported image sources.

# 🗁 Local Images

Local images can be stored inside the `public` directory.

Example structure:

```text
public/
├── images/
│   ├── logo.png
│   ├── laptop.webp
│   └── banner.jpg
│
└── products/
    ├── phone.webp
    └── tablet.webp
```

Reference these images using paths relative to the public directory.

```tsx
import Image from "next/image";

export default function HomePage() {
  return (
    <main>
      <Image
        src="/images/logo.png"
        alt="Company logo"
        width={200}
        height={80}
      />
    </main>
  );
}
```

The URL `/images/logo.png` maps to `public/images/logo.png`.

You do not include `/public` in the URL.

# 🗁 Imported Static Images

Next.js also supports importing static image files directly.

Example:

```text
src/
├── app/
│   └── page.tsx
└── assets/
    └── product.webp
```

Import the image:

```tsx
import Image from "next/image";
import productImage from "@/assets/product.webp";

export default function ProductPage() {
  return (
    <Image
      src={productImage}
      alt="Product image"
    />
  );
}
```

Static image imports provide image metadata, including intrinsic dimensions.

This makes them useful when image dimensions are known at build time.

# 🗁 Remote Images

Images can also be loaded from external image hosting services.

For example:

```tsx
import Image from "next/image";

export default function ProfilePage() {
  return (
    <Image
      src="https://images.example.com/profile.jpg"
      alt="User profile"
      width={400}
      height={400}
    />
  );
}
```

Remote image sources must be configured in `next.config.ts` when using the default Next.js image optimizer.

Example:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "images.example.com",
        pathname: "/**",
      },
    ],
  },
};

export default nextConfig;
```

The `remotePatterns` configuration restricts which remote image URLs the optimizer can process.

Avoid allowing unrestricted remote hosts.

# 🗁 Responsive Images

Responsive images allow the browser to select an appropriate image resource based on the available display space and device characteristics.

For example:

* Mobile devices may need smaller images.
* Tablets may need medium-sized images.
* Desktop displays may need larger images.

The `sizes` property helps the browser select an appropriate generated image.

Example:

```tsx
import Image from "next/image";

export default function ProductCard() {
  return (
    <Image
      src="/products/laptop.webp"
      alt="Laptop"
      width={1200}
      height={900}
      sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 25vw"
      style={{
        width: "100%",
        height: "auto",
      }}
    />
  );
}
```

Explanation:

```text
(max-width: 640px) 100vw
```

The image occupies the full viewport width on small screens.

```text
(max-width: 1024px) 50vw
```

The image occupies approximately half the viewport width on medium screens.

```text
25vw
```

The image occupies approximately one-quarter of the viewport width on larger screens.

The `sizes` value should describe the actual rendered layout.

Incorrect `sizes` values can cause browsers to download images that are unnecessarily large.

# 🗁 Image Fill

The `fill` property allows an image to fill its parent container.

It is useful when the image dimensions depend on the layout rather than fixed width and height values.

Example:

```tsx
import Image from "next/image";

export default function Banner() {
  return (
    <div
      style={{
        position: "relative",
        width: "100%",
        height: "400px",
      }}
    >
      <Image
        src="/images/banner.jpg"
        alt="Mountain landscape"
        fill
        sizes="100vw"
        style={{
          objectFit: "cover",
        }}
      />
    </div>
  );
}
```

Important points:

* The parent should establish a positioned containing block.
* The parent must have a defined layout size.
* `objectFit: "cover"` fills the container while preserving image proportions.
* Some image content may be cropped.

Common `object-fit` values:

| Value | Behavior |
| --- | --- |
| `cover` | Fills the container and may crop |
| `contain` | Displays the complete image without cropping |
| `fill` | Stretches the image to the container |
| `none` | Uses the image's intrinsic dimensions |
| `scale-down` | Uses the smaller of `none` and `contain` |

# 🗁 Image Loading Strategies

Images should load according to their importance and position in the page.

Next.js uses lazy loading by default for eligible images.

**Lazy loading**

Lazy loading delays downloading an image until it approaches the viewport.

Example:

```tsx
<Image
  src="/images/gallery.webp"
  alt="Gallery image"
  width={800}
  height={600}
  loading="lazy"
/>
```

Useful for:

* Images below the fold.
* Product galleries.
* Long article pages.
* Secondary content.
* Large collections of images.

**Eager loading**

Eager loading requests an image immediately rather than waiting for it to approach the viewport.

```tsx
<Image
  src="/images/hero.webp"
  alt="Homepage hero"
  width={1600}
  height={900}
  loading="eager"
/>
```

Use it selectively for images that should be requested immediately.

**Preloading important images**

For a prominent LCP image, supported Next.js versions provide the `preload` property.

```tsx
<Image
  src="/images/hero.webp"
  alt="Homepage hero"
  width={1600}
  height={900}
  preload
/>
```

Preloading should be reserved for images that are genuinely important to the initial viewport.

Do not preload multiple unnecessary images because excessive preloading can compete for network bandwidth.

# 🗁 Image Quality

The `quality` property controls the quality of the optimized image.

Example:

```tsx
<Image
  src="/images/product.jpg"
  alt="Product"
  width={800}
  height={600}
  quality={75}
/>
```

Higher quality generally produces larger files.

Lower quality generally produces smaller files.

Choose an appropriate quality based on the image content and visual requirements.

Avoid applying the same quality setting blindly to every image.

# 🗁 Placeholder Images

Next.js supports placeholders while optimized images load.

A blurred placeholder can improve perceived loading experience.

Example:

```tsx
import Image from "next/image";

export default function ProductImage() {
  return (
    <Image
      src="/images/product.webp"
      alt="Product"
      width={800}
      height={600}
      placeholder="blur"
      blurDataURL="data:image/jpeg;base64,/9j/4AAQSk..."
    />
  );
}
```

The example's shortened Base64 value is illustrative and must be replaced with a valid complete image data URL.

For imported static images, Next.js can often provide blur metadata automatically when available.

Other placeholder options include:

* `empty`: No special placeholder.
* `blur`: Displays a blurred placeholder until the image loads.

Placeholders improve perceived loading behavior but do not reduce the actual time required to download an image.

# 🗁 Image Optimization Configuration

The `images` configuration in `next.config.ts` controls image optimization behavior.

Example:

```ts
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
      16,
      32,
      48,
      64,
      96,
      128,
      256,
      384,
    ],

    minimumCacheTTL: 60,
  },
};

export default nextConfig;
```

Important options:

| Option | Purpose |
| --- | --- |
| `formats` | Preferred output formats |
| `deviceSizes` | Widths generated for responsive images |
| `imageSizes` | Widths for smaller image layouts |
| `remotePatterns` | Allowed remote image sources |
| `minimumCacheTTL` | Minimum optimizer cache lifetime in seconds |
| `unoptimized` | Disables the default optimization process |

The browser's supported formats and the configured formats determine which optimized format is delivered.

The image optimizer may need additional infrastructure or a custom loader when deploying to environments that do not support the default optimization service.

# 🗁 Custom Image Loaders

A custom loader allows an external image service to generate optimized image URLs.

This is useful when using services such as:

* Cloudinary.
* Imgix.
* ImageKit.
* A custom image CDN.

Example:

```ts
import type { ImageLoaderProps } from "next/image";

export default function imageLoader({
  src,
  width,
  quality,
}: ImageLoaderProps) {
  const params = [
    `w=${width}`,
    `q=${quality ?? 75}`,
    "auto=format",
  ];

  return `https://images.example.com/${src}?${params.join("&")}`;
}
```

Use the loader:

```tsx
import Image from "next/image";
import imageLoader from "@/lib/image-loader";

export default function ProductImage() {
  return (
    <Image
      loader={imageLoader}
      src="products/laptop.jpg"
      alt="Laptop"
      width={800}
      height={600}
    />
  );
}
```

The URL format and parameters must match the actual image service API.

A custom loader delegates image transformation to that service rather than relying on the default Next.js image optimizer.

# 🗁 Native img vs Next.js Image

The standard HTML `img` element and Next.js `Image` component serve different use cases.

| Feature | HTML `img` | Next.js `Image` |
| --- | --- | --- |
| Native browser support | Yes | Built on HTML image behavior |
| Automatic optimization | No | Supported by default optimizer |
| Responsive image generation | Manual | Supported |
| Lazy loading | Browser-supported | Enabled by default for eligible images |
| Remote host configuration | Not required | Required for default remote optimization |
| Image loader | Manual | Configurable |
| Intrinsic dimensions | Manual or intrinsic metadata | Required for remote/static sizing unless using `fill` |

Use the standard `img` element when the Next.js optimization pipeline is unnecessary or unsuitable.

For example, externally managed image URLs or special cases may benefit from direct browser loading.

# 🗁 Background Images

CSS background images are useful for decorative images and visual effects.

Example:

```tsx
export default function Hero() {
  return (
    <section className="hero">
      <h1>Welcome to Our Website</h1>
    </section>
  );
}
```

```css
.hero {
  min-height: 400px;

  background-image: url("/images/hero.webp");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
```

Background images do not receive the same automatic image optimization behavior as `next/image`.

For important content images, prefer the Image component when its features are appropriate.

For decorative backgrounds, CSS backgrounds are often suitable.

# 🗁 Image Security

Image optimization also has security considerations.

Best practices:

* Restrict remote image hosts using `remotePatterns`.
* Avoid unrestricted remote image sources.
* Validate uploaded image types.
* Enforce upload size limits.
* Store uploaded files outside executable application paths.
* Use trusted image processing services.
* Avoid trusting file extensions alone.
* Sanitize or reject unsafe SVG uploads.
* Protect private images with appropriate authorization.
* Avoid exposing sensitive information through public image URLs.

An image URL is not automatically private simply because it is difficult to guess.

Private images require an appropriate authorization or signed-URL strategy.

# 🗁 Common Image Optimization Mistakes

**Using unnecessarily large images**

Downloading a very large image for a small card wastes bandwidth.

**Missing dimensions**

Images without reserved layout space can cause layout shifts.

**Lazy-loading the LCP image**

This can delay the largest visible content element.

**Preloading too many images**

Excessive preloading competes with other important resources.

**Incorrect `sizes` values**

The browser may download a larger image than the layout requires.

**Using background images for important content**

Important images may be harder to optimize and may lack meaningful alternative text.

**Ignoring image quality**

Over-compressed images can look poor, while unnecessarily high quality increases transfer size.

**Allowing unrestricted remote sources**

This can create unwanted resource usage and security concerns.

# 🗁 Image Optimization Best Practices

* Use `next/image` for content images where appropriate.
* Prefer modern image formats when supported by your delivery pipeline.
* Resize images according to their display dimensions.
* Provide meaningful alternative text.
* Reserve image space to prevent layout shifts.
* Use `sizes` for responsive layouts.
* Lazy-load images below the fold.
* Prioritize only important above-the-fold images.
* Use placeholders where they improve perceived loading.
* Restrict remote image sources.
* Use a suitable image CDN for large image-heavy applications.
* Optimize original uploads rather than relying exclusively on runtime transformation.
* Measure image transfer size and loading performance.
* Test images across mobile and desktop viewports.

# 🗁 Practical Exercises

**Exercise: Optimize local images**

* Add several large images to the `public` directory.
* Display them using `next/image`.
* Set appropriate dimensions.
* Compare the optimized output with the original files.

**Exercise: Build a responsive product gallery**

* Create a product gallery.
* Display images using responsive layouts.
* Configure `sizes`.
* Test on mobile and desktop.
* Inspect which image widths are downloaded.

**Exercise: Implement image loading strategies**

* Add a hero image.
* Add several below-the-fold images.
* Configure an appropriate loading strategy.
* Test network requests.
* Compare LCP behavior.

**Exercise: Configure remote images**

* Add a remote image host.
* Configure `remotePatterns`.
* Display remote images.
* Test invalid and unauthorized image hosts.

**Exercise: Integrate an image CDN**

* Choose an image service.
* Configure a custom loader.
* Request different image widths.
* Compare file sizes and quality.
* Evaluate delivery performance.

**Exercise: Improve Core Web Vitals**

* Identify the LCP image.
* Check whether it is unnecessarily lazy-loaded.
* Optimize its dimensions and format.
* Prevent image-related layout shifts.
* Measure performance again.

# 🗁 Key Takeaways

* Images can significantly affect page loading performance.
* Next.js provides the `Image` component for image optimization.
* Local images can be served from the `public` directory or imported as static assets.
* Remote image sources require configuration when using the default optimizer.
* Responsive images use `sizes` to help browsers select appropriate resources.
* The `fill` property is useful for container-based image layouts.
* Lazy loading is suitable for images outside the initial viewport.
* Important LCP images should not be unnecessarily lazy-loaded.
* Image placeholders improve perceived loading but do not reduce download time.
* Custom loaders integrate external image optimization services.
* Image security requires controlling sources, uploads, and access to private resources.
* Effective image optimization improves bandwidth usage, loading performance, and visual stability.
