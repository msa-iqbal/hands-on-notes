# ExifTool

ExifTool is a powerful, cross-platform command-line application for reading, writing, editing, and managing metadata embedded in files.

It is widely used for inspecting image metadata, organizing photographs, managing timestamps, editing copyright information, and analyzing file properties.

ExifTool supports many file formats, including:

* JPEG
* PNG
* TIFF
* WebP
* HEIC
* RAW camera formats
* PDF
* MP4
* MOV
* MP3
* WAV
* ZIP
* Office documents

For Linux users, ExifTool is especially useful for inspecting photographs, understanding EXIF metadata, managing image collections, and automating metadata operations.

# 🗁 Understanding Metadata

Metadata is information stored inside or associated with a file that describes its properties, origin, and content.

For an image, metadata may include:

* Camera manufacturer and model.
* Camera lens information.
* Date and time when the photograph was captured.
* GPS coordinates.
* Image dimensions.
* Exposure time.
* Aperture.
* ISO sensitivity.
* Orientation.
* Copyright information.
* Software used to edit the image.

### 🖆 What Is EXIF?

EXIF stands for Exchangeable Image File Format.

It is a metadata standard commonly used by digital cameras and smartphones.

Example EXIF information:

| Metadata | Example |
|---|---|
| Camera | Canon EOS R6 |
| Lens | RF 24-105mm |
| Date Taken | 2026:11:28 10:30:00 |
| Exposure | 1/250 sec |
| Aperture | f/2.8 |
| ISO | 400 |
| Focal Length | 50 mm |
| Orientation | Horizontal |
| GPS | Location coordinates, if recorded |

The actual metadata available depends on the camera, device, file format, and application that created or modified the image.

### 🖆 Common Metadata Standards

| Standard | Purpose |
|---|---|
| EXIF | Camera and image-capture information |
| IPTC | Descriptions, captions, creator, and copyright information |
| XMP | Extensible metadata format used by imaging and document applications |
| GPS | Geographic location information |
| ICC | Color profile information |

These metadata formats can coexist within the same file.

# 🗁 Installing ExifTool on Ubuntu

ExifTool is available through Ubuntu's package repositories.

### 🖆 Update Package Information

```bash
sudo apt update
```

### 🖆 Install ExifTool

```bash
sudo apt install libimage-exiftool-perl
```

### 🖆 Verify the Installation

```bash
exiftool -ver
```

### 🖆 Display Installation Information

```bash
apt show libimage-exiftool-perl
```

### 🖆 Locate the Executable

```bash
command -v exiftool
```

ExifTool is implemented in Perl, and the Ubuntu package provides the `exiftool` command.

# 🗁 Basic ExifTool Commands

### 🖆 Display All Metadata

```bash
exiftool photo.jpg
```

This displays available metadata fields and their values.

### 🖆 Display Metadata for Multiple Images

```bash
exiftool *.jpg
```

### 🖆 Display Metadata for Every File in a Directory

```bash
exiftool photos/
```

### 🖆 Display Metadata Recursively

```bash
exiftool -r photos/
```

The `-r` option recursively processes files inside subdirectories.

### 🖆 Display File Information

```bash
exiftool -FileName -FileSize -FileType -MIMEType photo.jpg
```

### 🖆 Display Metadata in a Compact Format

```bash
exiftool -s photo.jpg
```

The `-s` option uses tag names instead of descriptive labels.

### 🖆 Display Numeric Values

```bash
exiftool -n photo.jpg
```

The `-n` option disables certain human-readable value conversions and displays numeric values where applicable.

# 🗁 Inspecting Specific Metadata

ExifTool supports selecting individual metadata tags.

### 🖆 Display Camera Information

```bash
exiftool -Make -Model -LensModel photo.jpg
```

### 🖆 Display Date and Time

```bash
exiftool -DateTimeOriginal -CreateDate -ModifyDate photo.jpg
```

### 🖆 Display Exposure Information

```bash
exiftool -ExposureTime -FNumber -ISO -FocalLength photo.jpg
```

### 🖆 Display Image Dimensions

```bash
exiftool -ImageWidth -ImageHeight photo.jpg
```

