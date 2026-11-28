# Metadata in Next.js

Metadata provides information about a web page that describes its content, purpose, and presentation to browsers, search engines, and social platforms.

It is an important part of building professional web applications because it influences:

* Search engine optimization (SEO).
* Browser tab titles.
* Search result descriptions.
* Social media previews.
* Link sharing.
* Browser behavior.
* Web application discoverability.

Next.js provides a built-in Metadata API that allows developers to define metadata for individual pages and layouts.

Instead of manually managing every HTML metadata element, developers can use the `metadata` object or the `generateMetadata()` function.

# 🗁 Understanding Metadata

Metadata is information that describes other information.

For a web page, metadata can describe:

* Page title.
* Page description.
* Keywords.
* Author.
* Publisher.
* Canonical URL.
* Open Graph information.
* Twitter card information.
* Robots instructions.
* Icons and favicons.

Example HTML metadata:

```html
<head>
  <title>My Website</title>

  <meta
    name="description"
    content="A website built with Next.js."
  />

  <meta
    name="keywords"
    content="Next.js, React, JavaScript"
  />

  <meta
    name="author"
    content="Example Developer"
  />
</head>
```

These elements provide information about the page.

Search engines and social platforms can use metadata to understand and present page content.

# 🗁 Understanding the Next.js Metadata API

Next.js provides two primary ways to define metadata in the App Router:

* Static metadata using the `metadata` object.
* Dynamic metadata using the `generateMetadata()` function.

Both are exported from a `page.tsx` or `layout.tsx` file.

Example:

```tsx
// app/page.tsx

import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Home",
  description: "Welcome to our website.",
};

export default function HomePage() {
  return (
    <main>
      <h1>Welcome</h1>
    </main>
  );
}
```

Next.js generates the corresponding HTML metadata.

The `Metadata` type provides TypeScript support and helps prevent incorrect metadata structures.

# 🗁 Configuring Static Metadata

Static metadata is appropriate when a page has information that does not change based on request-specific data.

Example:

```tsx
// app/about/page.tsx

import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "About Us",
  description: "Learn more about our company and team.",
};

export default function AboutPage() {
  return (
    <main>
      <h1>About Us</h1>
      <p>Learn more about our organization.</p>
    </main>
  );
}
```

This defines metadata specifically for the About page.

You can define metadata in a layout as well.

```tsx
// app/dashboard/layout.tsx

import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Dashboard",
  description: "Manage your account and application settings.",
};

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return <section>{children}</section>;
}
```

The layout metadata applies to its route segment and descendant routes unless overridden by more specific metadata.

# 🗁 Understanding Dynamic Metadata

Dynamic metadata is useful when page information depends on data.

Examples include:

* Product pages.
* Blog articles.
* User profiles.
* Documentation pages.
* Category pages.
* News articles.

Next.js provides `generateMetadata()` for this purpose.

Example:

```tsx
// app/products/[id]/page.tsx

import type { Metadata } from "next";

type ProductPageProps = {
  params: Promise<{
    id: string;
  }>;
};

type Product = {
  id: string;
  name: string;
  description: string;
};

async function getProduct(id: string): Promise<Product> {
  const response = await fetch(
    `https://api.example.com/products/${id}`
  );

  if (!response.ok) {
    throw new Error("Failed to retrieve product.");
  }

  return response.json();
}

export async function generateMetadata({
  params,
}: ProductPageProps): Promise<Metadata> {
  const { id } = await params;

  const product = await getProduct(id);

  return {
    title: product.name,
    description: product.description,
  };
}

export default async function ProductPage({
  params,
}: ProductPageProps) {
  const { id } = await params;

  const product = await getProduct(id);

  return (
    <main>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
    </main>
  );
}
```

In modern Next.js versions, `params` is asynchronous in Server Components and `generateMetadata()`.

Next.js can memoize identical fetch requests made during the rendering process, avoiding unnecessary duplicate network requests when the same request is used for metadata and page rendering.

For non-`fetch` data sources, consider React's `cache` function or another appropriate data-access caching strategy.

# 🗁 Configuring Page Titles

The `title` property defines the document title.

Example:

```tsx
export const metadata = {
  title: "Home | My Website",
};
```

You can also configure a title template in a layout.

```tsx
// app/layout.tsx

import type { Metadata } from "next";

