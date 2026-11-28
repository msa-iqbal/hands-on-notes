# Static Assets in Next.js

Static assets are files that an application serves without generating their contents dynamically for each request.

They commonly include:

* Images and illustrations.
* SVG icons.
* Favicon files.
* Fonts.
* PDFs and downloadable documents.
* Videos and audio files.
* JSON and other public resources.

Next.js provides a built-in `public` directory for serving static files directly.

Understanding how static assets work helps you organize resources, reference them correctly, and optimize application performance.

# 🗁 The Public Directory

The `public` directory is the standard location for static assets that need to be accessible through a public URL.

**Project structure:**

```text
my-next-app/
├── app/
│   ├── layout.tsx
│   └── page.tsx
├── public/
│   ├── images/
│   │   ├── logo.png
│   │   └── banner.jpg
│   ├── icons/
│   │   └── favicon.ico
│   ├── documents/
│   │   └── guide.pdf
│   └── videos/
│       └── introduction.mp4
├── package.json
└── next.config.ts
```

Files inside `public` are accessible from the application root URL.

For example:

| File location | Public URL |
| --- | --- |
| `public/logo.png` | `/logo.png` |
| `public/images/banner.jpg` | `/images/banner.jpg` |
| `public/documents/guide.pdf` | `/documents/guide.pdf` |
| `public/videos/introduction.mp4` | `/videos/introduction.mp4` |

The `public` directory name is not included in the URL.

# 🗁 Referencing Static Images

You can reference static images using ordinary HTML image elements or the Next.js `Image` component.

**Using a regular image element:**

```tsx
export default function HomePage() {
  return (
    <main>
      <img
        src="/images/banner.jpg"
        alt="Application banner"
      />
    </main>
  );
}
```

This loads the image directly from the public URL.

**Using the Next.js Image component:**

```tsx
import Image from "next/image";

export default function HomePage() {
  return (
    <main>
      <Image
        src="/images/banner.jpg"
        alt="Application banner"
        width={1200}
        height={600}
      />
    </main>
  );
}
```

The Next.js Image component provides image optimization features such as resizing, responsive delivery, and lazy loading.

Use the regular `img` element when you specifically need native browser image behavior and do not require the Next.js image optimization pipeline.

For most application images, `next/image` is a useful default.

# 🗁 Referencing Static SVG Files

SVG files are commonly used for logos, illustrations, and icons.

Place SVG files inside the `public` directory.

```text
public/
└── icons/
    ├── search.svg
    ├── user.svg
    └── settings.svg
```

You can reference an SVG as an image:

```tsx
export default function Header() {
  return (
    <header>
      <img
        src="/icons/search.svg"
        alt="Search"
        width={24}
        height={24}
      />
    </header>
  );
}
```

You can also use SVG files with the Next.js Image component:

```tsx
import Image from "next/image";

export default function Logo() {
  return (
    <Image
      src="/logo.svg"
      alt="Company logo"
      width={160}
      height={40}
      unoptimized
    />
  );
}
```

For SVG assets, using `unoptimized` avoids sending them through the default image optimization pipeline.

If you need to change SVG colors dynamically through CSS, consider using an inline SVG component or an icon library instead of an external SVG image.

# 🗁 Referencing Static Fonts

Fonts can also be stored in the public directory.

However, for most local font assets, Next.js recommends using `next/font/local` rather than manually linking font files.

Example:

```text
public/
└── fonts/
    ├── regular.woff2
    └── bold.woff2
```

You can load a font from the public directory using a URL:

```css
@font-face {
  font-family: "CustomFont";
  src: url("/fonts/regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
}

body {
  font-family: "CustomFont", sans-serif;
}
```

For build-time font optimization and self-hosting, prefer `next/font/local` with font files stored alongside your source code.

# 🗁 Downloadable Files

Static documents can be placed inside `public` and linked directly.

**Project structure:**

```text
public/
└── documents/
    ├── resume.pdf
    └── user-guide.pdf
```

**Download link:**

