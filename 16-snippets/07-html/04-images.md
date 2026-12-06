# HTML Images

HTML images allow developers to display photographs, illustrations, icons, diagrams, logos, and other visual content on web pages.

The `<img>` element embeds an image into an HTML document. It is a void element, meaning it does not have a closing tag.

Images can improve communication, explain complex concepts, establish visual identity, and enhance the user experience. However, they should be implemented with attention to accessibility, performance, responsiveness, and image formats.

# 🗁 Basic Image Element

The `<img>` element uses the `src` attribute to specify an image resource and the `alt` attribute to provide alternative text.

```html
<img src="images/photo.jpg" alt="A beautiful landscape">
```

Attributes:

| Attribute | Purpose |
|---|---|
| `src` | Specifies the image URL or file path |
| `alt` | Provides alternative text |
| `width` | Specifies the image width |
| `height` | Specifies the image height |
| `loading` | Controls when the browser loads the image |
| `decoding` | Provides an image decoding hint |
| `fetchpriority` | Provides a fetch priority hint |
| `srcset` | Defines multiple image sources for different display conditions |
| `sizes` | Describes the expected rendered image size |
| `crossorigin` | Configures CORS behavior for image requests |
| `referrerpolicy` | Controls referrer information sent with the request |
| `usemap` | Associates the image with a client-side image map |
| `ismap` | Indicates that the image is a server-side image map |

# 🗁 Image Source with src

The `src` attribute specifies the location of an image.

**Relative path**

```html
<img src="images/logo.png" alt="Company logo">
```

**Image in the same directory**

```html
<img src="logo.png" alt="Company logo">
```

**Image in a parent directory**

```html
<img src="../images/photo.jpg" alt="Landscape">
```

**Root-relative path**

```html
<img src="/assets/images/banner.jpg" alt="Website banner">
```

**External image URL**

```html
<img
    src="https://example.com/images/photo.jpg"
    alt="Example photograph"
>
```

The image must be accessible to the browser. Incorrect paths, missing files, network restrictions, or server errors can prevent an image from loading.

# 🗁 Alternative Text with alt

The `alt` attribute provides a textual alternative to an image.

```html
<img
    src="images/developer.jpg"
    alt="A software developer working at a computer"
>
```

Alternative text is important for:

* Screen reader users.
* Users with images disabled.
* Situations where an image cannot load.
* Search engines and other tools interpreting image content.

Write alternative text according to the image's purpose and context.

**Descriptive image**

```html
<img
    src="images/server-room.jpg"
    alt="Server racks installed in a climate-controlled server room"
>
```

**Informative chart**

```html
<img
    src="images/network-diagram.png"
    alt="Network diagram showing a router connected to three switches"
>
```

**Decorative image**

```html
<img src="images/decoration.png" alt="">
```

Use an empty `alt` attribute when an image is purely decorative and does not provide meaningful information.

Do not omit the `alt` attribute. An omitted attribute and an empty attribute have different accessibility implications.

# 🗁 Writing Effective Alternative Text

Good alternative text describes the relevant information or function of an image.

Avoid unnecessary phrases such as:

* "Image of..."
* "Picture of..."
* "Photo showing..."

These phrases are usually redundant because assistive technologies already identify the element as an image.

Poor example:

```html
<img src="team.jpg" alt="Image of people">
```

Better example:

```html
<img
    src="team.jpg"
    alt="Four developers collaborating around a conference table"
>
```

For an image containing important information, provide an equivalent textual explanation in the surrounding content when the information is too complex for a short alternative description.

# 🗁 Image Width and Height

The `width` and `height` attributes specify an image's intrinsic display dimensions in CSS pixels.

```html
<img
    src="images/banner.jpg"
    alt="Website banner"
    width="1200"
    height="400"
>
```

Specifying both dimensions helps the browser reserve space before the image loads, reducing unexpected layout shifts.

These attributes do not necessarily represent the physical pixel dimensions of the image file. They establish the intended aspect ratio and default rendered dimensions.

# 🗁 Responsive Image Styling

CSS can make images adapt to the available container width.

```html
<img
    class="responsive-image"
    src="images/photo.jpg"
    alt="Mountain landscape"
    width="1200"
    height="800"
>
```

