# ImageMagick

ImageMagick is a powerful, open-source command-line suite for creating, editing, converting, and inspecting images. It supports a wide range of image formats and provides tools for image processing, batch operations, compositing, resizing, and automation.

For Linux users, ImageMagick is especially useful when working with screenshots, graphics, thumbnails, scanned documents, and automated image-processing workflows.

# 🗁 What Is ImageMagick?

ImageMagick is a collection of command-line utilities and libraries for manipulating images.

Its capabilities include:

* Converting images between formats.
* Resizing, cropping, and rotating images.
* Adjusting brightness, contrast, saturation, and colors.
* Adding text, borders, and watermarks.
* Combining multiple images.
* Creating animated GIF files.
* Extracting image metadata.
* Processing images in batches.
* Automating image operations through shell scripts.

ImageMagick is commonly used in web development, graphic processing, document workflows, and server-side image automation.

### 🖆 Main Command-Line Utilities

| Utility | Purpose |
|---|---|
| `magick` | Main ImageMagick command for most image operations |
| `identify` | Displays image properties and metadata |
| `mogrify` | Modifies images, including in-place batch processing |
| `montage` | Combines multiple images into a montage |
| `compare` | Compares two images and identifies differences |
| `convert` | Legacy command; functionality is generally available through `magick` |

On modern ImageMagick installations, prefer `magick` for image conversion and editing operations.

# 🗁 Installing ImageMagick on Ubuntu

ImageMagick is available through Ubuntu's package repositories.

### 🖆 Update Package Information

```bash
sudo apt update
```

### 🖆 Install ImageMagick

```bash
sudo apt install imagemagick
```

### 🖆 Verify the Installation

```bash
magick -version
```

Example output:

```text
Version: ImageMagick 7.x.x
Features: Cipher DPC Modules OpenMP
Delegates: fontconfig freetype jpeg png tiff webp
```

The exact version and available delegates depend on the Ubuntu release and installed packages.

### 🖆 Check Available Commands

```bash
command -v magick
command -v identify
command -v mogrify
```

### 🖆 Check Package Information

```bash
apt show imagemagick
```

To list installed ImageMagick-related packages:

```bash
dpkg -l | grep -i imagemagick
```

# 🗁 Understanding ImageMagick Syntax

Most ImageMagick operations follow a common command structure:

```bash
magick input-image output-image
```

For image transformations, options are generally placed between the input and output filenames.

```bash
magick input.jpg -resize 800x600 output.jpg
```

This command resizes an image to fit within an 800-by-600-pixel boundary while preserving its aspect ratio.

### 🖆 Basic Command Structure

```bash
magick [input] [options] [output]
```

Examples:

```bash
magick photo.jpg photo.png
magick photo.jpg -resize 50% resized.jpg
magick photo.jpg -rotate 90 rotated.jpg
```

The output extension usually determines the output image format.

# 🗁 Inspecting Images

Before modifying an image, it is useful to inspect its dimensions, format, color information, and other properties.

### 🖆 Display Image Information

```bash
identify photo.jpg
```

Example output:

```text
photo.jpg JPEG 1920x1080 1920x1080+0+0 8-bit sRGB
```

This output provides information about the image format, dimensions, and color representation.

### 🖆 Display Detailed Metadata

```bash
identify -verbose photo.jpg
```

This provides additional information, including:

* Image dimensions.
* File format.
* Color space.
* Bit depth.
* Compression type.
* Resolution.
* Channel statistics.
* Embedded profiles and metadata.

### 🖆 Display Only Image Dimensions

```bash
identify -format "%wx%h\n" photo.jpg
```

### 🖆 Inspect Multiple Images

```bash
identify *.jpg
```

### 🖆 Inspect a Specific Image Format

```bash
identify -format "%m\n" photo.png
```

# 🗁 Converting Image Formats

ImageMagick can convert images between many supported formats.

### 🖆 Convert JPEG to PNG

```bash
magick photo.jpg photo.png
```

### 🖆 Convert PNG to JPEG

```bash
magick photo.png photo.jpg
```

### 🖆 Convert PNG to WebP

```bash
magick photo.png photo.webp
```

### 🖆 Convert JPEG to WebP

```bash
magick photo.jpg photo.webp
```

