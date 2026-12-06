# Assets

This directory contains reusable project assets used throughout the Hands-on-Notes documentation repository. It provides a consistent location for images, videos, and other supporting files referenced by Markdown documents, tutorials, examples, and technical guides.

The goal is to keep documentation organized, portable, optimized, and easy to maintain.

# 🗁 Directory Structure

```text
05-ASSETS/
├── README.md
├── images/
├── videos/
└── others/
```

# 🗁 Directory Overview

| Directory | Purpose | Examples |
|---|---|---|
| `images/` | Screenshots, diagrams, illustrations, and visual references | PNG, JPG, JPEG, SVG, WebP |
| `videos/` | Demonstrations, tutorials, screen recordings, and walkthroughs | MP4, WebM, MOV |
| `others/` | Supporting files that do not belong in the other directories | PDF, ZIP, configuration samples, fonts |

Each directory can contain additional subdirectories when needed. Organize assets by topic or related documentation rather than placing every file in a single directory.

# 🗁 Images

The `images/` directory stores visual resources used in documentation.

Common image types include:

* Application and operating-system screenshots
* Architecture and infrastructure diagrams
* Network topology diagrams
* UI and UX references
* Code editor screenshots
* Technical illustrations
* Charts and comparison graphics

Recommended formats:

| Format | Recommended Use |
|---|---|
| PNG | Screenshots, diagrams, and images requiring lossless quality |
| JPEG | Photographs and complex images |
| SVG | Scalable diagrams, icons, and vector illustrations |
| WebP | Optimized web images |
| GIF | Simple animations when video is unnecessary |

Prefer SVG for diagrams when practical because it scales without losing quality. Use compressed PNG or WebP for screenshots and visual references where appropriate.

# 🗁 Videos

The `videos/` directory stores video resources that support practical learning and demonstrations.

Examples include:

* Software installation demonstrations
* Configuration walkthroughs
* Terminal and command-line tutorials
* Application demonstrations
* Screen recordings
* Troubleshooting procedures

Recommended formats:

| Format | Recommended Use |
|---|---|
| MP4 | General-purpose video distribution |
| WebM | Web-optimized video |
| MOV | Source recordings and editing workflows |

Prefer MP4 with H.264 encoding for broad compatibility. Keep large video files out of Git history when possible; use an appropriate external storage or video-hosting service and reference the resource from the documentation.

# 🗁 Other Assets

The `others/` directory contains supporting resources that are not images or videos.

Examples include:

* PDF reference documents
* ZIP archives
* Configuration templates
* Sample datasets
* Fonts and typography resources
* Downloadable code examples
* Supporting text files
* Reference spreadsheets

Create descriptive subdirectories when different asset categories become large enough to require separation.

# 🗁 Naming Conventions

Use descriptive, consistent, and filesystem-friendly filenames.

Recommended rules:

* Use lowercase letters.
* Separate words with hyphens.
* Avoid spaces and unnecessary special characters.
* Include the relevant technology or topic.
* Use meaningful version identifiers when versions matter.
* Avoid generic names such as `image1.png`, `new-file.zip`, or `final-final.pdf`.

Examples:

```text
images/
├── linux-filesystem-hierarchy.png
├── docker-container-architecture.svg
├── nginx-reverse-proxy-diagram.svg
└── vscode-terminal-screenshot.webp

videos/
├── docker-installation-demo.mp4
├── nginx-configuration-walkthrough.mp4
└── git-branching-workflow.webm

others/
├── sample-nginx-config.conf
├── linux-command-reference.pdf
└── example-dataset.zip
```

# 🗁 Organizing Assets

Group related assets into topic-specific directories when the collection grows.

For example:

```text
images/
├── linux/
│   ├── filesystem-hierarchy.png
│   └── permissions-example.png
├── docker/
│   ├── container-architecture.svg
│   └── image-layers.svg
└── networking/
    ├── osi-model.svg
    └── tcp-ip-model.svg
```

Use the same principle for videos and other supporting files.

Avoid unnecessary nesting. The directory structure should make assets easy to locate without requiring users to navigate through many levels.

# 🗁 Referencing Assets in Markdown

Use relative paths when referencing assets from Markdown files in the repository.

For example, if a document is located at:

```text
02-LINUX/01-FUNDAMENTALS/filesystem.md
```

And an image is located at:

```text
20-RESOURCES/05-ASSETS/images/linux/filesystem-hierarchy.png
```

The Markdown reference should use the correct relative path from the document:

```markdown
![Linux filesystem hierarchy](../../20-RESOURCES/05-ASSETS/images/linux/filesystem-hierarchy.png)
```

For a document in the same directory as an asset, use a shorter relative path.

Always verify relative paths after moving or renaming files.

# 🗁 Image Accessibility

Provide meaningful alternative text for informative images.

Good example:

```markdown
![Docker architecture showing the client, daemon, images, containers, and registry](../../20-RESOURCES/05-ASSETS/images/docker/container-architecture.svg)
```

Avoid generic descriptions such as:

```markdown
![Image](image.png)
```

For decorative images that do not contribute information, use empty alternative text:

```markdown
![](../../20-RESOURCES/05-ASSETS/images/decorative-background.png)
```

Do not rely exclusively on color to communicate important information in diagrams.

# 🗁 Asset Optimization

Optimize assets to reduce repository size and improve documentation loading performance.

Recommended practices:

* Resize images to an appropriate display resolution.
* Compress images without introducing unacceptable quality loss.
* Prefer SVG for suitable vector graphics.
* Remove unnecessary metadata when appropriate.
* Avoid unnecessarily large screenshots.
* Compress video files before committing them.
* Avoid storing multiple identical copies of an asset.
* Use external hosting for large binary files when appropriate.

Keep original high-quality source files separately when they are needed for future editing.

# 🗁 Licensing and Attribution

Only add assets that can legally be used and redistributed under the applicable license or permission.

Before adding an external asset:

* Identify its original source.
* Check its license and redistribution requirements.
* Record attribution requirements.
* Preserve applicable copyright notices.
* Avoid copying copyrighted material without permission.
* Prefer original diagrams and screenshots where possible.

When attribution is required, include the source and license information in the relevant document or a nearby attribution file.

Example attribution:

```text
Asset: Example technical illustration
Source: https://example.com/resource
Author: Example Author
License: CC BY 4.0
```

Do not assume that an image available on the internet is free to reuse.

# 🗁 Version Control Guidelines

Git works well with text-based assets and reasonably sized binary files, but large binary files can significantly increase repository size.

Follow these practices:

* Commit assets that are directly required by the documentation.
* Avoid committing generated caches and temporary exports.
* Do not commit duplicate files under different names.
* Use Git Large File Storage (Git LFS) when large binary files must be version-controlled.
* Consider external storage for large videos and archives.
* Keep source files when they are necessary to reproduce diagrams or other generated assets.

Example `.gitignore` entries:

```gitignore
# Temporary exports
*.tmp
*.bak
*.swp

# Operating-system metadata
.DS_Store
Thumbs.db

# Temporary editing files
*.xcf~
*.psd~
```

Do not ignore formats that are intentionally part of the documentation repository.

# 🗁 Asset Management Workflow

Use a consistent workflow when adding or updating assets.

```mermaid
flowchart TD
    A["Identify required asset"] --> B["Check source and license"]
    B --> C["Choose appropriate format"]
    C --> D["Optimize the asset"]
    D --> E["Apply naming conventions"]
    E --> F["Place in the correct directory"]
    F --> G["Reference from Markdown"]
    G --> H["Verify paths and rendering"]
    H --> I["Commit changes"]
```

# 🗁 Recommended Tools

| Tool | Purpose |
|---|---|
| GIMP | Raster image editing |
| Inkscape | SVG and vector graphics |
| ImageMagick | Image conversion and optimization |
| FFmpeg | Video and audio processing |
| VLC | Video playback and inspection |
| ExifTool | Image and media metadata management |
| Git LFS | Version control for large files |
| Mermaid | Text-based diagrams in Markdown |

Choose tools based on the asset format, editing requirements, and documentation workflow.

# 🗁 Maintenance

Review the assets directory periodically.

Remove obsolete or unused resources when they are no longer referenced. Before deleting or renaming an asset, search the repository for references to its existing path.

Keep this directory focused on reusable resources that support the Hands-on-Notes curriculum.