```css
.responsive-image {
    max-width: 100%;
    height: auto;
    display: block;
}
```

Important properties:

| Property | Purpose |
|---|---|
| `max-width: 100%` | Prevents the image from exceeding its container width |
| `height: auto` | Preserves the image's aspect ratio |
| `display: block` | Removes the default inline-image baseline spacing behavior |

This is a common responsive image pattern.

# 🗁 Image Object Fit

The `object-fit` CSS property controls how an image fits inside its defined container.

```html
<img
    class="profile-image"
    src="images/profile.jpg"
    alt="Developer profile photograph"
>
```

```css
.profile-image {
    width: 250px;
    height: 250px;
    object-fit: cover;
}
```

Common values:

| Value | Behavior |
|---|---|
| `fill` | Stretches the image to fill the container, potentially distorting it |
| `contain` | Fits the entire image inside the container |
| `cover` | Fills the container while preserving aspect ratio, potentially cropping |
| `none` | Displays the image at its intrinsic size |
| `scale-down` | Uses the smaller result of `none` or `contain` |

Example:

```css
.image-cover {
    width: 300px;
    height: 200px;
    object-fit: cover;
}

.image-contain {
    width: 300px;
    height: 200px;
    object-fit: contain;
    background: #f1f5f9;
}
```

# 🗁 Object Position

The `object-position` property controls the position of an image within its container.

```css
.profile-image {
    width: 300px;
    height: 300px;
    object-fit: cover;
    object-position: center top;
}
```

Other examples:

```css
.image-left {
    object-position: left center;
}

.image-right {
    object-position: right center;
}

.image-custom {
    object-position: 60% 30%;
}
```

This is useful when an image is cropped using `object-fit: cover` and the important subject needs to remain visible.

# 🗁 Image Dimensions and Aspect Ratio

An image's aspect ratio describes the relationship between its width and height.

\[
\text{Aspect Ratio} = \frac{\text{Width}}{\text{Height}}
\]

Common aspect ratios:

| Ratio | Typical use |
|---|---|
| 1:1 | Profile images and product thumbnails |
| 4:3 | Traditional photographs |
| 3:2 | Photography |
| 16:9 | Video thumbnails and banners |
| 21:9 | Wide banners and cinematic visuals |

Example:

```css
.thumbnail {
    width: 100%;
    aspect-ratio: 16 / 9;
    object-fit: cover;
}
```

The CSS `aspect-ratio` property can establish a preferred ratio for an image container.

# 🗁 Image Alignment

CSS controls image alignment and positioning.

**Center an image**

```html
<img class="center-image" src="images/photo.jpg" alt="Landscape">
```

```css
.center-image {
    display: block;
    width: 300px;
    margin-inline: auto;
}
```

**Align an image to the right**

```css
.right-image {
    display: block;
    margin-inline-start: auto;
}
```

**Align text around an image**

```html
<img class="article-image" src="images/office.jpg" alt="Modern office">

<p>
    A modern office environment supports collaboration and productivity.
    This paragraph flows around the image.
</p>
```

```css
.article-image {
    float: left;
    width: 220px;
    margin: 0 1rem 1rem 0;
}
```

For modern page layouts, CSS Flexbox and Grid are generally preferable to floats.

# 🗁 Image as a Figure

The `<figure>` element represents self-contained content, such as an image, illustration, diagram, or code example.

The `<figcaption>` element provides a caption for its parent `<figure>`.

```html
<figure>
    <img
        src="images/network-topology.png"
        alt="Network topology showing a router connected to multiple switches"
    >

    <figcaption>
        Figure: Basic network topology.
    </figcaption>
</figure>
```

A figure can contain more than one image or other related content.

```html
<figure>
    <img src="images/frontend.png" alt="Frontend architecture diagram">

    <figcaption>
        Frontend application architecture.
    </figcaption>
</figure>
```

Basic styling:

```css
figure {
    margin: 1.5rem 0;
}

figure img {
    display: block;
    max-width: 100%;
    height: auto;
}

figcaption {
    margin-top: 0.5rem;
    color: #64748b;
    font-size: 0.9rem;
}
```