### 🖆 Convert an Image to PDF

```bash
magick photo.png photo.pdf
```

### 🖆 Convert Multiple Images

```bash
magick photo-01.jpg photo-01.png
magick photo-02.jpg photo-02.png
magick photo-03.jpg photo-03.png
```

For a large collection of images, use shell loops or `mogrify` to automate conversion.

### 🖆 Convert Multiple JPEG Images to PNG

```bash
for file in *.jpg; do
    magick "$file" "${file%.jpg}.png"
done
```

This processes every `.jpg` file in the current directory.

# 🗁 Resizing Images

Resizing is one of the most common ImageMagick operations.

### 🖆 Resize to a Specific Width and Height

```bash
magick photo.jpg -resize 800x600 resized.jpg
```

The image is fitted inside the specified dimensions while preserving its aspect ratio.

### 🖆 Resize by Percentage

```bash
magick photo.jpg -resize 50% resized.jpg
```

### 🖆 Set a Specific Width

```bash
magick photo.jpg -resize 800x resized.jpg
```

### 🖆 Set a Specific Height

```bash
magick photo.jpg -resize x600 resized.jpg
```

### 🖆 Force Exact Dimensions

```bash
magick photo.jpg -resize 800x600! resized.jpg
```

The exclamation mark forces the requested dimensions and can distort the original aspect ratio.

### 🖆 Resize Without Enlarging Small Images

```bash
magick photo.jpg -resize '800x600>' resized.jpg
```

The `>` modifier prevents images smaller than the specified boundary from being enlarged.

### 🖆 Resize and Fill a Fixed Canvas

```bash
magick photo.jpg -resize 800x600^ \
    -gravity center \
    -extent 800x600 \
    thumbnail.jpg
```

This fills an 800-by-600-pixel canvas by scaling and cropping the image.

### 🖆 Resize and Add Empty Space

```bash
magick photo.jpg -resize 800x600 \
    -gravity center \
    -background white \
    -extent 800x600 \
    padded.jpg
```

This preserves the complete image and fills the remaining canvas with white space.

# 🗁 Cropping Images

Cropping removes unwanted areas from an image.

### 🖆 Crop Using Width and Height

```bash
magick photo.jpg -crop 500x300+100+50 cropped.jpg
```

The crop geometry specifies:

* Width: `500` pixels.
* Height: `300` pixels.
* Horizontal offset: `100` pixels.
* Vertical offset: `50` pixels.

### 🖆 Crop from the Center

```bash
magick photo.jpg -gravity center -crop 500x300+0+0 +repage cropped.jpg
```

### 🖆 Crop from the Top-Left Corner

```bash
magick photo.jpg -gravity northwest -crop 500x300+0+0 +repage cropped.jpg
```

### 🖆 Remove Virtual Canvas Offsets

```bash
magick photo.jpg -crop 500x300+100+50 +repage cropped.jpg
```

The `+repage` option resets virtual canvas information after cropping.

# 🗁 Rotating and Flipping Images

ImageMagick supports rotation and mirroring operations.

### 🖆 Rotate an Image

```bash
magick photo.jpg -rotate 90 rotated.jpg
```

### 🖆 Rotate in the Opposite Direction

```bash
magick photo.jpg -rotate -90 rotated.jpg
```

### 🖆 Rotate Without an Expanded Canvas

```bash
magick photo.jpg -rotate 180 rotated.jpg
```

### 🖆 Flip Vertically

```bash
magick photo.jpg -flip flipped.jpg
```

### 🖆 Flop Horizontally

```bash
magick photo.jpg -flop mirrored.jpg
```

### 🖆 Automatically Correct Orientation

```bash
magick photo.jpg -auto-orient oriented.jpg
```

`-auto-orient` uses orientation metadata to correct the displayed image orientation.

# 🗁 Adjusting Image Appearance

ImageMagick provides several operations for adjusting visual properties.

### 🖆 Adjust Brightness and Saturation

```bash
magick photo.jpg -modulate 110,120,100 adjusted.jpg
```

The three values represent:

* Brightness: `110` means increased brightness.
* Saturation: `120` means increased saturation.
* Hue: `100` means unchanged hue.

### 🖆 Adjust Contrast

```bash
magick photo.jpg -brightness-contrast 10x15 adjusted.jpg
```