```tsx
export default function DocumentsPage() {
  return (
    <main>
      <a
        href="/documents/user-guide.pdf"
        download
      >
        Download User Guide
      </a>
    </main>
  );
}
```

The `download` attribute asks the browser to download the resource instead of navigating to it.

Browser behavior can vary depending on the file type and response headers.

**Opening a PDF:**

```tsx
export default function DocumentsPage() {
  return (
    <main>
      <a
        href="/documents/user-guide.pdf"
        target="_blank"
        rel="noopener noreferrer"
      >
        View User Guide
      </a>
    </main>
  );
}
```

# 🗁 Serving Videos and Audio

Static video and audio files can also be served from the public directory.

**Project structure:**

```text
public/
├── videos/
│   └── introduction.mp4
└── audio/
    └── notification.mp3
```

**Video example:**

```tsx
export default function VideoPage() {
  return (
    <main>
      <video
        controls
        width="720"
        preload="metadata"
      >
        <source
          src="/videos/introduction.mp4"
          type="video/mp4"
        />

        Your browser does not support video playback.
      </video>
    </main>
  );
}
```

**Audio example:**

```tsx
export default function AudioPlayer() {
  return (
    <audio controls preload="metadata">
      <source
        src="/audio/notification.mp3"
        type="audio/mpeg"
      />

      Your browser does not support audio playback.
    </audio>
  );
}
```

For large media files or high-traffic applications, a dedicated media storage service or CDN may be more appropriate than serving everything from the application deployment.

# 🗁 Importing Assets from the Source Code

Not every static asset needs to live inside `public`.

You can store assets inside your source directory and import them into components.

For example:

```text
app/
├── assets/
│   └── logo.png
├── components/
│   └── Logo.tsx
└── page.tsx
```

**Logo.tsx:**

```tsx
import Image from "next/image";
import logo from "../assets/logo.png";

export default function Logo() {
  return (
    <Image
      src={logo}
      alt="Company logo"
    />
  );
}
```

When importing a supported image file, Next.js can determine its dimensions at build time.

This approach is useful when assets are closely associated with application components.

**Public directory versus imported assets:**

| Feature | Public assets | Imported assets |
| --- | --- | --- |
| Location | `public/` | Source directories |
| Access | URL path | JavaScript/TypeScript import |
| Naming | Preserves original filename | Can receive generated build URLs |
| Dimensions | Must be supplied when required | Often inferred for static images |
| Best use | Public documents and shared resources | Component-associated images |

Imported assets and public assets serve different organizational purposes. Choose based on how the resource is used.

# 🗁 Favicon and Application Icons

Next.js supports special file conventions for favicons and application icons.

In the App Router, you can place icon files inside the `app` directory.

**Example structure:**

```text
app/
├── favicon.ico
├── icon.png
├── apple-icon.png
├── layout.tsx
└── page.tsx
```

Common conventions include:

| File | Purpose |
| --- | --- |
| `favicon.ico` | Browser favicon |
| `icon.png` | Application icon |
| `icon.svg` | SVG application icon |
| `apple-icon.png` | Apple touch icon |

Next.js automatically recognizes supported metadata file conventions.

You can also use files from `public` and configure icons through the `metadata` export when appropriate.

Example:

```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "My Application",
  icons: {
    icon: "/icons/favicon.ico",
    apple: "/icons/apple-icon.png",
  },
};
```

Choose either the file convention or explicit metadata configuration according to your application requirements.

# 🗁 Organizing Static Assets

A well-organized asset directory makes projects easier to maintain.

A practical structure:

```text
public/
├── images/
│   ├── banners/
│   ├── products/
│   ├── avatars/
│   └── backgrounds/
├── icons/
│   ├── navigation/
│   └── interface/
├── fonts/
├── documents/
├── videos/
└── audio/
```

For larger projects, you can organize assets by feature:

```text
public/
├── dashboard/
│   ├── icons/
│   └── images/
├── ecommerce/
│   ├── products/
│   └── banners/
└── shared/
    ├── logos/
    └── icons/
```

Use meaningful names instead of generic names such as `image1.png` or `file2.jpg`.

# 🗁 Static Asset Caching