# 🗁 Image Loading Strategies

Images can consume significant bandwidth, especially on image-heavy websites.

The `loading` attribute provides a browser hint about when to load an image.

**Eager loading**

```html
<img
    src="images/hero.jpg"
    alt="Homepage hero image"
    loading="eager"
>
```

The browser loads the image without applying lazy-loading behavior.

**Lazy loading**

```html
<img
    src="images/article-photo.jpg"
    alt="Article photograph"
    loading="lazy"
>
```

The browser can defer loading until the image approaches the visible viewport.

Recommended usage:

* Use eager loading for important above-the-fold images.
* Consider lazy loading for images lower down the page.
* Avoid lazy loading the primary Largest Contentful Paint image.
* Let the browser determine an appropriate loading distance.

# 🗁 Image Decoding

The `decoding` attribute provides a hint about how the browser should decode an image.

```html
<img
    src="images/photo.jpg"
    alt="Landscape"
    decoding="async"
>
```

Common values:

| Value | Meaning |
|---|---|
| `sync` | Requests synchronous decoding |
| `async` | Requests asynchronous decoding |
| `auto` | Allows the browser to choose |

For many non-critical images, `decoding="async"` is a reasonable hint. The browser ultimately controls its decoding strategy.

# 🗁 Image Fetch Priority

The `fetchpriority` attribute provides a relative priority hint for fetching an image.

```html
<img
    src="images/hero.jpg"
    alt="Homepage hero image"
    fetchpriority="high"
>
```

Supported values:

| Value | Purpose |
|---|---|
| `high` | Indicates higher fetch priority |
| `low` | Indicates lower fetch priority |
| `auto` | Lets the browser decide |

Use high priority selectively for an important image that should load early.

Avoid assigning high priority to every image because doing so removes the usefulness of prioritization.

# 🗁 Responsive Images with srcset

The `srcset` attribute provides multiple image resources for the browser to choose from.

It can use width descriptors or density descriptors.

**Width descriptors**

```html
<img
    src="images/photo-800.jpg"
    srcset="
        images/photo-400.jpg 400w,
        images/photo-800.jpg 800w,
        images/photo-1200.jpg 1200w
    "
    sizes="(max-width: 600px) 100vw, 800px"
    alt="Mountain landscape"
    width="1200"
    height="800"
>
```

The `w` descriptor specifies the intrinsic width of each image resource in CSS pixels.

The browser considers:

* Available image candidates.
* The `sizes` value.
* Device pixel ratio.
* Network and browser preferences.

**Density descriptors**

```html
<img
    src="images/logo-1x.png"
    srcset="
        images/logo-1x.png 1x,
        images/logo-2x.png 2x,
        images/logo-3x.png 3x
    "
    alt="Company logo"
    width="200"
    height="60"
>
```

Density descriptors are useful for providing higher-resolution versions of the same image for displays with different pixel densities.

Do not mix width descriptors and density descriptors within the same `srcset`.

# 🗁 Understanding sizes

The `sizes` attribute describes the expected rendered width of an image under different media conditions.

```html
<img
    src="images/article-800.jpg"
    srcset="
        images/article-400.jpg 400w,
        images/article-800.jpg 800w,
        images/article-1200.jpg 1200w
    "
    sizes="
        (max-width: 600px) 100vw,
        (max-width: 1000px) 80vw,
        800px
    "
    alt="Article illustration"
    width="1200"
    height="800"
>
```

The browser uses the size information along with the available candidates to select a suitable image.

Common size expressions:

| Expression | Meaning |
|---|---|
| `100vw` | Entire viewport width |
| `50vw` | Half the viewport width |
| `800px` | A fixed rendered width |
| `(max-width: 600px) 100vw` | Full viewport width when the viewport is at most 600px wide |

The `sizes` attribute does not itself resize an image. CSS controls the rendered dimensions.

# 🗁 Art Direction with Picture

The `<picture>` element allows developers to provide different image resources for different display conditions.

This is called art direction.