### 🖆 Display GPS Information

```bash
exiftool -GPSLatitude -GPSLongitude -GPSAltitude photo.jpg
```

### 🖆 Display Copyright Information

```bash
exiftool -Copyright -Artist -Creator photo.jpg
```

### 🖆 Display Software Information

```bash
exiftool -Software photo.jpg
```

### 🖆 Display All GPS-Related Tags

```bash
exiftool -gps:all photo.jpg
```

This is useful when examining location metadata stored in different GPS-related fields.

# 🗁 Understanding ExifTool Output

Consider this command:

```bash
exiftool photo.jpg
```

Example output:

```text
File Name                       : photo.jpg
File Size                       : 2.4 MB
File Type                       : JPEG
Image Width                     : 4000
Image Height                    : 3000
Make                            : Canon
Camera Model Name               : Canon EOS R6
Exposure Time                   : 1/250
F Number                        : 2.8
ISO                             : 400
Date/Time Original              : 2026:11:28 10:30:00
```

The output contains descriptive labels followed by metadata values.

The exact output depends on the source file and the metadata available inside it.

### 🖆 Understanding Tag Names

ExifTool internally identifies metadata fields using tag names.

For example:

| Display Label | Tag Name |
|---|---|
| Camera Manufacturer | Make |
| Camera Model | Model |
| Exposure Time | ExposureTime |
| Aperture | FNumber |
| ISO | ISO |
| Original Capture Time | DateTimeOriginal |
| GPS Latitude | GPSLatitude |
| GPS Longitude | GPSLongitude |

Use tag names when writing commands to select or modify metadata.

# 🗁 Editing Metadata

ExifTool can modify metadata without requiring a separate image editor.

### 🖆 Change the Artist Field

```bash
exiftool -Artist="Muhammad Iqbal" photo.jpg
```

### 🖆 Add Copyright Information

```bash
exiftool -Copyright="Copyright 2026" photo.jpg
```

### 🖆 Add a Description

```bash
exiftool -Description="Landscape photograph" photo.jpg
```

### 🖆 Set the Software Tag

```bash
exiftool -Software="Image Processing Workflow" photo.jpg
```

### 🖆 Set Multiple Metadata Fields

```bash
exiftool \
    -Artist="Muhammad Iqbal" \
    -Copyright="Copyright 2026" \
    -Description="Sample photograph" \
    photo.jpg
```

### 🖆 Verify Modified Metadata

```bash
exiftool -Artist -Copyright -Description photo.jpg
```

By default, ExifTool preserves the original file by creating a backup copy with an `_original` suffix before modifying supported files.

# 🗁 Understanding Backup Behavior

ExifTool normally creates backup files when modifying existing files.

For example:

```text
photo.jpg
photo.jpg_original
```

The `_original` file contains the previous version of the file.

### 🖆 Disable Automatic Backup Creation

```bash
exiftool -overwrite_original -Artist="Muhammad Iqbal" photo.jpg
```

The `-overwrite_original` option disables the normal backup-file creation behavior.

Use this option only when you have another reliable copy of the original file.

### 🖆 Remove ExifTool Backup Files

After confirming that the modified files are correct:

```bash
find . -type f -name "*_original"
```

To remove matching backup files:

```bash
find . -type f -name "*_original" -delete
```

Review the matching files before deleting them.

# 🗁 Managing Date and Time Metadata

Date and time metadata is important for organizing photographs and maintaining chronological order.

### 🖆 Display Image Timestamps

```bash
exiftool -DateTimeOriginal -CreateDate -ModifyDate photo.jpg
```

### 🖆 Change Original Capture Time

```bash
exiftool "-DateTimeOriginal=2026:11:28 10:30:00" photo.jpg
```

### 🖆 Change File Modification Time

```bash
exiftool "-FileModifyDate=2026:11:28 10:30:00" photo.jpg
```

### 🖆 Shift Capture Time Forward

```bash
exiftool "-DateTimeOriginal+=1:0:0 0:0:0" photo.jpg
```

This shifts the selected timestamp forward by one hour.

### 🖆 Shift Capture Time Backward