export const metadata: Metadata = {
  title: {
    default: "My Website",
    template: "%s | My Website",
  },
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

A child page can define:

```tsx
// app/about/page.tsx

export const metadata = {
  title: "About",
};
```

The resulting title becomes:

```text
About | My Website
```

The title template applies to child route segments.

A `title` template defined in a layout does not apply to the same layout's own title.

# 🗁 Understanding Title Configuration

Next.js supports several title configurations.

**Default Title**

```tsx
export const metadata = {
  title: "My Website",
};
```

**Title Object**

```tsx
export const metadata = {
  title: {
    default: "My Website",
    template: "%s | My Website",
  },
};
```

**Absolute Title**

```tsx
export const metadata = {
  title: {
    absolute: "My Website - Official Homepage",
  },
};
```

An absolute title bypasses inherited title templates.

Use title templates to maintain consistent branding across route segments.

# 🗁 Configuring Meta Descriptions

The description provides a short summary of a page.

Example:

```tsx
export const metadata = {
  title: "Web Development",
  description:
    "Learn frontend and backend development with practical tutorials.",
};
```

Next.js generates a description meta element.

```html
<meta
  name="description"
  content="Learn frontend and backend development with practical tutorials."
/>
```

Write descriptions that accurately represent the page.

Avoid using the same generic description for every route.

# 🗁 Configuring Keywords and Authors

Next.js supports additional metadata properties.

Example:

```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Next.js Tutorial",
  description: "Learn Next.js development.",

  keywords: [
    "Next.js",
    "React",
    "JavaScript",
    "Web Development",
  ],

  authors: [
    {
      name: "Example Developer",
    },
  ],

  creator: "Example Developer",
  publisher: "Example Organization",
};
```

These properties describe the page's subject and contributors.

Keywords are supported as metadata, but they are not a meaningful ranking factor for major search engines such as Google.

Prioritize useful content and descriptive titles over keyword lists.

# 🗁 Configuring Canonical URLs

Canonical URLs identify the preferred URL for a page when multiple URLs may contain the same or substantially similar content.

Example:

```tsx
export const metadata = {
  alternates: {
    canonical: "https://example.com/products/keyboard",
  },
};
```

Next.js generates a canonical link element.

```html
<link
  rel="canonical"
  href="https://example.com/products/keyboard"
/>
```

Canonical URLs are useful when pages can be accessed through:

* Different query parameters.
* Multiple URL variations.
* Duplicate content paths.
* Tracking parameters.
* Alternative route structures.

For example:

```text
https://example.com/products/keyboard
https://example.com/products/keyboard?source=campaign
```

Both URLs may represent the same product.

The canonical URL can identify the preferred version.

For larger applications, generate canonical URLs from a trusted application base URL rather than manually constructing them throughout the codebase.

# 🗁 Configuring Open Graph Metadata

Open Graph metadata controls how a page is presented when shared on supported social platforms and messaging applications.

Common Open Graph properties include:

* Title.
* Description.
* Image.
* URL.
* Site name.
* Content type.

Example:

```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Next.js Documentation",
  description: "Explore our Next.js learning resources.",

  openGraph: {
    title: "Next.js Documentation",
    description: "Explore our Next.js learning resources.",
    url: "https://example.com/docs",
    siteName: "Example Website",
    images: [
      {
        url: "https://example.com/images/og-image.jpg",
        width: 1200,
        height: 630,
        alt: "Next.js documentation",
      },
    ],
    locale: "en_US",
    type: "website",
  },
};
```

When a supported platform reads the page, it can use these values to generate a rich link preview.

A typical Open Graph image size is 1200 × 630 pixels.

# 🗁 Configuring Twitter Card Metadata

Twitter Card metadata, also used by X, describes how shared links should appear on the platform.

Example:

```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Next.js Tutorial",
  description: "Learn modern Next.js development.",

  twitter: {
    card: "summary_large_image",
    title: "Next.js Tutorial",
    description: "Learn modern Next.js development.",
    images: [
      "https://example.com/images/twitter-card.jpg",
    ],
  },
};
```

Common card types include:

| Card type | Description |
| --- | --- |
| `summary` | Compact link preview |
| `summary_large_image` | Large image preview |

Some social platforms may use Open Graph metadata when Twitter-specific metadata is unavailable.

# 🗁 Configuring Robots Metadata

Robots metadata provides instructions to search engine crawlers.

Example:

```tsx
export const metadata = {
  robots: {
    index: true,
    follow: true,
  },
};
```

This indicates that crawlers may index the page and follow its links.

To prevent indexing:

```tsx
export const metadata = {
  robots: {
    index: false,
    follow: false,
  },
};
```

You can also configure advanced crawler instructions.

```tsx
export const metadata = {
  robots: {
    index: true,
    follow: true,
    noarchive: true,
    googleBot: {
      index: true,
      follow: true,
      noimageindex: true,
      "max-video-preview": -1,
      "max-image-preview": "large",
      "max-snippet": -1,
    },
  },
};
```

Robots metadata controls crawler instructions, not user authorization.

A page that should be private must be protected through authentication and authorization rather than relying on `noindex`.

# 🗁 Configuring Icons and Favicons

Icons represent a website in browser tabs, bookmarks, and supported devices.

Next.js supports icon metadata through the Metadata API and special file conventions.

You can define icons in metadata:

```tsx
export const metadata = {
  icons: {
    icon: "/icon.png",
    shortcut: "/shortcut-icon.png",
    apple: "/apple-icon.png",
  },
};
```

Alternatively, use the App Router file conventions:

```text
app/
├── icon.png
├── apple-icon.png
└── page.tsx
```

For a favicon:

```text
app/
├── favicon.ico
└── page.tsx
```

Next.js automatically recognizes these special files and generates the corresponding icon metadata.

# 🗁 Using Metadata File Conventions

The App Router supports special files for metadata and social sharing assets.

Common files include:

| File | Purpose |
| --- | --- |
| `favicon.ico` | Browser favicon |
| `icon.png` | Application icon |
| `apple-icon.png` | Apple device icon |
| `opengraph-image.png` | Open Graph image |
| `twitter-image.png` | Twitter card image |
| `manifest.webmanifest` | Web application manifest |
| `robots.txt` | Crawler access instructions |
| `sitemap.xml` | Sitemap |

Example structure:

```text
app/
├── favicon.ico
├── icon.png
├── apple-icon.png
├── opengraph-image.png
├── twitter-image.png
├── robots.ts
├── sitemap.ts
├── manifest.ts
├── layout.tsx
└── page.tsx
```

These conventions allow Next.js to generate metadata and related resources automatically.

# 🗁 Using Dynamic Open Graph Images

Some pages need unique social sharing images.

Examples include:

* Blog posts.
* Product pages.
* User profiles.
* News articles.
* Documentation pages.

Next.js supports dynamic image generation using `ImageResponse` from `next/og`.

Example:

```tsx
// app/blog/[slug]/opengraph-image.tsx

import { ImageResponse } from "next/og";

export const alt = "Blog article preview";
export const size = {
  width: 1200,
  height: 630,
};

export const contentType = "image/png";

export default async function Image({
  params,
}: {
  params: Promise<{
    slug: string;
  }>;
}) {
  const { slug } = await params;

  return new ImageResponse(
    (
      <div
        style={{
          width: "100%",
          height: "100%",
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
          background: "#111827",
          color: "white",
          fontSize: 48,
        }}
      >
        {slug.replaceAll("-", " ")}
      </div>
    ),
    size
  );
}
```

The generated image can be used by supported social platforms when the page is shared.

`ImageResponse` uses a restricted rendering environment rather than a full browser, so its supported styling and rendering features differ from ordinary React components.

# 🗁 Generating a Sitemap

A sitemap helps search engines discover important pages on a website.

Next.js supports sitemap generation through `sitemap.ts`.

Example:

```tsx
// app/sitemap.ts

import type { MetadataRoute } from "next";

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    {
      url: "https://example.com",
      lastModified: new Date(),
    },
    {
      url: "https://example.com/about",
      lastModified: new Date(),
    },
    {
      url: "https://example.com/products",
      lastModified: new Date(),
    },
  ];
}
```

Next.js generates:

```text
https://example.com/sitemap.xml
```

For a dynamic application, retrieve published resources from your data source.

Example:

```tsx
// app/sitemap.ts

import type { MetadataRoute } from "next";

async function getPublishedPosts() {
  const response = await fetch(
    "https://api.example.com/posts"
  );

  if (!response.ok) {
    throw new Error("Failed to retrieve posts.");
  }

  return response.json() as Promise<
    {
      slug: string;
      updatedAt: string;
    }[]
  >;
}

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await getPublishedPosts();

  const postEntries = posts.map((post) => ({
    url: `https://example.com/blog/${post.slug}`,
    lastModified: new Date(post.updatedAt),
  }));

  return [
    {
      url: "https://example.com",
      lastModified: new Date(),
    },
    ...postEntries,
  ];
}
```

Only include canonical, indexable URLs that should be discoverable by search engines.

# 🗁 Generating Robots Instructions

The `robots.ts` convention allows you to generate a robots file.

Example:

```tsx
// app/robots.ts