```html
<picture>
    <source
        media="(max-width: 600px)"
        srcset="images/mobile-banner.jpg"
    >

    <source
        media="(min-width: 601px)"
        srcset="images/desktop-banner.jpg"
    >

    <img
        src="images/desktop-banner.jpg"
        alt="A mountain landscape at sunrise"
        width="1200"
        height="600"
    >
</picture>
```

The browser evaluates the `<source>` elements and selects an appropriate resource. The `<img>` element provides the fallback and alternative text.

Use `<picture>` when different crops or compositions are required for different viewport sizes.

# 🗁 Image Format Selection with Picture

The `<picture>` element can provide multiple image formats.

```html
<picture>
    <source
        srcset="images/photo.avif"
        type="image/avif"
    >

    <source
        srcset="images/photo.webp"
        type="image/webp"
    >

    <img
        src="images/photo.jpg"
        alt="Mountain landscape"
        width="1200"
        height="800"
    >
</picture>
```

The browser selects the first supported source.

The `<img>` element remains necessary because it provides the fallback image and alternative text.

# 🗁 Common Image Formats

Different image formats have different characteristics.

| Format | Typical use | Characteristics |
|---|---|---|
| JPEG / JPG | Photographs | Lossy compression, broad compatibility |
| PNG | Graphics and transparency | Lossless compression |
| GIF | Simple animations | Limited color palette |
| SVG | Logos and vector graphics | Resolution-independent vector format |
| WebP | Photographs and web graphics | Supports lossy and lossless compression |
| AVIF | Modern photographs and graphics | Efficient compression with broad modern-browser support |
| ICO | Favicons and icons | Commonly used for browser icons |

Format selection depends on image content, browser support requirements, quality, and file size.

# 🗁 JPEG Images

JPEG is commonly used for photographs and complex images.

```html
<img
    src="images/landscape.jpg"
    alt="Mountain landscape"
    width="1200"
    height="800"
>
```

Characteristics:

* Uses lossy compression.
* Suitable for photographs.
* Does not support transparency.
* Can produce smaller files at reduced quality.

Avoid repeatedly re-encoding JPEG images because repeated lossy compression can reduce image quality.

# 🗁 PNG Images

PNG supports lossless compression and transparency.

```html
<img
    src="images/logo.png"
    alt="Company logo"
    width="240"
    height="80"
>
```

Useful for:

* Logos.
* Interface screenshots.
* Diagrams.
* Graphics requiring transparent backgrounds.

PNG files can be larger than modern compressed image formats for photographic content.

# 🗁 GIF Images

GIF supports simple animation and a limited color palette.

```html
<img
    src="images/loading.gif"
    alt="Loading animation"
    width="100"
    height="100"
>
```

GIF is useful for simple legacy animations, but modern alternatives may offer better compression and visual quality.

Consider motion accessibility and user preferences when displaying animated content.

# 🗁 SVG Images

SVG is a vector image format based on XML.

SVG graphics can scale without losing visual sharpness.

```html
<img
    src="images/logo.svg"
    alt="Company logo"
    width="200"
    height="80"
>
```

SVG is suitable for:

* Logos.
* Icons.
* Diagrams.
* Illustrations.
* Scalable interface graphics.

An SVG can also be embedded directly into HTML:

```html
<svg
    xmlns="http://www.w3.org/2000/svg"
    width="200"
    height="100"
    viewBox="0 0 200 100"
    role="img"
    aria-labelledby="logo-title"
>
    <title id="logo-title">Example Logo</title>

    <rect
        x="10"
        y="10"
        width="180"
        height="80"
        rx="12"
        fill="#2563eb"
    >

    </rect>

    <text
        x="100"
        y="58"
        text-anchor="middle"
        fill="white"
        font-size="20"
    >
        Example
    </text>
</svg>
```

For a decorative inline SVG, use `aria-hidden="true"` when appropriate. For an informative SVG, provide an accessible name or equivalent description.

# 🗁 WebP Images

WebP is a modern image format supporting lossy and lossless compression.

```html
<img
    src="images/photo.webp"
    alt="Modern office workspace"
    width="1200"
    height="800"
>
```

It supports transparency and animation.

WebP is often useful for reducing image file sizes while maintaining good visual quality.

# 🗁 AVIF Images