### 🖆 Convert to Grayscale

```bash
magick photo.jpg -colorspace Gray grayscale.jpg
```

### 🖆 Invert Colors

```bash
magick photo.jpg -negate inverted.jpg
```

### 🖆 Apply Blur

```bash
magick photo.jpg -blur 0x5 blurred.jpg
```

### 🖆 Sharpen an Image

```bash
magick photo.jpg -sharpen 0x1 sharpened.jpg
```

### 🖆 Add a Border

```bash
magick photo.jpg -bordercolor black -border 10 bordered.jpg
```

### 🖆 Adjust Image Quality

```bash
magick photo.jpg -quality 85 compressed.jpg
```

For JPEG output, the quality value controls the compression trade-off. It does not represent a guaranteed percentage of visual quality.

# 🗁 Working with Transparent Images

PNG and WebP support transparency. ImageMagick can preserve, modify, and create transparent backgrounds.

### 🖆 Inspect Transparency

```bash
identify -format "%[channels]\n" logo.png
```

### 🖆 Create a Transparent Canvas

```bash
magick -size 800x600 xc:none transparent.png
```

### 🖆 Make a White Background Transparent

```bash
magick input.png -fuzz 10% -transparent white output.png
```

This replaces colors sufficiently close to white with transparency. The `-fuzz` percentage controls the color-matching tolerance.

### 🖆 Add a Background Color

```bash
magick logo.png -background white -alpha background logo-white.png
```

### 🖆 Flatten Transparency onto a Background

```bash
magick logo.png -background white -alpha remove -alpha off flattened.jpg
```

JPEG does not support transparency, so transparent areas must be composited onto a background before saving as JPEG.

# 🗁 Adding Text and Watermarks

ImageMagick can add text labels, copyright notices, and watermarks.

### 🖆 Add Text to an Image

```bash
magick photo.jpg \
    -gravity south \
    -pointsize 32 \
    -fill white \
    -annotate +0+30 "Sample Text" \
    output.jpg
```

### 🖆 Use a Specific Font

```bash
magick photo.jpg \
    -font DejaVu-Sans \
    -pointsize 36 \
    -fill white \
    -gravity center \
    -annotate +0+0 "Hello Ubuntu" \
    output.jpg
```

Available fonts depend on installed font packages and ImageMagick's font configuration.

### 🖆 Add a Semi-Transparent Watermark

```bash
magick photo.jpg \
    -gravity southeast \
    -fill "rgba(255,255,255,0.5)" \
    -pointsize 28 \
    -annotate +20+20 "Copyright" \
    watermarked.jpg
```

### 🖆 Create a Reusable Watermark Overlay

```bash
magick -size 800x200 xc:none \
    -fill "rgba(255,255,255,0.5)" \
    -pointsize 48 \
    -gravity center \
    -annotate +0+0 "WATERMARK" \
    watermark.png
```

Composite the watermark onto an image:

```bash
magick photo.jpg watermark.png \
    -gravity southeast \
    -composite \
    output.jpg
```

# 🗁 Combining and Compositing Images

ImageMagick supports combining multiple images into a single output.

### 🖆 Combine Images Horizontally

```bash
magick montage image1.jpg image2.jpg image3.jpg \
    -tile 3x1 \
    -geometry 300x200+10+10 \
    horizontal.jpg
```

### 🖆 Combine Images Vertically

```bash
magick montage image1.jpg image2.jpg image3.jpg \
    -tile 1x3 \
    -geometry 300x200+10+10 \
    vertical.jpg
```

### 🖆 Create a Contact Sheet

```bash
magick montage *.jpg \
    -thumbnail 200x150 \
    -tile 4x \
    -geometry +10+10 \
    contact-sheet.jpg
```

### 🖆 Overlay One Image on Another

```bash
magick background.jpg logo.png \
    -gravity southeast \
    -geometry +20+20 \
    -composite \
    final.jpg
```

### 🖆 Blend Two Images

```bash
magick image1.jpg image2.jpg \
    -define compose:args=50,50 \
    -compose blend \
    -composite \
    blended.jpg
```

# 🗁 Creating Animated GIFs

ImageMagick can create and manipulate animated GIF files.

### 🖆 Create an Animated GIF