import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: {
      userAgent: "*",
      allow: "/",
      disallow: "/admin/",
    },

    sitemap: "https://example.com/sitemap.xml",
  };
}
```

Next.js generates:

```text
https://example.com/robots.txt
```

A robots file communicates crawling preferences to compliant crawlers.

It does not prevent visitors from accessing restricted routes.

# 🗁 Configuring a Web App Manifest

A web application manifest provides information about an application when it is installed or added to a supported device's home screen.

Next.js supports a `manifest.ts` file.

Example:

```tsx
// app/manifest.ts

import type { MetadataRoute } from "next";

export default function manifest(): MetadataRoute.Manifest {
  return {
    name: "My Application",
    short_name: "MyApp",
    description: "A modern web application.",
    start_url: "/",
    display: "standalone",
    background_color: "#ffffff",
    theme_color: "#111827",

    icons: [
      {
        src: "/icon-192.png",
        sizes: "192x192",
        type: "image/png",
      },
      {
        src: "/icon-512.png",
        sizes: "512x512",
        type: "image/png",
      },
    ],
  };
}
```

The manifest provides application identity and display configuration for supported installation experiences.

# 🗁 Understanding Metadata Inheritance

Metadata can be defined at multiple levels of the App Router.

Example:

```text
app/
├── layout.tsx
├── page.tsx
├── about/
│   └── page.tsx
└── blog/
    ├── layout.tsx
    ├── page.tsx
    └── [slug]/
        └── page.tsx