```bash
exiftool "-DateTimeOriginal-=0:0:0 1:0:0" photo.jpg
```

This shifts the selected timestamp backward by one minute.

### 🖆 Copy Capture Time to Other Date Fields

```bash
exiftool "-CreateDate<DateTimeOriginal" photo.jpg
```

This copies the original capture time into the `CreateDate` tag.

ExifTool's date operations support different timestamp formats and tag types. Check the existing values before performing bulk changes.

# 🗁 Removing Metadata

Metadata removal can be useful when preparing images for public distribution.

### 🖆 Remove All Writable Metadata

```bash
exiftool -all= photo.jpg
```

This removes writable metadata groups supported by ExifTool. Some structural information or metadata that cannot be rewritten may remain.

### 🖆 Remove GPS Metadata

```bash
exiftool -gps:all= photo.jpg
```

This removes writable GPS-related metadata.

### 🖆 Remove Camera Information

```bash
exiftool -Make= -Model= -LensModel= photo.jpg
```

### 🖆 Remove Copyright and Author Information

```bash
exiftool -Artist= -Copyright= -Creator= photo.jpg
```

### 🖆 Remove Metadata from Multiple Images

```bash
exiftool -all= *.jpg
```

### 🖆 Remove Metadata Recursively

```bash
exiftool -r -all= photos/
```

Before removing metadata from an entire collection, test the command on copies of a few files.

# 🗁 Working with GPS Metadata

Photographs taken by GPS-enabled devices may contain geographic coordinates.

ExifTool can inspect and modify GPS-related fields.

### 🖆 Display GPS Coordinates

```bash
exiftool -GPSLatitude -GPSLongitude photo.jpg
```

### 🖆 Display Decimal Coordinates

```bash
exiftool -n -GPSLatitude -GPSLongitude photo.jpg
```

### 🖆 Add GPS Coordinates

```bash
exiftool \
    -GPSLatitude=23.8103 \
    -GPSLatitudeRef=N \
    -GPSLongitude=90.4125 \
    -GPSLongitudeRef=E \
    photo.jpg
```

The example coordinates represent a location in Dhaka, Bangladesh. Replace them with the actual coordinates appropriate for the photograph.

### 🖆 Remove GPS Coordinates

```bash
exiftool -gps:all= photo.jpg
```

### 🖆 Inspect All Location-Related Fields

```bash
exiftool -gps:all -Location:all photo.jpg
```

GPS metadata can contain sensitive location information. Inspect it before publishing photographs that may reveal private or precise locations.

# 🗁 Batch Metadata Operations

ExifTool supports batch operations across multiple files and directories.

### 🖆 Add Copyright to All JPEG Images

```bash
exiftool -Copyright="Copyright 2026" *.jpg
```

### 🖆 Add an Author to All Images

```bash
exiftool -Artist="Muhammad Iqbal" *.jpg
```

### 🖆 Add Metadata Recursively

```bash
exiftool -r -Artist="Muhammad Iqbal" photos/
```

### 🖆 Process Only PNG Files

```bash
exiftool -ext png -Artist="Muhammad Iqbal" photos/
```

### 🖆 Process JPEG and PNG Files

```bash
exiftool -ext jpg -ext jpeg -ext png -Artist="Muhammad Iqbal" photos/
```

### 🖆 Preview Changes Without Writing

```bash
exiftool -Artist="Muhammad Iqbal" -dryRun photo.jpg
```

The `-dryRun` option reports intended operations without modifying the files.

### 🖆 Process Files Using a Filename Pattern

```bash
exiftool -r -if '$Make eq "Canon"' -Artist="Camera Collection" photos/
```

The `-if` option evaluates a condition for each file. This example changes the artist field only for files whose camera manufacturer is Canon.

# 🗁 Copying Metadata Between Images

ExifTool can copy metadata from one image to another.

This is useful when images share the same author, copyright information, or other metadata.

### 🖆 Copy All Metadata

```bash
exiftool -TagsFromFile source.jpg target.jpg
```

### 🖆 Copy Only Copyright Information

