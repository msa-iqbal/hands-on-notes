# Accent Colors and Wallpapers

Ubuntu provides several appearance customization options that allow users to personalize the desktop without replacing the entire desktop environment.

Two important parts of desktop customization are:

* **Accent colors:** Colors used by interface elements such as buttons, selection indicators, switches, and highlights.
* **Wallpapers:** Images or backgrounds displayed on the desktop.

GNOME and Ubuntu manage these features through desktop settings, theme resources, and configuration mechanisms. Their availability and behavior can vary between Ubuntu releases.

This guide explains how accent colors and wallpapers work, how to configure them, and how to troubleshoot common appearance issues.

# 🗁 Understanding Accent Colors

### 🖆 What Is an Accent Color?

An accent color is a visual color used to highlight important interface elements.

Common examples include:

* Selected buttons.
* Active switches.
* Selected list items.
* Progress indicators.
* Highlighted controls.
* Selection backgrounds.
* Interface focus indicators.

Accent colors help users identify interactive elements and understand the current interface state.

### 🖆 Accent Colors in Ubuntu

Ubuntu's Yaru theme provides a recognizable visual identity through its default color palette.

Depending on the Ubuntu release, users may be able to select different accent colors through the Settings application.

Typical accent color choices may include:

* Orange.
* Blue.
* Purple.
* Green.
* Red.
* Pink.
* Yellow.

The available colors and customization interface depend on the installed Ubuntu version.

### 🖆 Accent Color vs. GTK Theme

Accent colors and GTK themes are related but different concepts.

| Feature | Purpose |
|---|---|
| Accent color | Highlights selected and interactive interface elements |
| GTK theme | Defines the broader appearance of GTK widgets |
| Icon theme | Controls application and system icon appearance |
| GNOME Shell theme | Controls the GNOME Shell interface |
| Cursor theme | Controls the mouse pointer appearance |

Changing an accent color does not necessarily replace the GTK theme or GNOME Shell theme.

# 🗁 Configuring Accent Colors in Ubuntu

### 🖆 Using the Settings Application

On Ubuntu releases that provide accent color selection:

1. Open **Settings**.
2. Select **Appearance**.
3. Locate the **Accent color** section.
4. Select a preferred color.
5. Observe the changes in supported interface elements.

The selected accent color may affect buttons, selection indicators, switches, and other themed controls.

### 🖆 Understanding Accent Color Availability

Accent color support depends on the Ubuntu release and its desktop theme implementation.

If the Accent color section is unavailable:

* Check the installed Ubuntu version.
* Check whether the default Yaru theme is installed.
* Check whether a custom GTK theme is active.
* Check whether the desktop environment provides accent color controls.

Do not assume that every GNOME installation exposes the same accent color options as Ubuntu.

# 🗁 Understanding Wallpapers

### 🖆 What Is a Desktop Wallpaper?

A desktop wallpaper is the background image or color displayed behind desktop windows and icons.

A wallpaper can be:

* A static image.
* A gradient.
* A solid color.
* A dynamically changing image.
* A slideshow managed by a desktop component.

Ubuntu includes default wallpapers and may provide additional images through its release-specific packages.

### 🖆 Wallpaper Display Modes

Desktop environments can support different ways of displaying wallpaper images.

| Display mode | Description |
|---|---|
| Zoom | Scales an image to fill the screen while preserving its aspect ratio |
| Centered | Places the image in the center without scaling it to fill the screen |
| Scaled | Resizes the image to fit the display |
| Stretched | Resizes the image to cover the display dimensions |
| Spanned | Extends an image across multiple monitors |
| Tiled | Repeats an image across the desktop |

The exact available modes depend on the desktop environment and its version.

# 🗁 Changing the Desktop Wallpaper

### 🖆 Using Ubuntu Settings

To change the wallpaper:

1. Open **Settings**.
2. Select **Appearance**.
3. Locate the **Background** section.
4. Select an available wallpaper.
5. Choose a custom image if the interface provides that option.

The desktop background should update after selecting the image.

### 🖆 Using the File Manager

You can also set a wallpaper directly from the file manager.

1. Open Files.
2. Navigate to the directory containing an image.
3. Right-click the image.
4. Select the wallpaper option if available.

The wording of the context-menu option can vary between Ubuntu releases.

### 🖆 Choosing a Custom Wallpaper

You can use your own images as desktop wallpapers.

Common image formats include:

* JPEG (`.jpg`, `.jpeg`)
* PNG (`.png`)
* WebP (`.webp`)
* TIFF (`.tif`, `.tiff`)