```

A root layout can define shared metadata:

```tsx
// app/layout.tsx

export const metadata = {
  title: {
    default: "My Website",
    template: "%s | My Website",
  },
  description: "Welcome to our website.",
};
```

The blog layout can define additional metadata:

```tsx
// app/blog/layout.tsx

export const metadata = {
  description: "Read articles about technology and development.",
};
```

A blog article can define its own title:

```tsx
// app/blog/[slug]/page.tsx

export const metadata = {
  title: "Understanding Next.js",
};
```

Next.js resolves metadata across the route hierarchy.

Important behavior:

* Child metadata can override parent values.
* Nested metadata fields are not always deeply merged.
* Nested objects such as `openGraph` may be replaced rather than automatically combined.
* Title templates are applied according to route-segment inheritance rules.

When a child page needs parent metadata values, use `parent` inside `generateMetadata()`.

Example:

```tsx
import type { Metadata, ResolvingMetadata } from "next";

type Props = {
  params: Promise<{
    slug: string;
  }>;
};

export async function generateMetadata(
  { params }: Props,
  parent: ResolvingMetadata
): Promise<Metadata> {
  const { slug } = await params;

  const previousImages =
    (await parent).openGraph?.images || [];

  return {
    title: slug,

    openGraph: {
      images: [
        "/images/article.jpg",
        ...previousImages,
      ],
    },
  };
}
```

This allows the child route to preserve selected parent metadata while adding its own values.

# 🗁 Metadata in Server and Client Components

The Metadata API is supported in Server Components.

You cannot export `metadata` or `generateMetadata()` from a Client Component.

For example, this is not supported:

```tsx
"use client";

export const metadata = {
  title: "Dashboard",
};

export default function DashboardPage() {
  return <h1>Dashboard</h1>;
}
```

Instead, keep metadata in a Server Component page or layout.

Example:

```tsx
// app/dashboard/page.tsx

import type { Metadata } from "next";
import Dashboard from "./Dashboard";

export const metadata: Metadata = {
  title: "Dashboard",
};

export default function DashboardPage() {
  return <Dashboard />;
}
```

Client Component:

```tsx
// app/dashboard/Dashboard.tsx

"use client";