```bash
exiftool -TagsFromFile source.jpg -Copyright -Artist target.jpg
```

### 🖆 Copy Camera and Capture Information

```bash
exiftool -TagsFromFile source.jpg \
    -Make -Model -LensModel \
    -ExposureTime -FNumber -ISO \
    -DateTimeOriginal \
    target.jpg
```

### 🖆 Copy Metadata to Multiple Images

```bash
exiftool -TagsFromFile source.jpg \
    -Copyright -Artist -Description \
    image1.jpg image2.jpg image3.jpg
```

Metadata copying should be performed carefully. Copying GPS coordinates or capture timestamps from one photograph to unrelated images can create incorrect records.

# 🗁 Working with XMP and IPTC Metadata

ExifTool supports metadata standards beyond EXIF.

### 🖆 Display XMP Metadata

```bash
exiftool -xmp:all photo.jpg
```

### 🖆 Display IPTC Metadata

```bash
exiftool -iptc:all photo.jpg
```

### 🖆 Set XMP Description

```bash
exiftool -XMP-dc:Description="Product photograph" photo.jpg
```

### 🖆 Set IPTC Caption

```bash
exiftool -IPTC:Caption-Abstract="Product photograph" photo.jpg
```

### 🖆 Set Creator Information

```bash
exiftool -XMP-dc:Creator="Muhammad Iqbal" photo.jpg
```

### 🖆 Display All Metadata Groups

```bash
exiftool -a -G1 -s photo.jpg
```

The options provide:

* `-a`: Displays duplicate tags.
* `-G1`: Shows metadata group names.
* `-s`: Displays short tag names.

This is particularly useful when the same logical field appears in multiple metadata groups.

# 🗁 Exporting Metadata

ExifTool can export metadata into structured formats that are useful for automation and analysis.

### 🖆 Export Metadata as JSON

```bash
exiftool -json photo.jpg
```

### 🖆 Export Multiple Images as JSON

```bash
exiftool -json *.jpg > metadata.json
```

### 🖆 Export Metadata as CSV

```bash
exiftool -csv *.jpg > metadata.csv
```

### 🖆 Export Selected Fields

```bash
exiftool -csv \
    -FileName \
    -FileSize \
    -ImageWidth \
    -ImageHeight \
    -Make \
    -Model \
    *.jpg > image-report.csv
```

### 🖆 Export Metadata with Group Names

```bash
exiftool -json -G1 -a photo.jpg
```

JSON and CSV exports are useful for inventory systems, media libraries, scripts, and reporting workflows.

# 🗁 Renaming Files Using Metadata

ExifTool can rename files using metadata values.

### 🖆 Rename Using Capture Date

```bash
exiftool '-FileName<DateTimeOriginal' -d '%Y-%m-%d_%H-%M-%S%%-c.%%e' *.jpg
```

Example filename:

```text
2026-11-28_10-30-00.jpg
```

The `%-c` component adds a sequence number when filenames would otherwise conflict.

### 🖆 Organize Photos into Year and Month Directories

```bash
exiftool '-Directory<DateTimeOriginal' -d 'photos/%Y/%m' -r photos/
```

This uses capture dates to determine destination directories.

### 🖆 Rename Without Modifying Metadata

File renaming operations should be tested on a small collection first.

Use a separate copy of the photo directory when developing a naming strategy.

# 🗁 Working with Non-Image Files

ExifTool supports metadata operations on many file types.

### 🖆 Inspect PDF Metadata

```bash
exiftool document.pdf
```

### 🖆 Inspect MP3 Metadata

```bash
exiftool song.mp3
```

### 🖆 Inspect MP4 Metadata

```bash
exiftool video.mp4
```

### 🖆 Inspect Office Document Metadata

```bash
exiftool document.docx
```

### 🖆 Display File Type and MIME Information

```bash
exiftool -FileType -MIMEType document.pdf
```

Supported metadata fields vary by format. Not every file type supports every metadata operation.

# 🗁 ExifTool in Automation and Shell Scripts

ExifTool can be integrated into shell scripts and automated file-management workflows.

### 🖆 Generate a Metadata Report