```bash
magick -delay 100 frame-01.png frame-02.png frame-03.png animation.gif
```

The `-delay` option specifies the frame delay in hundredths of a second.

A delay of `100` represents approximately one second per frame.

### 🖆 Set Animation Looping

```bash
magick -delay 50 -loop 0 frame-*.png animation.gif
```

The `-loop 0` option makes the animation repeat indefinitely.

### 🖆 Inspect GIF Frames

```bash
identify animation.gif
```

### 🖆 Extract Frames from a GIF

```bash
magick animation.gif frame-%03d.png
```

### 🖆 Resize an Animated GIF

```bash
magick animation.gif -coalesce -resize 50% -layers Optimize resized.gif
```

`-coalesce` reconstructs complete animation frames before processing. This is important because GIF frames can contain only partial image updates.

# 🗁 Batch Image Processing

ImageMagick is particularly useful for processing large image collections.

### 🖆 Resize Every JPEG Image

```bash
mkdir -p resized

for file in *.jpg; do
    magick "$file" -resize 1200x900 "resized/$file"
done
```

### 🖆 Convert All PNG Images to WebP

```bash
mkdir -p webp

for file in *.png; do
    magick "$file" -quality 85 "webp/${file%.png}.webp"
done
```

### 🖆 Convert All JPEG Images to WebP

```bash
mkdir -p webp

for file in *.jpg; do
    magick "$file" -quality 85 "webp/${file%.jpg}.webp"
done
```

### 🖆 Use Mogrify for Batch Processing

`mogrify` modifies image files directly by default.

For example:

```bash
mogrify -resize 1200x900 *.jpg
```

This changes the original files. To preserve the originals, use a separate output directory:

```bash
mkdir -p resized

mogrify -path resized -resize 1200x900 *.jpg
```

### 🖆 Add a Prefix to Output Filenames

```bash
for file in *.jpg; do
    magick "$file" -resize 50% "small-$file"
done
```

# 🗁 Image Comparison

ImageMagick provides tools for comparing images and identifying visual differences.

### 🖆 Compare Two Images

```bash
compare original.png modified.png difference.png
```

The resulting image highlights differences between the two source images.

### 🖆 Calculate a Difference Metric

```bash
compare -metric RMSE original.png modified.png null:
```

RMSE stands for Root Mean Square Error. A lower value generally indicates greater pixel similarity.

### 🖆 Compare Images Without Producing a Difference Image

```bash
compare -metric AE original.png modified.png null:
```

AE represents the absolute error metric, measuring the number of pixels that differ.

These metrics are useful for regression testing and image-processing verification, but pixel differences do not always correspond directly to perceived visual differences.

# 🗁 ImageMagick and Web Development

ImageMagick is useful in web development for preparing assets and automating image processing.

### 🖆 Generate Website Thumbnails

```bash
magick product.jpg \
    -thumbnail 400x300 \
    -strip \
    -quality 85 \
    product-thumbnail.jpg
```

### 🖆 Convert Assets to WebP

```bash
magick banner.png \
    -strip \
    -quality 85 \
    banner.webp
```

### 🖆 Generate Multiple Image Sizes

```bash
mkdir -p output

magick product.jpg -resize 320x320 output/product-small.jpg
magick product.jpg -resize 640x640 output/product-medium.jpg
magick product.jpg -resize 1200x1200 output/product-large.jpg
```

### 🖆 Prepare Images for Responsive Websites

```bash
magick hero.jpg -resize 640x output/hero-640.jpg
magick hero.jpg -resize 1280x output/hero-1280.jpg
magick hero.jpg -resize 1920x output/hero-1920.jpg
```

These files can be referenced using the HTML `srcset` attribute or equivalent framework features.

### 🖆 Remove Metadata from Web Images

```bash
magick photo.jpg -strip optimized.jpg
```

The `-strip` option removes profiles and comments as well as other metadata. If color accuracy matters, test the output because removing an ICC color profile can change how an image is interpreted by color-managed applications.

# 🗁 Working with Image Sequences

ImageMagick can process sequences of numbered image files.

### 🖆 Create a GIF from Numbered Frames

```bash
magick -delay 10 frame-%03d.png animation.gif
```

### 🖆 Create a PDF from Multiple Images