AVIF is a modern image format based on the AV1 image coding technology.

```html
<img
    src="images/photo.avif"
    alt="Mountain landscape"
    width="1200"
    height="800"
>
```

AVIF can provide high compression efficiency and supports features such as transparency and high dynamic range.

Use format fallbacks when supporting older browsers or environments that may not support AVIF.

# 🗁 Image Maps

An image map allows multiple regions of an image to act as clickable links.

The `<map>` element defines the map, while `<area>` defines clickable regions.

```html
<img
    src="images/workplace-map.png"
    alt="Office floor plan"
    usemap="#office-map"
    width="800"
    height="500"
>

<map name="office-map">
    <area
        shape="rect"
        coords="50,50,250,200"
        href="meeting-room.html"
        alt="Meeting room"
    >

    <area
        shape="circle"
        coords="400,150,60"
        href="server-room.html"
        alt="Server room"
    >

    <area
        shape="poly"
        coords="500,300,650,300,700,450,520,450"
        href="reception.html"
        alt="Reception area"
    >
</map>
```

Supported area shapes:

| Shape | Purpose |
|---|---|
| `rect` | Rectangle |
| `circle` | Circle |
| `poly` | Polygon |
| `default` | Entire image area |

The `coords` attribute defines the coordinates for the clickable region.

Image maps can become difficult to maintain when images are resized responsively. Use responsive image-map techniques or alternative HTML links when necessary.

# 🗁 Cross-Origin Images

Images can be loaded from another origin.

```html
<img
    src="https://cdn.example.com/images/photo.jpg"
    alt="External photograph"
>
```

The browser normally allows images to be displayed cross-origin without requiring CORS permission.

However, if JavaScript needs to read image pixels through a canvas, the server must provide suitable CORS headers and the image request must use the appropriate `crossorigin` setting.

```html
<img
    src="https://cdn.example.com/images/photo.jpg"
    alt="External photograph"
    crossorigin="anonymous"
>
```

Common `crossorigin` values:

| Value | Behavior |
|---|---|
| `anonymous` | Uses CORS without cross-origin credentials |
| `use-credentials` | Uses CORS with credentials |

The remote server must allow the requesting origin when CORS is required.

# 🗁 Image Referrer Policy

The `referrerpolicy` attribute controls the referrer information sent when requesting an image.

```html
<img
    src="https://cdn.example.com/images/photo.jpg"
    alt="External image"
    referrerpolicy="no-referrer"
>
```

Common values:

| Value | Behavior |
|---|---|
| `no-referrer` | Sends no referrer information |
| `origin` | Sends only the origin |
| `strict-origin` | Sends the origin when the security level permits |
| `same-origin` | Sends referrer information only for same-origin requests |
| `strict-origin-when-cross-origin` | Sends full URL for same-origin requests and origin for cross-origin requests under secure conditions |
| `no-referrer-when-downgrade` | Omits referrer information when navigating from a secure context to a less secure one |

Choose a policy that matches the website's privacy requirements.

# 🗁 Image Performance Optimization

Images often represent a large portion of a web page's downloaded resources.

Optimization techniques include:

* Resize images to appropriate dimensions.
* Compress images while maintaining acceptable visual quality.
* Prefer modern formats such as WebP or AVIF when suitable.
* Use responsive image candidates with `srcset`.
* Provide an accurate `sizes` attribute.
* Specify image dimensions.
* Lazy-load appropriate below-the-fold images.
* Avoid unnecessary large background and decorative images.
* Use a content delivery network when appropriate.
* Cache static image assets efficiently.
* Prioritize important above-the-fold images.

Example:

```html
<img
    src="images/article-800.webp"
    srcset="
        images/article-400.webp 400w,
        images/article-800.webp 800w,
        images/article-1200.webp 1200w
    "
    sizes="(max-width: 600px) 100vw, 800px"
    alt="Developer working on a laptop"
    width="1200"
    height="800"
    loading="lazy"
    decoding="async"
>
```

# 🗁 Image Directory Organization

A consistent directory structure makes image assets easier to maintain.