```bash
#!/usr/bin/env bash

set -euo pipefail

SOURCE_DIR="${1:-photos}"
OUTPUT_FILE="${2:-metadata.csv}"

if [[ ! -d "$SOURCE_DIR" ]]; then
    echo "Error: directory not found: $SOURCE_DIR" >&2
    exit 1
fi

exiftool -r -csv \
    -FileName \
    -FileSize \
    -ImageWidth \
    -ImageHeight \
    -DateTimeOriginal \
    "$SOURCE_DIR" > "$OUTPUT_FILE"

echo "Metadata report created: $OUTPUT_FILE"
```

Save the script as `generate-report.sh`.

Run it:

```bash
chmod +x generate-report.sh

./generate-report.sh photos report.csv
```

### 🖆 Find Images Without Capture Dates

```bash
exiftool -r -if 'not $DateTimeOriginal' \
    -FileName \
    photos/
```

### 🖆 Find Images Without GPS Coordinates

```bash
exiftool -r -if 'not $GPSLatitude or not $GPSLongitude' \
    -FileName \
    photos/
```

### 🖆 Find Images from a Specific Camera

```bash
exiftool -r -if '$Make eq "Canon"' \
    -FileName -Model \
    photos/
```

These commands are useful for auditing and organizing large media collections.

# 🗁 ExifTool and ImageMagick

ExifTool and ImageMagick are complementary tools.

| Feature | ExifTool | ImageMagick |
|---|---|---|
| Read metadata | Excellent | Basic image information |
| Edit EXIF metadata | Excellent | Limited |
| Edit XMP and IPTC | Excellent | Limited |
| Resize images | No | Excellent |
| Crop images | No | Excellent |
| Convert image formats | No general-purpose conversion | Excellent |
| Add watermarks | No | Excellent |
| Batch processing | Excellent | Excellent |
| Metadata reporting | Excellent | Basic |

### 🖆 Example Combined Workflow

Use ImageMagick to resize an image:

```bash
magick original.jpg -resize 1200x1200 resized.jpg
```

Inspect its metadata:

```bash
exiftool resized.jpg
```

Add copyright information:

```bash
exiftool -Copyright="Copyright 2026" resized.jpg
```

Verify the final metadata:

```bash
exiftool -Copyright -ImageWidth -ImageHeight resized.jpg
```

This workflow separates image transformation from metadata management.

# 🗁 Troubleshooting ExifTool

### 🖆 Command Not Found

If the terminal reports:

```text
exiftool: command not found
```

Install the package:

```bash
sudo apt update
sudo apt install libimage-exiftool-perl
```

Verify:

```bash
exiftool -ver
```

### 🖆 Metadata Is Missing

Not every image contains EXIF information.

Inspect all available metadata:

```bash
exiftool -a -G1 -s photo.jpg
```

Some applications remove metadata when exporting or sharing images.

### 🖆 Metadata Changes Are Not Visible

Verify the modified fields:

```bash
exiftool -Artist -Copyright photo.jpg
```

Some applications cache metadata or display a different metadata group.

### 🖆 Backup Files Are Appearing

ExifTool creates backup files by default when modifying files.

Use:

```bash
exiftool -overwrite_original -Artist="Example" photo.jpg
```

Only disable backups when the original files are safely preserved elsewhere.

### 🖆 Permission Denied

Inspect file permissions:

```bash
ls -l photo.jpg
```

Check directory permissions:

```bash
ls -ld photos/
```

Ensure that the current user has the necessary read and write permissions.

### 🖆 GPS Coordinates Are Not Displayed

Check all GPS-related tags:

```bash
exiftool -gps:all photo.jpg
```

If the image was captured without location recording, GPS metadata may not exist.

# 🗁 Practical Labs

### 🖆 Lab: Install and Inspect ExifTool

1. Install ExifTool on Ubuntu.
2. Verify its version.
3. Inspect a JPEG photograph.
4. Display camera information.
5. Display capture date and image dimensions.

```bash
sudo apt update
sudo apt install libimage-exiftool-perl

exiftool -ver
exiftool photo.jpg

exiftool -Make -Model -DateTimeOriginal \
    -ImageWidth -ImageHeight photo.jpg
```