```bash
magick page-01.jpg page-02.jpg page-03.jpg document.pdf
```

### 🖆 Extract Pages from an Image-Based PDF

```bash
magick -density 150 document.pdf page-%03d.png
```

PDF processing requires an appropriate PDF delegate, commonly Ghostscript. ImageMagick's security policy may also restrict PDF operations.

For large or sensitive PDFs, use dedicated PDF tools such as Ghostscript or `ocrmypdf` where appropriate.

# 🗁 ImageMagick Configuration and Supported Formats

ImageMagick uses delegates and format-specific libraries to support different image formats.

### 🖆 List Supported Formats

```bash
magick identify -list format
```

### 🖆 Inspect Available Fonts

```bash
magick identify -list font
```

### 🖆 Inspect ImageMagick Configuration

```bash
magick -list configure
```

### 🖆 Inspect Security Policy

```bash
magick identify -list policy
```

ImageMagick uses security policies to restrict potentially dangerous operations and resource-intensive processing.

Some formats, including PDF, PS, and SVG, may be restricted depending on the installed policy configuration.

Do not disable security restrictions indiscriminately. If a required format is blocked, understand the processing risk and adjust only the specific policy needed.

# 🗁 ImageMagick Performance and Resource Management

ImageMagick can process large images and image sequences, which may consume substantial memory, disk space, and CPU resources.

### 🖆 Check Image Dimensions Before Processing

```bash
identify -format "%f: %wx%h\n" *.jpg
```

### 🖆 Limit Processing Resources

```bash
magick -limit memory 512MiB \
    -limit map 1GiB \
    input.jpg \
    -resize 50% \
    output.jpg
```

Resource limits help control memory usage, although actual resource consumption depends on the operation and ImageMagick configuration.

### 🖆 Use Multiple CPU Cores

ImageMagick may use OpenMP or other parallel processing mechanisms when supported by its build and configuration.

Inspect the installed build:

```bash
magick -version
```

Look for `OpenMP` in the feature list.

### 🖆 Avoid Unnecessary Repeated Conversions

Repeatedly converting a lossy JPEG image can reduce visual quality.

Prefer processing from the highest-quality available source and exporting the final format once.

# 🗁 Troubleshooting ImageMagick

### 🖆 Command Not Found

If the terminal reports:

```text
magick: command not found
```

Install ImageMagick:

```bash
sudo apt update
sudo apt install imagemagick
```

Verify:

```bash
magick -version
```

### 🖆 Unsupported Image Format

Inspect available formats:

```bash
magick identify -list format
```

Check whether the required format delegate is installed.

### 🖆 Permission Denied

Check file permissions:

```bash
ls -l photo.jpg
```

Ensure that the current user has permission to read the input file and write to the destination directory.

### 🖆 PDF Conversion Is Not Allowed

Inspect the security policy:

```bash
magick identify -list policy
```

PDF operations may be disabled by default for security reasons.

Use a dedicated PDF processing utility when appropriate, or configure a narrowly scoped policy after evaluating the risks.

### 🖆 Text Does Not Appear

Check whether the requested font is available:

```bash
magick identify -list font
```

Install common font packages if necessary:

```bash
sudo apt install fonts-dejavu-core
```

Then specify an available font explicitly:

```bash
magick input.jpg \
    -font DejaVu-Sans \
    -pointsize 30 \
    -fill white \
    -annotate +20+40 "Test" \
    output.jpg
```

### 🖆 Image Colors Change After Processing

Check whether the source image contains an ICC color profile.

```bash
identify -verbose photo.jpg | grep -i profile
```

Avoid removing color profiles when color fidelity is important. Test the output in a color-managed viewer.

# 🗁 Practical Labs

### 🖆 Lab: Install and Verify ImageMagick

1. Update the Ubuntu package index.
2. Install ImageMagick.
3. Check the installed version.
4. Display the available image formats.
5. Inspect a sample image.

Commands:

```bash
sudo apt update
sudo apt install imagemagick

magick -version
magick identify -list format
identify photo.jpg
```

### 🖆 Lab: Create Website Thumbnails

1. Select a large JPEG image.
2. Inspect its dimensions.
3. Generate a thumbnail with a maximum size of 400 by 300 pixels.
4. Convert the result to WebP.
5. Compare the output file sizes.