For a clean desktop appearance, choose an image with an appropriate aspect ratio and resolution.

For example, a 1920 × 1080 image is suitable for many Full HD displays.

# 🗁 Managing Wallpaper Files

### 🖆 Recommended Wallpaper Directory

Create a directory for personal wallpapers:

```bash
mkdir -p ~/Pictures/Wallpapers
```

Copy images into it:

```bash
cp ~/Downloads/wallpaper.jpg ~/Pictures/Wallpapers/
```

List the available images:

```bash
ls -lh ~/Pictures/Wallpapers/
```

Using a dedicated directory makes it easier to organize and maintain a personal wallpaper collection.

### 🖆 Inspecting Image Dimensions

The `file` command can identify an image's format and dimensions:

```bash
file ~/Pictures/Wallpapers/wallpaper.jpg
```

For more detailed image information, use ImageMagick's `identify` command if installed:

```bash
identify ~/Pictures/Wallpapers/wallpaper.jpg
```

Install ImageMagick when necessary:

```bash
sudo apt install imagemagick
```

### 🖆 Choosing an Appropriate Resolution

A wallpaper should ideally have sufficient resolution for the target display.

| Display resolution | Recommended image resolution |
|---|---|
| 1366 × 768 | 1366 × 768 or higher |
| 1920 × 1080 | 1920 × 1080 or higher |
| 2560 × 1440 | 2560 × 1440 or higher |
| 3840 × 2160 | 3840 × 2160 or higher |

Using a low-resolution image on a high-resolution display may produce a blurry result.

For multiple monitors, consider the resolution and arrangement of all connected displays.

# 🗁 Configuring Wallpapers with gsettings

### 🖆 Understanding GNOME Background Settings

GNOME stores background configuration through the `org.gnome.desktop.background` schema.

Important settings include:

| Key | Purpose |
|---|---|
| `picture-uri` | Wallpaper image URI for the light appearance |
| `picture-uri-dark` | Wallpaper image URI for the dark appearance |
| `picture-options` | Controls wallpaper positioning |
| `primary-color` | Primary background color used by supported background configurations |
| `secondary-color` | Secondary color used by supported background configurations |
| `color-shading-type` | Controls the background color shading mode |

The exact behavior of these settings depends on the GNOME version and background implementation.

### 🖆 Reading the Current Wallpaper

Run:

```bash
gsettings get org.gnome.desktop.background picture-uri
```

Example output:

```text
'file:///usr/share/backgrounds/warty-final-ubuntu.png'
```

Read the dark appearance wallpaper:

```bash
gsettings get org.gnome.desktop.background picture-uri-dark
```

### 🖆 Setting a Custom Wallpaper

Set the light appearance wallpaper:

```bash
gsettings set org.gnome.desktop.background picture-uri \
'file:///home/user/Pictures/Wallpapers/wallpaper.jpg'
```

Set the dark appearance wallpaper:

```bash
gsettings set org.gnome.desktop.background picture-uri-dark \
'file:///home/user/Pictures/Wallpapers/wallpaper-dark.jpg'
```

Replace `user` with the actual username and use the correct image path.

A file URI uses the `file://` scheme followed by an absolute filesystem path.

### 🖆 Setting Wallpaper Display Mode

Inspect the available positioning modes:

```bash
gsettings range org.gnome.desktop.background picture-options
```

Read the current mode:

```bash
gsettings get org.gnome.desktop.background picture-options
```

Set the wallpaper to zoom:

```bash
gsettings set org.gnome.desktop.background picture-options 'zoom'
```

Other commonly supported values include:

```text
none
wallpaper
centered
scaled
stretched
zoom
spanned
```

The accepted values can differ between GNOME versions. Use the output of `gsettings range` to verify the supported options on your system.

### 🖆 Resetting Wallpaper Settings

Restore the default light wallpaper setting:

```bash
gsettings reset org.gnome.desktop.background picture-uri
```

Restore the default dark wallpaper setting:

```bash
gsettings reset org.gnome.desktop.background picture-uri-dark
```

Reset the wallpaper positioning mode:

```bash
gsettings reset org.gnome.desktop.background picture-options
```

Resetting a setting restores its schema default. It does not delete personal wallpaper files.

# 🗁 Light and Dark Wallpapers

### 🖆 Different Wallpapers for Light and Dark Modes

GNOME supports separate wallpaper preferences for light and dark appearances.

This allows the desktop background to change when the preferred color scheme changes, provided the desktop version and background implementation support the behavior.

For example:

```bash
gsettings set org.gnome.desktop.background picture-uri \
'file:///home/user/Pictures/Wallpapers/light.jpg'

gsettings set org.gnome.desktop.background picture-uri-dark \
'file:///home/user/Pictures/Wallpapers/dark.jpg'
```

You can then switch the system color scheme:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
```

Or:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

### 🖆 Designing Matching Wallpaper Pairs

When preparing light and dark wallpaper pairs, consider:

* Keeping the same image composition.
* Using appropriate brightness levels.
* Maintaining readable desktop icons.
* Avoiding excessively bright highlights in dark mode.
* Choosing colors that complement the selected accent color.

Matching wallpaper pairs create a more consistent desktop appearance.

# 🗁 Wallpaper Slideshow and Dynamic Backgrounds

### 🖆 Understanding Dynamic Wallpapers

A dynamic wallpaper changes automatically instead of remaining a single static image.

Common approaches include:

* Time-based wallpaper switching.
* Image slideshows.
* GNOME Shell extensions.
* Third-party wallpaper applications.
* Custom scripts.

The availability of dynamic wallpaper features depends on the desktop environment and installed applications.

### 🖆 Checking GNOME Background Capabilities

Inspect the background schema:

```bash
gsettings list-schemas | grep org.gnome.desktop.background
```

List its available settings:

```bash
gsettings list-keys org.gnome.desktop.background
```

Inspect a specific setting:

```bash
gsettings describe org.gnome.desktop.background picture-uri
```

These commands help determine which background configuration options are available in the current GNOME installation.

### 🖆 Using Wallpaper Applications

Third-party wallpaper applications can provide additional functionality, such as:

* Automatic wallpaper rotation.
* Online wallpaper collections.
* Scheduled background changes.
* Multi-monitor wallpaper management.
* Image filtering and organization.

Before installing one, check whether it supports the installed Ubuntu and GNOME versions.

# 🗁 Configuring Appearance with dconf

### 🖆 Understanding dconf

GNOME settings are commonly stored through GSettings, with dconf serving as a configuration backend.

You can inspect the background configuration using:

```bash
dconf read /org/gnome/desktop/background/picture-uri
```

Read the wallpaper positioning mode:

```bash
dconf read /org/gnome/desktop/background/picture-options
```

### 🖆 Using dconf Editor

The graphical dconf Editor provides access to GNOME configuration settings.

Install it:

```bash
sudo apt install dconf-editor
```

Launch it:

```bash
dconf-editor
```

Navigate to:

```text
/org/gnome/desktop/background/
```

You can inspect and modify available background settings.

Use the graphical Settings application for routine appearance changes. Use dconf Editor when you need to inspect lower-level configuration values.

# 🗁 Troubleshooting Accent Colors and Wallpapers

### 🖆 Accent Color Does Not Change

Possible causes include:

* The installed Ubuntu release does not provide accent color selection.
* A custom GTK theme overrides the expected colors.
* The affected application does not support the system accent color.
* The selected theme has its own color definitions.

Check the Ubuntu release:

```bash
lsb_release -a
```

Check the active GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Test the appearance with the default Ubuntu theme if necessary.

### 🖆 Wallpaper Does Not Change

Check the current wallpaper URI:

```bash
gsettings get org.gnome.desktop.background picture-uri
```

Verify that the image exists:

```bash
test -f ~/Pictures/Wallpapers/wallpaper.jpg \
  && echo "Wallpaper found" \
  || echo "Wallpaper not found"
```

Check file permissions:

```bash
ls -l ~/Pictures/Wallpapers/wallpaper.jpg
```

Also verify that the configured URI points to the correct file.

### 🖆 Wallpaper Appears Blurry

Possible causes include:

* Image resolution is too low.
* The image is being stretched.
* The display aspect ratio differs from the image aspect ratio.
* The original image is compressed.

Use a higher-resolution image and select an appropriate positioning mode.

### 🖆 Dark Wallpaper Does Not Appear in Dark Mode

Check the dark wallpaper setting:

```bash
gsettings get org.gnome.desktop.background picture-uri-dark
```

Verify that the file exists and that its URI is correct.

Also check whether the installed GNOME version supports separate light and dark wallpaper selection.

### 🖆 Wallpaper Is Different After Login

Possible causes include:

* Another desktop utility changes the wallpaper.
* A startup application applies a different background.
* A wallpaper extension manages its own settings.
* A configuration synchronization tool restores another value.

Inspect startup applications and enabled GNOME extensions if the wallpaper changes unexpectedly.

# 🗁 Best Practices

### 🖆 Maintain a Wallpaper Collection

Keep personal wallpapers in a dedicated directory:

```text
~/Pictures/
└── Wallpapers/
    ├── nature/
    ├── abstract/
    ├── minimal/
    ├── light/
    └── dark/