### 🖆 Lab: Add Copyright Metadata

1. Select a test image.
2. Add an artist name.
3. Add copyright information.
4. Add a description.
5. Verify the changes.

```bash
exiftool \
    -Artist="Muhammad Iqbal" \
    -Copyright="Copyright 2026" \
    -Description="Ubuntu metadata lab" \
    photo.jpg

exiftool -Artist -Copyright -Description photo.jpg
```

### 🖆 Lab: Remove GPS Metadata

1. Inspect the GPS metadata of a photograph.
2. Remove GPS-related fields.
3. Verify that the selected GPS tags are no longer present.

```bash
exiftool -gps:all photo.jpg

exiftool -gps:all= photo.jpg

exiftool -gps:all photo.jpg
```

Perform this lab on a copy of the original image.

### 🖆 Lab: Generate a JSON Metadata Report

1. Create a directory containing several photographs.
2. Export their metadata as JSON.
3. Save the output to a file.
4. Inspect the resulting JSON document.

```bash
exiftool -r -json photos/ > metadata.json
```

### 🖆 Lab: Organize Photographs by Date

1. Create a backup of a photo collection.
2. Inspect the capture dates.
3. Test the date-based directory organization on a small collection.
4. Verify the resulting directory structure.

```bash
exiftool -DateTimeOriginal photos/*.jpg

exiftool '-Directory<DateTimeOriginal' \
    -d 'organized/%Y/%m' \
    photos/*.jpg
```

### 🖆 Lab: Create an Image Inventory

1. Collect JPEG and PNG files.
2. Export their filenames.
3. Record their file sizes and dimensions.
4. Export the results as CSV.
5. Open the CSV file in a spreadsheet application.

```bash
exiftool -csv \
    -FileName \
    -FileSize \
    -FileType \
    -ImageWidth \
    -ImageHeight \
    photos/ > image-inventory.csv
```

# 🗁 Best Practices

* Inspect metadata before modifying files.
* Keep original files and maintain backups before bulk operations.
* Use `-dryRun` to preview potentially large changes.
* Avoid using `-overwrite_original` until the workflow is verified.
* Remove GPS metadata when geographic information should not be published.
* Preserve useful copyright and author information.
* Avoid copying capture dates or GPS coordinates between unrelated images.
* Use JSON and CSV exports for reporting and automation.
* Test metadata changes in multiple applications when interoperability matters.
* Remember that metadata support differs across file formats.
* Use recursive operations carefully because they can affect many files.
* Keep ExifTool updated through trusted package repositories.

# 🗁 Knowledge Check

1. What is ExifTool?
2. What does EXIF stand for?
3. What is the difference between EXIF, IPTC, and XMP?
4. How do you display all metadata from a JPEG image?
5. How can you inspect camera manufacturer and model information?
6. How do you add copyright information?
7. What does `-overwrite_original` do?
8. How can you remove GPS metadata?
9. How can you export metadata as JSON?
10. How do you copy metadata from one image to another?
11. How can ExifTool rename photographs using capture dates?
12. What is the difference between ExifTool and ImageMagick?

# 🗁 Key Takeaways

* ExifTool is a command-line utility for reading, writing, and managing file metadata.
* It supports EXIF, IPTC, XMP, GPS, and many other metadata formats.
* It can inspect metadata from images, videos, audio, PDFs, and documents.
* It supports batch operations, metadata removal, metadata copying, and file renaming.
* It can export structured reports in JSON and CSV.
* Its backup behavior helps preserve original files during metadata modification.
* It complements ImageMagick by handling metadata-focused tasks.
* It is valuable for media organization, digital asset management, and automation.

# 🗁 References

* [ExifTool Official Website](https://exiftool.org/)
* [ExifTool Documentation](https://exiftool.org/ExifTool.html)
* [ExifTool Tag Names](https://exiftool.org/TagNames/)
* [ExifTool FAQ](https://exiftool.org/faq.html)
* [ExifTool Examples](https://exiftool.org/examples.html)
* [ExifTool Forum](https://exiftool.org/forum/)