```text
website/
├── index.html
├── pages/
│   ├── about.html
│   └── contact.html
├── assets/
│   ├── images/
│   │   ├── logo.svg
│   │   ├── hero.webp
│   │   ├── team/
│   │   │   ├── developer-01.jpg
│   │   │   └── developer-02.jpg
│   │   └── products/
│   │       ├── product-01.webp
│   │       └── product-02.webp
│   └── icons/
│       ├── search.svg
│       └── menu.svg
└── styles/
    └── style.css
```

Use descriptive filenames and a predictable directory structure.

# 🗁 Image Loading Lifecycle

A simplified image loading process:

```mermaid
flowchart TD
    A["Browser parses HTML"] --> B["Find img element"]
    B --> C["Read src and responsive image attributes"]
    C --> D["Select image resource"]
    D --> E["Request image"]
    E --> F{"Request successful?"}
    F -->|Yes| G["Decode image"]
    F -->|No| H["Image unavailable"]
    G --> I["Render image"]
    H --> J["Display fallback behavior"]
```

Responsive image selection can involve `srcset`, `sizes`, `<picture>`, media conditions, and supported formats.

# 🗁 Complete Responsive Image Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Responsive Images</title>

    <style>
        body {
            max-width: 1000px;
            margin: 2rem auto;
            padding: 0 1rem;
            font-family: Arial, sans-serif;
            line-height: 1.6;
        }

        .image-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
        }

        figure {
            margin: 0;
        }

        figure img {
            display: block;
            width: 100%;
            aspect-ratio: 16 / 9;
            object-fit: cover;
            border-radius: 0.75rem;
        }

        figcaption {
            margin-top: 0.5rem;
            color: #64748b;
        }

        .hero-image {
            width: 100%;
            height: auto;
            border-radius: 1rem;
        }
    </style>
</head>
<body>
    <header>
        <h1>Responsive Image Gallery</h1>
        <p>Examples of responsive image implementation.</p>
    </header>

    <main>
        <section>
            <h2>Hero Image</h2>

            <picture>
                <source
                    media="(max-width: 600px)"
                    srcset="images/hero-mobile.webp"
                >

                <source
                    srcset="images/hero-desktop.webp"
                    type="image/webp"
                >

                <img
                    class="hero-image"
                    src="images/hero.jpg"
                    alt="A modern workspace with computers and monitors"
                    width="1200"
                    height="600"
                    fetchpriority="high"
                >
            </picture>
        </section>

        <section>
            <h2>Image Gallery</h2>

            <div class="image-grid">
                <figure>
                    <img
                        src="images/workspace-800.webp"
                        srcset="
                            images/workspace-400.webp 400w,
                            images/workspace-800.webp 800w
                        "
                        sizes="(max-width: 600px) 100vw, 50vw"
                        alt="A developer working at a desk"
                        width="800"
                        height="450"
                        loading="lazy"
                    >

                    <figcaption>Developer workspace</figcaption>
                </figure>

                <figure>
                    <img
                        src="images/meeting-800.webp"
                        alt="Team members collaborating in a meeting"
                        width="800"
                        height="450"
                        loading="lazy"
                    >

                    <figcaption>Team collaboration</figcaption>
                </figure>

                <figure>
                    <img
                        src="images/server-800.webp"
                        alt="Server racks inside a data center"
                        width="800"
                        height="450"
                        loading="lazy"
                    >

                    <figcaption>Server infrastructure</figcaption>
                </figure>
            </div>
        </section>
    </main>
</body>
</html>
```

# 🗁 Common Mistakes

**Missing alternative text**

Incorrect:

```html
<img src="images/photo.jpg">
```

Correct:

```html
<img src="images/photo.jpg" alt="A developer working at a computer">
```

For decorative images:

```html
<img src="images/decoration.svg" alt="">
```

**Using an incorrect image path**

Incorrect:

```html
<img src="image/photo.jpg" alt="Photo">
```

Correct when the directory is named `images`:

```html
<img src="images/photo.jpg" alt="Photo">
```

**Forgetting image dimensions**

Without explicit dimensions, the browser may not reserve enough space before the image loads.

Correct:

```html
<img
    src="images/photo.jpg"
    alt="Landscape"
    width="1200"
    height="800"