```

Organize files by category to make them easier to find.

### 🖆 Use Consistent Accent Colors

Choose an accent color that complements the wallpaper and provides sufficient contrast with interface elements.

Avoid selecting colors that make buttons, indicators, or focus states difficult to distinguish.

### 🖆 Prefer High-Quality Images

Use images with sufficient resolution and appropriate aspect ratios.

Avoid unnecessarily large image files when a smaller file provides the same visual quality.

### 🖆 Keep Configuration Reversible

Before making extensive changes through dconf or custom scripts, record the original settings.

You can inspect individual values with:

```bash
gsettings get org.gnome.desktop.background picture-uri
gsettings get org.gnome.desktop.background picture-options
```

This makes it easier to restore the previous appearance.

# 🗁 Practical Exercises

### 🖆 Exercise: Change the Accent Color

1. Open Ubuntu Settings.
2. Navigate to Appearance.
3. Select a different accent color if the option is available.
4. Observe buttons, switches, and selection indicators.
5. Compare the result with the default theme.

### 🖆 Exercise: Set a Custom Wallpaper

1. Create `~/Pictures/Wallpapers/`.
2. Copy an image into the directory.
3. Open Settings.
4. Select the image as the desktop background.
5. Experiment with different wallpaper positioning modes.

### 🖆 Exercise: Configure Wallpaper with gsettings

Read the current wallpaper:

```bash
gsettings get org.gnome.desktop.background picture-uri
```

Set a custom image:

```bash
gsettings set org.gnome.desktop.background picture-uri \
'file:///home/user/Pictures/Wallpapers/wallpaper.jpg'
```

Verify the result:

```bash
gsettings get org.gnome.desktop.background picture-uri
```

### 🖆 Exercise: Configure Light and Dark Wallpapers

1. Prepare one light wallpaper.
2. Prepare one dark wallpaper.
3. Configure `picture-uri`.
4. Configure `picture-uri-dark`.
5. Switch between light and dark color schemes.
6. Observe whether the wallpaper changes.

### 🖆 Exercise: Inspect GNOME Background Settings

Run:

```bash
gsettings list-keys org.gnome.desktop.background
```

Then inspect individual settings:

```bash
gsettings describe org.gnome.desktop.background picture-uri

gsettings describe org.gnome.desktop.background picture-options
```

Identify which settings control the image and its positioning.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is an accent color?
2. What is the difference between an accent color and a GTK theme?
3. Which Ubuntu Settings section is commonly used to change the desktop wallpaper?
4. Which GSettings schema manages GNOME desktop backgrounds?
5. What is the purpose of `picture-uri`?
6. What is the purpose of `picture-uri-dark`?
7. Which command displays the supported wallpaper positioning values?
8. What does the `zoom` wallpaper mode do?
9. What is the relationship between GSettings and dconf?
10. Why might a custom wallpaper fail to appear?

### 🖆 Answers

1. An accent color highlights interactive and selected interface elements.
2. An accent color controls selected visual highlights, while a GTK theme defines a broader set of widget styles.
3. Settings → Appearance.
4. `org.gnome.desktop.background`.
5. It stores the wallpaper URI for the light appearance.
6. It stores the wallpaper URI for the dark appearance.
7. `gsettings range org.gnome.desktop.background picture-options`
8. It scales the image to fill the display while preserving its aspect ratio.
9. GSettings provides the settings API, while dconf is commonly used as its configuration backend.
10. The image may not exist, the URI may be incorrect, or another desktop component may override the wallpaper.

# 🗁 Key Takeaways

* Accent colors highlight important desktop interface elements.
* Ubuntu's accent color options depend on the installed release and theme implementation.
* Wallpapers can be static images, gradients, or dynamically changing backgrounds.
* GNOME stores background settings in `org.gnome.desktop.background`.
* `picture-uri` and `picture-uri-dark` support separate light and dark wallpaper preferences.
* `picture-options` controls how wallpaper images are displayed.
* GSettings and dconf provide command-line and graphical ways to inspect desktop configuration.
* Wallpaper resolution and aspect ratio affect visual quality.
* Custom GTK themes and applications may override or ignore some appearance preferences.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [GNOME Help](https://help.gnome.org/users/gnome-help/stable/)
* [GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [dconf Documentation](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html)
* [Yaru GTK Theme](https://github.com/ubuntu/yaru)
* [GNOME Background Settings Schema](https://gitlab.gnome.org/GNOME/gsettings-desktop-schemas)