export default function Dashboard() {
  return <h1>Interactive Dashboard</h1>;
}
```

This separation allows interactive UI while keeping metadata management on the server.

# 🗁 Metadata Streaming

Modern Next.js versions can stream metadata for dynamically rendered pages.

When metadata generation is asynchronous, Next.js may send the initial UI before the metadata finishes resolving.

The metadata can then be updated after the initial response.

For HTML-limited crawlers that do not execute JavaScript, Next.js handles metadata differently so that metadata is included in the initial HTML response.

The behavior depends on the crawler user agent and Next.js configuration.

If necessary, you can configure HTML-limited bots using `htmlLimitedBots` in `next.config.ts`.

This is important when testing metadata using crawlers, social preview tools, and browser developer tools.

# 🗁 SEO Best Practices

Metadata is one part of SEO, not a replacement for useful content or a technically sound website.

Recommended practices:

* Write unique page titles.
* Create meaningful descriptions.
* Use accurate canonical URLs.
* Provide relevant Open Graph images.
* Configure appropriate robots instructions.
* Generate a sitemap for important indexable pages.
* Avoid indexing private or duplicate pages.
* Use descriptive URLs.
* Ensure important pages contain useful content.
* Implement structured data where appropriate.
* Keep metadata consistent with visible page content.
* Test social previews and crawler behavior.

# 🗁 Common Metadata Mistakes

**Using duplicate titles**

Different pages should have meaningful and descriptive titles.

**Writing generic descriptions**

Descriptions should represent the actual page content.

**Using incorrect canonical URLs**

A canonical URL should identify the intended preferred page.

**Forgetting social images**

Shared links may have incomplete or unattractive previews.

**Using incorrect robots settings**

Accidentally setting `noindex` can prevent pages from appearing in search results.

**Relying on robots.txt for security**

Crawler restrictions do not protect private application data.

**Exporting metadata from Client Components**

The Metadata API must be exported from Server Components.

**Assuming metadata objects deeply merge**

Nested metadata properties may replace parent values.

**Ignoring dynamic metadata**

Dynamic pages should generate metadata based on their actual content.

**Using inaccurate sitemap entries**

A sitemap should contain canonical, valid, indexable URLs.

**Ignoring image accessibility**

Social images should have meaningful alternative text where applicable.

# 🗁 Practical Exercises

**Exercise: Configure Basic Metadata**

* Create a Next.js application.
* Configure a root title.
* Add a description.
* Add author information.
* Inspect the generated HTML.

**Exercise: Create Page-Specific Metadata**

* Create Home, About, and Contact pages.
* Configure unique titles.
* Configure unique descriptions.
* Add a title template.
* Verify title inheritance.

**Exercise: Generate Dynamic Metadata**

* Create a dynamic product route.
* Retrieve product information.
* Generate a title from the product name.
* Generate a description from product details.
* Handle missing products.

**Exercise: Configure Open Graph**

* Add Open Graph title and description.
* Add a social sharing image.
* Configure the site name.
* Test a shared link preview.

**Exercise: Configure Twitter Cards**

* Add Twitter card metadata.
* Configure a large image.
* Add a descriptive title.
* Test the resulting preview.

**Exercise: Generate a Sitemap**

* Create `sitemap.ts`.
* Add static routes.
* Retrieve dynamic blog posts.
* Generate sitemap entries.
* Verify `/sitemap.xml`.

**Exercise: Configure Robots Instructions**

* Create `robots.ts`.
* Allow public routes.
* Disallow selected crawler paths.
* Reference the sitemap.
* Verify `/robots.txt`.

**Exercise: Generate Dynamic Social Images**

* Create an `opengraph-image.tsx` file.
* Use `ImageResponse`.
* Generate an image using dynamic route data.
* Verify the generated image.

**Exercise: Build a Metadata Architecture**

* Define root metadata.
* Configure nested layout metadata.
* Implement dynamic metadata.
* Configure canonical URLs.
* Add social sharing metadata.
* Generate sitemap and robots instructions.

# 🗁 Key Takeaways

* Metadata describes web pages to browsers, search engines, and social platforms.
* Next.js provides a built-in Metadata API.
* Static metadata uses the `metadata` object.
* Dynamic metadata uses `generateMetadata()`.
* Metadata can be defined in Server Component pages and layouts.
* Title templates support consistent page titles.
* Canonical URLs identify preferred page addresses.
* Open Graph and Twitter metadata improve social link previews.
* Robots metadata provides crawler instructions.
* Next.js supports special metadata files such as icons, sitemap, robots, and manifest.
* `ImageResponse` supports dynamically generated social images.
* Metadata inheritance follows route hierarchy rules.
* Metadata streaming is supported for dynamically rendered pages.
* Good metadata should accurately describe useful, accessible page content.