>
```

**Distorting an image**

Incorrect:

```css
img {
    width: 300px;
    height: 300px;
}
```

This can distort images when their original aspect ratio differs from the container.

Better:

```css
img {
    max-width: 100%;
    height: auto;
}
```

Or use `object-fit` when a fixed-size crop is intended.

**Lazy-loading every image**

Do not automatically lazy-load the primary hero or other important above-the-fold image.

**Using oversized images**

Avoid downloading a very large image when a smaller version is sufficient. Use responsive candidates and appropriately sized assets.

**Using filenames as alternative text**

Avoid:

```html
<img src="server-room.jpg" alt="server-room.jpg">
```

Prefer:

```html
<img
    src="server-room.jpg"
    alt="Rows of server racks in a data center"
>
```

**Using images for text unnecessarily**

Important text should generally be real HTML text rather than embedded in an image. Real text is easier to resize, translate, search, and access.

# 🗁 Best Practices

* Always include an `alt` attribute.
* Use meaningful alternative text for informative images.
* Use `alt=""` for purely decorative images.
* Provide intrinsic `width` and `height` dimensions.
* Use CSS to make images responsive.
* Use `object-fit` and `object-position` when cropping is required.
* Use `<figure>` and `<figcaption>` for self-contained visual content with captions.
* Use `srcset` and `sizes` to serve appropriately sized image resources.
* Use `<picture>` for art direction and format selection.
* Lazy-load images that are not immediately needed.
* Avoid lazy-loading important above-the-fold images.
* Use `fetchpriority="high"` selectively for critical images.
* Prefer efficient image formats appropriate to the content.
* Compress images without unacceptable quality loss.
* Use descriptive filenames and organized asset directories.
* Avoid using CSS backgrounds for meaningful content that requires alternative text.
* Ensure image content is accessible to keyboard and screen reader users when it is interactive.
* Test images at different viewport sizes and device pixel ratios.
* Verify that external image resources are available and permitted by the hosting server.

# 🗁 Quick Reference

| Requirement | Example |
|---|---|
| Basic image | `<img src="photo.jpg" alt="Landscape">` |
| Image width | `<img src="photo.jpg" alt="Landscape" width="800">` |
| Image dimensions | `<img src="photo.jpg" alt="Landscape" width="800" height="600">` |
| Decorative image | `<img src="decoration.svg" alt="">` |
| Responsive image CSS | `max-width: 100%; height: auto;` |
| Crop image | `object-fit: cover;` |
| Position crop | `object-position: center top;` |
| Image caption | `<figure><img src="photo.jpg" alt="Landscape"><figcaption>Landscape</figcaption></figure>` |
| Lazy loading | `<img src="photo.jpg" alt="Landscape" loading="lazy">` |
| Eager loading | `<img src="hero.jpg" alt="Hero" loading="eager">` |
| Async decoding | `<img src="photo.jpg" alt="Landscape" decoding="async">` |
| High fetch priority | `<img src="hero.jpg" alt="Hero" fetchpriority="high">` |
| Responsive candidates | `<img src="small.jpg" srcset="large.jpg 1200w" alt="Landscape">` |
| Responsive sizes | `sizes="(max-width: 600px) 100vw, 800px"` |
| Art direction | `<picture><source media="(max-width: 600px)" srcset="mobile.jpg"><img src="desktop.jpg" alt="Banner"></picture>` |
| Image format fallback | `<picture><source srcset="photo.webp" type="image/webp"><img src="photo.jpg" alt="Photo"></picture>` |
| Image map | `<img src="map.png" usemap="#map" alt="Office map">` |
| Image map definition | `<map name="map">...</map>` |
| SVG image | `<img src="logo.svg" alt="Company logo">` |
| Cross-origin image | `<img src="https://cdn.example.com/photo.jpg" alt="Photo" crossorigin="anonymous">` |

# 🗁 Official Documentation

* [MDN HTML Image Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img)
* [MDN Picture Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/picture)
* [MDN Source Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/source)
* [MDN Responsive Images](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images)
* [MDN Figure Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/figure)
* [MDN Image Optimization](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Images)
* [WHATWG HTML Living Standard](https://html.spec.whatwg.org/)