Commands:

```bash
identify photo.jpg

magick photo.jpg \
    -thumbnail 400x300 \
    -strip \
    -quality 85 \
    thumbnail.webp

ls -lh photo.jpg thumbnail.webp
```

### 🖆 Lab: Batch Convert Images

1. Create a directory containing several PNG images.
2. Create an output directory.
3. Convert all PNG files into WebP.
4. Preserve the original filenames.
5. Compare the original and converted file sizes.

Commands:

```bash
mkdir -p webp

for file in *.png; do
    magick "$file" -quality 85 "webp/${file%.png}.webp"
done
```

### 🖆 Lab: Create a Contact Sheet

1. Collect at least four image files.
2. Generate thumbnails.
3. Arrange them in a grid.
4. Save the resulting contact sheet.

```bash
magick montage *.jpg \
    -thumbnail 200x150 \
    -tile 2x \
    -geometry +10+10 \
    contact-sheet.jpg
```

### 🖆 Lab: Add a Watermark

1. Select a sample image.
2. Add a copyright label.
3. Position the label at the bottom-right corner.
4. Adjust its font size and transparency.
5. Save the watermarked image separately.

```bash
magick photo.jpg \
    -gravity southeast \
    -fill "rgba(255,255,255,0.6)" \
    -pointsize 24 \
    -annotate +15+15 "Copyright 2026" \
    watermarked.jpg
```

### 🖆 Lab: Compare Two Images

1. Create a copy of an image.
2. Modify the copy by resizing or changing its brightness.
3. Compare the original and modified images.
4. Inspect the difference image.
5. Calculate the RMSE metric.

```bash
magick original.jpg -brightness-contrast 10x10 modified.jpg

compare original.jpg modified.jpg difference.png

compare -metric RMSE original.jpg modified.jpg null:
```

# 🗁 Best Practices

* Keep original images unchanged when performing batch operations.
* Use `magick` instead of relying on legacy `convert` commands.
* Use `identify` to inspect image properties before processing.
* Prefer WebP or another suitable modern format for web assets when supported by the target environment.
* Choose image dimensions based on actual display requirements.
* Use `-strip` when metadata removal is appropriate, but preserve color profiles when needed.
* Avoid repeatedly recompressing lossy images.
* Use explicit font names when adding text.
* Be careful when using `mogrify` because it modifies original files unless an output path is specified.
* Keep ImageMagick and its delegate libraries updated.
* Avoid processing untrusted files with unrestricted delegates or security policies.
* Use resource limits for large or automated image-processing jobs.
* Test image output visually instead of relying only on file size or command success.

# 🗁 Knowledge Check

1. What is ImageMagick used for?
2. What is the purpose of the `magick` command?
3. How do you inspect an image's dimensions?
4. How do you convert JPEG to WebP?
5. What is the difference between `-resize` and `-extent`?
6. How can you crop an image from a specific coordinate?
7. What does the `-auto-orient` option do?
8. Why should you be careful when using `mogrify`?
9. How can you create an animated GIF from multiple PNG files?
10. What is the purpose of the `-strip` option?
11. Why might PDF conversion be blocked by ImageMagick?
12. How can ImageMagick help automate image processing for web applications?

# 🗁 Key Takeaways

* ImageMagick is a command-line image-processing toolkit.
* The `magick` command handles conversion and most image transformations.
* The `identify` utility inspects image properties and metadata.
* The `mogrify` utility supports batch processing and can modify original files.
* ImageMagick supports resizing, cropping, rotation, compositing, watermarking, and format conversion.
* It can generate animated GIFs and contact sheets.
* It is useful for automating image preparation in web development.
* Security policies and resource limits are important when processing untrusted or large images.

# 🗁 References

* [ImageMagick Official Website](https://imagemagick.org/)
* [ImageMagick Installation Guide](https://imagemagick.org/script/download.php)
* [ImageMagick Command-Line Processing](https://imagemagick.org/script/command-line-processing.php)
* [ImageMagick Command-Line Options](https://imagemagick.org/script/command-line-options.php)
* [ImageMagick Usage Examples](https://usage.imagemagick.org/)
* [ImageMagick Security Policy](https://imagemagick.org/script/security-policy.php)