Static assets are often cached by browsers, CDNs, and hosting platforms.

Caching improves performance by reducing repeated network requests.

However, caching behavior differs between public files and imported assets.

**Imported assets:**

Build systems can generate content-hashed filenames for imported static assets. These filenames allow long-lived caching because a changed asset receives a different URL.

**Public assets:**

Public files are served using their original paths. Their caching behavior depends on the deployment platform and response headers.

For example:

```text
/images/logo.png
```

If the file changes but its URL stays the same, a browser or CDN with a long-lived cached response may continue using an older version.

A useful strategy is to version public asset filenames when their contents change:

```text
/images/logo-v2.png
/images/logo-v3.png
```

Alternatively, use a content hash in the filename or configure appropriate cache headers through your hosting infrastructure.

Do not assume that every public asset automatically receives immutable caching.

# 🗁 Using a CDN for Static Assets

A Content Delivery Network (CDN) distributes static resources across geographically distributed servers.

Instead of serving every asset from the application server, a CDN can deliver resources from an edge location closer to the user.

For example:

```text
Application:
https://example.com

CDN:
https://cdn.example.com
```

An image might be referenced as:

```tsx
export default function Banner() {
  return (
    <img
      src="https://cdn.example.com/images/banner.jpg"
      alt="Website banner"
    />
  );
}
```

For optimized remote images, configure the relevant remote host using `images.remotePatterns` when using the default Next.js Image optimizer.

CDNs are particularly useful for:

* Large image collections.
* Videos and downloadable files.
* High-traffic applications.
* Globally distributed users.
* Reducing load on the application server.

# 🗁 Important Considerations

**Public files are publicly accessible**

Files placed in `public` should be treated as publicly available resources.

Do not store:

* API secrets.
* Private keys.
* Database credentials.
* Confidential documents.
* Private user uploads.
* Internal configuration files.

A public URL is not an authorization mechanism.

**The public directory is not a user-upload directory**

Files in `public` are generally part of the application deployment. They are not intended to receive arbitrary user uploads at runtime.

For user-generated files, use appropriate object storage or a dedicated upload service.

**Avoid unnecessary large assets**

Large files increase bandwidth usage and can negatively affect loading performance.

Use suitable image formats, compression, responsive image delivery, and external media storage where appropriate.

**Use descriptive alternative text**

For meaningful images, provide descriptive `alt` text. Decorative images should use an empty `alt` value.

**Respect case sensitivity**

Some deployment environments use case-sensitive file systems.

For example:

```tsx
<img src="/images/Logo.png" alt="Logo" />
```

This may fail if the actual filename is `logo.png`.

Keep file references consistent with the actual filenames.

# 🗁 Practical Exercises

**Exercise: Create a public asset structure**

Create the following directories:

```text
public/
├── images/
├── icons/
├── documents/
├── videos/
└── audio/
```

Add sample files and verify that each can be accessed through its corresponding URL.

**Exercise: Build a reusable logo component**

* Place a logo inside `public/images`.
* Create a reusable `Logo` component.
* Render it using `next/image`.
* Support configurable width and height.

**Exercise: Create a document download page**

* Add a PDF file inside `public/documents`.
* Create a page listing available documents.
* Add download links.
* Add a link that opens a PDF in a new tab.

**Exercise: Build a media page**

* Add a video file.
* Add an audio file.
* Use native HTML media elements.
* Configure controls and preload behavior.

**Exercise: Configure application icons**

* Add a favicon.
* Add an application icon.
* Add an Apple touch icon.
* Verify that the browser recognizes the icons.

# 🗁 Key Takeaways

* The `public` directory serves static files from the application root URL.
* Files inside `public` are accessed without including `/public` in their URLs.
* Static images can be referenced with ordinary HTML elements or `next/image`.
* Source-code imports are useful for assets associated with components.
* Next.js supports special file conventions for favicons and application icons.
* Static assets can include images, SVGs, fonts, documents, audio, and video.
* Public files should never contain confidential information.
* Imported assets and public assets can have different caching behavior.
* CDNs and object storage are useful for applications with large or frequently updated media collections.
